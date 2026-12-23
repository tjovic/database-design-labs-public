# Lab 11 – Advanced Grouping and Window Functions

**Database:** `Lab11`, a small practice database you create in the setup below, and `AdventureWorksENG`

Every lab so far has been about building a database — tables, procedures, indexes, transactions. The database is now built. It holds data. The question changes: not "how do I put data in", but "how do I ask hard questions of it"?

This lab answers two kinds of questions:

- **Part A – Advanced grouping.** A report with subtotals for every country and a grand total at the bottom. Writing that in plain SQL usually means several queries glued together with `UNION`. Three extensions to `GROUP BY` produce that shape in a single query.
- **Part B – Window functions.** Every product **and** its subcategory's total on the same row, a ranking, or a running total that updates on every row. `GROUP BY` cannot do this, because it collapses the rows. A window function aggregates **without collapsing them**.

> [!IMPORTANT]
> **Core idea:** `GROUP BY` collapses rows into groups. `ROLLUP`, `CUBE`, and `GROUPING SETS` run several `GROUP BY`s at once and stack the results. A window function, `OVER (PARTITION BY ... ORDER BY ...)`, keeps every row and adds a column that summarizes the rows around it.

Both tools are part of the SQL standard, so the same ideas work in Oracle, PostgreSQL and MySQL as well. `ROLLUP`, `CUBE` and `GROUPING SETS` were added in SQL:1999, and SQL Server has supported this syntax since version 2008. Window functions were first added to SQL:1999, as an OLAP amendment, and became part of the main standard in SQL:2003. SQL Server has had ranking functions and `OVER (PARTITION BY ...)` since version 2005; frames, `LAG`/`LEAD` and `FIRST_VALUE`/`LAST_VALUE` came with SQL Server 2012. That is why older solutions you find online often build running totals and "previous row" comparisons with self-joins and subqueries: these tools did not exist yet.

---

## Learning objectives

After completing this lab, you should be able to:

- use `ROLLUP` to produce subtotals up a hierarchy in one query;
- use `GROUPING()` to tell a "this column was rolled away" `NULL` apart from a real data `NULL`, and build a readable report label from it;
- use `CUBE` to produce every combination of subtotals, and explain why it grows as `2^n`;
- use `GROUPING SETS` to choose exactly which grouping levels appear, including levels neither `ROLLUP` nor `CUBE` can produce alone;
- rewrite any `ROLLUP` or `CUBE` as an equivalent `GROUPING SETS` list;
- explain the difference between a bare aggregate and `GROUP BY ()`, and why they only disagree on an empty input;
- describe the three parts of a window function's `OVER` clause, and which are mandatory for which function family;
- use `ROW_NUMBER`, `RANK`, `DENSE_RANK`, and `NTILE`, and explain how they treat ties differently;
- rank the rows of a `GROUP BY` result with a window function ordered by an aggregate;
- use `SUM`/`AVG`/`COUNT`/`MIN`/`MAX` with `OVER`, and explain why adding `ORDER BY` turns a constant into a running total;
- use `LAG` and `LEAD` to compare a row to its neighbors in an ordered partition;
- explain why `LAST_VALUE` needs an explicit frame, and write that frame correctly;
- choose between `ROWS` and `RANGE` framing, and write the four most common frame idioms.

---

# Setup: the Lab11 database

Every new tool in this lab is shown first on a small database: two tables, a few rows, round numbers. You can check every result in your head and see what the tool does, not only what it returns. Then the same tools run on `AdventureWorksENG`.

```sql
CREATE DATABASE Lab11;
GO

USE Lab11;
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
    IDProduct   int IDENTITY PRIMARY KEY,
    Name        nvarchar(50) NOT NULL,
    Subcategory nvarchar(50) NOT NULL,
    Price       decimal(10, 2) NOT NULL
);

INSERT INTO Product (Name, Subcategory, Price)
VALUES
    ('Sport-100 Helmet, Red',        'Helmets', 34.99),
    ('Sport-100 Helmet, Black',      'Helmets', 34.99),
    ('Sport-100 Helmet, Blue',       'Helmets', 34.99),
    ('Taillights - Battery-Powered', 'Lights',  13.99),
    ('Headlights - Dual-Beam',       'Lights',  34.99),
    ('Headlights - Weatherproof',    'Lights',  44.99);
```

`Sale` holds seven sales in two countries, three cities and two years. Part A builds reports from it.

| IDSale | Country | City | SaleDate | Amount |
|---:|---|---|---|---:|
| 1 | Croatia | Zagreb | 2024-02-10 | 100 |
| 2 | Germany | Berlin | 2024-03-15 | 200 |
| 3 | Croatia | Split | 2024-06-20 | 300 |
| 4 | Croatia | Zagreb | 2025-01-12 | 200 |
| 5 | Germany | Berlin | 2025-04-05 | 400 |
| 6 | Croatia | Split | 2025-05-18 | 100 |
| 7 | Germany | Munich | 2025-09-30 | 200 |

`Product` holds six products from `AdventureWorksENG`, with their prices. Part B uses it. Four of the six cost `34.99`; that tie matters in Sections 7 and 10.

| IDProduct | Name | Subcategory | Price |
|---:|---|---|---:|
| 1 | Sport-100 Helmet, Red | Helmets | 34.99 |
| 2 | Sport-100 Helmet, Black | Helmets | 34.99 |
| 3 | Sport-100 Helmet, Blue | Helmets | 34.99 |
| 4 | Taillights - Battery-Powered | Lights | 13.99 |
| 5 | Headlights - Dual-Beam | Lights | 34.99 |
| 6 | Headlights - Weatherproof | Lights | 44.99 |

---

# 🟦 Part A – Advanced Grouping

# Section 1 – The Problem: A Report with Subtotals

## 1.1 The request

Management asks for a revenue report: revenue for every city, a subtotal for every country, and a grand total. They want it to look like this:

| Country | City | Revenue |
|---|---|---:|
| Croatia | Split | 400 |
| Croatia | Zagreb | 300 |
| **Croatia** | **Total** | **700** |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| **Germany** | **Total** | **800** |
| **Grand total** | **Total** | **1500** |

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

- every level is a separate query over the same table. On a real database each part repeats the whole `FROM` with all its `JOIN`s (Section 3.6 shows the real report);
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

## 2.1 The algorithm

> [!NOTE]
> **Why "rollup"?** *Roll up* is a reporting term: detail data "rolls up" into a higher level — cities roll up into countries, countries into the grand total. The opposite direction, from a total down to its details, is called *drill down*.

`ROLLUP` takes a list of columns, ordered from the top of the hierarchy (left) down to the most detailed level (right). It groups by all of them, then drops the rightmost column and groups again, and repeats until no column is left — the grand total. The results of all these groupings are stacked into one result.

`ROLLUP (Country, City)` gives three grouping levels:

| Level | The same as | Rows |
|---|---|---|
| `(Country, City)` | `GROUP BY Country, City` | one per city |
| `(Country)` | `GROUP BY Country` | one per country |
| `()` | no `GROUP BY` | the grand total |

These are exactly the three parts of the `UNION ALL` query in Section 1.1.

With three columns, `ROLLUP (a, b, c)` gives four levels: `(a, b, c)`, `(a, b)`, `(a)`, and `()`. Drop the rightmost column, group again, repeat.

## 2.2 Demo: the same report in one query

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

These are the same 7 rows as from the `UNION ALL` query in Section 1.1 — from one query instead of three. How the server computes the levels, and how many times it reads the table, is up to the query optimizer. Each row comes from one of the three grouping levels, and a column that a level does not group by is `NULL`. We say that the column was **rolled away**:

![The seven rows of the ROLLUP result, colored by grouping level. Four city rows come from GROUP BY Country, City. Two country subtotals come from GROUP BY Country; their City is NULL. The grand total comes from no GROUP BY; both Country and City are NULL. ORDER BY puts the NULL rows first, so the levels are mixed in the result](../images/lab11/rollup-result-levels.svg)

`ROLLUP` fixes the query, not the result: the totals still show `NULL` and still come out above their details, exactly as in Section 1.1. Section 3 adds the labels (3.2) and puts the totals at the bottom (3.3).

## 2.3 Check your understanding

1. Describe the algorithm for `ROLLUP(a, b, c)` in your own words.
2. How many grouping levels does `ROLLUP(a, b, c)` produce?
3. In the result of Section 2.2, one row has `Croatia`, `NULL` and `700`. What does this `NULL` mean?

<details>
<summary>Show answers</summary>

1. Group by the full column list, then repeatedly drop the rightmost column and group again, until no columns remain (the grand total).
2. Four: `(a, b, c)`, `(a, b)`, `(a)`, `()`.
3. The row comes from the level `(Country)`, which does not group by `City`: the column was *rolled away*. The row is the subtotal of all cities in Croatia.

</details>

---

# Section 3 – GROUPING(): Finishing the Report

The report from Section 2.2 has the right numbers, but two problems from Section 1.1 are still open: the totals show `NULL` instead of a label, and they stand above their details. Both need the answer to the same question: **which rows are totals?**

## 3.1 GROUPING(): which rows are totals?

`GROUPING(col)` returns `1` if `col` was rolled away to produce the current row, and `0` otherwise:

```sql
SELECT
    Country,
    City,
    SUM(Amount) AS Revenue,
    GROUPING(Country) AS CountryRolledUp, -- NEW
    GROUPING(City) AS CityRolledUp        -- NEW
FROM Sale
GROUP BY ROLLUP (Country, City)
ORDER BY Country, City;
```

Result:

| Country | City | Revenue | CountryRolledUp | CityRolledUp |
|---|---|---:|---:|---:|
| NULL | NULL | 1500 | 1 | 1 |
| Croatia | NULL | 700 | 0 | 1 |
| Croatia | Split | 400 | 0 | 0 |
| Croatia | Zagreb | 300 | 0 | 0 |
| Germany | NULL | 800 | 0 | 1 |
| Germany | Berlin | 600 | 0 | 0 |
| Germany | Munich | 200 | 0 | 0 |

The two flags name the level of every row: `0, 0` is a city, `0, 1` is a country subtotal, and `1, 1` is the grand total.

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
| Croatia | Total | 700 |
| Croatia | Zagreb | 300 |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| Germany | Total | 800 |
| Grand total | Total | 1500 |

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
| Croatia | Total | 700 |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| Germany | Total | 800 |
| Grand total | Total | 1500 |

This is exactly the report management asked for in Section 1.1, from one short query.

## 3.4 Why not just IS NULL?

In this data, every `NULL` city is a total, so `CASE WHEN City IS NULL THEN 'Total'` would give the same labels. Then a new sale arrives, and nobody recorded the city:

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

Two rows show `Croatia` and `NULL`. One is the new sale, a detail row whose city really is `NULL` (`50`). The other is the Croatia subtotal, where `City` was rolled away (`750`). `IS NULL` looks only at the value, so it calls both of them *Total*. `GROUPING()` knows which one is the total.

Only one thing is left: the new sale shows `NULL` as its city. Once `GROUPING()` has taken care of the totals, any `NULL` that remains is real data, so it can get its own label:

```sql
SELECT
    CASE WHEN GROUPING(Country) = 1 THEN 'Grand total'
         ELSE Country
    END AS Country,
    CASE WHEN GROUPING(City) = 1 THEN 'Total'
         WHEN City IS NULL       THEN '(unknown)' -- NEW: a real NULL
         ELSE City
    END AS City,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY ROLLUP (Country, City)
ORDER BY GROUPING(Country), Country, GROUPING(City), City;
```

Result:

| Country | City | Revenue |
|---|---|---:|
| Croatia | (unknown) | 50 |
| Croatia | Split | 400 |
| Croatia | Zagreb | 300 |
| Croatia | Total | 750 |
| Germany | Berlin | 600 |
| Germany | Munich | 200 |
| Germany | Total | 800 |
| Grand total | Total | 1550 |

That sale was only a test, and the following sections do not need it. Remove it:

```sql
DELETE FROM Sale WHERE City IS NULL;
```

## 3.5 When does GROUPING() run?

`ROLLUP` and `GROUPING()` work at different moments of the query. `GROUP BY` **makes** the rows, one per group on every level you asked for. `GROUPING()` **reads** each finished row and tells whether a column was rolled away. That is why `GROUPING()` can appear wherever an aggregate can — in `SELECT`, `HAVING` and `ORDER BY` — but not in `WHERE`, which runs before the levels exist. The picture shows the two `NULL` rows of Croatia from Section 3.4:

![The logical order of the query: FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY. GROUP BY ROLLUP (Country, City) makes the rows on three levels: (Country, City), (Country) and (). SELECT reads each finished row: for Croatia, NULL, 50 GROUPING(City) is 0, a real sale with an unknown city; for Croatia, NULL, 750 GROUPING(City) is 1, the subtotal. GROUPING() is not available in WHERE, which runs before GROUP BY; it is allowed in HAVING, SELECT and ORDER BY](../images/lab11/grouping-mental-model.svg)

## 3.6 On the real data

The same report on `AdventureWorksENG`. The query is the one from Section 3.3; only the `FROM` is longer, because country and city come from four joined tables. Written with `UNION ALL`, each of the three levels would repeat all four `JOIN`s.

```sql
USE AdventureWorksENG;
GO

SELECT
    CASE WHEN GROUPING(s.Name) = 1 THEN 'Grand total'
         ELSE s.Name
    END AS Country,
    CASE WHEN GROUPING(c.Name) = 1 THEN 'Total'
         ELSE c.Name
    END AS City,
    SUM(ii.TotalPrice) AS Revenue
FROM InvoiceItem ii
JOIN Invoice i ON i.IDInvoice = ii.InvoiceID
JOIN Customer cu ON cu.IDCustomer = i.CustomerID
JOIN City c ON c.IDCity = cu.CityID
JOIN State s ON s.IDState = c.StateID
GROUP BY ROLLUP (s.Name, c.Name)
ORDER BY GROUPING(s.Name), s.Name, GROUPING(c.Name), c.Name;
```

The `CASE` needs no `(unknown)` branch: every customer in `AdventureWorksENG` has a city.

Result (the first 6 and the last of 17 rows):

> The result tables show amounts rounded to two decimal places. SSMS shows six, because `TotalPrice` has six decimal places.

| Country | City | Revenue |
|---|---|---:|
| Croatia | Osijek | 8033930.58 |
| Croatia | Pula | 7959271.67 |
| Croatia | Rijeka | 8808797.44 |
| Croatia | Split | 11539959.82 |
| Croatia | Zagreb | 9310550.36 |
| Croatia | Total | 45652509.87 |
| ... | ... | ... |
| Grand total | Total | 109846381.40 |

## 3.7 Check your understanding

1. In Section 3.4, why does `CASE WHEN City IS NULL` label the new sale as *Total*, while `GROUPING()` does not?
2. Why can't you use `WHERE GROUPING(City) = 1` to keep only the totals? Which clause can do it?
3. Why does Section 3.3 sort by `GROUPING(City)` before `City`?

<details>
<summary>Show answers</summary>

1. The new sale and the Croatia subtotal both have `City = NULL`, and `IS NULL` sees only that value. `GROUPING(City)` tells how the row was made: `0` for the sale, whose city is really unknown, and `1` for the subtotal, where `ROLLUP` removed the column.
2. `WHERE` runs before `GROUP BY`, when the totals do not exist yet. `HAVING` runs after it, so `HAVING GROUPING(City) = 1` works.
3. Detail rows have `GROUPING(City) = 0`, the country subtotal has `1`. Sorting by the flag first puts the subtotal after the cities of its country, whatever its label is. Sorting by `City` alone sorts the labels as text.

</details>

---

# Section 4 – CUBE: Every Combination

## 4.1 The algorithm

> [!NOTE]
> **Why "cube"?** The name comes from the *data cube* of analytical (OLAP) systems: each grouping column is one dimension, one axis of the cube. With three columns the cube has three axes, and `CUBE` computes the totals for every axis and every combination of them — every face, edge and corner of the cube.

`CUBE` has the same syntax as `ROLLUP`, but instead of walking a hierarchy in one direction, it groups by every combination of the columns.

For `Country` and `City`, that would add rows grouped by `City` alone, "revenue for this city across all countries". In this data every city belongs to exactly one country, so those rows only repeat the detail rows. Whether a combination is useful depends on what the columns mean in the business, not on the syntax. `CUBE` is useful when the columns are **independent** dimensions — for example, country and year: both countries have sales in both years.

`CUBE (Country, YEAR(SaleDate))` gives four grouping levels:

| Level | The same as | Rows |
|---|---|---|
| `(Country, SaleYear)` | `GROUP BY Country, YEAR(SaleDate)` | one per country and year |
| `(Country)` | `GROUP BY Country` | one per country |
| `(SaleYear)` | `GROUP BY YEAR(SaleDate)` | one per year |
| `()` | no `GROUP BY` | the grand total |

Compared to `ROLLUP (Country, YEAR(SaleDate))`, there is one extra level, `(SaleYear)`: `ROLLUP` never drops a column on the left while keeping one on the right.

Each new column doubles the number of levels: for n columns, `CUBE` gives 2^n. Written with `UNION ALL` as in Section 1.1, this report would be four `SELECT`s; with three columns it would be eight, with four columns sixteen — while the `CUBE` stays one line of `GROUP BY`. `ROLLUP` is a straight line up the hierarchy; `CUBE` is the entire lattice of combinations:

![ROLLUP (a, b, c) is a line of four grouping levels: (a, b, c), (a, b), (a), (). CUBE (a, b, c) is a lattice of all eight combinations: (a, b, c); (a, b), (a, c), (b, c); (a), (b), (c); and (). The four ROLLUP levels are highlighted inside the lattice](../images/lab11/rollup-line-cube-lattice.svg)

## 4.2 Demo: country and year

This demo uses the `Sale` table again, so go back to the `Lab11` database:

```sql
USE Lab11;
GO
```

```sql
SELECT
    Country,
    YEAR(SaleDate) AS SaleYear,
    SUM(Amount) AS Revenue
FROM Sale
GROUP BY CUBE (Country, YEAR(SaleDate)) -- NEW: every combination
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

The two year totals, `600` and `900`, are the rows that `ROLLUP (Country, YEAR(SaleDate))` would not return.

The labels and the order from Section 3 work with `CUBE` and `GROUPING SETS` in the same way. This section and the next leave them out, to keep the queries short.

## 4.3 When to use CUBE — and when not

| Use CUBE when | Don't use CUBE when |
|---|---|
| You need totals for every combination of independent dimensions | The columns form a hierarchy — `ROLLUP` already gives you what you need |
| Building a pivot table with fully interchangeable dimensions | You want only some combinations — use `GROUPING SETS` instead |
| | You have many columns: `CUBE` on 6 columns is 64 grouping levels |

> [!IMPORTANT]
> Reach for `ROLLUP` first. Escalate to `CUBE` only when you actually need the extra combinations.

## 4.4 Check your understanding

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

## 5.1 The general form

`GROUPING SETS` is the explicit, general form. The name is literal — a *set of groupings*: you list exactly which grouping levels you want, nothing more.

`GROUPING SETS ((Country), (YEAR(SaleDate)), ())` gives exactly the three levels it lists:

| Level | The same as | Rows |
|---|---|---|
| `(Country)` | `GROUP BY Country` | one per country |
| `(SaleYear)` | `GROUP BY YEAR(SaleDate)` | one per year |
| `()` | no `GROUP BY` | the grand total |

`ROLLUP` and `CUBE` are shortcuts for specific `GROUPING SETS` lists. The reports of Sections 2.2 and 4.2 could be written like this:

```text
ROLLUP (Country, City)          ==  GROUPING SETS ((Country, City), (Country), ())
CUBE (Country, YEAR(SaleDate))  ==  GROUPING SETS ((Country, YEAR(SaleDate)), (Country), (YEAR(SaleDate)), ())
```

> [!WARNING]
> **The inner parentheses matter.** Every item of the list is one level. A level with a single column can be written without parentheses, so `(Country)` and `Country` are the same. A level with more columns cannot:
>
> - `GROUPING SETS (Country, City)` — **two** levels: by country, and by city;
> - `GROUPING SETS ((Country, City))` — **one** level: by country and city together.
>
> This lab always writes the inner parentheses, so that every level is easy to see.

## 5.2 Demo: totals without the detail rows

Management now wants only the totals from Section 4.2: one row per country, one row per year, and the grand total — without the four country-and-year detail rows.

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

These are the rows of the `CUBE` result in Section 4.2 without the four green detail rows: the totals per year, per country and the grand total.

Neither `ROLLUP` nor `CUBE` can produce this shape alone; both would include the detail rows. `GROUPING SETS` lets you skip them.

| Tool | Produces |
|---|---|
| `ROLLUP` | Subtotals up a hierarchy |
| `CUBE` | Every possible subtotal |
| `GROUPING SETS` | Exactly the levels you list |

## 5.3 A closer look at ()

The level `()` groups by nothing: the whole table is one group. It can also stand alone, as `GROUP BY ()`:

```sql
-- The bare aggregate
SELECT SUM(Amount) AS GrandTotal FROM Sale;

-- Group by nothing
SELECT SUM(Amount) AS GrandTotal FROM Sale GROUP BY ();
```

Both return `1500`. They differ only on an empty input:

| Form | Over 0 rows |
|---|---|
| Bare aggregate | 1 result row, value `NULL` |
| `GROUP BY ()` | 0 result rows |

## 5.4 Check your understanding

Questions 2 to 4 are about choosing the tool. Decide which rows the result must contain before you think about the syntax.

1. Rewrite `ROLLUP(a, b, c)` as a `GROUPING SETS` list.
2. You need revenue for every country and city, a subtotal for every country, and a grand total. Which tool do you choose, and why?
3. You need only the totals: one row per country, one row per year, and the grand total — without the rows per country and year. Which tool do you choose?
4. You need every combination: rows per country and year, totals per country, totals per year, and the grand total. Which tool do you choose?
5. What does `SELECT SUM(Amount) FROM Sale WHERE 1 = 0 GROUP BY ()` return?

<details>
<summary>Show answers</summary>

1. `GROUPING SETS ((a, b, c), (a, b), (a), ())`.
2. `ROLLUP (Country, City)`. Country and city form a hierarchy, and the report needs exactly the levels on the way up: `(Country, City)`, `(Country)`, `()` (Section 2.2).
3. `GROUPING SETS ((Country), (YEAR(SaleDate)), ())`. Neither `ROLLUP` nor `CUBE` can skip the detail level; `GROUPING SETS` returns only the levels you list (Section 5.2).
4. `CUBE (Country, YEAR(SaleDate))`. Country and year are independent, and the report needs all four combinations (Section 4.2).
5. No rows. `WHERE 1 = 0` leaves an empty input, and `GROUP BY ()` returns one row per group — there are no rows, so there is no group. Without `GROUP BY ()`, the same query returns one row with `NULL`.

</details>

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

Part A produced subtotals and grand totals in one query — but every one of `ROLLUP`, `CUBE`, and `GROUPING SETS` *collapses* rows. Each group becomes one output row; the detail is gone. That's fine for a report. It's no help when you want to see every product **and** its category's total on the same row, or rank rows without losing the rows themselves, or compute a running total that updates on every row.

The tool built for exactly that is the window function. It aggregates across a set of rows **without collapsing them**.

Part B works in the `Lab11` database again, mostly on the six products of the `Product` table:

```sql
USE Lab11;
GO
```

# Section 6 – The Anatomy of a Window Function

## 6.1 Grouped versus windowed

> [!NOTE]
> **Why "window"?** The *window* is the set of rows the function looks at for the current row, as if it looked at the table through a window. `OVER` says which window the function is computed over, and the window can move along with the current row (the *frame*, Section 10). That is where the term *sliding window* comes from.

```sql
-- Grouped: one row per subcategory, detail gone
SELECT Subcategory, SUM(Price) AS SubcategoryTotal
FROM Product
GROUP BY Subcategory;
```

`GROUP BY` returns 2 rows, one per subcategory, and the products are gone. With the tools you already know, the way to keep every product **and** show its subcategory's total is a correlated subquery in `SELECT`:

```sql
-- With a subquery: every product, plus its subcategory's total
SELECT p.Name, p.Subcategory, p.Price,
       (SELECT SUM(p2.Price)
        FROM Product p2
        WHERE p2.Subcategory = p.Subcategory) AS SubcategoryTotal
FROM Product p;
```

The result is right: all 6 products, each with the total of its subcategory. But the query needs a second alias for the same table and a condition that ties the subquery to the outer row by hand, and logically the subquery runs once for every row. A window function says "the total of my group" directly:

```sql
-- Windowed: every product, plus its subcategory's total
SELECT Name, Subcategory, Price,
       SUM(Price) OVER (PARTITION BY Subcategory) AS SubcategoryTotal
FROM Product;
```

The windowed query returns the same 6 rows as the subquery. Side by side with the grouped query:

![Six products of two subcategories. GROUP BY Subcategory collapses them into two rows, one per subcategory. SUM(Price) OVER (PARTITION BY Subcategory) keeps all six rows and adds the subcategory total, 104.97 or 93.97, to each](../images/lab11/grouped-vs-windowed.svg)

Same aggregate, same partitioning by subcategory. `GROUP BY` loses the individual rows. The window function keeps every row **and** adds the aggregate as an extra column, living on every row of the partition it applies to. Everything in Part B is a variation on that one pattern.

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

A function, the keyword `OVER`, and up to three optional pieces inside the parentheses: `PARTITION BY` slices the rows into independent strips; `ORDER BY` orders the rows within each strip; a frame (Section 10) defines a sliding window inside the ordered strip.

![The three pieces of OVER on six products: PARTITION BY Subcategory splits them into Helmets and Lights; ORDER BY Price orders the rows inside each group; a frame from the first row to the current row gives Headlights - Dual-Beam the sum 13.99 + 34.99 = 48.98](../images/lab11/window-anatomy.svg)

Which pieces you need depends on the function:

| Functions | `PARTITION BY` | `ORDER BY` in `OVER` | Frame |
|---|:---:|:---:|:---:|
| Ranking: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` | optional | **mandatory** | not allowed |
| Aggregate: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` | optional | optional | optional, needs `ORDER BY` |
| `LAG`, `LEAD` | optional | **mandatory** | not allowed |
| `FIRST_VALUE`, `LAST_VALUE` | optional | **mandatory** | optional |

A ranking function without `ORDER BY` makes no sense — ranked by what? Same for `LAG`/`LEAD`/`FIRST_VALUE` — "previous" and "first" are meaningless without an order. An aggregate *without* `ORDER BY` means "across the whole partition, same value on every row"; Section 8 shows what `ORDER BY` changes.

> [!IMPORTANT]
> The `ORDER BY` inside `OVER` decides only how the function sees the rows. It does not sort the result. For a stable order of the output, the query needs its own `ORDER BY` at the end; without it, the rows can come back in any order — like the windowed query in Section 6.1.

## 6.3 Where it runs in the query

Window functions run in `SELECT` — in the same logical order as in the picture in Section 3.5: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, then `SELECT`, and `ORDER BY` last.

If a query has a `GROUP BY`, the window function sees the **aggregated** rows, not the original table. When you need the individual rows, leave the `GROUP BY` out — most window-function queries have none. When you want to rank or compare the groups themselves, the `GROUP BY` is exactly right (Section 7.4).

## 6.4 Check your understanding

1. What are the three optional pieces of an `OVER` clause?
2. Which piece is mandatory for a ranking function?
3. If a query has a `GROUP BY`, what rows does a window function in that query's `SELECT` see?

<details>
<summary>Show answers</summary>

1. `PARTITION BY` (slice into strips), `ORDER BY` (order within each strip), and a frame (a sliding window inside the ordered strip).
2. `ORDER BY`. `PARTITION BY` is optional.
3. The aggregated rows produced by `GROUP BY`, not the original rows. That is useful for ranking the groups themselves, but not when you need the individual rows.

</details>

---

# Section 7 – Ranking Functions

## 7.1 Numbering rows in order

A ranking function gives every row a number in the order of the `ORDER BY` inside `OVER`. There are four of them, and they differ in one thing: what they do when two rows tie on the `ORDER BY` value. The six products have such a tie — four of them cost `34.99` — so the section introduces the functions one question at a time.

## 7.2 Demo: from ROW_NUMBER to RANK and DENSE_RANK

**Step 1 — number the rows.** `ROW_NUMBER` numbers the products from the most expensive down:

```sql
SELECT
    Name,
    Price,
    ROW_NUMBER() OVER (ORDER BY Price DESC) AS RN -- NEW
FROM Product
ORDER BY Price DESC;
```

Result:

| Name | Price | RN |
|---|---:|---:|
| Headlights - Weatherproof | 44.99 | 1 |
| Headlights - Dual-Beam | 34.99 | 2 |
| Sport-100 Helmet, Red | 34.99 | 3 |
| Sport-100 Helmet, Black | 34.99 | 4 |
| Sport-100 Helmet, Blue | 34.99 | 5 |
| Taillights - Battery-Powered | 13.99 | 6 |

Every row gets a different number, even the four products that cost the same. Is the red helmet really "third" and the blue one "fifth"? No — the order of tied rows is not defined, so `ROW_NUMBER` breaks the tie arbitrarily, and on your computer the four products can get the numbers 2 to 5 in a different order.

**Step 2 — what should a tie get?** There are two reasonable answers, and SQL Server has a function for each:

```sql
SELECT
    Name,
    Price,
    ROW_NUMBER() OVER (ORDER BY Price DESC) AS RN,
    RANK()       OVER (ORDER BY Price DESC) AS RK, -- NEW
    DENSE_RANK() OVER (ORDER BY Price DESC) AS DR  -- NEW
FROM Product
ORDER BY Price DESC;
```

Result:

| Name | Price | RN | RK | DR |
|---|---:|---:|---:|---:|
| Headlights - Weatherproof | 44.99 | 1 | 1 | 1 |
| Headlights - Dual-Beam | 34.99 | 2 | 2 | 2 |
| Sport-100 Helmet, Red | 34.99 | 3 | 2 | 2 |
| Sport-100 Helmet, Black | 34.99 | 4 | 2 | 2 |
| Sport-100 Helmet, Blue | 34.99 | 5 | 2 | 2 |
| Taillights - Battery-Powered | 13.99 | 6 | 6 | 3 |

`RANK` and `DENSE_RANK` both give the four tied products the same rank, `2`. They differ in the row after the tie, `13.99`:

- `RANK` continues with `6`: five rows were ahead of it, as in a race where four runners share second place and the next one is sixth.
- `DENSE_RANK` continues with `3`: two distinct prices were ahead of it. The ranks have no gaps.

Neither depends on the order of the tied rows, so both give the same result on every computer.

**Step 3 — split the rows into buckets.** `NTILE(n)` answers a different question: it divides the ordered rows into `n` groups of (nearly) equal size — quartiles, deciles, "the most expensive third".

```sql
SELECT
    Name,
    Price,
    NTILE(3) OVER (ORDER BY Price DESC) AS Third -- NEW
FROM Product
ORDER BY Price DESC;
```

Result:

| Name | Price | Third |
|---|---:|---:|
| Headlights - Weatherproof | 44.99 | 1 |
| Headlights - Dual-Beam | 34.99 | 1 |
| Sport-100 Helmet, Red | 34.99 | 2 |
| Sport-100 Helmet, Black | 34.99 | 2 |
| Sport-100 Helmet, Blue | 34.99 | 3 |
| Taillights - Battery-Powered | 13.99 | 3 |

Six rows, three buckets of two. Like `ROW_NUMBER`, `NTILE` splits tied rows between buckets arbitrarily: which of the `34.99` products lands in bucket 1, 2 or 3 can differ on your computer.

In short:

```
ROW_NUMBER()    unique number per row; ties broken arbitrarily   (1, 2, 3, 4)
RANK()          ties share a rank; then a gap                    (1, 2, 2, 4)
DENSE_RANK()    ties share a rank; no gap                        (1, 2, 2, 3)
NTILE(n)        n buckets of (nearly) equal size
```

## 7.3 Restarting per partition

```sql
SELECT
    Name,
    Subcategory,
    Price,
    RANK() OVER (PARTITION BY Subcategory -- NEW: restart per subcategory
                 ORDER BY Price DESC) AS RankInSubcategory
FROM Product
ORDER BY Subcategory, RankInSubcategory;
```

Result:

| Name | Subcategory | Price | RankInSubcategory |
|---|---|---:|---:|
| Sport-100 Helmet, Red | Helmets | 34.99 | 1 |
| Sport-100 Helmet, Black | Helmets | 34.99 | 1 |
| Sport-100 Helmet, Blue | Helmets | 34.99 | 1 |
| Headlights - Weatherproof | Lights | 44.99 | 1 |
| Headlights - Dual-Beam | Lights | 34.99 | 2 |
| Taillights - Battery-Powered | Lights | 13.99 | 3 |

Adding `PARTITION BY Subcategory` makes the ranking restart at `1` for every subcategory — "the most expensive helmet", "the most expensive light", all in one query. The three helmets cost the same, so all three share rank `1`. The same pattern applies to `ROW_NUMBER`, `DENSE_RANK`, and `NTILE`.

## 7.4 Ranking the result of a GROUP BY

Back to the sales from Part A: which city earns the most in each country? The query needs one row per city, so it uses `GROUP BY`, and then ranks those city rows within each country:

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

This works because of the order in Section 6.3: `GROUP BY` runs first and produces one row per city; the window function then runs over those 4 rows. That is why its `ORDER BY` can use `SUM(Amount)` — the same aggregate as in the `SELECT` list.

Here the window function seeing the grouped rows is exactly what we want: we rank the groups themselves. The rule is the same as always — a window function sees the rows that exist when `SELECT` runs.

## 7.5 When to use each

| Function | Use for |
|---|---|
| `ROW_NUMBER` | Pagination, de-duplication ("give me the first one") |
| `RANK` | Classical leaderboards |
| `DENSE_RANK` | Grouped-by-value listings ("top 5 distinct prices") |
| `NTILE(n)` | Percentiles, deciles, cohort analysis |

## 7.6 Check your understanding

1. What does `RANK` do differently from `ROW_NUMBER`?
2. What does `DENSE_RANK` do differently from `RANK`?
3. You want the top 3 rows per partition, and you don't want ties to give you more or fewer than 3. Which function do you use?
4. In Section 7.4, why can the `ORDER BY` inside `OVER` use `SUM(Amount)`?
5. `NTILE(3)` splits six products into three buckets of two. What happens with seven rows?

<details>
<summary>Show answers</summary>

1. `ROW_NUMBER` gives every row a unique number, breaking ties arbitrarily. `RANK` gives tied rows the same number and then skips the following numbers (`1, 2, 2, 4`).
2. `DENSE_RANK` also shares a rank across ties, but does not skip — the next distinct value gets the next integer (`1, 2, 2, 3`).
3. `ROW_NUMBER`, filtered to `<= 3` in an outer query — it guarantees exactly 3 rows per partition regardless of ties. `RANK` could return more or fewer than 3 if there's a tie at the boundary.
4. The query has a `GROUP BY`, which runs before the window function. When the window function runs, each row is a group, so it can be ordered by that group's aggregate.
5. Seven rows cannot be split evenly, so the buckets differ by one row: `3`, `2`, `2`. The larger buckets come first.

</details>

---

# Section 8 – Aggregate Window Functions and Running Totals

## 8.1 Aggregates with OVER

The aggregate functions you already know — `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` — become window functions with `OVER`. Without `ORDER BY` inside `OVER`, the aggregate is computed across the whole partition, and every row of the partition sees the same value: the subcategory total in Section 6.1 is one example.

## 8.2 Demo: a grand total on every row

```sql
SELECT
    Name,
    Price,
    SUM(Price) OVER () AS TotalOfAllPrices
FROM Product
ORDER BY Name;
```

Result:

| Name | Price | TotalOfAllPrices |
|---|---:|---:|
| Headlights - Dual-Beam | 34.99 | 198.94 |
| Headlights - Weatherproof | 44.99 | 198.94 |
| Sport-100 Helmet, Black | 34.99 | 198.94 |
| Sport-100 Helmet, Blue | 34.99 | 198.94 |
| Sport-100 Helmet, Red | 34.99 | 198.94 |
| Taillights - Battery-Powered | 13.99 | 198.94 |

An empty `OVER ()` means no partition and no order — the window is the entire result set, so the same total appears on every row.

## 8.3 Demo: running total per year

**Predict first.** The query below adds `ORDER BY SaleDate` inside `OVER`. Before you run it, decide: which rows will each row's sum include? Write down your guess for the first three rows, then run the query and compare.

```sql
SELECT
    SaleDate,
    City,
    Amount,
    SUM(Amount) OVER
    (
        PARTITION BY YEAR(SaleDate)
        ORDER BY SaleDate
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

The running total climbs as the rows go by in date order. The last sale of 2024 shows `600` — the 2024 revenue from Section 4.2. On 2025-01-12 the total starts again from the first sale, because the partition is `YEAR(SaleDate)`, and a new year is a new partition. One query, no loop.

With `ORDER BY` inside `OVER`, the same aggregate has a second shape:

```
SUM(col) OVER (PARTITION BY x)              -- the same value on every row of the partition
SUM(col) OVER (PARTITION BY x ORDER BY y)   -- a running total, restarting in every partition
```

Without a window function, the same running total needs a correlated subquery whose two conditions do by hand what `PARTITION BY` and `ORDER BY` say directly:

```sql
SELECT
    s.SaleDate,
    s.City,
    s.Amount,
    (SELECT SUM(s2.Amount)
     FROM Sale s2
     WHERE YEAR(s2.SaleDate) = YEAR(s.SaleDate) -- the partition
       AND s2.SaleDate <= s.SaleDate            -- "up to this row"
    ) AS RunningTotalThisYear
FROM Sale s
ORDER BY s.SaleDate;
```

It returns the same 7 rows. This is the kind of query the introduction mentions: before window functions, running totals were written like this.

## 8.4 Why ORDER BY inside OVER produces a running total

The default frame when `ORDER BY` is present is:

```
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

— "aggregate every row from the start of the partition up to and including this one." That is the running-total definition. Section 10 covers frames directly, including what `RANGE` does when rows tie on the `ORDER BY` value; for now, this explains why "aggregate + `ORDER BY`" behaves the way it does.

## 8.5 Check your understanding

1. What is the difference between `SUM(col) OVER ()` and `SUM(col) OVER (ORDER BY x)`?
2. What does `PARTITION BY YEAR(date) ORDER BY date` give you inside an aggregate window?
3. Why is a running total called "running"?

<details>
<summary>Show answers</summary>

1. Without `ORDER BY`, the aggregate is computed across the whole window — every row sees the same value. With `ORDER BY`, it's computed from the start of the partition up to and including each row — a running total.
2. A running total per calendar year, resetting every January 1st; each row shows the year-to-date total as of its own date.
3. The value grows monotonically as you move down the ordered rows — each row is a snapshot of the total "so far", the same shape as adding numbers on a calculator without pressing equals.

</details>

---

# Section 9 – Analytical Functions: LAG, LEAD, FIRST_VALUE, LAST_VALUE

## 9.1 The four functions

```
FIRST_VALUE(col)   value of col in the FIRST row of the window
LAST_VALUE(col)    value of col in the LAST row of the window    *
LAG(col, n)        value of col from n rows BEFORE the current row
LEAD(col, n)       value of col from n rows AFTER the current row

ORDER BY       mandatory — "first"/"last"/"previous"/"next" need an order
PARTITION BY   optional — restarts per partition

* LAST_VALUE has a default-frame trap. See 9.4.
```

`LAG` and `LEAD` are the two you will reach for most often: `LAG(col, 1)` is the value of `col` in the previous row; `LEAD(col, 1)` is the value in the next row.

## 9.2 Demo: LAG — compare with the previous sale

How did each city's sale change from its previous one?

```sql
SELECT
    City,
    SaleDate,
    Amount,
    LAG(Amount, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS PrevAmount,
    Amount
      - LAG(Amount, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS Change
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

`PrevAmount` is the amount of the city's previous sale. The first sale of every city has `NULL`, because nothing precedes it in its partition — that's `LAG`'s default at the edge of a partition. `Change` is the difference: Berlin doubled, Split fell by `200`. "Compare each row to the one before it" is one of the most common analytical patterns in real code.

The sales of each city have different dates, so "the previous sale" is well defined. On real data, where several rows can share a date, add a unique column to the `ORDER BY` — as the running total in Section 11.1 does with `IDInvoice` and `IDInvoiceItem`. Otherwise the server picks the previous row arbitrarily.

## 9.3 LEAD: the mirror

```sql
SELECT
    City,
    SaleDate,
    LEAD(SaleDate, 1) OVER (PARTITION BY City ORDER BY SaleDate) AS NextSaleDate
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

Same idea, mirrored: the last sale of every city has `NextSaleDate = NULL`, since nothing follows it. Common use: "when does the next event happen after this one" — timestamps, schedules, version history.

## 9.4 FIRST_VALUE and the LAST_VALUE trap

```sql
SELECT
    Name,
    Price,
    FIRST_VALUE(Name) OVER (ORDER BY Price, Name) AS CheapestProduct
FROM Product
ORDER BY Price, Name;
```

`Name` in `ORDER BY` breaks the tie between the four `34.99` products, so the order of the rows is unique.

Result:

| Name | Price | CheapestProduct |
|---|---:|---|
| Taillights - Battery-Powered | 13.99 | Taillights - Battery-Powered |
| Headlights - Dual-Beam | 34.99 | Taillights - Battery-Powered |
| Sport-100 Helmet, Black | 34.99 | Taillights - Battery-Powered |
| Sport-100 Helmet, Blue | 34.99 | Taillights - Battery-Powered |
| Sport-100 Helmet, Red | 34.99 | Taillights - Battery-Powered |
| Headlights - Weatherproof | 44.99 | Taillights - Battery-Powered |

Every row shows the name of the cheapest product — the first row of the ordered window. `LAST_VALUE` looks symmetric, but is not, with default settings:

```sql
SELECT
    Name,
    Price,
    LAST_VALUE(Name) OVER (ORDER BY Price, Name) AS LastValueDefault
FROM Product
ORDER BY Price, Name;
```

Result:

| Name | Price | LastValueDefault |
|---|---:|---|
| Taillights - Battery-Powered | 13.99 | Taillights - Battery-Powered |
| Headlights - Dual-Beam | 34.99 | Headlights - Dual-Beam |
| Sport-100 Helmet, Black | 34.99 | Sport-100 Helmet, Black |
| Sport-100 Helmet, Blue | 34.99 | Sport-100 Helmet, Blue |
| Sport-100 Helmet, Red | 34.99 | Sport-100 Helmet, Red |
| Headlights - Weatherproof | 44.99 | Headlights - Weatherproof |

`LastValueDefault` is not the most expensive product. It is the row's own `Name`, on every row. The default frame when `ORDER BY` is present is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (Section 8.4): the window ends at the current row, so "the last row of the window" is the current row.

The fix is an explicit frame covering the whole partition:

```sql
SELECT
    Name,
    Price,
    LAST_VALUE(Name) OVER
    (
        ORDER BY Price, Name
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING -- NEW: the whole partition
    ) AS MostExpensiveProduct
FROM Product
ORDER BY Price, Name;
```

Result:

| Name | Price | MostExpensiveProduct |
|---|---:|---|
| Taillights - Battery-Powered | 13.99 | Headlights - Weatherproof |
| Headlights - Dual-Beam | 34.99 | Headlights - Weatherproof |
| Sport-100 Helmet, Black | 34.99 | Headlights - Weatherproof |
| Sport-100 Helmet, Blue | 34.99 | Headlights - Weatherproof |
| Sport-100 Helmet, Red | 34.99 | Headlights - Weatherproof |
| Headlights - Weatherproof | 44.99 | Headlights - Weatherproof |

Now the window covers the whole partition, and every row shows the most expensive product.

> [!IMPORTANT]
> Whenever you use `LAST_VALUE`, add the explicit `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` frame. Always.

## 9.5 Check your understanding

1. What does `LAG(col, 1)` return in the first row of a partition?
2. Give one real-world use for `LEAD`.
3. Why does `LAST_VALUE` need an explicit frame to behave as its name suggests?

<details>
<summary>Show answers</summary>

1. `NULL` — there is no previous row to reach back to. A third argument overrides this: `LAG(col, 1, 0)` returns `0` instead of `NULL` at the edge.
2. "When does the next event happen after this one" — time until the next login, order, or state change; also gap detection, by filtering on an abnormally large difference between a row and its `LEAD`.
3. The default frame with `ORDER BY` is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, so "the last value in the window" is "the last value seen so far" — the current row. The fix is `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

</details>

---

# Section 10 – Frames

## 10.1 The third piece of OVER

A frame is a sliding window inside the ordered partition. Aggregate functions and `FIRST_VALUE`/`LAST_VALUE` can use one; ranking functions and `LAG`/`LEAD` cannot (the table in Section 6.2).

```
ROWS  BETWEEN <start> AND <end>       -- row-count based
RANGE BETWEEN <start> AND <end>       -- value based on the ORDER BY column

Endpoints:
    UNBOUNDED PRECEDING     from the start of the partition
    N PRECEDING             N rows before the current one     (ROWS only)
    CURRENT ROW             this row
    N FOLLOWING             N rows after the current one      (ROWS only)
    UNBOUNDED FOLLOWING     to the end of the partition
```

`ROWS` counts physical rows — predictable. `RANGE` uses the values in the `ORDER BY` column, so rows that tie on that value are all included together, which can surprise you. In SQL Server, `RANGE` accepts only `UNBOUNDED` and `CURRENT ROW` as endpoints; `RANGE BETWEEN 1 PRECEDING AND CURRENT ROW` is an error. Rule of thumb: use `ROWS` unless you specifically need value-based semantics.

## 10.2 Four idioms worth memorizing

```
"The whole partition":
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING

"Moving window of size N+1 ending on this row":
    ROWS BETWEEN N PRECEDING AND CURRENT ROW

"Everything from here forward":
    ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING

"Everything up to but not including this row":
    ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
```

Together these four cover most of what you'll write in real code.

The picture shows them for one current row — `Sport-100 Helmet, Blue` — in the six products ordered by price. The last column is the default frame with `ORDER BY` (Section 8.4): `RANGE` takes every row that ties with the current row on price. Section 10.4 shows what that does to a sum.

![Six products ordered by price; the current row is Sport-100 Helmet, Blue. Running total: rows 1 to 4. Whole partition: rows 1 to 6. Moving window of three rows: rows 2 to 4. From here forward: rows 4 to 6. Everything before: rows 1 to 3. The default RANGE frame: rows 1 to 5, because rows 2 to 5 tie on the price 34.99](../images/lab11/window-frames.svg)

## 10.3 Demo: a moving window of three sales

```sql
SELECT
    SaleDate,
    City,
    Amount,
    SUM(Amount) OVER
    (
        ORDER BY SaleDate
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW -- NEW: the current sale and the two before it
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

The first row's window has just 1 row (nothing precedes it), the second row's window 2 rows, and from the third row onward always 3: on 2025-04-05 the sum is `300 + 200 + 400 = 900`. With `AVG` instead of `SUM`, the same frame gives a moving average — the standard way to smooth a time series.

## 10.4 The default frame, revisited

When `ORDER BY` is present inside `OVER` with no explicit frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (Section 8.4). Without ties, `RANGE` and `ROWS` give the same result. With ties, they don't:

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
| Taillights - Battery-Powered | 13.99 | 13.99 | 13.99 |
| Headlights - Dual-Beam | 34.99 | 153.95 | 48.98 |
| Sport-100 Helmet, Red | 34.99 | 153.95 | 83.97 |
| Sport-100 Helmet, Black | 34.99 | 153.95 | 118.96 |
| Sport-100 Helmet, Blue | 34.99 | 153.95 | 153.95 |
| Headlights - Weatherproof | 44.99 | 198.94 | 198.94 |

The four `34.99` products tie on `Price`. `RANGE` treats them as one "current row": each of them includes all four, so all four get `153.95` — it is not a running total any more. `ROWS` adds one row at a time. The order of the tied rows is not defined, so `RowsTotal` can assign `48.98`, `83.97` and `118.96` to different helmets on your computer.

That is why Section 9.4 orders by `Price, Name`: with a unique order there are no ties, and `RANGE` behaves like `ROWS`. The safe habit is the same as for `LAST_VALUE` — write the frame explicitly.

## 10.5 Check your understanding

1. What is the difference between `ROWS` and `RANGE`?
2. Write the frame that means "the whole partition".
3. How do you turn a running average into a fixed-size moving average over the current row plus the previous four?

<details>
<summary>Show answers</summary>

1. `ROWS` counts physical rows — `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` is exactly 3 rows. `RANGE` uses the `ORDER BY` column's values, so tied rows are all included together, which can surprise you.
2. `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
3. Specify the frame explicitly: `AVG(col) OVER (ORDER BY x ROWS BETWEEN 4 PRECEDING AND CURRENT ROW)` — a moving 5-item average (the current row plus 4 preceding).

</details>

---

# Section 11 – On the Real Data, Common Mistakes and Final Review

## 11.1 On the real data

Two queries from Part B on `AdventureWorksENG`. Nothing in them is new; only the `FROM` is longer.

Which city earns the most in each country (Section 7.4):

```sql
USE AdventureWorksENG;
GO

SELECT
    s.Name AS Country,
    c.Name AS City,
    SUM(ii.TotalPrice) AS Revenue,
    RANK() OVER (PARTITION BY s.Name
                 ORDER BY SUM(ii.TotalPrice) DESC) AS RankInCountry
FROM InvoiceItem ii
JOIN Invoice i ON i.IDInvoice = ii.InvoiceID
JOIN Customer cu ON cu.IDCustomer = i.CustomerID
JOIN City c ON c.IDCity = cu.CityID
JOIN State s ON s.IDState = c.StateID
GROUP BY s.Name, c.Name
ORDER BY Country, RankInCountry;
```

Result (Croatia and the first row of Germany, out of 13 rows):

| Country | City | Revenue | RankInCountry |
|---|---|---:|---:|
| Croatia | Split | 11539959.82 | 1 |
| Croatia | Zagreb | 9310550.36 | 2 |
| Croatia | Rijeka | 8808797.44 | 3 |
| Croatia | Osijek | 8033930.58 | 4 |
| Croatia | Pula | 7959271.67 | 5 |
| Germany | Frankfurt | 8557701.41 | 1 |
| ... | ... | ... | ... |

A running total per year over all 121317 invoice items (Section 8.3):

```sql
SELECT
    i.InvoiceDate,
    i.IDInvoice,
    ii.IDInvoiceItem,
    ii.TotalPrice,
    SUM(ii.TotalPrice) OVER
    (
        PARTITION BY YEAR(i.InvoiceDate)
        ORDER BY i.InvoiceDate, i.IDInvoice, ii.IDInvoiceItem
    ) AS RunningTotalThisYear
FROM InvoiceItem ii
JOIN Invoice i ON i.IDInvoice = ii.InvoiceID
ORDER BY i.InvoiceDate, i.IDInvoice, ii.IDInvoiceItem;
```

Many items share the same date, so `IDInvoice` and `IDInvoiceItem` are added to `ORDER BY` to make the order unique. Without them, the default `RANGE` frame would give every item of the same day the same total (Section 10.4).

Result (the last rows of 2001 and the first rows of 2002):

| InvoiceDate | IDInvoice | IDInvoiceItem | TotalPrice | RunningTotalThisYear |
|---|---:|---:|---:|---:|
| 2001-12-31 | 45035 | 5149 | 3578.27 | 11327531.59 |
| 2001-12-31 | 45036 | 5150 | 3578.27 | 11331109.86 |
| 2001-12-31 | 45037 | 5151 | 699.10 | 11331808.96 |
| 2002-01-01 | 45038 | 5152 | 11.40 | 11.40 |
| 2002-01-01 | 45038 | 5153 | 115.36 | 126.76 |
| 2002-01-01 | 45038 | 5154 | 1429.41 | 1556.17 |

When you are done with the lab, remove the practice database. `DROP DATABASE` deletes the database with all its tables and data; skip this step if you want to keep `Lab11` for practice:

```sql
USE master;
GO

DROP DATABASE Lab11;
```

## 11.2 Common mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Treating a `ROLLUP` `NULL` as always meaning "no data" | It can also mean "this column was rolled away" | Use `GROUPING(col)` to tell the two apart |
| Sorting a labeled report by the label columns | `Total` and `Grand total` are sorted as text, between the other values | `ORDER BY GROUPING(col), col` for each grouping column |
| Reaching for `CUBE` by default | Grows as `2^n`; most reports only need a hierarchy | Start with `ROLLUP`; escalate only if you need sideways combinations |
| Assuming `GROUPING SETS` always needs `ROLLUP` or `CUBE` first | `GROUPING SETS` is the general form, not an extension | List exactly the levels you want directly |
| Getting `ROLLUP` column order backwards | The order determines which column "rolls up" first | List the columns from the top of the hierarchy down: the most detailed column goes last, on the right |
| Filtering rows after grouping instead of before | Subtotals then include rows you didn't mean to report on | Filter first, then apply `ROLLUP`/`CUBE`/`GROUPING SETS` |
| Using `LAST_VALUE` without an explicit frame | Default frame ends at the current row — you get the row itself, not the true last value | Always add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| Forgetting `ORDER BY` on a ranking or analytical function | The function has nothing to rank or reach relative to — syntax error or meaningless result | Treat `ORDER BY` as mandatory for ranking and analytical functions |
| Mixing a `GROUP BY` into a window-function query without meaning to | The window function sees aggregated rows, not the originals | Drop the `GROUP BY` unless you want to rank or compare the groups themselves (Section 7.4) |
| Expecting `RANK` to give exactly `N` rows per partition when filtering top-`N` | Ties can produce more or fewer than `N` | Use `ROW_NUMBER` when you need exactly `N`, `RANK`/`DENSE_RANK` when ties should matter |
| Assuming `RANGE` and `ROWS` always behave the same | They agree only when there are no ties on the `ORDER BY` column | Default to `ROWS` unless you have a specific reason for value-based framing |

## 11.3 Final questions

1. What does a window function do that `GROUP BY` — including `ROLLUP`, `CUBE`, and `GROUPING SETS` — cannot?
2. You need (a) a revenue report with a subtotal per country and a grand total, and (b) a list of every product with its subcategory's total price on the same row. Which tool do you use for each?
3. Why can't a plain `WHERE City IS NOT NULL` filter out a `ROLLUP` subtotal row?
4. What is the practical rule of thumb for choosing between `ROLLUP`, `CUBE`, and `GROUPING SETS`?
5. Name the three families of window functions.

<details>
<summary>Show answers</summary>

1. It aggregates across a set of rows without collapsing those rows — every input row survives, with an extra column summarizing its neighborhood. `GROUP BY` and its extensions always turn each group into one output row.
2. (a) `GROUP BY ROLLUP` (or `GROUPING SETS`) — the report needs one row per country plus a grand total, so collapsing is exactly right. (b) A window function, `SUM(...) OVER (PARTITION BY Subcategory)` — every product must stay in the result.
3. The subtotal row's `City` is `NULL` because the column was rolled away, not because of the data. `WHERE` runs before `GROUP BY`, so it cannot see or remove a row that `GROUP BY ROLLUP` creates afterward. It would only remove sales whose city really is `NULL`.
4. `ROLLUP` for subtotals up a real hierarchy (most reports); `CUBE` only when you genuinely need every combination; `GROUPING SETS` when you want an exact, explicit list that neither of the other two can produce alone.
5. Ranking, aggregate, analytical.

</details>

---

# Key takeaways

- **`ROLLUP(a, b, c)` walks up the hierarchy.** Four grouping levels for three columns.
- **`NULL` in a grouped result has two meanings.** Use `GROUPING(col)` to tell "rolled away" apart from "really `NULL`", `CASE WHEN GROUPING(col) = 1 THEN 'Total' ...` to label the totals, and `ORDER BY GROUPING(col), col` to put them under their rows.
- **`CUBE(a, b, c)` explores every combination.** `2^n` levels — reach for it only when you need them all.
- **`GROUPING SETS` is the underlying primitive.** Every `ROLLUP` and `CUBE` can be rewritten as one; use it directly when you want exact control.
- **`GROUP BY ()` is the grand-total idiom.** Identical to a bare aggregate except on an empty table.
- **Window functions aggregate without collapsing.** Every input row survives; each gets one extra column summarizing its neighborhood. Before writing a query, ask: every source row, or one row per group?
- **The shape is always `func(...) OVER (PARTITION BY ... ORDER BY ... frame)`.** Three optional pieces, each with a specific job.
- **Three families.** Ranking (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`), aggregate (`SUM`/`AVG`/`COUNT`/`MIN`/`MAX` with `OVER`), analytical (`FIRST_VALUE`, `LAST_VALUE`, `LAG`, `LEAD`).
- **Aggregate + `ORDER BY` inside `OVER` = a running total**, reset at each partition boundary — as long as the order has no ties.
- **`LAG`/`LEAD` reach back and forward** — the two most-used analytical functions in real code.
- **`LAST_VALUE` needs an explicit frame.** Always write `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

Back to the opening questions: a report with subtotals and a grand total is what `ROLLUP`, `CUBE`, and `GROUPING SETS` produce — natively, in one query, with no `UNION` in sight. A row that must keep its detail **and** see an aggregate is what a window function produces: `GROUP BY Subcategory` loses every row but the aggregate, while `SUM(...) OVER (PARTITION BY Subcategory)` keeps every row and adds it.

**Looking ahead:** Between advanced grouping and window functions, you now have the two tools that cover almost every analytical query written outside specialized BI tools.

---

## Additional practice

Exercises for this lab are in [Advanced Grouping and Window Function Exercises](../exercises/lab11-grouping-and-window-functions.md). They use `AdventureWorksENG`. Exercises 1–8 practise Part A (see [Practice before Part B](#practice-before-part-b)); [Exercises 9–23](../exercises/lab11-grouping-and-window-functions.md#part-b--ranking-functions) practise Part B, including the median (Exercise 22), which this lab does not cover.

---

# Additional Reading

The following topics extend the lab. They are not required for the exercises.

## A. GROUPING_ID()

`GROUPING(col)` reports whether one column was rolled away. `GROUPING_ID(col1, col2, ...)` packs the same information for *several* columns into a single integer bitmask — useful for filtering a multi-column `ROLLUP`/`CUBE` result down to one specific grouping level (e.g. "only the rows where exactly columns 1 and 3 were rolled away") without writing a `GROUPING()` call per column.

## B. Statistical Window Functions

`PERCENT_RANK()` and `CUME_DIST()` compute a row's relative standing in its partition (for example, "this product is more expensive than 80 % of the others") — useful once `NTILE` stops being precise enough. `PERCENTILE_CONT()` and `PERCENTILE_DISC()` return the value at a given percentile; `PERCENTILE_CONT(0.5)` is the median, which SQL Server has no separate function for. Exercise 22 uses it.
