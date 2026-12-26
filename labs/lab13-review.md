# Lab 13 – Course Review

**Database:** `AdventureWorksENG`

Each lab in this course answered one question: how to read data through a View, how to react to a change with a trigger, how to keep two changes together with a transaction. A real task does not say which lab it belongs to. It describes a requirement — *"the price must never be negative"*, *"the application sends a list of products"*, *"show each invoice next to the previous one"* — and leaves the choice of tool to you.

This lab introduces **nothing new**. It connects what you already know, in three ways:

- **Part A – Choosing the right tool.** Requirement first, tool second: the same question answered with different objects, and tables that show which tool fits which requirement.
- **Part B – Patterns across the course.** Ideas that appeared in several labs under different names — `@@ROWCOUNT`, `TRY/CATCH`, `NULL`, sets of rows — and the mistakes that kept coming back.
- **Exercises.** Mixed tasks that do not say which lab they come from. They are in [Course Review Exercises](../exercises/lab13-review.md).

> [!IMPORTANT]
> **Core idea:** Start from the requirement, not from the syntax. Ask *who* uses the result (a query, an application, every caller), *what* must happen when something goes wrong, and *whether* the database can enforce the rule on its own. The answers point to the tool.

---

## Learning objectives

After completing this lab, you should be able to:

- choose between a View, a function, a stored procedure, a trigger and a constraint for a given requirement, and explain why;
- choose how a procedure reports its result: a result set, an `OUTPUT` parameter, a return code, or an error;
- choose how to pass a collection of values to a procedure;
- decide which tools a change needs to stay correct: a constraint, a business-rule check, `TRY/CATCH`, a transaction, an isolation level;
- recognize the query patterns that prevent an index from being used;
- choose between `GROUP BY`, its extensions, and window functions for a report;
- decide whether data belongs in a relational or a document database;
- recognize the ideas and mistakes that recur across the labs.

---

## Before you start

Restore a fresh copy of `AdventureWorksENG`. The examples create a few objects and change one product; nothing else depends on them.

## The course at a glance

| Lab | The question it answers | Learning outcome |
|---|---|---|
| [Lab 0](lab00-tsql-essentials.md) | How do I write T-SQL with variables, conditions, loops and error handling? | foundation for all |
| [Lab 1](lab01-views.md) | How do I save a query and give users a stable, safe way to read data? | LO1 |
| [Lab 2](lab02-triggers.md) | How does the database react automatically when a table changes? | LO1 |
| [Lab 3](lab03-stored-procedures.md) | How do I package an operation with parameters and report its result? | LO2 |
| [Lab 4](lab04-functions.md) | How do I reuse a calculation or a query where a value or a table is expected? | LO2 |
| [Lab 5](lab05-physical-storage.md) | How is data stored, and why does the number of pages matter? | LO2 |
| [Lab 6](lab06-indexes.md) | How do indexes reduce the number of pages a query reads? | LO2 |
| [Lab 7](lab07-crud-operations.md) | How do I create, read, update and delete data so that every outcome is reported? | LO3 |
| [Lab 8](lab08-complex-parameters.md) | How do I pass a collection of values to a procedure? | LO4 |
| [Lab 9](lab09-transactions.md) | How do I keep several changes together — all or nothing? | LO5 |
| [Lab 10](lab10-concurrency.md) | What happens when two sessions work with the same data at the same time? | LO5 |
| [Lab 11](lab11-grouping-and-window-functions.md) | How do I build reports with subtotals, rankings and comparisons between rows? | LO6 |
| [Lab 12](lab12-mongodb.md) | How does a document database store and join data, and when is it a better fit? | LO7 |

---

# 🟦 Part A – Choosing the Right Tool

# Section 1 – Where Should the Logic Live?

## 1.1 The decision table

| The requirement says… | Tool | Why not the others | Lab |
|---|---|---|---|
| Save a query so it can be read like a table; the same rows for every user | **View** | No parameters needed, so a function adds nothing | [1](lab01-views.md) |
| Return **one value** that is used inside a query (`SELECT`, `WHERE`) | **Scalar function** | A procedure cannot be called inside a `SELECT` | [4](lab04-functions.md) |
| Return **rows that depend on a parameter**, used in `FROM` or `JOIN` | **Inline table-valued function** | A View has no parameters; a procedure's result cannot be joined | [4](lab04-functions.md), [7](lab07-crud-operations.md) |
| The rows need **several statements** to build | **Multi-statement table-valued function** | An inline TVF allows one `SELECT` only | [4](lab04-functions.md) |
| **Change data**, check business rules, report an outcome to an application | **Stored procedure** | A function cannot change data | [3](lab03-stored-procedures.md), [7](lab07-crud-operations.md) |
| React **automatically** to every change of a table, whoever makes it | **Trigger** | A procedure runs only when someone calls it | [2](lab02-triggers.md) |
| A condition on the values of **one row** that must always hold | **`CHECK` / `UNIQUE` / `NOT NULL` constraint** | A procedure or trigger is more code and can be bypassed or forgotten | [7](lab07-crud-operations.md) |
| A value must exist in **another table** | **Foreign key** | The same: the database checks it for every caller | [7](lab07-crud-operations.md) |

Two questions settle most cases:

1. **Who uses the result?** A query that filters and joins it needs a View or a function. An application that needs to know what happened needs a procedure.
2. **Who must the rule protect against?** If it must hold for every caller, including a direct `UPDATE`, it belongs in the database itself — a constraint, or a trigger when no constraint can express it.

## 1.2 One question, three objects

**Question:** What did a customer buy?

We answer it three times, with a View, an inline function, and a procedure, and test each one with three customers:

| Customer | Situation |
|---:|---|
| 70 – John Beaver | exists, has bought two products |
| 16 – Lili Alameda | exists, has never bought anything |
| 999999 | does not exist |

### A View

```sql
CREATE OR ALTER VIEW dbo.vCustomerPurchases
AS
SELECT
    c.IDCustomer,
    c.FirstName,
    c.LastName,
    i.InvoiceDate,
    p.Name AS ProductName,
    ii.Quantity
FROM Customer AS c
JOIN Invoice AS i
    ON i.CustomerID = c.IDCustomer
JOIN InvoiceItem AS ii
    ON ii.InvoiceID = i.IDInvoice
JOIN Product AS p
    ON p.IDProduct = ii.ProductID;
GO

SELECT FirstName, LastName, InvoiceDate, ProductName, Quantity
FROM dbo.vCustomerPurchases
WHERE IDCustomer = 70;
```

Result:

| FirstName | LastName | InvoiceDate | ProductName | Quantity |
|---|---|---|---|---:|
| John | Beaver | 2003-04-01 | LL Road Frame - Black, 58 | 1 |
| John | Beaver | 2003-04-01 | HL Road Handlebars | 1 |

With `WHERE IDCustomer = 16` and `WHERE IDCustomer = 999999`, the result is empty both times. **The View cannot tell the two cases apart** — and it does not have to: it returns rows, and the caller filters them.

### An inline table-valued function

```sql
CREATE OR ALTER FUNCTION dbo.fn_CustomerPurchases
(
    @CustomerID int
)
RETURNS TABLE
AS
RETURN
(
    SELECT
        i.InvoiceDate,
        p.Name AS ProductName,
        ii.Quantity
    FROM Invoice AS i
    JOIN InvoiceItem AS ii
        ON ii.InvoiceID = i.IDInvoice
    JOIN Product AS p
        ON p.IDProduct = ii.ProductID
    WHERE i.CustomerID = @CustomerID
);
GO
```

The customer is now a **parameter**, and the result is still a table, so it can be filtered, grouped and joined like one:

```sql
SELECT
    f.ProductName,
    SUM(f.Quantity) AS TotalQuantity
FROM dbo.fn_CustomerPurchases(73) AS f
GROUP BY f.ProductName;
```

Result:

| ProductName | TotalQuantity |
|---|---:|
| ML Road Frame-W - Yellow, 44 | 1 |
| Road-250 Black, 48 | 1 |
| Road-250 Black, 52 | 1 |

For customers 16 and 999999, the function also returns an empty table. **A function returns only rows**, so it cannot say why there are none ([Lab 7, Section 3](lab07-crud-operations.md#section-3--functions-and-data-access)).

### A stored procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetCustomerPurchases
    @CustomerID int
AS
BEGIN
    IF NOT EXISTS (SELECT 1 FROM Customer WHERE IDCustomer = @CustomerID)
        RETURN 1;   -- the customer does not exist

    SELECT *
    FROM dbo.fn_CustomerPurchases(@CustomerID);

    RETURN 0;
END;
GO

DECLARE @Result int;

EXEC @Result = dbo.usp_GetCustomerPurchases @CustomerID = 70;
SELECT @Result AS Result;

EXEC @Result = dbo.usp_GetCustomerPurchases @CustomerID = 16;
SELECT @Result AS Result;

EXEC @Result = dbo.usp_GetCustomerPurchases @CustomerID = 999999;
SELECT @Result AS Result;
```

| Call | Rows | Result |
|---|---:|---:|
| Customer 70 | 2 | `0` |
| Customer 16 | 0 | `0` |
| Customer 999999 | — (no result set) | `1` |

Only the procedure separates "exists, but bought nothing" (`0` with no rows) from "does not exist" (`1`). It does not repeat the query: it calls the function, so the query lives in one place.

### Side by side

| | View | Inline TVF | Procedure |
|---|---|---|---|
| Parameter | no — the caller filters | yes | yes |
| Usable in `FROM` / `JOIN` | yes | yes | no |
| Can change data | no (except simple Views, [Lab 1, Section 6](lab01-views.md#section-6--modifying-data-through-a-view)) | no | yes |
| Can report *why* there are no rows | no | no | yes — return code or `OUTPUT` |

## 1.3 One rule, three places

**Rule:** A product's price must never be negative.

### In a procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_SetProductPrice
    @ProductID int,
    @Price     money
AS
BEGIN
    IF @Price < 0
        RETURN 2;   -- rejected by the business rule

    UPDATE Product
    SET PriceWithoutVAT = @Price
    WHERE IDProduct = @ProductID;

    RETURN 0;
END;
GO

DECLARE @Result int;
EXEC @Result = dbo.usp_SetProductPrice @ProductID = 1, @Price = -5;
SELECT @Result AS Result;
```

Result: `2`, and the price of product 1 (`Adjustable Race`) is still `0.0000`. The rule works — **for callers that use the procedure**. A direct `UPDATE` does not:

```sql
UPDATE Product
SET PriceWithoutVAT = -5
WHERE IDProduct = 1;
```

`(1 row affected)` — the price is now `-5.0000`. The procedure was never asked.

### In a constraint

The rule depends only on a value in the same row, so a `CHECK` constraint can express it — the same `ALTER TABLE ... ADD CONSTRAINT` as the `UNIQUE` constraint in [Lab 7, Section 6.3](lab07-crud-operations.md#63-what-should-be-enforced-where). First repair the price, because SQL Server refuses to add a constraint that the existing data violates:

```sql
UPDATE Product
SET PriceWithoutVAT = 0
WHERE IDProduct = 1;

ALTER TABLE Product
ADD CONSTRAINT CK_Product_PriceWithoutVAT CHECK (PriceWithoutVAT >= 0);
```

Run the direct `UPDATE` again:

```sql
UPDATE Product
SET PriceWithoutVAT = -5
WHERE IDProduct = 1;
```

```text
Msg 547, Level 16, State 1, Line 1
The UPDATE statement conflicted with the CHECK constraint "CK_Product_PriceWithoutVAT". The conflict occurred in database "AdventureWorksENG", table "dbo.Product", column 'PriceWithoutVAT'.
The statement has been terminated.
```

The constraint protects the data **for every caller**. The procedure is still useful: its `RETURN 2` gives the application a clear answer before SQL Server raises an error — the layers from [Lab 7, Section 6](lab07-crud-operations.md#section-6--data-integrity-and-business-rules).

### And a trigger?

A trigger also runs for every caller, but it is more code for the same result, and rejecting a change from inside a trigger is beyond this course ([Lab 2, Section 10](lab02-triggers.md#section-10--real-world-example-checking-a-business-rule) only prints a warning). Use a trigger for rules and reactions a constraint cannot express — logging old and new values, or keeping related data in step ([Lab 2, Section 11](lab02-triggers.md#section-11--real-world-example-maintaining-inventory)).

| Where the rule lives | Protects against a direct `UPDATE` | Gives the application a clear answer |
|---|---|---|
| Procedure only | no | yes |
| Constraint only | yes | an error (547) |
| Constraint **and** procedure | yes | yes |

## 1.4 Check your understanding

1. A report needs the invoices of one salesman, and the reporting tool must join the result with `Customer`. View, inline TVF or procedure?
2. An application must learn whether a product exists before it shows its price history. Function or procedure?
3. "An invoice's discount must not exceed its initial price." Both values are in the same `InvoiceItem` row. Where does this rule belong?
4. "A web order may be assigned only to a permanent employee." The rule involves `Invoice` and `Salesman`. Can a `CHECK` constraint enforce it?

<details>
<summary>Show answers</summary>

1. An inline TVF: it takes the salesman as a parameter, and its result can be joined. A View would need the caller to filter; a procedure's result cannot be joined.
2. A procedure: a function returns only rows (or one value) and cannot report "does not exist" separately from "exists, but has no history".
3. A `CHECK` constraint (`Discount <= InitialPrice`): it is a condition within one row, and the constraint protects every caller.
4. No. A `CHECK` constraint sees only the columns of its own row ([Lab 7, Section 6](lab07-crud-operations.md#section-6--data-integrity-and-business-rules)). The rule needs a procedure (or a trigger), and a direct `UPDATE` can still bypass a procedure.

</details>

---

# Section 2 – How Does the Result Reach the Caller?

## 2.1 Five channels

| Channel | Carries | Use it when | Lab |
|---|---|---|---|
| **Result set** (`SELECT`) | Rows | The caller needs data | [3](lab03-stored-procedures.md#section-4--returning-data) |
| **`OUTPUT` parameter** | One or more single values | The caller needs a value it will use further (a new ID, a count, a name) | [3](lab03-stored-procedures.md#section-4--returning-data) |
| **Return code** (`RETURN n`) | One integer | The caller needs to know **which outcome** occurred | [3](lab03-stored-procedures.md#section-4--returning-data), [7](lab07-crud-operations.md#section-1--what-crud-means) |
| **Error** (`THROW`) | A number and a message | The operation **failed** and must not look like a success — especially inside a transaction | [9](lab09-transactions.md#section-3--handling-errors-inside-a-transaction) |
| **`@@ROWCOUNT`** | Rows affected by the previous statement | Inside the procedure: deciding which outcome occurred | [0](lab00-tsql-essentials.md#section-9---set-nocount-on-and-rowcount), [7](lab07-crud-operations.md), [9](lab09-transactions.md#section-4--when-sql-succeeds-but-the-business-operation-fails) |

## 2.2 Return code or error?

Both report that something did not go as planned. The difference is what the caller can ignore:

- A **return code** is information. The caller must read it; if it does not, nothing stops it. Lab 7 uses codes for outcomes the application expects and handles — "does not exist", "rejected by a business rule".
- An **error** cannot be ignored silently. Lab 9 uses `THROW` when an operation must not partly happen: the transaction is rolled back, and the caller learns that nothing was changed.

A rule of thumb: **expected outcome → return code; failed operation → error.**

## 2.3 "Zero rows" is not an error

Three labs met the same fact from different sides:

- Lab 0: `@@ROWCOUNT` tells how many rows the last statement changed.
- Lab 7: an `UPDATE` or `DELETE` of a missing row succeeds with `0 rows affected`; the procedure must check `@@ROWCOUNT` to report it.
- Lab 9: inside a transaction, `0 rows` must become an error with `THROW`, or the transaction commits half of the operation.

SQL Server reports an error only when a **statement** fails. Whether zero rows is acceptable is a business decision — and your code has to make it.

## 2.4 Check your understanding

1. A procedure inserts a customer. The application needs the new customer's ID. Which channel?
2. A delete procedure finds that the customer still has invoices. Return code or error?
3. A transfer procedure inside a transaction updates the destination account, and `@@ROWCOUNT` is `0`. Return code or error?

<details>
<summary>Show answers</summary>

1. An `OUTPUT` parameter, filled with `SCOPE_IDENTITY()` ([Lab 0, Section 5](lab00-tsql-essentials.md#section-5--scope_identity)).
2. A return code: the business rule rejected the request, which the application expects and can explain to the user ([Lab 7](lab07-crud-operations.md)).
3. An error (`THROW`): the operation must not commit half-done, and the caller must not mistake it for a success ([Lab 9, Section 4](lab09-transactions.md#section-4--when-sql-succeeds-but-the-business-operation-fails)).

</details>

---

# Section 3 – Passing Many Values

[Lab 8, Section 7](lab08-complex-parameters.md#section-7--choosing-the-right-method) compares the methods in detail. In short:

| The data is… | Method |
|---|---|
| A simple flat list (product IDs) | Delimited string with `STRING_SPLIT`, or a TVP when types matter |
| Typed relational rows from an application that supports TVPs | Table-valued parameter (`READONLY`) |
| JSON that the application already sends (a REST API) | `OPENJSON ... WITH` |
| A nested document from an XML-based system | XML with `.nodes()` and `.value()` |
| Text typed by a user | **Never** concatenated into SQL — always a parameter ([Lab 8, Section 2](lab08-complex-parameters.md#section-2--method-1-client-side-query-building)) |

Whatever the method, one call that runs several statements is **not** automatically all-or-nothing. Lab 8 inserts an invoice and its items; Lab 9 makes them succeed or fail together.

---

# Section 4 – Keeping Changes Correct

## 4.1 The layers

Every lab from 7 to 10 added one layer of protection. Each catches a problem the previous one cannot:

| Layer | Catches | Misses | Lab |
|---|---|---|---|
| **Constraint** (`CHECK`, `UNIQUE`, `FOREIGN KEY`) | Invalid data from any caller | Rules that involve other rows or tables | [7](lab07-crud-operations.md#section-6--data-integrity-and-business-rules) |
| **Business-rule check** in a procedure | Rules a constraint cannot express; gives a clear answer | A direct `UPDATE` that bypasses the procedure | [7](lab07-crud-operations.md#section-6--data-integrity-and-business-rules) |
| **`TRY/CATCH`** | A SQL Server error, turned into a code or passed on | Keeping several statements together | [7](lab07-crud-operations.md#section-5--error-handling-in-crud-operations), [9](lab09-transactions.md#section-3--handling-errors-inside-a-transaction) |
| **Transaction** | Half-done operations: all statements or none | Another session changing the data at the same time | [9](lab09-transactions.md) |
| **`SET XACT_ABORT ON`** | A cancelled query or timeout that never reaches `CATCH` | — | [9](lab09-transactions.md#section-3--handling-errors-inside-a-transaction) |
| **Condition inside the `UPDATE`** + `@@ROWCOUNT` | Another session changing the data between a check and a change | — | [9](lab09-transactions.md#section-4--when-sql-succeeds-but-the-business-operation-fails), [10](lab10-concurrency.md#section-8--common-mistakes-and-final-review) |
| **Isolation level** | Dirty, non-repeatable and phantom reads | Comes at the cost of more locks and blocking | [10](lab10-concurrency.md#section-5--the-four-isolation-levels) |

## 4.2 Does it need a transaction?

A transaction is needed when **several statements** must be kept or undone together. One statement is always all-or-nothing on its own:

| Operation | Statements | Transaction needed? |
|---|---|---|
| Move all products of one subcategory to another (`UPDATE ... WHERE SubcategoryID = ...`) | 1 | No — if the statement fails, no row changes |
| Insert an invoice and its items | 2 or more | Yes |
| Transfer money between two accounts | 2 | Yes |
| Change several rows with one statement, then check that **all** requested rows changed | 1 + a check | Yes — the check comes after the change, so a failed check must undo it |

The last row is easy to miss. The exercises have an example ([Exercise 6](../exercises/lab13-review.md#exercise-6--all-or-nothing-advanced)).

## 4.3 Which isolation level?

| The problem you actually have | Lowest level that prevents it |
|---|---|
| A report must never show data that may be rolled back | `READ COMMITTED` (the default) |
| A value read twice in one transaction must not change in between | `REPEATABLE READ` |
| A second read must not find **new** matching rows | `SERIALIZABLE` |
| Two sessions read a value, then both write a new value calculated from it | No level needed: do the calculation in **one `UPDATE`** |

Choose the lowest level that prevents the problem you have — stricter levels mean more locks, more waiting and more deadlocks ([Lab 10, Section 5](lab10-concurrency.md#section-5--the-four-isolation-levels)).

## 4.4 Check your understanding

1. A procedure deletes an invoice's items and then the invoice. Without a transaction, what can go wrong?
2. A procedure checks `IF EXISTS (... Balance >= @Amount)` and then runs `UPDATE ... SET Balance = Balance - @Amount`. What can another session do in between, and how do you close the gap?
3. A `CATCH` block runs `ROLLBACK` and nothing else. What does the caller see?

<details>
<summary>Show answers</summary>

1. If deleting the invoice fails, its items are already gone: the invoice remains without items.
2. It can reduce the balance after the check. Put the condition into the `UPDATE` (`WHERE ... AND Balance >= @Amount`) and check `@@ROWCOUNT` ([Lab 9, Section 4](lab09-transactions.md#section-4--when-sql-succeeds-but-the-business-operation-fails)).
3. A success. The error was caught and not passed on; `CATCH` must also `THROW` ([Lab 9, Section 3](lab09-transactions.md#section-3--handling-errors-inside-a-transaction)).

</details>

---

# Section 5 – Performance: Pages, Indexes and SARGability

## 5.1 The chain

Labs 4, 5, 6 and 10 describe one chain of cause and effect:

```text
fewer rows examined  →  fewer pages read  →  less I/O         (Labs 5, 6)
                     →  fewer locks       →  less blocking     (Lab 10)
```

An index helps only when the query lets SQL Server **seek** into it — when the condition can be compared with the indexed column as it is stored. Such a condition is **SARGable**.

## 5.2 Recognize the pattern

With an index on `Invoice.InvoiceDate`:

| Condition | SARGable? | Why |
|---|---|---|
| `WHERE InvoiceDate >= '2003-01-01' AND InvoiceDate < '2004-01-01'` | yes | The column is compared as stored |
| `WHERE YEAR(InvoiceDate) = 2003` | no | A function is applied to the column for every row |
| `WHERE dbo.fn_Something(InvoiceDate) = 1` | no | The same, plus the cost of the function per row ([Lab 4, Section 7](lab04-functions.md#section-7--two-performance-warnings)) |
| `WHERE LastName LIKE 'Ab%'` (index on `LastName`) | yes | A fixed prefix can be sought |
| `WHERE LastName LIKE '%ams'` | no | Without a fixed start, every value must be checked |

To optimize a query: first make its conditions SARGable, then create an index whose **key** matches the conditions and whose **included columns** cover the rest of the query, and prove the gain with `SET STATISTICS IO ON` ([Lab 6, Section 10](lab06-indexes.md#10-index-design-principles)).

## 5.3 Check your understanding

1. Rewrite `WHERE YEAR(InvoiceDate) = 2002 AND MONTH(InvoiceDate) = 3` as a SARGable condition.
2. Why can an index reduce blocking, not only reading time?

<details>
<summary>Show answers</summary>

1. `WHERE InvoiceDate >= '2002-03-01' AND InvoiceDate < '2002-04-01'`.
2. SQL Server locks the rows it reads. A query that reads only the rows it needs through an index takes fewer locks, so other sessions wait less ([Lab 10, Section 6](lab10-concurrency.md#section-6--how-long-locks-are-held)).

</details>

---

# Section 6 – Summarizing Data

## 6.1 One question, two shapes

**Question:** What is the average price of the products in the subcategories `Bottles and Cages`, `Kacige` and `Svjetla`?

When the answer should be **one row per subcategory, plus a total**, use `GROUP BY` with `ROLLUP`:

```sql
SELECT
    s.Name AS Subcategory,
    COUNT(*) AS Products,
    AVG(p.PriceWithoutVAT) AS AvgPrice
FROM Product AS p
JOIN Subcategory AS s
    ON s.IDSubcategory = p.SubcategoryID
WHERE s.IDSubcategory IN (28, 31, 33)
GROUP BY ROLLUP (s.Name);
```

| Subcategory | Products | AvgPrice |
|---|---:|---:|
| Bottles and Cages | 3 | 7.9900 |
| Kacige | 3 | 34.9900 |
| Svjetla | 3 | 31.3233 |
| NULL | 9 | 24.7677 |

When **every product must stay** and see its subcategory's average, use a window function:

```sql
SELECT
    s.Name AS Subcategory,
    p.Name AS Product,
    p.PriceWithoutVAT,
    AVG(p.PriceWithoutVAT) OVER (PARTITION BY s.Name) AS AvgPriceInSubcategory
FROM Product AS p
JOIN Subcategory AS s
    ON s.IDSubcategory = p.SubcategoryID
WHERE s.IDSubcategory IN (28, 31, 33)
ORDER BY s.Name, p.PriceWithoutVAT;
```

| Subcategory | Product | PriceWithoutVAT | AvgPriceInSubcategory |
|---|---|---:|---:|
| Bottles and Cages | Water Bottle - 30 oz. | 4.9900 | 7.9900 |
| Bottles and Cages | Road Bottle Cage | 8.9900 | 7.9900 |
| Bottles and Cages | Mountain Bottle Cage | 9.9900 | 7.9900 |
| Kacige | Sport-100 Helmet, Red | 34.9900 | 34.9900 |
| Kacige | Sport-100 Helmet, Black | 34.9900 | 34.9900 |
| Kacige | Sport-100 Helmet, Blue | 34.9900 | 34.9900 |
| Svjetla | Taillights - Battery-Powered | 13.9900 | 31.3233 |
| Svjetla | Headlights - Dual-Beam | 34.9900 | 31.3233 |
| Svjetla | Headlights - Weatherproof | 44.9900 | 31.3233 |

The same numbers, two shapes. **`GROUP BY` collapses rows into groups; a window function keeps every row and adds a column.**

## 6.2 The decision table

| The report needs… | Tool | Lab |
|---|---|---|
| One row per group | `GROUP BY` | — |
| Subtotals up a hierarchy, plus a grand total | `GROUP BY ROLLUP` | [11, Section 2](lab11-grouping-and-window-functions.md#section-2--rollup-walking-up-the-hierarchy) |
| A readable label instead of `NULL` in a subtotal row | `GROUPING()` with `CASE` | [11, Section 3](lab11-grouping-and-window-functions.md#section-3--grouping-finishing-the-report) |
| Totals for every combination of columns | `GROUP BY CUBE` | [11, Section 4](lab11-grouping-and-window-functions.md#section-4--cube-every-combination) |
| An exact list of grouping levels | `GROUPING SETS` | [11, Section 5](lab11-grouping-and-window-functions.md#section-5--grouping-sets-pick-your-own) |
| Every row plus its group's total or average | Aggregate `OVER (PARTITION BY ...)` | [11, Section 8](lab11-grouping-and-window-functions.md#section-8--aggregate-window-functions-and-running-totals) |
| A rank or position | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` | [11, Section 7](lab11-grouping-and-window-functions.md#section-7--ranking-functions) |
| A running total | Aggregate `OVER (ORDER BY ...)` | [11, Section 8](lab11-grouping-and-window-functions.md#section-8--aggregate-window-functions-and-running-totals) |
| A value from the previous or next row | `LAG`, `LEAD` | [11, Section 10](lab11-grouping-and-window-functions.md#section-10--analytical-functions-lag-lead-first_value-last_value) |
| A rank or comparison **of groups** | `GROUP BY` first, then a window function over the groups | [11, Section 7.4](lab11-grouping-and-window-functions.md#74-ranking-the-result-of-a-group-by) |

## 6.3 Check your understanding

1. Why can't `WHERE Subcategory IS NOT NULL` remove the total row in Section 6.1?
2. A list of all products must show each product's price and the difference to the most expensive product in its subcategory. Which tool?

<details>
<summary>Show answers</summary>

1. `WHERE` runs before `GROUP BY`; the total row is created by `ROLLUP` afterwards ([Lab 11, Section 11](lab11-grouping-and-window-functions.md#section-11--common-mistakes-and-final-questions)).
2. A window function: `MAX(PriceWithoutVAT) OVER (PARTITION BY SubcategoryID) - PriceWithoutVAT`. Every product must stay in the result.

</details>

---

# Section 7 – Relational or Document?

| The data or the requirement… | Better fit | Lab |
|---|---|---|
| has a known, stable structure | Relational | — |
| must obey integrity rules for every caller (keys, constraints) | Relational | [7](lab07-crud-operations.md) |
| changes shape from record to record (product attributes, logs) | Document | [12, Section 1](lab12-mongodb.md#section-1--your-first-documents) |
| is always read together (an invoice and its items) | Document — **embedded** | [12, Section 7](lab12-mongodb.md#section-7--designing-documents-embedding-or-referencing) |
| is shared by many records and changes on its own (a city) | Relational, or a document **reference** | [12, Section 7](lab12-mongodb.md#section-7--designing-documents-embedding-or-referencing) |
| needs several changes kept together (money) | Relational — ACID transactions | [9](lab09-transactions.md), [12, Section 12](lab12-mongodb.md#section-12--acid-and-base) |

What carries over between the two worlds — and what does not:

| Concept | SQL Server | MongoDB |
|---|---|---|
| Wrong column or field name | Error | No error, no rows |
| Comparing text | Follows the collation (`Croatian_CI_AS` ignores case) | Exact, case-sensitive |
| A missing value | `NULL` in a column every row has | The field does not exist |
| Join | `JOIN` — `INNER` or `LEFT` | `$lookup` (like `LEFT`), `$unwind` decides `INNER` or `LEFT` |
| A rule for every caller | Constraint | Not enforced by default — the application is responsible |

## 7.1 Check your understanding

1. A query in SQL Server and a query in MongoDB both return nothing. In which one is a misspelled column or field name a likely cause, and why?
2. Customers and their cities: embed the city in every customer, or reference it?

<details>
<summary>Show answers</summary>

1. MongoDB: a filter on a field that no document has simply matches nothing. SQL Server rejects an unknown column name with an error.
2. Reference: many customers share one city, and a renamed city should be one change ([Lab 12, Section 7.5](lab12-mongodb.md#75-choosing-the-design)).

</details>

---

# 🟩 Part B – Patterns Across the Course

# Section 8 – Ideas That Keep Coming Back

| Idea | Where you met it | What to remember |
|---|---|---|
| **Think in sets, not rows** | Lab 2 (`inserted` with many rows), Lab 7, Lab 8 (shredding a collection into rows), Lab 11 | A trigger fires once per statement; write every piece of logic for any number of rows |
| **`@@ROWCOUNT`** | Lab 0, Lab 7, Lab 9 | Read it immediately after the statement it describes; zero rows is not an error |
| **Error handling grows up** | Lab 0 (`TRY/CATCH`), Lab 7 (return codes in `CATCH`), Lab 9 (`ROLLBACK`, `THROW`, `XACT_ABORT`) | An error ends the statement, not the procedure; a caught error must still reach the caller |
| **`NULL` has several meanings** | Lab 0 (`CASE` without `ELSE`), Lab 2 (`NULL`-safe comparison of old and new values), Lab 7 (nullable foreign key), Lab 11 (a column dropped to make a total), Lab 12 (missing field) | Ask what `NULL` means in *this* place before you filter or compare it |
| **The database enforces only what it is told** | Lab 1 (`WITH CHECK OPTION`), Lab 7 (constraints vs. procedures), Lab 12 (no schema validation by default) | A rule that is not a constraint can be bypassed |
| **Check where the change happens** | Lab 9 (condition inside `UPDATE`), Lab 10 (lost update) | A separate check leaves a gap for another session |
| **Pages decide the cost** | Labs 5, 6, 10 | Fewer pages read means less I/O and fewer locks |
| **Reuse, don't repeat** | Lab 4 (one function used by a query, a procedure and a trigger), Lab 7 (the procedure calls the function), Section 1.2 | Put a query or a rule in one place and call it |
| **Keep code and data apart** | Lab 8 (SQL injection) | Values travel as parameters, never as SQL text |

---

# Section 9 – Common Mistakes Across the Course

| Mistake | What goes wrong | Instead | See |
|---|---|---|---|
| Writing a trigger for one row | `inserted` has many rows; the trigger handles one or fails | Join `inserted` and `deleted` as tables | [Lab 2, Section 4](lab02-triggers.md#section-4--triggers-fire-once-per-statement) |
| Treating `UPDATE(column)` as "the value changed" | It only means the column was in the statement | Compare `inserted` with `deleted` | [Lab 2, Section 7](lab02-triggers.md#section-7--the-update-function) |
| Comparing old and new values with `<>` when either can be `NULL` | A change from or to `NULL` is not detected | Use a `NULL`-safe comparison | [Lab 2, Section 5](lab02-triggers.md#section-5--update-old-and-new-values) |
| Forgetting `OUTPUT` in the `EXEC` call | The variable stays `NULL` | Write `OUTPUT` in the declaration **and** in the call | [Lab 3, Section 4](lab03-stored-procedures.md#section-4--returning-data) |
| Applying a function to a filtered column | The index cannot be used | Rewrite the condition so the column stands alone | [Lab 4, Section 7](lab04-functions.md#section-7--two-performance-warnings) |
| Believing a primary key is "the index" | Other access paths stay slow | Index the columns your queries filter and join on | [Lab 6, Section 5](lab06-indexes.md#5-primary-keys-and-indexes) |
| Reporting success after an error inside a procedure | Error 547 ends the statement, not the procedure | `TRY/CATCH`, and `RETURN` your own code in `CATCH` | [Lab 7, Section 5](lab07-crud-operations.md#section-5--error-handling-in-crud-operations) |
| Relying only on a procedure for a rule a constraint could enforce | A direct `UPDATE` bypasses it | Add the constraint; keep the check for a clear answer | Section 1.3 |
| Concatenating user input into SQL text | SQL injection | Parameters | [Lab 8, Section 2](lab08-complex-parameters.md#section-2--method-1-client-side-query-building) |
| A `CATCH` that rolls back and stays silent | The caller believes it worked | `ROLLBACK`, then `THROW` | [Lab 9, Section 3](lab09-transactions.md#section-3--handling-errors-inside-a-transaction) |
| Checking first, changing later | Another session changes the data in between | Put the condition into the `UPDATE` | [Lab 9, Section 4](lab09-transactions.md#section-4--when-sql-succeeds-but-the-business-operation-fails) |
| Using `SERIALIZABLE` "to be safe" | Blocking and deadlocks | The lowest level that prevents the actual problem | [Lab 10, Section 5](lab10-concurrency.md#section-5--the-four-isolation-levels) |
| Filtering a `ROLLUP` total with `WHERE` | `WHERE` runs before the total exists | Use `GROUPING()` | [Lab 11, Section 3](lab11-grouping-and-window-functions.md#section-3--grouping-finishing-the-report) |
| `LAST_VALUE` without a frame | Returns the current row | `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | [Lab 11, Section 10.4](lab11-grouping-and-window-functions.md#104-first_value-and-the-last_value-trap) |
| Expecting MongoDB to report a wrong field name | No documents, no error | Check names, letter case and types | [Lab 12, Section 4](lab12-mongodb.md#section-4--reading-documents) |

---

# Section 10 – Final Questions

These questions connect labs; each needs at least two of them.

1. A trigger on `InvoiceItem` updates `Product` (Lab 2). The `INSERT` into `InvoiceItem` runs inside a transaction that is later rolled back (Lab 9). Is the change to `Product` kept?
2. Lab 8 inserts an invoice and its items from JSON in one call. Which tool from Lab 9 makes the call all-or-nothing, and what must the `CATCH` block contain?
3. A procedure reads through an inline TVF (Lab 7). Which object would you change if the query needed one more column — and how many callers would need to change?
4. Why can a missing index make two sessions block each other more often (Labs 6 and 10)?
5. A View with `WITH CHECK OPTION` (Lab 1) and a `CHECK` constraint (Lab 7) both reject rows. What is the difference in what they protect?
6. `NULL` appears in a `ROLLUP` result (Lab 11) and a field is missing in a MongoDB document (Lab 12). What does each mean, and how do you test for it?

<details>
<summary>Show answers</summary>

1. No. The trigger runs inside the same transaction as the statement that fired it; the rollback undoes the trigger's changes too.
2. An explicit transaction with `SET XACT_ABORT ON`, `TRY/CATCH`, `COMMIT` at the end of `TRY`; in `CATCH`: `IF @@TRANCOUNT > 0 ROLLBACK`, then `THROW`.
3. The function. The procedure calls it, so the procedure and every query that uses the function see the new column; callers that list their columns need no change.
4. Without an index, a query reads (and locks) many more rows than it needs, so it collides with other sessions' locks more often; with enough row locks, SQL Server may escalate to a table lock.
5. `WITH CHECK OPTION` protects only changes made **through the View**. A `CHECK` constraint protects the table for every caller.
6. In `ROLLUP`, `NULL` may mean "this column was dropped to make a total": test with `GROUPING(col) = 1`. In MongoDB, a missing field means the document has no such field: test with `{ field: { $exists: false } }`.

</details>

---

# Key takeaways

- **Start from the requirement.** Who uses the result, what must happen on failure, and whether the database can enforce the rule decide the tool.
- **View, function, procedure:** a View has no parameters; an inline TVF adds them and can still be joined; only a procedure can change data and report *why* a result is empty.
- **Put rules where they protect every caller.** A constraint when one row decides; a procedure for rules a constraint cannot express and for clear answers; both together in layers.
- **Expected outcome → return code; failed operation → error.** Zero affected rows is never an error until your code makes it one.
- **One statement is atomic; several statements need a transaction** — including a change followed by a check that may have to undo it.
- **Choose the lowest isolation level that prevents the problem you have,** and prefer one `UPDATE` that reads and writes over a separate check.
- **Fewer pages, fewer locks.** SARGable conditions and fitting indexes reduce both.
- **`GROUP BY` collapses rows; window functions keep them.**
- **A document database trades enforced structure for flexibility.** The application takes over the checks SQL Server used to make.

---

## Additional practice

Mixed exercises that do not say which lab they belong to are in [Course Review Exercises](../exercises/lab13-review.md).
