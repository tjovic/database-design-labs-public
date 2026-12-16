# Lab 10 – Concurrency and Isolation

**Database:** `TransactionsLab` (same database as Lab 9 — see *Before you start*)

Lab 9 treated every transaction as if it were the only one running. In the real world, many sessions read and write the same database at the same time. What happens when two of them touch the same row within a few milliseconds of each other?

Consider two withdrawals from the same account at the same moment: a customer takes `200.00` from an ATM while a card payment of `300.00` is processed. Each one reads the balance, subtracts its amount, and writes the result back:

```mermaid
sequenceDiagram
    autonumber
    participant W1 as Withdrawal 1 (ATM)
    participant R as Account 1
    participant W2 as Withdrawal 2 (card)
    Note over R: balance = 1000.00
    R-->>W1: reads 1000.00
    R-->>W2: reads 1000.00
    W1->>R: withdraws 200.00, writes 1000.00 − 200.00
    Note over R: balance = 800.00
    rect rgb(248, 215, 218)
    W2->>R: withdraws 300.00, writes 1000.00 − 300.00
    Note over W1,W2: balance = 700.00 — Withdrawal 1 is lost
    end
```

`500.00` was withdrawn, but the balance shows `700.00`. Both withdrawals did their job correctly, and both changes were saved — yet the first withdrawal has disappeared, overwritten by the second one, which was still working with the old balance `1000.00`. This is a **lost update**.

A lost update is one way two sessions can interfere with each other. In this lab you will reproduce three more — the ones the isolation levels are defined by — fix each one with a stronger isolation level, and then look under the hood at how SQL Server enforces that with locks. At the end, we return to the two withdrawals and reproduce the lost update ourselves.

> [!IMPORTANT]
> **Core idea:** An isolation level is a deliberate trade-off between correctness and concurrency. Stronger isolation prevents more surprises but makes sessions wait for each other longer. There is no setting that is simply "best" — only the right one for a given workload.

---

## Learning objectives

After completing this lab, you should be able to:

- distinguish a dirty read, a non-repeatable read, and a phantom read;
- set and explain what each of the four standard isolation levels prevents;
- predict which of two concurrent sessions blocks, and why, given their isolation levels and access pattern;
- explain shared and exclusive locks and read the compatibility matrix between them;
- explain how long shared and exclusive locks are held at each isolation level, and why that decides what the level guarantees;
- limit how long a session waits for a lock with `SET LOCK_TIMEOUT`;
- explain lock granularity, why an index reduces blocking, and why SQL Server escalates row locks to a table lock;
- recognize a deadlock, interpret SQL Server's error, and design around it;
- prevent a lost update by reading and writing in one statement.

> [!NOTE]
> This lab needs **two SSMS query windows** connected to the same server and the same `TransactionsLab` database — open a second window with `Ctrl+N` (or File → New Query) before starting Part A. Label the tabs **Session A** and **Session B** (right-click a tab → Rename Tab) so you don't lose track of which window runs which step. Every demo below says exactly which session runs which block.

---

## Before you start

Run this in **either** window first — it only needs to run once, and both windows will then see the same database.

```sql
USE master;
GO

DROP DATABASE IF EXISTS TransactionsLab;
GO

CREATE DATABASE TransactionsLab;
GO

USE TransactionsLab;
GO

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

CREATE TABLE dbo.Branch
(
    BranchID int IDENTITY(1, 1) NOT NULL
        CONSTRAINT PK_Branch PRIMARY KEY,
    BranchName nvarchar(50) NOT NULL
);
GO

INSERT INTO dbo.Branch (BranchName)
VALUES
    (N'West Zagreb'),
    (N'West Rijeka'),
    (N'Central Osijek');
```

In your **second** window, just switch to the database:

```sql
USE TransactionsLab;
```

Confirm the two windows are genuinely separate sessions — run this in both:

```sql
SELECT @@SPID AS SessionID;
```

Each window should report a different number. That number identifies your session for the rest of this lab.

---

# 🟦 Part A – The Three Problems

# Section 1 – Two Sessions, One Database

## 1.1 Why one session was never the whole story

Every statement you have run so far in this course executed alone — no other session was reading or writing the same rows at the same moment. Production databases rarely have that luxury: hundreds of sessions can touch the same tables at once.

This section names three specific ways that two sessions can interfere with each other and introduces the two tools the demos use: locks and the isolation level. Sections 2–4 reproduce each problem, then fix it. Part B explains the mechanism underneath.

## 1.2 The three problems

| Problem | One-sentence definition |
|---|---|
| **Dirty read** | Reading a value another transaction changed but has not committed — that value may vanish |
| **Non-repeatable read** | Reading the same row twice inside one transaction and getting two different values |
| **Phantom read** | Running the same range query twice inside one transaction and getting a different set of rows |

What each problem looks like — the red box is the read that goes wrong (Sections 2–4 run these examples):

![Dirty read: Session A adds 300.00 without committing, Session B reads 1300.00, then Session A rolls back, so 1300.00 never existed. Non-repeatable read: Session A reads 1000.00, Session B changes the balance to 1200.00 and commits, and Session A reads 1200.00 in the same transaction. Phantom read: Session A finds two West branches, Session B inserts West Pula and commits, and Session A now finds three rows.](../images/lab10/three-read-problems.svg)

> [!NOTE]
> The first is about a value that never really existed. The second is a value that changed under you. The third is a row that appeared (or disappeared) under you. Each is prevented by a different, progressively stricter isolation level.

## 1.3 Shared and exclusive locks

When two sessions use the same row at the same time, a database needs a rule for what each of them may do with it while the other is using it.

Think of a shared document. Any number of people can read it at the same time. While one person is editing it, nobody else should edit it — or read a half-finished version.

SQL Server follows the same rule with **locks**. Before a session reads or changes a row, it requests a lock on that row:

- an **S** (shared) lock to read it — other sessions may still read the row;
- an **X** (exclusive) lock to change it — no other session may read or change the row.

Whether a requested lock can be granted depends on the lock another session already holds:

![Session A already holds a lock on a row, and Session B requests one. S held and S requested: compatible, both read. S held and X requested: B waits. X held and S requested: B waits. X held and X requested: B waits. Two readers never block each other; a writer blocks everyone else.](../images/lab10/lock-compatibility.svg)

Two readers never block each other. A writer blocks every other reader and writer on the same row. When a requested lock is incompatible with a lock another session holds, the requesting session **waits** — its statement appears to hang — until that lock is released.

An **X** lock is always held until the transaction ends. How long an **S** lock is held depends on the isolation level, and that difference is what the demos in Sections 2–4 show.

## 1.4 Demo: a conflict is about one row

Locks are taken on rows, so two sessions conflict only when they need the same row in incompatible ways (Section 6.2 explains why). Both sessions use the default isolation level here.

**Session A** — change account 1 and keep the transaction open:

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance + 300.00
WHERE AccountID = 1;

-- Do not COMMIT or ROLLBACK yet.
```

**Session B** — read the other account:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 2;
```

This returns `500.00` immediately. Session A holds an **X** lock on account 1 only; account 2 is free, and the primary key lets SQL Server find row 2 without touching row 1.

**Session B** — now read every account:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount;
```

This query **hangs**. To return all rows, Session B needs an **S** lock on account 1 as well, and Session A's **X** lock blocks it.

The table at this moment:

| | AccountID | Balance | Lock |
|:---:|---|---|---|
| 🔒 | 1 | 1300.00 (not committed) | **X**, held by Session A |
| | 2 | 500.00 | none |

`WHERE AccountID = 2` reads only the second row, so it never meets the lock. A `SELECT` of all rows has to read the first row too, and stops there.

**Session A:**

```sql
ROLLBACK TRAN;
```

The instant Session A finishes, Session B's `SELECT` returns both rows, with account 1 at `1000.00`.

## 1.5 How long a session waits: LOCK_TIMEOUT

By default, a blocked session waits for as long as it takes. `SET LOCK_TIMEOUT` sets a limit, in milliseconds, for the session:

```sql
SET LOCK_TIMEOUT 5000;   -- wait at most 5 seconds
```

Repeat the second part of 1.4 with a limit.

**Session A:**

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance + 300.00
WHERE AccountID = 1;
```

**Session B:**

```sql
SET LOCK_TIMEOUT 5000; -- NEW: give up after 5 seconds

SELECT AccountID, Balance
FROM dbo.BankAccount;
```

After 5 seconds, instead of waiting further, Session B receives an error:

```text
Msg 1222, Level 16
Lock request time out period exceeded.
```

Only the `SELECT` failed; Session B can continue and try again later. Finish Session A and restore the default in Session B:

**Session A:**

```sql
ROLLBACK TRAN;
```

**Session B:**

```sql
SET LOCK_TIMEOUT -1;     -- the default: wait without a limit
```

`LOCK_TIMEOUT` belongs to the session and stays set until it is changed again or the connection closes.

## 1.6 Setting the isolation level

Locks are the first of the two tools from 1.1. The second is the **isolation level**. It decides how strictly a session is protected from the three problems in 1.2, and, as 1.3 said, how long the session keeps its **S** locks.

The isolation levels come from the SQL standard. **SQL-92** (the ANSI/ISO SQL standard from 1992) defined four levels by the three problems from 1.2: each level says which of the problems it must prevent. The standard defines the guarantees, not how to achieve them. SQL Server enforces them with locks (Part B); other databases, such as PostgreSQL and Oracle, mostly use row versions instead (see [MVCC](#mvcc-an-alternative-to-locking) in the Additional Reading). Not every database offers all four levels, but the names are the same everywhere.

The four levels, from the least to the most strict:

| Isolation level | What a reading session gets | In this lab |
|---|---|---|
| **`READ UNCOMMITTED`** | Whatever is in the row right now, even changes nobody has committed | 2.1 |
| **`READ COMMITTED`** (default) | Only committed data — but the data can change between two reads | 2.2, 3.1 |
| **`REPEATABLE READ`** | Rows it has read cannot change until its transaction ends — but new rows can appear | 3.2, 4.1 |
| **`SERIALIZABLE`** | Also no new rows can appear in the ranges it has read | 4.2 |

Sections 2–4 use them in this order: each section shows one problem at one level, then fixes it with the next, stricter level.

You choose the level with one statement:

```sql
SET TRANSACTION ISOLATION LEVEL <level>;
```

The setting applies to the **session**, not to a single statement — like `LOCK_TIMEOUT` in 1.5 and `@@TRANCOUNT` in Lab 9, the isolation level is per-connection state. It stays in effect for every transaction on that connection until you change it again or the connection closes. That is why the demos below reset it to `READ COMMITTED` whenever a demo has changed it.

## 1.7 Check your understanding

1. Which lock does a session request to read a row, and which to change it?
2. A session holds an **S** lock on a row. Which of these can another session get on the same row: an **S** lock, an **X** lock?
3. In 1.4, why did Session B's first `SELECT` return immediately, but its second one wait?
4. What happens to a blocked statement in a session with `SET LOCK_TIMEOUT 5000`?
5. You run `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;` in Session A. Which level does Session B use?

<details>
<summary>Show answers</summary>

1. An **S** (shared) lock to read, an **X** (exclusive) lock to change.
2. An **S** lock — two readers are compatible. An **X** lock must wait until the **S** lock is released.
3. The first `SELECT` read only account 2, which Session A had not locked. The second one also had to read account 1, where Session A held an **X** lock.
4. After 5 seconds of waiting, the statement fails with error 1222. The session itself can continue.
5. Its own level — `READ COMMITTED`, unless Session B changed it. The setting belongs to the session that ran it.

</details>

---

# Section 2 – Dirty Reads

## 2.1 Demo: READ UNCOMMITTED exposes an uncommitted value

Two bank tellers look at the same account. One is depositing a cheque that has not been confirmed yet; the other is checking the balance to decide whether to approve a withdrawal. If the second teller sees the unconfirmed deposit and the cheque later bounces, they approve a withdrawal against money that never existed. Session A is the deposit; Session B is the teller checking the balance.

**Session A:**

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance + 300.00
WHERE AccountID = 1;

-- Do not COMMIT or ROLLBACK yet.
```

Leave Session A exactly here — the deposit is open and uncommitted.

**Session B:**

```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
```

Session B returns immediately with `1300.00` — a balance Session A never confirmed.

**Session A** (the cheque bounces):

```sql
ROLLBACK TRAN;
```

Now re-run Session B's `SELECT`. It returns `1000.00` — the `1300.00` Session B saw a moment ago has never existed in the committed database and never will.

The three steps, as the table looked at each moment:

![Step 1: Session A adds 300.00 to account 1 but does not commit; the row holds 1300.00, uncommitted. Step 2: Session B, under READ UNCOMMITTED, reads 1300.00. Step 3: Session A rolls back; the committed balance is 1000.00 again, and the 1300.00 Session B saw never existed.](../images/lab10/dirty-read-states.svg)

> [!IMPORTANT]
> `READ UNCOMMITTED` does not request **S** locks, so it reads whatever is in the row right now, committed or not. It never blocks, which makes it fast — and it can hand you a value that is about to be undone.

Before continuing, put Session B back to the default isolation level:

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## 2.2 Fix: READ COMMITTED blocks instead of lying

`READ COMMITTED` is SQL Server's default isolation level. Repeat the same demo — this time Session B will not lie to you; it will wait.

**Session A:**

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance + 300.00
WHERE AccountID = 1;

-- Leave this open again.
```

**Session B** (already at `READ COMMITTED` from the reset above):

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
```

This query **hangs**. Do not cancel it — it is waiting for an **S** lock on the row, and Session A holds an **X** lock there.

**Session A:**

```sql
ROLLBACK TRAN;
```

The instant Session A finishes, Session B's `SELECT` returns — with the true value, `1000.00`.

The two demos side by side:

```mermaid
sequenceDiagram
    participant A as Session A (deposit)
    participant R as Account 1
    participant B as Session B (teller)
    rect rgb(248, 215, 218)
    Note over A,B: 2.1 READ UNCOMMITTED
    A->>R: UPDATE +300.00 (X lock, not committed)
    B->>R: SELECT (no S lock requested)
    R-->>B: 1300.00 — never committed
    A->>R: ROLLBACK (balance is 1000.00 again)
    end
    rect rgb(212, 237, 218)
    Note over A,B: 2.2 READ COMMITTED
    A->>R: UPDATE +300.00 (X lock, not committed)
    B->>R: SELECT requests S lock
    activate B
    Note right of B: ⏳ waiting
    A->>R: ROLLBACK (X lock released)
    R-->>B: 1000.00 — the committed value
    deactivate B
    end
```

> [!NOTE]
> No lie this time, but a cost: Session B waited. `READ COMMITTED` trades a little latency for a guarantee that you never read a value that might be undone.

## 2.3 Check your understanding

1. Which isolation level never blocks and never guarantees a committed value?
2. Why did Session B's query hang under `READ COMMITTED` but not under `READ UNCOMMITTED`?
3. In 2.1, the teller trusts the `1300.00` and approves a withdrawal of `1200.00` from account 1. What happens to that withdrawal once the deposit is rolled back?

<details>
<summary>Show answers</summary>

1. `READ UNCOMMITTED`. It reads rows without requesting **S** locks, regardless of what other sessions hold.
2. `READ COMMITTED` requires an **S** lock to read a row; Session A held an incompatible **X** lock on that row until it finished. `READ UNCOMMITTED` does not request an **S** lock at all, so there was nothing to wait for.
3. The withdrawal's `UPDATE` cannot change the row before the rollback — it would wait for Session A's **X** lock. After the rollback the balance is `1000.00`, so `1000.00 - 1200.00` violates `CK_BankAccount_Balance` and the `UPDATE` fails. Without that constraint the account would end at `-200.00` — the bank would pay out money that never existed.

</details>

---

# Section 3 – Non-Repeatable Reads

## 3.1 Demo: the same row, two reads, two answers

`READ COMMITTED` stops you from reading an uncommitted value, but it only holds its **S** lock for the instant of the read — not for the rest of the transaction. That gap causes a different problem.

**Session A:**

```sql
BEGIN TRAN;

SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00. Keep this transaction open.
```

**Session B:**

```sql
UPDATE dbo.BankAccount
SET Balance = 1200.00
WHERE AccountID = 1;
```

This runs immediately — no blocking. `READ COMMITTED` released Session A's **S** lock right after its `SELECT` finished, so Session B's `UPDATE` found nothing in its way.

**Session A:**

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1200.00 — a different answer from the same query, same transaction.

COMMIT TRAN;
```

The three steps, as the table looked at each moment:

![Step 1: Session A reads account 1 and gets 1000.00, inside an open transaction. Step 2: Session B changes the balance to 1200.00 and commits. Step 3: Session A reads the same row again in the same transaction and gets 1200.00, a different answer.](../images/lab10/non-repeatable-read-states.svg)

> [!IMPORTANT]
> `READ COMMITTED` guarantees every individual read is of a committed value. It makes no promise that two reads of the same row, in the same transaction, agree with each other.

Reset the balance before continuing:

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;
```

## 3.2 Fix: REPEATABLE READ holds the shared lock

**Session A:**

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

BEGIN TRAN;

SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00. Keep this transaction open.
```

**Session B:**

```sql
UPDATE dbo.BankAccount
SET Balance = 1200.00
WHERE AccountID = 1;
```

This **hangs**. `REPEATABLE READ` keeps its **S** lock on every row it has read until the transaction ends, so Session B's `UPDATE` cannot get the **X** lock it needs.

**Session A:**

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- Still 1000.00 — the same answer both times.

COMMIT TRAN;
```

The moment Session A commits, Session B's `UPDATE` unblocks and completes.

The two demos side by side:

```mermaid
sequenceDiagram
    participant A as Session A
    participant R as Account 1
    participant B as Session B
    rect rgb(248, 215, 218)
    Note over A,B: 3.1 READ COMMITTED
    A->>R: SELECT — S lock taken
    R-->>A: 1000.00 — S lock released at once
    B->>R: UPDATE to 1200.00 — X lock, runs at once
    A->>R: SELECT again
    R-->>A: 1200.00 — a different answer
    end
    rect rgb(212, 237, 218)
    Note over A,B: 3.2 REPEATABLE READ
    A->>R: SELECT — S lock taken
    R-->>A: 1000.00 — S lock kept
    B->>R: UPDATE to 1200.00 — needs X lock
    activate B
    Note right of B: ⏳ waiting
    A->>R: SELECT again
    R-->>A: 1000.00 — the same answer
    A->>R: COMMIT — S lock released
    R-->>B: UPDATE completes
    deactivate B
    end
```

Reset for the next section.

**Session A:**

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;

SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## 3.3 Check your understanding

1. What makes `REPEATABLE READ` stronger than `READ COMMITTED`?
2. In 3.1, why didn't Session B's `UPDATE` block, given that Session A had already read that row?
3. What is the cost of `REPEATABLE READ` compared to `READ COMMITTED`?

<details>
<summary>Show answers</summary>

1. It holds its **S** locks until the transaction ends, instead of releasing them right after each read.
2. Under `READ COMMITTED`, an **S** lock exists only for the instant of the `SELECT`; it is gone before the next statement runs. There was nothing left for Session B's `UPDATE` to conflict with.
3. Readers now hold locks for longer, which can make writers to the same rows wait longer than they would under `READ COMMITTED`.

</details>

---

# Section 4 – Phantom Reads

## 4.1 Demo: a range query gains a row

`REPEATABLE READ` locks the rows a query actually reads. It has nothing to say about rows that do not exist yet.

**Session A:**

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

BEGIN TRAN;

SELECT BranchID, BranchName
FROM dbo.Branch
WHERE BranchName LIKE N'West%';
-- 2 rows: West Zagreb, West Rijeka. Keep this transaction open.
```

**Session B:**

```sql
INSERT INTO dbo.Branch (BranchName)
VALUES (N'West Pula');
```

This runs immediately — no blocking. Session A's locks cover the rows that existed when it read; they say nothing about a brand-new row.

**Session A:**

```sql
SELECT BranchID, BranchName
FROM dbo.Branch
WHERE BranchName LIKE N'West%';
-- 3 rows now — West Pula is a phantom.

COMMIT TRAN;
```

The three steps, as the table looked at each moment:

![Step 1: Session A reads the branches whose names start with West and gets two rows. Step 2: Session B inserts West Pula and commits. Step 3: Session A runs the same query in the same transaction and gets three rows; West Pula is a phantom.](../images/lab10/phantom-read-states.svg)

Clean up the phantom row:

```sql
DELETE FROM dbo.Branch WHERE BranchName = N'West Pula';
```

## 4.2 Fix: SERIALIZABLE locks the range

**Session A:**

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

BEGIN TRAN;

SELECT BranchID, BranchName
FROM dbo.Branch
WHERE BranchName LIKE N'West%';
-- 2 rows. Keep this transaction open.
```

**Session B:**

```sql
INSERT INTO dbo.Branch (BranchName)
VALUES (N'West Pula');
```

This **hangs**. `SERIALIZABLE` locks not only the rows Session A read, but also the **ranges** between them — the gaps where a new row could be inserted — until the transaction ends.

> [!NOTE]
> Which range gets locked depends on how SQL Server reads the rows. `dbo.Branch` has no index on `BranchName`, so the `SELECT` scans the whole table, and the range lock covers the whole table: in this demo, inserting `Central Pula` would block too, and so would an `UPDATE` of `Central Osijek`. With an index on `BranchName`, SQL Server could lock only the `West%` range.

**Session A:**

```sql
SELECT BranchID, BranchName
FROM dbo.Branch
WHERE BranchName LIKE N'West%';
-- Still 2 rows.

COMMIT TRAN;
```

Session B's `INSERT` unblocks and completes.

The two demos side by side:

```mermaid
sequenceDiagram
    participant A as Session A
    participant T as Branch table
    participant B as Session B
    rect rgb(248, 215, 218)
    Note over A,B: 4.1 REPEATABLE READ
    A->>T: SELECT West% — S locks on the rows read
    T-->>A: 2 rows
    B->>T: INSERT West Pula — runs at once
    A->>T: SELECT West% again
    T-->>A: 3 rows — West Pula is a phantom
    end
    rect rgb(212, 237, 218)
    Note over A,B: 4.2 SERIALIZABLE
    A->>T: SELECT West% — S locks on rows and ranges
    T-->>A: 2 rows
    B->>T: INSERT West Pula — the range is locked
    activate B
    Note right of B: ⏳ waiting
    A->>T: SELECT West% again
    T-->>A: still 2 rows
    A->>T: COMMIT — locks released
    T-->>B: INSERT completes
    deactivate B
    end
```

Clean up and reset the isolation level.

**Session A:**

```sql
DELETE FROM dbo.Branch WHERE BranchName = N'West Pula';

SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## 4.3 Check your understanding

1. Why didn't `REPEATABLE READ` stop the phantom in 4.1?
2. What does `SERIALIZABLE` lock that `REPEATABLE READ` does not?
3. Which of the three problems does `SERIALIZABLE` add protection against, compared to `REPEATABLE READ`?

<details>
<summary>Show answers</summary>

1. `REPEATABLE READ` only locks rows it actually read. A brand-new row was never part of that set, so nothing blocked its insertion.
2. The ranges between the rows it read, where a new matching row could be inserted — in this demo, because the table is scanned, the whole table.
3. Phantom reads.

</details>

---

# Section 5 – The Four Isolation Levels

## 5.1 Summary

The levels trade one thing for another: the higher in the list, the more sessions can work at the same time; the lower, the stronger the guarantee of consistent data.

![Four isolation levels from READ UNCOMMITTED to SERIALIZABLE. Each level prevents everything the level above it prevents, plus one more problem: READ COMMITTED prevents dirty reads, REPEATABLE READ also non-repeatable reads, SERIALIZABLE also phantoms. Higher in the list means more concurrency; lower means more consistency.](../images/lab10/isolation-tradeoff.svg)

> [!IMPORTANT]
> Each stricter level is a superset of the one before it: it prevents everything the weaker level prevented, plus one more problem — at the cost of holding locks longer and making more sessions wait.

## 5.2 Choosing a level

Almost every real application runs on `READ COMMITTED`. Design for it by default. Reach for a stricter level only for the specific transaction that genuinely needs the stronger guarantee — not for the whole system — because every step up this table costs concurrency.

## 5.3 Check your understanding

1. You need a report that must never see an uncommitted value, but you don't care if a value changes between two reads in the same transaction. Which level is both sufficient and cheapest?
2. A reconciliation job reads the same set of rows three times in one transaction and must see exactly the same rows each time, including guaranteeing no new matching row appears. Which level does it need?
3. True or false: `SERIALIZABLE` prevents dirty reads.

<details>
<summary>Show answers</summary>

1. `READ COMMITTED` — it is the default, and dirty reads are the only problem that matters here.
2. `SERIALIZABLE` — it needs protection against phantoms, which only `SERIALIZABLE` provides.
3. True — it is the strictest level and prevents all three problems.

</details>

---

# 🟩 Part B – How SQL Server Enforces Isolation

Part A showed **what** each isolation level prevents. This part explains **how** SQL Server enforces that — by holding locks for a controlled duration — and what happens when two sessions end up waiting for each other.

# Section 6 – How Locks Work: How Long and How Much

## 6.1 How long each lock lives

In Section 3, the same `SELECT` under `READ COMMITTED` and under `REPEATABLE READ` took the same **S** lock. The difference was only how long the lock stayed.

Take one transaction that reads account 1 and then changes account 2. The bars show how long each lock is held at each isolation level:

![One transaction reads account 1 and then changes account 2. The X lock on account 2 lasts from the UPDATE to COMMIT at every level. The S lock on account 1 is not requested under READ UNCOMMITTED, is released right after the read under READ COMMITTED, and is held until COMMIT under REPEATABLE READ and SERIALIZABLE; SERIALIZABLE also locks the ranges between rows.](../images/lab10/lock-duration.svg)

Read the picture from top to bottom:

- The **X** bars are the same at every level: an **X** lock lives until `COMMIT` or `ROLLBACK`. That is why no level, not even `READ UNCOMMITTED`, lets two sessions change the same row at the same time.
- The **S** bars are where the levels differ. The longer an **S** lock lives, the more problems the level prevents — and the longer writers wait.

| Isolation level | **S** lock on a row it reads | Prevents |
|---|---|---|
| `READ UNCOMMITTED` | not requested | nothing |
| `READ COMMITTED` | released right after the read | dirty reads |
| `REPEATABLE READ` | held until the transaction ends | + non-repeatable reads |
| `SERIALIZABLE` | held until the transaction ends, plus locks on the ranges between rows | + phantoms |

`READ COMMITTED` releases the **S** lock right after the read, so another session can change the row before the next read (see the diagram at the end of Section 3.2).

> [!NOTE]
> Holding every lock until the transaction ends is known in database theory as **two-phase locking (2PL)**: a transaction first only acquires locks, then releases them all at the end. `REPEATABLE READ` and `SERIALIZABLE` follow it; `READ COMMITTED` does not, for **S** locks.

> [!TIP]
> A shorter transaction holds its **X** locks for less time, so it blocks other sessions for less time. Keep the transactions from Lab 9 short: transaction length is a concurrency decision, not only a correctness one.

## 6.2 Lock granularity

A lock can cover different amounts of data:

![Three views of the same table with three pages of four rows each. A row lock covers one row, a page lock covers one 8 KB page, and a table lock covers the whole table. The smaller the lock, the more sessions can work at the same time, but the more locks SQL Server has to manage.](../images/lab10/lock-granularity.svg)

| Granularity | Covers | Concurrency | Overhead |
|---|---|---|---|
| Row | One row | Highest | One lock per row touched |
| Page | One 8 KB page (see [Lab 5](lab05-physical-storage.md)) | Medium | One lock per page |
| Table | The whole table | Lowest | One lock |

SQL Server normally locks rows. That is why, in Section 1.4, Session A's change to account 1 did not stop Session B from reading account 2.

## 6.3 An index means fewer locks

Which rows a statement locks depends on **how SQL Server finds them**:

- **With an index**, SQL Server goes straight to the rows it needs and locks only those. In Section 1.4, the primary key let Session B go straight to account 2, so it never touched the locked account 1.
- **Without an index**, SQL Server scans the table and requests a lock on every row it reads. In Section 4.2, `dbo.Branch` has no index on `BranchName`, so the `SERIALIZABLE` scan locked every row and every gap between them — in effect the whole table.

An index that lets SQL Server read only the rows it needs ([Lab 6](lab06-indexes.md)) therefore also means fewer locks and less blocking.

## 6.4 Lock escalation

Every lock costs memory. If a single statement would need a very large number of row locks — for example, an `UPDATE` with no `WHERE` clause on a large table — SQL Server **escalates** them to one table lock.

While the table lock is held, no other session can use the table at all, even rows the original statement never needed. SQL Server escalates once a statement holds roughly 5,000 locks on one table, or under memory pressure. The exact threshold is an internal rule, so do not rely on a specific number.

## 6.5 Check your understanding

1. When does SQL Server release an **X** lock?
2. In terms of locks, why can `READ COMMITTED` not prevent a non-repeatable read?
3. Two sessions both run under `REPEATABLE READ` and have both read the same row. What happens when one of them tries to change it?
4. Why can an index on the column in a `WHERE` condition reduce blocking?
5. What can cause SQL Server to escalate from row locks to a table lock, and why does it hurt other sessions?

<details>
<summary>Show answers</summary>

1. At `COMMIT` or `ROLLBACK` — never earlier, at any isolation level.
2. It releases the **S** lock right after each read, so between two reads another session can get an **X** lock on the row, change it, and commit.
3. It waits: the `UPDATE` needs an **X** lock, and the other session holds an **S** lock on the row until its transaction ends.
4. With an index, SQL Server reads — and locks — only the rows that match. Without one, it scans the table and requests a lock on every row it reads, so it can collide with sessions working on completely different rows.
5. A single statement that needs a very large number of row locks, such as an unfiltered `UPDATE` or `DELETE` on a large table. The table lock then blocks every other session from the whole table, even from rows the statement never needed.

</details>

---

# Section 7 – Deadlocks

## 7.1 Two sessions, opposite order

A deadlock happens when two sessions each hold a lock the other one needs, and neither can proceed.

Two transfers run at the same time: Session A moves 100.00 from account 1 to account 2; Session B moves 50.00 from account 2 to account 1. Each transfer is a transaction with two `UPDATE`s, as in Lab 9.

**Session A** (first step of its transfer):

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance - 100.00
WHERE AccountID = 1;
-- Session A now holds an X lock on account 1.
```

**Session B** (first step of its transfer):

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance - 50.00
WHERE AccountID = 2;
-- Session B now holds an X lock on account 2.
```

**Session A** (second step — needs the row Session B holds):

```sql
UPDATE dbo.BankAccount
SET Balance = Balance + 100.00
WHERE AccountID = 2;
-- Blocks, waiting for Session B.
```

**Session B** (second step — needs the row Session A holds):

```sql
UPDATE dbo.BankAccount
SET Balance = Balance + 50.00
WHERE AccountID = 1;
```

At this moment, each session holds one lock and waits for the other:

```mermaid
sequenceDiagram
    participant A as Session A (1 → 2)
    participant R1 as Account 1
    participant R2 as Account 2
    participant B as Session B (2 → 1)
    A->>R1: UPDATE −100.00 — X lock
    B->>R2: UPDATE −50.00 — X lock
    rect rgb(248, 215, 218)
    A->>R2: UPDATE +100.00 — needs X lock
    activate A
    Note left of A: ⏳ waits for Session B
    B->>R1: UPDATE +50.00 — needs X lock
    activate B
    Note right of B: ⏳ waits for Session A
    Note over A,B: each waits for the other — a deadlock
    end
    Note over A,B: SQL Server picks a victim, e.g. Session B (Msg 1205, rolled back)
    deactivate B
    R2-->>A: UPDATE completes — Session B's lock was released
    deactivate A
```

Neither statement can ever finish on its own — Session A waits for Session B's lock, Session B waits for Session A's. Within a few seconds, SQL Server detects the cycle and ends one of the two transactions. One window shows:

```text
Msg 1205, Level 13, State 51
Transaction (Process ID ...) was deadlocked on lock resources with another process
and has been chosen as the deadlock victim. Rerun the transaction.
```

The **other** window's blocked statement then completes immediately — the victim's locks were released when SQL Server rolled it back.

Finish the surviving session:

```sql
COMMIT TRAN;
```

The session that received `Msg 1205` has already been rolled back automatically; its `@@TRANCOUNT` is `0` and nothing needs undoing there. Only the surviving transfer was committed.

Reset the balances before continuing:

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;
UPDATE dbo.BankAccount SET Balance =  500.00 WHERE AccountID = 2;
```

## 7.2 Avoiding deadlocks

SQL Server's fix is automatic but destructive: one transaction simply fails and must be retried. The real fix is in your code.

The deadlock in 7.1 formed because the two transfers touched the accounts in opposite order: Session A went 1 → 2, Session B went 2 → 1. If both had touched account 1 first, Session B would simply have waited for Session A, without holding anything Session A needs. A wait in one direction can never close a cycle.

> [!IMPORTANT]
> **Always touch tables, and rows, in the same order** everywhere in your application — for example, the lower ID first. Then one transaction may wait for another, but two can never wait for each other.

In an application, the account IDs are not fixed: they arrive as parameters. So the order is a **rule in the code**, not a choice of specific IDs. This transfer procedure always changes the account with the lower ID first, whatever the direction of the money:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_TransferInIdOrder
    @SourceAccountID int,
    @DestinationAccountID int,
    @Amount decimal(12, 2)
AS
BEGIN
    DECLARE @FirstID int;
    DECLARE @SecondID int;
    DECLARE @FirstChange decimal(12, 2);

    -- The lower account ID always comes first.
    IF @SourceAccountID < @DestinationAccountID
    BEGIN
        SET @FirstID = @SourceAccountID;
        SET @SecondID = @DestinationAccountID;
        SET @FirstChange = -@Amount;   -- money leaves the first account
    END
    ELSE
    BEGIN
        SET @FirstID = @DestinationAccountID;
        SET @SecondID = @SourceAccountID;
        SET @FirstChange = @Amount;    -- money arrives in the first account
    END;

    BEGIN TRAN;

    UPDATE dbo.BankAccount
    SET Balance = Balance + @FirstChange
    WHERE AccountID = @FirstID;

    UPDATE dbo.BankAccount
    SET Balance = Balance - @FirstChange
    WHERE AccountID = @SecondID;

    COMMIT TRAN;
END;
GO
```

The two transfers from 7.1 now both lock account 1 first, so they can no longer deadlock:

```sql
EXEC dbo.usp_TransferInIdOrder
    @SourceAccountID = 1, @DestinationAccountID = 2, @Amount = 100.00;

EXEC dbo.usp_TransferInIdOrder
    @SourceAccountID = 2, @DestinationAccountID = 1, @Amount = 50.00;

SELECT AccountID, Balance
FROM dbo.BankAccount;
```

| AccountID | Balance |
|---:|---:|
| 1 | 950.00 |
| 2 | 550.00 |

(To keep the idea visible, the procedure leaves out the checks and the error handling from Lab 9's `usp_TransferFunds`.)

Two more habits reduce deadlocks:

- **Keep transactions short** (6.1). The less time a transaction holds its locks, the less chance that another one needs them in the meantime.
- **Retry on error 1205.** Deadlocks cannot be ruled out completely in a busy database, so the application catches error 1205 and runs the transaction again — exactly what the message says: *"Rerun the transaction."*

Reset the balances before continuing:

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;
UPDATE dbo.BankAccount SET Balance =  500.00 WHERE AccountID = 2;
```

## 7.3 Check your understanding

1. What two conditions together create a deadlock?
2. How does SQL Server resolve a deadlock once it detects one?
3. What is the actual fix for a deadlock-prone pattern?

<details>
<summary>Show answers</summary>

1. Two sessions each hold a lock the other needs, and each is waiting to acquire the other's lock — a cycle of waits with no way out.
2. It picks a victim (typically the transaction that has done less work), rolls it back, and raises error 1205 in that session. The other session's blocked statement then proceeds.
3. Make every transaction acquire locks on shared resources in the same order, so the circular wait can never form.

</details>

---

# Section 8 – Common Mistakes and Final Review

## 8.1 Common mistakes

| Mistake | What goes wrong | Instead | See |
|---|---|---|---|
| Letting a blocked session wait forever | The user sees a hang, not an error | Set `LOCK_TIMEOUT` and handle error 1222 | 1.5 |
| Forgetting that the isolation level belongs to the session | It applies to every later transaction on that connection — and to no other connection | Set it in the session that needs it; reset it when done | 1.6 |
| Thinking `REPEATABLE READ` stops phantoms | It locks only the rows already read, so new rows can still appear | Use `SERIALIZABLE` when new matching rows must not appear | 4 |
| Using `SERIALIZABLE` everywhere "to be safe" | More locks, more waiting, more deadlocks | Choose the lowest level that prevents the problem you actually have | 5.2 |
| Reading without a useful index, or changing many rows in one statement | Many row locks, or a table lock; unrelated work waits | Index the columns in `WHERE`; split large changes into smaller batches | 6.3, 6.4 |
| Treating a deadlock as a bug | Error 1205 means SQL Server broke the cycle on purpose | Access rows in the same order; retry the transaction that was rolled back | 7 |
| Reading a value, then writing a new value calculated in the application | A lost update | Let one `UPDATE` do the calculation | 8.2 |

## 8.2 Back to the two withdrawals

Back to the opening question. Two withdrawals from account 1 run at the same time: Session A withdraws `200.00`, Session B withdraws `300.00`. The balance starts at `1000.00`, so the correct result is `500.00`.

### Step 1 – Read, calculate, write: the lost update

Each withdrawal works the way many applications do: read the balance, calculate the new value in the application, write it back. Each one runs in its own transaction, under the default `READ COMMITTED`.

**Session A** (reads the balance):

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN TRAN;

SELECT Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00
```

**Session B** (reads the balance):

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN TRAN;

SELECT Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00
```

**Session A** (writes the result):

```sql
-- The application read 1000.00 and calculated 1000.00 − 200.00 itself.
-- It sends only the result:
UPDATE dbo.BankAccount
SET Balance = 800.00
WHERE AccountID = 1;
```

**Session B** (writes the result):

```sql
-- The application read 1000.00 and calculated 1000.00 − 300.00 itself.
-- It sends only the result:
UPDATE dbo.BankAccount
SET Balance = 700.00
WHERE AccountID = 1;
-- Blocks: waits for Session A's X lock.
```

**Session A:**

```sql
COMMIT TRAN;
```

Session B's `UPDATE` now completes. **Session B:**

```sql
COMMIT TRAN;
```

Check the balance in either session:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
```

| AccountID | Balance |
|---:|---:|
| 1 | 700.00 |

The withdrawal of Session A is lost, exactly as in the opening — even though both withdrawals ran in transactions. Under `READ COMMITTED`, each **S** lock was released right after its `SELECT`, so both sessions read `1000.00`. The **X** lock made Session B wait, but only for the write: once Session A committed, Session B wrote its `700.00`, calculated from the old balance. A transaction keeps its own changes together; it does not stop another session from working with an old value.

Reset the balance:

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;
```

### Step 2 – A stronger isolation level: a deadlock

Does `REPEATABLE READ` help? It keeps the **S** lock until the end of the transaction (6.1), so each session keeps its **S** lock on the row it has read.

**Session A**:

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;  -- NEW
BEGIN TRAN;

SELECT Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00, the S lock is kept
```

**Session B**:

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;  -- NEW
BEGIN TRAN;

SELECT Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00, the S lock is kept
```

Two **S** locks on the same row are compatible (1.3), so both reads succeed.

**Session A**:

```sql
-- 1000.00 − 200.00, calculated by the application:
UPDATE dbo.BankAccount
SET Balance = 800.00
WHERE AccountID = 1;
-- Blocks: needs an X lock, but Session B holds an S lock.
```

**Session B**:

```sql
-- 1000.00 − 300.00, calculated by the application:
UPDATE dbo.BankAccount
SET Balance = 700.00
WHERE AccountID = 1;
-- Needs an X lock, but Session A holds an S lock.
```

Each session waits for the other's **S** lock: a deadlock, as in Section 7, but on a single row. Within a few seconds, one window shows `Msg 1205`, and the other session's `UPDATE` completes. Finish the surviving session:

```sql
COMMIT TRAN;
```

The balance is now `800.00` or `700.00`, depending on which session survived. Nothing was lost silently: the victim's withdrawal was rolled back, and the application must run it again. When it does, it reads the new balance.

Reset the balance and the isolation level, in **both** sessions:

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;  -- one session is enough

SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

### Step 3 – One statement: both withdrawals count

Let the database do the calculation, in the same statement that writes the value. Session A keeps its transaction open, so that we can see Session B wait.

**Session A**:

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance - 200.00   -- NEW: read and write in one step
WHERE AccountID = 1;
```

**Session B**:

```sql
UPDATE dbo.BankAccount
SET Balance = Balance - 300.00
WHERE AccountID = 1;
-- Blocks: waits for Session A's X lock.
```

**Session A**:

```sql
COMMIT TRAN;
```

Session B's `UPDATE` now completes. Check the balance:

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
```

| AccountID | Balance |
|---:|---:|
| 1 | 500.00 |

Both withdrawals count. There is no separate `SELECT`, so nobody works with an old value. The `UPDATE` takes an **X** lock before it reads the row, so Session B waits and then subtracts its `300.00` from the committed `800.00` — with no deadlock, at the default `READ COMMITTED`.

This is why every transfer in Lab 9 was written as `SET Balance = Balance - …`.

Steps 2 and 3 side by side (Step 1 is the diagram at the start of the lab):

```mermaid
sequenceDiagram
    participant A as Session A (−200.00)
    participant R as Account 1
    participant B as Session B (−300.00)
    rect rgb(248, 215, 218)
    Note over A,B: Step 2 – REPEATABLE READ
    A->>R: SELECT — S lock kept
    R-->>A: 1000.00
    B->>R: SELECT — S lock kept
    R-->>B: 1000.00
    A->>R: UPDATE to 800.00 — needs X lock
    activate A
    Note left of A: ⏳ waits for Session B's S lock
    B->>R: UPDATE to 700.00 — needs X lock
    Note over A,B: deadlock — e.g. Session B is rolled back (Msg 1205)
    R-->>A: UPDATE completes — balance = 800.00
    deactivate A
    end
    rect rgb(212, 237, 218)
    Note over A,B: Step 3 – One statement
    A->>R: UPDATE Balance = Balance − 200.00 — X lock
    B->>R: UPDATE Balance = Balance − 300.00 — needs X lock
    activate B
    Note right of B: ⏳ waiting
    A->>R: COMMIT
    R-->>B: subtracts from 800.00 — balance = 500.00
    deactivate B
    end
```

The isolation level is not the only tool: how a statement is written decides which locks it takes and how long it holds them.

Reset the balance:

```sql
UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;
```

## 8.3 Final questions

1. Name the three concurrency problems in order of which isolation level first prevents each.
2. What table explains every blocking moment demonstrated in Part A, and what decides how long the blocking lasts?
3. In Section 7, the deadlock needed two rows. Why could the two withdrawals under `REPEATABLE READ` in Section 8.2 deadlock on a single row?
4. The one-statement `UPDATE` in Section 8.2 prevents the lost update, but it would also withdraw `300.00` from an account that holds only `200.00` — only the `CHECK` constraint stops it, with a technical error. Change the statement so that it withdraws only when the balance is high enough. How does the application know whether the withdrawal succeeded?

<details>
<summary>Show answers</summary>

1. Dirty read (`READ COMMITTED`), non-repeatable read (`REPEATABLE READ`), phantom (`SERIALIZABLE`).
2. The shared/exclusive lock compatibility table (Section 1.3). How long a lock lives (Section 6.1): **X** locks until the transaction ends, **S** locks depending on the isolation level.
3. Both sessions held an **S** lock on the same row until the end of the transaction (Section 6.1). Each then needed an **X** lock, which is incompatible with the other's **S** lock (Section 1.3). Each waited for the other — the same cycle as in Section 7, on one row.
4. Put the check in the same statement:

   ```sql
   UPDATE dbo.BankAccount
   SET Balance = Balance - 300.00
   WHERE AccountID = 1
     AND Balance >= 300.00;
   ```

   If `@@ROWCOUNT` is `0`, the balance was too low and nothing changed. The check and the withdrawal happen in one step under the same **X** lock, so no other session can withdraw the money in between. This is the pattern from [Lab 9, Section 4.3](lab09-transactions.md#43-detect-insufficient-funds-in-the-update).

</details>

---

# Key takeaways

- **The isolation levels are defined by three problems.** Dirty read, non-repeatable read, and phantom read — each is a different kind of "the world changed while you were looking."
- **Isolation levels are a trade-off, not a ladder you climb for safety's sake.** Each stricter level prevents one more problem at the cost of more blocking.
- **Locks implement isolation; their duration decides the level.** **X** locks live until the transaction ends; how long **S** locks live is what separates the isolation levels.
- **Fewer rows read means fewer locks.** SQL Server locks rows, so an index that lets a query read only the rows it needs also reduces blocking; a statement that needs too many row locks escalates to a table lock.
- **A deadlock is SQL Server protecting correctness, not a bug.** Fix the access order; the database will always detect and break a cycle it cannot resolve.
- **The isolation level is not the only tool.** A read-then-write done as one `UPDATE` avoids the lost update without a stricter level or a deadlock.

**Looking ahead:** Labs 1–10 covered everything needed to design, build, and correctly operate a database as a service to an application. Lab 11 turns to the analytical side — reporting and aggregation over the data this course has spent ten labs learning to store and protect correctly.

---

## Additional practice

Exercises for this lab are in [Concurrency Exercises](../exercises/lab10-concurrency.md).

---

# Additional Reading

The following topic goes beyond the locking model of this lab (**S** and **X** locks). It is not required for the exercises.

## MVCC: An Alternative to Locking

### Don't lock reads — version them

Locking makes readers and writers wait for each other. **Multi-Version Concurrency Control (MVCC)** takes a different approach: when a row changes, keep the previous committed version, and let a reader read a committed version instead of waiting for the writer.

SQL Server's `READ_COMMITTED_SNAPSHOT` works at the level of a **statement**: each `SELECT` sees the rows as they were committed when that statement started.

```mermaid
sequenceDiagram
    participant A as Session A (deposit)
    participant R as Account 1
    participant B as Session B (teller)
    A->>R: UPDATE +300.00 (X lock, not committed)
    Note over R: new: 1300.00, not committed<br>old: 1000.00, kept
    rect rgb(212, 237, 218)
    B->>R: SELECT
    R-->>B: 1000.00 — last committed version, no waiting
    end
    A->>R: COMMIT
    rect rgb(212, 237, 218)
    B->>R: SELECT again (a new statement)
    R-->>B: 1300.00 — now committed
    end
```

No reader waits for a writer, and no writer waits for a reader. The uncommitted `1300.00` is visible only to Session A until it commits.

> [!NOTE]
> Writers still block other writers — only one session at a time can change a row. MVCC changes read behavior; it does not remove write conflicts.

### Turning it on

In SQL Server, MVCC is turned on per **database** — unlike the isolation level, which belongs to a session. Changing this setting requires that no other connection uses the database, so first move **Session B** out of it:

**Session B:**

```sql
USE master;
```

**Session A:**

```sql
ALTER DATABASE TransactionsLab SET READ_COMMITTED_SNAPSHOT ON;
```

**Session B:**

```sql
USE TransactionsLab;
```

If the `ALTER DATABASE` keeps running, another connection (for example, a third query window) is still using `TransactionsLab`.

`READ_COMMITTED_SNAPSHOT ON` changes what `READ COMMITTED` itself means on this database: reads use row versions instead of **S** locks, with no code change required anywhere.

The setting is stored in the database. It applies to every connection and stays on — even after SQL Server restarts — until it is turned off again (see the end of this reading). To check it:

```sql
SELECT name, is_read_committed_snapshot_on
FROM sys.databases
WHERE name = 'TransactionsLab';
-- is_read_committed_snapshot_on = 1
```

### Re-run the dirty-read fix under MVCC

Repeat Section 2.2 now that `READ_COMMITTED_SNAPSHOT` is on.

**Session A:**

```sql
BEGIN TRAN;

UPDATE dbo.BankAccount
SET Balance = Balance + 300.00
WHERE AccountID = 1;

-- Leave this open.
```

**Session B:**

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
```

This time Session B does **not** block. It returns immediately with `1000.00` — the last *committed* version, read from the version store instead of waiting for Session A's lock.

**Session A:**

```sql
ROLLBACK TRAN;
```

> [!IMPORTANT]
> Same guarantee as Section 2.2 — no dirty read — but the blocking disappeared entirely. The cost moves elsewhere: `tempdb` stores the row versions, and every write becomes slightly more expensive to maintain them. A version is kept only as long as some running statement or transaction may still need it, so one long-running transaction keeps old versions alive and makes `tempdb` grow.

### SNAPSHOT isolation

`READ_COMMITTED_SNAPSHOT` removed the waiting, but it is still `READ COMMITTED`: every statement sees the latest committed data. The non-repeatable read from Section 3.1 therefore still happens.

SQL Server's second form of MVCC, the `SNAPSHOT` isolation level, goes further: the **whole transaction** sees the data as it was committed when the transaction started. `SNAPSHOT` is a fifth isolation level in SQL Server. It is not one of the four levels defined by the SQL standard (Section 5). It must first be allowed on the database.

**Session A:**

```sql
ALTER DATABASE TransactionsLab SET ALLOW_SNAPSHOT_ISOLATION ON;
```

Unlike `READ_COMMITTED_SNAPSHOT`, this setting does not require Session B to leave the database.

> [!IMPORTANT]
> This setting only **allows** `SNAPSHOT`; on its own, it changes nothing for any session. A session uses it only after `SET TRANSACTION ISOLATION LEVEL SNAPSHOT` (next step). Without the database setting, that session fails with error 3952 (*snapshot isolation is not allowed in this database*).
>
> The cost starts at once, though: from now on, SQL Server keeps row versions for every change in the database, even if no session ever asks for `SNAPSHOT`.

Now repeat the demo from Section 3.1.

**Session A:**

```sql
SET TRANSACTION ISOLATION LEVEL SNAPSHOT; -- NEW

BEGIN TRAN;

SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- 1000.00. Keep this transaction open.
```

**Session B:**

```sql
UPDATE dbo.BankAccount
SET Balance = 1200.00
WHERE AccountID = 1;
```

This runs immediately. Unlike `REPEATABLE READ` in Section 3.2, a `SNAPSHOT` read takes no **S** lock, so the writer does not wait.

**Session A:**

```sql
SELECT AccountID, Balance
FROM dbo.BankAccount
WHERE AccountID = 1;
-- Still 1000.00 — the version from when the transaction started.

COMMIT TRAN;

SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

The two forms of MVCC side by side:

```mermaid
sequenceDiagram
    participant A as Session A
    participant R as Account 1
    participant B as Session B
    rect rgb(248, 215, 218)
    Note over A,B: READ_COMMITTED_SNAPSHOT — each statement
    A->>R: SELECT
    R-->>A: 1000.00
    B->>R: UPDATE to 1200.00 — runs at once
    A->>R: SELECT again
    R-->>A: 1200.00 — a different answer
    end
    rect rgb(212, 237, 218)
    Note over A,B: SNAPSHOT — the whole transaction
    A->>R: SELECT
    R-->>A: 1000.00
    B->>R: UPDATE to 1200.00 — runs at once
    A->>R: SELECT again
    R-->>A: 1000.00 — the version from the start
    end
```

| | `READ_COMMITTED_SNAPSHOT` | `SNAPSHOT` |
|---|---|---|
| How to turn it on | `SET READ_COMMITTED_SNAPSHOT ON` on the database | `SET ALLOW_SNAPSHOT_ISOLATION ON` on the database, then `SET TRANSACTION ISOLATION LEVEL SNAPSHOT` in the session |
| Code change | None — it changes what `READ COMMITTED` means | Each session asks for it |
| A read sees the data committed when | the **statement** started | the **transaction** started |
| Non-repeatable reads and phantoms | can happen | cannot happen |
| Writers wait for readers | no | no |

`SNAPSHOT` makes reads repeatable without making writers wait. The price: if two `SNAPSHOT` transactions change the same row, the second one fails with error 3960 (an update conflict) and must be retried.

### MVCC in practice

MVCC is not a niche feature. Oracle and PostgreSQL read this way by default: a reader never waits for a writer. SQL Server keeps lock-based `READ COMMITTED` as its default for compatibility with existing applications, but Azure SQL Database turns `READ_COMMITTED_SNAPSHOT` on by default, and many SQL Server databases turn it on too.

Long reports show the difference best. A `SELECT SUM(Balance)` over a large table that is changing at the same time:

- with locking, it waits on every row a writer has locked — and its result is not a snapshot of one moment: if money moves from an account it has not read yet to one it has already read, the total is wrong, even with no dirty read;
- with MVCC, it never waits, and the whole statement sees the table as it was when the statement started, so the total is correct.

Many SQL Server applications use a different workaround for long reports, the table hint `WITH (NOLOCK)`, which reads one table as `READ UNCOMMITTED`:

```sql
SELECT SUM(Balance)
FROM dbo.BankAccount WITH (NOLOCK); -- NEW: read this table without S locks
```

It removes the waiting, but brings back the dirty read from Section 2.1. During a long scan it can even miss rows or read the same row twice when rows move. MVCC removes the waiting without these errors.

MVCC is still not switched on blindly, for two reasons:

- **Resources** — every change keeps an old version, which costs `tempdb` space and some extra work on each write.
- **Behavior** — readers no longer wait; they get the last committed value. Code written for locking may rely on a reader waiting for a writer to finish. Turning MVCC on for an existing application therefore needs testing.

To return to the locking behavior used in this lab, turn both settings off. First move **Session B** out of the database:

**Session B:**

```sql
USE master;
```

**Session A:**

```sql
ALTER DATABASE TransactionsLab SET READ_COMMITTED_SNAPSHOT OFF;
ALTER DATABASE TransactionsLab SET ALLOW_SNAPSHOT_ISOLATION OFF;

UPDATE dbo.BankAccount SET Balance = 1000.00 WHERE AccountID = 1;
```

**Session B:**

```sql
USE TransactionsLab;
```
