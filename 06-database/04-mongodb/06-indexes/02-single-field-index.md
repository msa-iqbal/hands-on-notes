# MongoDB Single-Field Index

A **single-field index** is an index created on one field of a MongoDB document.

It allows MongoDB to locate documents efficiently when queries filter, sort, or perform range operations on that indexed field.

Single-field indexes are among the most commonly used MongoDB index types. They are particularly useful for fields frequently accessed independently, such as:

* `email`
* `username`
* `age`
* `status`
* `createdAt`
* `productId`

Understanding single-field indexes is an important foundation for designing more advanced indexes, including compound and multikey indexes.

# 🗁 Understanding Single-Field Indexes

Consider a collection named `users`:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    status: "active"
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    status: "inactive"
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 22,
    status: "active"
  }
]);
```

Suppose the application frequently searches users by email:

```javascript
db.users.find({
  email: "alice@example.com"
});
```

Without an appropriate index, MongoDB may perform a collection scan.

Create a single-field index:

```javascript
db.users.createIndex({
  email: 1
});
```

Now MongoDB can use the index to locate documents matching the email address.

Conceptually:

```text
email_1

alice@example.com
  └── Alice's document

bob@example.com
  └── Bob's document

charlie@example.com
  └── Charlie's document
```

The actual index is maintained internally by MongoDB and includes references to the corresponding documents.

# 🗁 Creating a Single-Field Index

Use `createIndex()` with one field in the key specification.

Syntax:

```javascript
db.collection.createIndex({
  field: direction
});
```

Ascending index:

```javascript
db.users.createIndex({
  age: 1
});
```

Descending index:

```javascript
db.users.createIndex({
  age: -1
});
```

The direction determines the index ordering.

* `1` means ascending.
* `-1` means descending.

For a single-field index, MongoDB can generally traverse the index in either direction to support ascending or descending sorts.

# 🗁 Naming a Single-Field Index

MongoDB generates an index name from its indexed field and direction.

For example:

```javascript
db.users.createIndex({
  email: 1
});
```

Generated index name:

```text
email_1
```

You can specify a custom name:

```javascript
db.users.createIndex(
  {
    email: 1
  },
  {
    name: "user_email_index"
  }
);
```

Custom names improve readability and make index management easier.

Inspect the index:

```javascript
db.users.getIndexes();
```

# 🗁 Querying an Indexed Field

After creating an index, queries that use the indexed field may benefit from it.

**Equality Query**

```javascript
db.users.find({
  email: "alice@example.com"
});
```

**Range Query**

```javascript
db.users.find({
  age: {
    $gte: 20,
    $lte: 30
  }
});
```

Create the corresponding index:

```javascript
db.users.createIndex({
  age: 1
});
```

**Comparison Query**

```javascript
db.users.find({
  age: {
    $gt: 25
  }
});
```

**Existence Query**

```javascript
db.users.find({
  email: {
    $exists: true
  }
});
```

An index may support these operations, but actual index selection depends on query shape, selectivity, and the query planner.

# 🗁 Sorting with a Single-Field Index

Single-field indexes can support sorting on their indexed field.

Create an ascending index:

```javascript
db.users.createIndex({
  age: 1
});
```

Ascending sort:

```javascript
db.users.find().sort({
  age: 1
});
```

Descending sort:

```javascript
db.users.find().sort({
  age: -1
});
```

MongoDB can traverse the same single-field index in either direction.

This can eliminate the need for a separate in-memory sort stage.

Inspect the execution plan:

```javascript
db.users.find()
  .sort({
    age: -1
  })
  .explain("executionStats");
```

Look for an index scan and check whether a separate `SORT` stage is present.

# 🗁 Single-Field Index on Nested Fields

MongoDB supports indexes on nested document fields using dot notation.

Consider:

```javascript
db.users.insertOne({
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh",
    postalCode: "1207"
  }
});
```

Create an index on the nested `city` field:

```javascript
db.users.createIndex({
  "address.city": 1
});
```

Query the indexed nested field:

```javascript
db.users.find({
  "address.city": "Dhaka"
});
```

You can also create indexes on deeper nested fields:

```javascript
db.users.createIndex({
  "address.location.coordinates": 1
});
```

The indexed path must correspond to the structure of the documents.

# 🗁 Single-Field Index on Array Fields

When a single-field index is created on an array field, MongoDB automatically creates a **multikey index**.

Consider:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    tags: ["electronics", "computer"]
  },
  {
    name: "Phone",
    tags: ["electronics", "mobile"]
  },
  {
    name: "Keyboard",
    tags: ["accessories", "computer"]
  }
]);
```

Create an index:

```javascript
db.products.createIndex({
  tags: 1
});
```

MongoDB creates a multikey index containing entries for the array values.

Query an array element:

```javascript
db.products.find({
  tags: "electronics"
});
```

The index can help locate documents containing that value.

The distinction is important:

* A single-field index describes the number of indexed fields.
* A multikey index describes how an index handles array values.

An index on one array field is still a single-field index specification, but MongoDB marks it as multikey.

# 🗁 Unique Single-Field Index

A unique index prevents duplicate values for the indexed field.

Example:

```javascript
db.users.createIndex(
  {
    email: 1
  },
  {
    unique: true
  }
);
```

Now MongoDB rejects documents that contain duplicate indexed email values.

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

Attempting to insert another document with the same email:

```javascript
db.users.insertOne({
  name: "Another Alice",
  email: "alice@example.com"
});
```

MongoDB returns a duplicate-key error.

The common duplicate-key error code is:

```text
11000
```

**Important considerations:**

* Existing duplicate values can prevent creation of a unique index.
* A unique index treats missing and `null` values as index values.
* A single-field unique index generally permits only one document with a missing or `null` indexed value.
* Use a partial unique index when uniqueness should apply only to documents satisfying a particular condition.
* A unique multikey index enforces uniqueness across documents, not uniqueness among repeated array values within one document.

# 🗁 Sparse Single-Field Index

A sparse index only includes documents that contain the indexed field.

Example:

```javascript
db.users.createIndex(
  {
    phone: 1
  },
  {
    sparse: true
  }
);
```

Suppose documents have different phone-field states:

```javascript
{
  name: "Alice",
  phone: "01700000001"
}
```

```javascript
{
  name: "Bob"
}
```

```javascript
{
  name: "Charlie",
  phone: null
}
```

The sparse index includes documents where `phone` exists, including documents where its value is explicitly `null`.

Documents where `phone` is missing are excluded.

Sparse indexes can be useful when a field is optional and queries commonly target documents containing that field.

**Important:** A sparse index may not be selected for a query that needs to return documents missing the indexed field, because those documents are not represented in the index.

# 🗁 Partial Single-Field Index

A partial index only indexes documents that satisfy a specified filter expression.

Example:

```javascript
db.users.createIndex(
  {
    email: 1
  },
  {
    partialFilterExpression: {
      status: "active"
    }
  }
);
```

This index includes only documents whose status is `active`.

A matching query:

```javascript
db.users.find({
  status: "active",
  email: "alice@example.com"
});
```

MongoDB can use the partial index because the query condition guarantees that matching documents satisfy the index filter.

A query that does not establish the partial filter condition may not be able to use the index safely.

Partial indexes are useful when:

* Only a subset of documents is frequently queried.
* Optional fields require conditional indexing.
* Unique constraints should apply only to selected documents.
* Index storage should be reduced.

Unlike sparse indexes, partial indexes provide more flexible filtering conditions.

# 🗁 Single-Field Index and Collation

Collation controls language-specific string comparison behavior, including case and accent sensitivity.

Example:

```javascript
db.users.createIndex(
  {
    username: 1
  },
  {
    collation: {
      locale: "en",
      strength: 2
    }
  }
);
```

This index uses English collation with strength `2`, which generally ignores case differences while distinguishing accent differences.

A query can specify a compatible collation:

```javascript
db.users.find({
  username: "alice"
}).collation({
  locale: "en",
  strength: 2
});
```

The query's collation must be compatible with the index collation for MongoDB to use the index for string comparisons and sorting.

Collation affects index behavior and should be considered when designing indexes for case-insensitive searches.

# 🗁 Inspecting Single-Field Index Usage

Use `explain("executionStats")` to examine how MongoDB executes a query.

Example:

```javascript
db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

Important fields:

| Field | Meaning |
| --- | --- |
| `winningPlan` | The selected query execution plan. |
| `IXSCAN` | An index scan stage. |
| `COLLSCAN` | A collection scan stage. |
| `nReturned` | Number of returned documents. |
| `totalKeysExamined` | Number of index entries examined. |
| `totalDocsExamined` | Number of documents examined. |
| `executionTimeMillis` | Reported execution time. |

Compare the query before and after creating the index.

For example:

```javascript
db.users.createIndex({
  email: 1
});
```

Run:

```javascript
db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

A selective equality query may now use `IXSCAN` rather than `COLLSCAN`.

The query planner is not required to choose an index simply because one exists. For small collections or low-selectivity queries, a collection scan may be more efficient.

# 🗁 Forcing an Index with hint()

The `hint()` method instructs MongoDB to use a specified index for a query.

Example:

```javascript
db.users.find({
  email: "alice@example.com"
}).hint({
  email: 1
});
```

You can also use the index name:

```javascript
db.users.find({
  email: "alice@example.com"
}).hint("user_email_index");
```

Use `hint()` primarily for controlled testing, troubleshooting, and carefully justified production scenarios.

Forcing an index can make a query slower if the selected index is unsuitable.

If the hinted index does not exist, MongoDB reports an error.

# 🗁 Indexing Strategy and Best Practices

Follow these principles when designing single-field indexes:

**Index Frequently Queried Fields**

Create indexes for fields regularly used in filtering, sorting, or range queries.

**Consider Selectivity**

Fields with many distinct values often provide more selective indexes.

**Avoid Unnecessary Indexes**

Every additional index increases storage and write-maintenance costs.

**Use Appropriate Index Directions**

Choose ascending or descending direction based on the intended index ordering, especially when the index will later be part of a compound index.

**Use Meaningful Index Names**

Prefer names such as:

```text
user_email_index
product_price_index
order_created_at_index
```

**Use Partial Indexes When Appropriate**

Avoid indexing documents that do not participate in the application's relevant query workload.

**Analyze Actual Query Plans**

Use `explain("executionStats")` rather than assuming an index improves performance.

**Consider Unique Constraints**

Use unique indexes to enforce data integrity when the business rules require uniqueness.

**Avoid Blindly Indexing Every Field**

Indexes should reflect real query patterns, not simply the existence of a field.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.customers.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    city: "Dhaka",
    status: "active"
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    city: "Gazipur",
    status: "inactive"
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 22,
    city: "Dhaka",
    status: "active"
  },
  {
    name: "David",
    email: "david@example.com",
    age: 35,
    city: "Chittagong",
    status: "active"
  }
]);
```

**Exercise: Basic Index Creation**

* Create an ascending index on `email`.
* Create a descending index on `age`.
* Inspect all indexes.
* Identify their generated names.

**Exercise: Nested Field Indexing**

Insert documents containing an `address` object.

Create an index on:

```javascript
{
  "address.city": 1
}
```

Execute queries using the nested city field and inspect the execution plan.

**Exercise: Unique Index**

* Create a unique index on `email`.
* Insert a document with a new email.
* Attempt to insert another document with the same email.
* Inspect the duplicate-key error.

**Exercise: Sparse Index**

* Insert documents with an existing `phone` field.
* Insert documents without a `phone` field.
* Create a sparse index.
* Compare queries using `$exists: true` and `$exists: false`.

**Exercise: Partial Index**

Create an index containing only active customers:

```javascript
db.customers.createIndex(
  {
    email: 1
  },
  {
    partialFilterExpression: {
      status: "active"
    }
  }
);
```

Execute a query filtering by both `status` and `email`.

Inspect whether MongoDB uses the partial index.

**Exercise: Query Analysis**

* Execute a query without an index.
* Inspect its execution plan.
* Create the appropriate single-field index.
* Execute the same query again.
* Compare `totalKeysExamined` and `totalDocsExamined`.
* Explain the differences.

# 🗁 Knowledge Check

* What is a single-field index?
* How do you create an ascending single-field index?
* How do you create a descending single-field index?
* How does MongoDB generate default index names?
* How can a custom index name be specified?
* Can a single-field index support range queries?
* How do you create an index on a nested document field?
* What happens when a single-field index is created on an array?
* What is the purpose of a unique index?
* How does a sparse index work?
* What is the difference between sparse and partial indexes?
* Why can a partial index be unavailable to certain queries?
* What is collation?
* What does `hint()` do?
* Why should forced index selection be used carefully?
* How can you verify whether a query uses a single-field index?
* Why should you avoid creating indexes on every field?

# 🗁 Key Takeaways

* A single-field index indexes one document field.
* `createIndex()` creates an index with ascending or descending ordering.
* Single-field indexes support equality, range, and sorting operations.
* Dot notation allows indexing nested document fields.
* Indexing an array field automatically creates a multikey index.
* Unique indexes enforce uniqueness.
* Sparse indexes include documents containing the indexed field.
* Partial indexes include only documents matching a filter expression.
* Collation determines language-aware string comparison behavior.
* `explain("executionStats")` helps verify index usage.
* `hint()` can force an index for controlled query execution.
* Effective index design balances read performance, write overhead, and storage.

# 🗁 Further Reading

* Single-Field Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-single/>
* Create Indexes: <https://www.mongodb.com/docs/manual/core/indexes/create-index/>
* Unique Indexes: <https://www.mongodb.com/docs/manual/core/index-unique/>
* Sparse Indexes: <https://www.mongodb.com/docs/manual/core/index-sparse/>
* Partial Indexes: <https://www.mongodb.com/docs/manual/core/index-partial/>
* Collation: <https://www.mongodb.com/docs/manual/reference/collation/>
* Query Plans: <https://www.mongodb.com/docs/manual/core/query-plans/>
* hint(): <https://www.mongodb.com/docs/manual/reference/method/cursor.hint/>
