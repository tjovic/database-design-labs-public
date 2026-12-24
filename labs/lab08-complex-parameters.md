# Lab 8 – Complex Parameters: Passing Collections to Procedures

**Database:** `AdventureWorksENG`

In Labs 3 and 4, we learned that stored procedures and functions package database operations behind a name. Every procedure and function we wrote accepted scalar parameters — one `int`, one `nvarchar`, one `money` at a time.

But what happens when you need to pass **many** values in a single call? How do you insert an invoice header together with twenty invoice items? How do you delete multiple rows by ID? How do you accept the output of a web API that sends JSON?

This lab compares five approaches to handling collections of data, starting with unsafe SQL concatenation and moving to delimited strings, XML, JSON, and TVPs. By the end, you will know how each approach works and which to consider in different situations.

> [!IMPORTANT]
> **Core idea:** A collection is not a scalar. It needs a structure that SQL Server can turn into rows. Each method in this lab is a different envelope for the same collection.

---

## Learning objectives

After completing this lab, you should be able to:

- identify the two classic collection-parameter problems: the 1:N insert and the batch operation on a list of IDs;
- explain the risks of unsafe SQL concatenation, the benefits of parameterization, and the overhead of separate database calls;
- pass a flat list of values as a delimited string and split them with `STRING_SPLIT`;
- pass structured data as XML: shred it with `.nodes()` and `.value()`, read attributes and element text, insert a parent row with its children, and build XML back with `FOR XML PATH`;
- pass JSON data: read single values with `JSON_VALUE`, shred arrays with `OPENJSON ... WITH (...)`, insert a parent row with its children, and build JSON back with `FOR JSON PATH`;
- define a table type with `CREATE TYPE ... AS TABLE` and pass tables as parameters using Table-Valued Parameters (TVPs);
- compare all five methods (client-side query, delimited string, XML, JSON, TVP) and know which to reach for in different situations.

---

> [!NOTE]
> Run each insert example once, except where an exercise explicitly asks you to repeat a call. Repeating an insert may create duplicate rows or fail if a unique constraint prevents duplicates.

Start by selecting the training database:

```sql
USE AdventureWorksENG;
GO
```

---

# Section 1 – The Problem: Passing Multiple Values

In previous labs, we learned how to create stored procedures and pass values through parameters.

Consider this simple procedure:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetProduct
    @ProductID int
AS
BEGIN
    SELECT IDProduct, Name, PriceWithoutVAT
    FROM Product
    WHERE IDProduct = @ProductID;
END;
GO
```

We can call it by passing a single product ID:

```sql
EXEC dbo.usp_GetProduct @ProductID = 1;
```

This works because `@ProductID` is a **scalar parameter** — it contains one value.

But what if we want to pass several product IDs in a single procedure call?

For example, we might want to retrieve products **1, 2, and 3**.

We cannot simply pass a list to an `int` parameter:

```sql
-- This does not work
EXEC dbo.usp_GetProduct @ProductID = (1, 2, 3);
```

An `int` parameter expects one integer, not a collection of integers.

We need a way to pass **multiple values through a single parameter**.

This is the main problem we will solve in this lab.

## 1.1 Problem 1 – Working with Multiple IDs

Imagine an application that displays a list of products.

A user selects three products and clicks a button to display their details.

The application knows which products were selected:

```text
Selected product IDs: 1, 2, 3
```

One possible solution is to call the procedure three times:

```sql
EXEC dbo.usp_GetProduct @ProductID = 1;
EXEC dbo.usp_GetProduct @ProductID = 2;
EXEC dbo.usp_GetProduct @ProductID = 3;
```

This works, but the application must make three separate procedure calls.

What if the user selects 100 products?

A better approach would be to pass all selected IDs in **one procedure call** and let SQL Server process them together.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Stored Procedure
    participant T as Product Table

    A->>P: One procedure call with IDs: 1, 2, 3
    P->>T: SELECT products WHERE IDProduct IN (1, 2, 3)
    T-->>P: Matching product rows
    P-->>A: One result set containing all matches
```

This type of operation is called a **batch operation**.

The same concept applies when we want to update, delete, or retrieve multiple rows using a list of IDs: one set-based SQL statement processes all items, instead of the same operation running separately for each item.

## 1.2 Problem 2 – Inserting Related Data

Now consider a more complex example: creating an invoice.

An invoice consists of:

- **One invoice header** — customer, date, invoice number.
- **Multiple invoice items** — products, quantities, and prices.

For example:

**Invoice**

| IDInvoice | CustomerID | InvoiceDate |
|---|---|---|
| 101 | 5 | 2026-11-04 |

**InvoiceItem**

| InvoiceID | ProductID | Quantity | UnitPrice |
|---|---|---|---|
| 101 | 1 | 2 | 199.00 |
| 101 | 2 | 1 | 49.90 |
| 101 | 3 | 5 | 9.99 |

The application needs to send all this information to the database.

We could create separate procedures for inserting the invoice header and each invoice item.

However, this introduces several challenges:

1. The application must make multiple procedure calls.
2. The invoice ID must be passed to every invoice item.
3. If one insert fails, we must ensure that the invoice is not left incomplete.

Ideally, we want to send the entire invoice in **one procedure call**.

```mermaid
flowchart TD
    A["Application"] -->|"One call: header + all items"| B
    subgraph P["Stored Procedure"]
        B["Insert invoice header"] --> C["Get generated invoice ID"]
        C --> D["Insert all items using that ID"]
    end
```

The procedure receives the invoice data, inserts the header, and uses its generated ID to link all items to the invoice.

> [!IMPORTANT]
> **One procedure call does not necessarily mean one SQL statement.**
>
> A procedure may execute several SQL statements. One call alone does not ensure that all changes succeed or fail together. [Lab 9 – Transactions](lab09-transactions.md) shows how to provide that behavior; the parent-child examples in this lab do not use transactions yet.

## 1.3 The Solution – Complex Parameters

Both examples have something in common.

We need to pass more than one value to a stored procedure:

- A **list of IDs**, such as `1, 2, 3`.
- A **collection of related records**, such as an invoice with multiple items.

These are examples of **complex parameters**.

Unlike scalar parameters, complex parameters can represent collections or structured data.

SQL Server provides several ways to handle this.

In this lab, we will explore five approaches:

| Method | Example from this lab | Main idea |
|---|---|---|
| Client-side query building | `WHERE IDProduct IN (1, 2, 3)` | Construct SQL in application code |
| Delimited string | `'1,2,3'` | Pass a string and split it into values |
| XML | `<Customer FirstName="Nina" LastName="Novak" ... />` | Pass structured XML data |
| JSON | `{ "FirstName": "Nina", "LastName": "Novak", ... }` | Pass structured JSON data |
| Table-Valued Parameter (TVP) | A table with the columns `FirstName`, `LastName`, and `Email` | Pass a collection of typed rows |

The first two methods carry a simple list of values, such as product IDs (Problem 1). XML, JSON, and TVPs can also carry records with several fields, such as customers or invoice items (Problem 2). The methods differ in how the data is prepared, transmitted, and processed.

We will begin with what an application can do using only scalar parameters and SQL text, and then explore the other four methods.

---

# Section 2 – Method 1: Client-Side Query Building

In Section 1, the user selected products `1`, `2`, and `3`. Before we look at new kinds of parameters, let's see what an application can do with what we already have: scalar parameters and SQL text.

## 2.1 Two Options We Already Have

**One call per ID.** The application can call the procedure once for each selected ID, as in Section 1.1. This is safe and correct, but every ID is a separate call, and each call waits for a response from the server. With 100 selected products, the application makes **100 calls**, and the communication time adds up — especially when the application and the database run on different servers.

**All IDs in one SQL statement.** To make only one call, the application can write all the IDs into the SQL text itself and send this statement:

```sql
SELECT *
FROM Product
WHERE IDProduct IN (1, 2, 3);
```

This is one call and one set-based statement. In a real application, however, the IDs come from outside — for example, from a web request — as text. **Writing such text directly into the SQL statement is dangerous.**

## 2.2 SQL Injection

SQL injection occurs when user-provided data becomes part of the SQL command itself.

Consider the application from Section 2.1 that writes the selected IDs into the SQL text. The code is written in Python, but only as an example: an application in C# or Java builds SQL text the same way. You do not run this code in SSMS.

```python
# UNSAFE — text from the user is inserted directly into SQL text
ids = input("Enter product IDs: ")      # for example: 1,2,3

sql = f"SELECT * FROM Product WHERE IDProduct IN ({ids})"

cursor.execute(sql)
```

Now imagine the user enters:

```text
Enter product IDs: 1) OR 1=1 --
```

The application generates:

```sql
SELECT *
FROM Product
WHERE IDProduct IN (1) OR 1=1 --);
```

The application writes the beginning and the end of the statement, and the user's input fills the gap:

```text
The application writes:  ... WHERE IDProduct IN (____________)
The user sends:                                  1) OR 1=1 --

SQL Server receives:     ... WHERE IDProduct IN (1) OR 1=1 --)
                                                 └─────┬────┘
                                                       └─ everything here was sent by the user
```

SQL Server reads the user's part as SQL code:

1. `)` after `1` closes the list, so the list contains only `1`.
2. `OR 1=1` adds a new condition that is always true.
3. `--` starts a comment, so SQL Server ignores the closing `)` added by the application.

Run the generated statement in SSMS: instead of product `1` alone, it returns **all** `504` products. The user has changed the meaning of the SQL statement without changing the application code.

The safe way is the one you already know from stored procedures: pass the value as a **parameter**. A parameter is always treated as a value, never as SQL code.

```text
Without parameters – one piece of text
  Application ───► "... WHERE IDProduct IN (1) OR 1=1 --)"   SQL Server reads all of it as SQL code

With parameters – the SQL text and the values are sent separately
  Application ─┬─► "... WHERE IDProduct = @ProductID"        SQL Server reads this as SQL code
               └─► "1) OR 1=1 --"                            SQL Server uses this only as a value
```

As a parameter, `1) OR 1=1 --` is just text that is not a number, so SQL Server rejects it instead of running it.

> [!TIP]
> The optional [`Cyber Lab`](../demos/cyber-lab/) demo shows how an application should be designed to keep user input separate from SQL code.

## 2.3 A Parameter Cannot Carry a List

Parameters protect us from SQL injection. Can we use one parameter for the whole list of IDs? Try it in SSMS:

```sql
DECLARE @IDs nvarchar(100) = N'1,2,3';

SELECT IDProduct, Name
FROM Product
WHERE IDProduct IN (@IDs);
```

SQL Server returns an error:

```text
Conversion failed when converting the nvarchar value '1,2,3' to data type int.
```

`@IDs` is **one value** — the text `'1,2,3'` — not a list of three numbers. `IN (@IDs)` compares `IDProduct` with that single value, so SQL Server tries to convert the whole text to `int`, and fails.

With scalar parameters only, the safe solution is one call per ID again:

| Approach | Safe from SQL injection | Calls for 100 IDs |
|---|---|---|
| One call per ID (2.1) | Yes | 100 |
| All IDs written into the SQL text (2.1) | No | 1 |
| One parameter that carries a collection (Sections 3–6) | Yes | 1 |

We need both: values passed **as parameters**, and many values passed **in one call**. The remaining four methods from Section 1.3 do exactly that — each passes a collection through a single parameter.

We will begin with the simplest format: **delimited strings**. Section 3 shows how to turn exactly this text, `'1,2,3'`, into separate values.

**Check your understanding**

1. With the input `1) OR 1=1 --`, why does the query built from SQL text return all products, while the same input passed as a parameter does not?
2. Why is calling a procedure with a scalar parameter once per ID not a good way to retrieve 100 products?
3. Why does `WHERE IDProduct IN (@IDs)` fail when `@IDs` is `N'1,2,3'`?

<details>
<summary>Show answers</summary>

1. In the query built from SQL text, the input becomes part of the SQL code: `)` closes the list, `OR 1=1` adds a condition that is always true, and `--` comments out the rest. A parameter is sent separately from the SQL text, so SQL Server treats `1) OR 1=1 --` as one value; it is not a number, so it is rejected and nothing runs.
2. A scalar parameter carries one value, so 100 IDs still mean 100 calls. We need many values in one call.
3. `@IDs` is one `nvarchar` value, not a list. SQL Server compares `IDProduct` with that single value and tries to convert the text `'1,2,3'` to `int`, which fails.

</details>

---

# Section 3 – Method 2: Delimited String Parameters

Section 2.3 ended with the text `'1,2,3'`: one `nvarchar` value that contains three IDs separated by commas. Passing a list this way is called a **delimited string parameter**.

To use the IDs in a query, we must split the text back into separate values. SQL Server provides a built-in function for this: **`STRING_SPLIT`**.

## 3.1 The STRING_SPLIT Function

The `STRING_SPLIT` function divides a string into separate values using a specified delimiter.

Its basic syntax is:

```sql
STRING_SPLIT(string, separator)
```

For example:

```sql
SELECT value
FROM STRING_SPLIT('1,2,3', ',');
```

Result:

| value |
|---|
| 1 |
| 2 |
| 3 |

The function returns a table containing one column named `value`.

Each separated value becomes a row.

Notice that the values are returned as **strings**, even though they look like numbers.

To use them as integers, we can convert them:

```sql
SELECT CAST(value AS int) AS ProductID
FROM STRING_SPLIT('1,2,3', ',');
```

Now the result contains integer values that can be compared with integer columns in the database.

> [!NOTE]
> `STRING_SPLIT` was introduced in **SQL Server 2016**, and it works only when the database compatibility level is 130 or higher. Before that, every application had to write its own splitter with `WHILE`, `CHARINDEX`, and `SUBSTRING`. [Exercise 3 – Manual String Splitter](../exercises/lab08-complex-parameters.md#exercise-3--manual-string-splitter-advanced) builds one, so you can see how much work the built-in function saves.

## 3.2 Using STRING_SPLIT in a Query

In Section 2.1, the IDs were written directly into the query: `WHERE IDProduct IN (1, 2, 3)`. Now we take them from the string instead:

```sql
DECLARE @IDList nvarchar(200) = N'1,2,3';

SELECT IDProduct, Name, PriceWithoutVAT
FROM Product
WHERE IDProduct IN
(
    SELECT CAST(value AS int)
    FROM STRING_SPLIT(@IDList, ',')
);
```

Let's examine the process:

1. `@IDList` contains the string `'1,2,3'`.
2. `STRING_SPLIT` separates it into three rows.
3. `CAST` converts each value into an integer.
4. The `IN` operator checks whether `IDProduct` matches any of these values.

The result is the same as with `IN (1, 2, 3)`, but the list of IDs is now supplied through a variable.

This means we can use the same SQL statement with different lists of IDs.

## 3.3 Passing the List to a Stored Procedure

We can now create a stored procedure that accepts a list of product IDs.

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetProductsByIDList
    @IDList nvarchar(200)
AS
BEGIN
    SELECT IDProduct, Name, PriceWithoutVAT
    FROM Product
    WHERE IDProduct IN
    (
        SELECT CAST(value AS int)
        FROM STRING_SPLIT(@IDList, ',')
    );
END;
GO
```

Call the procedure:

```sql
EXEC dbo.usp_GetProductsByIDList
    @IDList = N'1,2,3';
```

We can also pass a different list without modifying the procedure:

```sql
EXEC dbo.usp_GetProductsByIDList
    @IDList = N'316,317,318,319';
```

**One parameter. Multiple IDs. One procedure call.**

This solves our first problem: passing a collection of simple values to a stored procedure.

The same `IN (SELECT … FROM STRING_SPLIT(…))` condition works in `UPDATE` and `DELETE` statements, so one call can change or delete all the listed rows.

## 3.4 Limitations of Delimited Strings

Delimited strings are simple and convenient, but they have several limitations.

| Limitation | Explanation |
|---|---|
| No type safety | Values arrive as text; a value such as `'1,ABC,3'` fails when converted with `CAST`. |
| Delimiter conflicts | A comma cannot safely separate values that may themselves contain commas without additional rules. |
| Limited structure | A string such as `'1,2,3'` represents a flat list, not a collection of records with multiple fields. |

The type-safety problem is easy to see:

```sql
SELECT CAST(value AS int) AS ProductID
FROM STRING_SPLIT('1,ABC,3', ',');
```

The query fails with *"Conversion failed when converting the varchar value 'ABC' to data type int."* Nothing in a delimited string prevents a caller from sending a value that is not a number.

For example, consider an invoice containing several products.

Each invoice item needs multiple values:

| ProductID | Quantity | UnitPrice |
|---|---|---|
| 1 | 2 | 199.00 |
| 2 | 1 | 49.90 |
| 3 | 5 | 9.99 |

We could try to represent this information as a string:

```text
1,2,199.00;2,1,49.90;3,5,9.99
```

But now we need two delimiters:

- `;` to separate invoice items.
- `,` to separate fields within each item.

We would also need additional logic to extract and convert every value.

This quickly becomes difficult to maintain.

**Delimited strings work well for simple lists of values, but they are not ideal for structured data.**

In the next section, we will introduce **XML**, which allows us to represent more complex information using elements, attributes, and nested structures.

**Check your understanding**

1. What does `STRING_SPLIT('1,2,3', ',')` return, and what type is the `value` column?
2. A caller runs `EXEC dbo.usp_GetProductsByIDList @IDList = N'1,ABC,3';`. What happens?
3. Why is a delimited string a poor fit for invoice items?

<details>
<summary>Show answers</summary>

1. A table with one column named `value` and three rows: `1`, `2`, and `3`. The column is `nvarchar` if either argument is `nvarchar` or `nchar`; otherwise it is `varchar`. The values are strings until you convert them.
2. `CAST('ABC' AS int)` fails with a conversion error. Nothing in a delimited string prevents a caller from sending a value that is not a number.
3. Each item has several fields. We would need two delimiters and our own code to split and convert every value, and the values would have no names or types.

</details>

---

# Section 4 – Method 3: XML Parameters

In Section 3, we passed a list of IDs as a comma-separated string:

```text
1,2,3
```

This works well when each item is **one value**. But what if each item contains several values?

For example, we may want to insert several customers in one call. Each customer has a first name, a last name, and an email address. A comma-separated string cannot clearly show which value belongs to which field.

We need a format that can represent **structured data**. One solution is **XML (Extensible Markup Language)**.

> [!TIP]
> For a short introduction to both XML and JSON, see the [XML and JSON Primer](../XML-JSON-PRIMER.md).

## 4.1 What Is XML?

XML is a text-based format that describes data using **elements** and **attributes**.

```xml
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
</Customers>
```

The XML document contains:

- A root element: `<Customers>`.
- Two child elements: `<Customer>`.
- Three attributes for each customer: `FirstName`, `LastName`, and `Email`.

Unlike a comma-separated string, XML names every value, so it is clear what each value represents.

Elements can also contain other elements, so XML can describe **nested** data, such as an invoice with its items. We will use this in Section 4.4.

SQL Server has a built-in `xml` data type for storing and processing XML documents.

**Check your understanding**

1. How many elements and how many attributes does the XML document above contain in total?
2. Rewrite the first customer so that `FirstName` is a child element instead of an attribute.
3. Why can an invoice with several items not be described with attributes alone?
4. What must every XML document have at the top level?

<details>
<summary>Show answers</summary>

1. **3 elements** (`Customers` and two `Customer` elements) and **6 attributes** (three for each customer). The root element counts too, and every occurrence of an element is counted separately.
2. `<Customer LastName="Novak" Email="nina.novak@example.com"><FirstName>Nina</FirstName></Customer>`
3. An attribute holds a single value, and an element cannot have two attributes with the same name. Each item needs its own child element, which can repeat and contain its own values.
4. **One root element** that contains all other elements, such as `<Customers>`.

</details>

## 4.2 Reading XML in SQL Server

We have the XML document from Section 4.1, and we want an ordinary table:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

SQL Server reads XML with **methods** of the `xml` data type. A method belongs to a data type and is called on a value of that type, with a dot, like a method of an object in a programming language: `@Customers.value(...)`. The `xml` type has five methods (`value`, `nodes`, `query`, `exist`, and `modify`). We need two of them: `.value()` and `.nodes()`.

### Step 1 – Read one value with `.value()`

The `.value()` method reads **one** value from XML and converts it to a SQL type. The document has two customers, so we must say **which** customer we mean: we write the path to the customers in round brackets and add the position in square brackets, `[1]` for the first customer and `[2]` for the second. Then `/@FirstName` reads the attribute of that customer.

To build our table, each customer needs its own `SELECT` with one `.value()` call for each column, and `UNION ALL` combines the rows:

```sql
DECLARE @Customers xml = N'
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
</Customers>';

SELECT
    @Customers.value('(/Customers/Customer)[1]/@FirstName', 'nvarchar(50)') AS FirstName,
    @Customers.value('(/Customers/Customer)[1]/@LastName', 'nvarchar(50)') AS LastName,
    @Customers.value('(/Customers/Customer)[1]/@Email', 'nvarchar(50)') AS Email
UNION ALL
SELECT
    @Customers.value('(/Customers/Customer)[2]/@FirstName', 'nvarchar(50)'),
    @Customers.value('(/Customers/Customer)[2]/@LastName', 'nvarchar(50)'),
    @Customers.value('(/Customers/Customer)[2]/@Email', 'nvarchar(50)');
```

Result:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

> [!NOTE]
> The path in quotes is an **XPath** expression, the standard way to point to parts of an XML document:
>
> - `/Customers/Customer` — all `Customer` elements inside the root element `Customers`.
> - `(/Customers/Customer)[1]` — the first of those `Customer` elements.
> - `@FirstName` — the `FirstName` attribute. The `@` marks an attribute.

This gives the table we want, but it is not practical. Two customers with three columns already need six `.value()` calls, every new customer needs another `SELECT`, and we do not know in advance how many customers the document contains. To read every customer this way, we would need a loop: count the customers, then read position 1, 2, 3, … SQL works best with **sets**, not loops. We want all customers at once, as rows.

### Step 2 – Remove the position

Let's try the obvious idea: keep one `SELECT` from Step 1, but remove the round brackets and the position, so that each path points to **all** customers:

```sql
DECLARE @Customers xml = N'
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
</Customers>';

SELECT
    @Customers.value('/Customers/Customer/@FirstName', 'nvarchar(50)') AS FirstName, -- NEW: no position
    @Customers.value('/Customers/Customer/@LastName', 'nvarchar(50)') AS LastName,
    @Customers.value('/Customers/Customer/@Email', 'nvarchar(50)') AS Email;
```

The query fails:

*"XQuery [value()]: 'value()' requires a singleton (or empty sequence), found operand of type 'xdt:untypedAtomic \*'"*

In plain words: **`.value()` always returns exactly one value, but these paths can return many**, one for each customer. `.value()` cannot turn a document into rows. For that we need another method.

### Step 3 – One row per customer with `.nodes()`

The `.nodes()` method turns every element that matches a path into a **row**. It returns a table, so it is used in the `FROM` clause:

```text
@Customers (one xml value)                 tbl (one row per Customer)
                                           ┌───────────────────────────────────┐
<Customers>                                │ col                               │
                                           ├───────────────────────────────────┤
    <Customer FirstName="Nina" ... /> ───► │ <Customer FirstName="Nina" ... /> │  row 1
    <Customer FirstName="Ivan" ... /> ───► │ <Customer FirstName="Ivan" ... /> │  row 2
</Customers>                               └───────────────────────────────────┘
```

- The table has **one column**, and each row holds one `Customer` element.
- We **must** name the table and its column: `AS tbl(col)`. The names are our choice.

In a row, `tbl.col` is **one** customer, and `@FirstName` means "the `FirstName` attribute of this customer". An element cannot have the same attribute twice, so this path returns exactly one value, and no position is needed:

```sql
DECLARE @Customers xml = N'
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
</Customers>';

SELECT
    tbl.col.value('@FirstName', 'nvarchar(50)') AS FirstName -- one value per row
FROM @Customers.nodes('/Customers/Customer') AS tbl(col);    -- NEW: one row per Customer
```

Result:

| FirstName |
|---|
| Nina |
| Ivan |

The query does not depend on the number of customers: `.nodes()` returns as many rows as there are `Customer` elements.

### Step 4 – Read all columns: the pattern to use

The query is the same as in Step 3, with two more `.value()` calls:

```sql
DECLARE @Customers xml = N'
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
</Customers>';

SELECT
    tbl.col.value('@FirstName', 'nvarchar(50)') AS FirstName,
    tbl.col.value('@LastName', 'nvarchar(50)') AS LastName, -- NEW
    tbl.col.value('@Email', 'nvarchar(50)') AS Email        -- NEW
FROM @Customers.nodes('/Customers/Customer') AS tbl(col);
```

Result:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

**The XML document has been converted into relational rows and columns.**

1. `.nodes('/Customers/Customer')` creates one row for each customer.
2. In each row, `tbl.col` points to that customer's element.
3. `tbl.col.value('@FirstName', 'nvarchar(50)')` reads the `FirstName` attribute of that element and converts it to `nvarchar(50)`.

This process is called **XML shredding**.

> [!IMPORTANT]
> **This is the way to read XML into rows.** Steps 1 and 2 showed why the other ways do not work. Use this pattern whenever XML holds several elements of the same kind:
>
> ```sql
> SELECT
>     tbl.col.value('@Attribute1', 'data type') AS Column1,
>     tbl.col.value('@Attribute2', 'data type') AS Column2
> FROM @Xml.nodes('/Root/Element') AS tbl(col);
> ```
>
> `.nodes()` gives one row per element, and `.value()` with a path that starts with `@` reads the attributes of that element.

XML names are **case-sensitive**. The path `/customers/customer` does not match `<Customers><Customer>`, so the query returns no rows, without an error, and a misspelled attribute such as `@Firstname` returns `NULL`. If you get an empty result or unexpected `NULL` values, first check the letter case of every name.

> [!TIP]
> **How do I see what `.nodes()` returned?** `SELECT *` does not work: the column `col` can be used only through an XML method. Use a third method, `.query('.')`, which returns the current element (`.`) as XML:
>
> ```sql
> DECLARE @Customers xml = N'
> <Customers>
>     <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
>     <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
> </Customers>';
>
> SELECT tbl.col.query('.') AS CustomerXml
> FROM @Customers.nodes('/Customers/Customer') AS tbl(col);
> ```
>
> Each row shows one `<Customer ... />` element, as in the diagram in Step 3. This is useful when a path returns fewer rows than you expect.

## 4.3 Passing XML to a Stored Procedure

Now we can use XML as a stored procedure parameter. The following procedure inserts several customers, each with three fields, in one call.

### Step 1 – Create the procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_InsertCustomerBatch
    @Customers xml
AS
BEGIN
    INSERT INTO Customer (FirstName, LastName, Email)
    SELECT
        tbl.col.value('@FirstName', 'nvarchar(50)'),
        tbl.col.value('@LastName', 'nvarchar(50)'),
        tbl.col.value('@Email', 'nvarchar(50)')
    FROM @Customers.nodes('/Customers/Customer') AS tbl(col);
END;
GO
```

The procedure uses `INSERT INTO ... SELECT`. The XML parameter is converted into rows, and all customers are inserted with one SQL statement — no `WHILE` loop and no separate `INSERT` for each customer.

### Step 2 – Call the procedure

```sql
EXEC dbo.usp_InsertCustomerBatch
    @Customers = N'
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
    <Customer FirstName="Ana" LastName="Kovac" Email="ana.kovac@example.com" />
</Customers>';
```

### Step 3 – Verify the result

```sql
SELECT IDCustomer, FirstName, LastName, Email
FROM Customer
WHERE Email IN (
    N'nina.novak@example.com',
    N'ivan.horvat@example.com',
    N'ana.kovac@example.com'
);
```

## 4.4 Inserting a Parent and Its Children

In Section 1.2, we described the 1:N insert problem: an invoice header together with several invoice items. Because XML elements can contain other elements, one document can carry both:

```xml
<Invoice CustomerID="5" InvoiceDate="2026-11-04" InvoiceNumber="SO-TEST-001">
    <Lines>
        <Line ProductID="1" Quantity="2" UnitPrice="199.00" />
        <Line ProductID="2" Quantity="1" UnitPrice="49.90" />
        <Line ProductID="3" Quantity="5" UnitPrice="9.99" />
    </Lines>
</Invoice>
```

The `Invoice` element is the parent; its attributes hold the header values. The `<Lines>` element groups the child `Line` elements, one for each invoice item. This is the same 1:N relationship as between the `Invoice` and `InvoiceItem` tables, but in XML an item belongs to its invoice by being **inside** it, not through a foreign key (see the [XML and JSON Primer](../XML-JSON-PRIMER.md#15-elements-or-attributes)).

### Step 1 – Read the invoice header

Before writing the procedure, let's read the header. The document has only one `Invoice` element, so `.nodes('/Invoice')` returns **one row**:

```sql
DECLARE @Invoice xml = N'
<Invoice CustomerID="5" InvoiceDate="2026-11-04" InvoiceNumber="SO-TEST-001">
    <Lines>
        <Line ProductID="1" Quantity="2" UnitPrice="199.00" />
        <Line ProductID="2" Quantity="1" UnitPrice="49.90" />
        <Line ProductID="3" Quantity="5" UnitPrice="9.99" />
    </Lines>
</Invoice>';

SELECT
    tbl.col.value('@CustomerID', 'int') AS CustomerID,
    tbl.col.value('@InvoiceDate', 'date') AS InvoiceDate,
    tbl.col.value('@InvoiceNumber', 'nvarchar(20)') AS InvoiceNumber
FROM @Invoice.nodes('/Invoice') AS tbl(col);
```

Result:

| CustomerID | InvoiceDate | InvoiceNumber |
|---|---|---|
| 5 | 2026-11-04 | SO-TEST-001 |

### Step 2 – Read the invoice items

The items are nested inside `<Lines>`, so the path follows that nesting:

```sql
DECLARE @Invoice xml = N'
<Invoice CustomerID="5" InvoiceDate="2026-11-04" InvoiceNumber="SO-TEST-001">
    <Lines>
        <Line ProductID="1" Quantity="2" UnitPrice="199.00" />
        <Line ProductID="2" Quantity="1" UnitPrice="49.90" />
        <Line ProductID="3" Quantity="5" UnitPrice="9.99" />
    </Lines>
</Invoice>';

SELECT
    tbl.col.value('@ProductID', 'int') AS ProductID,
    tbl.col.value('@Quantity', 'int') AS Quantity,
    tbl.col.value('@UnitPrice', 'money') AS UnitPrice
FROM @Invoice.nodes('/Invoice/Lines/Line') AS tbl(col);
```

Result:

| ProductID | Quantity | UnitPrice |
|---|---|---|
| 1 | 2 | 199.00 |
| 2 | 1 | 49.90 |
| 3 | 5 | 9.99 |

The path `/Invoice/Lines/Line` follows the nesting of the document: `.nodes()` returns one row for each `Line` element.

The procedure uses both queries: the first for the `Invoice` row, the second for the `InvoiceItem` rows.

### Step 3 – Create the procedure

The procedure inserts the invoice header first, then uses its generated ID when inserting the items.

```sql
CREATE OR ALTER PROCEDURE dbo.usp_InvoiceInsertFromXml
    @Invoice xml
AS
BEGIN
    DECLARE @NewInvoiceID int;

    -- Insert the invoice header
    INSERT INTO Invoice (CustomerID, InvoiceDate, InvoiceNumber)
    SELECT
        tbl.col.value('@CustomerID', 'int'),
        tbl.col.value('@InvoiceDate', 'date'),
        tbl.col.value('@InvoiceNumber', 'nvarchar(20)')
    FROM @Invoice.nodes('/Invoice') AS tbl(col);

    -- Get the generated invoice ID
    SET @NewInvoiceID = SCOPE_IDENTITY();

    -- Insert all invoice items
    INSERT INTO InvoiceItem
    (
        InvoiceID,
        ProductID,
        Quantity,
        InitialPrice,
        Discount,
        TotalPrice
    )
    SELECT
        @NewInvoiceID,
        ProductID,
        Quantity,
        UnitPrice,
        0,
        Quantity * UnitPrice
    FROM
    (
        SELECT
            tbl.col.value('@ProductID', 'int') AS ProductID,
            tbl.col.value('@Quantity', 'int') AS Quantity,
            tbl.col.value('@UnitPrice', 'money') AS UnitPrice
        FROM @Invoice.nodes('/Invoice/Lines/Line') AS tbl(col)
    ) AS lines;
END;
GO
```

The procedure adds two things to the queries from Steps 1 and 2:

- `SCOPE_IDENTITY()` returns the ID generated for the header, and every item receives it.
- The inner query turns each item into typed columns, so the outer `SELECT` can compute `Quantity * UnitPrice` without repeating the `.value()` calls.

In this simplified example, `UnitPrice` becomes `InitialPrice`, `Discount` is set to `0`, and `TotalPrice` is calculated as `Quantity * UnitPrice`.

### Step 4 – Call the procedure

```sql
EXEC dbo.usp_InvoiceInsertFromXml
    @Invoice = N'
<Invoice CustomerID="5" InvoiceDate="2026-11-04" InvoiceNumber="SO-TEST-001">
    <Lines>
        <Line ProductID="1" Quantity="2" UnitPrice="199.00" />
        <Line ProductID="2" Quantity="1" UnitPrice="49.90" />
        <Line ProductID="3" Quantity="5" UnitPrice="9.99" />
    </Lines>
</Invoice>';
```

### Step 5 – Verify the result

```sql
SELECT
    i.IDInvoice,
    i.InvoiceNumber,
    i.InvoiceDate,
    ii.ProductID,
    ii.Quantity,
    ii.InitialPrice,
    ii.TotalPrice
FROM Invoice i
JOIN InvoiceItem ii ON ii.InvoiceID = i.IDInvoice
WHERE i.InvoiceNumber = N'SO-TEST-001';
```

The procedure inserts one invoice header and three related items in a single call.

As noted in Section 1.2, if inserting the items fails, the invoice header remains in the database; Lab 9 fixes this with a transaction ([Lab 9 exercises, Exercise 14](../exercises/lab09-transactions.md#exercise-14--finish-what-lab-8-started-intermediate)).

## 4.5 Reading Element Text

So far, every value was stored in an **attribute**. The [XML and JSON Primer](../XML-JSON-PRIMER.md#15-elements-or-attributes) shows the other style: each value in its own **child element**. This section reads that style, and an element that has both an attribute and text.

### Step 1 – Values in child elements

The customers from Section 4.2, written with child elements:

```sql
DECLARE @Customers xml = N'
<Customers>
    <Customer>
        <FirstName>Nina</FirstName>
        <LastName>Novak</LastName>
        <Email>nina.novak@example.com</Email>
    </Customer>
    <Customer>
        <FirstName>Ivan</FirstName>
        <LastName>Horvat</LastName>
        <Email>ivan.horvat@example.com</Email>
    </Customer>
</Customers>';

SELECT
    tbl.col.value('FirstName', 'nvarchar(50)') AS FirstName, -- NEW: child element, no @
    tbl.col.value('LastName', 'nvarchar(50)') AS LastName,
    tbl.col.value('Email', 'nvarchar(50)') AS Email
FROM @Customers.nodes('/Customers/Customer') AS tbl(col);
```

The query fails with the same error as in Section 4.2, Step 2: *"'value()' requires a singleton"*.

Why did `@Email` work in Section 4.2, but `Email` does not work here?

- An **attribute** can appear only once in an element, so `@Email` is always one value.
- A **child element** can repeat. A customer with two e-mail addresses, for example, is valid XML:

```xml
<Customer>
    <FirstName>Nina</FirstName>
    <Email>nina.novak@example.com</Email>
    <Email>nina@work.example.com</Email>
</Customer>
```

SQL Server cannot know in advance that every customer has only one `Email`, so `.value()` refuses the path. The same rule applies to `FirstName` and `LastName`: any child element could repeat. As in Section 4.2, Step 1, we say which one we want with `[1]`:

```sql
DECLARE @Customers xml = N'
<Customers>
    <Customer>
        <FirstName>Nina</FirstName>
        <LastName>Novak</LastName>
        <Email>nina.novak@example.com</Email>
    </Customer>
    <Customer>
        <FirstName>Ivan</FirstName>
        <LastName>Horvat</LastName>
        <Email>ivan.horvat@example.com</Email>
    </Customer>
</Customers>';

SELECT
    tbl.col.value('(FirstName)[1]', 'nvarchar(50)') AS FirstName, -- NEW: (FirstName)[1]
    tbl.col.value('(LastName)[1]', 'nvarchar(50)') AS LastName,
    tbl.col.value('(Email)[1]', 'nvarchar(50)') AS Email
FROM @Customers.nodes('/Customers/Customer') AS tbl(col);
```

Result:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

The result is the same as in Section 4.2, Step 4: only the way the values are written in the XML is different.

### Step 2 – Text of the element itself

An element can also have an attribute **and** text at the same time. Unlike the customers in Section 4.2, this element has text, so it cannot use the short form `<City ... />`. It needs a start tag and an end tag, and the attribute is written inside the start tag:

```text
<City PostalCode="10000">Zagreb</City>
└───────────┬───────────┘└─┬──┘└──┬──┘
            │              │      │
            │              │      └── end tag
            │              └── text: read with '.'
            └── start tag with the attribute PostalCode: read with '@PostalCode'
```

This time `.nodes()` returns the `City` elements themselves, so the value we want is the text of the element in the row, not of a child element. In a path, a dot (`.`) means **this element**, and `.value('.')` returns its text:

```sql
DECLARE @Cities xml = N'
<Cities>
    <City PostalCode="10000">Zagreb</City>
    <City PostalCode="21000">Split</City>
    <City PostalCode="31000">Osijek</City>
</Cities>';

SELECT
    tbl.col.value('.', 'nvarchar(50)') AS CityName,              -- NEW: . = this element
    tbl.col.value('@PostalCode', 'nvarchar(10)') AS PostalCode
FROM @Cities.nodes('/Cities/City') AS tbl(col);
```

Result:

| CityName | PostalCode |
|---|---|
| Zagreb | 10000 |
| Split | 21000 |
| Osijek | 31000 |

In each row, `tbl.col` is one `City` element: `.` reads its text, and `@PostalCode` reads its attribute. Neither needs `[1]`.

### Summary – when is `[1]` needed?

In every row, `tbl.col` is the element returned by `.nodes()`, and the path in `.value()` starts from that element:

| Path in `.value()` | Points to | How many can there be? | `[1]` needed? |
|---|---|---|---|
| `'.'` | the element itself | always one | No |
| `'@PostalCode'` | an attribute of the element | zero or one | No |
| `'(FirstName)[1]'` | a child element | zero, one, or more | **Yes** |

`[1]` is needed only when the path goes **down** to a child element.

## 4.6 Generating XML with FOR XML PATH

So far, we have received XML and converted it into SQL rows. SQL Server can also do the opposite: **convert query results into XML**. This is useful when an application or external system expects XML output.

We build the output step by step. SQL Server returns the XML as one line; the results below are formatted for readability.

### Step 1 – Turn rows into XML

Add `FOR XML PATH` to the end of an ordinary query:

```sql
SELECT
    c.FirstName,
    c.LastName,
    c.Email
FROM Customer c
WHERE c.IDCustomer <= 3
FOR XML PATH;
```

Result (first two rows):

```xml
<row>
    <FirstName>Gustavo</FirstName>
    <LastName>Achong</LastName>
    <Email>gustavo0@adventure-works.com</Email>
</row>
<row>
    <FirstName>Catherine</FirstName>
    <LastName>Abel</LastName>
    <Email>catherine0@adventure-works.com</Email>
</row>
...
```

Each row becomes a `<row>` element, and each column becomes a child element named after the column.

### Step 2 – Name the row element

The argument of `PATH` sets the name of the row element:

```sql
SELECT
    c.FirstName,
    c.LastName,
    c.Email
FROM Customer c
WHERE c.IDCustomer <= 3
FOR XML PATH('Customer'); -- NEW: Customer instead of row
```

Result (first row):

```xml
<Customer>
    <FirstName>Gustavo</FirstName>
    <LastName>Achong</LastName>
    <Email>gustavo0@adventure-works.com</Email>
</Customer>
...
```

### Step 3 – Add a root element

The result still has three elements side by side at the top level. An XML document must have exactly **one** root element, so we add it with `ROOT`:

```sql
SELECT
    c.FirstName,
    c.LastName,
    c.Email
FROM Customer c
WHERE c.IDCustomer <= 3
FOR XML PATH('Customer'), ROOT('Customers'); -- NEW: ROOT
```

Result:

```xml
<Customers>
    <Customer>
        <FirstName>Gustavo</FirstName>
        <LastName>Achong</LastName>
        <Email>gustavo0@adventure-works.com</Email>
    </Customer>
    ...
</Customers>
```

This is a valid XML document, but it is not yet the shape that `dbo.usp_InsertCustomerBatch` reads (Section 4.3). There, each customer is **one element**, and its values are **attributes** of that element:

```xml
<Customer FirstName="Gustavo" LastName="Achong" Email="gustavo0@adventure-works.com" />
```

Here, each value is still a separate child element.

### Step 4 – Create attributes with `@`

A column alias that starts with `@` creates an attribute instead of a child element. The `@` means "create an attribute", and the rest of the alias is the attribute's name. Here we keep the column names, so `[@FirstName]` creates the attribute `FirstName`. The square brackets are required: without them, SQL Server reads `@FirstName` as a variable and reports a syntax error.

```sql
SELECT
    c.FirstName AS [@FirstName], -- NEW: @ creates an attribute
    c.LastName AS [@LastName],
    c.Email AS [@Email]
FROM Customer c
WHERE c.IDCustomer <= 3
FOR XML PATH('Customer'), ROOT('Customers');
```

Result:

```xml
<Customers>
    <Customer FirstName="Gustavo" LastName="Achong" Email="gustavo0@adventure-works.com" />
    <Customer FirstName="Catherine" LastName="Abel" Email="catherine0@adventure-works.com" />
    <Customer FirstName="Kim" LastName="Abercrombie" Email="kim2@adventure-works.com" />
</Customers>
```

This is exactly the shape that `dbo.usp_InsertCustomerBatch` accepts (Section 4.3). `.nodes()` and `.value()` turn XML into rows; `FOR XML PATH` turns rows back into XML.

### Step 5 – Create nested elements with `/`

A `/` in a column alias creates nested elements. As with `@`, the alias needs square brackets:

```sql
SELECT
    c.IDCustomer AS [@IDCustomer],
    c.FirstName,
    c.LastName,
    c.Email AS [Contact/Email],        -- NEW: / creates nested elements
    c.PhoneNumber AS [Contact/Phone]
FROM Customer c
WHERE c.IDCustomer <= 3
FOR XML PATH('Customer'), ROOT('Customers');
```

Result (first customer):

```xml
<Customers>
    <Customer IDCustomer="1">
        <FirstName>Gustavo</FirstName>
        <LastName>Achong</LastName>
        <Contact>
            <Email>gustavo0@adventure-works.com</Email>
            <Phone>398-555-0132</Phone>
        </Contact>
    </Customer>
    ...
</Customers>
```

| SQL syntax | XML result |
|---|---|
| `FOR XML PATH` | One `<row>` element per row; columns become child elements |
| `FOR XML PATH('Customer')` | One `Customer` element per row |
| `ROOT('Customers')` | Wraps the result in a root element |
| `[@IDCustomer]` | Creates an attribute |
| `[Contact/Email]` | Creates a nested `Contact` element with an `Email` element |

## 4.7 Advantages and Limitations of XML

| Advantages | Limitations |
|---|---|
| Supports nested and hierarchical data | More verbose than simpler formats |
| Names every value, so items can have several fields | XML syntax and XQuery require additional learning |
| Built-in `xml` data type in SQL Server | XML processing introduces parsing overhead |
| Can convert XML into relational rows | Names are case-sensitive; a wrong or missing name silently returns no rows or `NULL` |
| Supports XML input and output | May be unnecessary when simpler formats are sufficient |

XML remains useful when integrating with systems that already exchange XML documents, such as certain SOAP-based services.

> [!TIP]
> Additional practice: [Exercise 7 of the Complex Parameters Exercises](../exercises/lab08-complex-parameters.md#exercise-7--xml-find-or-create-related-records-advanced) demonstrates a more advanced XML procedure that finds or creates related records across multiple tables.

In the next section, we will explore **JSON**, which represents the same kind of structured data in the format most web applications already use.

**Check your understanding**

1. In `.value('@ProductID', 'int')`, what does `@ProductID` read? How would you read the text of the element instead?
2. In the procedure in Section 4.4, how does each item get the ID of its invoice?
3. You change the path in Section 4.4 to `/invoice/lines/line`. What happens?
4. In `FOR XML PATH`, how do you create nested elements in the output?

<details>
<summary>Show answers</summary>

1. The **attribute** `ProductID` of the current element. To read the element's text, use `.`, as in Section 4.5.
2. The procedure inserts the header first. `SCOPE_IDENTITY()` returns the ID generated for it, and the `INSERT ... SELECT` puts that `@NewInvoiceID` into every item row.
3. The query returns **no rows**, without an error. XML names are case-sensitive, so the path does not match `<Invoice><Lines><Line>`.
4. Use a **slash** in the column alias. `[Contact/Email]` produces `<Contact><Email>...</Email></Contact>`.

</details>

---

# Section 5 – Method 4: JSON Parameters

XML represents structured data, but it is verbose. Modern web applications usually exchange the same kind of data using **JSON (JavaScript Object Notation)**.

JSON is widely used by REST APIs, web applications, and mobile applications because it is relatively simple, compact, and easy to process.

SQL Server can read JSON, convert it into relational rows, and generate JSON from query results.

In this section, we will learn how to use JSON as a stored procedure parameter.

> [!TIP]
> For a short introduction to JSON, its syntax, and how it compares with XML, see [Part 2 of the XML and JSON Primer](../XML-JSON-PRIMER.md#part-2--json).

## 5.1 What Is JSON?

JSON is a text-based format for representing structured data.

It supports objects, arrays, strings, numbers, Boolean values, and `null`.

Consider the first customer from Section 4.1, now represented as a JSON object:

```json
{
    "FirstName": "Nina",
    "LastName": "Novak",
    "Email": "nina.novak@example.com"
}
```

An **object** contains named properties and their values.

Both customers from Section 4.1 can be represented using a JSON array:

```json
[
    {
        "FirstName": "Nina",
        "LastName": "Novak",
        "Email": "nina.novak@example.com"
    },
    {
        "FirstName": "Ivan",
        "LastName": "Horvat",
        "Email": "ivan.horvat@example.com"
    }
]
```

The square brackets `[]` represent an array, while curly brackets `{}` represent objects.

In this example, the array contains two customer objects.

Unlike XML, JSON had no data type of its own before SQL Server 2025, so it is stored and passed as `nvarchar(max)`. The examples in this lab use `nvarchar(max)`.

> [!NOTE]
> SQL Server 2025 adds a native `json` data type, which checks the text when it is assigned. `DECLARE @Json json = N'{"a": 1';` fails at once because the closing `}` is missing. An `nvarchar(max)` variable accepts the same text without an error, because to SQL Server it is just a string. The JSON functions do not always catch the mistake later either: `JSON_VALUE(@Json, '$.a')` still returns `1`. All JSON functions in this lab work with both types.

**Check your understanding**

1. What is the difference between `{}` and `[]` in JSON?
2. In `{"Age": "22", "Points": 22}`, which value is a string and which is a number?
3. The second customer has no email address. How do you show that in JSON?
4. Why does an `nvarchar(max)` variable accept the text `{"a": 1` without an error?

<details>
<summary>Show answers</summary>

1. `{}` is an **object** with named properties. `[]` is an **array**, an ordered list of values, for example several objects.
2. `"22"` is a **string** because it is in double quotes. `22` is a **number**.
3. Use `null`: `"Email": null`. You can also leave the property out.
4. To SQL Server, `nvarchar(max)` is just text. Only the `json` data type checks that the text is valid JSON.

</details>

## 5.2 JSON Paths and JSON_VALUE

Unlike XML, JSON is read with ordinary **functions**, not methods: the JSON is passed as an argument, as in `JSON_VALUE(@Customer, ...)`. JSON is usually stored as `nvarchar`, and `nvarchar` has no methods.

Let's read the values of the customer object from Section 5.1:

```sql
DECLARE @Customer nvarchar(max) = N'
{
    "FirstName": "Nina",
    "LastName": "Novak",
    "Email": "nina.novak@example.com"
}';

SELECT
    JSON_VALUE(@Customer, '$.FirstName') AS FirstName,
    JSON_VALUE(@Customer, '$.LastName') AS LastName,
    JSON_VALUE(@Customer, '$.Email') AS Email;
```

Result:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |

The `JSON_VALUE` function extracts a single scalar value from a JSON document.

Its basic syntax is:

```sql
JSON_VALUE(json_expression, path)
```

The path tells SQL Server which property to read. The `$` symbol represents the root of the JSON document, so `$.FirstName` is the `FirstName` property of the root object.

`JSON_VALUE` always returns **text** (`nvarchar(4000)`), even when the JSON value is a number. To use the value as a number or a date, convert it yourself, for example `CAST(JSON_VALUE(@Json, '$.CustomerID') AS int)`. This is different from `.value()` in XML and from `OPENJSON ... WITH` in Section 5.3, where you give the data type directly.

A property can also hold another object. Here, `Address` is an object with its own properties, and a dot in the path moves one level down:

```sql
DECLARE @Customer nvarchar(max) = N'
{
    "FirstName": "Nina",
    "LastName": "Novak",
    "Email": "nina.novak@example.com",
    "Address": {
        "Street": "Ilica 10",
        "City": "Zagreb",
        "PostalCode": "10000"
    }
}';

SELECT
    JSON_VALUE(@Customer, '$.FirstName') AS FirstName,
    JSON_VALUE(@Customer, '$.Address.Street') AS Street,        -- NEW: property inside Address
    JSON_VALUE(@Customer, '$.Address.City') AS City,
    JSON_VALUE(@Customer, '$.Address.PostalCode') AS PostalCode;
```

Result:

| FirstName | Street | City | PostalCode |
|---|---|---|---|
| Nina | Ilica 10 | Zagreb | 10000 |

| JSON path | Meaning |
|---|---|
| `$` | Root of the JSON document |
| `$.FirstName` | Property `FirstName` |
| `$.Address.City` | Property `City` inside `Address` |

This path syntax comes from the SQL standard (SQL/JSON, part of ISO SQL:2016), so other databases, such as Oracle and PostgreSQL, use the same `$.Property` notation.

`JSON_VALUE` always returns **one** value. Let's try the same path on the customer **array** from Section 5.1:

```sql
DECLARE @Customers nvarchar(max) = N'
[
    { "FirstName": "Nina", "LastName": "Novak", "Email": "nina.novak@example.com" },
    { "FirstName": "Ivan", "LastName": "Horvat", "Email": "ivan.horvat@example.com" }
]';

SELECT JSON_VALUE(@Customers, '$.FirstName') AS FirstName;
```

Result:

| FirstName |
|---|
| NULL |

The root of this document is an array, not an object, so `$.FirstName` matches nothing and `JSON_VALUE` returns `NULL`, without an error. This is different from XML: in Section 4.2, Step 2, `.value()` raised an error for a path that could return several values. Here, the result is simply `NULL`, which is easy to miss. We could name one element by its index, as with `[1]` in XML. Note that JSON counts from 0: `$[0].FirstName` returns `Nina`, but we would need a separate call for every element, and we do not know in advance how many elements the array has.

## 5.3 Converting JSON Arrays into Rows – OPENJSON

Section 5.2 showed two limits of `JSON_VALUE`: it reads **one value per call**, so an array would need a separate call for every element, and it always returns **text**. The **`OPENJSON`** function solves both: it turns a JSON **array** into rows, one row per element, and with `WITH` (Step 2) every column gets its data type.

### Step 1 – Turn array elements into rows

Let's pass the customer array from Section 5.1 to `OPENJSON`. Without specifying columns, `OPENJSON` returns one row for each array element, with three default columns:

```sql
DECLARE @Customers nvarchar(max) = N'
[
    { "FirstName": "Nina", "LastName": "Novak", "Email": "nina.novak@example.com" },
    { "FirstName": "Ivan", "LastName": "Horvat", "Email": "ivan.horvat@example.com" }
]';

SELECT *
FROM OPENJSON(@Customers);
```

Result:

| key | value | type |
|---|---|---|
| 0 | `{ "FirstName": "Nina", "LastName": "Novak", "Email": "nina.novak@example.com" }` | 5 |
| 1 | `{ "FirstName": "Ivan", "LastName": "Horvat", "Email": "ivan.horvat@example.com" }` | 5 |

The columns represent:

- `key` — the array index, starting at zero.
- `value` — the array element itself; here, a whole customer object as JSON text.
- `type` — a numeric code for the JSON value type: `0` = null, `1` = string, `2` = number, `3` = true/false, `4` = array, `5` = object. Here every element is an object, so the type is `5`.

This is similar to `.nodes()` in Section 4.2: one row per customer, but each row still holds the whole customer, not separate values.

To see the other type codes, run `OPENJSON` on a single **object**: it returns one row for each property, with `key` holding the property name. A customer with values of every kind shows all six codes:

```sql
DECLARE @Customer nvarchar(max) = N'
{
    "CustomerID": 1,
    "FirstName": "Nina",
    "Active": true,
    "Phone": null,
    "Emails": ["nina.novak@example.com", "nina@work.example.com"],
    "Address": { "City": "Zagreb", "PostalCode": "10000" }
}';

SELECT *
FROM OPENJSON(@Customer);
```

| key | value | type |
|---|---|---|
| CustomerID | 1 | 2 (number) |
| FirstName | Nina | 1 (string) |
| Active | true | 3 (true/false) |
| Phone | NULL | 0 (null) |
| Emails | `["nina.novak@example.com", "nina@work.example.com"]` | 4 (array) |
| Address | `{ "City": "Zagreb", "PostalCode": "10000" }` | 5 (object) |

The `type` column only describes the JSON value. It is not a SQL data type: those you choose yourself in Step 2.

### Step 2 – Define columns with WITH

In Step 1, every row still holds the whole customer as one piece of JSON text in the `value` column. We could read each property from it with `JSON_VALUE`, but that would be one call per column, and every value would be text.

The `WITH` clause does this work in one place: it names the columns, says which property each column comes from, and gives each column its data type. It is the JSON counterpart of the `.value()` calls that turned XML elements into columns in Section 4.2:

```sql
DECLARE @Customers nvarchar(max) = N'
[
    { "FirstName": "Nina", "LastName": "Novak", "Email": "nina.novak@example.com" },
    { "FirstName": "Ivan", "LastName": "Horvat", "Email": "ivan.horvat@example.com" }
]';

SELECT *
FROM OPENJSON(@Customers)
WITH
(
    FirstName nvarchar(50) '$.FirstName',
    LastName  nvarchar(50) '$.LastName',
    Email     nvarchar(50) '$.Email'
);
```

Result:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

The `WITH` clause defines, for every column:

1. The SQL column name.
2. The SQL data type.
3. The JSON path containing the value.

For example, `FirstName nvarchar(50) '$.FirstName'` means: create a column named `FirstName`, convert its value to `nvarchar(50)`, and read it from the `FirstName` property.

`WITH` is needed when the array elements are **objects** with several properties. When the elements are simple values, such as a list of IDs, the `value` column already holds what we need, so no `WITH` is required. This is a JSON alternative to the delimited string from Section 3:

```sql
SELECT CAST(value AS int) AS ProductID
FROM OPENJSON(N'[1, 2, 3]');
```

| ProductID |
|---|
| 1 |
| 2 |
| 3 |

As with `STRING_SPLIT`, `value` is text, so we convert it with `CAST`.

**The JSON array has now become a relational result set.** This is the JSON counterpart of XML shredding with `.nodes()` and `.value()`; the result is the same as in Section 4.2, Step 4.

> [!IMPORTANT]
> **Use `OPENJSON ... WITH` to read JSON into rows.** It works for an array (one row per element) and for a single object (one row, as for the invoice header in Section 5.5), and every column gets its data type. Use `JSON_VALUE` only when you need one value and text is enough.
>
> ```sql
> SELECT Column1, Column2
> FROM OPENJSON(@Json, '$.Path')
> WITH
> (
>     Column1 data_type '$.Property1',
>     Column2 data_type '$.Property2'
> );
> ```

JSON property names are **case-sensitive**. The path `'$.firstName'` does not match the property `"FirstName"`, so the `FirstName` column is `NULL` in every row, without an error. The same happens with a misspelled or missing property, in `OPENJSON ... WITH` and in `JSON_VALUE`. If you get unexpected `NULL` values, first check the letter case of every property name in your paths.

> [!NOTE]
> **Can `OPENJSON` and `JSON_VALUE` be combined?** Yes: `JSON_VALUE(j.value, '$.FirstName')` reads a property from the `value` column of Step 1. `WITH` does the same job more briefly, and with data types.

## 5.4 Passing JSON to a Stored Procedure

Now we can use `OPENJSON` inside a stored procedure.

Our goal is to insert multiple customers using one JSON parameter.

### Step 1 – Create the procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_InsertCustomerBatchFromJson
    @JsonCustomers nvarchar(max)
AS
BEGIN
    INSERT INTO Customer (FirstName, LastName, Email)
    SELECT FirstName, LastName, Email
    FROM OPENJSON(@JsonCustomers)
    WITH
    (
        FirstName nvarchar(50) '$.FirstName',
        LastName  nvarchar(50) '$.LastName',
        Email     nvarchar(50) '$.Email'
    );
END;
GO
```

The procedure receives one string containing JSON data.

`OPENJSON` converts the array into rows, and `INSERT INTO ... SELECT` inserts all customers using one SQL statement.

### Step 2 – Call the procedure

```sql
EXEC dbo.usp_InsertCustomerBatchFromJson
    @JsonCustomers = N'
[
    {
        "FirstName": "Ruđer",
        "LastName": "Bošković",
        "Email": "rudjer.boskovic@example.com"
    },
    {
        "FirstName": "Janica",
        "LastName": "Kostelić",
        "Email": "janica.kostelic@example.com"
    }
]';
```

### Step 3 – Verify the result

```sql
SELECT IDCustomer, FirstName, LastName, Email
FROM Customer
WHERE Email IN
(
    N'rudjer.boskovic@example.com',
    N'janica.kostelic@example.com'
);
```

The procedure can handle a larger array without changing its SQL code.

## 5.5 Inserting a Parent and Its Children

Now we insert an invoice with its items from one JSON document, as we did with XML in Section 4.4. Here is the same invoice, written as JSON:

```json
{
    "Invoice": {
        "CustomerID": 5,
        "InvoiceDate": "2026-11-04",
        "InvoiceNumber": "SO-TEST-002",
        "Lines": [
            { "ProductID": 1, "Quantity": 2, "UnitPrice": 199.00 },
            { "ProductID": 2, "Quantity": 1, "UnitPrice": 49.90 },
            { "ProductID": 3, "Quantity": 5, "UnitPrice": 9.99 }
        ]
    }
}
```

This document contains two levels of information:

- **Invoice header** — customer ID, invoice date, and invoice number.
- **Invoice lines** — an array of products, quantities, and prices.

### Step 1 – Read the invoice header

We read the header the same way as in Section 4.4, where `.nodes('/Invoice')` returned **one row**. `OPENJSON` with the path `'$.Invoice'` starts at the `Invoice` object. With a `WITH` clause, an object gives exactly **one row** (without `WITH`, it would give one row per property, as in Section 5.3), and `WITH` defines its columns and data types:

```sql
DECLARE @Json nvarchar(max) = N'
{
    "Invoice": {
        "CustomerID": 5,
        "InvoiceDate": "2026-11-04",
        "InvoiceNumber": "SO-TEST-002",
        "Lines": [
            { "ProductID": 1, "Quantity": 2, "UnitPrice": 199.00 },
            { "ProductID": 2, "Quantity": 1, "UnitPrice": 49.90 },
            { "ProductID": 3, "Quantity": 5, "UnitPrice": 9.99 }
        ]
    }
}';

SELECT
    CustomerID,
    InvoiceDate,
    InvoiceNumber
FROM OPENJSON(@Json, '$.Invoice')
WITH
(
    CustomerID    int          '$.CustomerID',
    InvoiceDate   date         '$.InvoiceDate',
    InvoiceNumber nvarchar(20) '$.InvoiceNumber'
);
```

Result:

| CustomerID | InvoiceDate | InvoiceNumber |
|---|---|---|
| 5 | 2026-11-04 | SO-TEST-002 |

The paths in `WITH` are relative to the `Invoice` object, so `'$.CustomerID'` is the `CustomerID` property of the invoice. The `Lines` property is not listed in `WITH`, so it is ignored here; Step 2 reads it.

The header could also be read with `JSON_VALUE(@Json, '$.Invoice.CustomerID')` and similar calls (Section 5.2), but the values would then arrive as text. With `OPENJSON ... WITH`, each value already has its data type, and the header and the items are read in the same way.

### Step 2 – Read the invoice items

The `Lines` array becomes rows with `OPENJSON` and a path pointing directly to that array:

```sql
DECLARE @Json nvarchar(max) = N'
{
    "Invoice": {
        "CustomerID": 5,
        "InvoiceDate": "2026-11-04",
        "InvoiceNumber": "SO-TEST-002",
        "Lines": [
            { "ProductID": 1, "Quantity": 2, "UnitPrice": 199.00 },
            { "ProductID": 2, "Quantity": 1, "UnitPrice": 49.90 },
            { "ProductID": 3, "Quantity": 5, "UnitPrice": 9.99 }
        ]
    }
}';

SELECT *
FROM OPENJSON(@Json, '$.Invoice.Lines')
WITH
(
    ProductID int '$.ProductID',
    Quantity  int '$.Quantity',
    UnitPrice money '$.UnitPrice'
);
```

Result:

| ProductID | Quantity | UnitPrice |
|---|---|---|
| 1 | 2 | 199.00 |
| 2 | 1 | 49.90 |
| 3 | 5 | 9.99 |

The second argument of `OPENJSON`, `'$.Invoice.Lines'`, tells SQL Server to start reading from the `Lines` array inside the `Invoice` object.

The procedure uses both queries: the first for the `Invoice` row, the second for the `InvoiceItem` rows.

### Step 3 – Create the procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_InvoiceInsertFromJson
    @Json nvarchar(max)
AS
BEGIN
    DECLARE @NewInvoiceID int;

    -- Insert the invoice header
    INSERT INTO Invoice (CustomerID, InvoiceDate, InvoiceNumber)
    SELECT
        CustomerID,
        InvoiceDate,
        InvoiceNumber
    FROM OPENJSON(@Json, '$.Invoice')
    WITH
    (
        CustomerID    int          '$.CustomerID',
        InvoiceDate   date         '$.InvoiceDate',
        InvoiceNumber nvarchar(20) '$.InvoiceNumber'
    );

    -- Get the generated invoice ID
    SET @NewInvoiceID = SCOPE_IDENTITY();

    -- Insert all invoice items
    INSERT INTO InvoiceItem
    (
        InvoiceID,
        ProductID,
        Quantity,
        InitialPrice,
        Discount,
        TotalPrice
    )
    SELECT
        @NewInvoiceID,
        ProductID,
        Quantity,
        UnitPrice,
        0,
        Quantity * UnitPrice
    FROM OPENJSON(@Json, '$.Invoice.Lines')
    WITH
    (
        ProductID int '$.ProductID',
        Quantity  int '$.Quantity',
        UnitPrice money '$.UnitPrice'
    );
END;
GO
```

The structure follows the XML procedure from Section 4.4: insert the parent, read `SCOPE_IDENTITY()`, then insert all children with one `INSERT ... SELECT`.

### Step 4 – Call the procedure

```sql
EXEC dbo.usp_InvoiceInsertFromJson
    @Json = N'
{
    "Invoice": {
        "CustomerID": 5,
        "InvoiceDate": "2026-11-04",
        "InvoiceNumber": "SO-TEST-002",
        "Lines": [
            { "ProductID": 1, "Quantity": 2, "UnitPrice": 199.00 },
            { "ProductID": 2, "Quantity": 1, "UnitPrice": 49.90 },
            { "ProductID": 3, "Quantity": 5, "UnitPrice": 9.99 }
        ]
    }
}';
```

### Step 5 – Verify the result

```sql
SELECT
    i.IDInvoice,
    i.InvoiceNumber,
    i.InvoiceDate,
    ii.ProductID,
    ii.Quantity,
    ii.InitialPrice,
    ii.TotalPrice
FROM Invoice i
JOIN InvoiceItem ii ON ii.InvoiceID = i.IDInvoice
WHERE i.InvoiceNumber = N'SO-TEST-002';
```

The result should contain three items linked to the same invoice. As in Section 4.4, if inserting the items fails, the invoice header remains in the database; Lab 9 fixes this with a transaction.

## 5.6 Generating JSON with FOR JSON PATH

So far, we have converted JSON into SQL rows. SQL Server can also do the opposite: **convert query results into JSON**. This is useful when sending data to REST APIs or other applications that expect JSON.

As with XML in Section 4.6, we build the output step by step. SQL Server returns the JSON as one line; the results below are formatted for readability.

### Step 1 – Turn rows into JSON

Add `FOR JSON PATH` to the end of an ordinary query:

```sql
SELECT
    c.FirstName,
    c.LastName,
    c.Email
FROM Customer c
WHERE c.IDCustomer <= 3
FOR JSON PATH;
```

Result:

```json
[
    { "FirstName": "Gustavo", "LastName": "Achong", "Email": "gustavo0@adventure-works.com" },
    { "FirstName": "Catherine", "LastName": "Abel", "Email": "catherine0@adventure-works.com" },
    { "FirstName": "Kim", "LastName": "Abercrombie", "Email": "kim2@adventure-works.com" }
]
```

Each row becomes one JSON object, and the column names become property names. Unlike `FOR XML PATH`, we do not need to name anything: this is already exactly the shape that `dbo.usp_InsertCustomerBatchFromJson` accepts (Section 5.4). `OPENJSON` turns JSON into rows; `FOR JSON PATH` turns rows back into JSON.

### Step 2 – Add a root

`ROOT` wraps the array in an object with one property:

```sql
SELECT
    c.FirstName,
    c.LastName,
    c.Email
FROM Customer c
WHERE c.IDCustomer <= 3
FOR JSON PATH, ROOT('Customers'); -- NEW: ROOT
```

Result:

```json
{
    "Customers": [
        { "FirstName": "Gustavo", "LastName": "Achong", "Email": "gustavo0@adventure-works.com" },
        ...
    ]
}
```

### Step 3 – Create nested objects with a dot

A **dot** in a column alias creates a nested object. As with `@` and `/` in XML, the alias needs square brackets:

```sql
SELECT
    c.IDCustomer,
    c.FirstName,
    c.LastName,
    c.Email AS [Contact.Email],        -- NEW: dot creates a nested object
    c.PhoneNumber AS [Contact.Phone]
FROM Customer c
WHERE c.IDCustomer <= 3
FOR JSON PATH, ROOT('Customers');
```

Result (first customer):

```json
{
    "Customers": [
        {
            "IDCustomer": 1,
            "FirstName": "Gustavo",
            "LastName": "Achong",
            "Contact": {
                "Email": "gustavo0@adventure-works.com",
                "Phone": "398-555-0132"
            }
        },
        ...
    ]
}
```

| SQL syntax | JSON result |
|---|---|
| `FOR JSON PATH` | Creates one object per row, all inside an array |
| `c.FirstName` | Creates a property named `FirstName` |
| `ROOT('Customers')` | Wraps the array in a root object |
| `[Contact.Email]` | Creates a nested `Contact` object with an `Email` property |

This is the JSON counterpart of `FOR XML PATH`: JSON uses dots where XML uses slashes to create nested structures.

## 5.7 Advantages and Limitations of JSON

| Advantages | Limitations |
|---|---|
| Widely used by web applications and REST APIs | JSON input must be parsed |
| Supports objects, arrays, and nested structures | Data types are checked during extraction and conversion |
| No predefined type is required | Missing or misspelled properties (names are case-sensitive) return `NULL` without an error |
| Can represent complex data in one parameter | Additional validation may be required |
| Supports both input and output | Large JSON documents introduce parsing overhead |

JSON is particularly useful when the application already works with JSON data.

For example, a REST API can receive a JSON request and pass the relevant document to a stored procedure.

However, JSON is not always the best choice: the procedure must parse the text and check every value.

> [!TIP]
> **Real-world example:** The optional [`OBP REST Demo`](../demos/obp-rest-demo/) demonstrates how a FastAPI application receives JSON through an HTTP request and uses a SQL Server stored procedure to insert an invoice with multiple items.

All three methods so far — delimited strings, XML, and JSON — send text that SQL Server must take apart. In the next section, we will explore **Table-Valued Parameters (TVPs)**, which pass typed rows directly, without any parsing.

**Check your understanding**

1. When do you use `JSON_VALUE`, and when `OPENJSON`?
2. In `OPENJSON(@Json, '$.Invoice.Lines')`, what does the second argument do?
3. In the `WITH` clause, what does `Quantity int '$.Quantity'` define? What do you get for a line that has no `Quantity` property?
4. In `FOR JSON PATH`, how do you create a nested object? How does this differ from `FOR XML PATH`?

<details>
<summary>Show answers</summary>

1. `JSON_VALUE` reads **one** scalar value and always returns it as text. `OPENJSON` turns an **array** into rows, such as the invoice lines, or an **object** into one row, such as the invoice header; with `WITH`, each column gets its data type.
2. It sets the starting point: `OPENJSON` returns one row for each element of the `Lines` array. The paths in `WITH` are relative to that element.
3. A column named `Quantity`, of type `int`, read from the `Quantity` property. A missing property gives `NULL`, without an error.
4. Use a **dot** in the column alias: `[Contact.Email]` creates a `Contact` object with an `Email` property. `FOR XML PATH` uses a slash for the same purpose.

</details>

---

# Section 6 – Method 5: Table-Valued Parameters (TVPs)

In the previous sections, we passed collections as delimited strings, XML, and JSON.

All three approaches send **text**, and SQL Server must extract and convert the values before it can use them as relational data.

What if we could pass a **table directly to a stored procedure**?

SQL Server supports exactly this through **Table-Valued Parameters (TVPs)**.

## 6.1 What Is a Table-Valued Parameter?

A Table-Valued Parameter allows a stored procedure to receive multiple rows and columns as one parameter.

Consider the two customers from Sections 4.1 and 5.1.

With XML, we passed:

```xml
<Customers>
    <Customer FirstName="Nina" LastName="Novak" Email="nina.novak@example.com" />
    <Customer FirstName="Ivan" LastName="Horvat" Email="ivan.horvat@example.com" />
</Customers>
```

With JSON, we passed:

```json
[
    { "FirstName": "Nina", "LastName": "Novak", "Email": "nina.novak@example.com" },
    { "FirstName": "Ivan", "LastName": "Horvat", "Email": "ivan.horvat@example.com" }
]
```

With a TVP, we pass the customers as a table:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

The stored procedure can use this table directly in SQL queries, including `SELECT`, `JOIN`, and `WHERE`.

There is no need for XML methods or `OPENJSON`: the values already arrive in named, typed columns.

We start with customers. In Section 6.4, we pass the items of an invoice.

## 6.2 Defining a Table Type

Before using a TVP, we must define its structure.

SQL Server already provides built-in data types such as:

```sql
int
nvarchar(50)
date
money
```

But there is no built-in type representing a table with the columns `FirstName`, `LastName`, and `Email`.

We must create one.

### Step 1 – Create a user-defined table type

```sql
CREATE TYPE dbo.CustomerInput AS TABLE
(
    FirstName nvarchar(50) NOT NULL,
    LastName nvarchar(50) NOT NULL,
    Email nvarchar(50) NOT NULL
);
GO
```

This statement creates a new table type named `dbo.CustomerInput`.

It defines the structure of a table with three columns, using the same data types as the matching columns of the `Customer` table.

`CREATE TYPE ... AS TABLE` does not create a table that stores customers. It creates a reusable structure for declaring table variables and procedure parameters.

> [!NOTE]
> If you run this section again, `CREATE TYPE` fails because the type already exists. A type cannot be dropped while a procedure uses it: first drop the procedures that use the type, then the type itself with `DROP TYPE`.

### Step 2 – Declare a variable of this type

Now that the type exists, we can declare a table variable of this type and insert rows into it:

```sql
DECLARE @Customers dbo.CustomerInput;

INSERT INTO @Customers (FirstName, LastName, Email)
VALUES
    (N'Nina', N'Novak', N'nina.novak@example.com'),
    (N'Ivan', N'Horvat', N'ivan.horvat@example.com');

SELECT *
FROM @Customers;
```

Result:

| FirstName | LastName | Email |
|---|---|---|
| Nina | Novak | nina.novak@example.com |
| Ivan | Horvat | ivan.horvat@example.com |

This is the same result we got from XML in Section 4.2 and from JSON in Section 5.3, but nothing had to be extracted or converted: `@Customers` already **is** a table.

We can insert rows, query its contents, and use it in joins.

The important difference is that it is a **table variable**, not a permanent table stored under a name such as `dbo.Customer`.

## 6.3 Passing a Table to a Stored Procedure

Now we insert several customers in one call, as we did with XML in Section 4.3 and with JSON in Section 5.4.

### Step 1 – Create the procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_InsertCustomerBatchFromTvp
    @Customers dbo.CustomerInput READONLY
AS
BEGIN
    INSERT INTO Customer (FirstName, LastName, Email)
    SELECT FirstName, LastName, Email
    FROM @Customers;
END;
GO
```

Notice the parameter declaration:

```sql
@Customers dbo.CustomerInput READONLY
```

It contains three important parts:

| Part | Meaning |
|---|---|
| `@Customers` | Parameter name |
| `dbo.CustomerInput` | User-defined table type |
| `READONLY` | The procedure cannot modify the parameter |

Unlike ordinary scalar parameters, TVPs must be declared with `READONLY`.

Compare the procedure with Sections 4.3 and 5.4: the `INSERT ... SELECT` is the same, but the `FROM` clause reads the parameter directly, without `.nodes()` or `OPENJSON`.

### Step 2 – Call the procedure

We fill a table variable and pass it to the procedure:

```sql
DECLARE @NewCustomers dbo.CustomerInput;

INSERT INTO @NewCustomers (FirstName, LastName, Email)
VALUES
    (N'Nikola', N'Tesla', N'nikola.tesla@example.com'),
    (N'Marija', N'Jurić', N'marija.juric@example.com');

EXEC dbo.usp_InsertCustomerBatchFromTvp
    @Customers = @NewCustomers;
```

Run this entire block together so that `@NewCustomers` remains in scope.

### Step 3 – Verify the result

```sql
SELECT IDCustomer, FirstName, LastName, Email
FROM Customer
WHERE Email IN
(
    N'nikola.tesla@example.com',
    N'marija.juric@example.com'
);
```

The procedure can accept any number of customers without changing its definition.

### Why READONLY?

Inside the procedure, we can read the TVP, as `dbo.usp_InsertCustomerBatchFromTvp` does. Try to create a procedure that changes it:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_TryToChangeCustomers
    @Customers dbo.CustomerInput READONLY
AS
BEGIN
    DELETE FROM @Customers;
END;
GO
```

SQL Server refuses to create it: *"The table-valued parameter "@Customers" is READONLY and cannot be modified."* The procedure can use the input data, but it cannot change the collection supplied by the caller.

If we need to modify the data, we can copy it into a local table variable or temporary table.

## 6.4 Practical Example – Inserting an Invoice with Multiple Items

In Sections 4.4 and 5.5, we inserted the same invoice from an XML document and from a JSON document. Now we insert it with a TVP, still in **one stored procedure call**.

For this example, we will use:

- **Scalar parameters** for the invoice header.
- A **Table-Valued Parameter** for the invoice items.

The header contains a fixed number of values, while the number of items can vary.

### Step 1 – Define the table type

Each invoice item contains three values:

| ProductID | Quantity | UnitPrice |
|---|---|---|
| 1 | 2 | 199.00 |
| 2 | 1 | 49.90 |
| 3 | 5 | 9.99 |

Create a table type representing these items:

```sql
CREATE TYPE dbo.InvoiceLineInput AS TABLE
(
    ProductID int NOT NULL,
    Quantity int NOT NULL,
    UnitPrice money NOT NULL
);
GO
```

Like `dbo.CustomerInput`, this type has several columns; each row is one invoice item.

### Step 2 – Create the procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_InvoiceInsert
    @CustomerID int,
    @InvoiceDate date,
    @InvoiceNumber nvarchar(20),
    @Lines dbo.InvoiceLineInput READONLY
AS
BEGIN
    DECLARE @NewInvoiceID int;

    -- Insert the invoice header
    INSERT INTO Invoice (CustomerID, InvoiceDate, InvoiceNumber)
    VALUES (@CustomerID, @InvoiceDate, @InvoiceNumber);

    -- Get the generated invoice ID
    SET @NewInvoiceID = SCOPE_IDENTITY();

    -- Insert all invoice items
    INSERT INTO InvoiceItem
    (
        InvoiceID,
        ProductID,
        Quantity,
        InitialPrice,
        Discount,
        TotalPrice
    )
    SELECT
        @NewInvoiceID,
        ProductID,
        Quantity,
        UnitPrice,
        0,
        Quantity * UnitPrice
    FROM @Lines;
END;
GO
```

The body of the procedure is the same as in Sections 4.4 and 5.5: insert the header, read `SCOPE_IDENTITY()`, then insert all items with one `INSERT ... SELECT`. Only the input is new: the header arrives as three scalar parameters, and the items arrive as typed rows in `@Lines`, so the procedure reads them with a plain `FROM @Lines`.

The same simplified mapping as in Section 4.4 applies: `UnitPrice` becomes `InitialPrice`, `Discount` is `0`, and `TotalPrice` is `Quantity * UnitPrice`.

As in Sections 4.4 and 5.5, if inserting the items fails, the invoice header remains in the database; Lab 9 fixes this with a transaction.

### Step 3 – Prepare the items and call the procedure

Declare a variable of our table type and fill it with three invoice items:

```sql
DECLARE @InvoiceLines dbo.InvoiceLineInput;

INSERT INTO @InvoiceLines (ProductID, Quantity, UnitPrice)
VALUES
    (1, 2, 199.00),
    (2, 1, 49.90),
    (3, 5, 9.99);

EXEC dbo.usp_InvoiceInsert
    @CustomerID = 5,
    @InvoiceDate = '2026-11-04',
    @InvoiceNumber = N'SO-TEST-003',
    @Lines = @InvoiceLines;
```

Run this entire block together so that `@InvoiceLines` remains in scope.

The procedure receives the header through three scalar parameters and all three items through one TVP.

### Step 4 – Verify the result

Find the invoice and its items using the invoice number supplied in the procedure call:

```sql
SELECT
    i.IDInvoice,
    i.InvoiceNumber,
    i.InvoiceDate,
    ii.ProductID,
    ii.Quantity,
    ii.InitialPrice,
    ii.TotalPrice
FROM Invoice i
JOIN InvoiceItem ii ON ii.InvoiceID = i.IDInvoice
WHERE i.InvoiceNumber = N'SO-TEST-003';
```

The result should contain three items linked to the same invoice.

### How an application calls the procedure

In SSMS, we act as the caller: we declare a variable, fill it, and pass it. An application does not send this code. It builds the rows in its own table-like structure (for example, a `DataTable` in .NET) whose columns must match the type: **the same number of columns, in the same order, with compatible data types**. It then sends the rows together with the name of the table type, and SQL Server checks them against the type definition:

```text
Application (e.g. a DataTable in .NET)     SQL Server: dbo.InvoiceLineInput

┌───────────┬──────────┬───────────┐       ┌───────────┬──────────┬───────────┐
│ ProductID │ Quantity │ UnitPrice │       │ ProductID │ Quantity │ UnitPrice │
│ int       │ int      │ decimal   │  ───► │ int       │ int      │ money     │
├───────────┼──────────┼───────────┤       └───────────┴──────────┴───────────┘
│ 1         │ 2        │ 199.00    │
│ 2         │ 1        │ 49.90     │
│ 3         │ 5        │ 9.99      │
└───────────┴──────────┴───────────┘

 + the type name "dbo.InvoiceLineInput"

Same number of columns, same order, compatible types  ───►  the procedure runs
Anything else, for example a missing column           ───►  error: the procedure does not run
```

The rows travel as **typed values, not text**: each value travels in its own data type, so `199.00` arrives as a `money` value, not as the characters `1`, `9`, `9`, `.`, `0`, `0`. SQL Server does not have to split or convert anything, as it did with `STRING_SPLIT`, XML, and JSON, and no value can ever become SQL code.

The table type is a contract between the application and the procedure: if you add a column to `dbo.InvoiceLineInput`, every application that fills it must change too.

### Comparing the three versions

We have now inserted the same invoice in three ways. The procedure body is the same; only the way the input arrives is different:

| | 4.4 – XML | 5.5 – JSON | 6.4 – TVP |
|---|---|---|---|
| Header | `.nodes('/Invoice')` and `.value()` | `OPENJSON(@Json, '$.Invoice') WITH (...)` | Three scalar parameters |
| Items | `.nodes('/Invoice/Lines/Line')` and `.value()` | `OPENJSON(@Json, '$.Invoice.Lines') WITH (...)` | `FROM @Lines` |
| Data types checked | When the procedure shreds the XML | When the procedure shreds the JSON | When the caller fills the TVP |

## 6.5 Advantages and Limitations of TVPs

| Advantages | Limitations |
|---|---|
| Strong typing — columns have defined SQL data types | Requires a user-defined table type |
| Supports multiple rows and columns | TVP parameters must be `READONLY` |
| Can be used directly in joins and queries | Changing a table type is expensive: it cannot be altered, so every procedure that uses it must be dropped and recreated, and every application that fills it must change at the same time |
| Avoids parsing delimited strings, XML, or JSON | Client applications must support sending TVPs |

TVPs are particularly useful when an application needs to pass a collection of relational records directly to SQL Server, and they are commonly used from .NET applications.

In the next section, we will compare all five approaches and discuss when each method is most appropriate.

**Check your understanding**

1. Does `CREATE TYPE dbo.CustomerInput AS TABLE` create a table that stores customers?
2. Why must a TVP be declared `READONLY`, and what do you do if you need to modify the input?
3. In Section 6.4, why is the invoice header passed as scalar parameters and the items as a TVP?
4. You add a `Discount` column to `dbo.InvoiceLineInput`. What has to change?

<details>
<summary>Show answers</summary>

1. No. It creates a reusable **structure** for declaring table variables and procedure parameters. No data is stored.
2. SQL Server requires TVPs to be read-only: the procedure can query the rows but cannot change them, so the caller's data stays as it was sent. To modify the data, copy it into a local table variable or a temporary table.
3. The header has a fixed number of values; the number of items varies.
4. A table type cannot be altered, so you drop the procedures that use it, drop and recreate the type, and recreate the procedures. Every application that fills the type must also send the new column, because its columns must match the type.

</details>

---

# Section 7 – Choosing the Right Method

Throughout this lab, we explored five approaches to passing collections of data to SQL Server.

Each method solves a similar problem: **how to send multiple values or structured records to a stored procedure in a single call**.

However, the methods differ in how data is represented, processed, and validated.

The goal is not to memorize five different solutions. It is to understand **which method is appropriate for a particular situation**.

## 7.1 Comparing the Methods

The following table summarizes the main characteristics of each approach.

| Method | Parameter type | Data structure | Type safety | Main advantage | Main limitation |
|---|---|---|---|---|---|
| Client-side query building | No collection parameter | SQL text | None for concatenated values | Simple to construct | SQL injection risk with untrusted input |
| Delimited string | `nvarchar` | Flat list | Values arrive as text | Simple for lists of IDs | Requires splitting and conversion |
| XML | `xml` | Hierarchical | Text inside; values converted on extraction | Supports complex nested structures | Verbose syntax and parsing overhead |
| JSON | `nvarchar(max)` | Objects and arrays | Text inside; values converted on extraction | Natural format for web integration | Requires parsing and validation |
| TVP | User-defined table type, `READONLY` | Relational rows and columns | Strong | Typed data can be used directly in SQL | Requires a predefined table type |

Delimited strings and JSON are both passed as text, but their contents have different structures. XML has its own SQL Server data type; JSON has one only from SQL Server 2025 (Section 5.1).

The methods also differ in how easily they adapt to change. XML and JSON are tolerant: if a procedure starts reading a new attribute or property, an older application that does not send it still works, because `.value()` and `OPENJSON` return `NULL` for it, and extra attributes and properties are simply ignored. A TVP is a strict contract: when the table type changes, the procedures and every application that fills it must change together. XML and JSON pay for their flexibility with weaker type checking; a TVP pays for its strong typing with a rigid contract.

There is no single method that is always best.

## 7.2 Common Use Cases

Let's look at four practical situations. Each one was solved earlier in this lab.

### Scenario 1 – A simple list of IDs

An application needs to retrieve several products:

```sql
EXEC dbo.usp_GetProductsByIDList
    @IDList = N'316,317,318,319,320';
```

A **delimited string** is sufficient: the procedure from Section 3 uses `STRING_SPLIT` to turn it into rows.

**Why?** The input is a simple flat list. If the client supports TVPs, a TVP (Section 6) is another good option, particularly when type safety is important.

### Scenario 2 – Inserting invoice items from an application

An application needs to insert an invoice with several items, each with a product ID, quantity, and unit price.

A **TVP** is a natural choice when the client supports it: the items arrive as typed rows, and the procedure inserts them with one `INSERT ... SELECT` (Section 6.4).

**Why?** The data is already relational and contains multiple columns.

### Scenario 3 – Receiving data from a REST API

A web application sends the invoice as a JSON document, like the one in Section 5.5.

A procedure with a **JSON** parameter reads the header and the items with `OPENJSON ... WITH`.

**Why?** JSON is already the format used by the API. Depending on the application architecture, the backend could also convert the JSON into a TVP before calling SQL Server. Both designs are valid.

### Scenario 4 – Integration with an XML-based system

An external system sends documents in XML, like the invoice in Section 4.4.

A procedure with an **XML** parameter extracts the data with `.nodes()` and `.value()` (Section 4.4).

**Why?** The source system already uses XML, so SQL Server can process the existing format directly. This is common when integrating with XML-based services and legacy systems.

## 7.3 How to Choose

Use the following decision diagram as a general guide. Each outcome matches one of the scenarios above.

```mermaid
flowchart TD
    A{"What does the data look like?"}
    A -->|"A flat list of values"| B["Delimited string or TVP<br/>(Scenario 1)"]
    A -->|"Rows with several columns"| C["TVP<br/>(Scenario 2)"]
    A -->|"A document from another system"| D{"Which format?"}
    D -->|"JSON"| E["JSON, or TVP if the backend converts it<br/>(Scenario 3)"]
    D -->|"XML"| F["XML<br/>(Scenario 4)"]
```

This diagram is a guideline, not a strict rule. The choice also depends on where data conversion should happen and how the application is designed.

---

# Key takeaways

- **Choose by the data, not by the syntax.** First consider the structure of the data and how it arrives at the database: a simple list, a collection of relational rows, and a nested document may need different approaches.
- **Keep untrusted values separate from SQL code.** Use parameterized queries or stored procedure parameters; never concatenate user input into SQL text.
- **Delimited strings suit simple flat lists.** `STRING_SPLIT` turns the string into rows; the values are text and must be converted.
- **XML handles nesting and structure.** `.nodes()` and `.value()` shred it into rows; `FOR XML PATH` builds it back.
- **JSON fits applications that already exchange JSON.** `JSON_VALUE` reads single values, `OPENJSON ... WITH` shreds arrays, and `FOR JSON PATH` builds JSON back.
- **TVPs pass typed relational rows.** Define the type with `CREATE TYPE ... AS TABLE` and use it as a `READONLY` parameter.
- **One call is not one unit of work.** A parent-child insert runs several statements; Lab 9 makes them succeed or fail together.

---

## Check your understanding

These questions connect the whole lab. Questions about individual methods are at the end of Sections 2–6.

1. What is the 1:N insert problem, and why is it hard without collection parameters?
2. Do the parent-child procedures in this lab guarantee that the invoice header and its items are inserted together or not at all?
3. Which method would you consider first for each input: (a) a list of product IDs, (b) invoice items from an application that supports TVPs, (c) a JSON request received by a REST API, (d) a document from an external XML-based system?

<details>
<summary>Show answers</summary>

1. **1:N insert** — An invoice header and its items must be inserted together. With one procedure call per row, an invoice with twenty items needs twenty-one calls. A collection parameter carries all items in one call.
2. **No.** Each procedure runs several statements. If inserting the items fails, the header stays in the database. Lab 9 makes the statements succeed or fail together with a transaction.
3. **(a)** A delimited string, or a TVP when type safety matters. **(b)** A TVP. **(c)** JSON, or a TVP if the backend converts the data first. **(d)** XML. Section 7.2 explains each choice.

</details>

---

## Additional practice

Exercises for this lab are in [Complex Parameters Exercises](../exercises/lab08-complex-parameters.md).
