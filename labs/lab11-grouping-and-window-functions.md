# Lab 11 – Advanced Grouping and Window Functions

**Database:** `SalesLab`, a small practice database you create in the setup below, and `AdventureWorksENG` for the exercises

Every lab so far has been about building a database — tables, procedures, indexes, transactions. The database is now built. It holds data. The question changes: not "how do I put data in", but "how do I ask hard questions of it"?

This lab answers two kinds of questions:

- **Part A – Advanced grouping.** A report with subtotals for every group and a grand total at the bottom. Writing that in plain SQL usually means several queries glued together with `UNION`. Three extensions to `GROUP BY` produce that shape in a single query.
- **Part B – Window functions.** Every single row **and** the total of its group next to it, a ranking, or a running total that updates on every row. `GROUP BY` cannot do this, because it collapses the rows. A window function aggregates **without collapsing them**.

> [!IMPORTANT]
> **Core idea:** `GROUP BY` collapses rows into groups. `ROLLUP`, `CUBE`, and `GROUPING SETS` run several `GROUP BY`s at once and stack the results. A window function, `OVER (PARTITION BY ... ORDER BY ...)`, keeps every row and adds a column that summarizes the rows around it.

Both tools are part of the SQL standard, so the ideas carry over to other database systems, such as Oracle and PostgreSQL. The support and the syntax depend on the system and its version, though: MySQL, for example, has `ROLLUP` and window functions, but supports `GROUPING SETS` only in its HeatWave cloud service. `ROLLUP`, `CUBE` and `GROUPING SETS` were added in SQL:1999, and SQL Server has supported this syntax since version 2008. Window functions were first added to SQL:1999, as an OLAP amendment, and became part of the main standard in SQL:2003. SQL Server has had ranking functions and `OVER (PARTITION BY ...)` since version 2005; frames, `LAG`/`LEAD` and `FIRST_VALUE`/`LAST_VALUE` came with SQL Server 2012. That is why older solutions you find online often build running totals and "previous row" comparisons with self-joins and subqueries: these tools did not exist yet.

---

## Learning objectives

After completing this lab, you should be able to:

- use `ROLLUP` to produce subtotals up a hierarchy in one query;
- use `GROUPING()` to recognize the total rows, label them, and place them after the rows they summarize;
- use `CUBE` to produce every combination of subtotals, and explain why it grows as `2^n`;
- use `GROUPING SETS` to choose exactly which grouping levels appear, including levels neither `ROLLUP` nor `CUBE` can produce alone;
- rewrite any `ROLLUP` or `CUBE` as an equivalent `GROUPING SETS` list;
- describe the three parts of a window function's `OVER` clause, and which are mandatory for which function family;
- use `ROW_NUMBER`, `RANK`, `DENSE_RANK`, and `NTILE`, and explain how they treat ties differently;
- rank the rows of a `GROUP BY` result with a window function ordered by an aggregate;
- filter by the result of a window function with a subquery in `FROM`;
- use `SUM`/`AVG`/`COUNT`/`MIN`/`MAX` with `OVER`, and explain why adding `ORDER BY` turns a constant into a running total;
- choose between `ROWS` and `RANGE` framing, and write the most common frames;
- use `LAG` and `LEAD` to compare a row to its neighbors in an ordered partition;
- explain why `LAST_VALUE` needs an explicit frame, and write that frame correctly.

---

# Setup: the SalesLab database

Every new tool in this lab is shown first on a small database: two tables, a few rows, round numbers. You can check every result in your head and see what the tool does, not only what it returns. In the exercises, you use the same tools on `AdventureWorksENG`.

```sql
CREATE DATABASE SalesLab;
GO

USE SalesLab;
GO

CREATE TABLE Sale
(
    IDSale   int IDENTITY PRIMARY KEY,
    Country  nvarchar(50) NOT NULL,
    City     nvarchar(50) NULL,
    SaleDate date NOT NULL,
    Amount   int NOT NULL
);

INSERT INTO Sale (Country, City, SaleDate, Amount)
VALUES
    ('Croatia', 'Zagreb', '2024-02-10', 100),
    ('Germany', 'Berlin', '2024-03-15', 200),
    ('Croatia', 'Split',  '2024-06-20', 300),
    ('Croatia', 'Zagreb', '2025-01-12', 200),
    ('Germany', 'Berlin', '2025-04-05', 400),
    ('Croatia', 'Split',  '2025-05-18', 100),
    ('Germany', 'Munich', '2025-09-30', 200);

CREATE TABLE Product
(
    IDProduct int IDENTITY PRIMARY KEY,
    Name      nvarchar(50) NOT NULL,
    Category  nvarchar(50) NOT NULL,
    Price     int NOT NULL
);

INSERT INTO Product (Name, Category, Price)
VALUES
    ('Helmet Red',   'Helmets', 30),
    ('Helmet Black', 'Helmets', 30),
    ('Helmet Blue',  'Helmets', 30),
    ('Light Small',  'Lights',  10),
    ('Light Medium', 'Lights',  30),
    ('Light Large',  'Lights',  40);
```

`Sale` holds seven sales in two countries, four cities and two years. Both parts of the lab build reports from it.

| IDSale | Country | City | SaleDate | Amount |
|---:|---|---|---|---:|
| 1 | Croatia | Zagreb | 2024-02-10 | 100 |
| 2 | Germany | Berlin | 2024-03-15 | 200 |
| 3 | Croatia | Split | 2024-06-20 | 300 |
| 4 | Croatia | Zagreb | 2025-01-12 | 200 |
| 5 | Germany | Berlin | 2025-04-05 | 400 |
| 6 | Croatia | Split | 2025-05-18 | 100 |
| 7 | Germany | Munich | 2025-09-30 | 200 |

`Product` holds six products in two categories, with their prices. Part B uses it to show what happens with ties. Four of the six cost `30`; that tie matters in Sections 7, 9 and 10.

| IDProduct | Name | Category | Price |
|---:|---|---|---:|
| 1 | Helmet Red | Helmets | 30 |
| 2 | Helmet Black | Helmets | 30 |
| 3 | Helmet Blue | Helmets | 30 |
| 4 | Light Small | Lights | 10 |
| 5 | Light Medium | Lights | 30 |
| 6 | Light Large | Lights | 40 |

---

# 🟦 Part A – Advanced Grouping

# Section 1 – The Problem: A Report with Subtotals

## 1.1 The request

Management asks for a revenue report: revenue for every city, a subtotal for every country, and a grand total. They want it to look like this:

<img src="../images/lab11/requested-report.svg" width="600" alt="The requested report, Revenue by Country and City, with the columns Country, City and Revenue. Croatia, Split, 400; Croatia, Zagreb, 300; Croatia, Total, 700; Germany, Berlin, 600; Germany, Munich, 200; Germany, Total, 800; Grand total, Total, 1500">

If you have used a pivot table in Excel, this is its familiar shape: detail rows, a subtotal under each group, and a grand total at the bottom.

It is **one** table. The report goes to Excel, to a reporting tool, or to a grid in an application, and each of them takes a single result and shows its rows in order. Three separate queries would return three separate results, and someone would have to merge them and put every subtotal under the right cities.

With the tools you already know, each level is a separate `GROUP BY`. To get one result, you stack them with `UNION ALL`:

```sql
-- Level 1: one row per city
SELECT Country, City, SUM(Amount) AS Revenue
FROM Sale
GROUP BY Country, City

UNION ALL

-- Level 2: one row per country
SELECT Country, NULL, SUM(Amount)
FROM Sale
GROUP BY Country

UNION ALL

-- Level 3: the grand total
SELECT NULL, NULL, SUM(Amount)
FROM Sale

ORDER BY Country, City;
```

Each part calculates the same sum at a different **grouping level**: `(Country, City)`, `(Country)`, and `()` — no grouping columns at all, the grand total. A report with subtotals is always a stack of grouping levels.

Result:

| Country | City | Revenue |
|---|---|---:|
| NULL | NULL | 1500 |
| Croatia | NULL | 700 |
| Croatia | Split | 400 |
| Croatia | Zagreb | 300 |
| Germany | NULL | 800 |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |

> [!NOTE]
> **A reminder: `UNION ALL`** stacks the results of several queries. All parts must have the same number of columns with compatible types, and `ORDER BY` is written once, at the end. `UNION` without `ALL` also removes duplicate rows; the levels here never produce the same row twice, so that work is not needed.

The numbers are right, but **the query** is not good:

- every level is a separate query over the same table. On a real database each part repeats the whole `FROM` with all its `JOIN`s (Exercise 6 asks for this report on `AdventureWorksENG`, where country and city come from four joined tables);
- every level needs its own `SELECT`, so a report with four levels needs four queries.

And **the result** is not yet the report management asked for:

- `NULL` stands where the report should say *Total* or *Grand total*. It fills the columns that a level does not group by, because all parts of a `UNION ALL` must have the same columns;
- the order is wrong: `ORDER BY` puts `NULL` first, so the grand total comes out at the top and each country's subtotal above its cities.

## 1.2 Check your understanding

1. Which three grouping levels does the report in Section 1.1 need?
2. Why is `City` `NULL` in the country rows?

<details>
<summary>Show answers</summary>

1. `(Country, City)`, `(Country)`, and `()` — the grand total.
2. The country level does not group by `City`, but all parts of a `UNION ALL` must have the same columns, so the query fills the column with `NULL`.

</details>

---

# Section 2 – ROLLUP: Walking Up the Hierarchy

## 2.1 The solution: ROLLUP

`ROLLUP` puts all three levels into one `GROUP BY`. List the columns from the top of the hierarchy (left) down to the most detailed level (right):

```sql
SELECT Country, City, SUM(Amount) AS Revenue
FROM Sale
GROUP BY ROLLUP (Country, City) -- NEW: three levels in one GROUP BY
ORDER BY Country, City;
```

Result:

| Country | City | Revenue |
|---|---|---:|
| NULL | NULL | 1500 |
| Croatia | NULL | 700 |
| Croatia | Split | 400 |
| Croatia | Zagreb | 300 |
| Germany | NULL | 800 |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |

These are the same 7 rows as from the `UNION ALL` query in Section 1.1 — from one query instead of three. Each row comes from one of the three grouping levels, and a column that a level does not group by is `NULL`:

![The seven rows of the ROLLUP result, colored by grouping level. Four city rows come from GROUP BY Country, City. Two country subtotals come from GROUP BY Country; their City is NULL. The grand total comes from no GROUP BY; both Country and City are NULL. ORDER BY puts the NULL rows first, so the levels are mixed in the result](../images/lab11/rollup-result-levels.svg)

`ROLLUP` fixes the query, not the result: the totals still show `NULL` and still come out above their details, exactly as in Section 1.1. Section 3 adds the labels (3.2) and puts the totals at the bottom (3.3).

## 2.2 How ROLLUP works: the algorithm

How does `ROLLUP` know which levels to make? It follows a short algorithm:

1. Group by all the columns.
2. Drop the **rightmost** column and group again.
3. Repeat until no column is left. That is the grand total.

The rows of all the steps are stacked into one result:

![ROLLUP (Country, City) in three steps. Step 1 groups by Country and City: four city rows. Step 2 drops City and groups by Country: Croatia 700 and Germany 800, with NULL in City. Step 3 drops Country and groups by nothing: the grand total 1500, with NULL in both columns. All seven rows are stacked into one result](../images/lab11/rollup-algorithm.svg)

Each step is one grouping level, named after the columns that are left: `(Country, City)`, `(Country)` and `()`. A column that is no longer there was **dropped**, and it shows `NULL` in the rows of that level.

With three columns, `ROLLUP (a, b, c)` gives four levels: `(a, b, c)`, `(a, b)`, `(a)` and `()`.

The algorithm says which rows you get. How the server computes them, and how many times it reads the table, is up to the query optimizer.

> [!NOTE]
> **Why "rollup"?** *Roll up* is a reporting term: detail data "rolls up" into a higher level — cities roll up into countries, countries into the grand total. The opposite direction, from a total down to its details, is called *drill down*.

## 2.3 Check your understanding

1. Describe the algorithm for `ROLLUP(a, b, c)` in your own words.
2. How many grouping levels does `ROLLUP(a, b, c)` produce?
3. In the result of Section 2.1, one row has `Croatia`, `NULL` and `700`. What does this `NULL` mean?

<details>
<summary>Show answers</summary>

1. Group by the full column list, then repeatedly drop the rightmost column and group again, until no columns remain (the grand total).
2. Four: `(a, b, c)`, `(a, b)`, `(a)`, `()`.
3. The row comes from the level `(Country)`, which does not group by `City`: the column was *dropped*. The row is the subtotal of all cities in Croatia.

</details>

---

# Section 3 – GROUPING(): Finishing the Report

The report from Section 2.1 has the right numbers, but two problems from Section 1.1 are still open: the totals show `NULL` instead of a label, and they stand above their details. Both need the answer to the same question: **which rows are totals?**

## 3.1 GROUPING(): which rows are totals?

`GROUPING(col)` asks one question about every row: **was `col` dropped to make this row?**

- `1` means yes: the row is a total, and the `NULL` in `col` comes from `ROLLUP`;
- `0` means no: the row was grouped by `col`.

```sql
SELECT
    Country,
    City,
    SUM(Amount) AS Revenue,
    GROUPING(Country) AS CountryDropped, -- NEW
    GROUPING(City) AS CityDropped        -- NEW
FROM Sale
GROUP BY ROLLUP (Country, City)
ORDER BY Country, City;
```

Result:

| Country | City | Revenue | CountryDropped | CityDropped |
|---|---|---:|---:|---:|
| NULL | NULL | 1500 | **1** | **1** |
| Croatia | NULL | 700 | 0 | **1** |
| Croatia | Split | 400 | 0 | 0 |
| Croatia | Zagreb | 300 | 0 | 0 |
| Germany | NULL | 800 | 0 | **1** |
| Germany | Berlin | 600 | 0 | 0 |
| Germany | Munich | 200 | 0 | 0 |

The flags follow the steps of the algorithm from Section 2.2: once a column is dropped, its flag is `1` in all the rows of that step and of the steps after it.

![The three steps of ROLLUP (Country, City) with the GROUPING flags. Step 1 keeps both columns: the flags are 0 and 0, and the row Croatia, Split, 400 is a city row. Step 2 drops City: GROUPING(Country) is 0 and GROUPING(City) is 1, and the row Croatia, NULL, 700 is the total of a country. Step 3 drops Country too: the flags are 1 and 1, and the row NULL, NULL, 1500 is the grand total](../images/lab11/grouping-flags.svg)

> [!TIP]
> `CityDropped = 1` marks the total of a **country**, not of a city: the city is gone, and the country is what is left. When the country is gone too, the row is the grand total.

## 3.2 Readable labels

A report should not show `0` and `1` columns. `CASE` turns the flags into labels:

```sql
SELECT
    CASE WHEN GROUPING(Country) = 1 THEN 'Grand total' -- NEW
         ELSE Country
    END AS Country,
    CASE WHEN GROUPING(City) = 1 THEN 'Total'          -- NEW
         ELSE City
    END AS City,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY ROLLUP (Country, City)
ORDER BY Country, City;
```

Result:

| Country | City | Revenue |
|---|---|---:|
| Croatia | Split | 400 |
| **Croatia** | **Total** | **700** |
| Croatia | Zagreb | 300 |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| **Germany** | **Total** | **800** |
| **Grand total** | **Total** | **1500** |

The labels are right, but the order is not. `ORDER BY Country, City` now sorts the labels as text, so `Total` lands between `Split` and `Zagreb`.

## 3.3 The report order

`GROUPING()` also works in `ORDER BY`. Sort by the flag before each column: detail rows have `0`, so they come first; the total of the group has `1`, so it comes after them:

```sql
SELECT
    CASE WHEN GROUPING(Country) = 1 THEN 'Grand total'
         ELSE Country
    END AS Country,
    CASE WHEN GROUPING(City) = 1 THEN 'Total'
         ELSE City
    END AS City,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY ROLLUP (Country, City)
ORDER BY GROUPING(Country), Country, GROUPING(City), City; -- NEW
```

Result:

| Country | City | Revenue |
|---|---|---:|
| Croatia | Split | 400 |
| Croatia | Zagreb | 300 |
| **Croatia** | **Total** | **700** |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| **Germany** | **Total** | **800** |
| **Grand total** | **Total** | **1500** |

This is exactly the report management asked for in Section 1.1, from one short query.

> [!NOTE]
> **Where can `GROUPING()` be used?** In `SELECT`, `HAVING` and `ORDER BY`, but not in `WHERE`: `WHERE` runs before `GROUP BY`, when the totals do not exist yet. For example, with `HAVING GROUPING(City) = 1` after the `GROUP BY`, this query returns only the total rows.

The condition `City IS NULL` would give the same labels here, but only because no sale has an empty city. Section 3.5 (optional) shows what happens when one does.

## 3.4 Check your understanding

1. Why can't you use `WHERE GROUPING(City) = 1` to keep only the totals? Which clause can do it?
2. Why does Section 3.3 sort by `GROUPING(City)` before `City`?

<details>
<summary>Show answers</summary>

1. `WHERE` runs before `GROUP BY`, when the totals do not exist yet. `HAVING` runs after it, so `HAVING GROUPING(City) = 1` works.
2. Detail rows have `GROUPING(City) = 0`, the country subtotal has `1`. Sorting by the flag first puts the subtotal after the cities of its country, whatever its label is. Sorting by `City` alone sorts the labels as text.

</details>

## 3.5 Optional: Why not just IS NULL?

The report is finished; the next sections do not need this one. It shows what happens when the data itself contains `NULL`.

So far every `NULL` city was a total, so `CASE WHEN City IS NULL THEN 'Total'` would give the same labels as `GROUPING()`. Then a new sale arrives, and nobody recorded the city:

```sql
INSERT INTO Sale (Country, City, SaleDate, Amount)
VALUES ('Croatia', NULL, '2025-11-03', 50);
```

The next query labels the rows in both ways, side by side.

**Predict:** which label does the new sale get in each column?

```sql
SELECT
    Country,
    City,
    CASE WHEN City IS NULL THEN 'Total' ELSE City END AS WithIsNull, -- NEW
    CASE WHEN GROUPING(City) = 1 THEN 'Total' ELSE City END AS WithGrouping,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY ROLLUP (Country, City)
ORDER BY GROUPING(Country), Country, GROUPING(City), City;
```

Result (the four rows of Croatia):

| Country | City | WithIsNull | WithGrouping | Revenue |
|---|---|---|---|---:|
| Croatia | NULL | **Total** | NULL | 50 |
| Croatia | Split | Split | Split | 400 |
| Croatia | Zagreb | Zagreb | Zagreb | 300 |
| Croatia | NULL | Total | Total | 750 |

Two rows show `Croatia` and `NULL`. One is the new sale, a detail row whose city really is `NULL` (`50`). The other is the Croatia subtotal, where `City` was dropped (`750`). `IS NULL` looks only at the value, so it calls both of them *Total*.

`GROUPING()` tells them apart because it does not look at the value. `GROUP BY` **makes** the rows, one per group on every level; `GROUPING()` **reads** how each finished row was made:

![The logical order of the query: FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY. GROUP BY ROLLUP (Country, City) makes the rows on three levels: (Country, City), (Country) and (). SELECT reads each finished row: for Croatia, NULL, 50 GROUPING(City) is 0, a real sale with an unknown city; for Croatia, NULL, 750 GROUPING(City) is 1, the subtotal. GROUPING() is not available in WHERE, which runs before GROUP BY; it is allowed in HAVING, SELECT and ORDER BY](../images/lab11/grouping-mental-model.svg)

Once `GROUPING()` has taken care of the totals, any `NULL` that remains is real data, so it can get its own label:

```sql
CASE WHEN GROUPING(City) = 1 THEN 'Total'
     WHEN City IS NULL       THEN '(unknown)' -- NEW: a real NULL
     ELSE City
END AS City
```

Remove the test sale, because the following sections do not need it:

```sql
DELETE FROM Sale WHERE City IS NULL;
```

---

# Section 4 – CUBE: Every Combination

## 4.1 The next request

Management now wants to compare the countries **and** the years: revenue for every country in every year, a total for every country, a total for every year, and a grand total:

<img src="../images/lab11/country-year-report.svg" width="600" alt="The requested report, Revenue by Country and Year, with the columns Country, SaleYear and Revenue. Croatia, 2024, 400; Croatia, 2025, 300; Croatia, Total, 700; Germany, 2024, 200; Germany, 2025, 600; Germany, Total, 800; Total, 2024, 600; Total, 2025, 900; Total, Total, 1500">

The totals now go in two directions: `Croatia, Total` adds up the years of one country, and `Total, 2024` adds up the countries of one year. Try it with the tool you already know:

```sql
SELECT
    Country,
    YEAR(SaleDate) AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY ROLLUP (Country, YEAR(SaleDate))
ORDER BY Country, SaleYear;
```

Result:

| Country | SaleYear | Revenue |
|---|---|---:|
| NULL | NULL | 1500 |
| Croatia | NULL | 700 |
| Croatia | 2024 | 400 |
| Croatia | 2025 | 300 |
| Germany | NULL | 800 |
| Germany | 2024 | 200 |
| Germany | 2025 | 600 |

The country totals and the grand total are here, but two rows of the report are missing: the totals per year, `600` for 2024 and `900` for 2025.

Changing the order of the columns does not help. `ROLLUP (YEAR(SaleDate), Country)` returns the year totals, but loses the country totals. `ROLLUP` goes up **one** path and always removes the column on the right first. That was right for country and city, where one is above the other. Country and year are **independent**: neither is above the other, so the report needs the totals on both paths.

## 4.2 The solution: CUBE

`CUBE` takes both paths at once. Keep the query from Section 4.1 and change one word, `ROLLUP` to `CUBE`:

```sql
SELECT
    Country,
    YEAR(SaleDate) AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY CUBE (Country, YEAR(SaleDate)) -- NEW: CUBE instead of ROLLUP
ORDER BY Country, SaleYear;
```

Result:

| Country | SaleYear | Revenue |
|---|---|---:|
| NULL | NULL | 1500 |
| NULL | 2024 | 600 |
| NULL | 2025 | 900 |
| Croatia | NULL | 700 |
| Croatia | 2024 | 400 |
| Croatia | 2025 | 300 |
| Germany | NULL | 800 |
| Germany | 2024 | 200 |
| Germany | 2025 | 600 |

Each row comes from one of the four grouping levels:

![The nine rows of the CUBE result, colored by grouping level. Four detail rows come from GROUP BY Country, YEAR(SaleDate). Two country totals come from GROUP BY Country; their SaleYear is NULL. Two year totals, 600 for 2024 and 900 for 2025, come from GROUP BY YEAR(SaleDate); their Country is NULL. ROLLUP does not produce these two rows. The grand total comes from no GROUP BY](../images/lab11/cube-result-levels.svg)

The two year totals, `600` and `900`, are the rows that were missing in Section 4.1. All nine rows of the report are here; only the labels and the order are left. Both work as in Section 3:

```sql
SELECT
    CASE WHEN GROUPING(Country) = 1 THEN 'Total'
         ELSE Country
    END AS Country,
    CASE WHEN GROUPING(YEAR(SaleDate)) = 1 THEN 'Total'
         ELSE CAST(YEAR(SaleDate) AS varchar(4)) -- NEW: 'Total' is text, so the year must be text too
    END AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY CUBE (Country, YEAR(SaleDate))
ORDER BY GROUPING(Country), Country, GROUPING(YEAR(SaleDate)), YEAR(SaleDate);
```

Result:

| Country | SaleYear | Revenue |
|---|---|---:|
| Croatia | 2024 | 400 |
| Croatia | 2025 | 300 |
| **Croatia** | **Total** | **700** |
| Germany | 2024 | 200 |
| Germany | 2025 | 600 |
| **Germany** | **Total** | **800** |
| **Total** | **2024** | **600** |
| **Total** | **2025** | **900** |
| **Total** | **Total** | **1500** |

This is exactly the report management asked for in Section 4.1.

## 4.3 How CUBE works: every combination

Why does `CUBE` return the year totals when `ROLLUP` does not? `ROLLUP` always drops the rightmost column, so it can never drop `Country` and keep the year. `CUBE` has no such order: it can **keep or drop each column** separately, and it groups by **every combination**. Two columns give 2 × 2 = 4 combinations, exactly the four levels the report needs:

![CUBE (Country, SaleYear) as a two by two grid. Keep both columns: four rows, one per country and year, flags 0 and 0. Keep Country and drop SaleYear: the country totals 700 and 800, flags 0 and 1. Drop Country and keep SaleYear: the year totals 600 and 900, flags 1 and 0; only CUBE has this level. Drop both: the grand total 1500, flags 1 and 1](../images/lab11/cube-combinations.svg)

In the picture, `SaleYear` and `GROUPING(year)` are short for `YEAR(SaleDate)` and `GROUPING(YEAR(SaleDate))`. The orange level is the one `ROLLUP (Country, YEAR(SaleDate))` cannot return: `GROUPING(Country)` is `1` and `GROUPING(year)` is `0`, so the row is the total of a **year**.

Each new column doubles the number of levels: for n columns, `CUBE` gives 2^n. Written with `UNION ALL` as in Section 1.1, this report would be four `SELECT`s; with three columns it would be eight, with four columns sixteen — while the `CUBE` stays one line of `GROUP BY`. `ROLLUP` is a straight line up the hierarchy; `CUBE` is the entire lattice of combinations:

![ROLLUP (a, b, c) is a line of four grouping levels: (a, b, c), (a, b), (a), (). CUBE (a, b, c) is a lattice of all eight combinations: (a, b, c); (a, b), (a, c), (b, c); (a), (b), (c); and (). The four ROLLUP levels are highlighted inside the lattice](../images/lab11/rollup-line-cube-lattice.svg)

Whether a combination is useful depends on what the columns mean in the business, not on the syntax. `CUBE (Country, City)` would add rows grouped by `City` alone, "revenue for this city across all countries". In this data every city belongs to exactly one country, so those rows would only repeat the detail rows.

> [!NOTE]
> **Why "cube"?** The name comes from the *data cube* of analytical (OLAP) systems: each grouping column is one dimension, one axis of the cube. With three columns the cube has three axes, and `CUBE` computes the totals for every axis and every combination of them — every face, edge and corner of the cube.

## 4.4 When to use CUBE — and when not

| Use CUBE when | Don't use CUBE when |
|---|---|
| You need totals for every combination of independent dimensions | The columns form a hierarchy — `ROLLUP` already gives you what you need |
| Building a pivot table with fully interchangeable dimensions | You want only some combinations — use `GROUPING SETS` instead |
| | You have many columns: `CUBE` on 6 columns is 64 grouping levels |

> [!IMPORTANT]
> Reach for `ROLLUP` first. Escalate to `CUBE` only when you actually need the extra combinations.

## 4.5 Check your understanding

1. How many grouping levels does `CUBE(a, b, c, d)` produce?
2. What extra rows does `CUBE` give you compared to `ROLLUP` on the same columns?
3. When is `ROLLUP` enough, and `CUBE` unnecessary?

<details>
<summary>Show answers</summary>

1. `2^4 = 16`. Each additional column doubles the count.
2. Every combination that skips a column on the left — for `(Country, SaleYear)`, the yearly totals across all countries, which `ROLLUP` never produces.
3. Whenever the grouping columns form a genuine hierarchy (country contains city, year contains month) and you only need subtotals up that hierarchy, not sideways combinations — the vast majority of real reporting queries.

</details>

---

# Section 5 – GROUPING SETS: Pick Your Own

## 5.1 The next request: only the totals

The report from Section 4.2 is too detailed for the monthly meeting. Management now wants only the totals, without the rows per country and year:

<img src="../images/lab11/totals-only-report.svg" width="600" alt="The requested report, Revenue Totals by Country and by Year, with the columns Country, SaleYear and Revenue. Croatia, Total, 700; Germany, Total, 800; Total, 2024, 600; Total, 2025, 900; Total, Total, 1500">

`CUBE` from Section 4.2 returns these five rows, but also the four detail rows per country and year. `ROLLUP` includes the detail rows too, and it gives the totals in only one direction. Neither has a way to say "leave this level out".

## 5.2 The solution: GROUPING SETS

With `GROUPING SETS` you list exactly the levels you want, and you get nothing else:

```sql
SELECT
    Country,
    YEAR(SaleDate) AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY GROUPING SETS -- NEW: list the levels explicitly
(
    (Country),          -- by country
    (YEAR(SaleDate)),   -- by year
    ()                  -- grand total
)
ORDER BY Country, SaleYear;
```

Result:

| Country | SaleYear | Revenue |
|---|---|---:|
| NULL | NULL | 1500 |
| NULL | 2024 | 600 |
| NULL | 2025 | 900 |
| Croatia | NULL | 700 |
| Germany | NULL | 800 |

The right five rows are here. Add the labels and the order as in Section 4.2:

```sql
SELECT
    CASE WHEN GROUPING(Country) = 1 THEN 'Total'
         ELSE Country
    END AS Country,
    CASE WHEN GROUPING(YEAR(SaleDate)) = 1 THEN 'Total'
         ELSE CAST(YEAR(SaleDate) AS varchar(4))
    END AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY GROUPING SETS
(
    (Country),
    (YEAR(SaleDate)),
    ()
)
ORDER BY GROUPING(Country), Country, GROUPING(YEAR(SaleDate)), YEAR(SaleDate);
```

Result:

| Country | SaleYear | Revenue |
|---|---|---:|
| **Croatia** | **Total** | **700** |
| **Germany** | **Total** | **800** |
| **Total** | **2024** | **600** |
| **Total** | **2025** | **900** |
| **Total** | **Total** | **1500** |

This is exactly the report management asked for in Section 5.1.

## 5.3 Why not CUBE and HAVING?

You may have thought of another way: keep `CUBE`, and remove the detail rows with `HAVING`. In a detail row no column was dropped, so both flags are `0`:

```sql
SELECT
    Country,
    YEAR(SaleDate) AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY CUBE (Country, YEAR(SaleDate))
HAVING GROUPING(Country) = 1 OR GROUPING(YEAR(SaleDate)) = 1 -- NEW: only rows where a column was dropped
ORDER BY Country, SaleYear;
```

This is correct: it returns the same five rows as `GROUPING SETS` in Section 5.2. With two columns, the condition is also short. Now take a report with three columns: revenue for every city, and revenue for every year. It needs only two levels, `(Country, City)` and `(YEAR(SaleDate))`.

`CUBE` with three columns makes **eight** levels. `HAVING` has to describe the two you want to keep, flag by flag:

```sql
SELECT Country, City, YEAR(SaleDate) AS SaleYear, SUM(Amount) AS Revenue
FROM Sale
GROUP BY CUBE (Country, City, YEAR(SaleDate))
HAVING (GROUPING(Country) = 0 AND GROUPING(City) = 0 AND GROUPING(YEAR(SaleDate)) = 1) -- (Country, City)
    OR (GROUPING(Country) = 1 AND GROUPING(City) = 1 AND GROUPING(YEAR(SaleDate)) = 0) -- (YEAR(SaleDate))
ORDER BY Country, City, SaleYear;
```

`GROUPING SETS` lists the same two levels:

```sql
SELECT Country, City, YEAR(SaleDate) AS SaleYear, SUM(Amount) AS Revenue
FROM Sale
GROUP BY GROUPING SETS ((Country, City), (YEAR(SaleDate)))
ORDER BY Country, City, SaleYear;
```

Both return the same six rows: four cities and two years.

> [!IMPORTANT]
> Both ways are correct. With `CUBE` and `HAVING` you ask for everything and describe what to keep; with `GROUPING SETS` you **name** the levels you want. Every new column doubles the levels of `CUBE` and makes the condition longer, while the `GROUPING SETS` list grows only when the report needs another level.

## 5.4 The general form

The name is literal — a *set of groupings*: the levels you list, and nothing more. `ROLLUP` and `CUBE` are shortcuts for specific `GROUPING SETS` lists. The reports of Sections 2.1 and 4.2 could be written like this:

```text
ROLLUP (Country, City)          ==  GROUPING SETS ((Country, City), (Country), ())
CUBE (Country, YEAR(SaleDate))  ==  GROUPING SETS ((Country, YEAR(SaleDate)), (Country), (YEAR(SaleDate)), ())
```

So the three tools differ only in which levels they give you:

| Tool | Produces |
|---|---|
| `ROLLUP` | Subtotals up a hierarchy |
| `CUBE` | Every possible subtotal |
| `GROUPING SETS` | Exactly the levels you list |

> [!WARNING]
> **The inner round brackets matter.** Every item of the list is one level. A level with a single column can be written without them, so `(Country)` and `Country` are the same. A level with more columns cannot:
>
> - `GROUPING SETS (Country, City)` — **two** levels: by country, and by city;
> - `GROUPING SETS ((Country, City))` — **one** level: by country and city together.
>
> This lab always writes the inner round brackets, so that every level is easy to see.

## 5.5 Check your understanding

Questions 2 to 4 are about choosing the tool. Decide which rows the result must contain before you think about the syntax.

1. Rewrite `ROLLUP(a, b, c)` as a `GROUPING SETS` list.
2. You need revenue for every country and city, a subtotal for every country, and a grand total. Which tool do you choose, and why?
3. You need only the totals: one row per country, one row per year, and the grand total — without the rows per country and year. Which tool do you choose?
4. You need every combination: rows per country and year, totals per country, totals per year, and the grand total. Which tool do you choose?

<details>
<summary>Show answers</summary>

1. `GROUPING SETS ((a, b, c), (a, b), (a), ())`.
2. `ROLLUP (Country, City)`. Country and city form a hierarchy, and the report needs exactly the levels on the way up: `(Country, City)`, `(Country)`, `()` (Section 2.1).
3. `GROUPING SETS ((Country), (YEAR(SaleDate)), ())`. It returns exactly the levels you list. `CUBE` with `HAVING` gives the same rows, but it asks for the detail level only to remove it, and the condition grows with every column (Section 5.3).
4. `CUBE (Country, YEAR(SaleDate))`. Country and year are independent, and the report needs all four combinations (Section 4.2).

</details>

## 5.6 Optional: A closer look at ()

The next sections do not need this one. It shows how `()` behaves when the table has no rows.

The level `()` is called the *empty grouping set*. It has no columns, so it divides the table by nothing: all the rows are one group. It can also stand alone, as `GROUP BY ()`:

```sql
-- The bare aggregate
SELECT SUM(Amount) AS GrandTotal FROM Sale;

-- Group by nothing
SELECT SUM(Amount) AS GrandTotal FROM Sale GROUP BY ();
```

Both return `1500`. In SQL Server, they differ only when the input has no rows:

| Form | SQL Server, over 0 rows |
|---|---|
| Bare aggregate | 1 result row, value `NULL` |
| `GROUP BY ()` | 0 result rows |

> [!NOTE]
> The missing row does not follow from the meaning of `()`; it is how SQL Server treats an empty input. PostgreSQL, for example, returns one row in both cases. The same goes for reports: in SQL Server, `ROLLUP`, `CUBE` and `GROUPING SETS` over no rows return no grand total row either.

---

## Practice before Part B

[Exercises 1–8](../exercises/lab11-grouping-and-window-functions.md#part-a--advanced-grouping) practise Part A on `AdventureWorksENG`:

- 1–2: `ROLLUP`, and why the column order matters
- 3: `CUBE`
- 4: `GROUPING SETS`
- 5: the same report two ways, with `ROLLUP` and with `GROUPING SETS`
- 6: revenue by country and city, with an optional step: labels with `GROUPING()`
- 7–8: choosing the tool for a report request

---

# 🟩 Part B – Window Functions

Part A produced subtotals and grand totals in one query — but every one of `ROLLUP`, `CUBE`, and `GROUPING SETS` *collapses* rows. Each group becomes one output row; the detail is gone. That's fine for a report. It's no help when you want to see every single row **and** the total of its group next to it, or rank rows without losing the rows themselves, or compute a running total that updates on every row.

The tool built for exactly that is the window function. It aggregates across a set of rows **without collapsing them**.

Part B works in the `SalesLab` database again. The requests are about the sales; the products help where ties matter:

```sql
USE SalesLab;
GO
```

# Section 6 – The Anatomy of a Window Function

## 6.1 A request GROUP BY cannot answer

Management now wants to see **every sale**, and next to it the total revenue of its country:

<img src="../images/lab11/sales-with-country-total.svg" width="640" alt="The requested report, Sales and Country Totals, with the columns Country, City, SaleDate, Amount and CountryTotal. Croatia, total 700 on every row: Zagreb, 2024-02-10, 100; Split, 2024-06-20, 300; Zagreb, 2025-01-12, 200; Split, 2025-05-18, 100. Germany, total 800 on every row: Berlin, 2024-03-15, 200; Berlin, 2025-04-05, 400; Munich, 2025-09-30, 200">

You know both totals from Part A. There, each total was a **row** of its own; here it is a **column** next to every sale.

**First try — `GROUP BY`.** Start with what you know:

```sql
SELECT Country, SUM(Amount) AS CountryTotal
FROM Sale
GROUP BY Country;
```

The totals are right, `700` and `800`, but the result has only 2 rows: the sales are gone.

**Second try — a correlated subquery.** The outer query keeps every sale, and a subquery in `SELECT` calculates the total of its country:

```sql
SELECT s.Country, s.City, s.SaleDate, s.Amount,
       (SELECT SUM(s2.Amount)
        FROM Sale s2
        WHERE s2.Country = s.Country) AS CountryTotal -- s.Country comes from the outer query
FROM Sale s
ORDER BY s.Country, s.SaleDate;
```

The subquery is *correlated*: it uses `s.Country`, a value from the current row of the outer query, so it cannot run on its own. Logically, it runs once for every sale: for a sale in Zagreb it adds up Croatia, for a sale in Berlin it adds up Germany.

The result is right: all 7 sales, each with the total of its country. But the query is long for such a simple question. It reads the same table under two names, and you have to write the condition that connects them yourself.

**The solution — a window function.** It says "the total of my country" directly:

```sql
SELECT Country, City, SaleDate, Amount,
       SUM(Amount) OVER (PARTITION BY Country) AS CountryTotal -- NEW
FROM Sale
ORDER BY Country, SaleDate;
```

One line replaces the whole subquery:

| Part | Meaning |
|---|---|
| `SUM(Amount)` | add up the amounts |
| `OVER` | but keep every row, and write the result next to it |
| `(PARTITION BY Country)` | use only the rows with the same country as this one |

`PARTITION BY Country` does the job of the condition `s2.Country = s.Country`.

This is exactly the report management asked for. Side by side with the grouped query:

![Seven sales in two countries. GROUP BY Country collapses them into two rows, one per country. SUM(Amount) OVER (PARTITION BY Country) keeps all seven rows and adds the country total, 700 or 800, to each](../images/lab11/grouped-vs-windowed.svg)

Same aggregate, same division by country. `GROUP BY` loses the individual rows. The window function keeps every row **and** adds the aggregate as an extra column. Everything in Part B is a variation on that one pattern.

> [!NOTE]
> **Why "window"?** The *window* is the set of rows the function looks at for the current row, as if it looked at the table through a window. `OVER` says which window the function is computed over, and the window can move along with the current row (the *frame*, Section 9). That is where the term *sliding window* comes from.

> [!IMPORTANT]
> Before you write the query, ask: **do I keep every source row, or do I want one row per group?**
> - One row per group → `GROUP BY` (with `ROLLUP`, `CUBE` or `GROUPING SETS` for several levels).
> - Every row, with extra information about its group or its neighbors → a window function.

## 6.2 The shape of every window function

```
funcName(<args>)
OVER
(
    [ PARTITION BY <cols> ]
    [ ORDER BY <cols>
        [ frame ] ]
)
```

A function, the keyword `OVER`, and up to three optional pieces inside the round brackets. Section 6.1 needed only the first one: `PARTITION BY Country` divides the rows into independent groups, called *partitions*, and every sale gets the sum of its own group.

`SUM` works even without it. With an empty `OVER ()`, all the rows are one group, so `SUM(Amount) OVER ()` shows the grand total, `1500`, next to every sale.

The other two pieces, `ORDER BY` and the frame, come when a request needs them:

- `ORDER BY` puts the rows of each group in order — Section 7, to rank them;
- the frame limits which rows of the ordered group are used — Section 9, to add up only some of the sales.

In place of `funcName`, this lab uses three families of functions. Each has its own section, so for now it is enough to know which question they answer:

| Family | Functions | The question | Section |
|---|---|---|---|
| Aggregate | `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` | What is the total of the group, or the total so far? | 6, 8, 9 |
| Ranking | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` | Which place does this row have? | 7 |
| Analytical | `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE` | What is the value in another row? | 10 |

## 6.3 Where it runs in the query

Window functions run in `SELECT` — in the same logical order as in the picture in Section 3.5: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, then `SELECT`, and `ORDER BY` last. You can write a window function only in `SELECT` or in the `ORDER BY` at the end of the query.

If a query has a `GROUP BY`, the window function sees the **aggregated** rows, not the original table. When you need the individual rows, leave the `GROUP BY` out — most window-function queries have none. When you want to rank or compare the groups themselves, the `GROUP BY` is exactly right (Section 7.4).

## 6.4 Check your understanding

1. What does `PARTITION BY Country` do in `SUM(Amount) OVER (PARTITION BY Country)`?
2. `Sale` has 7 rows in 2 countries. How many rows does a query with `GROUP BY Country` return, and how many with `OVER (PARTITION BY Country)`?
3. If a query has a `GROUP BY`, what rows does a window function in that query's `SELECT` see?

<details>
<summary>Show answers</summary>

1. It divides the rows into groups, one per country. The sum is computed inside the group of the current row.
2. `GROUP BY` returns 2 rows, one per country. The window function returns all 7 and adds the total of the country to each.
3. The aggregated rows produced by `GROUP BY`, not the original rows. That is useful for ranking the groups themselves, but not when you need the individual rows.

</details>

---

# Section 7 – Ranking Functions

## 7.1 The request: a ranked price list

Management wants a price list that starts with the most expensive product and shows the **place** of every product:

<img src="../images/lab11/ranked-price-list.svg" width="600" alt="The requested price list, with the columns Place, Name and Price. 1, Light Large, 40; 2, Helmet Black, 30; 2, Helmet Blue, 30; 2, Helmet Red, 30; 2, Light Medium, 30; 6, Light Small, 10">

Four products cost the same, so they share second place. Five products are then ahead of the last one, so its place is `6`.

That is a job for a ranking function: it gives every row a number in the order of the `ORDER BY` inside `OVER`. There are four of them, and this section meets them one at a time.

## 7.2 Demo: from ROW_NUMBER to RANK and DENSE_RANK

**First try — number the rows.** `ROW_NUMBER` numbers the products from the most expensive down. It needs the second piece of `OVER`, `ORDER BY`:

```sql
SELECT
    ROW_NUMBER() OVER (ORDER BY Price DESC) AS Place, -- NEW
    Name,
    Price
FROM Product
ORDER BY Place;
```

Result:

| Place | Name | Price |
|---:|---|---:|
| 1 | Light Large | 40 |
| **2** | Light Medium | 30 |
| **3** | Helmet Red | 30 |
| **4** | Helmet Black | 30 |
| **5** | Helmet Blue | 30 |
| 6 | Light Small | 10 |

This is not what management asked for: four products cost `30`, but each of them has a different place. Is the red helmet really "third" and the blue one "fifth"? No — the order of tied rows is not defined, so `ROW_NUMBER` breaks the tie arbitrarily, and on your computer the four products can get the numbers 2 to 5 in a different order.

> [!IMPORTANT]
> The `ORDER BY` inside `OVER` decides only how the function sees the rows. It does not sort the result. For a stable order of the output, the query needs its own `ORDER BY` at the end; without it, the rows can come back in any order.

**The solution — let tied rows share a place.** That is what `RANK` does:

```sql
SELECT
    RANK() OVER (ORDER BY Price DESC) AS Place, -- NEW
    Name,
    Price
FROM Product
ORDER BY Place, Name;
```

Result:

| Place | Name | Price |
|---:|---|---:|
| 1 | Light Large | 40 |
| **2** | Helmet Black | 30 |
| **2** | Helmet Blue | 30 |
| **2** | Helmet Red | 30 |
| **2** | Light Medium | 30 |
| 6 | Light Small | 10 |

This is exactly the price list management asked for.

**A variant — no gap after the tie.** Some lists should continue with `3` instead of `6`. `DENSE_RANK` does that. All three functions side by side:

```sql
SELECT
    Name,
    Price,
    ROW_NUMBER() OVER (ORDER BY Price DESC) AS RN,
    RANK()       OVER (ORDER BY Price DESC) AS RK,
    DENSE_RANK() OVER (ORDER BY Price DESC) AS DR  -- NEW
FROM Product
ORDER BY Price DESC;
```

Result:

![Six products ordered by price, with the numbers from ROW_NUMBER, RANK and DENSE_RANK. Light Large, 40: 1, 1, 1. The four products that cost 30: ROW_NUMBER gives 2, 3, 4 and 5; RANK and DENSE_RANK give 2 to all four. Light Small, 10: ROW_NUMBER gives 6 because it is the sixth row, RANK gives 6 because five products are ahead, DENSE_RANK gives 3 because two prices are ahead](../images/lab11/ranking-functions.svg)

`RANK` and `DENSE_RANK` differ only after the tie. `RANK` counts the **products** that are ahead, as in a race where four runners share second place and the next one is sixth. `DENSE_RANK` counts the **different prices** that are ahead, so its numbers have no gaps.

Neither of them depends on the order of the tied rows, so both give the same result on every computer.

## 7.3 Restarting per partition

Management likes the list and wants the same one for every category separately:

```sql
SELECT
    Name,
    Category,
    Price,
    RANK() OVER (PARTITION BY Category -- NEW: restart per category
                 ORDER BY Price DESC) AS RankInCategory
FROM Product
ORDER BY Category, RankInCategory;
```

Result:

| Name | Category | Price | RankInCategory |
|---|---|---:|---:|
| Helmet Red | Helmets | 30 | 1 |
| Helmet Black | Helmets | 30 | 1 |
| Helmet Blue | Helmets | 30 | 1 |
| Light Large | Lights | 40 | 1 |
| Light Medium | Lights | 30 | 2 |
| Light Small | Lights | 10 | 3 |

Adding `PARTITION BY Category` makes the ranking restart at `1` for every category — "the most expensive helmet", "the most expensive light", all in one query. The three helmets cost the same, so all three share rank `1`. The same pattern works with every ranking function.

## 7.4 Ranking the result of a GROUP BY

A new request, this time about the sales. Management wants to compare the cities of each country: **a list of all cities with their total revenue, and the place of each city in its own country.** The city with the highest revenue in Croatia is first in Croatia, and the city with the highest revenue in Germany is first in Germany.

The place depends on the total revenue of a city, but no row in `Sale` holds it. Zagreb, for example, has two sales, `100` and `200`. So the request needs two steps.

**Step 1 — one row per city.** That is a job for `GROUP BY`, as in Part A:

```sql
SELECT
    Country,
    City,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY Country, City;
```

Result:

| Country | City | Revenue |
|---|---|---:|
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| Croatia | Split | 400 |
| Croatia | Zagreb | 300 |

**Step 2 — rank these rows.** Keep the `GROUP BY` and add `RANK`. It ranks the cities by their revenue, separately in each country:

```sql
SELECT
    Country,
    City,
    SUM(Amount) AS Revenue,
    RANK() OVER (PARTITION BY Country
                 ORDER BY SUM(Amount) DESC) AS RankInCountry -- NEW: rank by an aggregate
FROM Sale
GROUP BY Country, City
ORDER BY Country, RankInCountry;
```

Result:

| Country | City | Revenue | RankInCountry |
|---|---|---:|---:|
| Croatia | Split | 400 | 1 |
| Croatia | Zagreb | 300 | 2 |
| Germany | Berlin | 600 | 1 |
| Germany | Munich | 200 | 2 |

This is exactly the list management asked for: Split is first in Croatia, and Berlin is first in Germany.

Both steps fit in one query because of the order in Section 6.3: `GROUP BY` runs first, and the window function then sees the rows of step 1:

![Three steps. The Sale table has seven rows. GROUP BY Country, City turns them into four rows with a sum: Split 400, Zagreb 300, Berlin 600, Munich 200. RANK then ranks these four rows inside each country: Split 1, Zagreb 2, Berlin 1, Munich 2](../images/lab11/rank-after-group-by.svg)

When `RANK` runs, there are no sales any more, only four cities with their sums. That is why its `ORDER BY` can use `SUM(Amount)`.

## 7.5 NTILE: splitting the rows into groups

One more request about the price list. Three salespeople will share the products, and the work must be fair: **divide the list into three parts with the same number of products.** The first salesperson gets the most expensive products, the third one the cheapest.

Here the number of products matters, not their price. That is what `NTILE(n)` does: it divides the ordered rows into `n` groups, called *buckets*, of (nearly) equal size:

```sql
SELECT
    Name,
    Price,
    NTILE(3) OVER (ORDER BY Price DESC) AS Salesperson -- NEW
FROM Product
ORDER BY Price DESC;
```

Result:

| Name | Price | Salesperson |
|---|---:|---:|
| Light Large | 40 | 1 |
| Light Medium | 30 | 1 |
| Helmet Red | 30 | 2 |
| Helmet Black | 30 | 2 |
| Helmet Blue | 30 | 3 |
| Light Small | 10 | 3 |

![NTILE(3) divides six products, ordered by price, into three buckets of two. Bucket 1: Light Large 40 and Light Medium 30. Bucket 2: Helmet Red 30 and Helmet Black 30. Bucket 3: Helmet Blue 30 and Light Small 10. The four products that cost 30 are split between all three buckets](../images/lab11/ntile-buckets.svg)

Every salesperson gets two products, as management asked. `NTILE` sorts by price, but then only counts rows. It does not check whether two prices are equal, so the four products that cost `30` end up with all three salespeople. Like `ROW_NUMBER`, it breaks the tie arbitrarily, so on your computer they can be divided differently.

If equal prices had to stay together, `NTILE` would be the wrong tool; `RANK` and `DENSE_RANK` give them the same number.

## 7.6 Filtering by rank: only the best city

Management likes the list from Section 7.4, but now wants a shorter one: **only the best city of each country.** These are the rows where the rank is `1`.

**First try.** `HAVING` filters groups, so put the rank there:

```sql
SELECT
    Country,
    City,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY Country, City
HAVING RANK() OVER (PARTITION BY Country
                    ORDER BY SUM(Amount) DESC) = 1; -- error
```

```text
Msg 4108: Windowed functions can only appear in the SELECT or ORDER BY clauses.
```

The reason is again the order in Section 6.3: `WHERE` and `HAVING` run before `SELECT`, when the rank does not exist yet.

**The solution — a subquery in `FROM`.** The inner query is the one from Section 7.4. It calculates the rank, and the outer query sees `RankInCountry` as an ordinary column, so it can filter by it:

```sql
SELECT Country, City, Revenue
FROM
(
    SELECT
        Country,
        City,
        SUM(Amount) AS Revenue,
        RANK() OVER (PARTITION BY Country
                     ORDER BY SUM(Amount) DESC) AS RankInCountry
    FROM Sale
    GROUP BY Country, City
) AS CityRank            -- a subquery in FROM must have a name
WHERE RankInCountry = 1; -- NEW: filter by the rank
```

Result:

| Country | City | Revenue |
|---|---|---:|
| Croatia | Split | 400 |
| Germany | Berlin | 600 |

This pattern is very common in practice: number the rows inside, filter outside. With `<= 3` instead of `= 1`, the same query returns the three best cities of each country.

> [!NOTE]
> **What about ties?** If two cities shared first place, `RANK` would return both. `ROW_NUMBER` would return only one of them, chosen arbitrarily.

## 7.7 When to use each

In short:

```
ROW_NUMBER()    unique number per row; ties broken arbitrarily   (1, 2, 3, 4)
RANK()          ties share a rank; then a gap                    (1, 2, 2, 4)
DENSE_RANK()    ties share a rank; no gap                        (1, 2, 2, 3)
NTILE(n)        n buckets of (nearly) equal size
```

Where you meet them in practice:

| Function | Typical use | Example |
|---|---|---|
| `ROW_NUMBER` | Showing a long list page by page | A web shop shows products 21 to 40 on page 2 |
| | Keeping one row of each group | The latest order of every customer; one copy of a customer who was entered twice |
| `RANK` | Results where equal values share a place | Sales competitions, sports results, exam rankings |
| `DENSE_RANK` | The top `n` different values | All products with one of the three highest prices |
| `NTILE(n)` | Equal parts of an ordered list | The top quarter of customers by revenue; work divided among employees |

**Pages need a unique order.** A web shop runs the query again for every page. In Section 7.2, the four products that cost `30` could get their numbers in any order, and the order can be different every time. A product could then appear on two pages, and another one on none. Add a column that has no ties, such as the primary key:

```sql
SELECT
    Name,
    Price,
    ROW_NUMBER() OVER (ORDER BY Price DESC, IDProduct) AS RN -- NEW: IDProduct breaks the ties
FROM Product
ORDER BY RN;
```

Result:

| Name | Price | RN |
|---|---:|---:|
| Light Large | 40 | 1 |
| Helmet Red | 30 | 2 |
| Helmet Black | 30 | 3 |
| Helmet Blue | 30 | 4 |
| Light Medium | 30 | 5 |
| Light Small | 10 | 6 |

As long as the data does not change, every product gets the same number each time, on every computer. Do not add the column to `RANK` or `DENSE_RANK`: without ties, products with the same price would no longer share a place.

## 7.8 Check your understanding

1. What does `RANK` do differently from `ROW_NUMBER`?
2. What does `DENSE_RANK` do differently from `RANK`?
3. You want the top 3 rows per partition, and you don't want ties to give you more than 3. Which function do you use?
4. In Section 7.4, why can the `ORDER BY` inside `OVER` use `SUM(Amount)`?
5. `NTILE(3)` splits six products into three buckets of two. What happens with seven rows?

<details>
<summary>Show answers</summary>

1. `ROW_NUMBER` gives every row a unique number, breaking ties arbitrarily. `RANK` gives tied rows the same number and then skips the following numbers (`1, 2, 2, 4`).
2. `DENSE_RANK` also shares a rank across ties, but does not skip — the next distinct value gets the next integer (`1, 2, 2, 3`).
3. `ROW_NUMBER`, filtered to `<= 3` in an outer query (Section 7.6). It returns exactly 3 rows from every partition that has at least 3, regardless of ties. `RANK` can return more: if two rows share third place, it returns both.
4. The query has a `GROUP BY`, which runs before the window function. When the window function runs, each row is a group, so it can be ordered by that group's aggregate.
5. Seven rows cannot be split evenly, so the buckets differ by one row: `3`, `2`, `2`. The larger buckets come first.

</details>

---

# Section 8 – Aggregate Window Functions and Running Totals

## 8.1 The request: revenue so far this year

Management has a sales plan for every year and wants to follow how fast the revenue grows towards it: **a list of all sales by date, and next to each sale the total revenue from the start of that year up to and including that sale.** On the first sale of a new year, the total starts again from zero.

| SaleDate | City | Amount | Revenue so far this year |
|---|---|---:|---:|
| 2024-02-10 | Zagreb | 100 | 100 |
| 2024-03-15 | Berlin | 200 | 300 |
| 2024-06-20 | Split | 300 | 600 |
| **2025**-01-12 | Zagreb | 200 | **200** |
| 2025-04-05 | Berlin | 400 | ? |
| 2025-05-18 | Split | 100 | ? |
| 2025-09-30 | Munich | 200 | ? |

After the second sale, 2024 has earned `100 + 200 = 300`, and after the third one `300 + 300 = 600`. The next sale is the first one in 2025, so the total starts again: `200`, not `800`.

Such a "so far" number is called a *running total*.

## 8.2 First try: a total on every row

You already know how to put a total next to every row: `SUM` with `PARTITION BY`, as in Section 6.1. There, the groups were countries; here, they are years:

```sql
SELECT
    SaleDate,
    City,
    Amount,
    SUM(Amount) OVER (PARTITION BY YEAR(SaleDate)) AS TotalThisYear
FROM Sale
ORDER BY SaleDate;
```

Result:

| SaleDate | City | Amount | TotalThisYear |
|---|---|---:|---:|
| 2024-02-10 | Zagreb | 100 | 600 |
| 2024-03-15 | Berlin | 200 | 600 |
| 2024-06-20 | Split | 300 | 600 |
| 2025-01-12 | Zagreb | 200 | 900 |
| 2025-04-05 | Berlin | 400 | 900 |
| 2025-05-18 | Split | 100 | 900 |
| 2025-09-30 | Munich | 200 | 900 |

Every sale has the total of its own year, but the total does not grow: every row uses **all** the sales of the year, also the ones that come after it. On 2024-02-10, the year had earned `100`, not `600`.

The other aggregate functions, `AVG`, `COUNT`, `MIN` and `MAX`, work with `OVER` in the same way.

## 8.3 The solution: a running total per year

Imagine the three sales of 2024 as receipts in a bag. Take one out: how much did the year earn **up to** this receipt? There is no answer, because in a bag no receipt comes before or after another one. You can only add up all of them: `600`. That is `OVER` without `ORDER BY`, as in Section 8.2.

Now sort the receipts by date. For the second one, the question has an answer: the first and the second together, `100 + 200 = 300`. That is `OVER` with `ORDER BY`:

| In `OVER` | `SUM` adds up, for every row |
|---|---|
| without `ORDER BY` | all the rows of its group |
| with `ORDER BY` | the rows of its group from the first one **to the current one** |

This is a rule of the SQL standard: when the rows have an order, `SUM` stops at the current row. You can change that, and Section 9 shows how. Here the rule is exactly what management wants.

**Predict first.** Before you run the query below, go back to the table in Section 8.1 and write down the numbers for the three question marks. Then run the query and compare.

```sql
SELECT
    SaleDate,
    City,
    Amount,
    SUM(Amount) OVER
    (
        PARTITION BY YEAR(SaleDate)
        ORDER BY SaleDate -- NEW: only the sales up to this one
    ) AS RunningTotalThisYear
FROM Sale
ORDER BY SaleDate;
```

Every sale has a different date, so the order is unique and every row adds exactly one sale to the total.

Result:

| SaleDate | City | Amount | RunningTotalThisYear |
|---|---|---:|---:|
| 2024-02-10 | Zagreb | 100 | 100 |
| 2024-03-15 | Berlin | 200 | 300 |
| 2024-06-20 | Split | 300 | 600 |
| 2025-01-12 | Zagreb | 200 | 200 |
| 2025-04-05 | Berlin | 400 | 600 |
| 2025-05-18 | Split | 100 | 700 |
| 2025-09-30 | Munich | 200 | 900 |

Look at how the numbers for 2025 are made. Every row adds up one sale more than the row before it:

| SaleDate | `SUM` adds up | RunningTotalThisYear |
|---|---|---:|
| 2025-01-12 | 200 | 200 |
| 2025-04-05 | 200 + 400 | 600 |
| 2025-05-18 | 200 + 400 + 100 | 700 |
| 2025-09-30 | 200 + 400 + 100 + 200 | 900 |

The last sale of every year has the total of the whole year, `600` and `900`, the same numbers as in Section 8.2. On 2025-01-12 the total starts again, because a new year is a new group. This is exactly the list management asked for.

Without a window function, the same running total needs a correlated subquery. Its two conditions write out by hand what `PARTITION BY` and `ORDER BY` do:

```sql
SELECT
    s.SaleDate,
    s.City,
    s.Amount,
    (SELECT SUM(s2.Amount)
     FROM Sale s2
     WHERE YEAR(s2.SaleDate) = YEAR(s.SaleDate) -- the partition
       AND s2.SaleDate <= s.SaleDate            -- from the first sale to the current one
    ) AS RunningTotalThisYear
FROM Sale s
ORDER BY s.SaleDate;
```

It returns the same 7 rows. This is the kind of query the introduction mentions: before window functions, running totals were written like this.

The subquery writes the rule "up to the current sale" in its second condition. The window function follows the same rule, but nothing in the query shows it. Section 9 writes it down and then changes it.

## 8.4 Check your understanding

1. What is the difference between `SUM(col) OVER ()` and `SUM(col) OVER (ORDER BY x)`?
2. What does `PARTITION BY YEAR(date) ORDER BY date` give you inside an aggregate window?
3. What changes in the result of Section 8.3 if you leave out `PARTITION BY YEAR(SaleDate)`? What does the last row show?

<details>
<summary>Show answers</summary>

1. Without `ORDER BY`, the aggregate is computed across the whole window — every row sees the same value. With `ORDER BY`, it's computed from the start of the partition up to and including each row — a running total.
2. A running total per calendar year, resetting every January 1st; each row shows the year-to-date total as of its own date.
3. All the sales are one group, so the total does not start again in 2025: on 2025-01-12 it is `800`, not `200`. The last row shows `1500`, the total of all the sales.

</details>

---

# Section 9 – Frames

## 9.1 The hidden rule: the default frame

In Section 8.3, `SUM` added up the sales from the first one of the year to the current one, but nothing in the query says so. Now write that rule down. Both columns are the running total from Section 8.3; the second one has one more line:

```sql
SELECT
    SaleDate,
    Amount,
    SUM(Amount) OVER
    (
        PARTITION BY YEAR(SaleDate)
        ORDER BY SaleDate
    ) AS WithoutFrame,
    SUM(Amount) OVER
    (
        PARTITION BY YEAR(SaleDate)
        ORDER BY SaleDate
        RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW -- NEW: the rule, written down
    ) AS WithFrame
FROM Sale
ORDER BY SaleDate;
```

Result:

| SaleDate | Amount | WithoutFrame | WithFrame |
|---|---:|---:|---:|
| 2024-02-10 | 100 | 100 | 100 |
| 2024-03-15 | 200 | 300 | 300 |
| 2024-06-20 | 300 | 600 | 600 |
| 2025-01-12 | 200 | 200 | 200 |
| 2025-04-05 | 400 | 600 | 600 |
| 2025-05-18 | 100 | 700 | 700 |
| 2025-09-30 | 200 | 900 | 900 |

The two columns are the same. When `SUM` or another aggregate function has an `ORDER BY` but no frame, SQL Server adds exactly this line. The line is the third piece of `OVER`, the **frame**: the part of the group that the current row uses. The one that SQL Server adds is called the *default frame*.

A frame has a start and an end:

- `UNBOUNDED PRECEDING` — start at the first row of the group;
- `CURRENT ROW` — end at the row for which the sum is computed.

![The three pieces of OVER in the query from Section 8.3. PARTITION BY YEAR(SaleDate) splits the seven sales into 2024 and 2025. ORDER BY SaleDate orders the sales inside each year. The frame, for the sale on 2025-05-18: it starts at the first sale of 2025 (UNBOUNDED PRECEDING) and ends at the third (CURRENT ROW), so the sum is 200 + 400 + 100 = 700; the fourth sale is not in the frame](../images/lab11/window-anatomy.svg)

The picture shows the sale on 2025-05-18. Its frame holds the first three sales of 2025, so its running total is `700`, the number in the result of Section 8.3. The sale on 2025-09-30 comes later, so it is not in the frame.

Every row is the current row once, and each has its own frame. The frames of all four sales of 2025 are in Section 8.3, in the column "`SUM` adds up".

Without `ORDER BY`, there is no "so far": every row uses its whole group. That is why Section 8.2 shows `900` on every sale of 2025.

## 9.2 Changing the end of the frame

If the frame decides how far the sum goes, then a different frame must give a different sum, even when the `ORDER BY` stays the same. Check it: change only where the frame **ends**. `UNBOUNDED FOLLOWING` means "to the last row of the group":

```sql
SELECT
    SaleDate,
    Amount,
    SUM(Amount) OVER
    (
        PARTITION BY YEAR(SaleDate)
        ORDER BY SaleDate
        RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS UpToThisSale,
    SUM(Amount) OVER
    (
        PARTITION BY YEAR(SaleDate)
        ORDER BY SaleDate
        RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING -- NEW: a different end
    ) AS WholeYear
FROM Sale
ORDER BY SaleDate;
```

Result:

| SaleDate | Amount | UpToThisSale | WholeYear |
|---|---:|---:|---:|
| 2024-02-10 | 100 | 100 | 600 |
| 2024-03-15 | 200 | 300 | 600 |
| 2024-06-20 | 300 | 600 | 600 |
| 2025-01-12 | 200 | 200 | 900 |
| 2025-04-05 | 400 | 600 | 900 |
| 2025-05-18 | 100 | 700 | 900 |
| 2025-09-30 | 200 | 900 | 900 |

Both columns have the same `ORDER BY`, but only the first one grows. `ORDER BY` says in **which order** the rows come; the frame says **how far** the sum goes.

`WholeYear` has the same numbers as Section 8.2, where `OVER` had no `ORDER BY`. A frame from the first row to the last one is the whole group, and for a sum of the whole group the order does not matter. For a plain total, leave out both `ORDER BY` and the frame, as in Section 8.2. The long form is needed when the function must have an order **and** see the whole group, like `LAST_VALUE` in Section 10.4.

## 9.3 The request: only the last three sales

Management likes the running total, but it says little about how the sales are going **now**: old sales stay in the total until the end of the year. The next request: **a list of all sales by date, and next to each sale the total of the last three sales, that sale included.**

| SaleDate | City | Amount | Last three sales |
|---|---|---:|---:|
| 2024-02-10 | Zagreb | 100 | 100 |
| 2024-03-15 | Berlin | 200 | 300 |
| 2024-06-20 | Split | 300 | 600 |
| 2025-01-12 | Zagreb | 200 | **700** |
| 2025-04-05 | Berlin | 400 | ? |
| 2025-05-18 | Split | 100 | ? |
| 2025-09-30 | Munich | 200 | ? |

The first three rows look like a running total. The fourth one shows the difference:

![Two moments. At the sale on 2024-06-20, the last three sales are 100, 200 and 300, together 600; the sale on 2025-01-12 has not come yet. At the sale on 2025-01-12, that sale of 200 comes in and the oldest one, 100, goes out, so the total is 200 + 300 + 200 = 700](../images/lab11/last-three-sales.svg)

A running total would show `800` here. The last three sales give `700`, because the first sale is no longer one of them.

## 9.4 The solution: a frame of three rows

The default frame always starts at the first row. In Section 9.2 you changed the end of the frame; now the **start** has to change, to two rows before the current one: `2 PRECEDING`.

The frame also needs another first word. The request counts **rows**, "the last three sales", so the frame is `ROWS`. `RANGE` works with the values in the `ORDER BY` column and cannot count rows; in SQL Server, `RANGE BETWEEN 2 PRECEDING AND CURRENT ROW` is an error.

There is no `PARTITION BY` this time, because the last three sales can come from two different years.

**Predict first.** Write down the numbers for the three question marks in Section 9.3. Then run the query and compare.

```sql
SELECT
    SaleDate,
    City,
    Amount,
    SUM(Amount) OVER
    (
        ORDER BY SaleDate
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW -- NEW: this row and the two before it
    ) AS LastThreeSales
FROM Sale
ORDER BY SaleDate;
```

Result:

| SaleDate | City | Amount | LastThreeSales |
|---|---|---:|---:|
| 2024-02-10 | Zagreb | 100 | 100 |
| 2024-03-15 | Berlin | 200 | 300 |
| 2024-06-20 | Split | 300 | 600 |
| 2025-01-12 | Zagreb | 200 | 700 |
| 2025-04-05 | Berlin | 400 | 900 |
| 2025-05-18 | Split | 100 | 700 |
| 2025-09-30 | Munich | 200 | 700 |

This is exactly the list management asked for. The frame moves with the current row. The first two rows have fewer than three sales in the frame, because there is not enough before them. From the fourth row on, one sale comes in and the oldest one goes out.

With `AVG` instead of `SUM`, the same frame gives a *moving average*, the usual way to smooth numbers that jump up and down.

## 9.5 Other frames

Every frame answers two questions: **where does it start**, and **where does it end?** You choose both from the same list:

| In the frame | Meaning |
|---|---|
| `UNBOUNDED PRECEDING` | the first row of the group |
| `2 PRECEDING` | two rows before the current one (or any other number) |
| `CURRENT ROW` | the current row |
| `2 FOLLOWING` | two rows after the current one (or any other number) |
| `UNBOUNDED FOLLOWING` | the last row of the group |

Different pairs answer different requests. For every sale, management could ask:

| How much did we earn … | Frame |
|---|---|
| so far, this sale included? | `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` |
| in the last three sales? | `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` |
| before this sale? | `ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING` |
| from this sale on? | `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` |
| in all the sales? | `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |

The picture shows all five for the same current row, the sale on 2025-01-12. Above each bar is the **start** of the frame, and below it is the **end**:

![Seven sales ordered by date, with SUM(Amount) OVER (ORDER BY SaleDate ROWS BETWEEN start AND end); the current row is the fourth one, 2025-01-12, with the amount 200. A bar shows the rows of each frame. So far, from UNBOUNDED PRECEDING to CURRENT ROW: rows 1 to 4, sum 800. The last three, from 2 PRECEDING to CURRENT ROW: rows 2 to 4, sum 700. Before this sale, from UNBOUNDED PRECEDING to 1 PRECEDING: rows 1 to 3, sum 600. From this sale on, from CURRENT ROW to UNBOUNDED FOLLOWING: rows 4 to 7, sum 900. All sales, from UNBOUNDED PRECEDING to UNBOUNDED FOLLOWING: rows 1 to 7, sum 1500](../images/lab11/window-frames.svg)

There is no `PARTITION BY`, so all seven sales are one group.

All five frames use `ROWS`. A frame can also use `RANGE`, like the default frame in Section 9.1, but in SQL Server not with a number of rows: `2 PRECEDING` and `2 FOLLOWING` work only with `ROWS`. The next section shows another difference between them.

## 9.6 ROWS or RANGE: when rows tie

When `ORDER BY` is present inside `OVER` with no explicit frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (Section 9.1). Without ties, `RANGE` and `ROWS` give the same result. With ties, they don't:

```sql
SELECT
    Name,
    Price,
    SUM(Price) OVER (ORDER BY Price) AS RangeTotal,
    SUM(Price) OVER (ORDER BY Price
                     ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RowsTotal
FROM Product
ORDER BY Price;
```

Result:

| Name | Price | RangeTotal | RowsTotal |
|---|---:|---:|---:|
| Light Small | 10 | 10 | 10 |
| Light Medium | 30 | 130 | 40 |
| Helmet Red | 30 | 130 | 70 |
| Helmet Black | 30 | 130 | 100 |
| Helmet Blue | 30 | 130 | 130 |
| Light Large | 40 | 170 | 170 |

Four products cost `30`, so they tie on `Price`. `RANGE` treats them as one "current row": each of them includes all four, so all four get `130` — it is not a running total any more. `ROWS` adds one row at a time. The order of the tied rows is not defined, so `RowsTotal` can assign `40`, `70` and `100` to different products on your computer.

The safe way is to make the order unique: add a column that has no ties, for example `ORDER BY Price, Name`. Then `RANGE` and `ROWS` give the same result, and it is the same on every computer. Writing `ROWS` alone is not enough: the total then grows row by row, but the server still chooses the order of the tied rows.

On real data, ties are common. Many invoices can have the same date, so a running total over invoices needs `ORDER BY InvoiceDate, IDInvoice`, and one over invoice items also needs `IDInvoiceItem`.

## 9.7 Check your understanding

1. What is the difference between `ROWS` and `RANGE`?
2. Management wants the total of each sale and the one right after it. Write the frame.
3. You need the average of the current row and the four rows before it. How do you write that?
4. What are the three pieces of `OVER`, and which one is mandatory for a ranking function?

<details>
<summary>Show answers</summary>

1. `ROWS` counts physical rows — `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` is exactly 3 rows. `RANGE` uses the `ORDER BY` column's values, so tied rows are all included together, which can surprise you.
2. `ROWS BETWEEN CURRENT ROW AND 1 FOLLOWING`. For the sale on 2025-01-12 the total is `200 + 400 = 600`. The last sale has no sale after it, so its total is only its own amount.
3. `AVG(col) OVER (ORDER BY x ROWS BETWEEN 4 PRECEDING AND CURRENT ROW)` — a moving 5-item average (the current row plus 4 preceding).
4. `PARTITION BY` divides the rows into groups, `ORDER BY` orders the rows inside each group, and the frame chooses the part of the group that the current row uses. A ranking function needs `ORDER BY`.

</details>

---

# Section 10 – Analytical Functions: LAG, LEAD, FIRST_VALUE, LAST_VALUE

## 10.1 The request: better or worse than last time?

Management asks: **did each city sell more or less than the last time?** Next to every sale, show the change from the previous sale of the same city.

A row has to read a value from **another** row. The functions of this section do that. All of them need `ORDER BY` in `OVER`: without an order there is no "previous", "next", "first" or "last".

## 10.2 LAG: the previous row

`LAG(col, 1)` returns the value of `col` from the previous row of the group:

```sql
SELECT
    City,
    SaleDate,
    Amount,
    LAG(Amount, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS PrevAmount -- NEW
FROM Sale
ORDER BY City, SaleDate;
```

Result, with arrows that show where every `PrevAmount` comes from:

![Seven sales grouped by city and ordered by date. LAG copies the amount of every sale to PrevAmount in the row below, inside the same city. Berlin: NULL, then 200. Munich: NULL. Split: NULL, then 300. Zagreb: NULL, then 100](../images/lab11/lag-previous-row.svg)

The first sale of every city has `NULL`, because no row comes before it in its group. The first sale in Split does not read the row of Munich above it: that is another group.

Now the change is a subtraction:

```sql
SELECT
    City,
    SaleDate,
    Amount,
    LAG(Amount, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS PrevAmount,
    Amount
      - LAG(Amount, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS Change -- NEW
FROM Sale
ORDER BY City, SaleDate;
```

Result:

| City | SaleDate | Amount | PrevAmount | Change |
|---|---|---:|---:|---:|
| Berlin | 2024-03-15 | 200 | NULL | NULL |
| Berlin | 2025-04-05 | 400 | 200 | 200 |
| Munich | 2025-09-30 | 200 | NULL | NULL |
| Split | 2024-06-20 | 300 | NULL | NULL |
| Split | 2025-05-18 | 100 | 300 | -200 |
| Zagreb | 2024-02-10 | 100 | NULL | NULL |
| Zagreb | 2025-01-12 | 200 | 100 | 100 |

This answers the request: Berlin sold `200` more than the last time, Zagreb `100` more, and Split `200` less. Munich has only one sale, so there is nothing to compare.

The sales of each city have different dates, so "the previous sale" is well defined. If two sales can have the same date, add a unique column to the `ORDER BY`, for example `ORDER BY SaleDate, IDSale`. Otherwise the server picks the previous row arbitrarily.

## 10.3 LEAD: the next row

The next request: **when did the city sell again?** Next to every sale, show the date of the city's next sale. `LEAD(col, 1)` works like `LAG`, but reads the row after the current one:

```sql
SELECT
    City,
    SaleDate,
    LEAD(SaleDate, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS NextSaleDate -- NEW
FROM Sale
ORDER BY City, SaleDate;
```

Result:

| City | SaleDate | NextSaleDate |
|---|---|---|
| Berlin | 2024-03-15 | 2025-04-05 |
| Berlin | 2025-04-05 | NULL |
| Munich | 2025-09-30 | NULL |
| Split | 2024-06-20 | 2025-05-18 |
| Split | 2025-05-18 | NULL |
| Zagreb | 2024-02-10 | 2025-01-12 |
| Zagreb | 2025-01-12 | NULL |

![Seven sales grouped by city and ordered by date. LEAD copies the date of every sale to NextSaleDate in the row above, inside the same city. Berlin: 2025-04-05, then NULL. Munich: NULL. Split: 2025-05-18, then NULL. Zagreb: 2025-01-12, then NULL](../images/lab11/lead-next-row.svg)

Now the **last** sale of every city has `NULL`, because no row comes after it.

## 10.4 FIRST_VALUE and the LAST_VALUE trap

The last request of this section is about the price list: **next to every product, show the cheapest and the most expensive product.**

If the products are ordered by price, the cheapest is the first row and the most expensive is the last one. `FIRST_VALUE` and `LAST_VALUE` read exactly these rows:

```sql
SELECT
    Name,
    Price,
    FIRST_VALUE(Name) OVER (ORDER BY Price, Name) AS CheapestProduct,     -- NEW
    LAST_VALUE(Name)  OVER (ORDER BY Price, Name) AS MostExpensiveProduct -- NEW
FROM Product
ORDER BY Price, Name;
```

`Name` in `ORDER BY` breaks the tie between the four products that cost `30`, so the order of the rows is unique.

Result:

| Name | Price | CheapestProduct | MostExpensiveProduct |
|---|---:|---|---|
| Light Small | 10 | Light Small | **Light Small** |
| Helmet Black | 30 | Light Small | **Helmet Black** |
| Helmet Blue | 30 | Light Small | **Helmet Blue** |
| Helmet Red | 30 | Light Small | **Helmet Red** |
| Light Medium | 30 | Light Small | **Light Medium** |
| Light Large | 40 | Light Small | Light Large |

`CheapestProduct` is right on every row. `MostExpensiveProduct` is wrong: every row shows its own name. The reason is the default frame from Section 9.1, which ends at the current row. The products have a unique order here, so the last row of that frame is the current row itself:

![The same current row, Helmet Red, with two frames. The default frame, RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW, ends at Helmet Red, so LAST_VALUE returns Helmet Red. The frame ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING holds all six products, so LAST_VALUE returns Light Large, the most expensive product](../images/lab11/last-value-frame.svg)

The solution is the frame for the whole group from Section 9.5:

```sql
SELECT
    Name,
    Price,
    FIRST_VALUE(Name) OVER (ORDER BY Price, Name) AS CheapestProduct,
    LAST_VALUE(Name) OVER
    (
        ORDER BY Price, Name
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING -- NEW: the whole group
    ) AS MostExpensiveProduct
FROM Product
ORDER BY Price, Name;
```

Result:

| Name | Price | CheapestProduct | MostExpensiveProduct |
|---|---:|---|---|
| Light Small | 10 | Light Small | Light Large |
| Helmet Black | 30 | Light Small | Light Large |
| Helmet Blue | 30 | Light Small | Light Large |
| Helmet Red | 30 | Light Small | Light Large |
| Light Medium | 30 | Light Small | Light Large |
| Light Large | 40 | Light Small | Light Large |

Now every row shows both products management asked for. `FIRST_VALUE` does not need the longer frame, because the default frame already starts at the first row.

> [!IMPORTANT]
> Whenever you use `LAST_VALUE`, add the explicit `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` frame. Always.

## 10.5 The four functions in short

```
LAG(col, n)        value of col from n rows BEFORE the current row
LEAD(col, n)       value of col from n rows AFTER the current row
FIRST_VALUE(col)   value of col in the FIRST row of the frame
LAST_VALUE(col)    value of col in the LAST row of the frame (write the frame!)

ORDER BY       mandatory
PARTITION BY   optional — restarts per group
```

| Function | Use for |
|---|---|
| `LAG` | Change from the previous month, order or measurement |
| `LEAD` | Time until the next event, end date of a version |
| `FIRST_VALUE`, `LAST_VALUE` | Comparing every row with the first or last one, e.g. the opening price of the day |

## 10.6 Which function needs which piece

You have now seen all the functions of this lab. Which pieces of `OVER` you need depends on the function:

| Functions | `PARTITION BY` | `ORDER BY` in `OVER` | Frame |
|---|:---:|:---:|:---:|
| Ranking: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` | optional | **mandatory** | not allowed |
| Aggregate: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` | optional | optional | optional, needs `ORDER BY` |
| `LAG`, `LEAD` | optional | **mandatory** | not allowed |
| `FIRST_VALUE`, `LAST_VALUE` | optional | **mandatory** | optional |

A ranking function without `ORDER BY` makes no sense — ranked by what? Same for `LAG`/`LEAD`/`FIRST_VALUE` — "previous" and "first" are meaningless without an order. An aggregate *without* `ORDER BY` gives the same value on every row of the partition; with `ORDER BY`, it gives a running total (Section 8).

## 10.7 Check your understanding

1. What does `LAG(col, 1)` return in the first row of a partition?
2. Give one real-world use for `LEAD`.
3. Why does `LAST_VALUE` need an explicit frame to behave as its name suggests?

<details>
<summary>Show answers</summary>

1. `NULL` — there is no previous row to reach back to. A third argument overrides this: `LAG(col, 1, 0)` returns `0` instead of `NULL` at the edge.
2. "When does the next event happen after this one" — time until the next login, order, or state change; also gap detection, by filtering on an abnormally large difference between a row and its `LEAD`.
3. The default frame with `ORDER BY` is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, so the frame ends at the current row, and "the last value" is only the last one so far, not the last one of the group. The fix is `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

</details>

---

# Section 11 – Common Mistakes and Final Questions

## 11.1 Common mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Treating a `ROLLUP` `NULL` as always meaning "no data" | It can also mean "this column was dropped to make a total" | Use `GROUPING(col)` to tell the two apart |
| Sorting a labeled report by the label columns | `Total` and `Grand total` are sorted as text, between the other values | `ORDER BY GROUPING(col), col` for each grouping column |
| Getting `ROLLUP` column order backwards | The order determines which column "rolls up" first | List the columns from the top of the hierarchy down: the most detailed column goes last, on the right |
| Filtering by a window function in `WHERE` or `HAVING` | Error 4108: both run before `SELECT`, when the rank does not exist yet | Put the query in a subquery in `FROM` and filter outside (Section 7.6) |
| Using `LAST_VALUE` without an explicit frame | Default frame ends at the current row — you get the row itself, not the true last value | Always add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| Expecting `RANK` to give exactly `N` rows per partition when filtering top-`N` | Ties can produce more than `N` | Use `ROW_NUMBER` when you need exactly `N`, `RANK`/`DENSE_RANK` when ties should matter |
| Assuming `RANGE` and `ROWS` always behave the same | They agree only when there are no ties on the `ORDER BY` column | Make the order unique: add a column without ties, for example the primary key |

## 11.2 Final questions

1. What does a window function do that `GROUP BY` — including `ROLLUP`, `CUBE`, and `GROUPING SETS` — cannot?
2. You need (a) a revenue report with a subtotal per country and a grand total, and (b) a list of every sale with the total revenue of its country on the same row. Which tool do you use for each?
3. Why can't a plain `WHERE City IS NOT NULL` filter out a `ROLLUP` subtotal row?
4. What is the practical rule of thumb for choosing between `ROLLUP`, `CUBE`, and `GROUPING SETS`?
5. Name the three families of window functions.

<details>
<summary>Show answers</summary>

1. It aggregates across a set of rows without collapsing those rows — every input row survives, with an extra column summarizing its neighborhood. `GROUP BY` and its extensions always turn each group into one output row.
2. (a) `GROUP BY ROLLUP` (or `GROUPING SETS`) — the report needs one row per country plus a grand total, so collapsing is exactly right. (b) A window function, `SUM(...) OVER (PARTITION BY Country)` — every sale must stay in the result.
3. The subtotal row's `City` is `NULL` because the column was dropped, not because of the data. `WHERE` runs before `GROUP BY`, so it cannot see or remove a row that `GROUP BY ROLLUP` creates afterward. It would only remove sales whose city really is `NULL`.
4. `ROLLUP` for subtotals up a real hierarchy (most reports); `CUBE` only when you genuinely need every combination; `GROUPING SETS` when you want an exact, explicit list that neither of the other two can produce alone.
5. Ranking, aggregate, analytical.

</details>

## 11.3 Remove the practice database

When you are done with the lab, remove `SalesLab`. `DROP DATABASE` deletes the database with all its tables and data; skip this step if you want to keep it for practice:

```sql
USE master;
GO

DROP DATABASE SalesLab;
```

---

# Key takeaways

- **`ROLLUP(a, b, c)` walks up the hierarchy.** Four grouping levels for three columns.
- **`NULL` in a grouped result has two meanings.** Use `GROUPING(col)` to tell "dropped to make a total" apart from "really `NULL`", `CASE WHEN GROUPING(col) = 1 THEN 'Total' ...` to label the totals, and `ORDER BY GROUPING(col), col` to put them under their rows.
- **`CUBE(a, b, c)` explores every combination.** `2^n` levels — reach for it only when you need them all.
- **`GROUPING SETS` is the underlying primitive.** Every `ROLLUP` and `CUBE` can be rewritten as one; use it directly when you want exact control.
- **`()` is the grand total**: the level with no grouping columns.
- **Window functions aggregate without collapsing.** Every input row survives; each gets one extra column summarizing its neighborhood. Before writing a query, ask: every source row, or one row per group?
- **The shape is always `func(...) OVER (PARTITION BY ... ORDER BY ... frame)`.** Three optional pieces, each with a specific job.
- **Three families.** Ranking (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`), aggregate (`SUM`/`AVG`/`COUNT`/`MIN`/`MAX` with `OVER`), analytical (`FIRST_VALUE`, `LAST_VALUE`, `LAG`, `LEAD`).
- **Aggregate + `ORDER BY` inside `OVER` = a running total**, reset at each partition boundary — as long as the order has no ties.
- **`ORDER BY` in `OVER` brings a default frame**, from the first row to the current one. Write your own frame when you need other rows, for example the last three.
- **To filter by a window function, use a subquery in `FROM`.** `WHERE` and `HAVING` run too early.
- **`LAG`/`LEAD` reach back and forward** — for comparing a row with the previous or the next one.
- **`LAST_VALUE` needs an explicit frame.** Always write `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

Back to the opening questions: a report with subtotals and a grand total is what `ROLLUP`, `CUBE`, and `GROUPING SETS` produce — natively, in one query, with no `UNION` in sight. A row that must keep its detail **and** see an aggregate is what a window function produces: `GROUP BY Country` loses every row but the aggregate, while `SUM(...) OVER (PARTITION BY Country)` keeps every row and adds it.

**Looking ahead:** Between advanced grouping and window functions, you now have two tools that cover many of the reports a business asks for, without a specialized BI tool.

---

## Additional practice

Exercises for this lab are in [Advanced Grouping and Window Function Exercises](../exercises/lab11-grouping-and-window-functions.md). They use `AdventureWorksENG`. Exercises 1–8 practise Part A (see [Practice before Part B](#practice-before-part-b)); [Exercises 9–23](../exercises/lab11-grouping-and-window-functions.md#part-b--ranking-functions) practise Part B, including the median (Exercise 22), which this lab does not cover.

---

# Additional Reading

The following topics extend the lab. They are not required for the exercises. The examples use the `SalesLab` database, so run them before you remove it (Section 11.3).

## A. GROUPING_ID(): one number for the level

`GROUPING(col)` says whether **one** column was dropped. `GROUPING_ID(col1, col2)` puts the answers for several columns into one number, so every grouping level gets its own:

```sql
SELECT
    Country,
    YEAR(SaleDate) AS SaleYear,
    SUM(Amount) AS Revenue,
    GROUPING_ID(Country, YEAR(SaleDate)) AS LevelID -- NEW
FROM Sale
GROUP BY CUBE (Country, YEAR(SaleDate))
ORDER BY LevelID, Country, SaleYear;
```

Result:

| Country | SaleYear | Revenue | LevelID |
|---|---|---:|---:|
| Croatia | 2024 | 400 | 0 |
| Croatia | 2025 | 300 | 0 |
| Germany | 2024 | 200 | 0 |
| Germany | 2025 | 600 | 0 |
| Croatia | NULL | 700 | 1 |
| Germany | NULL | 800 | 1 |
| NULL | 2024 | 600 | 2 |
| NULL | 2025 | 900 | 2 |
| NULL | NULL | 1500 | 3 |

Read the two `GROUPING()` flags as one binary number, `Country` first: `00` is 0, `01` is 1, `10` is 2, `11` is 3. This is useful when you want only one level of a larger report: `HAVING GROUPING_ID(Country, YEAR(SaleDate)) = 2` keeps only the totals per year.

## B. Percent of the total

How much of the total revenue does each sale bring? The empty `OVER ()` from Section 6.2 puts the total next to every sale, so you can divide by it:

```sql
SELECT
    City,
    SaleDate,
    Amount,
    CAST(100.0 * Amount / SUM(Amount) OVER () AS decimal(5, 1)) AS PercentOfTotal -- NEW
FROM Sale
ORDER BY SaleDate;
```

Result:

| City | SaleDate | Amount | PercentOfTotal |
|---|---|---:|---:|
| Zagreb | 2024-02-10 | 100 | 6.7 |
| Berlin | 2024-03-15 | 200 | 13.3 |
| Split | 2024-06-20 | 300 | 20.0 |
| Zagreb | 2025-01-12 | 200 | 13.3 |
| Berlin | 2025-04-05 | 400 | 26.7 |
| Split | 2025-05-18 | 100 | 6.7 |
| Munich | 2025-09-30 | 200 | 13.3 |

Write `100.0`, not `100`. `Amount` is an `int`, and SQL Server cuts off the decimals when it divides two whole numbers: with `100`, the first sale would show `6`. `CAST` rounds the result to one decimal place.

For the share within a country, use `SUM(Amount) OVER (PARTITION BY Country)` instead.

## C. The WINDOW clause: write the window once

In Section 10.2, the same `OVER (PARTITION BY City ORDER BY SaleDate)` is written twice. Since SQL Server 2022, you can give the window a name and use the name instead:

```sql
SELECT
    City,
    SaleDate,
    Amount,
    LAG(Amount, 1) OVER CitySales AS PrevAmount,
    Amount - LAG(Amount, 1) OVER CitySales AS Change
FROM Sale
WINDOW CitySales AS (PARTITION BY City ORDER BY SaleDate) -- NEW
ORDER BY City, SaleDate;
```

The result is the same as in Section 10.2. If the window changes, you change it in one place.

The clause does not work in SQL Server 2019 and older, and the database must have compatibility level 160 or higher. A database restored from an older server can have a lower level even on a new server.

## D. Statistical window functions

`PERCENT_RANK()` and `CUME_DIST()` compute a row's relative standing in its partition (for example, "this product is more expensive than 80 % of the others") — useful once `NTILE` stops being precise enough. `PERCENTILE_CONT()` and `PERCENTILE_DISC()` return the value at a given percentile; `PERCENTILE_CONT(0.5)` is the median, which SQL Server has no separate function for. Exercise 22 uses it.
