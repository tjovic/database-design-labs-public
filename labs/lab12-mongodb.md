# Lab 12 – MongoDB and Document Databases

**Database:** `AdventureWorksENG` in **MongoDB** — a small excerpt of the same data (`State`, `City`, `Customer`), stored as documents

Every lab so far has used one kind of database: relational. Data lives in tables with a fixed schema, rows are connected through foreign keys, and SQL Server guards integrity — a wrong column name, a wrong data type or a missing parent row is rejected immediately.

This lab looks at a different design. A **document database** stores each record as a self-describing document, does not require a schema, and leaves many of those checks to the application. You will work with **MongoDB**, the most widely used document database, and you will use the data you already know: the states, cities and customers of `AdventureWorksENG`.

- **Part A – From relational to document.** Why NoSQL databases exist, how BASE differs from ACID, and how tables, rows and foreign keys map to collections, documents and references.
- **Part B – CRUD in MongoDB.** Insert, read, update and delete documents — and see what happens when no schema checks your work.
- **Part C – Joining collections.** `$lookup`, `$unwind`, `$project`, and `$merge`: the MongoDB counterparts of `JOIN` and `SELECT ... INTO`.

> [!IMPORTANT]
> **Core idea:** A relational database checks the data against a schema; a document database accepts any document and leaves the structure to the application. Relationships still exist — as embedded documents or as references — but MongoDB does not enforce them. `$lookup` joins collections when you ask it to; nothing keeps the references consistent.

---

## Learning objectives

After completing this lab, you should be able to:

- explain the 3V (volume, velocity, variety) and why they push systems toward NoSQL databases;
- name the four families of NoSQL databases, give an example of each, and say which kind of question each answers best;
- explain vertical and horizontal scaling, and the difference between replication and sharding;
- compare ACID and BASE, and decide when a relational or a document database is the better fit;
- map relational terms (database, table, row, column, primary key) to MongoDB terms (database, collection, document, field, `_id`);
- choose between an embedded document and a reference for a relationship;
- connect to MongoDB from VS Code and run commands in a playground;
- reach a collection whose name contains characters such as `-` with `db.getCollection()`;
- insert documents with `insertOne` and `insertMany`, and explain why MongoDB accepts documents with different fields;
- read documents with `find` and `findOne`, using filters, comparison and logical operators, and projections;
- explain why a wrong field name, letter case or data type returns no documents instead of an error;
- update documents with `updateOne` / `updateMany`, add or change fields with `$set`, remove them with `$unset`, and read `matchedCount` and `modifiedCount`;
- delete documents with `deleteOne` / `deleteMany`, and drop a collection and a database;
- join two collections with `$lookup`, and explain the shape of its result;
- flatten the result with `$unwind`, and keep unmatched documents with `preserveNullAndEmptyArrays`;
- save an aggregation result into a collection with `$merge`, and explain why rerunning it does not remove old documents.

---

## Before you start

This lab does not use SQL Server or SSMS. You need:

- a MongoDB server — a free **MongoDB Atlas** cluster in the cloud (recommended), or MongoDB Community Server installed on your own computer;
- **Visual Studio Code** with the **MongoDB for VS Code** extension.

### Step 1 – Create a free Atlas cluster

1. Register at [mongodb.com/free-cloud-database](https://www.mongodb.com/free-cloud-database).
2. Create a **free** cluster (the free tier is enough for this lab).
3. Atlas opens the **Connect** dialog. It adds your current IP address to the access list and creates a **database user** for you. Copy the username and the password and save them — the password is shown only once, and you will need it in Step 3.

> [!WARNING]
> Atlas accepts connections only from IP addresses on its access list (**Network Access** in the left menu). Your address changes when you connect from another network — for example, at home and in the classroom. If VS Code reports *Unable to connect* with an SSL error and a hint about the Network Access List, add your current address there with **Add IP Address** → **Add Current IP Address**, wait until its status is **Active**, and connect again. For a practice cluster, **Allow Access from Anywhere** (`0.0.0.0/0`) avoids the problem; the password still protects the cluster.

> [!NOTE]
> Using a local MongoDB Community Server instead? Skip Step 1. Your connection string in Step 3 is `mongodb://localhost:27017`.

### Step 2 – Install the VS Code extension

In VS Code, open **Extensions**, search for **MongoDB for VS Code**, and install it. A leaf icon appears in the left sidebar.

### Step 3 – Connect

1. In the **Connect** dialog, click **Choose a connection method** and choose **MongoDB for VS Code**. (Later, open the same dialog with **Connect** on your cluster.) Copy the connection string. It looks like this:

   ```text
   mongodb+srv://<username>:<db_password>@cluster0.xxxxx.mongodb.net/
   ```

2. In VS Code, click the leaf icon, then **Add Connection**.
3. Paste the connection string, replace `<db_password>` with your password, and click **Connect**.

### Step 4 – Open a playground

A **playground** is a file with the `.mongodb.js` extension in which you write and run MongoDB commands — the counterpart of a query window in SSMS. Click **+** next to your connection (or **Create New Playground**), delete the sample code, and you are ready.

Two rules for running the examples:

- **Run one block at a time.** Select the lines of a block and choose **Run Selected Lines From Playground** (right-click menu). The **Run** button (▶) runs the whole file.
- **The result panel shows the result of the last statement.** Every example in this lab ends with the statement whose result you should look at.

Every block starts with `use('AdventureWorksENG');`, so you can select and run each block on its own.

> [!NOTE]
> The values in your `_id` fields will be different from the ones in this lab — MongoDB generates them.

---

# 🟦 Part A – From Relational to Document

# Section 1 – Why NoSQL?

## 1.1 The 3V

A relational database is built for **structured** data with a known shape: every invoice has a date, a customer and items, and the schema says so in advance. Many modern applications produce data that does not fit this picture. Three properties, often called the **3V**, describe it:

| V | Meaning | Example |
|---|---|---|
| **Volume** | Very large amounts of data | Billions of click events from a web shop |
| **Velocity** | Data is created and must be processed very quickly | Sensor readings arriving every second |
| **Variety** | Data is incomplete, unstructured or semi-structured; its shape differs from record to record | Product descriptions where a bicycle, a jersey and a bottle each have different attributes |

Variety is the property that matters most for this lab. If every record can have a different shape, a fixed schema becomes an obstacle: every new attribute means an `ALTER TABLE` and a migration script.

**NoSQL** ("not only SQL") is the common name for databases that store data in a non-tabular way, so they can handle the 3V more easily.

## 1.2 Four families of NoSQL databases

| Family | How data is stored | The question it answers best | Examples |
|---|---|---|---|
| **Key-value** | A key and a value; the database knows nothing about the value | "Give me the value for this key — fast." | Redis, Amazon DynamoDB, Riak |
| **Document** | Documents (JSON-like) with named fields and typed values | "Give me this record with everything that belongs to it." | MongoDB |
| **Graph** | Nodes and the relationships between them | "How is this connected to that?" | Neo4j, Amazon Neptune |
| **Column-oriented** | The values of one column stored together, or rows whose columns differ from row to row | "Summarize one column over millions of rows." / "Store huge amounts of data across many servers." | Apache Cassandra, Apache HBase, ClickHouse |

![Four families of NoSQL databases: key-value, document, graph and column-oriented, each shown with AdventureWorksENG data and the question it answers best](../images/lab12/nosql-families.svg)

The document family is the most widely used, because a document can hold data of almost any shape — the rest of this lab is about it. Sections 1.3–1.5 show the other three families, and Section 1.6 shows how they work together, with data you know from `AdventureWorksENG`. Their code is for reading only; this course does not install these databases.

## 1.3 Key-value databases

A key-value database is the simplest kind: a huge dictionary. Each **key** is unique and points to one **value**. The database does not look inside the value — to the database it is just a sequence of bytes.

| Key | Value |
|---|---|
| `customer:70` | `{"FirstName": "John", "LastName": "Beaver"}` |
| `cart:70` | `["712", "870"]` |
| `session:9f3a` | `customer:70` |

The key carries the meaning, usually as `type:id`. Every operation goes through it — here in Redis, the best-known key-value database:

```text
SET session:9f3a "customer:70"      # store a value under a key
EXPIRE session:9f3a 1800            # delete it automatically after 30 minutes
GET cart:70                         # read a value by its key
DEL cart:70                         # delete it
```

Because a read never needs more than the key, it is extremely fast — many key-value databases keep the data in memory — and the data is easy to spread over many servers: the key decides which server holds it.

**Typical uses:** caches (the result of an expensive query, kept for a few minutes), user sessions and login tokens, shopping carts, application settings that are read constantly.

**The limit:** the database can only answer questions about keys. *"Which carts contain product 712?"* would mean reading every value and looking inside it. In SQL Server terms, a key-value store is a table with a primary key and one more column, queried only with `WHERE Key = ...` — always a clustered index seek ([Lab 6](lab06-indexes.md)), and nothing else.

## 1.4 Graph databases

A graph database stores **nodes** (things) and **relationships** (how they are connected). Both can have properties. Part of the `AdventureWorksENG` data as a graph — real purchases of two customers:

![Customers 70 and 3 and the products they bought as a graph; the path from John Beaver through the handlebars to Kim Abercrombie and the frame she bought is highlighted](../images/lab12/graph-purchases.svg)

Kim Abercrombie bought the same handlebars as John Beaver, and also a frame John did not buy — a path that already looks like a recommendation. In a relational database, a relationship is a foreign key, and following it costs a `JOIN` at query time. In a graph database, each node stores its relationships directly, so following one is a cheap step from node to node — no matter how large the rest of the graph is. The more steps a question needs, the bigger the difference.

**Typical uses:** social networks ("friends of friends"), recommendations ("customers who bought this also bought…"), fraud detection (suspicious chains of accounts and transactions), routes and navigation, organization charts and other hierarchies, networks of genes, proteins and diseases.

### A recommendation in SQL and in a graph

*"Which products did customers buy who bought the same products as customer 70 — and customer 70 did not buy yet?"*

In SQL Server, the question walks the relationship `Customer → Invoice → InvoiceItem → Product` three times — once to customer 70's products, once to the other customers who bought them, once to everything those customers bought:

```sql
SELECT TOP 5
    rec.Name AS RecommendedProduct,
    COUNT(*) AS Score
FROM Invoice AS i1
JOIN InvoiceItem AS ii1 ON ii1.InvoiceID = i1.IDInvoice
JOIN InvoiceItem AS ii2 ON ii2.ProductID = ii1.ProductID
JOIN Invoice AS i2 ON i2.IDInvoice = ii2.InvoiceID
JOIN Invoice AS i3 ON i3.CustomerID = i2.CustomerID
JOIN InvoiceItem AS ii3 ON ii3.InvoiceID = i3.IDInvoice
JOIN Product AS rec ON rec.IDProduct = ii3.ProductID
WHERE i1.CustomerID = 70
  AND i2.CustomerID <> 70
  AND ii3.ProductID NOT IN (
        SELECT ii.ProductID
        FROM Invoice AS i
        JOIN InvoiceItem AS ii ON ii.InvoiceID = i.IDInvoice
        WHERE i.CustomerID = 70)
GROUP BY rec.Name
ORDER BY Score DESC, rec.Name;
```

Result:

| RecommendedProduct | Score |
|---|---:|
| LL Road Frame - Black, 52 | 3954 |
| Road-550-W Yellow, 38 | 3321 |
| Road-250 Black, 44 | 3272 |
| Road-550-W Yellow, 48 | 3253 |
| Road-550-W Yellow, 40 | 3250 |

The first product is the frame Kim Abercrombie bought in the graph above. Seven table references in `FROM`, and the reader has to reconstruct the path from the `ON` conditions. In **Cypher**, the query language of Neo4j, the same question is written as the path itself, drawn with `()` for nodes and `-[]->` for relationships:

```cypher
MATCH (c:Customer {id: 70})-[:BOUGHT]->(:Product)<-[:BOUGHT]-(other:Customer)-[:BOUGHT]->(rec:Product)
WHERE NOT (c)-[:BOUGHT]->(rec)
RETURN rec.name AS RecommendedProduct, count(*) AS Score
ORDER BY Score DESC
LIMIT 5;
```

(Here the graph stores `BOUGHT` directly between a customer and a product; in the relational model, the same fact needs `Invoice` and `InvoiceItem`.)

### Paths of any length

Graph queries can also follow relationships **without knowing how many steps** there are. The usual demonstration uses a graph of actors and films, where `(:Person)-[:ACTED_IN]->(:Movie)`:

```cypher
// everything up to three steps away from Kevin Bacon
MATCH (bacon:Person {name: 'Kevin Bacon'})-[*1..3]-(other)
RETURN DISTINCT other;

// the shortest connection between two actors
MATCH p = shortestPath(
    (bacon:Person {name: 'Kevin Bacon'})-[*]-(halle:Person {name: 'Halle Berry'}))
RETURN p;
```

The second query finds a path of four steps:

![The shortest path between Kevin Bacon and Halle Berry: Kevin Bacon acted in Apollo 13, as did Tom Hanks, who acted in Cloud Atlas, as did Halle Berry](../images/lab12/graph-shortest-path.svg)

`[*1..3]` means "one to three relationships of any type", `[*]` "any number". In SQL, a fixed number of steps means a fixed number of `JOIN`s; an unknown number needs a recursive query, which this course does not cover — and which grows slower with every step, while a graph database simply keeps walking.

## 1.5 Column-oriented databases

"Column" names two different ideas in the NoSQL world. Both are worth knowing, because the name alone does not tell them apart.

### Column-oriented storage

SQL Server stores a table **row by row**: a data page holds complete rows ([Lab 5](lab05-physical-storage.md)). A **column store** keeps the values of **one column** together:

![The same four Customer rows stored row by row on a data page and column by column in segments; the CityID values are scattered in the row store and side by side in the column store](../images/lab12/row-vs-column-store.svg)

| | Row store | Column store |
|---|---|---|
| Read or change **one whole row** (an order, a customer) | Fast: the row is in one place | Slow: the row is spread over every column |
| **Summarize one column** over millions of rows (`SUM`, `AVG`, `COUNT`) | Reads every page, with all columns | Reads only that column |
| Compression | Limited: neighbouring values belong to different columns | Strong: neighbouring values are similar (`CityID` repeats a few values) |
| Fits | Transactions — the CRUD operations of Lab 7 | Analytics and data warehouses — the reports of Lab 11 over huge tables |

Column-oriented storage is a **storage layout**, not a NoSQL invention: ClickHouse, Vertica and Apache Druid are analytical databases built on it, and SQL Server offers it too, as *columnstore indexes* (not covered in this course).

### Wide-column databases

Apache Cassandra and Apache HBase are also called column databases, for a different reason. They store **rows identified by a key**, and every row can have **its own set of columns** — thousands of them, and different from row to row. Rows are spread over many servers by their key, so these databases scale to enormous amounts of data and very high write rates. Large web services use Cassandra for data such as messages and activity streams; HBase is part of the Hadoop ecosystem for big-data processing.

| | Column-oriented storage | Wide-column database |
|---|---|---|
| "Column" means | Values of one column are stored together | Each row has its own, flexible set of columns |
| Strength | Fast summaries over few columns of many rows | Huge data volumes and write rates across many servers |
| Examples | ClickHouse, Vertica, Apache Druid, SQL Server columnstore indexes | Apache Cassandra, Apache HBase |

## 1.6 One shop, four databases

A real system rarely chooses one database. Imagine the AdventureWorks web shop:

| Part of the shop | Question the data must answer | Database | Why |
|---|---|---|---|
| Shopping cart, login session | "Give me cart `cart:70` — now." | Key-value (Redis) | Read by key only, many times per second; may expire |
| Product catalog | "Show product 712 with all its attributes." | Document (MongoDB) | Bicycles, jerseys and bottles have different attributes |
| Orders, invoices, payments | "Record this invoice and its items — all or nothing." | Relational (SQL Server) | Integrity rules and transactions (Labs 7–10) |
| "Customers who bought this also bought…" | "How are these customers and products connected?" | Graph (Neo4j) | The question follows relationships, step by step |
| Sales reports over years of data | "Total revenue per month, over all invoices." | Column-oriented storage | Summaries of a few columns over millions of rows |

Using several databases, each for the data it fits best, is called **polyglot persistence**. The price is more systems to run and keep in step — so a small shop usually starts with one relational database and adds others only when a real need appears.

## 1.7 Relational or NoSQL?


| Use a relational database when… | Use a NoSQL database when… |
|---|---|
| the data is structured and its shape is known | the data is unstructured or semi-structured, or its shape changes often |
| data integrity is essential (money, stock, invoices) | availability and speed matter more than immediate consistency |
| you need complex queries and joins in SQL | you need to store and read large amounts of data quickly and simply |

There is no single solution for every need. Many systems use **both**: a relational database for orders and payments, and a document database for the product catalog or user activity.

## 1.8 Check your understanding

1. Which of the 3V makes a fixed schema an obstacle, and why?
2. Which NoSQL family would you choose for storing user sessions that are always read by a session ID?
3. A bank needs to store account balances. Relational or NoSQL — and why?
4. A web shop keeps shopping carts in a key-value database under the key `cart:<customer>`. Why can't it answer "which carts contain product 712?"
5. A social network asks: "Which people are connected to this user by at most three friendships?" Which family fits best, and why is the question hard in SQL?
6. A report sums `TotalPrice` over 500 million invoice items. Row store or column store — and why?
7. Is every "column" database a NoSQL database with flexible columns?
8. In the shop from Section 1.6, why are the invoices not kept in the key-value store, although it is faster?

<details>
<summary>Show answers</summary>

1. Variety. When every record can have a different shape, a fixed schema needs to change for every new attribute.
2. Key-value. Every read goes through one key, and no complex queries are needed.
3. Relational. Balances need data integrity and transactions — a transfer must never be half-done (Lab 9).
4. The database knows only keys. The value is opaque to it, so the question would mean reading every cart and looking inside it.
5. Graph. The question follows relationships for an unknown number of steps (`[*1..3]`). In SQL, every step is another `JOIN`, and a variable number of steps needs a recursive query.
6. Column store. It reads only the `TotalPrice` column, and similar values compress well; a row store reads every page with all columns.
7. No. Column-oriented *storage* (ClickHouse, SQL Server columnstore indexes) stores each column's values together. *Wide-column* databases (Cassandra, HBase) give each row its own set of columns. The same word names two different ideas.
8. Invoices must obey integrity rules and be written together with their items, all or nothing. A key-value store checks nothing and cannot answer questions such as "all invoices of customer 70 this year".

</details>

---

# Section 2 – ACID and BASE

## 2.1 ACID — a reminder

In [Lab 9](lab09-transactions.md) you met the four promises of a relational transaction:

| Property | Promise |
|---|---|
| **Atomicity** | All statements of the transaction succeed, or none do |
| **Consistency** | After the transaction, the data satisfies all rules of the schema |
| **Isolation** | Concurrent transactions do not see each other's unfinished work |
| **Durability** | Committed data survives a crash |

## 2.2 Scaling up or out

A database server that becomes too slow — too many users, too much data — can grow in two directions.

![Vertical scaling replaces one server with a stronger one, from 1 CPU and 8 GB RAM to 3 CPUs and 24 GB RAM; horizontal scaling adds more servers of the same size, from one to three](../images/lab12/scaling-vertical-horizontal.svg)

| | Vertical scaling (*scale up*) | Horizontal scaling (*scale out*) |
|---|---|---|
| **How** | A stronger server: more CPUs, more memory, faster disks | More servers that share the work |
| **Advantage** | Simple: the application and the database do not change | Almost no upper limit; one failed server does not stop the system |
| **Price** | There is a largest server you can buy, and the price grows faster than the power; one server is one point of failure | The data must be copied or split across the servers — and kept correct |
| **Typical for** | Relational databases, including SQL Server in this course | NoSQL databases, including MongoDB |

Horizontal scaling has two basic forms. Both are shown here with the customers of `AdventureWorksENG`:

![Replication: three servers each hold all customers, one primary receives the writes and copies them to two secondaries. Sharding: customers 1 to 9,999 are on server A and customers 10,000 to 19,977 on server B, and a router sends each query to the right server](../images/lab12/replication-vs-sharding.svg)

- **Replication** keeps **copies** of the same data on several servers. In MongoDB, this is a *replica set*: one server (the *primary*) receives the writes and copies them to the others (*secondaries*). If the primary fails, a secondary takes over. Replication helps with **availability** and with many reads.
- **Sharding** **splits** the data: each server (*shard*) holds part of the documents, chosen by a field such as `IDCustomer`. A query for customer 70 goes to server A only. Sharding helps when the data or the writes no longer fit on one server. The `config` database from Section 3.4 records which data lives on which shard.

Large systems combine both: every shard is itself a replica set. SQL Server can also keep copies for reading, but it is usually scaled vertically.

Both forms raise the same question: what happens when one copy has received a write and another has not yet? The next section is the answer that many NoSQL databases give.

## 2.3 BASE

Many NoSQL databases describe themselves with a different acronym, **BASE**:

| Property | Meaning |
|---|---|
| **Basically Available** | The database always answers a request — the answer may be "not found" or slightly out of date, but it is never "unavailable" |
| **Soft state** | The data on a server can change even without new writes, because copies on other servers are still being synchronized |
| **Eventual consistency** | When the writes stop, all copies eventually become the same |

BASE makes sense for databases that keep **copies of the data on several servers** — the replicas from Section 2.2. The primary of a MongoDB replica set receives a write and copies it to the secondaries a moment later. A secondary that has just joined the set, or has lost its network connection for a while, still answers reads, but its data may be behind the others — it is in a *soft state* until it catches up.

The trade-off: ACID prefers **consistency** (better to refuse a request than to return a wrong answer); BASE prefers **availability** (better to return a slightly old answer than none at all).

## 2.4 Relational and document databases side by side

| | Relational database | Document database (MongoDB) |
|---|---|---|
| **Data model** | Tables with rows and columns | Collections with documents |
| **Schema** | Strictly defined in advance | Flexible — each document can have different fields |
| **Scaling** | Vertical (a more powerful server) | Horizontal (more servers) |
| **ACID transactions** | Yes | Single-document writes are always atomic; MongoDB also supports multi-document transactions, but most document designs avoid needing them |
| **Joins** | Central to querying (`JOIN`) | Supported (`$lookup`), but often avoided by embedding related data |
| **Indexes** | Yes | Yes |
| **Language** | SQL (a standard) | No standard; each database has its own API (MongoDB Query API) |
| **Mapping to application objects** | Needs mapping code or an ORM | A document maps directly to an object in the application code |

## 2.5 Check your understanding

1. Why does vertical scaling have an upper limit, and what is its risk besides the limit?
2. A web shop has many more reads than writes, and must stay online when one server fails. Replication or sharding?
3. Why does horizontal scaling lead to the question that BASE answers?
4. What does "eventual consistency" promise, and what does it not promise?
5. Why does BASE only make sense when data is copied to several servers?
6. Does MongoDB support transactions?

<details>
<summary>Show answers</summary>

1. There is a largest server one can buy, and its price grows faster than its power. And one server is one point of failure: when it stops, everything stops.
2. Replication: every copy can answer reads, and a secondary takes over when the primary fails. Sharding helps when the data itself does not fit on one server.
3. As soon as data is copied or split across servers, a write reaches the servers at different moments. The database must decide whether to wait until all copies agree (consistency) or to answer from the copy it has (availability).
4. It promises that all copies of the data become the same once writes stop. It does not promise that every read returns the latest write.
5. With one server there is only one copy, so there is nothing to be "eventually" consistent with. Soft state and eventual consistency describe copies that are temporarily different.
6. Yes. A write to a single document is always atomic, and since version 4.0 MongoDB also supports multi-document ACID transactions. Most NoSQL databases do not.

</details>

---

# Section 3 – The Document Model

## 3.1 Relational terms and MongoDB terms

| Relational (SQL Server) | MongoDB | Note |
|---|---|---|
| Database | Database | Contains collections |
| Table | **Collection** | A group of documents; no schema |
| Row | **Document** | An ordered set of fields with values |
| Column | **Field** | Can differ from document to document |
| Primary key | **`_id`** | Every document has one; MongoDB creates it if you do not |
| Foreign key | Reference | A field that holds the key of another document — **not enforced** |

## 3.2 A customer as a document

Here is customer 1 from `AdventureWorksENG` as a row:

| IDCustomer | FirstName | LastName | Email | PhoneNumber | CityID |
|---:|---|---|---|---|---:|
| 1 | Gustavo | Achong | gustavo0@adventure-works.com | 398-555-0132 | 9 |

And the same customer as a MongoDB document:

```javascript
{
  _id: ObjectId('6650a1f2c3d4e5f6a7b8c901'),
  IDCustomer: 1,
  FirstName: 'Gustavo',
  LastName: 'Achong',
  Email: 'gustavo0@adventure-works.com',
  PhoneNumber: '398-555-0132',
  CityID: 9
}
```

A document is written in **JSON** notation — the same notation you used with `OPENJSON` and `FOR JSON` in [Lab 08](lab08-complex-parameters.md). MongoDB stores it in **BSON** (binary JSON), a binary form that also knows data types JSON does not have, such as dates and `ObjectId`.

The `_id` field is the document's primary key. Its only requirement is that it is **unique** within the collection. If you insert a document without `_id`, MongoDB adds one of type **`ObjectId`** — a 12-byte value that is unique without a central counter, so several servers can generate them at the same time. `IDCustomer` is just an ordinary field here; MongoDB knows nothing about its meaning.

## 3.3 Embedding or referencing

A customer lives in a city. In SQL Server, `Customer.CityID` is a foreign key to `City.IDCity`. In MongoDB, the same relationship can be stored in two ways:

```text
EMBEDDED DOCUMENT                       REFERENCE
(the city is inside the customer)       (the customer holds the city's key)

Customer                                Customer                    City
{                                       {                           {
  IDCustomer: 1,                          IDCustomer: 1,              IDCity: 9,
  FirstName: 'Gustavo',                   FirstName: 'Gustavo',       Name: 'Milano',
  LastName: 'Achong',                     LastName: 'Achong',         StateID: 3
  City: {                                 CityID: 9   ─────────────►}
    IDCity: 9,                          }
    Name: 'Milano'
  }
}
└─────────────┬─────────────┘           └──────────────────────┬──────────────────────┘
  one read returns everything             like a foreign key — needs a join ($lookup),
  city data repeated in every customer    city data stored once
```

| | Embedded document | Reference |
|---|---|---|
| **Reading** | One read returns the customer and the city | Needs a second read or a `$lookup` |
| **Repetition** | City data is repeated in every customer of that city | City data is stored once |
| **Changing the related data** | Renaming a city means updating every customer in it | Renaming a city is one update |
| **Good for** | Data that is read together and rarely changes on its own (an invoice and its items) | Data shared by many documents, or that changes on its own (a city shared by many customers) |

Either way, keeping the data consistent is **your job**. MongoDB has no foreign keys: if `CityID` holds `99`, and there is no city 99, the document is still accepted.

This lab uses **references**: `Customer.CityID` refers to `City.IDCity`, and `City.StateID` refers to `State.IDState` — exactly as in SQL Server. Part C joins them.

## 3.4 Naming rules and system databases

**Database names** must not be empty and must not contain a space, `.`, `$`, `/`, `\`, or the null character. They are case-sensitive in use, but two databases cannot differ only in letter case (`Algebra` and `algebra` cannot exist together).

**Collection names** must not be empty, must not contain `$` or the null character, and must not start with `system.` — that prefix is reserved for MongoDB's internal collections.

Every MongoDB server also has three **system databases**:

| Database | Purpose |
|---|---|
| `admin` | Users with roles in this database can manage the whole server and all databases |
| `local` | Data that belongs to this one server and is never copied to others, including the log that replication uses |
| `config` | Internal data for a cluster that spreads data over several servers (sharding) |

## 3.5 Capped collections

A **capped collection** has a fixed maximum size. When it is full, every new document overwrites the oldest one — like a ring buffer. Capped collections suit data where only the most recent entries matter, such as a log of the latest status changes. Documents in a capped collection cannot be deleted one by one, and an update must not make a document larger.

## 3.6 Check your understanding

1. What is the MongoDB counterpart of a table, a row and a primary key?
2. What does MongoDB do when you insert a document without an `_id`?
3. A customer document holds `CityID: 99`, and there is no city with `IDCity: 99`. What happens on insert?
4. Invoice items are always read with their invoice and never change on their own. Embed or reference?

<details>
<summary>Show answers</summary>

1. A collection, a document, and the `_id` field.
2. It adds an `_id` field of type `ObjectId`.
3. Nothing — the document is inserted. MongoDB has no foreign keys and does not check references.
4. Embed. The items are read together with the invoice, so one read returns everything, and nothing else refers to them.

</details>

---

# 🟩 Part B – CRUD in MongoDB

All examples in Part B run in order. Each section continues with the data the previous section left behind.

# Section 4 – Databases and Collections

## 4.1 List the databases

```javascript
show dbs
```

Result (on a new Atlas cluster):

```javascript
[
  { name: 'sample_mflix', sizeOnDisk: NumberInt('131874816'), empty: false },
  { name: 'admin', sizeOnDisk: NumberInt('0'), empty: false },
  { name: 'local', sizeOnDisk: NumberInt('0'), empty: false }
]
```

`admin` and `local` are the system databases from Section 3.4. `sample_mflix` is a sample database (movies) that Atlas loads into a new cluster; this lab does not use it.

## 4.2 Choose a database and create a collection

```javascript
use('AdventureWorksENG');           // NEW: choose the database
db.createCollection('State');       // NEW: create an empty collection
```

`use` chooses the database that `db` refers to. There is no `CREATE DATABASE`: the database is created the first time something is stored in it. `createCollection` stores an empty collection, so `AdventureWorksENG` now exists.

## 4.3 List the collections

```javascript
use('AdventureWorksENG');
show collections                    // NEW
```

Result:

```text
State
```

`createCollection` is optional. Inserting a document into a collection that does not exist creates the collection automatically — Section 5 relies on this for `City` and `Customer`.

## 4.4 Collection names with special characters

A collection name may contain characters such as `-`. Create one:

```javascript
use('AdventureWorksENG');
db.createCollection('Customer-Archive');
```

So far, every collection was reached as `db.<name>`. Try the same here:

```javascript
use('AdventureWorksENG');
db.Customer-Archive.find({});
```

```text
ReferenceError: Archive is not defined
```

The playground runs JavaScript, and JavaScript reads `db.Customer-Archive` as `db.Customer` **minus** a variable named `Archive`, which does not exist.

`db.getCollection()` takes the name as text, so any valid name works:

```javascript
use('AdventureWorksENG');
db.getCollection('Customer-Archive').find({});   // NEW
```

Result: an empty list `[]` — the collection exists but has no documents. Every method you will see in this lab works the same way after `getCollection(...)`. Remove the collection; the rest of the lab does not use it:

```javascript
use('AdventureWorksENG');
db.getCollection('Customer-Archive').drop();
```

Result: `true`.

## 4.5 Check your understanding

1. How do you create a database in MongoDB?
2. Is `db.createCollection()` required before inserting documents?
3. How do you read the documents of a collection named `Orders-2026`?

<details>
<summary>Show answers</summary>

1. Choose it with `use(...)` and store something in it. MongoDB creates the database at the first write.
2. No. The first insert into a collection creates it.
3. `db.getCollection('Orders-2026').find({})`. `db.Orders-2026` does not work, because JavaScript reads the `-` as a minus sign.

</details>

---

# Section 5 – Inserting Documents

## 5.1 insertOne

`insertOne` inserts one document:

```javascript
use('AdventureWorksENG');
db.State.insertOne(                 // NEW
    { IDState: 1, Name: 'Croatia' }
);
```

Result:

```javascript
{
  acknowledged: true,
  insertedId: ObjectId('6650a1f2c3d4e5f6a7b8c900')
}
```

The document had no `_id`, so MongoDB added one and returned it in `insertedId`.

## 5.2 insertMany

`insertMany` inserts several documents. Its argument is an **array** — the documents go inside `[ ]`:

```javascript
use('AdventureWorksENG');
db.State.insertMany([               // NEW: an array of documents
    { IDState: 2, Name: 'Germany' },
    { IDState: 3, Name: 'Italy' }
]);
```

Result:

```javascript
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6650a1f2c3d4e5f6a7b8c902'),
    '1': ObjectId('6650a1f2c3d4e5f6a7b8c903')
  }
}
```

The same pattern loads the cities and the customers. The `City` and `Customer` collections do not exist yet; the inserts create them:

```javascript
use('AdventureWorksENG');
db.City.insertMany([
    { IDCity: 1,  Name: 'Zagreb',    StateID: 1 },
    { IDCity: 2,  Name: 'Osijek',    StateID: 1 },
    { IDCity: 3,  Name: 'Pula',      StateID: 1 },
    { IDCity: 4,  Name: 'Rijeka',    StateID: 1 },
    { IDCity: 5,  Name: 'Split',     StateID: 1 },
    { IDCity: 6,  Name: 'Berlin',    StateID: 2 },
    { IDCity: 7,  Name: 'Dresden',   StateID: 2 },
    { IDCity: 8,  Name: 'Frankfurt', StateID: 2 },
    { IDCity: 9,  Name: 'Milano',    StateID: 3 },
    { IDCity: 10, Name: 'Rome',      StateID: 3 },
    { IDCity: 11, Name: 'Napoli',    StateID: 3 },
    { IDCity: 12, Name: 'Certaldo',  StateID: 3 },
    { IDCity: 13, Name: 'Venice',    StateID: 3 }
]);
```

```javascript
use('AdventureWorksENG');
db.Customer.insertMany([
    { IDCustomer: 1, FirstName: 'Gustavo',   LastName: 'Achong',      Email: 'gustavo0@adventure-works.com',   PhoneNumber: '398-555-0132',         CityID: 9 },
    { IDCustomer: 2, FirstName: 'Catherine', LastName: 'Abel',        Email: 'catherine0@adventure-works.com', PhoneNumber: '747-555-0171',         CityID: 13 },
    { IDCustomer: 3, FirstName: 'Kim',       LastName: 'Abercrombie', Email: 'kim2@adventure-works.com',       PhoneNumber: '334-555-0137',         CityID: 3 },
    { IDCustomer: 4, FirstName: 'Humberto',  LastName: 'Acevedo',     Email: 'humberto0@adventure-works.com',  PhoneNumber: '599-555-0127',         CityID: 5 },
    { IDCustomer: 5, FirstName: 'Pilar',     LastName: 'Ackerman',    Email: 'pilar1@adventure-works.com',     PhoneNumber: '1 (11) 500 555-0132',  CityID: 2 },
    { IDCustomer: 6, FirstName: 'Frances',   LastName: 'Adams',       Email: 'frances0@adventure-works.com',   PhoneNumber: '991-555-0183',         CityID: 9 },
    { IDCustomer: 7, FirstName: 'Margaret',  LastName: 'Smith',       Email: 'margaret0@adventure-works.com',  PhoneNumber: '959-555-0151',         CityID: 3 },
    { IDCustomer: 8, FirstName: 'Carla',     LastName: 'Adams',       Email: 'carla0@adventure-works.com',     PhoneNumber: '107-555-0138',         CityID: 6 }
]);
```

These are the first eight customers of `AdventureWorksENG`, with the same IDs and values as in SQL Server.

## 5.3 No schema: a document with different fields

A new customer registers on the website. We know the name and the e-mail address, but not yet the city or the phone number:

```javascript
use('AdventureWorksENG');
db.Customer.insertOne(
    { IDCustomer: 19978, FirstName: 'Ivan', LastName: 'Horvat', Email: 'ivan.horvat@example.com' }  // NEW: no PhoneNumber, no CityID
);
```

The insert succeeds. In SQL Server, the same row would have `NULL` in `PhoneNumber` and `CityID`; in MongoDB, the document simply **does not have** these fields. Documents in one collection do not need to have the same fields — the collection has no schema to compare them against.

The same freedom has a cost. MongoDB also accepts this document without complaint:

```javascript
{ IDCustomer: 19979, Firstname: 'Ana', Lastname: 'Anić', CityID: '1' }
```

`Firstname` instead of `FirstName`, and `CityID` as the text `'1'` instead of the number `1`. In SQL Server, the table definition would catch both: `Firstname` resolves to the existing column `FirstName` (the `AdventureWorksENG` collation ignores letter case), and `'1'` is converted to the column's type, `int`. MongoDB has no definition to consult — it stores a new field `Firstname` and the text `'1'`. Section 6.6 shows what happens when you try to find such a customer later. (Do not insert this document — the rest of the lab assumes it is not there.)

> [!WARNING]
> No schema does not mean no structure. The structure moves from the database into the application: every program that writes to the collection must use the same field names and data types.

## 5.4 Check your understanding

1. What is the difference between the arguments of `insertOne` and `insertMany`?
2. Customer 19978 has no `CityID` field. What would the same customer look like in SQL Server?
3. Why does MongoDB accept a document with the field `Firstname` when all other documents use `FirstName`?

<details>
<summary>Show answers</summary>

1. `insertOne` takes one document `{ ... }`; `insertMany` takes an array of documents `[ { ... }, { ... } ]`.
2. A row with `NULL` in `CityID` (and in `PhoneNumber`).
3. The collection has no schema, so MongoDB has nothing to compare the field names against. `Firstname` is simply a different field.

</details>

---

# Section 6 – Reading Documents

## 6.1 find: all documents

`find` is the counterpart of `SELECT`. Its first argument is the **filter**; an empty filter `{}` returns every document:

```javascript
use('AdventureWorksENG');
db.Customer.find({});               // NEW: SELECT * FROM Customer
```

Result (first 2 of 9 documents):

```javascript
[
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c911'),
    IDCustomer: 1,
    FirstName: 'Gustavo',
    LastName: 'Achong',
    Email: 'gustavo0@adventure-works.com',
    PhoneNumber: '398-555-0132',
    CityID: 9
  },
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c912'),
    IDCustomer: 2,
    FirstName: 'Catherine',
    LastName: 'Abel',
    Email: 'catherine0@adventure-works.com',
    PhoneNumber: '747-555-0171',
    CityID: 13
  },
  ...
]
```

All nine customers come back, including Ivan Horvat with his four fields.

## 6.2 Filtering on field values

A filter lists field-value pairs. A document is returned when all pairs match:

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: 9 });    // NEW: WHERE CityID = 9
```

Result: customers 1 (Gustavo Achong) and 6 (Frances Adams), the two customers from Milano.

Several pairs in one filter are combined with **AND**:

```javascript
use('AdventureWorksENG');
db.Customer.find({ LastName: 'Adams', CityID: 9 });   // NEW: WHERE LastName = 'Adams' AND CityID = 9
```

Result: customer 6 (Frances Adams). Carla Adams lives in Berlin.

## 6.3 Comparison and logical operators

For anything other than equality, the value becomes a small document with an **operator**. Operator names start with `$`:

| Operator | Meaning | SQL |
|---|---|---|
| `$eq` / `$ne` | equal / not equal | `=` / `<>` |
| `$gt` / `$gte` | greater than / greater than or equal | `>` / `>=` |
| `$lt` / `$lte` | less than / less than or equal | `<` / `<=` |
| `$in` / `$nin` | value is / is not in the list | `IN` / `NOT IN` |
| `$and` / `$or` / `$nor` / `$not` | logical operators | `AND` / `OR` / `NOT (... OR ...)` / `NOT` |
| `$exists` | the document has / does not have the field | — |
| `$type` | the field's value has the given data type | — |

Customers in Pula (3) or Milano (9):

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: { $in: [3, 9] } });        // NEW: WHERE CityID IN (3, 9)
```

Result: customers 1, 3, 6, 7 — Gustavo Achong, Kim Abercrombie, Frances Adams, Margaret Smith.

A range — two operators on the same field:

```javascript
use('AdventureWorksENG');
db.Customer.find({ IDCustomer: { $gte: 3, $lte: 5 } });   // NEW: WHERE IDCustomer BETWEEN 3 AND 5
```

Result: customers 3, 4, 5 — Kim Abercrombie, Humberto Acevedo, Pilar Ackerman.

`$or` takes an array of filters; a document is returned when at least one of them matches:

```javascript
use('AdventureWorksENG');
db.Customer.find({
    $or: [                                                // NEW: WHERE LastName = 'Adams' OR CityID = 3
        { LastName: 'Adams' },
        { CityID: 3 }
    ]
});
```

Result: customers 3, 6, 7, 8 — Kim Abercrombie and Margaret Smith (Pula), Frances and Carla Adams.

`$exists` asks whether a document has a field at all — a question that does not exist in SQL Server, where every row has every column:

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: { $exists: false } });     // NEW: documents without a CityID field
```

Result: one document — Ivan Horvat, customer 19978.

## 6.4 findOne

`findOne` returns **one** document — the first one that matches — instead of a list:

```javascript
use('AdventureWorksENG');
db.Customer.findOne({ LastName: 'Adams' });           // NEW
```

Result:

```javascript
{
  _id: ObjectId('6650a1f2c3d4e5f6a7b8c916'),
  IDCustomer: 6,
  FirstName: 'Frances',
  LastName: 'Adams',
  Email: 'frances0@adventure-works.com',
  PhoneNumber: '991-555-0183',
  CityID: 9
}
```

Two customers are named Adams; `findOne` returns the first one in the collection's natural order — here, the order of insertion. When no document matches, `findOne` returns `null`.

## 6.5 Projection: choosing the fields

The second argument of `find` is the **projection** — the counterpart of the column list in `SELECT`. `1` includes a field:

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: 9 }, { FirstName: 1, LastName: 1 });   // NEW: projection
```

Result:

```javascript
[
  { _id: ObjectId('6650a1f2c3d4e5f6a7b8c911'), FirstName: 'Gustavo', LastName: 'Achong' },
  { _id: ObjectId('6650a1f2c3d4e5f6a7b8c916'), FirstName: 'Frances', LastName: 'Adams' }
]
```

`_id` comes back even though we did not ask for it — it is always included unless you exclude it with `0`:

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: 9 }, { _id: 0, FirstName: 1, LastName: 1 });   // NEW: _id: 0
```

Result:

| FirstName | LastName |
|---|---|
| Gustavo | Achong |
| Frances | Adams |

`0` excludes a field, and every other field is returned:

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: 9 }, { _id: 0, Email: 0, PhoneNumber: 0 });    // NEW: exclusion
```

Result:

| IDCustomer | FirstName | LastName | CityID |
|---:|---|---|---:|
| 1 | Gustavo | Achong | 9 |
| 6 | Frances | Adams | 9 |

A projection is either a list of fields to include or a list of fields to exclude. `_id` is the only field that can be excluded in an inclusion projection; mixing `1` and `0` on other fields is an error:

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: 9 }, { FirstName: 1, Email: 0 });
```

```text
MongoServerError: Cannot do exclusion on field Email in inclusion projection
```

## 6.6 Case and data types: no error, no documents

Section 5.3 warned that MongoDB does not check field names or types on insert. It does not check them in a query either. Each of these three queries looks for the Adams family or the Milano customers, and each one returns **no documents and no error**:

```javascript
use('AdventureWorksENG');
db.Customer.find({ LastName: 'adams' });      // value in the wrong letter case
```

```javascript
use('AdventureWorksENG');
db.Customer.find({ Lastname: 'Adams' });      // field name in the wrong letter case
```

```javascript
use('AdventureWorksENG');
db.Customer.find({ CityID: '9' });            // the text '9' instead of the number 9
```

Result of all three: an empty list `[]`.

Compare this with SQL Server. In `AdventureWorksENG`, all three versions work: `WHERE Lastname = 'adams'` finds the Adams customers (the collation `Croatian_CI_AS` ignores letter case in column names and values), and `WHERE CityID = '9'` converts the text to a number. A column name that really does not exist is a compile error. MongoDB compares field names, text and types **exactly**: `Lastname` is a different field (which no document has), `'adams'` is a different string, and the string `'9'` is not equal to the number `9`.

When a MongoDB query returns nothing, check the field name, the letter case and the data type before you conclude that the data is not there.

## 6.7 Sorting and limiting

`find` returns a **cursor** — a pointer to the result that you can process further before reading it. `sort` and `limit` are two operations on a cursor:

```javascript
use('AdventureWorksENG');
db.Customer.find({}, { _id: 0, FirstName: 1, LastName: 1 })
    .sort({ LastName: 1 })                      // NEW: ORDER BY LastName (1 = ascending, -1 = descending)
    .limit(3);                                  // NEW: TOP 3
```

Result:

| FirstName | LastName |
|---|---|
| Catherine | Abel |
| Kim | Abercrombie |
| Humberto | Acevedo |

## 6.8 SQL and MongoDB side by side

| SQL | MongoDB |
|---|---|
| `SELECT * FROM Customer` | `db.Customer.find({})` |
| `SELECT * FROM Customer WHERE CityID = 9` | `db.Customer.find({ CityID: 9 })` |
| `... WHERE LastName = 'Adams' AND CityID = 9` | `db.Customer.find({ LastName: 'Adams', CityID: 9 })` |
| `... WHERE CityID IN (3, 9)` | `db.Customer.find({ CityID: { $in: [3, 9] } })` |
| `... WHERE LastName = 'Adams' OR CityID = 3` | `db.Customer.find({ $or: [ { LastName: 'Adams' }, { CityID: 3 } ] })` |
| `SELECT FirstName, LastName FROM ...` | `db.Customer.find({ ... }, { _id: 0, FirstName: 1, LastName: 1 })` |
| `SELECT TOP 3 ... ORDER BY LastName` | `db.Customer.find({ ... }).sort({ LastName: 1 }).limit(3)` |

## 6.9 Check your understanding

1. What are the two arguments of `find`, and which SQL clauses do they correspond to?
2. What is the difference between `find` and `findOne`?
3. Why does `db.Customer.find({ CityID: 9 }, { FirstName: 1 })` also return `_id`?
4. Which customers does `db.Customer.find({ CityID: { $exists: true } })` return?
5. `db.Customer.find({ cityID: 9 })` returns nothing. Why?

<details>
<summary>Show answers</summary>

1. The filter (`WHERE`) and the projection (the column list in `SELECT`).
2. `find` returns a cursor over all matching documents; `findOne` returns only the first matching document, or `null` if none matches.
3. `_id` is always included unless the projection excludes it with `_id: 0`.
4. The eight customers that have a `CityID` field — everyone except Ivan Horvat.
5. Field names are case-sensitive. No document has a field called `cityID`, so no document matches — and MongoDB reports no error.

</details>

---

# Section 7 – Updating Documents

## 7.1 updateOne with $set

`updateOne` takes a filter and an **update document**. The `$set` operator lists the fields to change:

```javascript
use('AdventureWorksENG');
db.Customer.updateOne(              // NEW
    { IDCustomer: 3 },              // filter: which document
    { $set: { CityID: 1 } }         // update: Kim Abercrombie moves from Pula to Zagreb
);
```

Result:

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

- `matchedCount` — how many documents matched the filter;
- `modifiedCount` — how many documents actually changed.

Run the same block again. The result now shows `matchedCount: 1` and `modifiedCount: 0`: the document still matches, but its `CityID` is already `1`, so there is nothing to change.

## 7.2 updateOne changes only the first match

Two customers are named Adams. A filter on the last name matches both, but `updateOne` changes only the first one:

```javascript
use('AdventureWorksENG');
db.Customer.updateOne(
    { LastName: 'Adams' },
    { $set: { Newsletter: false } } // NEW: a field the document does not have yet
);
```

Result: `matchedCount: 1`, `modifiedCount: 1`. Look at both customers:

```javascript
use('AdventureWorksENG');
db.Customer.find({ LastName: 'Adams' }, { _id: 0, FirstName: 1, LastName: 1, Newsletter: 1 });
```

Result:

```javascript
[
  { FirstName: 'Frances', LastName: 'Adams', Newsletter: false },
  { FirstName: 'Carla', LastName: 'Adams' }
]
```

Two things are new here:

- `updateOne` stopped at the first match — Frances. Carla was not changed.
- `$set` on a field that does not exist **adds** the field. Frances now has a `Newsletter` field; Carla does not. There was no `ALTER TABLE`.

To change exactly one document, filter on a field that identifies it uniquely, such as `IDCustomer`.

## 7.3 updateMany

`updateMany` changes every matching document. All customers in Croatian cities (`CityID` 1–5) subscribe to the newsletter:

```javascript
use('AdventureWorksENG');
db.Customer.updateMany(             // NEW
    { CityID: { $in: [1, 2, 3, 4, 5] } },
    { $set: { Newsletter: true } }
);
```

Result: `matchedCount: 4`, `modifiedCount: 4` — Kim Abercrombie (now in Zagreb), Humberto Acevedo (Split), Pilar Ackerman (Osijek), and Margaret Smith (Pula). Ivan Horvat has no `CityID`, so `$in` does not match him.

## 7.4 Removing a field with $unset

`$set` adds or changes fields; **`$unset`** removes them. Customer 1, Gustavo Achong, no longer wants his phone number stored:

```javascript
use('AdventureWorksENG');
db.Customer.updateOne(
    { IDCustomer: 1 },
    { $unset: { PhoneNumber: '' } } // NEW: remove the field
);
```

Result: `matchedCount: 1`, `modifiedCount: 1`. The value after the field name (`''`) is ignored — only the name matters.

```javascript
use('AdventureWorksENG');
db.Customer.findOne({ IDCustomer: 1 });
```

Result:

```javascript
{
  _id: ObjectId('6650a1f2c3d4e5f6a7b8c911'),
  IDCustomer: 1,
  FirstName: 'Gustavo',
  LastName: 'Achong',
  Email: 'gustavo0@adventure-works.com',
  CityID: 9
}
```

The document is still there; only the field is gone. Compare this with `$set: { PhoneNumber: null }`, which keeps the field and stores `null` in it — the counterpart of `UPDATE ... SET PhoneNumber = NULL` in SQL. After `$unset`, Gustavo looks like Ivan Horvat: the field simply does not exist, and `{ PhoneNumber: { $exists: false } }` finds him.

## 7.5 Forgetting $set

The update document must contain update operators such as `$set`. Without one, `updateOne` stops with an error:

```javascript
use('AdventureWorksENG');
db.Customer.updateOne(
    { IDCustomer: 3 },
    { CityID: 2 }                   // no $set
);
```

```text
MongoInvalidArgumentError: Update document requires atomic operators
```

The error protects you: a document without operators would mean "replace the whole document with `{ CityID: 2 }`", and Kim Abercrombie would lose her name and e-mail address.

## 7.6 Check your understanding

1. What do `matchedCount` and `modifiedCount` report, and when do they differ?
2. A filter matches five documents. How many does `updateOne` change? And `updateMany`?
3. What does `$set` do with a field the document does not have?
4. What is the difference between `{ $unset: { Email: '' } }` and `{ $set: { Email: null } }`?

<details>
<summary>Show answers</summary>

1. How many documents matched the filter and how many actually changed. They differ when a matched document already has the new values.
2. `updateOne` changes one (the first match); `updateMany` changes all five.
3. It adds the field to the document.
4. `$unset` removes the field from the document; `$set` with `null` keeps the field and stores `null` in it.

</details>

---

# Section 8 – Deleting Documents

## 8.1 deleteOne and deleteMany

`deleteOne` deletes the first document that matches the filter:

```javascript
use('AdventureWorksENG');
db.Customer.deleteOne({ LastName: 'Adams' });     // NEW
```

Result:

```javascript
{ acknowledged: true, deletedCount: 1 }
```

The first Adams in natural order is Frances, so Frances is deleted and Carla stays.

`deleteMany` deletes every matching document. Remove all newsletter subscribers:

```javascript
use('AdventureWorksENG');
db.Customer.deleteMany({ Newsletter: true });     // NEW
```

Result: `deletedCount: 4`. Four customers remain:

```javascript
use('AdventureWorksENG');
db.Customer.find({}, { _id: 0, FirstName: 1, LastName: 1 });
```

| FirstName | LastName |
|---|---|
| Gustavo | Achong |
| Catherine | Abel |
| Carla | Adams |
| Ivan | Horvat |

> [!WARNING]
> `db.Customer.deleteMany({})` — an empty filter — deletes **every** document, just like `DELETE FROM Customer` without a `WHERE`. The collection itself remains.

## 8.2 Dropping a collection and a database

`drop` removes the whole collection — the counterpart of `DROP TABLE`:

```javascript
use('AdventureWorksENG');
db.Customer.drop();                               // NEW
```

Result: `true`.

`dropDatabase` removes the database that `use` chose, with all its collections — the counterpart of `DROP DATABASE`:

```javascript
use('AdventureWorksENG');
db.dropDatabase();                                // NEW
```

Result:

```javascript
{ ok: 1, dropped: 'AdventureWorksENG' }
```

There is no confirmation and no undo. Make sure `use` chose the right database.

## 8.3 Check your understanding

1. A filter matches three documents. How many does `deleteOne` delete?
2. What is the difference between `db.Customer.deleteMany({})` and `db.Customer.drop()`?

<details>
<summary>Show answers</summary>

1. One — the first match.
2. `deleteMany({})` deletes all documents but keeps the (empty) collection; `drop()` removes the collection itself.

</details>

---

# 🟨 Part C – Joining Collections

# Section 9 – $lookup: Joining Two Collections

## 9.1 Reload the data

Part B ended by dropping the database. This block recreates it with all three collections and Ivan Horvat, the customer without a city:

```javascript
use('AdventureWorksENG');
db.State.insertMany([
    { IDState: 1, Name: 'Croatia' },
    { IDState: 2, Name: 'Germany' },
    { IDState: 3, Name: 'Italy' }
]);
db.City.insertMany([
    { IDCity: 1,  Name: 'Zagreb',    StateID: 1 },
    { IDCity: 2,  Name: 'Osijek',    StateID: 1 },
    { IDCity: 3,  Name: 'Pula',      StateID: 1 },
    { IDCity: 4,  Name: 'Rijeka',    StateID: 1 },
    { IDCity: 5,  Name: 'Split',     StateID: 1 },
    { IDCity: 6,  Name: 'Berlin',    StateID: 2 },
    { IDCity: 7,  Name: 'Dresden',   StateID: 2 },
    { IDCity: 8,  Name: 'Frankfurt', StateID: 2 },
    { IDCity: 9,  Name: 'Milano',    StateID: 3 },
    { IDCity: 10, Name: 'Rome',      StateID: 3 },
    { IDCity: 11, Name: 'Napoli',    StateID: 3 },
    { IDCity: 12, Name: 'Certaldo',  StateID: 3 },
    { IDCity: 13, Name: 'Venice',    StateID: 3 }
]);
db.Customer.insertMany([
    { IDCustomer: 1,     FirstName: 'Gustavo',   LastName: 'Achong',      Email: 'gustavo0@adventure-works.com',   PhoneNumber: '398-555-0132',        CityID: 9 },
    { IDCustomer: 2,     FirstName: 'Catherine', LastName: 'Abel',        Email: 'catherine0@adventure-works.com', PhoneNumber: '747-555-0171',        CityID: 13 },
    { IDCustomer: 3,     FirstName: 'Kim',       LastName: 'Abercrombie', Email: 'kim2@adventure-works.com',       PhoneNumber: '334-555-0137',        CityID: 3 },
    { IDCustomer: 4,     FirstName: 'Humberto',  LastName: 'Acevedo',     Email: 'humberto0@adventure-works.com',  PhoneNumber: '599-555-0127',        CityID: 5 },
    { IDCustomer: 5,     FirstName: 'Pilar',     LastName: 'Ackerman',    Email: 'pilar1@adventure-works.com',     PhoneNumber: '1 (11) 500 555-0132', CityID: 2 },
    { IDCustomer: 6,     FirstName: 'Frances',   LastName: 'Adams',       Email: 'frances0@adventure-works.com',   PhoneNumber: '991-555-0183',        CityID: 9 },
    { IDCustomer: 7,     FirstName: 'Margaret',  LastName: 'Smith',       Email: 'margaret0@adventure-works.com',  PhoneNumber: '959-555-0151',        CityID: 3 },
    { IDCustomer: 8,     FirstName: 'Carla',     LastName: 'Adams',       Email: 'carla0@adventure-works.com',     PhoneNumber: '107-555-0138',        CityID: 6 },
    { IDCustomer: 19978, FirstName: 'Ivan',      LastName: 'Horvat',      Email: 'ivan.horvat@example.com' }
]);
```

Kim Abercrombie is back in Pula (`CityID: 3`), as in `AdventureWorksENG`.

## 9.2 The question

Show every customer together with the name of their city. In SQL Server:

```sql
SELECT cu.FirstName, cu.LastName, c.Name AS City
FROM Customer cu
JOIN City c ON c.IDCity = cu.CityID;
```

`find` reads one collection only. Combining collections needs the **aggregation pipeline**.

## 9.3 The aggregation pipeline

`aggregate` takes an array of **stages**. Each stage receives the documents from the previous stage, transforms them, and passes the result on — like the logical processing order of a `SELECT` (`FROM` → `WHERE` → `GROUP BY` → `SELECT`), except that you write the stages in the order they run:

```mermaid
flowchart LR
    A[(Customer)] --> B["$lookup<br/>add the city"] --> C["$unwind<br/>array → object"] --> D["$project<br/>choose fields"] --> E[result]
```

This section uses one stage, `$lookup`. Section 10 adds the other two.

## 9.4 Demo: customers with their city

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([             // NEW: aggregation pipeline
    {
        $lookup: {                  // NEW
            from: 'City',           // the collection to join
            localField: 'CityID',   // the field in Customer
            foreignField: 'IDCity', // the field in City
            as: 'City'              // the name of the new field
        }
    }
]);
```

Result (customer 1 and customer 19978 of 9):

```javascript
[
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c921'),
    IDCustomer: 1,
    FirstName: 'Gustavo',
    LastName: 'Achong',
    Email: 'gustavo0@adventure-works.com',
    PhoneNumber: '398-555-0132',
    CityID: 9,
    City: [
      { _id: ObjectId('6650a1f2c3d4e5f6a7b8c919'), IDCity: 9, Name: 'Milano', StateID: 3 }
    ]
  },
  ...
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c929'),
    IDCustomer: 19978,
    FirstName: 'Ivan',
    LastName: 'Horvat',
    Email: 'ivan.horvat@example.com',
    City: []
  }
]
```

For each customer, `$lookup` finds the cities whose `foreignField` equals the customer's `localField`, and puts them into a new field named by `as`:

```text
Customer document after $lookup

{
  IDCustomer: 1,
  FirstName: 'Gustavo',
  ...
  CityID: 9, ─────────────────────────────┐  localField
  City: [                                 │
    { _id: ObjectId('…'),                 │  a copy of the City document
      IDCity: 9, ◄────────────────────────┘  foreignField
      Name: 'Milano',
      StateID: 3 }
  ]
  └──┬──┘
     as: a new field, always an array
}
```

Three things differ from a SQL `JOIN`:

- **The result is always an array**, even when exactly one city matches. `$lookup` does not know that a customer has only one city.
- **Every customer is in the result** — also Ivan Horvat, whose array is empty. `$lookup` behaves like a `LEFT JOIN`, not an `INNER JOIN`.
- **The joined document is embedded**, not spread into columns. `$lookup` turns a reference into an embedded document (Section 3.3) for the duration of the query.

## 9.5 The other direction: one city, many customers

`$lookup` works the same way from the other side. Start from `City` and collect its customers:

```javascript
use('AdventureWorksENG');
db.City.aggregate([                 // the same stage, starting from City
    {
        $lookup: {
            from: 'Customer',
            localField: 'IDCity',
            foreignField: 'CityID',
            as: 'Customers'
        }
    }
]);
```

Result: 13 cities. Milano's `Customers` array holds two documents (Gustavo Achong and Frances Adams), Pula's holds two (Kim Abercrombie and Margaret Smith), and cities without customers in our excerpt — Zagreb, Rijeka, Dresden, Frankfurt, Rome, Napoli, Certaldo — have an empty array.

An array is the natural shape for a one-to-many relationship: one city document carries all its customers. In SQL, the same `JOIN` would repeat the city on one row per customer.

## 9.6 Check your understanding

1. What do `from`, `localField`, `foreignField`, and `as` specify?
2. Why is the `City` field an array, although every customer has at most one city?
3. Which SQL join does a `$lookup` on its own correspond to: `INNER` or `LEFT`?
4. In Section 9.5, how many customers are in the `Customers` array of Berlin?

<details>
<summary>Show answers</summary>

1. The collection to join, the field in the current collection, the field in the joined collection, and the name of the new field that receives the matches.
2. `$lookup` always returns all matches as an array; it does not know how many there can be.
3. `LEFT JOIN`. Every input document is in the result; documents without a match get an empty array.
4. One — Carla Adams.

</details>

---

# Section 10 – $unwind and $project: Shaping the Result

## 10.1 $unwind: from an array to an object

`$unwind` takes an array field and outputs **one document per array element**, with the element in place of the array. Add it after `$lookup`:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: '$City'            // NEW: one document per element of City
    }
]);
```

Result (customer 1 of 8):

```javascript
{
  _id: ObjectId('6650a1f2c3d4e5f6a7b8c921'),
  IDCustomer: 1,
  FirstName: 'Gustavo',
  LastName: 'Achong',
  Email: 'gustavo0@adventure-works.com',
  PhoneNumber: '398-555-0132',
  CityID: 9,
  City: { _id: ObjectId('6650a1f2c3d4e5f6a7b8c919'), IDCity: 9, Name: 'Milano', StateID: 3 }
}
```

`City` is now an object, not an array. Note the `$` in `'$City'`: inside a stage, `'$City'` means "the value of the field `City`", while `'City'` would be just the text "City".

Count the documents: there are **8**, not 9. Ivan Horvat's array was empty, so `$unwind` had no element to output for him — and dropped him. `$lookup` followed by `$unwind` behaves like an **`INNER JOIN`**.

## 10.2 Keeping unmatched documents: preserveNullAndEmptyArrays

To keep customers without a city, write `$unwind` in its longer form and set `preserveNullAndEmptyArrays`:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: {                              // NEW: the long form of $unwind
            path: '$City',
            preserveNullAndEmptyArrays: true    // NEW: keep documents with an empty array
        }
    }
]);
```

Result: **9** documents. Ivan Horvat is back:

```javascript
{
  _id: ObjectId('6650a1f2c3d4e5f6a7b8c929'),
  IDCustomer: 19978,
  FirstName: 'Ivan',
  LastName: 'Horvat',
  Email: 'ivan.horvat@example.com'
}
```

His document has no `City` field at all — where SQL would show `NULL`, MongoDB leaves the field out. This is the `LEFT JOIN`.

| Pipeline | Customers in the result | SQL |
|---|---:|---|
| `$lookup` | 9, `City` is an array | — |
| `$lookup` + `$unwind` | 8 | `INNER JOIN` |
| `$lookup` + `$unwind` with `preserveNullAndEmptyArrays: true` | 9 | `LEFT JOIN` |

## 10.3 $project: choosing the fields

`$project` is the projection from Section 6.5 as a pipeline stage. A field inside an embedded document is named with a dot — `'City.Name'` — and the name must be in quotes:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: '$City'
    },
    {
        $project: {                 // NEW
            _id: 0,
            FirstName: 1,
            LastName: 1,
            'City.Name': 1          // NEW: a field inside the embedded document
        }
    }
]);
```

Result:

```javascript
[
  { FirstName: 'Gustavo',   LastName: 'Achong',      City: { Name: 'Milano' } },
  { FirstName: 'Catherine', LastName: 'Abel',        City: { Name: 'Venice' } },
  { FirstName: 'Kim',       LastName: 'Abercrombie', City: { Name: 'Pula' } },
  { FirstName: 'Humberto',  LastName: 'Acevedo',     City: { Name: 'Split' } },
  { FirstName: 'Pilar',     LastName: 'Ackerman',    City: { Name: 'Osijek' } },
  { FirstName: 'Frances',   LastName: 'Adams',       City: { Name: 'Milano' } },
  { FirstName: 'Margaret',  LastName: 'Smith',       City: { Name: 'Pula' } },
  { FirstName: 'Carla',     LastName: 'Adams',       City: { Name: 'Berlin' } }
]
```

This is the SQL query from Section 9.2. The city name is still inside a small `City` object. To get a flat field, give the new field a name and take its value from `'$City.Name'`:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: '$City'
    },
    {
        $project: {
            _id: 0,
            FirstName: 1,
            LastName: 1,
            CityName: '$City.Name'  // NEW: a new field with the value of City.Name
        }
    }
]);
```

Result:

| FirstName | LastName | CityName |
|---|---|---|
| Gustavo | Achong | Milano |
| Catherine | Abel | Venice |
| Kim | Abercrombie | Pula |
| Humberto | Acevedo | Split |
| Pilar | Ackerman | Osijek |
| Frances | Adams | Milano |
| Margaret | Smith | Pula |
| Carla | Adams | Berlin |

`CityName: '$City.Name'` is the counterpart of `c.Name AS CityName` in SQL.

## 10.4 Combining stages: customer, city and state

Stages can be repeated. After the first `$unwind`, `City` is an object, so a second `$lookup` can use `City.StateID` as its `localField`:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: '$City'
    },
    {
        $lookup: {                  // NEW: a second $lookup
            from: 'State',
            localField: 'City.StateID',
            foreignField: 'IDState',
            as: 'State'
        }
    },
    {
        $unwind: '$State'
    },
    {
        $project: {
            _id: 0,
            FirstName: 1,
            LastName: 1,
            CityName: '$City.Name',
            StateName: '$State.Name'
        }
    }
]);
```

Result:

| FirstName | LastName | CityName | StateName |
|---|---|---|---|
| Gustavo | Achong | Milano | Italy |
| Catherine | Abel | Venice | Italy |
| Kim | Abercrombie | Pula | Croatia |
| Humberto | Acevedo | Split | Croatia |
| Pilar | Ackerman | Osijek | Croatia |
| Frances | Adams | Milano | Italy |
| Margaret | Smith | Pula | Croatia |
| Carla | Adams | Berlin | Germany |

The SQL counterpart:

```sql
SELECT cu.FirstName, cu.LastName, c.Name AS CityName, s.Name AS StateName
FROM Customer cu
JOIN City c ON c.IDCity = cu.CityID
JOIN State s ON s.IDState = c.StateID;
```

Each SQL `JOIN` became a `$lookup` + `$unwind` pair.

## 10.5 Check your understanding

1. What does `$unwind` do with a document whose array has three elements? And with one whose array is empty?
2. Why does Ivan Horvat disappear after `$unwind: '$City'`?
3. What is the difference between `'City.Name': 1` and `CityName: '$City.Name'` in `$project`?
4. Why does the second `$lookup` in Section 10.4 use `City.StateID` instead of `StateID`?

<details>
<summary>Show answers</summary>

1. It outputs three documents, one per element. A document with an empty array produces no output — unless `preserveNullAndEmptyArrays` is `true`.
2. His `City` array is empty, so `$unwind` has no element to output for him.
3. `'City.Name': 1` keeps the field in its place, inside the `City` object. `CityName: '$City.Name'` creates a new top-level field and copies the value into it.
4. `StateID` is a field of the city, and after `$unwind` the city is the embedded object `City`. The customer document has no `StateID` field of its own.

</details>

---

# Section 11 – $merge: Saving the Result

## 11.1 Save the result into a collection

`$merge` writes the documents that reach it into a collection — the counterpart of `SELECT ... INTO` or `INSERT ... SELECT`. It must be the **last** stage. Save all customers, with or without a city:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: {
            path: '$City',
            preserveNullAndEmptyArrays: true
        }
    },
    {
        $merge: {                           // NEW
            into: 'CustomerWithCity',       // the target collection
            whenMatched: 'replace',         // a document with the same _id exists: replace it
            whenNotMatched: 'insert'        // no document with the same _id: insert it
        }
    }
]);
```

The `aggregate` itself returns no documents — they went into the collection. `CustomerWithCity` did not exist, so `$merge` created it. Read it:

```javascript
use('AdventureWorksENG');
db.CustomerWithCity.find({}, { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 });
```

Result: 9 documents — eight customers with a `City` object, and Ivan Horvat without one.

`$merge` matches documents on `_id`. Each saved document kept the `_id` of its customer, so running the same block again finds every document already there and replaces it with the same content. The collection still holds 9 documents.

## 11.2 The trap: $merge does not remove documents

The report should now contain only customers **with** a known city. Run the `INNER JOIN` version into the same collection:

```javascript
use('AdventureWorksENG');
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: '$City'                    // CHANGED: the INNER JOIN version
    },
    {
        $merge: {
            into: 'CustomerWithCity',
            whenMatched: 'replace',
            whenNotMatched: 'insert'
        }
    }
]);
```

```javascript
use('AdventureWorksENG');
db.CustomerWithCity.find({}, { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 });
```

Result: still **9** documents — Ivan Horvat is still there, although the pipeline produced only 8.

`$merge` only replaces or inserts the documents that **reach** it. It never deletes documents that are already in the target collection. Ivan Horvat's document from the first run did not reach `$merge` this time, so nothing touched it.

## 11.3 The fix: drop the target first

When the collection should hold exactly the result of the pipeline, drop it before running the pipeline:

```javascript
use('AdventureWorksENG');
db.CustomerWithCity.drop();                 // NEW: start from an empty target
db.Customer.aggregate([
    {
        $lookup: {
            from: 'City',
            localField: 'CityID',
            foreignField: 'IDCity',
            as: 'City'
        }
    },
    {
        $unwind: '$City'
    },
    {
        $merge: {
            into: 'CustomerWithCity',
            whenMatched: 'replace',
            whenNotMatched: 'insert'
        }
    }
]);
db.CustomerWithCity.find({}, { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 });
```

Result: **8** documents, without Ivan Horvat.

`$merge` is designed to **update** an existing collection with new results — for example, adding this month's figures to a report collection, or correcting documents that a pipeline has fixed. It is not designed to make the collection equal to the result.

## 11.4 Check your understanding

1. Where in the pipeline must `$merge` be?
2. On which field does `$merge` decide whether a document is "matched"?
3. A pipeline produced 8 documents, but its `$merge` target holds 9. How is that possible?

<details>
<summary>Show answers</summary>

1. Last.
2. `_id`, by default.
3. The ninth document was written by an earlier run. `$merge` replaces and inserts only the documents that reach it; it never removes documents from the target.

</details>

---

# Section 12 – Common Mistakes and Final Review

## 12.1 Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Wrong letter case in a field name or value (`Lastname`, `'adams'`) | No documents, no error | Check field names and values exactly; MongoDB is case-sensitive |
| Wrong data type (`CityID: '9'` instead of `9`) | No documents, no error | Use the same data type that was stored |
| `insertMany` without `[ ]` around the documents | Error — `insertMany` expects an array | Put the documents in an array |
| Expecting a projection `{ FirstName: 1 }` to hide `_id` | `_id` is still returned | Add `_id: 0` |
| Mixing `1` and `0` in one projection | Error: cannot do exclusion in inclusion projection | Either list the fields to include, or the fields to exclude (`_id` is the only exception) |
| Deleting a document when only one field should go | The whole document is gone | Use `updateOne` with `$unset` |
| Writing `db.Customer-Archive` for a name with `-` | Error — JavaScript reads `-` as a minus sign | Use `db.getCollection('Customer-Archive')` |
| An update document without `$set` | Error: update document requires atomic operators | Wrap the changes in `{ $set: { ... } }` |
| `updateOne` / `deleteOne` with a filter that matches several documents | Only the first match is changed or deleted | Filter on a unique field, or use `updateMany` / `deleteMany` |
| Forgetting `$` in `$unwind: 'City'` | Error — `$unwind` needs a field path that starts with `$` | Write `'$City'` |
| Expecting `$lookup` + `$unwind` to keep unmatched documents | Documents without a match disappear | Use `preserveNullAndEmptyArrays: true` |
| Rerunning a `$merge` pipeline and expecting the target to equal the result | Old documents remain | Drop the target first |

## 12.2 Final questions

1. A web shop wants to store product descriptions whose attributes differ from product to product. Why is a document database a good fit, and what does the application have to take care of?
2. In SQL Server, `Customer.CityID` is a foreign key. What is its counterpart in MongoDB, and what is missing?
3. How do you write `SELECT FirstName, LastName FROM Customer WHERE CityID = 3` in MongoDB?
4. Which pipeline is the counterpart of `Customer LEFT JOIN City`?

<details>
<summary>Show answers</summary>

1. Each product can be a document with its own fields, with no schema changes when a new attribute appears. The application must make sure that all programs use the same field names and data types, because MongoDB does not check them.
2. A reference — a `CityID` field that holds the city's `IDCity`. MongoDB does not enforce it: a missing or wrong city is not detected.
3. `db.Customer.find({ CityID: 3 }, { _id: 0, FirstName: 1, LastName: 1 })`.
4. `$lookup` on `City`, followed by `$unwind` with `preserveNullAndEmptyArrays: true`.

</details>

---

# Key takeaways

- **NoSQL databases answer the 3V** — volume, velocity, and above all variety. There are four families: document, key-value, column-oriented, and graph.
- **ACID prefers consistency, BASE prefers availability.** BASE databases keep copies on several servers that become consistent eventually.
- **Collection, document, field, `_id`** are the MongoDB counterparts of table, row, column, primary key. MongoDB adds an `ObjectId` `_id` to every document that does not have one.
- **Embed or reference.** Embed what is read together; reference what is shared or changes on its own. MongoDB enforces neither.
- **No schema means no checks.** A document can have any fields, and a wrong field name, letter case or data type returns no documents instead of an error.
- **CRUD:** `insertOne` / `insertMany`, `find` / `findOne` (filter + projection), `updateOne` / `updateMany` with `$set` and `$unset`, `deleteOne` / `deleteMany`, `drop`, `dropDatabase`. The `...One` methods act on the first match only.
- **`$lookup` joins like a `LEFT JOIN`** and returns the matches as an array.
- **`$unwind` turns the array into an object** and drops documents with an empty array (`INNER JOIN`) — unless `preserveNullAndEmptyArrays: true` (`LEFT JOIN`).
- **`$merge` saves the result into a collection,** matching on `_id`. It replaces and inserts, but never deletes — drop the target first when it should equal the result.

Back to the opening idea: SQL Server checks every row against a schema and every foreign key against its parent table. MongoDB accepts any document and joins only when asked. That makes it flexible — and makes the application responsible for the structure that SQL Server used to guarantee.

---

## Additional practice

Exercises for this lab are in [MongoDB Exercises](../exercises/lab12-mongodb.md).

---

# Additional Reading

The following topics extend the lab. They are not required for the exercises.

## A. $graphLookup

`$graphLookup` follows a reference **recursively** — from an employee to their manager, to the manager's manager, and so on — and collects the whole chain into an array. It is the counterpart of a recursive CTE in SQL Server.

## B. $facet

`$facet` runs several pipelines over the same input documents in one stage and returns all their results in one document — for example, a count per city and a count per state in a single query.

## C. $out

`$out` writes the result of a pipeline into a collection and **replaces** the whole collection. Where `$merge` updates a collection, `$out` makes it equal to the result — the behavior Section 11.3 got by dropping the target first.

## D. $match and $group

`$match` filters documents inside a pipeline (like `WHERE`), and `$group` groups them and computes aggregates (like `GROUP BY` with `COUNT`, `SUM`, `AVG`). Together with `$lookup`, `$unwind` and `$project`, they cover most of what a reporting query in SQL does.
