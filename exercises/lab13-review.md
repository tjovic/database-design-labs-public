# Lab 13 – Course Review Exercises

**Database:** `AdventureWorksENG` (Exercise 11: MongoDB)

These exercises go with [Lab 13 – Course Review](../labs/lab13-review.md). Unlike the exercises of the other labs, they **do not say which lab or tool they need**. Each one describes a requirement; part of the task is choosing the tool. Every solution ends with **Why this tool**, which explains the choice and the alternatives that do not fit.

Start from a freshly restored `AdventureWorksENG`. The exercises are independent, unless an exercise says that it builds on a previous one. Each one undoes its changes at the end.

| Exercise | Topic area | Level |
|---|---|---|
| 1 | Reading data | Beginner |
| 2 | Protecting data | Beginner |
| 3 | Reacting to changes | Intermediate |
| 4 | Changing data and reporting the outcome | Intermediate |
| 5 | Passing a collection | Intermediate |
| 6 | Keeping changes together | Advanced |
| 7 | Concurrent changes | Intermediate |
| 8 | Reporting with subtotals | Intermediate |
| 9 | Comparing rows | Advanced |
| 10 | Quick decisions | Beginner |
| 11 | Documents | Beginner |

---

## Exercise 1 — A price list for the web shop [BEGINNER]

The web shop shows the products of one subcategory with their price **including 25 % VAT**. The developers want to use this list inside their own queries: filter it, sort it, and join it with other tables.

Create the object, then use it to:

1. list the products of subcategory `33` (`Svjetla`) whose price with VAT is below `50`, cheapest first;
2. show, for each product of subcategory `31` (`Kacige`), its price with VAT and the total quantity sold.

<details>
<summary>Hint</summary>

The list depends on a value (the subcategory), and its result must be usable in `FROM` and `JOIN`.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR ALTER FUNCTION dbo.fn_PriceList
(
    @SubcategoryID int
)
RETURNS TABLE
AS
RETURN
(
    SELECT
        IDProduct,
        Name,
        PriceWithoutVAT,
        PriceWithoutVAT * 1.25 AS PriceWithVAT
    FROM Product
    WHERE SubcategoryID = @SubcategoryID
);
GO

SELECT Name, PriceWithVAT
FROM dbo.fn_PriceList(33)
WHERE PriceWithVAT < 50
ORDER BY PriceWithVAT;

SELECT
    pl.Name,
    pl.PriceWithVAT,
    SUM(ii.Quantity) AS QuantitySold
FROM dbo.fn_PriceList(31) AS pl
LEFT JOIN InvoiceItem AS ii
    ON ii.ProductID = pl.IDProduct
GROUP BY pl.Name, pl.PriceWithVAT;

DROP FUNCTION dbo.fn_PriceList;
```

Expected results:

> SSMS shows these amounts with more decimal places; the tables round them to two.

| Name | PriceWithVAT |
|---|---:|
| Taillights - Battery-Powered | 17.49 |
| Headlights - Dual-Beam | 43.74 |

| Name | PriceWithVAT | QuantitySold |
|---|---:|---:|
| Sport-100 Helmet, Blue | 43.74 | 6743 |
| Sport-100 Helmet, Black | 43.74 | 6532 |
| Sport-100 Helmet, Red | 43.74 | 6266 |

**Why this tool:** An **inline table-valued function** takes the subcategory as a parameter and returns a table that can be filtered, sorted and joined. A View has no parameter, so every caller would have to repeat the filter. A procedure's result cannot be used in `FROM` or `JOIN`. A scalar function returns one value, not a list.

</details>

---

## Exercise 2 — A rule nobody may break [BEGINNER]

The value `MinimumQuantityInStock` of a product must never be negative — no matter which application, procedure or person changes it.

Make the database enforce the rule and show that it works. Then remove what you added.

<details>
<summary>Hint</summary>

The rule depends only on one value in the same row. Which protection works even for a direct `UPDATE`?

</details>

<details>
<summary>Solution</summary>

```sql
ALTER TABLE Product
ADD CONSTRAINT CK_Product_MinimumQuantityInStock CHECK (MinimumQuantityInStock >= 0);
GO

UPDATE Product
SET MinimumQuantityInStock = -1
WHERE IDProduct = 870;
```

Expected result:

```text
Msg 547, Level 16, State 1, Line 1
The UPDATE statement conflicted with the CHECK constraint "CK_Product_MinimumQuantityInStock". The conflict occurred in database "AdventureWorksENG", table "dbo.Product", column 'MinimumQuantityInStock'.
The statement has been terminated.
```

The value of product `870` stays `3`. Remove the constraint:

```sql
ALTER TABLE Product
DROP CONSTRAINT CK_Product_MinimumQuantityInStock;
```

**Why this tool:** A **`CHECK` constraint** protects the table for every caller, including a direct `UPDATE` (Lab 13, Section 1.3). A check inside a procedure protects only the calls that go through that procedure. A trigger could detect the change, but it is more code for a rule a constraint expresses in one line.

</details>

---

## Exercise 3 — Who changed the minimum stock? [INTERMEDIATE]

The warehouse wants a record of every change to `MinimumQuantityInStock`: the product, the old value and the new value. The record must be written whoever makes the change, also when one statement changes many products. A statement that sets the same value again is not a change and must not be recorded.

Create what is needed and demonstrate:

1. one statement that increases the value of all three products in subcategory `28` by `100`;
2. one statement that sets product `707` to its own current value;
3. one statement that changes only the price of the products in subcategory `31`.

Show the record, then remove everything you created and restore the values from step 1.

<details>
<summary>Hint</summary>

The record must be written automatically. Old and new values of the same row are in two tables that you join on the primary key.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE TABLE dbo.StockLog
(
    IDStockLog  int IDENTITY(1,1) PRIMARY KEY,
    ProductID   int NOT NULL,
    OldQuantity smallint NOT NULL,
    NewQuantity smallint NOT NULL,
    ChangedAt   datetime NOT NULL DEFAULT GETDATE()
);
GO

CREATE OR ALTER TRIGGER dbo.trg_Product_LogMinimumStock
ON dbo.Product
AFTER UPDATE
AS
BEGIN
    INSERT INTO dbo.StockLog (ProductID, OldQuantity, NewQuantity)
    SELECT
        i.IDProduct,
        d.MinimumQuantityInStock,
        i.MinimumQuantityInStock
    FROM inserted AS i
    JOIN deleted AS d
        ON d.IDProduct = i.IDProduct
    WHERE i.MinimumQuantityInStock <> d.MinimumQuantityInStock;
END;
GO

UPDATE Product
SET MinimumQuantityInStock = MinimumQuantityInStock + 100
WHERE SubcategoryID = 28;

UPDATE Product
SET MinimumQuantityInStock = MinimumQuantityInStock
WHERE IDProduct = 707;

UPDATE Product
SET PriceWithoutVAT = PriceWithoutVAT
WHERE SubcategoryID = 31;

SELECT ProductID, OldQuantity, NewQuantity
FROM dbo.StockLog
ORDER BY ProductID;
```

Expected result:

| ProductID | OldQuantity | NewQuantity |
|---:|---:|---:|
| 870 | 3 | 103 |
| 871 | 3 | 103 |
| 872 | 3 | 103 |

The trigger fired three times, but only the first statement changed the value. Remove the objects and restore the values:

```sql
DROP TRIGGER dbo.trg_Product_LogMinimumStock;
DROP TABLE dbo.StockLog;

UPDATE Product
SET MinimumQuantityInStock = 3
WHERE SubcategoryID = 28;
```

**Why this tool:** Only a **trigger** runs for every change, whoever makes it. It fires once per statement, so it joins `inserted` and `deleted` as tables and handles any number of rows. The `WHERE` compares the values themselves: `UPDATE(MinimumQuantityInStock)` would only say that the column was in the statement (step 2). `MinimumQuantityInStock` is `NOT NULL`, so `<>` is safe here; with a nullable column, the comparison would have to be `NULL`-safe.

</details>

---

## Exercise 4 — Move products to another subcategory [INTERMEDIATE]

The product manager wants to move all products of one subcategory to another subcategory in one call. The application must learn:

- how many products were moved;
- that nothing was moved because the source subcategory has no products;
- that the move failed because the target subcategory does not exist.

Create the object and demonstrate all three outcomes by moving products from subcategory `33` (`Svjetla`) — first to the non-existent subcategory `999`, then to `34` (`Locks`), then again to `34`. Then move the three products (`846`, `847`, `848`) back.

Also answer: does this operation need a transaction?

<details>
<summary>Hint</summary>

Three different outcomes plus a number. An `UPDATE` to a subcategory that does not exist violates a foreign key.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR ALTER PROCEDURE dbo.usp_MoveProducts
    @FromSubcategoryID int,
    @ToSubcategoryID   int,
    @MovedCount        int OUTPUT
AS
BEGIN
    SET @MovedCount = 0;

    BEGIN TRY
        UPDATE Product
        SET SubcategoryID = @ToSubcategoryID
        WHERE SubcategoryID = @FromSubcategoryID;

        SET @MovedCount = @@ROWCOUNT;
    END TRY
    BEGIN CATCH
        RETURN 3;   -- SQL Server error, e.g. 547: the target subcategory does not exist
    END CATCH;

    IF @MovedCount = 0
        RETURN 1;   -- nothing to move

    RETURN 0;
END;
GO

DECLARE @Result int, @Moved int;

EXEC @Result = dbo.usp_MoveProducts
    @FromSubcategoryID = 33, @ToSubcategoryID = 999, @MovedCount = @Moved OUTPUT;
SELECT @Result AS Result, @Moved AS Moved;

EXEC @Result = dbo.usp_MoveProducts
    @FromSubcategoryID = 33, @ToSubcategoryID = 34, @MovedCount = @Moved OUTPUT;
SELECT @Result AS Result, @Moved AS Moved;

EXEC @Result = dbo.usp_MoveProducts
    @FromSubcategoryID = 33, @ToSubcategoryID = 34, @MovedCount = @Moved OUTPUT;
SELECT @Result AS Result, @Moved AS Moved;
```

Expected results:

| Call | Result | Moved |
|---|---:|---:|
| 33 → 999 | 3 | 0 |
| 33 → 34 | 0 | 3 |
| 33 → 34 again | 1 | 0 |

Move the products back and remove the procedure:

```sql
UPDATE Product
SET SubcategoryID = 33
WHERE IDProduct IN (846, 847, 848);

DROP PROCEDURE dbo.usp_MoveProducts;
```

Moving them back with the procedure (`34 → 33`) would also move `Cable Lock`, the product that was in `Locks` before.

**Why this tool:** A **procedure** changes data and reports the outcome: the number through an `OUTPUT` parameter, the kind of outcome through a return code (Lab 13, Section 2). `TRY/CATCH` turns error 547 into code `3`; without it, the procedure would continue and report `@@ROWCOUNT = 0` as "nothing to move" (Lab 7, Section 5).

**Transaction?** No. The move is **one** `UPDATE` statement, which is all-or-nothing on its own: when the foreign key rejects the target `999`, no product changes (Lab 13, Section 4.2).

</details>

---

## Exercise 5 — New minimum stock values from the application [INTERMEDIATE]

The warehouse application sends new minimum stock values for several products at once, as JSON:

```json
[
    { "IDProduct": 870, "MinimumQuantityInStock": 10 },
    { "IDProduct": 871, "MinimumQuantityInStock": 20 },
    { "IDProduct": 999999, "MinimumQuantityInStock": 30 }
]
```

Create a procedure that applies all the values in one call. Call it with this JSON and show products `870`, `871` and `872`. What happened to the product `999999`, which does not exist? Then restore the values (`3` for both products).

<details>
<summary>Hint</summary>

Turn the array into rows, then update `Product` from a join with those rows.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR ALTER PROCEDURE dbo.usp_SetMinimumStock
    @Changes nvarchar(max)
AS
BEGIN
    UPDATE p
    SET p.MinimumQuantityInStock = j.MinimumQuantityInStock
    FROM dbo.Product AS p
    JOIN OPENJSON(@Changes)
        WITH
        (
            IDProduct              int      '$.IDProduct',
            MinimumQuantityInStock smallint '$.MinimumQuantityInStock'
        ) AS j
        ON j.IDProduct = p.IDProduct;
END;
GO

EXEC dbo.usp_SetMinimumStock @Changes = N'[
    { "IDProduct": 870, "MinimumQuantityInStock": 10 },
    { "IDProduct": 871, "MinimumQuantityInStock": 20 },
    { "IDProduct": 999999, "MinimumQuantityInStock": 30 }
]';

SELECT IDProduct, Name, MinimumQuantityInStock
FROM Product
WHERE IDProduct IN (870, 871, 872);
```

Expected result: `(2 rows affected)`, then:

| IDProduct | Name | MinimumQuantityInStock |
|---:|---|---:|
| 870 | Water Bottle - 30 oz. | 10 |
| 871 | Mountain Bottle Cage | 20 |
| 872 | Road Bottle Cage | 3 |

The product `999999` has no partner in the join, so it was silently skipped: two products changed, and nobody was told that the third did not.

```sql
UPDATE Product
SET MinimumQuantityInStock = 3
WHERE IDProduct IN (870, 871);
```

Keep the procedure for Exercise 6.

**Why this tool:** The application already sends JSON, so `OPENJSON ... WITH` turns the array into typed rows, and one `UPDATE` with a join applies them all (Lab 8, Section 5; the `UPDATE ... FROM ... JOIN` pattern from Lab 2, Section 11). A TVP would work too if the application could send one; a delimited string cannot carry pairs of values cleanly.

</details>

---

## Exercise 6 — All or nothing [ADVANCED]

*Builds on Exercise 5.*

The warehouse is not satisfied: if **any** product in the JSON does not exist, **nothing** may change, and the application must receive an error.

Change the procedure. Call it with the JSON from Exercise 5 and show that nothing changed. Then call it with only the two existing products and show that both changed. Restore the values and remove the procedure.

<details>
<summary>Hint</summary>

How do you know that a product was skipped? Compare two counts. When do you know it — before or after the `UPDATE`? What does that mean for undoing it?

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR ALTER PROCEDURE dbo.usp_SetMinimumStock
    @Changes nvarchar(max)
AS
BEGIN
    SET XACT_ABORT ON;

    DECLARE @Requested int, @Updated int;

    SELECT @Requested = COUNT(*)
    FROM OPENJSON(@Changes);

    BEGIN TRY
        BEGIN TRANSACTION;

        UPDATE p
        SET p.MinimumQuantityInStock = j.MinimumQuantityInStock
        FROM dbo.Product AS p
        JOIN OPENJSON(@Changes)
            WITH
            (
                IDProduct              int      '$.IDProduct',
                MinimumQuantityInStock smallint '$.MinimumQuantityInStock'
            ) AS j
            ON j.IDProduct = p.IDProduct;

        SET @Updated = @@ROWCOUNT;

        IF @Updated <> @Requested
            THROW 50020, 'At least one product does not exist. Nothing was changed.', 1;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH;
END;
GO

EXEC dbo.usp_SetMinimumStock @Changes = N'[
    { "IDProduct": 870, "MinimumQuantityInStock": 10 },
    { "IDProduct": 871, "MinimumQuantityInStock": 20 },
    { "IDProduct": 999999, "MinimumQuantityInStock": 30 }
]';
GO

SELECT IDProduct, Name, MinimumQuantityInStock
FROM Product
WHERE IDProduct IN (870, 871, 872);
```

Expected result:

```text
Msg 50020, Level 16, State 1, Procedure dbo.usp_SetMinimumStock, Line 29
At least one product does not exist. Nothing was changed.
```

All three products still have `3`. With only the existing products:

```sql
EXEC dbo.usp_SetMinimumStock @Changes = N'[
    { "IDProduct": 870, "MinimumQuantityInStock": 10 },
    { "IDProduct": 871, "MinimumQuantityInStock": 20 }
]';

SELECT IDProduct, Name, MinimumQuantityInStock
FROM Product
WHERE IDProduct IN (870, 871, 872);
```

Expected result: `870` has `10`, `871` has `20`, `872` still has `3`. Restore and clean up:

```sql
UPDATE Product
SET MinimumQuantityInStock = 3
WHERE IDProduct IN (870, 871);

DROP PROCEDURE dbo.usp_SetMinimumStock;
```

**Why this tool:** The `UPDATE` is one statement, but the problem is found **after** it, by comparing `@@ROWCOUNT` with the number of JSON elements. By then the two existing products are already changed, so undoing them needs a **transaction** (Lab 13, Section 4.2). `THROW` turns the business failure into an error the application cannot ignore, and the `CATCH` block rolls back and passes the error on — the pattern from Lab 9, Section 5.

Compare with Exercise 4: there, the only failure was an error **inside** the single statement, so no transaction was needed.

If the same `IDProduct` appeared twice in the JSON, the product would be updated once and the counts would differ — the procedure would reject the call. That is a reasonable answer to a duplicate request.

</details>

---

## Exercise 7 — Two warehouse workers at the same time [INTERMEDIATE]

A colleague wrote this procedure to lower the minimum stock of a product. It must never go below zero:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_ReduceMinimumStock
    @ProductID int,
    @Amount    smallint
AS
BEGIN
    DECLARE @Current smallint;

    SELECT @Current = MinimumQuantityInStock
    FROM Product
    WHERE IDProduct = @ProductID;

    IF @Current >= @Amount
        UPDATE Product
        SET MinimumQuantityInStock = @Current - @Amount
        WHERE IDProduct = @ProductID;
END;
GO
```

Tested alone, it works. Two workers call it for the same product at the same moment, each with `@Amount = 2`, when the value is `3`.

1. What can the final value be, and why?
2. Rewrite the procedure so that both calls are always counted correctly, a reduction below zero is refused, and the caller learns whether the reduction happened (`0`) or not (`1`).
3. Demonstrate it with product `872` (value `3`): reduce by `2` twice. Restore the value and remove the procedure.

<details>
<summary>Hint</summary>

Between the `SELECT` and the `UPDATE`, the other session can do the same. Can one statement read and write?

</details>

<details>
<summary>Solution</summary>

1. Both sessions can read `3` before either writes. Both pass the check, and both write `3 - 2 = 1`. The final value is `1`, and one reduction is lost — the **lost update** (Lab 10, Section 8). Worse, the second reduction should have been refused: together the workers asked for `4`.

2. Let one `UPDATE` read and write, with the condition inside it:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_ReduceMinimumStock
    @ProductID int,
    @Amount    smallint
AS
BEGIN
    UPDATE Product
    SET MinimumQuantityInStock = MinimumQuantityInStock - @Amount
    WHERE IDProduct = @ProductID
      AND MinimumQuantityInStock >= @Amount;

    IF @@ROWCOUNT = 0
        RETURN 1;   -- no such product, or not enough to reduce

    RETURN 0;
END;
GO
```

3. Demonstration:

```sql
DECLARE @Result int;

EXEC @Result = dbo.usp_ReduceMinimumStock @ProductID = 872, @Amount = 2;
SELECT @Result AS Result;

EXEC @Result = dbo.usp_ReduceMinimumStock @ProductID = 872, @Amount = 2;
SELECT @Result AS Result;

SELECT IDProduct, MinimumQuantityInStock
FROM Product
WHERE IDProduct = 872;
```

Expected results: `0`, then `1`, and the value is `1`. The second call found only `1` left and was refused.

```sql
UPDATE Product
SET MinimumQuantityInStock = 3
WHERE IDProduct = 872;

DROP PROCEDURE dbo.usp_ReduceMinimumStock;
```

**Why this tool:** The `UPDATE` takes an exclusive lock before it reads the row, so the second session waits and then works with the committed value. No stricter isolation level is needed: `REPEATABLE READ` would turn the lost update into a deadlock instead (Lab 10, Section 8). `@@ROWCOUNT` tells the two outcomes apart, because a refused reduction is not an error (Lab 9, Section 4).

</details>

---

## Exercise 8 — Invoices per month, with subtotals [INTERMEDIATE]

Management wants the number of invoices per month for the period November 2001 – February 2002, with a subtotal for each year and a grand total — in **one** query. Subtotal rows must say `ALL` instead of `NULL`.

<details>
<summary>Hint</summary>

The levels form a hierarchy: month inside year inside everything. Make sure an index on `InvoiceDate` could be used for the period filter.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    CASE WHEN GROUPING(YEAR(InvoiceDate)) = 1
         THEN 'ALL' ELSE CAST(YEAR(InvoiceDate) AS varchar(4)) END AS InvoiceYear,
    CASE WHEN GROUPING(MONTH(InvoiceDate)) = 1
         THEN 'ALL' ELSE CAST(MONTH(InvoiceDate) AS varchar(2)) END AS InvoiceMonth,
    COUNT(*) AS Invoices
FROM Invoice
WHERE InvoiceDate >= '2001-11-01'
  AND InvoiceDate <  '2002-03-01'
GROUP BY ROLLUP (YEAR(InvoiceDate), MONTH(InvoiceDate));
```

Expected result:

| InvoiceYear | InvoiceMonth | Invoices |
|---|---|---:|
| 2001 | 11 | 259 |
| 2001 | 12 | 298 |
| 2001 | ALL | 557 |
| 2002 | 1 | 228 |
| 2002 | 2 | 250 |
| 2002 | ALL | 478 |
| ALL | ALL | 1035 |

**Why this tool:** `ROLLUP` produces the subtotals of a hierarchy. It drops the rightmost column first, so the columns are listed from the top of the hierarchy down — year, then month (Lab 11, Section 2). `GROUPING()` tells a subtotal row apart and makes the label readable (Lab 11, Section 5). `CAST` is needed because both branches of `CASE` must return text. `CUBE` would add a "month across all years" level nobody asked for.

The `WHERE` compares `InvoiceDate` as stored, so it is SARGable. `WHERE YEAR(InvoiceDate) = 2001 AND MONTH(InvoiceDate) >= 11 ...` would return the same rows but could not seek into an index (Lab 13, Section 5).

</details>

---

## Exercise 9 — How did a customer's purchases change? [ADVANCED]

For customer `73`, show every invoice with its date and total, the date of the previous invoice, the difference to the previous invoice's total, and the customer's running total — in **one** query, without subqueries.

<details>
<summary>Hint</summary>

First build one row per invoice. Then look back one row and add up the rows so far. In which order do `GROUP BY` and window functions run?

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    i.IDInvoice,
    i.InvoiceDate,
    SUM(ii.TotalPrice) AS InvoiceTotal,
    LAG(i.InvoiceDate) OVER (ORDER BY i.InvoiceDate) AS PreviousInvoiceDate,
    SUM(ii.TotalPrice)
      - LAG(SUM(ii.TotalPrice)) OVER (ORDER BY i.InvoiceDate) AS ChangeFromPrevious,
    SUM(SUM(ii.TotalPrice)) OVER (ORDER BY i.InvoiceDate
                                  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM Invoice AS i
JOIN InvoiceItem AS ii
    ON ii.InvoiceID = i.IDInvoice
WHERE i.CustomerID = 73
GROUP BY i.IDInvoice, i.InvoiceDate
ORDER BY i.InvoiceDate;
```

Expected result:

> SSMS shows these amounts with more decimal places; the tables round them to two.

| IDInvoice | InvoiceDate | InvoiceTotal | PreviousInvoiceDate | ChangeFromPrevious | RunningTotal |
|---:|---|---:|---|---:|---:|
| 51872 | 2003-08-01 | 356.90 | NULL | NULL | 356.90 |
| 57189 | 2003-11-01 | 1466.01 | 2003-08-01 | 1109.11 | 1822.91 |
| 63292 | 2004-02-01 | 1466.01 | 2003-11-01 | 0.00 | 3288.92 |

**Why this tool:** `GROUP BY` runs first and produces one row per invoice; the window functions then run over those rows (Lab 11, Section 7.4). That is why `LAG(SUM(...))` and `SUM(SUM(...)) OVER` work: the inner `SUM` is the invoice total from `GROUP BY`, the outer function looks at the invoice rows. `LAG` reaches the previous row (Lab 11, Section 9); an aggregate with `ORDER BY` in `OVER` gives a running total (Lab 11, Section 8). The frame is written out, so ties on `InvoiceDate` would not change the result (Lab 11, Section 10). The first invoice has no previous one, so `LAG` returns `NULL`.

</details>

---

## Exercise 10 — Quick decisions [BEGINNER]

Name the tool for each requirement in one line, and say why.

1. A list of product IDs from a web form must reach a procedure. The values are plain numbers.
2. A report must not show changes that another session may still roll back.
3. A query with `WHERE YEAR(InvoiceDate) = 2003` reads every page of `Invoice`, although an index on `InvoiceDate` exists.
4. A report lists every customer with the number of customers in their city next to them.
5. A procedure catches error 547 and must report it to the application without a transaction.
6. Customers must never be inserted with an e-mail address that another customer already has.
7. The same View must always return the same columns, even if someone tries to drop a column it uses.
8. Product attributes differ completely between bicycles, jerseys and bottles, and new kinds of products arrive every month.

<details>
<summary>Show answers</summary>

1. A delimited string with `STRING_SPLIT` (or a TVP): a simple flat list (Lab 8).
2. `READ COMMITTED`, the default: it never reads uncommitted data (Lab 10).
3. Rewrite the condition as a range on `InvoiceDate`; the function on the column prevents a seek (Lab 13, Section 5).
4. A window function, `COUNT(*) OVER (PARTITION BY CityID)`: every customer stays in the result (Lab 11).
5. `TRY/CATCH` with `RETURN` of your own code in `CATCH` (Lab 7).
6. A `UNIQUE` constraint on `Email`: it protects every caller (Lab 7, Section 6.3). The current data has no duplicate addresses, so SQL Server accepts the constraint.
7. `WITH SCHEMABINDING` (Lab 1, Section 8).
8. A document database: each product can have its own fields (Lab 12).

</details>

---

## Exercise 11 — An invoice as a document [BEGINNER]

*Runs in a MongoDB playground (Lab 12).*

An online shop stores its invoices in MongoDB. An invoice is always read together with its items, and the items never change on their own.

1. Embed or reference the items? Explain.
2. Insert one invoice into a collection `Invoice` in the database `ShopReview`: invoice number `SO99001`, customer `73`, date `2004-02-01`, and two items — product `712` (quantity `2`, price `8.99`) and product `870` (quantity `1`, price `4.99`).
3. Add the comment `Paid in cash` to the invoice, then remove the comment again. The invoice must stay.
4. Drop the database.

<details>
<summary>Solution</summary>

1. **Embed.** The items are read together with the invoice and do not change on their own, so one read returns everything (Lab 12, Section 3.3). This is the opposite of a city, which many customers share.

2. Insert:

```javascript
use('ShopReview');
db.Invoice.insertOne({
    InvoiceNumber: 'SO99001',
    CustomerID: 73,
    InvoiceDate: '2004-02-01',
    Items: [
        { ProductID: 712, Quantity: 2, Price: 8.99 },
        { ProductID: 870, Quantity: 1, Price: 4.99 }
    ]
});
```

3. Add and remove the comment:

```javascript
use('ShopReview');
db.Invoice.updateOne(
    { InvoiceNumber: 'SO99001' },
    { $set: { Comment: 'Paid in cash' } }
);
```

```javascript
use('ShopReview');
db.Invoice.updateOne(
    { InvoiceNumber: 'SO99001' },
    { $unset: { Comment: '' } }
);
```

Both return `matchedCount: 1`, `modifiedCount: 1`.

4. Drop the database:

```javascript
use('ShopReview');
db.dropDatabase();
```

**Why this tool:** The invoice and its items form one unit, which is exactly what a document holds. In SQL Server, the same data needs two tables, a foreign key, and a transaction to insert them together (Labs 8 and 9). `$unset` removes the field and keeps the document; `deleteOne` would remove the whole invoice (Lab 12, Section 7.4).

</details>

---

## References

- [Lab 13 – Course Review](../labs/lab13-review.md)
