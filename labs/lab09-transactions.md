# Lab 9 – Transactions

**Database:** `TransactionsLab` (created in this lab — see *Before you start*)

In previous labs we wrote procedures that insert, update, and delete data, and in Lab 8 we passed several rows to a procedure in one call. But one procedure call can run several SQL statements — what happens if the first one succeeds and the second one fails?

Consider a bank transfer: subtract money from one account, add it to another. Keeping only one half would lose or create money. In this lab you will use **transactions** to treat several database changes as one unit of work — starting with manual `COMMIT`/`ROLLBACK`, then adding error handling, then moving the complete operation into a stored procedure.

> [!IMPORTANT]
> **Core idea:** Related changes should be confirmed together or undone together. A transaction defines that boundary. Your code must also detect unsuccessful business operations and choose the correct outcome.

---

## Learning objectives

After completing this lab, you should be able to:

- explain why several related SQL statements may need one transaction, distinguish autocommit from explicit transactions, and name the four ACID properties;
- use `BEGIN TRAN`, `COMMIT TRAN`, and `ROLLBACK TRAN`, and inspect uncommitted changes;
- combine transactions with `TRY/CATCH`, `THROW`, and `SET XACT_ABORT ON`;
- use `@@ROWCOUNT` to detect an operation that did not affect the expected row;
- implement and verify a transaction inside a stored procedure;
- use a savepoint to undo part of a transaction;
- explain `@@TRANCOUNT`, why an inner `COMMIT` does not independently commit changes, and distinguish a transaction managed by a procedure from one managed by its caller;
- explain, at a conceptual level, how write-ahead logging, checkpoints, and UNDO/REDO let SQL Server keep its promises after a crash.

---

## Before you start

Run examples **section by section** — some deliberately produce errors. This lab uses **one SSMS query window**; demonstrations with two sessions follow in Lab 10. This lab runs in its own dedicated database, `TransactionsLab`, separate from `AdventureWorksENG` (the same pattern as the `IndexLab` and `PayrollLab` databases in other labs). All account names and balances are fictional.

```sql
USE master;
GO

DROP DATABASE IF EXISTS TransactionsLab;
GO

CREATE DATABASE TransactionsLab;
GO

USE TransactionsLab;
GO
```

Run this once at the start. Within the lab, the examples reset the account balances with a short `UPDATE` instead of recreating the database.

> [!IMPORTANT]
> Every transaction you start must eventually finish with `COMMIT` or a full `ROLLBACK`. A `SELECT`, the end of a procedure, and the SSMS `GO` separator do not finish it automatically.

---

# 🟦 Part A – Understanding Transactions

Part A shows why a transaction is needed and how to start and end one by hand.

---

# Section 1 – Why We Need Transactions

## 1.1 Prepare the practice table

Create a small table for two accounts:

```sql
CREATE TABLE dbo.BankAccount
(
    AccountID int NOT NULL
        CONSTRAINT PK_BankAccount PRIMARY KEY,
    AccountName nvarchar(50) NOT NULL,
    Balance decimal(12, 2) NOT NULL,
    CONSTRAINT CK_BankAccount_Balance
        CHECK (Balance >= 0)
);
GO

INSERT INTO dbo.BankAccount (AccountID, AccountName, Balance)
VALUES
    (1, N'Account A', 1000.00),
    (2, N'Account B',  500.00);

SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

Expected data:

| AccountID | AccountName | Balance |
|---|---|---:|
| 1 | Account A | 1000.00 |
| 2 | Account B | 500.00 |

The total balance is **1500.00**. A transfer between these accounts should change the individual balances but preserve their total.

The `CHECK` constraint prevents negative balances. It does not ensure that every subtraction has a matching addition. That rule belongs to the complete transfer operation.

## 1.2 Two statements, one business operation

A transfer of `200.00` from Account A to Account B is two changes: a **withdrawal** from Account A (subtract `200.00`) and a **deposit** to Account B (add `200.00`). Run them:

```sql
UPDATE dbo.BankAccount
SET Balance = Balance - 200.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 200.00
WHERE AccountID = 2;
```

Check the balances and the total:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;

SELECT SUM(Balance) AS TotalBalance
FROM dbo.BankAccount;
```

| Account | Balance |
|---|---:|
| Account A | 800.00 |
| Account B | 700.00 |
| **Total** | **1500.00** |

Both statements succeeded, so the transfer is complete and the total is unchanged. But the business operation succeeds only when **both** changes succeed. What if the second statement fails after the first has already been committed? The next subsection tries it.

## 1.3 Demonstrate a partial operation

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Now transfer `600.00` from Account B to Account A — but Account B has only `500.00`. In a real program, either statement can fail, and the order of the two statements depends on the code. Here the deposit comes first and the withdrawal second, so that we can see what happens to a statement that has already succeeded when the next one fails. Predict the final balances and the total before you run the block:

```sql
-- Deposit to Account A.
UPDATE dbo.BankAccount
SET Balance = Balance + 600.00
WHERE AccountID = 1;

-- Withdrawal from Account B: 500.00 - 600.00 would be negative, so CHECK fails.
UPDATE dbo.BankAccount
SET Balance = Balance - 600.00
WHERE AccountID = 2;
```

The second statement fails with a `CHECK` constraint error, which is expected:

*"The UPDATE statement conflicted with the CHECK constraint "CK_BankAccount_Balance". … The statement has been terminated."*

Check the balances and the total:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;

SELECT SUM(Balance) AS TotalBalance
FROM dbo.BankAccount;
```

| Account | Balance |
|---|---:|
| Account A | 1600.00 |
| Account B | 500.00 |
| **Total** | **2100.00** |

The bank has just created `600.00` out of nothing. The deposit succeeded and was committed. The withdrawal failed, and only **that statement** was undone — as the message says, *the statement has been terminated*.

**Each statement runs on its own: an error in the second statement does not undo the first.**

## 1.4 ACID: four promises of a transaction

What went wrong in 1.3 has a name. A reliable transaction makes four promises, known by the acronym **ACID**:

| Property | Promise | In our example | Who ensures it | Where in this lab |
|---|---|---|---|---|
| **Atomicity** | All changes are kept together or undone together | The withdrawal and the deposit form one operation | SQL Server, once **you** group the statements into a transaction | Sections 2, 3, and 5 |
| **Consistency** | A transaction takes the database from one valid state to another | Balances stay non-negative; a transfer preserves the total | **You**: constraints and correct business logic | Section 4 |
| **Isolation** | Concurrent transactions do not interfere with each other | Two transfers read the same balance of `500.00`, and both withdraw `400.00` | SQL Server, at the isolation level **you** choose | Lab 10 |
| **Durability** | Once committed, changes survive a crash or restart | A confirmed transfer does not disappear | SQL Server, through the transaction log | Part D (Section 10) |

Block 1.3 broke **atomicity**: half of the transfer stayed. That broke **consistency** as well: the total changed from `1500.00` to `2100.00`.

> [!IMPORTANT]
> A transaction does not know your business rules. If your code subtracts `200.00` and adds only `100.00`, both statements succeed and the transaction commits them. Consistency depends on correct constraints and business logic, not only on transaction boundaries.

## 1.5 Autocommit and explicit transactions

In the normal **autocommit** mode, each individual SQL statement runs as its own transaction. One `UPDATE` affecting many rows is therefore already one unit of work: if it fails, SQL Server undoes that whole statement.

Why did atomicity break in 1.3? The transfer contains **two separate statements**, so autocommit gives it two separate transactions.

```mermaid
flowchart TD
    AT["Autocommit:<br/>one transaction per statement"] ~~~ A1
    A1["UPDATE A: +600<br/>committed"] --> A2["UPDATE B: -600<br/>fails, undone"]
    A2 --> A3["A = 1600, B = 500<br/>total 2100"]

    ET["Explicit transaction:<br/>one boundary"] ~~~ E1
    E1["BEGIN TRAN"] --> E2["UPDATE A: +600<br/>not committed yet"]
    E2 --> E3["UPDATE B: -600<br/>fails"]
    E3 --> E4["ROLLBACK: A = 1000, B = 500<br/>total 1500"]

    classDef title fill:none,stroke:none,font-weight:bold
    classDef committed fill:#d4edda,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef failed fill:#f8d7da,stroke:#c62828,stroke-width:2px,color:#b71c1c
    classDef wrong fill:#ffffff,stroke:#c62828,stroke-width:3px,color:#b71c1c
    classDef right fill:#ffffff,stroke:#2e7d32,stroke-width:3px,color:#1b5e20
    class AT,ET title
    class A1 committed
    class A2,E3 failed
    class A3 wrong
    class E4 right
```

The diagram shows the same two statements under autocommit (what you ran in 1.3) and inside one explicit transaction (Sections 2 and 3). Green means committed and red means failed. The bordered box is the final state: wrong (red) or correct (green).

| Mode | Transaction boundary | Typical use |
|---|---|---|
| Autocommit | One statement | A single independent change |
| Explicit transaction | Several statements, grouped under your control | Several changes that belong together |

Section 2 shows how to group the two statements of the transfer into one explicit transaction.

**Check your understanding**

1. Why did Account A remain changed after the error?
2. Why might a single procedure call still need an explicit transaction?
3. In 1.3, what would happen if the withdrawal came **first** and the deposit second?

<details>
<summary>Show answers</summary>

1. Its deposit was a separate, successful autocommit transaction.
2. A procedure can execute several statements. Calling it once does not automatically group them into one transaction.
3. The withdrawal would fail, but the script would continue: the deposit is a separate autocommit transaction, so it would still run and be committed. The result would be the same, `1600.00` and `500.00`. With autocommit, the order of the statements does not help.

</details>

---

# Section 2 – BEGIN, COMMIT, and ROLLBACK

## 2.1 The three commands

| Command | Full form | Purpose |
|---|---|---|
| `BEGIN TRAN` | `BEGIN TRANSACTION` | Start an explicit transaction |
| `COMMIT TRAN` | `COMMIT TRANSACTION` | Confirm the transaction's changes |
| `ROLLBACK TRAN` | `ROLLBACK TRANSACTION` | Undo the transaction's changes |

> [!TIP]
> `TRAN` is short for `TRANSACTION`, and both spellings work the same way. This lab, like most SQL Server code, uses the short form.

```sql
BEGIN TRAN;

-- Related database changes go here.

COMMIT TRAN;
```

Alternatively, end the transaction with `ROLLBACK TRAN` to discard the changes.

## 2.2 Confirm a transfer

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Predict the two balances after `COMMIT` before you run the steps. Run them one after another, in the same window.

**Step 1 – Start the transaction and make both changes.**

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance - 200.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 200.00
WHERE AccountID = 2;
```

The transaction is now open. Check it:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 1 |

`@@TRANCOUNT` returns the number of open transactions in the current session. `BEGIN TRAN` raised it from `0` to `1`. The two changes are made, but not yet confirmed.

> [!NOTE]
> **`@` or `@@`?** A name with one `@` (`@Amount`) is a variable you declare and set yourself. A name with two `@@` (`@@TRANCOUNT`, `@@ROWCOUNT`) is a **system function**: SQL Server sets its value, and you can only read it. Older documentation calls these "global variables", but the value is not global. Each session has its own `@@TRANCOUNT`, so you only see your own open transactions.

**Step 2 – Confirm the transaction.**

```sql
COMMIT TRAN;
```

Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 0 |

`COMMIT` confirmed the changes and closed the transaction. Check the balances:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | AccountName | Balance |
|---|---|---:|
| 1 | Account A | 800.00 |
| 2 | Account B | 700.00 |

## 2.3 Undo a transfer

The previous committed balances are now our starting point. Predict both balances *after* the `ROLLBACK` before you run this.

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance - 100.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 100.00
WHERE AccountID = 2;

-- This session can read its own uncommitted changes.
SELECT AccountID, Balance AS BalanceBeforeRollback
FROM dbo.BankAccount
ORDER BY AccountID;

ROLLBACK TRAN;

SELECT AccountID, Balance AS BalanceAfterRollback
FROM dbo.BankAccount
ORDER BY AccountID;
```

| Point | Account A | Account B |
|---|---:|---:|
| Before this transaction | 800.00 | 700.00 |
| Inside the transaction | 700.00 | 800.00 |
| After `ROLLBACK` | 800.00 | 700.00 |

The `SELECT` inside the transaction did not confirm anything. It only displayed the current session's view of the data.

> [!NOTE]
> `ROLLBACK` can undo an open transaction. It cannot undo a transaction that has already been committed. Correcting a committed mistake requires a new operation or an appropriate recovery process.

## 2.4 BEGIN/END is not a transaction

These two constructs have different purposes:

| Construct | Meaning |
|---|---|
| `BEGIN ... END` | Group T-SQL statements into a code block |
| `BEGIN TRAN ... COMMIT` | Group database changes into a transaction |

A procedure's `BEGIN ... END` body does not create a transaction.

---

# 🟩 Part B – Transactions in Code

Part B moves the transaction into code that chooses the outcome itself: it rolls back on errors, reports them to the caller, and detects business failures that raise no error.

---

# Section 3 – Handling Errors Inside a Transaction

Manual `COMMIT` and `ROLLBACK` are useful while learning. An application needs code that chooses the correct outcome when an operation fails.

[Lab 0 – T-SQL Essentials, Section 10](lab00-tsql-essentials.md#section-10--basic-error-handling-with-trycatch) introduced the basic `TRY/CATCH` block. Catching an error, however, does not undo the statements that have already succeeded: `CATCH` only decides what happens next. Here we combine `TRY/CATCH` with a transaction, so that `CATCH` can undo the whole operation.

## 3.1 TRY/CATCH with ROLLBACK

Put the operation inside a transaction, and roll the transaction back if any statement fails.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Then run the `600.00` transfer from 1.3 again. The two `UPDATE`s are the same as in 1.3, now inside the `TRY/CATCH` block from Lab 0. What is new is the transaction around the `UPDATE`s (Section 2) and the rollback in `CATCH`:

```sql
BEGIN TRY
    BEGIN TRAN; -- NEW: start one transaction for both statements

    UPDATE dbo.BankAccount
    SET Balance = Balance + 600.00
    WHERE AccountID = 1;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 600.00
    WHERE AccountID = 2;

    COMMIT TRAN; -- NEW: confirm both changes
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0          -- NEW: is a transaction still open?
        ROLLBACK TRAN;          -- NEW: undo both changes
END CATCH;
```

Check the balances:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

As you saw in 2.2, `@@TRANCOUNT` returns the number of open transactions in the current session; `0` means none (Section 8 looks at it in detail). In the examples of this section the count in `CATCH` is always `1`. The check matters when something has already ended the transaction before `CATCH` runs — you will see such a case in 9.4. A `ROLLBACK` without an open transaction would raise a second error and hide the original one.

The balances are `1000.00` and `500.00`. The deposit to Account A succeeded at first, but the handler rolled it back when the withdrawal failed. No money was created: the **data** is correct.

But look at the *Messages* tab: there is **no error**. SSMS reports that the query completed successfully. The `CATCH` block handled the error and kept it to itself.

The transfer did not happen, yet whoever started it is told that it did. Here you can see the balances, so no harm is done. The caller of a procedure, however — an application or another procedure — sees only whether an error came back. An application would tell the user *"Transfer completed"* for a transfer that never happened.

## 3.2 THROW: tell the caller

`THROW;` without arguments, placed inside `CATCH`, passes the original error on to the caller, with its original number and message. [Lab 7](lab07-crud-operations.md) met a weaker form of the same problem: a return code tells the caller *that* something failed, but not *what*.

The balances are still `1000.00` and `500.00`, so no reset is needed. Run the transfer again. The block is the same as in 3.1, except for one new line, `THROW;`, after the rollback:

```sql
BEGIN TRY
    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance + 600.00
    WHERE AccountID = 1;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 600.00
    WHERE AccountID = 2;

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW; -- NEW: pass the error on to the caller
END CATCH;
```

This time the `CHECK` constraint error appears, as it should. `THROW` also ends the batch, so a statement placed after it in the same block would not run. That is why the check is a separate block:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

The balances are again `1000.00` and `500.00`. The error you see is reported **after** the rollback, not instead of it.

| Statement | Responsible for |
|---|---|
| `ROLLBACK TRAN` | the **data**: undoes all changes of the transaction |
| `THROW;` | the **caller**: reports that the operation failed, and why |

The order matters: first `ROLLBACK`, then `THROW`. Together they give the basic pattern:

```sql
BEGIN TRY
    BEGIN TRAN;

    -- Execute all statements belonging to the operation.

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;
```

```mermaid
flowchart TD
    START["BEGIN TRAN"] --> WORK["Run all statements of the operation"]
    WORK -->|"all succeed"| COMMIT["COMMIT TRAN"]
    WORK -->|"any error"| CATCH["CATCH block"]
    CATCH --> RB["ROLLBACK TRAN"]
    RB --> THROW["THROW;<br/>pass the original error to the caller"]

    classDef committed fill:#d4edda,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef failed fill:#f8d7da,stroke:#c62828,stroke-width:2px,color:#b71c1c
    class COMMIT committed
    class RB failed
```

Every path ends with the transaction finished: committed on success, rolled back on any error. A failure is always reported to the caller. This is the minimum a correct transaction needs.

The pattern assumes that this block owns the whole operation. Section 9 explains how an outer transaction changes that responsibility.

## 3.3 When CATCH never runs: SET XACT_ABORT ON

> [!TIP]
> **Best practice.** The pattern from 3.2 is already correct for every error that reaches `CATCH`. `SET XACT_ABORT ON` adds protection for the cases that never reach it, such as a cancelled query or a client timeout. Professional code uses it in every procedure with a transaction. The rest of this lab leaves it out to keep the examples short. In practice, a transaction left open after such an interruption is one of the most common causes of blocked applications and a fast-growing log file.

In 3.1 and 3.2, `CATCH` ran and rolled back. But some interruptions never reach `CATCH`. The most common one is a **cancelled query**: the user presses *Cancel* in SSMS, or an application gives up after its command timeout. The client stops the batch, so no T-SQL code runs after that point, `CATCH` included.

Run this block and, during the 20-second wait, click **Cancel Executing Query** in SSMS (or press `Alt+Break`). If the block finishes before you cancel, simply run it again:

```sql
BEGIN TRY
    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 200.00
    WHERE AccountID = 1;

    WAITFOR DELAY '00:00:20'; -- Cancel the query during this wait.

    UPDATE dbo.BankAccount
    SET Balance = Balance + 200.00
    WHERE AccountID = 2;

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;
```

After cancelling, run:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

The result is `1`: the withdrawal is still in an **open transaction** that nobody will finish. Locks it holds can block other sessions (Lab 10). Close it by hand:

```sql
ROLLBACK TRAN;
```

**The fix is one session setting: `SET XACT_ABORT ON`.** By default, `XACT_ABORT` is `OFF`. When it is `ON`, an error or a cancel aborts the whole transaction:

- if `CATCH` never runs, as after a cancel, SQL Server rolls the transaction back itself;
- if `CATCH` runs, the transaction can no longer be committed, so `CATCH` still rolls it back. That is why the pattern keeps its own `ROLLBACK`.

Run the same block again, now with `SET XACT_ABORT ON` at the start, and cancel it again during the wait:

```sql
SET XACT_ABORT ON; -- NEW: roll back the transaction if the batch is aborted

BEGIN TRY
    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 200.00
    WHERE AccountID = 1;

    WAITFOR DELAY '00:00:20'; -- Cancel the query during this wait.

    UPDATE dbo.BankAccount
    SET Balance = Balance + 200.00
    WHERE AccountID = 2;

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;
```

After cancelling, check again:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

This time the result is `0`: SQL Server rolled back the withdrawal itself, even though `CATCH` never ran.

> [!NOTE]
> The block with `SET XACT_ABORT ON` is the complete pattern; the `WAITFOR` was only there to give you time to cancel. Use it in production code. The rest of this lab leaves it out to keep the examples short; every example still works correctly for errors that reach `CATCH`.

The setting belongs to the **session**: it stays `ON` in this query window until you turn it off or close the window. Turn it off now, so that the next examples behave as described:

```sql
SET XACT_ABORT OFF;
```

`XACT_ABORT ON` is a safety net, not a replacement for the rest of the pattern:

- an `UPDATE` that matches zero rows is not an error, so `XACT_ABORT` does not react to it (Section 4);
- syntax errors are not affected by this setting;
- `TRY/CATCH` is still needed to roll back and report the error in a controlled way.

**Check your understanding**

1. Does `TRY/CATCH` alone guarantee all-or-nothing execution?
2. In 3.1, the balances were correct. What was still wrong, and which statement fixes it?
3. Why must `ROLLBACK` come before `THROW` in the `CATCH` block?
4. After the cancelled query in 3.3, `@@TRANCOUNT` was `1`. Why did `CATCH` not roll the transaction back?
5. With `SET XACT_ABORT ON`, why does the pattern still need its own `ROLLBACK` in `CATCH`?

<details>
<summary>Show answers</summary>

1. No. `TRY/CATCH` controls error handling; it does not create a transaction around the statements. Without the transaction in 3.1, the deposit from 1.3 would stay even though `CATCH` caught the error.
2. The caller received no error, so it would report a transfer that never happened. `THROW;` passes the error on to the caller.
3. `THROW` ends the batch, so a `ROLLBACK` placed after it would never run. In 3.2, without `XACT_ABORT`, the transaction would stay open.
4. The client stopped the batch. No T-SQL code ran after that point, `CATCH` included.
5. When `CATCH` runs, the transaction is still open; it just can no longer be committed. `CATCH` must roll it back before reporting the error.

</details>

---

# Section 4 – When SQL Succeeds but the Business Operation Fails

Section 3 handled operations that fail with an **error**. This section is about the **C** in ACID: an operation can run without any SQL error and still break a business rule. The database cannot detect that by itself; your code must.

## 4.1 A transfer to an account that does not exist

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Transfer `200.00` from Account A to account `999`, which does not exist. The block uses the pattern from 3.2. Predict the result before you run it:

```sql
BEGIN TRY
    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 200.00
    WHERE AccountID = 1;

    UPDATE dbo.BankAccount
    SET Balance = Balance + 200.00
    WHERE AccountID = 999;

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;

SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

There is no error, and the transaction is committed. Account A is `800.00`, Account B is still `500.00`: `200.00` has disappeared.

The second `UPDATE` is valid SQL. It found no row with `AccountID = 999`, so it changed **zero rows**, and that is not an error. `TRY/CATCH`, `THROW`, and `XACT_ABORT` all react to errors only, so none of them noticed.

## 4.2 Check @@ROWCOUNT immediately

`@@ROWCOUNT` returns the number of rows affected by the previous statement. Check it directly after **each** `UPDATE`: the source account can be missing just as easily as the destination.

When the count is wrong, SQL Server sees no error, so we must raise one ourselves. `THROW` with arguments creates a **new** error:

```sql
THROW 50013, 'Source account does not exist.', 1;
```

| Argument | Meaning |
|---|---|
| `50013` | Application error number; user-defined numbers start at `50000` |
| Message | Explanation for the caller |
| `1` | State value, which can help identify where an error was raised |

You choose the number yourself. Any number from `50000` up is free for your application; SQL Server does not check or register it. The convention is simple: give each **kind** of error its own number, use it everywhere that error can happen, and document the list. The caller can then read the number with `ERROR_NUMBER()` and react to it (5.5). This lab groups the numbers by procedure: `50010`–`50014` for the transfer procedure in Section 5, which reuses the numbers from this section, and `50020`–`50021` for the procedure in Section 9.

Compare it with `THROW;` from 3.2: without arguments, `THROW` passes on an error that already happened; with arguments, it raises a new one.

One trap: the statement **before** `THROW` must end with a semicolon.

> [!NOTE]
> You may meet `RAISERROR` in older code. It also raises an error, but Microsoft recommends `THROW` for new code. One difference matters for transactions: `RAISERROR` ignores `SET XACT_ABORT ON` (3.3), so the transaction stays open.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Run the same transfer again. The block is the same as in 4.1, except for two new checks, one after each `UPDATE`; the verification `SELECT` is again a separate block:

```sql
BEGIN TRY
    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 200.00
    WHERE AccountID = 1;

    IF @@ROWCOUNT <> 1 -- NEW: zero rows means the source does not exist
        THROW 50013, 'Source account does not exist.', 1;

    UPDATE dbo.BankAccount
    SET Balance = Balance + 200.00
    WHERE AccountID = 999;

    IF @@ROWCOUNT <> 1 -- NEW: zero rows means the destination does not exist
        THROW 50014, 'Destination account does not exist.', 1;

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;
```

The first check passes, because Account A exists. The second one raises error `50014`. Check the balances:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

The balances are `1000.00` and `500.00`: the custom error sent the transaction into `CATCH`, which rolled back the withdrawal.

Read `@@ROWCOUNT` **immediately** after the statement you want to check. Other statements can change or reset its value.

> [!NOTE]
> **Why not check with `IF EXISTS` first?** A check before the `UPDATE` looks simpler:
>
> ```sql
> IF NOT EXISTS
> (
>     SELECT 1
>     FROM dbo.BankAccount
>     WHERE AccountID = 999
> )
>     THROW 50014, 'Destination account does not exist.', 1;
> ```
>
> [Lab 7](lab07-crud-operations.md) used such checks to choose a return code, and warned that a check and the following change are not atomic. For a missing account, this usually works, because accounts are rarely deleted — but it costs an extra read, while `@@ROWCOUNT` only looks at the result of the `UPDATE` you run anyway. For a balance, which changes all the time, the gap between the check and the change matters, as 4.3 shows.

## 4.3 Detect insufficient funds in the update

The source check from 4.2 can do more: it can also check the balance. The obvious way is to check first and change later:

```sql
DECLARE @Amount decimal(12, 2) = 2000.00;

IF NOT EXISTS
(
    SELECT 1
    FROM dbo.BankAccount
    WHERE AccountID = 1
      AND Balance >= @Amount
)
    THROW 50013, 'Source account does not exist or has insufficient funds.', 1;

-- ⚠ GAP: another session can withdraw money from account 1 here

UPDATE dbo.BankAccount
SET Balance = Balance - @Amount
WHERE AccountID = 1;
```

> [!WARNING]
> Between the check and the `UPDATE`, **another session can withdraw money from account 1**. The check then rests on an old balance, and the `UPDATE` subtracts anyway. Here, the `CHECK` constraint from 1.1 would still stop a negative balance — but only with a technical constraint error, and only because the business rule happens to be "never below zero". A rule that a `CHECK` constraint cannot express — for example, an allowed negative balance (overdraft limit) that differs per customer and is stored in another table — would not be protected at all ([Lab 10](lab10-concurrency.md#82-back-to-the-two-withdrawals)).

Instead, put the same condition into the update itself:

```sql
DECLARE @Amount decimal(12, 2) = 2000.00;

UPDATE dbo.BankAccount
SET Balance = Balance - @Amount
WHERE AccountID = 1
  AND Balance >= @Amount;

IF @@ROWCOUNT <> 1
    THROW 50013, 'Source account does not exist or has insufficient funds.', 1;
```

Account A has less than `2000.00`, so no row is changed and the custom error is raised.

The check and the withdrawal are now **one statement**, so no other session can slip in between. The caller gets a clear business error, `50013`, instead of a constraint error, and the rule works whatever the `CHECK` constraint says.

This gives one clear rule: **the source account must exist and have enough money at the moment of the withdrawal**.

**Check your understanding**

1. In 4.1, the second `UPDATE` changed zero rows. Why did neither `CATCH` nor `XACT_ABORT` react?
2. Why must `@@ROWCOUNT` be read immediately after the `UPDATE` it checks?
3. What is the difference between `THROW;` and `THROW 50013, 'Source account does not exist.', 1;`?
4. Why is `AND Balance >= @Amount` inside the `UPDATE` safer than an `IF NOT EXISTS` check before it?

<details>
<summary>Show answers</summary>

1. Zero affected rows is not an error. `CATCH` and `XACT_ABORT` react only to errors.
2. Other statements can change or reset its value.
3. `THROW;` passes on an error that already happened. `THROW` with arguments raises a new error with your own number and message.
4. The check and the withdrawal are one statement, so no other session can change the balance in between. The caller also gets a clear business error, `50013`, instead of a constraint error.

</details>

The next section puts the checks and both account updates into one procedure.

---

# Section 5 – A Complete Transfer Procedure

## 5.1 Define the operation

The procedure accepts a source account, a destination account, and an amount.

It must:

1. reject missing parameters, a non-positive amount, or equal account IDs;
2. withdraw from the source only if it exists and has sufficient funds;
3. deposit to the destination only if it exists;
4. commit both changes on success;
5. roll back the operation and report the error on failure.

For the first tests, call this procedure with **no transaction already open**. Section 9 deliberately calls it inside an outer transaction.

## 5.2 Create the procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_TransferFunds
    @SourceAccountID int,
    @DestinationAccountID int,
    @Amount decimal(12, 2)
AS
BEGIN
    IF @SourceAccountID IS NULL
       OR @DestinationAccountID IS NULL
       OR @Amount IS NULL
        THROW 50010, 'Account IDs and amount are required.', 1;

    IF @Amount <= 0
        THROW 50011, 'Transfer amount must be greater than zero.', 1;

    IF @SourceAccountID = @DestinationAccountID
        THROW 50012, 'Source and destination accounts must be different.', 1;

    BEGIN TRY
        BEGIN TRAN;

        UPDATE dbo.BankAccount
        SET Balance = Balance - @Amount
        WHERE AccountID = @SourceAccountID
          AND Balance >= @Amount;

        IF @@ROWCOUNT <> 1
            THROW 50013,
                'Source account does not exist or has insufficient funds.', 1;

        UPDATE dbo.BankAccount
        SET Balance = Balance + @Amount
        WHERE AccountID = @DestinationAccountID;

        IF @@ROWCOUNT <> 1
            THROW 50014, 'Destination account does not exist.', 1;

        COMMIT TRAN;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRAN;

        THROW;
    END CATCH;
END;
GO
```

```mermaid
flowchart TD
    P{"Parameters valid?"} -->|"no"| E1["THROW 50010–50012<br/>(no transaction started)"]
    P -->|"yes"| B
    subgraph TRAN["Transaction"]
        B["BEGIN TRAN"] --> D{"Withdraw from source:<br/>1 row changed?"}
        D -->|"yes"| C{"Deposit to destination:<br/>1 row changed?"}
        C -->|"yes"| CM["COMMIT TRAN"]
        D -->|"no: THROW 50013"| X["CATCH:<br/>ROLLBACK, then THROW;"]
        C -->|"no: THROW 50014"| X
    end

    classDef committed fill:#d4edda,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef failed fill:#f8d7da,stroke:#c62828,stroke-width:2px,color:#b71c1c
    class CM committed
    class X failed
```

The parameter checks in `usp_TransferFunds` need no database data, so they run before the transaction starts. Inside the transaction, every failure (including any SQL error, such as a constraint violation) leads to the same place: a full rollback and an error for the caller.

## 5.3 Test a successful transfer

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Then call the procedure:

```sql
EXEC dbo.usp_TransferFunds
    @SourceAccountID = 1,
    @DestinationAccountID = 2,
    @Amount = 200.00;

SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

Expected balances: `800.00` and `700.00`.

## 5.4 Test a missing destination

The source update will succeed first. The procedure must undo it when the destination update affects zero rows.

```sql
EXEC dbo.usp_TransferFunds
    @SourceAccountID = 1,
    @DestinationAccountID = 999,
    @Amount = 100.00;
```

Error `50014` is expected. Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

The balances remain `800.00` and `700.00`: the withdrawal was undone.

## 5.5 Test insufficient funds

```sql
EXEC dbo.usp_TransferFunds
    @SourceAccountID = 1,
    @DestinationAccountID = 2,
    @Amount = 2000.00;
```

Error `50013` is expected. Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

Both balances remain unchanged.

The error number is what lets a caller react to **this** error. The call is the same; the `TRY/CATCH` around it is new:

```sql
BEGIN TRY
    EXEC dbo.usp_TransferFunds
        @SourceAccountID = 1,
        @DestinationAccountID = 2,
        @Amount = 2000.00;

    PRINT 'Transfer completed.';
END TRY
BEGIN CATCH
    IF ERROR_NUMBER() = 50013 -- NEW: react to one specific error
        PRINT 'Not enough money in the source account.';
    ELSE
        THROW;                -- any other error goes on to the caller
END CATCH;
```

The output is `Not enough money in the source account.` With `@DestinationAccountID = 999`, the same block would pass error `50014` on with `THROW;`.

## 5.6 Verify behavior, not only messages

| Test | Expected result | What to verify |
|---|---|---|
| Valid transfer | Success | Correct withdrawal and deposit; total unchanged |
| Missing destination | Error `50014` | Earlier withdrawal undone |
| Insufficient funds | Error `50013` | Neither balance changes |
| Zero or negative amount | Error `50011` | Neither balance changes |
| Same source and destination | Error `50012` | Neither balance changes |
| `NULL` parameter | Error `50010` | Neither balance changes |

> [!NOTE]
> An error message is only part of the result. Always inspect the final data and transaction count. A procedure that reports an error but leaves half the operation committed is still incorrect.

---

# 🟨 Part C – Going Deeper

Parts A and B cover what you need to write a correct transaction. Part C looks at less common tools (savepoints) and at what happens when transactions meet procedures (nesting and ownership).

---

# Section 6 – Savepoints: Undoing Part of a Transaction

A full `ROLLBACK` undoes the complete transaction. Sometimes we want to undo only the work done after a particular point.

A **savepoint** is a named marker inside an open transaction. Later, we can roll back to that marker: everything done after it is undone, and everything done before it is kept.

## 6.1 Create a savepoint

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Based on 2.2 and 2.3, predict what `ROLLBACK TRAN AfterFirstTransfer` will leave behind. Then run the steps below one after another, in the same window. The transaction stays open between the steps.

**Step 1 – Start the transaction, make the first transfer, and mark a savepoint.**

```sql
BEGIN TRAN;

-- First transfer: keep this one.
UPDATE dbo.BankAccount
SET Balance = Balance - 100.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 100.00
WHERE AccountID = 2;

SAVE TRAN AfterFirstTransfer; -- NEW: a point to return to
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 1 |

The savepoint marks this state inside the open transaction; it does not commit anything.

**Step 2 – Make the second transfer.**

```sql
-- Second transfer: we will cancel this one.
UPDATE dbo.BankAccount
SET Balance = Balance - 50.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 50.00
WHERE AccountID = 2;
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 850.00 |
| 2 | 650.00 |

Both transfers are visible inside the transaction.

**Step 3 – Roll back to the savepoint.**

```sql
ROLLBACK TRAN AfterFirstTransfer; -- NEW: undo only back to the savepoint
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 1 |

The second transfer is gone, the first one is still there — and the transaction is **still open**. A rollback to a savepoint does not end the transaction.

On a timeline, the savepoint is a point in time. `ROLLBACK TRAN AfterFirstTransfer` goes back to that point: everything after it is undone, everything before it is kept.

```text
time ───────────────────────────────────────────────────────────────────────────►
  BEGIN TRAN      Transfer 1      SAVE TRAN       Transfer 2      ROLLBACK TRAN
                  A −100.00       AfterFirst-     A −50.00        AfterFirst-
                  B +100.00       Transfer        B +50.00        Transfer
  ├───────────────────────────────────┼───────────────────────────────┤
                                      ◄───────────────────────────────┘
                  kept                  undone
```

**Step 4 – Commit.**

```sql
COMMIT TRAN;
```

Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 0 |

Only `COMMIT` (or a full `ROLLBACK`) ends the transaction. Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

The committed balances contain the first transfer only.

## 6.2 What a savepoint does not do

`SAVE TRAN` does not commit earlier work or start an independent transaction.

After `ROLLBACK TRAN AfterFirstTransfer`, the transaction is still open. We must still finish it with `COMMIT` or a full `ROLLBACK`.

If we replaced the final `COMMIT` with a full `ROLLBACK`, both transfers would be undone; 6.3 shows this.

> [!NOTE]
> This example deliberately cancels valid work. Recovering from an actual SQL error using a savepoint is more complicated: some errors leave the transaction unable to commit, and a savepoint cannot repair that state. The main error-handling pattern in this lab rolls back the entire business operation.

## 6.3 A full rollback removes work recorded before the savepoint too

A savepoint only protects work from a **partial** rollback. It does not protect that work from a **full** rollback.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Steps 1 and 2 are the same as in 6.1; only Step 3 is different.

**Step 1 – Start the transaction, make the first transfer, and mark a savepoint.**

```sql
BEGIN TRAN;

-- First transfer.
UPDATE dbo.BankAccount
SET Balance = Balance - 100.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 100.00
WHERE AccountID = 2;

SAVE TRAN AfterFirstTransfer;
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

**Step 2 – Make the second transfer.**

```sql
-- Second transfer.
UPDATE dbo.BankAccount
SET Balance = Balance - 50.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 50.00
WHERE AccountID = 2;
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 850.00 |
| 2 | 650.00 |

**Step 3 – Roll back the whole transaction.** This time, use no savepoint name:

```sql
ROLLBACK TRAN; -- NEW: full rollback, no savepoint name
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 1000.00 |
| 2 | 500.00 |

Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 0 |

Both transfers are gone, and the transaction is over.

Compare this with 6.1: there, `ROLLBACK TRAN AfterFirstTransfer` undid only the second transfer, and the subsequent `COMMIT` kept the first one. Here, `ROLLBACK TRAN` with no savepoint name is a **full** rollback: it undoes everything in the transaction, including the work recorded before the savepoint existed.

A savepoint marks a point for a partial rollback. It does not create a boundary that a full rollback must respect. The number of savepoints inside a transaction has no effect on what a full `ROLLBACK` undoes.

## 6.4 Rolling back to an earlier savepoint invalidates later ones

A transaction can contain several savepoints. Rolling back to an earlier one also discards any savepoint defined after it.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

The demo starts like 6.1, adds a third transfer with a second savepoint, rolls back to the **first** savepoint, tries to roll back to the second one, and finally finishes the transaction. Run the steps one after another, in the same window.

**Step 1 – Start the transaction, make the first transfer, and mark the first savepoint.**

```sql
BEGIN TRAN;

-- First transfer.
UPDATE dbo.BankAccount
SET Balance = Balance - 100.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 100.00
WHERE AccountID = 2;

SAVE TRAN AfterFirstTransfer;
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

**Step 2 – Make the second transfer and mark a second savepoint.**

```sql
-- Second transfer.
UPDATE dbo.BankAccount
SET Balance = Balance - 50.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 50.00
WHERE AccountID = 2;

SAVE TRAN AfterSecondTransfer; -- NEW: a second savepoint
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 850.00 |
| 2 | 650.00 |

**Step 3 – Make a third transfer.**

```sql
-- NEW: third transfer.
UPDATE dbo.BankAccount
SET Balance = Balance - 25.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 25.00
WHERE AccountID = 2;
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 825.00 |
| 2 | 675.00 |

**Step 4 – Roll back to the first savepoint.**

```sql
ROLLBACK TRAN AfterFirstTransfer;
```

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 1 |

The second and third transfers are gone; the transaction is still open.

**Step 5 – Try to roll back to the second savepoint.**

```sql
-- AfterSecondTransfer was defined after AfterFirstTransfer.
ROLLBACK TRAN AfterSecondTransfer;
```

The statement fails:

```text
Msg 6401: Cannot roll back AfterSecondTransfer. No transaction or savepoint of that name was found.
```

Rolling back to `AfterFirstTransfer` in Step 4 undid everything after it, **including the savepoint `AfterSecondTransfer`**. That savepoint no longer exists.

```text
time ─────────────────────────────────────────────────────────────────────────────────────────►
  BEGIN TRAN   Transfer 1   SAVE TRAN    Transfer 2   SAVE TRAN    Transfer 3   ROLLBACK TRAN
               A −100.00    AfterFirst-  A −50.00     AfterSecond- A −25.00     AfterFirst-
               B +100.00    Transfer     B +50.00     Transfer     B +25.00     Transfer
  ├─────────────────────────────┼───────────────────────────────────────────────────┤
                                ◄───────────────────────────────────────────────────┘
               kept               undone
```

The savepoint `AfterSecondTransfer` lies in the undone part, so it is removed as well.

The error affects only this statement. Check the open transactions:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;
```

| OpenTransactionCount |
|---:|
| 1 |

Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| AccountID | Balance |
|---|---:|
| 1 | 900.00 |
| 2 | 600.00 |

Nothing has changed since Step 4: the transaction is still open, and the first transfer is still in it.

**Step 6 – Finish the transaction.**

The failed rollback does not end the transaction, so we must still finish it. Undo everything with a full rollback:

```sql
ROLLBACK TRAN;
```

Check the open transactions and the balances:

```sql
SELECT @@TRANCOUNT AS OpenTransactionCount;

SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

| OpenTransactionCount |
|---:|
| 0 |

| AccountID | Balance |
|---|---:|
| 1 | 1000.00 |
| 2 | 500.00 |

> [!NOTE]
> With `SET XACT_ABORT ON` (3.3), error 6401 would have rolled back the whole transaction by itself, and Step 6 would find `@@TRANCOUNT` already at `0`.

**Check your understanding**

1. After `ROLLBACK TRAN AfterFirstTransfer` in 6.1, what is `@@TRANCOUNT`, and what must you still do?
2. A transaction contains a savepoint, and you run `ROLLBACK TRAN` without a name. What is left of the work done before the savepoint?
3. Why did `ROLLBACK TRAN AfterSecondTransfer` fail in 6.4?
4. After the error in Step 5 of 6.4, was the transaction still open? What did we still have to do?

<details>
<summary>Show answers</summary>

1. It is still `1`: the transaction is open. You must finish it with `COMMIT` or a full `ROLLBACK`.
2. Nothing. A full rollback undoes the whole transaction and ignores savepoints.
3. Rolling back to the earlier savepoint, `AfterFirstTransfer`, also removed every savepoint defined after it.
4. Yes. The error affected only the failed `ROLLBACK` statement: `@@TRANCOUNT` was still `1`, and the first transfer was still in the transaction. We had to finish it with `COMMIT` or a full `ROLLBACK`.

</details>

---

# Section 7 – What ROLLBACK Does Not Undo

`ROLLBACK` undoes transactional changes to table data. It is not a universal undo button for everything that happened while the transaction was open.

## 7.1 IDENTITY values

**Step 1 – Create a separate demonstration table.**

```sql
CREATE TABLE dbo.Note
(
    NoteID int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Note PRIMARY KEY,
    NoteText nvarchar(100) NOT NULL
);
```

**Step 2 – Insert a committed note.**

```sql
INSERT INTO dbo.Note (NoteText)
VALUES (N'First committed note');
```

Check the notes:

```sql
SELECT NoteID, NoteText
FROM dbo.Note
ORDER BY NoteID;
```

| NoteID | NoteText |
|---:|---|
| 1 | First committed note |

**Step 3 – Insert a note inside a transaction.**

```sql
BEGIN TRAN;

INSERT INTO dbo.Note (NoteText)
VALUES (N'This note will be rolled back');
```

Check the notes:

```sql
SELECT NoteID, NoteText
FROM dbo.Note
ORDER BY NoteID;
```

| NoteID | NoteText |
|---:|---|
| 1 | First committed note |
| 2 | This note will be rolled back |

**Step 4 – Roll back.**

```sql
ROLLBACK TRAN;
```

Check the notes:

```sql
SELECT NoteID, NoteText
FROM dbo.Note
ORDER BY NoteID;
```

| NoteID | NoteText |
|---:|---|
| 1 | First committed note |

The row with ID `2` is gone.

**Step 5 – Insert the next committed note.**

```sql
INSERT INTO dbo.Note (NoteText)
VALUES (N'Next committed note');
```

Check the notes:

```sql
SELECT NoteID, NoteText
FROM dbo.Note
ORDER BY NoteID;
```

| NoteID | NoteText |
|---:|---|
| 1 | First committed note |
| 3 | Next committed note |

The new note gets ID `3`, not `2`. On the first run against this newly created table, the final IDs are `1` and `3`: the row with ID `2` was rolled back, but its allocated identity value was consumed.

`IDENTITY` generates identifiers; it does not guarantee a gap-free sequence. Rollbacks, failed inserts, and other events can leave gaps. Do not use the largest identity value as a row count.

## 7.2 Variables and the outside world

Two more things stay as they are after a rollback:

- **T-SQL variables.** A value assigned to a variable inside a transaction keeps that value after `ROLLBACK`.
- **Actions outside the database.** An email that was sent or an external API that was called is not recalled by a database rollback.

This is one reason to keep a transaction focused on database work: do not send an email or call an external service while the transaction is still open.

---

# Section 8 – @@TRANCOUNT and Nested Transactions

`@@TRANCOUNT` reports the transaction nesting count for the **current connection**. Nesting looks like an exotic case, but it happens every time a procedure that starts its own transaction is called inside another transaction — the topic of Section 9.

## 8.1 How the counter changes

| Statement | Effect on `@@TRANCOUNT` |
|---|---|
| `BEGIN TRAN` | Adds `1` |
| `COMMIT TRAN` | Subtracts `1` |
| Full `ROLLBACK TRAN` | Resets it to `0` |
| `SAVE TRAN SavepointName` | No change |
| `ROLLBACK TRAN SavepointName` | No change |

```sql
SELECT @@TRANCOUNT AS BeforeBegin;       -- 0

BEGIN TRAN;
SELECT @@TRANCOUNT AS AfterFirstBegin;   -- 1

    BEGIN TRAN;
    SELECT @@TRANCOUNT AS AfterSecondBegin; -- 2

    COMMIT TRAN;
    SELECT @@TRANCOUNT AS AfterInnerCommit; -- 1

COMMIT TRAN;
SELECT @@TRANCOUNT AS AfterOuterCommit;  -- 0
```

The savepoint rows were already visible in [6.1](#61-create-a-savepoint): `@@TRANCOUNT` stayed `1` after `SAVE TRAN` and after `ROLLBACK TRAN AfterFirstTransfer`, and dropped to `0` only at `COMMIT`.

## 8.2 An inner COMMIT does not independently commit

SQL Server does not provide independently committable nested transactions.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Run this complete example:

```sql
BEGIN TRAN;

    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance - 100.00
    WHERE AccountID = 1;

    UPDATE dbo.BankAccount
    SET Balance = Balance + 100.00
    WHERE AccountID = 2;

    COMMIT TRAN;

    SELECT @@TRANCOUNT AS AfterInnerCommit; -- 1

ROLLBACK TRAN;

SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

The original balances, `1000.00` and `500.00`, are restored.

The inner `COMMIT` reduced the counter from `2` to `1`. The changes were still part of the outer transaction and could be undone.

**An inner `COMMIT` does not make its changes independent of the outer transaction. Only the outermost successful `COMMIT` completes the transaction.**

## 8.3 Full rollback is different

```sql
BEGIN TRAN;
    BEGIN TRAN;
        SELECT @@TRANCOUNT AS BeforeRollback; -- 2

        ROLLBACK TRAN;

SELECT @@TRANCOUNT AS AfterRollback; -- 0
```

A full rollback ends the entire transaction, regardless of nesting depth. There is no remaining outer transaction to commit.

> [!IMPORTANT]
> **There is only one transaction.** `@@TRANCOUNT` counts how many times `BEGIN TRAN` was called:
> - an inner `BEGIN TRAN` only raises the counter;
> - an inner `COMMIT` only lowers it — nothing is confirmed, and the locks stay;
> - only the `COMMIT` that brings the counter to `0` confirms the transaction;
> - a full `ROLLBACK` undoes everything and sets the counter to `0` at any depth.
>
> `COMMIT` acts only at the outermost level; `ROLLBACK` acts at all levels at once. That asymmetry is why Section 9 asks: who manages the transaction?

**Check your understanding**

Predict the final counter for each sequence. Each sequence starts at `0`.

| Sequence | Final `@@TRANCOUNT` |
|---|---|
| `BEGIN TRAN; COMMIT;` | ? |
| `BEGIN TRAN; BEGIN TRAN; COMMIT;` | ? |
| `BEGIN TRAN; BEGIN TRAN; ROLLBACK;` | ? |
| `BEGIN TRAN; SAVE TRAN S1; ROLLBACK TRAN S1;` | ? |

<details>
<summary>Show answers</summary>

The values are **0, 1, 0, and 1**.

The second and fourth sequences leave a transaction open. If you run them, finish those transactions before continuing.

</details>

---

# Section 9 – Who Manages the Transaction?

A transaction can be managed by the procedure or by its caller. The important question is: **which code owns the complete business operation?**

[Lab 7 – CRUD Operations](lab07-crud-operations.md), Section 5.3, asked the same ownership question about `TRY/CATCH` placement — inside a procedure or at its caller. Here it returns for transactions, and the stakes are higher: the wrong choice does not just mis-handle an error message, it can commit or roll back the wrong amount of work.

## 9.1 The procedure manages the transaction

Our transfer procedure represents one complete operation. It starts a transaction, performs the work, and commits or rolls back. You have already used it this way in 5.3–5.5.

This is convenient when one call corresponds to the entire operation.

## 9.2 The caller manages the transaction

An application or another procedure may need to combine several operations into one transaction.

Here is a small helper procedure with no transaction commands:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_ChangeBalance
    @AccountID int,
    @Change decimal(12, 2)
AS
BEGIN
    IF @Change IS NULL
        THROW 50020, 'Balance change is required.', 1;

    UPDATE dbo.BankAccount
    SET Balance = Balance + @Change
    WHERE AccountID = @AccountID;

    IF @@ROWCOUNT <> 1
        THROW 50021, 'Account does not exist.', 1;
END;
GO
```

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

The caller groups two calls:

```sql
BEGIN TRY
    BEGIN TRAN;

    EXEC dbo.usp_ChangeBalance
        @AccountID = 1, @Change = -100.00;

    EXEC dbo.usp_ChangeBalance
        @AccountID = 2, @Change = 100.00;

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;

SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

Expected balances: `900.00` and `600.00`.

The helper participates in the caller's transaction without starting its own. That only matters when something fails. Run the same block again, but let the second call fail. The block is the same as above, except for the account ID in the second call:

```sql
BEGIN TRY
    BEGIN TRAN;

    EXEC dbo.usp_ChangeBalance
        @AccountID = 1, @Change = -100.00;

    EXEC dbo.usp_ChangeBalance
        @AccountID = 999, @Change = 100.00; -- NEW: account does not exist

    COMMIT TRAN;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;
END CATCH;
```

Error `50021` is expected. Check the balances:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

The balances are still `900.00` and `600.00`. The first call had already withdrawn from Account A, but the caller's rollback undid it. Without the caller's transaction, each call would run in autocommit mode, and the withdrawal would stay.

This helper illustrates transaction ownership. It is a low-level building block: it does not itself enforce a complete transfer or preserve the combined account balance.

## 9.3 An outer transaction wraps our transfer procedure

What happens when the caller starts a transaction and then calls `usp_TransferFunds` ([5.2](#52-create-the-procedure)), which starts its own? Predict the final balances, then run the demo.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Then run this complete block:

```sql
BEGIN TRAN; -- count: 0 -> 1

EXEC dbo.usp_TransferFunds
    @SourceAccountID = 1,
    @DestinationAccountID = 2,
    @Amount = 100.00;

-- The procedure's BEGIN changed 1 -> 2.
-- Its COMMIT changed 2 -> 1.
SELECT @@TRANCOUNT AS AfterProcedure; -- 1

SELECT AccountID, Balance AS InsideOuterTransaction
FROM dbo.BankAccount
ORDER BY AccountID;

ROLLBACK TRAN; -- count: 1 -> 0

SELECT AccountID, Balance AS AfterOuterRollback
FROM dbo.BankAccount
ORDER BY AccountID;
```

The final balances are `1000.00` and `500.00`.

The procedure returned successfully, but its inner `COMMIT` did not independently confirm the transfer. The caller's rollback undid it. Follow `@@TRANCOUNT` in the diagram:

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as usp_TransferFunds
    Note over C: BEGIN TRAN<br>@@TRANCOUNT 0 → 1
    C->>P: EXEC
    Note over P: BEGIN TRAN<br>@@TRANCOUNT 1 → 2
    Note over P: withdrawal and deposit
    Note over P: COMMIT<br>@@TRANCOUNT 2 → 1<br>nothing is confirmed yet
    P-->>C: returns successfully
    rect rgb(248, 215, 218)
    Note over C: ROLLBACK<br>@@TRANCOUNT 1 → 0<br>the transfer is undone
    end
```

Only the outermost `COMMIT` confirms anything, and any full `ROLLBACK` ends the whole transaction.

## 9.4 A rollback inside a procedure can undo the caller's work

9.3 showed that the procedure's `COMMIT` confirms nothing inside the caller's transaction. Now the opposite: what happens when the procedure **fails** inside the caller's transaction? Its `CATCH` block runs a full `ROLLBACK` — and a full rollback cannot stop at the procedure's own changes.

This time the caller first renames Account A, its own work, and then calls the procedure with a destination that does not exist. Predict: after the error, what is Account A called?

The balances are still `1000.00` and `500.00` after 9.3, so no reset is needed.

```sql
BEGIN TRY
    BEGIN TRAN; -- count: 0 -> 1

    -- Earlier work belonging to the caller.
    UPDATE dbo.BankAccount
    SET AccountName = N'Temporary account name'
    WHERE AccountID = 1;

    -- The procedure withdraws from the source, then finds no destination.
    -- Inside it: BEGIN 1 -> 2, THROW 50014, ROLLBACK 2 -> 0.
    EXEC dbo.usp_TransferFunds
        @SourceAccountID = 1,
        @DestinationAccountID = 999,
        @Amount = 100.00;

    COMMIT TRAN; -- never reached
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0          -- count is already 0,
        ROLLBACK TRAN;          -- so this is skipped

    THROW;                      -- passes on error 50014
END CATCH;
```

Error `50014` is expected. Check the accounts:

```sql
SELECT AccountID, AccountName, Balance
FROM dbo.BankAccount
ORDER BY AccountID;
```

Account A is still named `Account A`, and the balances are `1000.00` and `500.00`. **Both** changes are gone: the procedure's withdrawal and the caller's rename. The `ROLLBACK` ran inside the procedure, but it undid the caller's work too. The whole sequence:

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as usp_TransferFunds
    participant A as Account 1
    Note over C: BEGIN TRAN<br>@@TRANCOUNT 0 → 1
    C->>A: UPDATE name (the caller's own work)
    C->>P: EXEC (destination 999)
    Note over P: BEGIN TRAN<br>@@TRANCOUNT 1 → 2
    P->>A: UPDATE balance − 100.00
    Note over P: destination not found<br>THROW 50014
    rect rgb(248, 215, 218)
    P->>A: CATCH: ROLLBACK, @@TRANCOUNT 2 → 0
    Note over A: withdrawal undone<br>AND name undone
    end
    P-->>C: error 50014
    Note over C: CATCH: @@TRANCOUNT is 0<br>no ROLLBACK, only THROW
```

Step by step:

1. **Inside the procedure**, `THROW 50014` sends execution to the procedure's `CATCH`. There, `@@TRANCOUNT` is `2`, and `ROLLBACK TRAN` sets it to `0`. A full rollback undoes everything since the **first** `BEGIN TRAN` — the caller's — so the rename is undone together with the withdrawal.
2. The procedure passes error `50014` on with `THROW;`.
3. **In the caller**, `CATCH` finds `@@TRANCOUNT` already at `0`. The `IF @@TRANCOUNT > 0` check skips the `ROLLBACK`, and `THROW;` passes error `50014` on.

Step 3 is the case the `IF @@TRANCOUNT > 0` check from Section 3 exists for. Without it, the caller's `ROLLBACK` would fail with error 3903 (*"The ROLLBACK TRANSACTION request has no corresponding BEGIN TRANSACTION"*). The caller would then see error 3903 first, and the real reason, error `50014`, would be hidden behind it. With `SET XACT_ABORT ON`, it would be even worse: error 3903 ends the batch before `THROW` runs, so error `50014` would never reach the caller.

**A procedure's full `ROLLBACK` is not limited to the statements inside that procedure. It ends the entire current transaction.** For this lab's transfer procedure, a failure means the complete enclosing operation fails. A caller must not continue toward a commit after that failure.

## 9.5 Choose one owner

9.3 and 9.4 show what happens when the caller and the procedure both manage the same transaction: the procedure's `COMMIT` confirms nothing, and its `ROLLBACK` undoes the caller's work. The cure is a simple convention: **for each operation, exactly one side owns the transaction.**

| Owner | Use it when… | The owner… | The other side… |
|---|---|---|---|
| Procedure (9.1, Section 5) | One procedure performs the complete operation | Starts the transaction and commits or rolls it back | Calls the procedure outside a transaction |
| Caller (9.2) | Several calls form one larger operation | Starts the transaction and commits or rolls it back | Has no `BEGIN`, `COMMIT`, or `ROLLBACK`; reports errors with `THROW` |

A procedure that can work both ways, alone or inside a caller's transaction, needs a more careful contract; that is beyond the scope of this lab.

**Check your understanding**

1. In 9.2, the helper procedure has no transaction commands. What undid the first withdrawal when the second call failed?
2. In 9.3, `usp_TransferFunds` committed and returned successfully. Why are the balances back at `1000.00` and `500.00`?
3. In 9.4, the caller's rename was undone. Which `ROLLBACK` undid it?
4. Why does the caller's `CATCH` in 9.4 need `IF @@TRANCOUNT > 0`?

<details>
<summary>Show answers</summary>

1. The caller's `ROLLBACK`. Both calls ran inside the caller's transaction.
2. The procedure's `COMMIT` only lowered `@@TRANCOUNT` from `2` to `1`. The caller's `ROLLBACK` then undid the whole transaction.
3. The procedure's `ROLLBACK` in its own `CATCH`. A full rollback ends the entire transaction, including the work the caller did before the call.
4. `@@TRANCOUNT` is already `0`. A `ROLLBACK` would raise error 3903, which would end the batch and hide the real error, `50014`.

</details>

---

# 🟪 Part D – Under the Hood (Theory)

Parts A–C showed how to write transactions. Part D explains how SQL Server keeps their promises after a crash.

---

# Section 10 – How SQL Server Keeps A and D: the Transaction Log

> [!NOTE]
> **Theory section.** Nothing here changes how you write a transaction. The only code to run is the optional look into the real log at the end of 10.2. Sections 10.1–10.5 are the core ideas; 10.6–10.9 are optional depth.

Sections 1–9 relied on two of the ACID promises from 1.4: **atomicity** (`ROLLBACK` undoes everything) and **durability** (`COMMIT` is permanent). This section explains how SQL Server keeps them, even if the server stops unexpectedly.

The section builds on the data pages and buffer pool from Lab 5. It uses a **simplified model**: the real log format and recovery algorithm contain more detail, but they follow the same rules.

## 10.1 The missing link: memory is not permanent storage

Recall the buffer pool from Lab 5. SQL Server reads data pages into memory and performs changes there. A modified page is called a **dirty page**. In this context, *dirty* means modified in memory and not yet written back to its data file.

Memory is fast, but its contents can be lost if the server crashes or loses power. If a changed page exists only in memory, how can SQL Server promise that a committed change will survive?

The answer is the **transaction log**.

SQL Server keeps both data pages and log records in memory, and writes them to separate files. Follow one change:

![An UPDATE changes a page in the buffer pool and writes a log record to the log buffer, both in memory. First, the log records are flushed to the log file; later, the modified page is written to the data file.](../images/lab09/log-first-data-later.svg)

The numbers show the order: the log records reach durable storage **first**; the modified data page may follow **later**. Section 10.3 states the exact rule.

| Component | Location | Purpose |
|---|---|---|
| Buffer pool | RAM | Holds data pages, including modified pages |
| Log buffer | RAM | Temporarily holds generated log records before they are flushed |
| Data files | Durable storage | Store table and index pages |
| Transaction log file | Durable storage | Stores log records used for recovery |

A database has at least one data file and one log file. Common extensions are `.mdf` for the primary data file, `.ndf` for additional data files, and `.ldf` for log files. A record in the **log buffer** is still in memory; a **log flush** writes it to durable storage.

## 10.2 Follow one transfer into the log

What does SQL Server actually write into the log? Take the familiar transfer of `200.00` from account A to account B:

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance - 200.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 200.00
WHERE AccountID = 2;

COMMIT TRAN;
```

Each statement adds a record to the log, in the order the statements run. Call this transaction T1. In simplified form, its log looks like this:

```text
time ────────────────────────────────────────────────────────────►
            1              2              3              4
     ┌──────────────┬──────────────┬──────────────┬──────────────┐
Log  │   T1 Begin   │ T1 Change A  │ T1 Change B  │  T1 Commit   │
     │              │ old 1000.00  │ old  500.00  │              │
     │              │ new  800.00  │ new  700.00  │              │
     └──────────────┴──────────────┴──────────────┴──────────────┘

REDO                       ├──────────────►   new values: A, then B
UNDO        ◄─────────────────────────────┤   old values: B, then A, stop at Begin
```

The key point: every change record stores **both** values. Each value serves one direction of recovery:

- **Old value → UNDO.** To roll T1 back, SQL Server reads its records from right to left and puts back the old values: B to `500.00`, then A to `1000.00`. It stops at `T1 Begin`, the start of the transaction.
- **New value → REDO.** If T1 committed but its changed pages never reached the data file before a crash, SQL Server reads the records from left to right and applies the new values again: A to `800.00`, B to `700.00`.

Sections 10.4 and 10.5 follow each direction in turn.

The transaction log is not an audit trail: it does not record who performed a business action or why.

### Optional: look at the real log

The picture above is simplified, but the real log is close to it. SQL Server can show its log records with the function `sys.fn_dblog`. It is undocumented and meant for diagnostics. It only reads the log, so it is safe here, but it is not a tool for everyday production work.

Reset the balances:

```sql
UPDATE dbo.BankAccount
SET Balance = 1000.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = 500.00
WHERE AccountID = 2;
```

Run the transfer. This time the transaction has a name, `Transfer200`, so we can find its records in the log:

```sql
BEGIN TRAN Transfer200;  -- NEW: a named transaction

UPDATE dbo.BankAccount
SET Balance = Balance - 200.00
WHERE AccountID = 1;

UPDATE dbo.BankAccount
SET Balance = Balance + 200.00
WHERE AccountID = 2;

COMMIT TRAN;
```

Read the log records of that transaction:

```sql
SELECT [Current LSN], Operation, AllocUnitName,
       [RowLog Contents 0] AS OldBytes,
       [RowLog Contents 1] AS NewBytes
FROM sys.fn_dblog(NULL, NULL)
WHERE [Transaction ID] IN
      (SELECT [Transaction ID]
       FROM sys.fn_dblog(NULL, NULL)
       WHERE [Transaction Name] = 'Transfer200');
```

Example result (your LSN values will differ):

| Current LSN | Operation | AllocUnitName | OldBytes | NewBytes |
|---|---|---|---|---|
| 0000002C:00000220:0001 | LOP_BEGIN_XACT | NULL | NULL | NULL |
| 0000002C:00000220:0002 | LOP_MODIFY_ROW | dbo.BankAccount.PK_BankAccount | 0xA086 | 0x8038 |
| 0000002C:00000220:0003 | LOP_MODIFY_ROW | dbo.BankAccount.PK_BankAccount | 0x50C300 | 0x701101 |
| 0000002C:00000220:0004 | LOP_COMMIT_XACT | NULL | NULL | NULL |

- The four records match the timeline: **Begin**, **Change A**, **Change B**, **Commit**.
- `Current LSN` is the **Log Sequence Number**, the position of a record in the log. It only grows.
- Each `LOP_MODIFY_ROW` record stores the **old** bytes (for UNDO) and the **new** bytes (for REDO).

If you run the transfer more than once, the query shows every transaction named `Transfer200` that is still in the log.

**For the curious: reading the bytes.** The bytes are the real balances, written in **hexadecimal**: the prefix `0x` marks a binary value, and every two characters are one byte. Three steps turn them into a balance:

1. **Reverse the bytes.** SQL Server stores a number with its lowest byte first.
2. **Convert the hexadecimal number to decimal.**
3. **Divide by 100.** A `decimal(12, 2)` is stored as a whole number of hundredths.

For account 2:

| Step | Old value | New value |
|---|---|---|
| Bytes in the log | `0x50C300` | `0x701101` |
| Bytes in reverse order | `00 C3 50` | `01 11 70` |
| As one hexadecimal number | `0x00C350` | `0x011170` |
| In decimal | 50000 | 70000 |
| ÷ 100 | **500.00** | **700.00** |

SQL Server can do step 2 for you:

```sql
SELECT CONVERT(int, 0x00C350) AS OldValue,  -- 50000
       CONVERT(int, 0x011170) AS NewValue;  -- 70000
```

For account 1, only the two bytes that changed are logged: `A086` becomes `8038`. The third byte, `01`, is the same in both values. The full numbers are `0x0186A0` = 100000 (`1000.00`) and `0x013880` = 80000 (`800.00`).

## 10.3 Write-ahead logging: which information must be written first?

Two rules decide what must reach the log file first:

1. **Write-Ahead Logging (WAL):** a changed data page may be written to its data file only after the log record describing that change is durable.
2. **Fully durable commit:** SQL Server reports a successful commit only after the transaction's log records, including its commit record, are durable.

On the timeline of the transfer:

```text
time ─────────────────────────────────────────────────────────────────────►

                  1              2              3              4
           ┌──────────────┬──────────────┬──────────────┬──────────────┐
Log file   │   T1 Begin   │ T1 Change A  │ T1 Change B  │  T1 Commit   │
(.ldf)     └──────────────┴──────────────┴──────────────┴──────────────┘
                                        ①│                            ②│
                                         ▼                             ▼
Data file                        page A may be written         COMMIT OK to client;
(.mdf)                           (even before COMMIT)          pages A, B later
```

- **①** As soon as record 2 is in the log file, the page with account A may be written, even though T1 has not committed yet. If T1 later rolls back, the old value in record 2 is there to undo it.
- **②** As soon as record 4 is in the log file, the client gets "COMMIT OK". The changed pages can stay in memory and be written later; records 2 and 3 hold the new values needed to redo them.

> [!IMPORTANT]
> **COMMIT does not have to write every changed data page immediately.** The durable log provides the information needed to recover the confirmed operation.
>
> Conversely, finding a change in a data file does not prove that its transaction committed.

## 10.4 ROLLBACK and UNDO: restore the previous values

Suppose both account updates have run, but the operation is cancelled before commit.

The balances visible inside our session are now `800.00` and `700.00`. A full rollback must restore `1000.00` and `500.00`.

SQL Server follows the transaction's log records backward and puts back the old values:

```text
time ─────────────────────────────────────────────►
            1              2              3
     ┌──────────────┬──────────────┬──────────────┐
Log  │   T1 Begin   │ T1 Change A  │ T1 Change B  │   no COMMIT
     │              │ old 1000.00  │ old  500.00  │
     │              │ new  800.00  │ new  700.00  │
     └──────────────┴──────────────┴──────────────┘
                            ▲              ▲
                            │              │
                      2nd: A = 1000  1st: B = 500

UNDO        ◄─────────────────────────────┤   old values: B, then A, stop at Begin
```

First the later change is undone, account B from `700.00` back to `500.00`; then the earlier one, account A from `800.00` back to `1000.00`.

The final outcome illustrates **Atomicity**: neither update remains.

If a crash happens after only the first update, recovery must undo that incomplete transaction's effects. The second update never happened, so there is no second update to undo.

## 10.5 COMMIT, a crash, and REDO: preserve the confirmed operation

Now the transfer finishes: both updates run, the commit record reaches the log file, and SQL Server reports a successful commit. Then the server crashes before the changed data pages have been written to the data file.

Memory is lost, but the log file survives. During recovery, SQL Server reads the committed transaction's records forward and writes the new values again:

```text
time ────────────────────────────────────────────────────────────►
            1              2              3              4
     ┌──────────────┬──────────────┬──────────────┬──────────────┐
Log  │   T1 Begin   │ T1 Change A  │ T1 Change B  │  T1 Commit   │  ✗ CRASH
     │              │ old 1000.00  │ old  500.00  │              │    RAM lost, pages
     │              │ new  800.00  │ new  700.00  │              │    not yet written
     └──────────────┴──────────────┴──────────────┴──────────────┘
                            │              │
                            ▼              ▼
                      1st: A = 800   2nd: B = 700

REDO                       ├──────────────►   new values: A, then B
```

First account A gets `800.00` again, then account B gets `700.00`. If a page already contains the change, SQL Server skips that record.

The confirmed transfer survives the crash. This illustrates **Durability**.

> [!IMPORTANT]
> **REDO does not mean calling the transfer procedure again.** Recovery uses the log to restore the required page changes. It must not subtract another `200.00` from the recovered balance.

## 10.6 Several transactions share the log

A database normally has many transactions. Their log records can be interleaved in the same log stream.

For example, transaction T1 can begin first, while another transaction T2 finishes first. Each transaction has its own row at the top; all their records end up in **one** log, in the order they happen (bottom row):

```text
Log order      1          2          3          4          5          6          7
T1             ●──────────●────────────────────────────────●─────────────────────●
T2                                   ●──────────●─────────────────────●
               │          │          │          │          │          │          │
               ▼          ▼          ▼          ▼          ▼          ▼          ▼
          ┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
Log       │ T1 Begin │ T1 Chg A │ T2 Begin │ T2 Chg X │ T1 Chg B │T2 Commit │T1 Commit │
          └──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

T1 begins first, but T2 commits first. Every record carries its transaction's identifier, and it also remembers where the **previous record of the same transaction** is — the lines in the top rows. If T1 had to be rolled back before its commit, SQL Server would follow T1's chain backward, 5 → 2 → 1, and skip T2's records.

This explains two important points:

- Undoing T1 does not mean undoing every later record in the whole database log.
- SQL Server can identify T1's changes separately from T2's changes.

Now suppose T1 is rolled back instead of committed. SQL Server follows T1's chain backward and undoes its changes in reverse order: first the change to B (record 5), then the change to A (record 2). Nothing is erased from the log. Each undo step is written as a **new** log record, and the rollback ends with its own record:

```text
           1            2            3            4            5            6            7            8            9
T1         ●────────────●──────────────────────────────────────●─────────────────────────●────────────●────────────●
T2                                   ●────────────●─────────────────────────●
           │            │            │            │            │            │            │            │            │
           ▼            ▼            ▼            ▼            ▼            ▼            ▼            ▼            ▼
    ┌────────────┬────────────┬────────────┬────────────┬────────────┬────────────┬────────────┬────────────┬────────────┐
Log │  T1 Begin  │  T1 Chg A  │  T2 Begin  │  T2 Chg X  │  T1 Chg B  │ T2 Commit  │ T1 Undo B  │ T1 Undo A  │T1 Rollback │
    └────────────┴────────────┴────────────┴────────────┴────────────┴────────────┴────────────┴────────────┴────────────┘
```

The log only grows. Because the undo steps are logged too, SQL Server can complete a rollback even if the server crashes in the middle of it.

We are looking only at logging and recovery here. Which operations can proceed simultaneously, and when one session must wait, are questions for Lab 10.

## 10.7 Checkpoints help recovery

Over time, SQL Server writes dirty data pages to their files. A **checkpoint** coordinates page flushing and records recovery information, reducing the work needed after an unexpected shutdown.

A checkpoint is different from a commit:

| COMMIT | Checkpoint |
|---|---|
| Completes a transaction when it is the outermost successful commit | Helps manage page flushing and recovery work |
| Confirms the transaction's changes | Does not confirm every transaction currently open |
| Requires the necessary log records to be durable for fully durable completion | Writes recovery information and flushes dirty pages according to the checkpoint mechanism |

A checkpoint writes **all** dirty pages that exist at that moment to the data files — pages changed by committed transactions **and** pages changed by transactions that are still open:

![A checkpoint writes the dirty page of committed transaction T1 and the dirty page of uncommitted transaction T3 to the data file; a clean page is not written. The uncommitted change of T3 is now in the data file and must be undone if T3 never commits.](../images/lab09/checkpoint-writes-dirty-pages.svg)

Two consequences for recovery:

- Changes committed **before** the checkpoint are already in the data files, so they need no REDO.
- The data files can contain **uncommitted** changes. If their transaction never commits, recovery must undo them.

A transaction can begin before a checkpoint and still be active afterward. Relevant information before the checkpoint may therefore still be needed for recovery.

A checkpoint is not a backup, and it does not mean that all transactions have completed.

## 10.8 Recovery example: what happens to each transaction?

The following diagram shows five transactions, a checkpoint, and a later crash. Each bar starts when the transaction begins. Labels marked `COMMIT` indicate successful fully durable completion; labels marked `ACTIVE at crash` identify incomplete transactions. Read the labels rather than relying on colors, which depend on the GitHub theme.

```mermaid
%%{init: {'gantt': {'barHeight': 34, 'barGap': 10, 'fontSize': 18, 'sectionFontSize': 18, 'leftPadding': 120, 'topPadding': 60, 'gridLineStartPadding': 40}}}%%
gantt
    title Five transactions, a checkpoint, and a crash
    dateFormat HH:mm
    axisFormat %H:%M
    section Events
    Checkpoint          :milestone, cp, 09:03, 0m
    System crash        :crit, milestone, crash, 09:10, 0m
    section Transactions
    T1 - COMMIT at 09.02 :done, t1, 09:00, 2m
    T2 - COMMIT at 09.05 :done, t2, 09:01, 4m
    T3 - ACTIVE at crash :crit, t3, 09:02, 8m
    T4 - COMMIT at 09.08 :done, t4, 09:04, 4m
    T5 - ACTIVE at crash :crit, t5, 09:06, 4m
```

The clock times are illustrative. T3 and T5 end at the crash boundary because execution stops, not because they commit.

Before reading on, decide for each transaction: keep its changes, or undo them?

**Step 1 – Which transactions committed?** T1, T2 and T4 committed before the crash. Their changes must survive (**Durability**). T3 and T5 were still active, so their changes must disappear (**Atomicity**).

**Step 2 – What did the checkpoint write?** At 09:03, the checkpoint wrote every dirty page to the data file (10.7). That includes all changes of T1, and the changes T2 and T3 had made so far. T3 has not committed, yet some of its changes are already in the data file.

**Step 3 – REDO: what may be missing?** Changes that T2 and T4 made after the checkpoint may exist only in the log. Recovery therefore redoes from the checkpoint onward. We cannot tell exactly which pages are missing, because SQL Server can also write dirty pages between checkpoints.

**Step 4 – UNDO: what must disappear?** T3 and T5 never committed. Whatever of theirs reached the data file must be undone. For T3, something certainly did: the checkpoint wrote it. The checkpoint did not commit T3; it only wrote its pages.

In summary:

| | State at the crash | What the data file contains | Recovery |
|---|---|---|---|
| **T1** | Committed before the checkpoint | Everything: the checkpoint wrote its pages | Nothing to do |
| **T2** | Started before, committed after the checkpoint | Changes made before the checkpoint; later ones maybe not | **REDO** for its changes after the checkpoint |
| **T3** | Active; started before the checkpoint | Its **uncommitted** changes made before the checkpoint | **UNDO**: it never committed |
| **T4** | Started and committed after the checkpoint | Maybe nothing; its changes may be only in the log | **REDO** |
| **T5** | Active; started after the checkpoint | Maybe nothing, maybe a page written in the meantime | **UNDO** whatever reached the data file |

T3 shows why UNDO is needed after a crash too, not only for `ROLLBACK` (10.4): the checkpoint wrote changes that were never confirmed.

This example shows the required **outcome**. The real recovery algorithm (analysis, redo, undo) has more steps and is outside this lab.

## 10.9 A system crash is different from losing the storage

The examples above assume that the data and log storage remain usable after the server restarts.

| Failure | What is affected? | Response |
|---|---|---|
| Transaction rolled back | One transaction's work | UNDO from the log (10.4) |
| Server crash or power loss | Everything in memory; the files survive | REDO and UNDO from the log at restart (10.5, 10.8) |
| Disk lost or files corrupted | The data files, the log file, or both | Restore the last backup, then apply the log backups taken since then |

Backup and restore belong to SQL Server administration and are outside this lab.

If the disk with the log file fails, the log is lost too. That is why the log and data files (see [Lab 5](lab05-physical-storage.md)) are often kept on separate disks, and why the log does not replace backups.

> [!IMPORTANT]
> The log protects you from a crash. A backup protects you from losing the disk.

## 10.10 Check your understanding

1. Which ACID property explains all-or-nothing behavior?
2. Why is a log record in RAM insufficient for durability?
3. Must all changed data pages be written at commit?
4. Can an uncommitted change already be present in a data file?
5. What is the difference between UNDO and REDO?
6. Does REDO execute the bank transfer procedure again?
7. Does a checkpoint confirm active transactions?
8. Why must business logic still be correct inside a transaction?

<details>
<summary>Show answers</summary>

1. Atomicity.
2. RAM can be lost in a crash. The required log records must be durable for a fully durable commit.
3. No. Data pages may be written later, provided the logging rules are followed.
4. Yes. Its log information must be durable first so the change can be undone if necessary.
5. UNDO removes a transaction's effects; REDO reconstructs logged changes where recovery needs them.
6. No. Recovery works from log information, not by calling application procedures again.
7. No. A checkpoint helps page flushing and recovery; it does not commit active transactions.
8. Atomicity groups the specified changes. It cannot determine whether the operation implements the correct business rule.

</details>

---

# Section 11 – Common Mistakes and Final Review

## 11.1 Common mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Assuming one procedure call is one transaction | Its statements can commit separately | Define an explicit transaction where needed |
| Using `BEGIN/END` as if it were a transaction | It only groups code | Use `BEGIN TRAN` |
| Assuming every SQL error rolls back everything | Some errors affect only a statement | Use a clear transaction and error-handling pattern |
| Treating zero affected rows as automatic failure | SQL Server may report successful execution | Check `@@ROWCOUNT` and raise an error when required |
| Reading `@@ROWCOUNT` after unrelated statements | Its value may have changed | Check it immediately after the relevant operation |
| Catching an error and only printing a message | The caller may believe the operation succeeded | Roll back as required and propagate the error |
| Forgetting to finish a transaction | It keeps its locks and blocks other sessions | Make every path end with `COMMIT` or a full `ROLLBACK` |
| Checking first and changing later (`IF EXISTS`, then `UPDATE`) | Another session can change the data in between | Put the condition into the `UPDATE` and check `@@ROWCOUNT` |
| Leaving out `SET XACT_ABORT ON` | A cancelled query or timeout skips `CATCH` and leaves the transaction open | Start transactional code with `SET XACT_ABORT ON` |
| Expecting an inner `COMMIT` to be independent | An outer rollback can undo its changes | Understand the shared transaction boundary |
| Rolling back inside a procedure that runs in the caller's transaction | The full rollback also undoes the caller's work | Choose one owner for each operation (9.5) |
| Expecting savepoint rollback to close the transaction | The transaction stays open | Finish it explicitly |
| Expecting identity values to be gap-free | Allocations are not undone with the inserted rows | Treat IDs as identifiers |

## 11.2 Final questions

These questions connect the sections of the lab.

1. A transfer must never keep only one half, and the caller must always learn what went wrong. Which tools from Sections 2–4 work together for this, and what is each one responsible for?
2. Which failure from this lab would each of these miss: `TRY/CATCH` without a transaction; a transaction without `@@ROWCOUNT` checks; `TRY/CATCH` without `SET XACT_ABORT ON`?
3. `usp_TransferFunds` works correctly when called alone. What two surprises appear when a caller wraps it in its own transaction?
4. Compare a full `ROLLBACK`, a rollback to a savepoint, and an inner `COMMIT`: how does each change `@@TRANCOUNT`, and which one ends the transaction?
5. Does `@@TRANCOUNT > 0` tell us whether a transaction can still commit?
6. A `COMMIT` returned successfully, and a second later the server lost power. Why is the transfer still there after the restart, and what does SQL Server do to restore it?

<details>
<summary>Show answers</summary>

1. `BEGIN TRAN`/`COMMIT` set the boundary; `ROLLBACK` in `CATCH` protects the data; `THROW` informs the caller; `@@ROWCOUNT` with `THROW` and your own number turns a business failure into an error; `SET XACT_ABORT ON` covers a cancel or timeout that never reaches `CATCH`.
2. Without a transaction, the deposit stays after the withdrawal fails (1.3). Without `@@ROWCOUNT`, a transfer to a missing account commits (4.1). Without `XACT_ABORT`, a cancelled query leaves the transaction open (3.3).
3. Its `COMMIT` confirms nothing, so the caller's rollback undoes the transfer (9.3). Its `ROLLBACK` undoes the caller's own earlier work (9.4).
4. A full `ROLLBACK` sets the count to `0` and ends the transaction. A rollback to a savepoint does not change the count, and the transaction stays open. An inner `COMMIT` lowers the count by `1` and ends nothing.
5. No. It reports how many transactions are open, not whether the open transaction can still be committed. After an error with `XACT_ABORT ON`, the count is still above `0`, but the transaction can only be rolled back.
6. The commit record was in the log file before SQL Server reported success (10.3). At restart, SQL Server reads the log and redoes the committed changes with their new values (10.5).

</details>

---

# Key takeaways

- **A business operation can require several SQL statements.** Use a transaction when those changes must be kept or undone together — that is atomicity, the A in ACID.
- **`COMMIT` confirms; `ROLLBACK` undoes.** A savepoint allows partial rollback without closing the transaction.
- **ROLLBACK protects the data, THROW informs the caller.** A `CATCH` block that only rolls back hides the failure; it must also pass the error on.
- **`SET XACT_ABORT ON` covers what `CATCH` cannot.** A cancelled query or timeout never reaches `CATCH`; with `XACT_ABORT ON`, SQL Server rolls the transaction back itself.
- **Zero affected rows is not an error.** Check `@@ROWCOUNT` and raise an error yourself when a business rule is broken.
- **Check the condition where the change happens.** A condition inside the `UPDATE` leaves no gap for another session; a separate `IF EXISTS` check does.
- **Nested transactions share the final outcome.** An inner commit is not independent, and a full rollback can undo the caller's work.
- **One owner per operation.** Either the procedure or its caller starts, commits, and rolls back the transaction — never both.
- **Keep transactions short.** An open transaction holds its locks and blocks other sessions (Lab 10). Never leave one open while waiting for a user or a slow external call.
- **The transaction log supports recovery.** Committing a transaction is different from immediately writing every modified data page.

Back to the opening question: a transfer that subtracts from one account and adds to another must never keep only one half. The core tools in this lab — explicit transactions, `TRY/CATCH` with `THROW`, `@@ROWCOUNT`, and a clear transaction boundary — let us implement and verify that requirement. Part D explains how SQL Server preserves committed work after a crash.

**Looking ahead:** What happens if two sessions try to change the same data at the same time? Lab 10 introduces concurrency, locking, isolation levels, and deadlocks.

---

## Additional practice

Exercises for this lab are in [Transaction Exercises](../exercises/lab09-transactions.md).
