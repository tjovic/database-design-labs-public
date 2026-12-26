# Lab 12 – MongoDB Exercises

**Database:** `AdventureWorksENG` in **MongoDB** — collections `Category`, `Subcategory`, and `Product`

These exercises build on [Lab 12 – MongoDB and Document Databases](../labs/lab12-mongodb.md). They use a small excerpt of the product catalog of `AdventureWorksENG` — the same IDs, names and prices as in SQL Server. Part A practises inserting and reading documents, Part B updating them (adding, changing and removing fields), Part C joining collections, and Part D deleting documents and collections.

The exercises run **in order**: later exercises use documents inserted or changed by earlier ones. Run every block in a VS Code playground connected to your MongoDB server, as in the lab's [Before you start](../labs/lab12-mongodb.md#before-you-start).

## Setup

Run this block once. It creates three collections in the `AdventureWorksENG` MongoDB database. They do not collide with the lab's `State`, `City`, `Customer`, and `Catalog` collections.

```javascript
use('AdventureWorksENG');
db.Category.insertMany([
    { IDCategory: 1, Name: 'Bicycles' },
    { IDCategory: 2, Name: 'Parts' },
    { IDCategory: 3, Name: 'Clothes' },
    { IDCategory: 4, Name: 'Accessories' }
]);
db.Subcategory.insertMany([
    { IDSubcategory: 19, CategoryID: 3, Name: 'Caps' },
    { IDSubcategory: 21, CategoryID: 3, Name: 'Jerseys' },
    { IDSubcategory: 23, CategoryID: 3, Name: 'Čarape' },
    { IDSubcategory: 26, CategoryID: 4, Name: 'Bike Racks' },
    { IDSubcategory: 28, CategoryID: 4, Name: 'Bottles and Cages' }
]);
db.Product.insertMany([
    { IDProduct: 712, Name: 'AWC Logo Cap',                    ProductNumber: 'CA-1098',   Color: 'Šarena', PriceWithoutVAT: 8.99,  SubcategoryID: 19 },
    { IDProduct: 713, Name: 'Long-Sleeve Logo Jersey, S',      ProductNumber: 'LJ-0192-S', Color: 'Šarena', PriceWithoutVAT: 49.99, SubcategoryID: 21 },
    { IDProduct: 714, Name: 'Long-Sleeve Logo Jersey, M',      ProductNumber: 'LJ-0192-M', Color: 'Šarena', PriceWithoutVAT: 49.99, SubcategoryID: 21 },
    { IDProduct: 715, Name: 'Long-Sleeve Logo Jersey, L',      ProductNumber: 'LJ-0192-L', Color: 'Šarena', PriceWithoutVAT: 49.99, SubcategoryID: 21 },
    { IDProduct: 716, Name: 'Long-Sleeve Logo Jersey, XL',     ProductNumber: 'LJ-0192-X', Color: 'Šarena', PriceWithoutVAT: 49.99, SubcategoryID: 21 },
    { IDProduct: 881, Name: 'Short-Sleeve Classic Jersey, S',  ProductNumber: 'SJ-0194-S', Color: 'Žuta',   PriceWithoutVAT: 53.99, SubcategoryID: 21 },
    { IDProduct: 882, Name: 'Short-Sleeve Classic Jersey, M',  ProductNumber: 'SJ-0194-M', Color: 'Žuta',   PriceWithoutVAT: 53.99, SubcategoryID: 21 },
    { IDProduct: 883, Name: 'Short-Sleeve Classic Jersey, L',  ProductNumber: 'SJ-0194-L', Color: 'Žuta',   PriceWithoutVAT: 53.99, SubcategoryID: 21 },
    { IDProduct: 884, Name: 'Short-Sleeve Classic Jersey, XL', ProductNumber: 'SJ-0194-X', Color: 'Žuta',   PriceWithoutVAT: 53.99, SubcategoryID: 21 },
    { IDProduct: 870, Name: 'Water Bottle - 30 oz.',           ProductNumber: 'WB-H098',                    PriceWithoutVAT: 4.99,  SubcategoryID: 28 },
    { IDProduct: 871, Name: 'Mountain Bottle Cage',            ProductNumber: 'BC-M005',                    PriceWithoutVAT: 9.99,  SubcategoryID: 28 },
    { IDProduct: 872, Name: 'Road Bottle Cage',                ProductNumber: 'BC-R205',                    PriceWithoutVAT: 8.99,  SubcategoryID: 28 }
]);
```

The three bottle products have no `Color` field — in SQL Server, their `Color` is `NULL`.

---

# Part A – Inserting and reading documents

## Exercise 1 — A product without a subcategory [BEGINNER]

Insert product `1`, `Adjustable Race`, product number `AR-5381`, price `0`, into `Product`. In `AdventureWorksENG`, this product has no color and no subcategory. What does that mean for the document you insert?

<details>
<summary>Hint</summary>

Use `insertOne`. A value that is `NULL` in SQL Server can simply be left out of the document (Lab 12, Section 3.3).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.insertOne(
    { IDProduct: 1, Name: 'Adjustable Race', ProductNumber: 'AR-5381', PriceWithoutVAT: 0 }
);
```

The document has no `Color` and no `SubcategoryID` field. MongoDB accepts it, because the collection has no schema validation.

Expected result: `acknowledged: true` and the new `insertedId`. `Product` now has 13 documents.

</details>

---

## Exercise 2 — Four pairs of socks [BEGINNER]

Insert these four products with **one** command:

| IDProduct | Name | ProductNumber | Color | PriceWithoutVAT | SubcategoryID |
|---:|---|---|---|---:|---:|
| 709 | Mountain Bike Socks, M | SO-B909-M | Bijela | 9.50 | 23 |
| 710 | Mountain Bike Socks, L | SO-B909-L | Bijela | 9.50 | 23 |
| 874 | Racing Socks, M | SO-R809-M | Bijela | 8.99 | 23 |
| 875 | Racing Socks, L | SO-R809-L | Bijela | 8.99 | 23 |

<details>
<summary>Hint</summary>

`insertMany` takes an **array** of documents (Lab 12, Section 3.2).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.insertMany([
    { IDProduct: 709, Name: 'Mountain Bike Socks, M', ProductNumber: 'SO-B909-M', Color: 'Bijela', PriceWithoutVAT: 9.50, SubcategoryID: 23 },
    { IDProduct: 710, Name: 'Mountain Bike Socks, L', ProductNumber: 'SO-B909-L', Color: 'Bijela', PriceWithoutVAT: 9.50, SubcategoryID: 23 },
    { IDProduct: 874, Name: 'Racing Socks, M',        ProductNumber: 'SO-R809-M', Color: 'Bijela', PriceWithoutVAT: 8.99, SubcategoryID: 23 },
    { IDProduct: 875, Name: 'Racing Socks, L',        ProductNumber: 'SO-R809-L', Color: 'Bijela', PriceWithoutVAT: 8.99, SubcategoryID: 23 }
]);
```

A common mistake is to pass the four documents without `[ ]` — `insertMany` then reports an error, because its argument must be an array.

Expected result: `insertedIds` with four `ObjectId` values. `Product` now has 17 documents.

</details>

---

## Exercise 3 — All jerseys [BEGINNER]

List all products in the `Jerseys` subcategory (`SubcategoryID` 21). How many are there?

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.find({ SubcategoryID: 21 });
```

Expected result: 8 documents — the four long-sleeve jerseys (713–716) and the four short-sleeve jerseys (881–884).

</details>

---

## Exercise 4 — The first yellow product [BEGINNER]

Return only the **first** product whose color is `Žuta`. Which product is it, and what type of result do you get compared with `find`?

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.findOne({ Color: 'Žuta' });
```

Expected result: one document, product 881, `Short-Sleeve Classic Jersey, S`. `findOne` returns the document itself, not a list. Four products are yellow; `findOne` returns the first one in natural order.

</details>

---

## Exercise 5 — Names and prices of the socks [BEGINNER]

For the products in subcategory `23`, show only the name and the price — without `_id`.

<details>
<summary>Hint</summary>

The projection is the second argument of `find`. `_id` is included unless you exclude it (Lab 12, Section 4.5).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.find({ SubcategoryID: 23 }, { _id: 0, Name: 1, PriceWithoutVAT: 1 });
```

Expected result:

| Name | PriceWithoutVAT |
|---|---:|
| Mountain Bike Socks, M | 9.5 |
| Mountain Bike Socks, L | 9.5 |
| Racing Socks, M | 8.99 |
| Racing Socks, L | 8.99 |

Without `_id: 0`, every document would also show its `_id`.

</details>

---

## Exercise 6 — Everything except the product number [INTERMEDIATE]

List all products cheaper than `9`. Show every field except `_id` and `ProductNumber`.

<details>
<summary>Hint</summary>

Use `$lt` in the filter and an **exclusion** projection: fields with `0`, and no fields with `1`.

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.find(
    { PriceWithoutVAT: { $lt: 9 } },
    { _id: 0, ProductNumber: 0 }
);
```

Expected result: 6 documents — `AWC Logo Cap` (712), `Water Bottle - 30 oz.` (870), `Road Bottle Cage` (872), `Adjustable Race` (1), `Racing Socks, M` (874), and `Racing Socks, L` (875). The bottle products and `Adjustable Race` show no `Color` field — they do not have one.

A projection such as `{ Name: 1, ProductNumber: 0 }` fails with *Cannot do exclusion on field ProductNumber in inclusion projection*: a projection either includes or excludes fields, and only `_id` can be excluded in an inclusion projection.

</details>

---

## Exercise 7 — Colorful or yellow [BEGINNER]

List the names and colors of all products whose color is `Šarena` or `Žuta`, without `_id`. Write the filter in two ways.

<details>
<summary>Solution</summary>

With `$in`:

```javascript
use('AdventureWorksENG');
db.Product.find({ Color: { $in: ['Šarena', 'Žuta'] } }, { _id: 0, Name: 1, Color: 1 });
```

With `$or`:

```javascript
use('AdventureWorksENG');
db.Product.find(
    { $or: [ { Color: 'Šarena' }, { Color: 'Žuta' } ] },
    { _id: 0, Name: 1, Color: 1 }
);
```

Expected result of both: 9 documents — the cap and the four long-sleeve jerseys (`Šarena`), and the four short-sleeve jerseys (`Žuta`). `$in` is shorter when all conditions test the same field; `$or` is needed when they test different fields.

</details>

---

## Exercise 8 — Products without a color [INTERMEDIATE]

List the names of all products that have no `Color` field. Then run `db.Product.find({ Color: null })`. Does it return the same documents?

<details>
<summary>Hint</summary>

`$exists` tests whether a document has a field (Lab 12, Section 4.3).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.find({ Color: { $exists: false } }, { _id: 0, Name: 1 });
```

Expected result: 4 documents — `Water Bottle - 30 oz.`, `Mountain Bottle Cage`, `Road Bottle Cage`, and `Adjustable Race`.

`{ Color: null }` returns the same four documents: in a filter, `null` matches documents whose field is `null` **or** missing. `$exists: false` matches only missing fields, so it states the question exactly.

</details>

---

## Exercise 9 — Why are there no white products? [INTERMEDIATE]

A colleague runs this query to find the white socks, gets an empty result and concludes that there are no white products:

```javascript
use('AdventureWorksENG');
db.Product.find({ color: 'bijela' });
```

Find the mistakes and fix the query.

<details>
<summary>Hint</summary>

MongoDB compares field names and values exactly, including letter case (Lab 12, Section 4.6).

</details>

<details>
<summary>Solution</summary>

There are two mistakes: the field is called `Color`, not `color`, and the value is `'Bijela'`, not `'bijela'`. Neither is an error in MongoDB — the filter simply matches no document.

```javascript
use('AdventureWorksENG');
db.Product.find({ Color: 'Bijela' });
```

Expected result: 4 documents — products 709, 710, 874, and 875. In SQL Server, the original query would have found them, because the `Croatian_CI_AS` collation ignores letter case.

</details>

---

## Exercise 10 — Between 9 and 10 [BEGINNER]

List the names and prices of all products priced from `9` to `10`, including both limits.

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.find(
    { PriceWithoutVAT: { $gte: 9, $lte: 10 } },
    { _id: 0, Name: 1, PriceWithoutVAT: 1 }
);
```

Expected result:

| Name | PriceWithoutVAT |
|---|---:|
| Mountain Bottle Cage | 9.99 |
| Mountain Bike Socks, M | 9.5 |
| Mountain Bike Socks, L | 9.5 |

Both operators are in the same document for the field `PriceWithoutVAT`, so both must hold — the counterpart of `BETWEEN 9 AND 10`.

</details>

---

# Part B – Updating documents

## Exercise 11 — A new price for the racing socks [BEGINNER]

Change the price of product `874` (`Racing Socks, M`) to `9.49`. Read `matchedCount` and `modifiedCount`. Then run the same command again — what changes?

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.updateOne(
    { IDProduct: 874 },
    { $set: { PriceWithoutVAT: 9.49 } }
);
```

Expected result of the first run: `matchedCount: 1`, `modifiedCount: 1`. The second run shows `matchedCount: 1`, `modifiedCount: 0` — the document still matches, but the price is already `9.49`.

The filter uses `IDProduct`, which identifies exactly one document. A filter such as `{ Name: 'Racing Socks, M' }` would also work here, but a unique field makes sure `updateOne` changes the document you mean.

</details>

---

## Exercise 12 — Rename the cap [BEGINNER]

Find the product named `AWC Logo Cap`, change its name to `AWC Logo Cap, Black`, and its color to `Crna` — with one command.

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.updateOne(
    { Name: 'AWC Logo Cap' },
    { $set: { Name: 'AWC Logo Cap, Black', Color: 'Crna' } }
);
```

Expected result: `matchedCount: 1`, `modifiedCount: 1`. One `$set` can change several fields.

</details>

---

## Exercise 13 — Jerseys on sale [INTERMEDIATE]

Mark all jerseys (`SubcategoryID` 21) as on sale by adding the field `OnSale: true`. How many documents were changed? Then run the command again and explain the result.

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.updateMany(
    { SubcategoryID: 21 },
    { $set: { OnSale: true } }
);
```

Expected result of the first run: `matchedCount: 8`, `modifiedCount: 8`. None of the documents had an `OnSale` field, so `$set` added it to all eight. The other products still have no `OnSale` field.

The second run shows `matchedCount: 8`, `modifiedCount: 0`: all eight jerseys still match, but they already have `OnSale: true`.

With `updateOne` instead of `updateMany`, only the first jersey (713) would have been changed.

</details>

---

## Exercise 14 — Remove the sale mark [BEGINNER]

The XL long-sleeve jersey (product `716`) is no longer on sale. Remove its `OnSale` field — the product itself must stay. Then show the names of all products that still have an `OnSale` field.

<details>
<summary>Hint</summary>

`$unset` removes a field from a document (Lab 12, Section 5.4).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.updateOne(
    { IDProduct: 716 },
    { $unset: { OnSale: '' } }
);
```

```javascript
use('AdventureWorksENG');
db.Product.find({ OnSale: { $exists: true } }, { _id: 0, Name: 1 });
```

Expected result: `matchedCount: 1`, `modifiedCount: 1`, and then 7 products — all jerseys except `Long-Sleeve Logo Jersey, XL`. `deleteOne` would have removed the whole product, and `$set: { OnSale: false }` would have kept the field with a different value.

</details>

---

# Part C – Joining collections

## Exercise 15 — Products with their subcategory [BEGINNER]

Using `$lookup`, add to every product a field `Subcategory` with its subcategory from the `Subcategory` collection. How many documents does the result have, and what does the `Subcategory` field of `Adjustable Race` look like?

<details>
<summary>Hint</summary>

`localField` is the field in `Product`, `foreignField` the field in `Subcategory` (Lab 12, Section 11.2).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    }
]);
```

Expected result: 17 documents — every product. In each, `Subcategory` is an array with one element, except for `Adjustable Race`, which has no `SubcategoryID`: its `Subcategory` is the empty array `[]`.

</details>

---

## Exercise 16 — Product and subcategory name [INTERMEDIATE]

Extend Exercise 15 so that the result shows only the product name and the name of its subcategory, without `_id`, and with `Subcategory` as an object instead of an array. Which product is missing from the result, and why?

<details>
<summary>Hint</summary>

Add `$unwind` and `$project`. A field inside the embedded document is written as `'Subcategory.Name'` (Lab 12, Section 12.3).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    },
    {
        $unwind: '$Subcategory'
    },
    {
        $project: {
            _id: 0,
            Name: 1,
            'Subcategory.Name': 1
        }
    }
]);
```

Expected result: 16 documents, such as `{ Name: 'AWC Logo Cap, Black', Subcategory: { Name: 'Caps' } }` — the cap was renamed in Exercise 12. `Adjustable Race` is missing: its `Subcategory` array is empty, so `$unwind` produces no document for it. This pipeline behaves like an `INNER JOIN`.

</details>

---

## Exercise 17 — Keep the product without a subcategory [INTERMEDIATE]

Change Exercise 16 so that `Adjustable Race` is also in the result. What does its document look like?

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    },
    {
        $unwind: {
            path: '$Subcategory',
            preserveNullAndEmptyArrays: true
        }
    },
    {
        $project: {
            _id: 0,
            Name: 1,
            'Subcategory.Name': 1
        }
    }
]);
```

Expected result: 17 documents. `Adjustable Race` appears as `{ Name: 'Adjustable Race' }` — without a `Subcategory` field. This is the `LEFT JOIN` version.

</details>

---

## Exercise 18 — Subcategories and their products [INTERMEDIATE]

Start from `Subcategory` and add to every subcategory an array `Products` with its products. Show only the subcategory name and the names of its products, without `_id`. Which subcategory has no products in our excerpt?

<details>
<summary>Hint</summary>

The same `$lookup`, from the other side: `from` is `Product`. Do not use `$unwind` — you want one document per subcategory.

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Subcategory.aggregate([
    {
        $lookup: {
            from: 'Product',
            localField: 'IDSubcategory',
            foreignField: 'SubcategoryID',
            as: 'Products'
        }
    },
    {
        $project: {
            _id: 0,
            Name: 1,
            'Products.Name': 1
        }
    }
]);
```

Expected result: 5 documents. `Caps` has 1 product, `Jerseys` 8, `Čarape` 4, `Bottles and Cages` 3, and `Bike Racks` has an empty `Products` array. `'Products.Name': 1` keeps only the `Name` of every element of the array.

</details>

---

## Exercise 19 — Product, subcategory and category [ADVANCED]

For every product that has a subcategory, show the product name, the subcategory name, and the category name, without `_id`.

<details>
<summary>Hint</summary>

Join `Subcategory`, unwind it, then join `Category` using the field `Subcategory.CategoryID`, and unwind again (Lab 12, Additional Reading J).

</details>

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    },
    {
        $unwind: '$Subcategory'
    },
    {
        $lookup: {
            from: 'Category',
            localField: 'Subcategory.CategoryID',
            foreignField: 'IDCategory',
            as: 'Category'
        }
    },
    {
        $unwind: '$Category'
    },
    {
        $project: {
            _id: 0,
            Name: 1,
            'Subcategory.Name': 1,
            'Category.Name': 1
        }
    }
]);
```

Expected result: 16 documents. Caps, jerseys and socks belong to `Clothes`; the three bottle products belong to `Accessories`. The second `$lookup` must use `Subcategory.CategoryID`, because `CategoryID` is a field of the subcategory, which after the first `$unwind` is the embedded object `Subcategory`. A common mistake is to write `localField: 'CategoryID'` — the product has no such field, so every `Category` array is empty and the second `$unwind` removes all documents.

</details>

---

## Exercise 20 — Save the catalog, twice [ADVANCED]

1. Save the result of the `LEFT JOIN` pipeline from Exercise 17, **without** the `$project` stage, into a new collection `ProductWithSubcategory` with `$merge`. How many documents does the collection have?
2. Now run the `INNER JOIN` version (from Exercise 16, also without `$project`) into the same collection. Predict the number of documents before you look.
3. Make the collection contain exactly the result of the `INNER JOIN` version.

<details>
<summary>Hint</summary>

`$merge` matches on `_id`; it replaces and inserts, but does it ever delete? (Lab 12, Additional Reading K.)

</details>

<details>
<summary>Solution</summary>

Step 1:

```javascript
use('AdventureWorksENG');
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    },
    {
        $unwind: {
            path: '$Subcategory',
            preserveNullAndEmptyArrays: true
        }
    },
    {
        $merge: {
            into: 'ProductWithSubcategory',
            whenMatched: 'replace',
            whenNotMatched: 'insert'
        }
    }
]);
db.ProductWithSubcategory.find({}, { _id: 0, Name: 1, 'Subcategory.Name': 1 });
```

Expected result: 17 documents.

Step 2:

```javascript
use('AdventureWorksENG');
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    },
    {
        $unwind: '$Subcategory'
    },
    {
        $merge: {
            into: 'ProductWithSubcategory',
            whenMatched: 'replace',
            whenNotMatched: 'insert'
        }
    }
]);
db.ProductWithSubcategory.find({}, { _id: 0, Name: 1, 'Subcategory.Name': 1 });
```

Expected result: still 17 documents. The pipeline produced 16, and each replaced the document with the same `_id`. `Adjustable Race` from step 1 did not reach `$merge`, and `$merge` never deletes, so it stays.

Step 3 — drop the collection first:

```javascript
use('AdventureWorksENG');
db.ProductWithSubcategory.drop();
db.Product.aggregate([
    {
        $lookup: {
            from: 'Subcategory',
            localField: 'SubcategoryID',
            foreignField: 'IDSubcategory',
            as: 'Subcategory'
        }
    },
    {
        $unwind: '$Subcategory'
    },
    {
        $merge: {
            into: 'ProductWithSubcategory',
            whenMatched: 'replace',
            whenNotMatched: 'insert'
        }
    }
]);
db.ProductWithSubcategory.find({}, { _id: 0, Name: 1, 'Subcategory.Name': 1 });
```

Expected result: 16 documents, without `Adjustable Race`.

</details>

---

# Part D – Deleting documents

## Exercise 21 — Delete the first white product [BEGINNER]

Delete the first product whose color is `Bijela`. Which product was deleted?

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.deleteOne({ Color: 'Bijela' });
```

Expected result: `deletedCount: 1`. The deleted product is 709, `Mountain Bike Socks, M` — the first of the four white socks in natural order. The other three remain.

</details>

---

## Exercise 22 — Delete all products without a color [BEGINNER]

Delete every product that has no `Color` field. How many products remain in `Product`?

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.Product.deleteMany({ Color: { $exists: false } });
```

Expected result: `deletedCount: 4` — the three bottle products and `Adjustable Race`. `Product` now has 12 documents (17 − 1 from Exercise 21 − 4).

`ProductWithSubcategory` still contains copies of these products: it is a separate collection, and nothing connects it to `Product`.

</details>

---

## Exercise 23 — Remove the collections [BEGINNER]

Remove the collection `ProductWithSubcategory`, and then the whole `AdventureWorksENG` MongoDB database.

<details>
<summary>Solution</summary>

```javascript
use('AdventureWorksENG');
db.ProductWithSubcategory.drop();
```

Expected result: `true`.

```javascript
use('AdventureWorksENG');
db.dropDatabase();
```

Expected result: `{ ok: 1, dropped: 'AdventureWorksENG' }`. The database is removed together with all its collections, including the lab's `State`, `City`, and `Customer` if they still exist. There is no undo.

</details>

---

## References

- [Lab 12 – MongoDB and Document Databases](../labs/lab12-mongodb.md)
