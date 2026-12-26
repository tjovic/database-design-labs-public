# Lab 12 – MongoDB and Document Databases

**Database:** `WebShop` in **MongoDB** — a small excerpt of `AdventureWorksENG` (`State`, `City`, `Customer`) and a small product catalog (`Catalog`), stored as documents

Every lab so far has used one kind of database: relational. Data lives in tables with a fixed schema, rows are connected through foreign keys, and SQL Server guards integrity — a wrong column name, a wrong data type or a missing parent row is rejected immediately.

This lab looks at a different design. A **document database** stores each record as a self-describing document. By default it does not require a schema, so many of those checks are left to the application — unless you ask the database to do them. You will work with **MongoDB**, the most widely used document database, and you will use the data you already know: the states, cities and customers of `AdventureWorksENG`.

- **Part A – First documents.** A web shop with products that are all different: see them in a table and as documents, and compare.
- **Part B – CRUD in MongoDB.** Insert, read, update and delete documents, see what happens when no schema checks your work, and compare embedded documents with references in practice.
- **Part C – The bigger picture.** Why NoSQL databases exist, the four families, and how BASE differs from ACID.
- **Part D – The aggregation pipeline.** `$match`, `$group`, `$lookup`, `$unwind`, `$project` and `$merge`: the MongoDB counterparts of `WHERE`, `GROUP BY`, `JOIN` and `SELECT ... INTO`.

**Additional Reading** at the end goes deeper: the other NoSQL families, scaling, consistency settings, arrays, unique indexes, and more pipeline examples.

> [!IMPORTANT]
> **Core idea:** A relational database checks the data against a schema; a document database has a **flexible schema** — by default it accepts documents of any shape and leaves the structure to the application. Relationships still exist — as embedded documents or as references — but MongoDB does not enforce references. `$lookup` joins collections when you ask it to; nothing keeps the references consistent.

Keep one question in mind for the whole lab — we return to it at the end:

> *If MongoDB supports indexes, transactions, filtering, grouping and joins, why would we choose it over SQL Server?*

---

## Learning objectives

After completing this lab, you should be able to:

- map relational terms (database, table, row, column, primary key) to MongoDB terms (database, collection, document, field, `_id`);
- distinguish the `_id` field from a business key such as `IDProduct` or `IDCustomer`;
- choose between an embedded document and a reference for a relationship, based on how the application reads and changes the data, and query embedded fields with dot notation;
- connect to MongoDB from VS Code and run commands in a playground;
- reach a collection whose name contains characters such as `-` with `db.getCollection()`;
- insert documents with `insertOne` and `insertMany`, and explain why MongoDB accepts documents with different fields unless schema validation is set up;
- read documents with `find` and `findOne`, using filters, comparison and logical operators, and projections, and explain why you cannot rely on which document `findOne` returns when several match;
- explain why a wrong field name, letter case or data type returns no documents instead of an error;
- update documents with `updateOne` / `updateMany`, add or change fields with `$set`, remove them with `$unset`, and read `matchedCount` and `modifiedCount`;
- delete documents with `deleteOne` / `deleteMany`, and drop a collection and a database;
- explain the 3V (volume, velocity, variety) and why they push systems toward NoSQL databases;
- name the four families of NoSQL databases, give an example of each, and say which kind of question each answers best;
- compare ACID and BASE, and explain that MongoDB supports replication, sharding and transactions;
- build an aggregation pipeline with `$match` and `$group`, and compare it with `WHERE` and `GROUP BY`;
- join two collections with `$lookup`, and explain the shape of its result;
- flatten the result with `$unwind`, and keep unmatched documents with `preserveNullAndEmptyArrays`;
- save an aggregation result into a collection with `$merge`;
- decide when to choose MongoDB and when SQL Server.

---

## What is MongoDB?

MongoDB is a database server, like SQL Server. Applications connect to it, store data in it and query it. The difference is in **what** it stores: not rows in tables, but **documents**. This is one customer:

```javascript
{ IDCustomer: 1, FirstName: 'Gustavo', LastName: 'Achong', CityID: 9 }
```

And you do not query it with SQL, but with methods that you call on a collection of documents:

```javascript
db.Customer.find({ CityID: 9 })    // SELECT * FROM Customer WHERE CityID = 9
```

You already know the counterparts of the tools you will use:

| SQL Server | In this lab |
|---|---|
| SQL Server on your computer | **MongoDB Atlas** — a MongoDB server in the cloud, run for you |
| SSMS | **Visual Studio Code** with the MongoDB extension |
| Query window | **Playground** |
| T-SQL | MongoDB methods, written in JavaScript |

MongoDB is typically used where records differ from each other or change their shape often: product catalogs, user profiles, content of websites, events and logs. It belongs to a larger group called **NoSQL** databases; Part C explains why they appeared and what other kinds there are.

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

Every block starts with `use('WebShop');`, so you can select and run each block on its own.

> [!NOTE]
> The values in your `_id` fields will be different from the ones in this lab — MongoDB generates them.

### Step 5 – Load the data

This block creates four collections in the MongoDB database `WebShop`. The states, cities and customers are the ones you know from `AdventureWorksENG` in SQL Server; `Catalog` holds three products of a web shop. You will learn the commands in Section 3. For now, just run the whole block:

```javascript
use('WebShop');

// Start clean, so that you can run this block again at any time
db.State.drop();
db.City.drop();
db.Customer.drop();
db.Catalog.drop();
db.CustomerProfile.drop();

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
    { IDCustomer: 1, FirstName: 'Gustavo',   LastName: 'Achong',      Email: 'gustavo0@adventure-works.com',   PhoneNumber: '398-555-0132',         CityID: 9 },
    { IDCustomer: 2, FirstName: 'Catherine', LastName: 'Abel',        Email: 'catherine0@adventure-works.com', PhoneNumber: '747-555-0171',         CityID: 13 },
    { IDCustomer: 3, FirstName: 'Kim',       LastName: 'Abercrombie', Email: 'kim2@adventure-works.com',       PhoneNumber: '334-555-0137',         CityID: 3 },
    { IDCustomer: 4, FirstName: 'Humberto',  LastName: 'Acevedo',     Email: 'humberto0@adventure-works.com',  PhoneNumber: '599-555-0127',         CityID: 5 },
    { IDCustomer: 5, FirstName: 'Pilar',     LastName: 'Ackerman',    Email: 'pilar1@adventure-works.com',     PhoneNumber: '1 (11) 500 555-0132',  CityID: 2 },
    { IDCustomer: 6, FirstName: 'Frances',   LastName: 'Adams',       Email: 'frances0@adventure-works.com',   PhoneNumber: '991-555-0183',         CityID: 9 },
    { IDCustomer: 7, FirstName: 'Margaret',  LastName: 'Smith',       Email: 'margaret0@adventure-works.com',  PhoneNumber: '959-555-0151',         CityID: 3 },
    { IDCustomer: 8, FirstName: 'Carla',     LastName: 'Adams',       Email: 'carla0@adventure-works.com',     PhoneNumber: '107-555-0138',         CityID: 6 }
]);

db.Catalog.insertMany([
    { IDProduct: 1, Name: 'Road Bike',    Price: 1200, FrameSize: 54, Gears: 22 },
    { IDProduct: 2, Name: 'Jersey',       Price: 50,   Size: 'M', Color: 'Red' },
    { IDProduct: 3, Name: 'Water Bottle', Price: 5,    VolumeMl: 750 }
]);
```

The result panel shows the last statement: `acknowledged: true` and three `insertedIds`, one for each product. The data is ready.

The customers are the first eight customers of `AdventureWorksENG`, with the same IDs and values as in SQL Server.

---

# 🟦 Part A – First Documents

No theory yet: one request from a web shop, the same data in a table and in documents, and then a look at what is different.

# Section 1 – Your First Documents

## 1.1 The request: products that are all different

A web shop wants to store its product catalog. It starts with three products, and each one is described by different attributes:

- a road bike with a frame size and a number of gears;
- a jersey with a size and a color;
- a water bottle with a volume.

**In a relational database**, a table needs one column for every attribute of every product:

| IDProduct | Name | Price | FrameSize | Gears | Size | Color | VolumeMl |
|---:|---|---:|---:|---:|---|---|---:|
| 1 | Road Bike | 1200 | 54 | 22 | NULL | NULL | NULL |
| 2 | Jersey | 50 | NULL | NULL | M | Red | NULL |
| 3 | Water Bottle | 5 | NULL | NULL | NULL | NULL | 750 |

Almost half of the table is `NULL`, with only three products. Every new kind of product makes it wider: a helmet light with a battery life needs an `ALTER TABLE` before it can be stored.

## 1.2 The same products as documents

In MongoDB, every product is a **document** that holds only its own attributes. The three products are already in the collection `Catalog`. Read them:

```javascript
use('WebShop');
db.Catalog.find({});               // like SELECT * FROM Catalog
```

Result:

```javascript
[
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c801'),
    IDProduct: 1,
    Name: 'Road Bike',
    Price: 1200,
    FrameSize: 54,
    Gears: 22
  },
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c802'),
    IDProduct: 2,
    Name: 'Jersey',
    Price: 50,
    Size: 'M',
    Color: 'Red'
  },
  {
    _id: ObjectId('6650a1f2c3d4e5f6a7b8c803'),
    IDProduct: 3,
    Name: 'Water Bottle',
    Price: 5,
    VolumeMl: 750
  }
]
```

There is no `NULL` anywhere: a product without a frame size simply has no `FrameSize`.

## 1.3 A new kind of product

The shop starts selling a helmet light with a battery life.

**Predict:** what has to change before you can store it?

```javascript
use('WebShop');
db.Catalog.insertOne(
    { IDProduct: 4, Name: 'Helmet Light', Price: 30, BatteryHours: 12 }  // NEW: a field no other product has
);
```

Nothing has to change: the document is stored at once. You can also search by a field that only some of the products have:

```javascript
use('WebShop');
db.Catalog.find({ Size: 'M' });    // like WHERE Size = 'M'
```

Result: one document, the jersey. The products without `Size` do not match, and there is no error.

## 1.4 What is different?

| | Relational database | Document database |
|---|---|---|
| **Where is the structure defined?** | Once, in the table; every row has the same columns | In every document; each one brings its own fields |
| **A product without a frame size** | `NULL` in the column `FrameSize` | No field `FrameSize` |
| **A new kind of product** | `ALTER TABLE` first, then `INSERT` | Only the insert |
| **Who checks names and types?** | The database | The application, by default |

The last row is the price of the freedom in the first three. Section 3.3 shows what it can cost.

## 1.5 New names for familiar things

| Relational (SQL Server) | MongoDB | In the example |
|---|---|---|
| Database | Database | `WebShop` |
| Table | **Collection** | `Catalog`; it has no fixed schema by default |
| Row | **Document** | One product |
| Column | **Field** | `Name`, `FrameSize`; can differ from document to document |
| Primary key | **`_id`** | Added by MongoDB |

A document is written in **JSON** notation — the same notation you used with `OPENJSON` and `FOR JSON` in [Lab 08](lab08-complex-parameters.md). MongoDB stores it in **BSON** (binary JSON), a binary form that also knows data types JSON does not have, such as dates and `ObjectId`.

The block that loaded the data contains no `_id` field, but every document in the result has one. It is the document's primary key, and its only requirement is that it is **unique** within the collection. If you insert a document without `_id`, MongoDB adds one of type **`ObjectId`** — a 12-byte value that is unique without a central counter, so several servers can generate them at the same time.

So each product has **two** identifiers, and they are not the same thing:

| | `_id` | `IDProduct` |
|---|---|---|
| What it is | MongoDB's primary key | The business identifier |
| Who sets it | MongoDB, when you do not | The application |
| Unique? | Always — MongoDB guarantees it | Only if you create a unique index on it (Additional Reading H) |

To MongoDB, `IDProduct` is just an ordinary field; it knows nothing about its meaning.

## 1.6 Check your understanding

1. What is the MongoDB counterpart of a table, a row and a primary key?
2. What does MongoDB do when you insert a document without an `_id`?
3. The shop adds a tent with a `Capacity`. What do you change in SQL Server with the table from Section 1.1, and what in MongoDB?

<details>
<summary>Show answers</summary>

1. A collection, a document, and the `_id` field.
2. It adds an `_id` field of type `ObjectId`.
3. In SQL Server, the table needs a new column (`ALTER TABLE`), which is `NULL` for all the other products. In MongoDB, nothing: you insert the document with the field `Capacity`.

</details>

---

# 🟩 Part B – CRUD in MongoDB

All examples in Part B run in order. Each section continues with the data the previous section left behind.

# Section 2 – Databases and Collections

## 2.1 List the databases

```javascript
show dbs
```

Result (on a new Atlas cluster, after loading the data):

```javascript
[
  { name: 'WebShop', sizeOnDisk: NumberInt('40960'), empty: false },
  { name: 'sample_mflix', sizeOnDisk: NumberInt('131874816'), empty: false },
  { name: 'admin', sizeOnDisk: NumberInt('0'), empty: false },
  { name: 'local', sizeOnDisk: NumberInt('0'), empty: false }
]
```

`WebShop` is there, although no command created it: MongoDB created it when the first document was stored. Your sizes will be different. `admin` and `local` are system databases (Section 2.4). `sample_mflix` is a sample database (movies) that Atlas loads into a new cluster; this lab does not use it.

## 2.2 Choose a database and create a collection

```javascript
use('WebShop');                     // NEW: choose the database
db.createCollection('Review');      // NEW: create an empty collection
```

`use` chooses the database that `db` refers to. There is no `CREATE DATABASE`: the database is created the first time something is stored in it. `createCollection` creates an empty collection.

## 2.3 List the collections

```javascript
use('WebShop');
show collections                    // NEW
```

Result:

```text
Catalog
City
Customer
Review
State
```

`createCollection` is optional. Inserting a document into a collection that does not exist creates the collection automatically — that is how the other four collections were created when you loaded the data.

## 2.4 Naming rules and system databases

**Database names** must not be empty and must not contain a space, `.`, `$`, `/`, `\`, or the null character. They are case-sensitive in use, but two databases cannot differ only in letter case (`Algebra` and `algebra` cannot exist together).

**Collection names** must not be empty, must not contain `$` or the null character, and must not start with `system.` — that prefix is reserved for MongoDB's internal collections.

Every MongoDB server also has three **system databases**:

| Database | Purpose |
|---|---|
| `admin` | Users with roles in this database can manage the whole server and all databases |
| `local` | Data that belongs to this one server and is never copied to others, including the log that replication uses |
| `config` | Internal data for a cluster that spreads data over several servers (sharding) |

## 2.5 Collection names with special characters

A collection name may contain characters such as `-`. Create one:

```javascript
use('WebShop');
db.createCollection('Customer-Archive');
```

So far, every collection was reached as `db.<name>`. Try the same here:

```javascript
use('WebShop');
db.Customer-Archive.find({});
```

```text
ReferenceError: Archive is not defined
```

The playground runs JavaScript, and JavaScript reads `db.Customer-Archive` as `db.Customer` **minus** a variable named `Archive`, which does not exist.

`db.getCollection()` takes the name as text, so any valid name works:

```javascript
use('WebShop');
db.getCollection('Customer-Archive').find({});   // NEW
```

Result: an empty list `[]` — the collection exists but has no documents. Every method you will see in this lab works the same way after `getCollection(...)`. Remove the collection; the rest of the lab does not use it:

```javascript
use('WebShop');
db.getCollection('Customer-Archive').drop();
```

Result: `true`.

## 2.6 Capped collections

The web shop wants to show the latest status changes of its orders. Only the last three matter; older ones can disappear. A **capped collection** does this by itself: it has a fixed maximum size, and when it is full, every new document overwrites the oldest one.

```javascript
use('WebShop');
db.createCollection('StatusLog', { capped: true, size: 4096, max: 3 });  // NEW: at most 4096 bytes and 3 documents
```

`size` (in bytes) is required; `max` (the number of documents) is optional. The collection is full when it reaches either of the two limits.

**Predict:** the next block inserts four documents. What does `find` return?

```javascript
use('WebShop');
db.StatusLog.insertMany([
    { Status: 'Order received' },
    { Status: 'Paid' },
    { Status: 'Packed' },
    { Status: 'Shipped' }
]);
db.StatusLog.find({}, { _id: 0 });  // _id: 0 hides the _id field (Section 4.5)
```

Result:

```javascript
[
  { Status: 'Paid' },
  { Status: 'Packed' },
  { Status: 'Shipped' }
]
```

`Order received` is gone, although nobody deleted it.

In Section 2.3, `createCollection` was optional. Here it is not: an insert into a collection that does not exist always creates an ordinary collection, never a capped one.

> [!NOTE]
> When documents should disappear after a certain **time**, for example after 30 days, use a **TTL index** (*time to live*) instead. The MongoDB manual recommends considering it before a capped collection.

## 2.7 Check your understanding

1. How do you create a database in MongoDB?
2. Is `db.createCollection()` required before inserting documents?
3. Which of these names can a collection have: `Orders-2026`, `system.users`, `price$`?
4. A capped collection is full. What happens when a new document is inserted?
5. How do you read the documents of a collection named `Orders-2026`?

<details>
<summary>Show answers</summary>

1. Choose it with `use(...)` and store something in it. MongoDB creates the database at the first write.
2. No. The first insert into a collection creates it.
3. Only `Orders-2026`. The prefix `system.` is reserved for MongoDB's internal collections, and `$` is not allowed in a collection name.
4. It overwrites the oldest document. The collection is full when it reaches its maximum size or, if you set `max`, its maximum number of documents.
5. `db.getCollection('Orders-2026').find({})`. `db.Orders-2026` does not work, because JavaScript reads the `-` as a minus sign.

</details>

---

# Section 3 – Inserting Documents

## 3.1 insertOne

`insertOne` inserts one document:

```javascript
use('WebShop');
db.State.insertOne(                 // NEW
    { IDState: 4, Name: 'France' }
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

## 3.2 insertMany

`insertMany` inserts several documents. Its argument is an **array** — the documents go inside `[ ]`:

```javascript
use('WebShop');
db.City.insertMany([                // NEW: an array of documents
    { IDCity: 14, Name: 'Paris', StateID: 4 },
    { IDCity: 15, Name: 'Lyon',  StateID: 4 }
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

You loaded the data for this lab in the same way, with one `insertMany` for each collection.

`StateID: 4` is the `IDState` of France. The documents are connected as in SQL Server: `City.StateID` holds the `IDState` of a state, and `Customer.CityID` holds the `IDCity` of a city. In MongoDB, such a field is called a **reference**. It looks like a foreign key, but MongoDB does **not enforce** it: a customer with `CityID: 99` is accepted, although there is no city 99.

## 3.3 The cost of a flexible schema

In Section 1, products had different fields because the products were different. Customers can differ too. A new customer registers on the website: we know the name and the e-mail address, but not yet the city or the phone number.

```javascript
use('WebShop');
db.Customer.insertOne(
    { IDCustomer: 19978, FirstName: 'Ivan', LastName: 'Horvat', Email: 'ivan.horvat@example.com' }  // NEW: no PhoneNumber, no CityID
);
```

The insert succeeds. In SQL Server, the same row would have `NULL` in `PhoneNumber` and `CityID`; in MongoDB, the document simply **does not have** these fields.

The same freedom has a cost. MongoDB also accepts this document without complaint:

```javascript
{ IDCustomer: 19979, Firstname: 'Ana', Lastname: 'Anić', CityID: '1' }
```

`Firstname` instead of `FirstName`, and `CityID` as the text `'1'` instead of the number `1`. In SQL Server, the table definition would catch both: `Firstname` resolves to the existing column `FirstName` (the `AdventureWorksENG` collation ignores letter case), and `'1'` is converted to the column's type, `int`. Our collection has no definition to consult — MongoDB stores a new field `Firstname` and the text `'1'`. Section 4.6 shows what happens when you try to find such a customer later. (Do not insert this document — the rest of the lab assumes it is not there.)

> [!WARNING]
> A flexible schema does not mean no structure. Without rules in the database, the structure moves into the application: every program that writes to the collection must use the same field names and data types.

> [!NOTE]
> MongoDB **can** check the structure when you ask it to. A collection can have **schema validation** rules, written as a `$jsonSchema` document — for example, "`FirstName` is required and must be a string" or "`CityID` must be a number". MongoDB then rejects (or reports) documents that break the rules, much like a table definition and a `CHECK` constraint. Validation is optional and off by default; this lab does not set it up, so every document is accepted.

## 3.4 Check your understanding

1. What is the difference between the arguments of `insertOne` and `insertMany`?
2. Customer 19978 has no `CityID` field. What would the same customer look like in SQL Server?
3. Why does MongoDB accept a document with the field `Firstname` when all other documents use `FirstName`?
4. A customer document holds `CityID: 99`, and there is no city with `IDCity: 99`. What happens on insert?

<details>
<summary>Show answers</summary>

1. `insertOne` takes one document `{ ... }`; `insertMany` takes an array of documents `[ { ... }, { ... } ]`.
2. A row with `NULL` in `CityID` (and in `PhoneNumber`).
3. The collection has no schema validation, so MongoDB has nothing to compare the field names against. `Firstname` is simply a different field.
4. The document is inserted. MongoDB does not enforce references, so it does not check that the city exists.

</details>

---

# Section 4 – Reading Documents

## 4.1 find: all documents

`find` is the counterpart of `SELECT`. Its first argument is the **filter**; an empty filter `{}` returns every document:

```javascript
use('WebShop');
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

The order you see is not a promise. Without a sort (Section 4.7), MongoDB returns documents in whatever order is convenient — just as SQL Server does for a `SELECT` without `ORDER BY`. The results in this lab show the order you will most likely see on a new collection.

## 4.2 Filtering on field values

A filter lists field-value pairs. A document is returned when all pairs match:

```javascript
use('WebShop');
db.Customer.find({ CityID: 9 });    // NEW: WHERE CityID = 9
```

Result: customers 1 (Gustavo Achong) and 6 (Frances Adams), the two customers from Milano.

Several pairs in one filter are combined with **AND**:

```javascript
use('WebShop');
db.Customer.find({ LastName: 'Adams', CityID: 9 });   // NEW: WHERE LastName = 'Adams' AND CityID = 9
```

Result: customer 6 (Frances Adams). Carla Adams lives in Berlin.

## 4.3 Comparison and logical operators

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
use('WebShop');
db.Customer.find({ CityID: { $in: [3, 9] } });        // NEW: WHERE CityID IN (3, 9)
```

Result: customers 1, 3, 6, 7 — Gustavo Achong, Kim Abercrombie, Frances Adams, Margaret Smith.

A range — two operators on the same field:

```javascript
use('WebShop');
db.Customer.find({ IDCustomer: { $gte: 3, $lte: 5 } });   // NEW: WHERE IDCustomer BETWEEN 3 AND 5
```

Result: customers 3, 4, 5 — Kim Abercrombie, Humberto Acevedo, Pilar Ackerman.

`$or` takes an array of filters; a document is returned when at least one of them matches:

```javascript
use('WebShop');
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
use('WebShop');
db.Customer.find({ CityID: { $exists: false } });     // NEW: documents without a CityID field
```

Result: one document — Ivan Horvat, customer 19978.

## 4.4 findOne

`findOne` returns **one** document instead of a list. Two customers are named Adams.

**Predict:** which of them does `findOne` return?

```javascript
use('WebShop');
db.Customer.findOne({ LastName: 'Adams' });           // NEW
```

One possible result:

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

On a small new collection you will usually get Frances, but **nothing guarantees it**. When several documents match, `findOne` returns whichever one MongoDB finds first, and that can change — after updates, with an index, on another server. It is the same as `SELECT TOP 1 * FROM Customer WHERE LastName = 'Adams'` without `ORDER BY` in SQL Server: you get *a* matching row, but you must not rely on which one.

To get one particular document, filter on a field that identifies it uniquely (`{ IDCustomer: 6 }`), or sort first (Section 4.7). When no document matches, `findOne` returns `null`.

## 4.5 Projection: choosing the fields

The second argument of `find` is the **projection** — the counterpart of the column list in `SELECT`. `1` includes a field:

```javascript
use('WebShop');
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
use('WebShop');
db.Customer.find({ CityID: 9 }, { _id: 0, FirstName: 1, LastName: 1 });   // NEW: _id: 0
```

Result:

| FirstName | LastName |
|---|---|
| Gustavo | Achong |
| Frances | Adams |

`0` excludes a field, and every other field is returned:

```javascript
use('WebShop');
db.Customer.find({ CityID: 9 }, { _id: 0, Email: 0, PhoneNumber: 0 });    // NEW: exclusion
```

Result:

| IDCustomer | FirstName | LastName | CityID |
|---:|---|---|---:|
| 1 | Gustavo | Achong | 9 |
| 6 | Frances | Adams | 9 |

A projection is either a list of fields to include or a list of fields to exclude. `_id` is the only field that can be excluded in an inclusion projection; mixing `1` and `0` on other fields is an error:

```javascript
use('WebShop');
db.Customer.find({ CityID: 9 }, { FirstName: 1, Email: 0 });
```

```text
MongoServerError: Cannot do exclusion on field Email in inclusion projection
```

## 4.6 Case and data types: no error, no documents

Section 3.3 warned that MongoDB does not check field names or types on insert. Each of these three queries looks for the Adams family or the Milano customers.

**Predict:** in SQL Server, a wrong column name is an error. What does MongoDB do?

```javascript
use('WebShop');
db.Customer.find({ LastName: 'adams' });      // value in the wrong letter case
```

```javascript
use('WebShop');
db.Customer.find({ Lastname: 'Adams' });      // field name in the wrong letter case
```

```javascript
use('WebShop');
db.Customer.find({ CityID: '9' });            // the text '9' instead of the number 9
```

Result of all three: an empty list `[]` — **no documents and no error**.

Compare this with SQL Server. In `AdventureWorksENG`, all three versions work: `WHERE Lastname = 'adams'` finds the Adams customers (the collation `Croatian_CI_AS` ignores letter case in column names and values), and `WHERE CityID = '9'` converts the text to a number. A column name that really does not exist is a compile error. MongoDB compares field names, text and types **exactly**: `Lastname` is a different field (which no document has), `'adams'` is a different string, and the string `'9'` is not equal to the number `9`.

When a MongoDB query returns nothing, check the field name, the letter case and the data type before you conclude that the data is not there.

## 4.7 Sorting and limiting

`find` returns a **cursor** — a pointer to the result that you can process further before reading it. `sort` and `limit` are two operations on a cursor:

```javascript
use('WebShop');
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

## 4.8 SQL and MongoDB side by side

| SQL | MongoDB |
|---|---|
| `SELECT * FROM Customer` | `db.Customer.find({})` |
| `SELECT * FROM Customer WHERE CityID = 9` | `db.Customer.find({ CityID: 9 })` |
| `... WHERE LastName = 'Adams' AND CityID = 9` | `db.Customer.find({ LastName: 'Adams', CityID: 9 })` |
| `... WHERE CityID IN (3, 9)` | `db.Customer.find({ CityID: { $in: [3, 9] } })` |
| `... WHERE LastName = 'Adams' OR CityID = 3` | `db.Customer.find({ $or: [ { LastName: 'Adams' }, { CityID: 3 } ] })` |
| `SELECT FirstName, LastName FROM ...` | `db.Customer.find({ ... }, { _id: 0, FirstName: 1, LastName: 1 })` |
| `SELECT TOP 3 ... ORDER BY LastName` | `db.Customer.find({ ... }).sort({ LastName: 1 }).limit(3)` |

## 4.9 Check your understanding

1. What are the two arguments of `find`, and which SQL clauses do they correspond to?
2. What is the difference between `find` and `findOne`?
3. Why does `db.Customer.find({ CityID: 9 }, { FirstName: 1 })` also return `_id`?
4. Which customers does `db.Customer.find({ CityID: { $exists: true } })` return?
5. `db.Customer.find({ cityID: 9 })` returns nothing. Why?

<details>
<summary>Show answers</summary>

1. The filter (`WHERE`) and the projection (the column list in `SELECT`).
2. `find` returns a cursor over all matching documents; `findOne` returns one matching document, or `null` if none matches. When several match, which one it returns is not defined.
3. `_id` is always included unless the projection excludes it with `_id: 0`.
4. The eight customers that have a `CityID` field — everyone except Ivan Horvat.
5. Field names are case-sensitive. No document has a field called `cityID`, so no document matches — and MongoDB reports no error.

</details>

---

# Section 5 – Updating Documents

## 5.1 updateOne with $set

`updateOne` takes a filter and an **update document**. The `$set` operator lists the fields to change:

```javascript
use('WebShop');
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

## 5.2 updateOne changes only one match

Two customers are named Adams, and the filter below matches both.

**Predict:** how many documents does `updateOne` change — and which one?

```javascript
use('WebShop');
db.Customer.updateOne(
    { LastName: 'Adams' },
    { $set: { Newsletter: false } } // NEW: a field the document does not have yet
);
```

Result: `matchedCount: 1`, `modifiedCount: 1`. `updateOne` stops after the first document it finds. Look at both customers:

```javascript
use('WebShop');
db.Customer.find({ LastName: 'Adams' }, { _id: 0, FirstName: 1, LastName: 1, Newsletter: 1 });
```

One possible result:

```javascript
[
  { FirstName: 'Frances', LastName: 'Adams', Newsletter: false },
  { FirstName: 'Carla', LastName: 'Adams' }
]
```

Two things are new here:

- `updateOne` changed **one** of the two — here, Frances. As with `findOne` (Section 4.4), you cannot rely on which one; on another run it could be Carla. It is like `UPDATE TOP (1)` in SQL Server, which also changes an arbitrary matching row.
- `$set` on a field that does not exist **adds** the field. One customer now has a `Newsletter` field; the other does not. There was no `ALTER TABLE`.

To change exactly one particular document, filter on a field that identifies it uniquely, such as `IDCustomer`. (The rest of the lab works whichever Adams got the field.)

## 5.3 updateMany

`updateMany` changes every matching document. All customers in Croatian cities (`CityID` 1–5) subscribe to the newsletter:

```javascript
use('WebShop');
db.Customer.updateMany(             // NEW
    { CityID: { $in: [1, 2, 3, 4, 5] } },
    { $set: { Newsletter: true } }
);
```

Result: `matchedCount: 4`, `modifiedCount: 4` — Kim Abercrombie (now in Zagreb), Humberto Acevedo (Split), Pilar Ackerman (Osijek), and Margaret Smith (Pula). Ivan Horvat has no `CityID`, so `$in` does not match him.

## 5.4 Removing a field with $unset

`$set` adds or changes fields; **`$unset`** removes them. Customer 1, Gustavo Achong, no longer wants his phone number stored:

```javascript
use('WebShop');
db.Customer.updateOne(
    { IDCustomer: 1 },
    { $unset: { PhoneNumber: '' } } // NEW: remove the field
);
```

Result: `matchedCount: 1`, `modifiedCount: 1`. The value after the field name (`''`) is ignored — only the name matters.

```javascript
use('WebShop');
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

## 5.5 Forgetting $set

The update document must contain update operators such as `$set`. Without one, `updateOne` stops with an error:

```javascript
use('WebShop');
db.Customer.updateOne(
    { IDCustomer: 3 },
    { CityID: 2 }                   // no $set
);
```

```text
MongoInvalidArgumentError: Update document requires atomic operators
```

The error protects you: a document without operators would mean "replace the whole document with `{ CityID: 2 }`", and Kim Abercrombie would lose her name and e-mail address.

## 5.6 Check your understanding

1. What do `matchedCount` and `modifiedCount` report, and when do they differ?
2. A filter matches five documents. How many does `updateOne` change? And `updateMany`?
3. What does `$set` do with a field the document does not have?
4. What is the difference between `{ $unset: { Email: '' } }` and `{ $set: { Email: null } }`?

<details>
<summary>Show answers</summary>

1. How many documents matched the filter and how many actually changed. They differ when a matched document already has the new values.
2. `updateOne` changes one of them — which one is not defined; `updateMany` changes all five.
3. It adds the field to the document.
4. `$unset` removes the field from the document; `$set` with `null` keeps the field and stores `null` in it.

</details>

---

# Section 6 – Designing Documents: Embedding or Referencing

So far, `Customer` has looked like a table: one document per row, with `CityID` as a reference. That is a good bridge from SQL Server — but it is not the only way, and often not the best way, to model data in MongoDB. This section tries the other way.

## 6.1 The question

The customer page of the web shop shows a customer together with their city and country, and it is opened thousands of times a day. Look at Gustavo Achong as he is stored now:

```javascript
use('WebShop');
db.Customer.findOne({ IDCustomer: 1 }, { _id: 0, FirstName: 1, LastName: 1, CityID: 1 });
```

Result:

```javascript
{ FirstName: 'Gustavo', LastName: 'Achong', CityID: 9 }
```

The document says only "city 9". To show *Milano, Italy*, the application needs two more reads — the city and the state — or a join in the database (Part D). Every page view pays for that.

## 6.2 An embedded design

Store the customers with the city — and its state — **inside** the customer document. A separate collection, `CustomerProfile`, keeps `Customer` unchanged for the rest of the lab:

```javascript
use('WebShop');
db.CustomerProfile.insertMany([
    { IDCustomer: 1, FirstName: 'Gustavo',   LastName: 'Achong', City: { Name: 'Milano', State: { Name: 'Italy' } } },    // NEW: embedded documents
    { IDCustomer: 2, FirstName: 'Catherine', LastName: 'Abel',   City: { Name: 'Venice', State: { Name: 'Italy' } } },
    { IDCustomer: 6, FirstName: 'Frances',   LastName: 'Adams',  City: { Name: 'Milano', State: { Name: 'Italy' } } },
    { IDCustomer: 8, FirstName: 'Carla',     LastName: 'Adams',  City: { Name: 'Berlin', State: { Name: 'Germany' } } }
]);
```

`City` is a document inside the customer, and `State` is a document inside the city. Read Gustavo again:

```javascript
use('WebShop');
db.CustomerProfile.findOne({ IDCustomer: 1 }, { _id: 0 });
```

Result:

```javascript
{
  IDCustomer: 1,
  FirstName: 'Gustavo',
  LastName: 'Achong',
  City: { Name: 'Milano', State: { Name: 'Italy' } }
}
```

One read returns everything the customer page needs — no second read, no join.

## 6.3 Dot notation: querying embedded fields

*Which customers live in Italy?* A field inside an embedded document is named with a **dot**, from the outside in — `City.State.Name` — and the name must be in quotes:

```javascript
use('WebShop');
db.CustomerProfile.find(
    { 'City.State.Name': 'Italy' },                          // NEW: dot notation
    { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 }
);
```

Result:

```javascript
[
  { FirstName: 'Gustavo',   LastName: 'Achong', City: { Name: 'Milano' } },
  { FirstName: 'Catherine', LastName: 'Abel',   City: { Name: 'Venice' } },
  { FirstName: 'Frances',   LastName: 'Adams',  City: { Name: 'Milano' } }
]
```

Without the quotes, `City.State.Name: 'Italy'` is a JavaScript syntax error. In the reference design, the same question needs the `City` and `State` collections.

## 6.4 The other side: a city changes its name

The shop decides to use the English name of Milano: *Milan*.

**Predict:** how many documents must change in the reference design, and how many in the embedded design?

In the reference design, the name is stored once. One update of one document would be enough (do not run it — the rest of the lab uses *Milano*):

```javascript
db.City.updateOne({ IDCity: 9 }, { $set: { Name: 'Milan' } });
```

In the embedded design, every customer from Milano carries a copy of the name:

```javascript
use('WebShop');
db.CustomerProfile.updateMany(
    { 'City.Name': 'Milano' },
    { $set: { 'City.Name': 'Milan' } }        // NEW: $set on an embedded field
);
```

Result: `matchedCount: 2`, `modifiedCount: 2` — Gustavo Achong and Frances Adams.

Here only two documents change. In the full `AdventureWorksENG`, a city can have hundreds of customers, and every copy must be found and updated. A program that updates only some of them leaves the data contradicting itself. Each document is updated atomically, but `updateMany` as a whole is not: if it stops halfway, some customers say *Milan* and others *Milano* — unless the update runs in a multi-document transaction (Section 9.2).

## 6.5 Choosing the design

You have now tried both designs on the same customer:

![Embedded document or reference: on the left, the Customer document contains a City document, which contains a State document — one read returns everything, but the city is repeated in every customer. On the right, the Customer document holds CityID 9, which points to the City document with IDCity 9 — the city is stored once, but showing it needs a second read or a $lookup, and MongoDB does not check the reference](../images/lab12/embedding-vs-reference.svg)

| | Embedding | Referencing |
|---|---|---|
| **Data duplication** | The city is copied into every customer | The city is stored once |
| **Reading data together** | One read, no join | Several reads or a `$lookup` |
| **Changing shared data** | Every copy must be updated | One update |
| **Consistency** | Copies can drift apart if one is missed | One copy; but nothing checks that a reference points to an existing document |
| **Atomicity** | The customer with its city is one document, so any change to it is atomic | A change to several documents is atomic only in a multi-document transaction |
| **Fits when** | Data is read together, belongs to one parent, and rarely changes on its own | Data is shared by many documents, changes on its own, or grows without limit |

Neither design is always better. A document database is designed from the **access patterns** of the application — the questions it asks most often:

- Which data does the application read together? Data read together is a candidate for embedding.
- How often does each part change, and is it shared? Shared data that changes is a candidate for a reference.
- Can the related data grow without limit? A document has a maximum size of 16 MB, so all invoices of a customer over many years belong in their own collection, not in an array inside the customer.

Designs often combine both: the customer embeds the city **name**, which the customer page needs, and also keeps `CityID` as a reference to the full city document. A relational design starts from the data and normalizes it; a document design starts from the questions.

## 6.6 Check your understanding

1. Why does the customer page need only one read in the embedded design?
2. Write a filter that finds the `CustomerProfile` documents of customers in Germany. Why must the field name be in quotes?
3. A city is renamed. Why is this a bigger change in the embedded design, and what can go wrong?
4. Invoice items are always read with their invoice and never change on their own. Embed or reference?
5. Every customer has thousands of invoices over the years. Embed the invoices in the customer document, or keep them in their own collection?

<details>
<summary>Show answers</summary>

1. The city and the state are stored inside the customer document, so the document already holds everything the page shows.
2. `{ 'City.State.Name': 'Germany' }`. Without quotes, JavaScript reads the dots as property access and reports a syntax error.
3. The city name is copied into every customer of that city, so every copy must be updated. If one is missed — or `updateMany` stops halfway — the copies contradict each other.
4. Embed. The items are read together with the invoice, so one read returns everything, and nothing else refers to them.
5. Their own collection, with a reference to the customer. The invoices grow without limit (a document is limited to 16 MB), and they are often read on their own.

</details>

---

# Section 7 – Deleting Documents

## 7.1 deleteOne and deleteMany

`deleteOne` deletes one document. Like `updateOne` (Section 5.2), it takes the first document it finds, so give it a filter that matches exactly one — here, customer 6, Frances Adams:

```javascript
use('WebShop');
db.Customer.deleteOne({ IDCustomer: 6 });         // NEW
```

Result:

```javascript
{ acknowledged: true, deletedCount: 1 }
```

Frances is deleted; Carla Adams stays.

`deleteMany` deletes every matching document. Remove all newsletter subscribers:

```javascript
use('WebShop');
db.Customer.deleteMany({ Newsletter: true });     // NEW
```

Result: `deletedCount: 4`. Four customers remain:

```javascript
use('WebShop');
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

## 7.2 Dropping a collection and a database

`drop` removes the whole collection, with its indexes — the counterpart of `DROP TABLE`:

```javascript
use('WebShop');
db.Customer.drop();                               // NEW
```

Result: `true`.

`dropDatabase` removes the database that `use` chose, with all its collections — including `CustomerProfile` from Section 6 — the counterpart of `DROP DATABASE`:

```javascript
use('WebShop');
db.dropDatabase();                                // NEW
```

Result:

```javascript
{ ok: 1, dropped: 'WebShop' }
```

There is no confirmation and no undo. Make sure `use` chose the right database.

## 7.3 Check your understanding

1. A filter matches three documents. How many does `deleteOne` delete?
2. What is the difference between `db.Customer.deleteMany({})` and `db.Customer.drop()`?

<details>
<summary>Show answers</summary>

1. One of them. Which one is not defined, so use a filter that matches exactly one document.
2. `deleteMany({})` deletes all documents but keeps the (empty) collection; `drop()` removes the collection itself.

</details>

---

# 🟧 Part C – The Bigger Picture

You have worked with one document database. Part C explains where it comes from: why NoSQL databases exist, which kinds there are, and what they promise compared to SQL Server. It has no code.

# Section 8 – Why NoSQL?

## 8.1 The 3V

A relational database is built for **structured** data with a known shape: every invoice has a date, a customer and items, and the schema says so in advance. Many modern applications produce data that does not fit this picture. Three properties, often called the **3V**, describe it:

| V | Meaning | Example |
|---|---|---|
| **Volume** | Very large amounts of data | Billions of click events from a web shop |
| **Velocity** | Data is created and must be processed very quickly | Sensor readings arriving every second |
| **Variety** | Data is incomplete, unstructured or semi-structured; its shape differs from record to record | Product descriptions where a bicycle, a jersey and a bottle each have different attributes |

Variety is the property that matters most for this lab, and you have already met it: the product catalog in Section 1. If every record can have a different shape, a fixed schema becomes an obstacle: every new attribute means an `ALTER TABLE` and a migration script.

**NoSQL** ("not only SQL") is the common name for databases that store data in a non-tabular way, so they can handle the 3V more easily.

## 8.2 Four families of NoSQL databases

| Family | How data is stored | The question it answers best | Examples |
|---|---|---|---|
| **Key-value** | A key and a value; the database knows nothing about the value | "Give me the value for this key — fast." | Redis, Amazon DynamoDB, Riak |
| **Document** | Documents (JSON-like) with named fields and typed values | "Give me this record with everything that belongs to it." | MongoDB |
| **Graph** | Nodes and the relationships between them | "How is this connected to that?" | Neo4j, Amazon Neptune |
| **Column-oriented** | The values of one column stored together, or rows whose columns differ from row to row | "Summarize one column over millions of rows." / "Store huge amounts of data across many servers." | Apache Cassandra, Apache HBase, ClickHouse |

![Four families of NoSQL databases: key-value, document, graph and column-oriented, each shown with AdventureWorksENG data and the question it answers best](../images/lab12/nosql-families.svg)

The document family is the most widely used, because a document can hold data of almost any shape — it is the one you use in this lab. Additional Reading A–D shows the other three families with data you know from `AdventureWorksENG`, and how they work together in one system.

## 8.3 Check your understanding

1. Which of the 3V makes a fixed schema an obstacle, and why?
2. Which NoSQL family would you choose for storing user sessions that are always read by a session ID?
3. A bank needs to store account balances. Relational or NoSQL — and why?

<details>
<summary>Show answers</summary>

1. Variety. When every record can have a different shape, a fixed schema needs to change for every new attribute.
2. Key-value. Every read goes through one key, and no complex queries are needed.
3. Relational. Balances need data integrity and transactions — a transfer must never be half-done (Lab 9).

</details>

---

# Section 9 – ACID and BASE

## 9.1 ACID — a reminder

In [Lab 9](lab09-transactions.md) you met the four promises of a relational transaction:

| Property | Promise |
|---|---|
| **Atomicity** | All statements of the transaction succeed, or none do |
| **Consistency** | After the transaction, the data satisfies all defined rules — the constraints and the business rules |
| **Isolation** | Concurrent transactions do not see each other's unfinished work |
| **Durability** | Committed data survives a crash |

## 9.2 BASE

A relational database usually runs on one server; when it becomes too slow, it gets a stronger one (*scaling up*). Many NoSQL databases instead spread the data over **several servers** (*scaling out*) and keep **copies** of it — and copies raise a new question: what happens when one copy has received a write and another has not yet? Many NoSQL databases answer with a different acronym, **BASE**:

| Property | Meaning |
|---|---|
| **Basically Available** | The system tries to answer requests even when some servers fail or are out of step — the answer may be slightly out of date. This is a design goal, not a guarantee: a system that has lost too many servers is still unavailable |
| **Soft state** | The data on a server can change even without new writes, because copies on other servers are still being synchronized |
| **Eventual consistency** | When the writes stop, all copies eventually become the same |

ACID stresses **consistency** (better to refuse a request than to return a wrong answer); BASE stresses **availability** (better to return a slightly old answer than none at all). They are two emphases, not two boxes that every database falls into.

> [!IMPORTANT]
> "NoSQL = faster, but without transactions" is too simple. MongoDB:
> - keeps copies of the data on several servers (**replication** — a *replica set*), and can split the data across servers (**sharding**);
> - writes a single document **atomically**, always;
> - supports **multi-document transactions** with ACID guarantees, like `BEGIN TRAN` … `COMMIT` in [Lab 9](lab09-transactions.md).
>
> Additional Reading E and F explain scaling, replication, sharding and MongoDB's consistency settings in detail.

## 9.3 Relational and document databases side by side

| | Relational database | Document database (MongoDB) |
|---|---|---|
| **Data model** | Tables with rows and columns | Collections with documents |
| **Schema** | Strictly defined in advance | Flexible by default — each document can have different fields; optional schema validation |
| **Scaling** | Most often vertical; horizontal is possible | Horizontal is built in (replica sets, sharding); vertical is possible |
| **ACID transactions** | Yes | Yes — single-document writes are always atomic, and multi-document transactions are supported; many document designs need them rarely, because related data is embedded in one document |
| **Joins** | Central to querying (`JOIN`) | Supported (`$lookup`), but often avoided by embedding related data |
| **Indexes** | Yes | Yes |
| **Language** | SQL (a standard) | No standard; each database has its own API (MongoDB Query API) |
| **Mapping to application objects** | Needs mapping code or an ORM | A document maps directly to an object in the application code |

## 9.4 Check your understanding

1. What does "eventual consistency" promise, and what does it not promise?
2. Why does BASE only make sense when data is copied to several servers?
3. Does MongoDB support transactions?

<details>
<summary>Show answers</summary>

1. It promises that all copies of the data become the same once writes stop. It does not promise that every read returns the latest write.
2. With one server there is only one copy, so there is nothing to be "eventually" consistent with. Soft state and eventual consistency describe copies that are temporarily different.
3. Yes. A write to a single document is always atomic, and since version 4.0 MongoDB also supports multi-document ACID transactions. Not every NoSQL database offers this.

</details>

---

# 🟨 Part D – The Aggregation Pipeline

Part D starts with fresh data and runs in order: it groups the customers, joins them with their cities, and saves the result.

# Section 10 – The Aggregation Pipeline: $match and $group

## 10.1 Reload the data

Part B ended by dropping the database. Load the data again: run the block from [Step 5](#step-5--load-the-data) in *Before you start*. Then add Ivan Horvat, the customer without a city:

```javascript
use('WebShop');
db.Customer.insertOne(
    { IDCustomer: 19978, FirstName: 'Ivan', LastName: 'Horvat', Email: 'ivan.horvat@example.com' }
);
```

Kim Abercrombie is back in Pula (`CityID: 3`), as in `AdventureWorksENG`, and all eight customers are back — with Frances Adams and without the newsletter fields.

## 10.2 The aggregation pipeline

`find` reads one collection and returns its documents as they are. To group, join or reshape documents, MongoDB has the **aggregation pipeline**. `aggregate` takes an array of **stages**. Each stage receives the documents from the previous stage, transforms them, and passes the result on — like the logical processing order of a `SELECT` (`FROM` → `WHERE` → `GROUP BY` → `SELECT`), except that you write the stages in the order they run:

```mermaid
flowchart LR
    A[(Customer)] --> B["stage 1"] --> C["stage 2"] --> D["…"] --> E[result]
```

Section 10.3 builds a pipeline that groups; Sections 11–13 build pipelines that join collections and save the result.

## 10.3 Grouping: $match and $group

*How many customers live in each city?* In [Lab 11](lab11-grouping-and-window-functions.md), you would write:

```sql
SELECT CityID, COUNT(*) AS CustomerCount
FROM Customer
WHERE CityID IS NOT NULL
GROUP BY CityID;
```

`find` can filter, but it cannot group. The pipeline needs two stages:

```mermaid
flowchart LR
    A[(Customer)] --> B["$match<br/>like WHERE"] --> C["$group<br/>like GROUP BY"] --> D[result]
```

### $match: filtering in the pipeline

```javascript
use('WebShop');
db.Customer.aggregate([             // NEW: aggregation pipeline
    {
        $match: { CityID: { $ne: null } }   // NEW: WHERE CityID IS NOT NULL
    }
]);
```

Result: 8 documents — every customer except Ivan Horvat.

`$match` takes the same filter as `find` (Section 4). `{ $ne: null }` matches the documents in which the field exists and is not `null` — the counterpart of `IS NOT NULL`, whether the value is missing or stored as `null`.

### $group: grouping and counting

Add a second stage. It receives the eight documents from `$match`:

```javascript
use('WebShop');
db.Customer.aggregate([
    {
        $match: { CityID: { $ne: null } }
    },
    {
        $group: {                       // NEW
            _id: '$CityID',             // the grouping key: GROUP BY CityID
            CustomerCount: { $sum: 1 }  // COUNT(*): add 1 for every document
        }
    }
]);
```

Result — six groups, in any order (`$group` does not sort, just as `GROUP BY` does not):

```javascript
[
  { _id: 9,  CustomerCount: 2 },
  { _id: 13, CustomerCount: 1 },
  { _id: 3,  CustomerCount: 2 },
  { _id: 5,  CustomerCount: 1 },
  { _id: 2,  CustomerCount: 1 },
  { _id: 6,  CustomerCount: 1 }
]
```

| SQL | Pipeline |
|---|---|
| `WHERE CityID IS NOT NULL` | `{ $match: { CityID: { $ne: null } } }` |
| `GROUP BY CityID` | `$group: { _id: '$CityID', ... }` |
| `COUNT(*) AS CustomerCount` | `CustomerCount: { $sum: 1 }` |

- **`_id` in `$group` is the grouping key**, not a document ID. Every output document has a different `_id` — one per city.
- **`'$CityID'`** with a `$` means "the value of the field `CityID`". Without the `$`, every document would get the same text `'CityID'` as its key — and fall into one group.
- **`$sum: 1`** adds 1 for every document in the group, so it counts. `$sum: '$Quantity'` would add up the values of a field; `$avg`, `$min` and `$max` work the same way.

## 10.4 Check your understanding

1. What does each stage of a pipeline receive, and what does it pass on?
2. Which stage corresponds to `WHERE`, and which to `GROUP BY`?
3. What does `_id` mean inside `$group`?
4. Why does `{ $sum: 1 }` count the documents?
5. What would the result contain without the `$match` stage?

<details>
<summary>Show answers</summary>

1. The documents that the previous stage produced (the first stage gets the collection). It passes its own result on to the next stage.
2. `$match` corresponds to `WHERE`, `$group` to `GROUP BY`.
3. The grouping key: the field (or expression) whose values define the groups. One output document is produced per distinct value.
4. It adds 1 for every document that falls into the group.
5. One more group, `{ _id: null, CustomerCount: 1 }`: Ivan Horvat has no `CityID`, and documents without the field are grouped under `null` — just as `GROUP BY` puts all `NULL` values into one group (Lab 11).

</details>

---

# Section 11 – $lookup: Joining Two Collections

## 11.1 The question

Show every customer together with the name of their city. In SQL Server:

```sql
SELECT cu.FirstName, cu.LastName, c.Name AS City
FROM Customer cu
JOIN City c ON c.IDCity = cu.CityID;
```

The aggregation pipeline from Section 10.2 can also join collections. This query needs three stages:

```mermaid
flowchart LR
    A[(Customer)] --> B["$lookup<br/>add the city"] --> C["$unwind<br/>array → object"] --> D["$project<br/>choose fields"] --> E[result]
```

This section uses one stage, `$lookup`. Section 12 adds the other two. MongoDB has further stages for combining data, such as `$graphLookup` (recursive joins) and `$facet` (several pipelines over the same input) — see Additional Reading L and M.

## 11.2 Demo: customers with their city

**Predict:** Ivan Horvat has no `CityID`. Will he be in the result?

```javascript
use('WebShop');
db.Customer.aggregate([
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

![How $lookup joins two collections. Before: the Customer document holds CityID 9, the localField, which matches IDCity 9, the foreignField, in the City document. After $lookup: the customer has a new field City, named by as, an array with a copy of the matching city. Without a match, as for Ivan Horvat, the array is empty](../images/lab12/lookup-result.svg)

Three things differ from a SQL `JOIN`:

- **The result is always an array**, even when exactly one city matches. `$lookup` does not know that a customer has only one city.
- **Every customer is in the result** — also Ivan Horvat, whose array is empty. `$lookup` behaves like a `LEFT JOIN`, not an `INNER JOIN`.
- **The joined document is embedded**, not spread into columns. `$lookup` turns a reference into an embedded document for the duration of the query — the shape that Section 6 stored permanently.

## 11.3 Check your understanding

1. What do `from`, `localField`, `foreignField`, and `as` specify?
2. Why is the `City` field an array, although every customer has at most one city?
3. Which SQL join does a `$lookup` on its own correspond to: `INNER` or `LEFT`?

<details>
<summary>Show answers</summary>

1. The collection to join, the field in the current collection, the field in the joined collection, and the name of the new field that receives the matches.
2. `$lookup` always returns all matches as an array; it does not know how many there can be.
3. `LEFT JOIN`. Every input document is in the result; documents without a match get an empty array.

</details>

---

# Section 12 – $unwind and $project: Shaping the Result

## 12.1 $unwind: from an array to an object

`$unwind` takes an array field and outputs **one document per array element**, with the element in place of the array. Add it after `$lookup`.

**Predict:** Ivan Horvat's `City` array is empty. How many documents come out?

```javascript
use('WebShop');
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

## 12.2 Keeping unmatched documents: preserveNullAndEmptyArrays

To keep customers without a city, write `$unwind` in its longer form and set `preserveNullAndEmptyArrays`:

```javascript
use('WebShop');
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

## 12.3 $project: choosing the fields

`$project` is the projection from Section 4.5 as a pipeline stage. A field inside an embedded document is named with a dot — `'City.Name'` — and the name must be in quotes:

```javascript
use('WebShop');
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
            'City.Name': 1          // a field inside the embedded document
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

This is the SQL query from Section 11.1. The city name is still inside a small `City` object. To get a flat field, give the new field a name and take its value from `'$City.Name'`:

```javascript
use('WebShop');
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

## 12.4 Check your understanding

1. What does `$unwind` do with a document whose array has three elements? And with one whose array is empty?
2. Why does Ivan Horvat disappear after `$unwind: '$City'`?
3. What is the difference between `'City.Name': 1` and `CityName: '$City.Name'` in `$project`?

<details>
<summary>Show answers</summary>

1. It outputs three documents, one per element. A document with an empty array produces no output — unless `preserveNullAndEmptyArrays` is `true`.
2. His `City` array is empty, so `$unwind` has no element to output for him.
3. `'City.Name': 1` keeps the field in its place, inside the `City` object. `CityName: '$City.Name'` creates a new top-level field and copies the value into it.

</details>

---

# Section 13 – $merge: Saving the Result

## 13.1 Save the result into a collection

`$merge` writes the documents that reach it into a collection — the counterpart of `SELECT ... INTO` or `INSERT ... SELECT`. It must be the **last** stage. Save all customers, with or without a city:

```javascript
use('WebShop');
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
use('WebShop');
db.CustomerWithCity.find({}, { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 });
```

Result: 9 documents — eight customers with a `City` object, and Ivan Horvat without one.

**Predict:** you run the `$merge` block a second time. Does the collection now hold 18 documents?

`$merge` matches documents on `_id`. Each saved document kept the `_id` of its customer, so the second run finds every document already there and replaces it with the same content. The collection still holds 9 documents.

`$merge` replaces and inserts only the documents that reach it — it never removes documents from the target. Additional Reading K shows what that means when the pipeline changes, and how `$out` replaces a whole collection instead.

## 13.2 Check your understanding

1. Where in the pipeline must `$merge` be?
2. On which field does `$merge` decide whether a document is "matched"?

<details>
<summary>Show answers</summary>

1. Last.
2. `_id`, by default.

</details>

---

# Section 14 – Common Mistakes and Final Review

## 14.1 Common mistakes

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
| `findOne` / `updateOne` / `deleteOne` with a filter that matches several documents | One of the matches is returned, changed or deleted — which one is not defined | Filter on a unique field, or use `find` / `updateMany` / `deleteMany` |
| A dotted field name without quotes (`City.Name: 'Milano'`) | JavaScript syntax error | Write `'City.Name'` |
| Embedding shared data that changes, or a list that grows without limit | Many copies to update, or documents that keep growing | Use a reference |
| Forgetting `$` in `$unwind: 'City'` | Error — `$unwind` needs a field path that starts with `$` | Write `'$City'` |
| Expecting `$lookup` + `$unwind` to keep unmatched documents | Documents without a match disappear | Use `preserveNullAndEmptyArrays: true` |
| Rerunning a `$merge` pipeline and expecting the target to equal the result | Old documents remain | Drop the target first, or use `$out` (Additional Reading K) |

## 14.2 MongoDB or SQL Server?

| A relational database is usually the better fit when… | A document database is usually the better fit when… |
|---|---|
| the data is structured and its shape is known | the data is semi-structured, or its shape changes often |
| many entities are related to each other and are queried in many different combinations | the application mostly reads and writes one record together with its related data |
| integrity rules must be enforced by the database (money, stock, invoices) | the data model should follow the objects of the application closely |
| you need complex queries and joins in SQL | the data volume or the write load needs to be spread over many servers |

These are tendencies, not rules: both kinds of database offer indexes, transactions and joins, and both can scale. There is no single solution for every need. Many systems use **both**: a relational database for orders and payments, and a document database for the product catalog or user activity.

## 14.3 Final questions

1. A web shop wants to store product descriptions whose attributes differ from product to product. Why is a document database a good fit, and what does the application have to take care of?
2. In SQL Server, `Customer.CityID` is a foreign key. What is its counterpart in MongoDB, and what is missing?
3. How do you write `SELECT FirstName, LastName FROM Customer WHERE CityID = 3` in MongoDB?
4. Which pipeline is the counterpart of `Customer LEFT JOIN City`?
5. Back to the question from the start of the lab: if MongoDB supports indexes, transactions, filtering, grouping and joins, why would we choose it over SQL Server?

<details>
<summary>Show answers</summary>

1. Each product can be a document with its own fields, with no schema changes when a new attribute appears. Unless schema validation is set up, the application must make sure that all programs use the same field names and data types, because MongoDB does not check them.
2. A reference — a `CityID` field that holds the city's `IDCity`. MongoDB does not enforce it: a missing or wrong city is not detected.
3. `db.Customer.find({ CityID: 3 }, { _id: 0, FirstName: 1, LastName: 1 })`.
4. `$lookup` on `City`, followed by `$unwind` with `preserveNullAndEmptyArrays: true`.
5. Not for the features — both have them — but for the **data model**. MongoDB fits when the application reads and writes whole objects, when their shape differs or changes often, and when the data must be spread over many servers: a document can be designed around the application's access patterns, with related data embedded, so that one read and one atomic write are enough. SQL Server fits when many entities are related in many ways, when the same data is queried in many different combinations, and when the database must enforce the integrity rules. The choice is a design decision about the data, not a ranking of products.

</details>

---

# Key takeaways

- **Collection, document, field, `_id`** are the MongoDB counterparts of table, row, column, primary key. MongoDB adds an `ObjectId` `_id` to every document that does not have one. Only `_id` is unique by default; a business key such as `IDCustomer` is an ordinary field.
- **A flexible schema by default.** A document can have any fields unless schema validation is set up, and a wrong field name, letter case or data type returns no documents instead of an error.
- **Design from the access patterns.** Embed what is read together and belongs to one parent; reference what is shared, changes on its own, or grows without limit. Dot notation reaches into embedded documents.
- **CRUD:** `insertOne` / `insertMany`, `find` / `findOne` (filter + projection), `updateOne` / `updateMany` with `$set` and `$unset`, `deleteOne` / `deleteMany`, `drop`, `dropDatabase`. The `...One` methods act on one matching document — which one is not defined unless the filter is unique.
- **NoSQL databases answer the 3V** — volume, velocity, and above all variety. There are four families: document, key-value, column-oriented, and graph.
- **ACID and BASE are emphases, not two camps.** BASE stresses availability across copies that become consistent eventually. MongoDB replicates and shards data, writes one document atomically, and supports multi-document transactions.
- **The aggregation pipeline** passes documents from stage to stage: `$match` is `WHERE`, `$group` is `GROUP BY` with `_id` as the grouping key and `$sum: 1` as `COUNT(*)`.
- **`$lookup` joins like a `LEFT JOIN`** and returns the matches as an array.
- **`$unwind` turns the array into an object** and drops documents with an empty array (`INNER JOIN`) — unless `preserveNullAndEmptyArrays: true` (`LEFT JOIN`).
- **`$merge` saves the result into a collection,** matching on `_id`: it replaces and inserts, but never deletes.

Back to the opening question: the choice is not about features, which both databases have, but about the data model. MongoDB stores whole objects shaped by how the application uses them — and leaves the design of the documents, and the rules SQL Server would enforce, to you.

---

## Additional practice

Exercises for this lab are in [MongoDB Exercises](../exercises/lab12-mongodb.md).

---

# Additional Reading

The following topics extend the lab. Some exercises use Sections J and K and point to them. The code in Sections G–K runs on the data from Part D, in the order shown, after the end of the lab.

## A. Key-value databases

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

### Check your understanding

1. A web shop keeps shopping carts in a key-value database under the key `cart:<customer>`. Why can't it answer "which carts contain product 712?"

<details>
<summary>Show answers</summary>

1. The database knows only keys. The value is opaque to it, so the question would mean reading every cart and looking inside it.

</details>

## B. Graph databases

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

### Check your understanding

1. A social network asks: "Which people are connected to this user by at most three friendships?" Which family fits best, and why is the question hard in SQL?

<details>
<summary>Show answers</summary>

1. Graph. The question follows relationships for an unknown number of steps (`[*1..3]`). In SQL, every step is another `JOIN`, and a variable number of steps needs a recursive query.

</details>

## C. Column-oriented databases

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

### Check your understanding

1. A report sums `TotalPrice` over 500 million invoice items. Row store or column store — and why?
2. Is every "column" database a NoSQL database with flexible columns?

<details>
<summary>Show answers</summary>

1. Column store. It reads only the `TotalPrice` column, and similar values compress well; a row store reads every page with all columns.
2. No. Column-oriented *storage* (ClickHouse, SQL Server columnstore indexes) stores each column's values together. *Wide-column* databases (Cassandra, HBase) give each row its own set of columns. The same word names two different ideas.

</details>

## D. One shop, four databases

A real system rarely chooses one database. Imagine the AdventureWorks web shop:

| Part of the shop | Question the data must answer | Database | Why |
|---|---|---|---|
| Shopping cart, login session | "Give me cart `cart:70` — now." | Key-value (Redis) | Read by key only, many times per second; may expire |
| Product catalog | "Show product 712 with all its attributes." | Document (MongoDB) | Bicycles, jerseys and bottles have different attributes |
| Orders, invoices, payments | "Record this invoice and its items — all or nothing." | Relational (SQL Server) | Integrity rules and transactions (Labs 7–10) |
| "Customers who bought this also bought…" | "How are these customers and products connected?" | Graph (Neo4j) | The question follows relationships, step by step |
| Sales reports over years of data | "Total revenue per month, over all invoices." | Column-oriented storage | Summaries of a few columns over millions of rows |

Using several databases, each for the data it fits best, is called **polyglot persistence**. The price is more systems to run and keep in step — so a small shop usually starts with one relational database and adds others only when a real need appears.

### Check your understanding

1. In this shop, why are the invoices not kept in the key-value store, although it is faster?

<details>
<summary>Show answers</summary>

1. Invoices must obey integrity rules and be written together with their items, all or nothing. A key-value store checks nothing and cannot answer questions such as "all invoices of customer 70 this year".

</details>

## E. Scaling up or out: replication and sharding

A database server that becomes too slow — too many users, too much data — can grow in two directions.

![Vertical scaling replaces one server with a stronger one, from 1 CPU and 8 GB RAM to 3 CPUs and 24 GB RAM; horizontal scaling adds more servers of the same size, from one to three](../images/lab12/scaling-vertical-horizontal.svg)

| | Vertical scaling (*scale up*) | Horizontal scaling (*scale out*) |
|---|---|---|
| **How** | A stronger server: more CPUs, more memory, faster disks | More servers that share the work |
| **Advantage** | Simple: the application and the database do not change | Almost no upper limit; one failed server does not stop the system |
| **Price** | There is a largest server you can buy, and the price grows faster than the power; one server is one point of failure | The data must be copied or split across the servers — and kept correct |
| **Typical for** | The usual first step for any database; relational databases such as SQL Server are often scaled this way | Built into many NoSQL databases, including MongoDB; relational databases can also scale out (read replicas, distributed SQL), usually with more effort |

Horizontal scaling has two basic forms. Both are shown here with the customers of `AdventureWorksENG`:

![Replication: three servers each hold all customers, one primary receives the writes and copies them to two secondaries. Sharding: customers 1 to 9,999 are on server A and customers 10,000 to 19,977 on server B, and a router sends each query to the right server](../images/lab12/replication-vs-sharding.svg)

- **Replication** keeps **copies** of the same data on several servers. In MongoDB, this is a *replica set*: one server (the *primary*) receives the writes and copies them to the others (*secondaries*). If the primary fails, a secondary takes over. Replication helps with **availability** and with many reads.
- **Sharding** **splits** the data: each server (*shard*) holds part of the documents, chosen by a field such as `IDCustomer`. A query for customer 70 goes to server A only. Sharding helps when the data or the writes no longer fit on one server. The `config` database (Section 2.4) records which data lives on which shard.

Large systems combine both: every shard is itself a replica set. A MongoDB server can also simply get a stronger machine, and SQL Server can also keep copies for reading — the two directions are not tied to one kind of database.

Both forms raise the question that BASE answers (Section 9.2).

### Check your understanding

1. Why does vertical scaling have an upper limit, and what is its risk besides the limit?
2. A web shop has many more reads than writes, and must stay online when one server fails. Replication or sharding?
3. Why does horizontal scaling lead to the question that BASE answers?

<details>
<summary>Show answers</summary>

1. There is a largest server one can buy, and its price grows faster than its power. And one server is one point of failure: when it stops, everything stops.
2. Replication: every copy can answer reads, and a secondary takes over when the primary fails. Sharding helps when the data itself does not fit on one server.
3. As soon as data is copied or split across servers, a write reaches the servers at different moments. The database must decide whether to wait until all copies agree (consistency) or to answer from the copy it has (availability).

</details>

## F. Where does MongoDB stand on consistency?

MongoDB offers ACID guarantees, and lets the application choose how strict some of them are:

- **A write to one document is always atomic.** All changes to that document — including its embedded documents and arrays — are applied together or not at all.
- **Multi-document transactions** are supported (since version 4.0): several documents and collections are changed with ACID guarantees, like `BEGIN TRAN` … `COMMIT` in [Lab 9](lab09-transactions.md).
- **Reads go to the primary by default**, so a read sees the most recent write. An application can choose to read from a secondary, to spread the load — and then a read may return slightly out-of-date data.
- **Consistency and durability are configurable.** A *write concern* tells MongoDB how many replica set members must confirm a write before it counts as done; a *read concern* tells it how committed the data it returns must be. The defaults are safe for most applications.

So "SQL = ACID, NoSQL = BASE" is too simple. Every Atlas cluster — the free one included — is a replica set, and with the default settings, reads go to the primary and a write counts as done only after most members of the set have it.

### Check your understanding

1. An application reads from a secondary and sometimes shows an old e-mail address. Why — and what happens with MongoDB's default read settings?

<details>
<summary>Show answers</summary>

1. A secondary receives each write a moment after the primary, so it can be behind. By default, MongoDB reads from the primary, which always has the latest committed write.

</details>

## G. Arrays

A field can hold an **array** — a list of values — as naturally as a number or a text. The shop asks its customers which sports they do, to recommend products. Gustavo names three, Carla one:

```javascript
use('WebShop');
db.Customer.updateOne(
    { IDCustomer: 1 },
    { $set: { Interests: ['Cycling', 'Running', 'Swimming'] } }     // NEW: an array value
);
db.Customer.updateOne(
    { IDCustomer: 8 },
    { $set: { Interests: ['Cycling'] } }
);
```

Result (of the last statement): `matchedCount: 1`, `modifiedCount: 1`.

Who cycles? **Predict:** `Interests` holds an array, and the filter compares it with one text. Does it find Gustavo?

```javascript
use('WebShop');
db.Customer.find(
    { Interests: 'Cycling' },                                   // NEW: a value inside an array
    { _id: 0, FirstName: 1, Interests: 1 }
);
```

Result:

```javascript
[
  { FirstName: 'Gustavo', Interests: [ 'Cycling', 'Running', 'Swimming' ] },
  { FirstName: 'Carla', Interests: [ 'Cycling' ] }
]
```

A filter on an array field matches when **any element** of the array equals the value.

`$push` adds an element to the end of an array:

```javascript
use('WebShop');
db.Customer.updateOne(
    { IDCustomer: 1 },
    { $push: { Interests: 'Hiking' } }      // NEW: add an element
);
```

`$pull` removes every element equal to the value:

```javascript
use('WebShop');
db.Customer.updateOne(
    { IDCustomer: 1 },
    { $pull: { Interests: 'Running' } }     // NEW: remove an element
);
db.Customer.findOne({ IDCustomer: 1 }, { _id: 0, FirstName: 1, Interests: 1 });
```

Result:

```javascript
{ FirstName: 'Gustavo', Interests: [ 'Cycling', 'Swimming', 'Hiking' ] }
```

In a normalized relational database, the same information is a one-to-many relationship: a separate table such as `CustomerInterest (CustomerID, Interest)`, one row per interest, with a foreign key to `Customer`. Reading a customer with their interests needs a `JOIN`, and adding an interest is an `INSERT` into the second table. In MongoDB, the list lives inside the customer — which is exactly the embedding decision from Section 6.5, applied to a list.

### Check your understanding

1. What does the filter `{ Interests: 'Running' }` match?
2. How would customer interests be stored in SQL Server?

<details>
<summary>Show answers</summary>

1. Every document whose `Interests` array contains the value `'Running'`.
2. In a separate table with one row per customer and interest, and a foreign key to `Customer`.

</details>

## H. `_id` and `IDCustomer`: a unique business key

Gustavo Achong registers a second time, with a new e-mail address, and the application inserts him with his existing customer number.

**Predict:** a customer with `IDCustomer: 1` already exists. Will MongoDB accept the document?

```javascript
use('WebShop');
db.Customer.insertOne(
    { IDCustomer: 1, FirstName: 'Gustavo', LastName: 'Achong', Email: 'gustavo.achong@example.com' }
);
```

Result: `acknowledged: true` and a new `insertedId`. Count the documents with this customer number:

```javascript
use('WebShop');
db.Customer.countDocuments({ IDCustomer: 1 });    // NEW: SELECT COUNT(*) ... WHERE IDCustomer = 1
```

Result: `2`.

The two documents have different `_id` values, so MongoDB sees nothing wrong — only `_id` must be unique (Section 1.5). In SQL Server, `IDCustomer` is the primary key, and the second insert would fail.

The MongoDB counterpart is a **unique index** — the same idea as the unique indexes in [Lab 6](lab06-indexes.md): the index does not accept a second entry with the same key. A unique index cannot be created while the collection still holds two equal keys — the attempt fails with a duplicate key error. So delete the duplicate first; the filter on both fields matches exactly one document:

```javascript
use('WebShop');
db.Customer.deleteOne({ IDCustomer: 1, Email: 'gustavo.achong@example.com' });
```

Result: `deletedCount: 1`. Now create the index:

```javascript
use('WebShop');
db.Customer.createIndex(            // NEW: create an index
    { IDCustomer: 1 },              // the indexed field, in ascending order
    { unique: true }                // NEW: no two documents may have the same IDCustomer
);
```

Result: `IDCustomer_1` — the name MongoDB gave the index. Try the duplicate again:

```javascript
use('WebShop');
db.Customer.insertOne(
    { IDCustomer: 1, FirstName: 'Gustavo', LastName: 'Achong', Email: 'gustavo.achong@example.com' }
);
```

```text
MongoServerError: E11000 duplicate key error collection: WebShop.Customer index: IDCustomer_1 dup key: { IDCustomer: 1 }
```

The document is rejected, as it would be in SQL Server. `_id` gets such an index automatically; every other uniqueness rule is one you create yourself.

> [!NOTE]
> The index belongs to the collection: dropping the collection drops the index too. In a real application, you create the index once, together with the collection.

> **Common mistake:** expecting a business key such as `IDCustomer` to be unique. Only `_id` is unique by default; create a unique index for any other key.

### Check your understanding

1. Two customer documents both have `IDCustomer: 1`. Can both be inserted?
2. Why could two documents with `IDCustomer: 1` be inserted, and what prevents it?
3. Why did the duplicate have to be deleted before the unique index was created?

<details>
<summary>Show answers</summary>

1. Yes, as long as there is no unique index on `IDCustomer`. Each document gets its own `_id`, and only `_id` must be unique.
2. Only `_id` is unique by default, and the two documents had different `_id` values. A unique index on `IDCustomer` rejects the second one.
3. A unique index cannot be built while two documents have the same key — the build fails with a duplicate key error.

</details>

## I. $lookup in the other direction: one city, many customers

`$lookup` works the same way from the other side. Start from `City` and collect its customers:

```javascript
use('WebShop');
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

### Check your understanding

1. In this example, how many customers are in the `Customers` array of Berlin?

<details>
<summary>Show answers</summary>

1. One — Carla Adams.

</details>

## J. Two $lookup stages: customer, city and state

Stages can be repeated. After the first `$unwind`, `City` is an object, so a second `$lookup` can use `City.StateID` as its `localField`:

```javascript
use('WebShop');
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

### Check your understanding

1. Why does the second `$lookup` here use `City.StateID` instead of `StateID`?

<details>
<summary>Show answers</summary>

1. `StateID` is a field of the city, and after `$unwind` the city is the embedded object `City`. The customer document has no `StateID` field of its own.

</details>

## K. $merge does not remove documents; $out replaces the collection

### The trap: $merge does not remove documents

The report should now contain only customers **with** a known city. Run the `INNER JOIN` version into the same collection:

```javascript
use('WebShop');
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
use('WebShop');
db.CustomerWithCity.find({}, { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 });
```

Result: still **9** documents — Ivan Horvat is still there, although the pipeline produced only 8.

`$merge` only replaces or inserts the documents that **reach** it. It never deletes documents that are already in the target collection. Ivan Horvat's document from the first run did not reach `$merge` this time, so nothing touched it.

The options `whenMatched` and `whenNotMatched` do not change this. They decide what happens to the documents that reach `$merge` — replace, merge the fields, keep the existing document, insert, or skip — but none of them touches the documents that did not arrive. `$merge` is designed to **update** an existing collection with new results — for example, adding this month's figures to a report collection, or correcting documents that a pipeline has fixed. It is not designed to make the collection equal to the result. When the collection should hold exactly the result, drop it before running the pipeline again — or use `$out` (below).

### $out: replace the whole collection

When the collection should hold **exactly** the result of the pipeline, end the pipeline with `$out` instead:

```javascript
use('WebShop');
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
        $out: 'CustomerWithCity'            // NEW: replace the collection with the result
    }
]);
```

```javascript
use('WebShop');
db.CustomerWithCity.find({}, { _id: 0, FirstName: 1, LastName: 1, 'City.Name': 1 });
```

Result: **8** documents, without Ivan Horvat.

Like `$merge`, `$out` must be the last stage. The pipeline writes its result into a new, temporary collection; only when it finishes successfully does MongoDB replace `CustomerWithCity` with it, in one atomic step. If the pipeline fails, the old collection stays as it was. The indexes of the old collection are kept.

### Which one to use?

| Goal | Tool | Note |
|---|---|---|
| Add new results and update existing ones, keep the rest | `$merge` | Matches on `_id`; never deletes |
| The collection must equal the result of the pipeline | `$out` | Replaces the whole collection atomically when the pipeline succeeds |
| The same, by dropping the target and then running `$merge` | `drop` + `$merge` | Works, but between the two steps the collection is missing or incomplete for anyone reading it — and if the pipeline fails, it is gone. Prefer `$out` |

### Check your understanding

1. A pipeline produced 8 documents, but its `$merge` target holds 9. How is that possible?
2. A report collection must always show exactly the current result of a pipeline. `$merge` or `$out` — and why not drop the collection first?

<details>
<summary>Show answers</summary>

1. The ninth document was written by an earlier run. `$merge` replaces and inserts only the documents that reach it; it never removes documents from the target.
2. `$out`. It replaces the collection in one step, and only when the pipeline succeeds. After a `drop`, readers see an empty or incomplete collection until the pipeline finishes, and a failed pipeline leaves nothing.

</details>

## L. $graphLookup

`$graphLookup` follows a reference **recursively** — from an employee to their manager, to the manager's manager, and so on — and collects the whole chain into an array. It is the counterpart of a recursive CTE in SQL Server.

## M. $facet

`$facet` runs several pipelines over the same input documents in one stage and returns all their results in one document — for example, a count per city and a count per state in a single query.

## N. Schema validation

A collection can be created with a `$jsonSchema` validator that lists required fields and their types; MongoDB then rejects documents that break the rules (Section 3.3). Validation can also be added to an existing collection, and set to only warn instead of reject.

## O. Multi-document transactions

A session can start a transaction, change documents in several collections, and commit or abort it — the counterpart of `BEGIN TRAN`, `COMMIT` and `ROLLBACK` from Lab 9. Transactions cost more than single-document writes, so a document design that keeps data changed together in one document needs them less often.

