# MongoDB Compound Index

A **compound index** is an index that contains multiple fields from MongoDB documents.

It allows MongoDB to efficiently execute queries that filter, sort, or perform range operations using combinations of fields.

Compound indexes are particularly useful when an application frequently queries multiple fields together.

For example, an e-commerce application might frequently retrieve orders using:

* Customer ID
* Order status
* Creation date

Instead of creating separate indexes for every field, a compound index can support several related query patterns.

# 🗁 Understanding Compound Indexes

Consider an `orders` collection:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
    customerId: 1001,
    status: "completed",
    total: 250,
    createdAt: ISODate("2026-01-10")
  },
  {
    orderNumber: "ORD-002",
    customerId: 1002,
    status: "pending",
    total: 150,
    createdAt: ISODate("2026-01-12")
  },
  {
    orderNumber: "ORD-003",
    customerId: 1001,
    status: "pending",
    total: 400,
    createdAt: ISODate("2026-01-15")
  },
  {
    orderNumber: "ORD-004",
    customerId: 1003,
    status: "completed",
    total: 300,
    createdAt: ISODate("2026-01-18")
  }
]);
```

Suppose the application frequently executes:

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
});
```

You could create separate indexes:

```javascript
db.orders.createIndex({
  customerId: 1
});

db.orders.createIndex({
  status: 1
});
```

However, a compound index can directly represent the combination:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1
});
```

This creates an index containing both fields.

Conceptually:

```text
Compound Index: customerId_1_status_1

customerId     status
-------------------------
1001           completed
1001           pending
1002           pending
1003           completed
```

MongoDB orders compound index entries according to the indexed field sequence and their specified directions.

# 🗁 Compound Index Syntax

Use `createIndex()` with multiple fields.

Syntax:

```javascript
db.collection.createIndex({
  field1: direction,
  field2: direction,
  field3: direction
});
```

Example:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1,
  createdAt: -1
});
```

This index contains:

* `customerId` in ascending order.
* `status` in ascending order.
* `createdAt` in descending order.

The order in which fields appear is important because it determines the index's ordering and which query prefixes it can efficiently support.

# 🗁 Field Order in Compound Indexes

Compound index field order is one of the most important concepts in MongoDB index design.

Consider:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1,
  createdAt: -1
});
```

The index follows this field order:

```text
customerId → status → createdAt
```

MongoDB can efficiently use the index for queries involving its leading fields.

This behavior is called the **prefix property**.

For this index, the available prefixes are:

```text
customerId

customerId + status

customerId + status + createdAt
```

Queries using these prefixes can benefit from the index.

Example:

**Query using the first field**

```javascript
db.orders.find({
  customerId: 1001
});
```

**Query using the first two fields**

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
});
```

**Query using all fields**

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
}).sort({
  createdAt: -1
});
```

These queries align with the compound index structure.

However, a query using only a non-prefix field may not efficiently use the index.

Example:

```javascript
db.orders.find({
  status: "pending"
});
```

Because `status` is not the leading field, this query generally cannot use the index as an efficient direct lookup on `status`.

MongoDB may still choose to scan the index in some circumstances, but that does not make it equivalent to having an index beginning with `status`.

# 🗁 Compound Index and Prefixes

A compound index supports queries on its leading field or consecutive leading fields.

Consider:

```javascript
db.users.createIndex({
  country: 1,
  city: 1,
  age: 1
});
```

Supported index prefixes:

```text
country

country + city

country + city + age
```

Example queries:

```javascript
db.users.find({
  country: "Bangladesh"
});
```

```javascript
db.users.find({
  country: "Bangladesh",
  city: "Dhaka"
});
```

```javascript
db.users.find({
  country: "Bangladesh",
  city: "Dhaka",
  age: 25
});
```

A query using only `city` does not use the index as an efficient prefix lookup:

```javascript
db.users.find({
  city: "Dhaka"
});
```

If this query is important, consider a separate index beginning with `city`.

# 🗁 Compound Index and Equality-Sort-Range

The **Equality-Sort-Range (ESR)** guideline is a useful starting point for arranging fields in compound indexes.

The general ordering is:

* Equality fields first.
* Sort fields next.
* Range fields after those.

Consider this query:

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending",
  total: {
    $gte: 100
  }
}).sort({
  createdAt: -1
});
```

Identify the query conditions:

| Field | Operation | Category |
| --- | --- | --- |
| `customerId` | Exact match | Equality |
| `status` | Exact match | Equality |
| `createdAt` | Descending sort | Sort |
| `total` | Greater than or equal | Range |

A compound index following the ESR guideline:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1,
  createdAt: -1,
  total: 1
});
```

The index places equality fields first, followed by the sort field and then the range field.

This arrangement can help MongoDB satisfy the equality conditions and requested ordering before applying the range condition.

**Important:** ESR is a guideline, not an absolute rule. In some workloads, placing a highly selective range field earlier can reduce the number of index entries examined, even if it prevents the index from fully satisfying the requested sort. Benchmark both approaches using realistic data.

# 🗁 Equality Conditions in Compound Indexes

Equality conditions match specific values.

Example:

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
});
```

A suitable compound index:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1
});
```

Both equality fields are represented in the index.

When several equality fields are present, their relative order is generally flexible for queries that specify all of them. However, their order still matters for other query prefixes and sorting requirements.

# 🗁 Sorting with Compound Indexes

Compound indexes can support sorting when the requested sort pattern matches the index order or its complete inverse, subject to the query's equality conditions.

Create an index:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1
});
```

Query with an equality filter and descending sort:

```javascript
db.orders.find({
  customerId: 1001
}).sort({
  createdAt: -1
});
```

MongoDB can use the index to locate the customer's orders and retrieve them in descending date order.

The same index can also support the complete inverse sort:

```javascript
db.orders.find({
  customerId: 1001
}).sort({
  createdAt: 1
});
```

But it cannot generally support every arbitrary combination of directions.

Consider an index:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1
});
```

The following sort patterns align with the index:

```javascript
.sort({
  customerId: 1,
  createdAt: -1
});
```

```javascript
.sort({
  customerId: -1,
  createdAt: 1
});
```

The following mixed pattern does not align with the index or its complete inverse:

```javascript
.sort({
  customerId: 1,
  createdAt: 1
});
```

Equality predicates on leading fields can allow sorting by a later index field without including the equality field in the sort specification.

# 🗁 Compound Index and Range Queries

Range queries use operators such as:

* `$gt`
* `$gte`
* `$lt`
* `$lte`
* `$ne`
* `$in`

Example:

```javascript
db.orders.find({
  customerId: 1001,
  total: {
    $gte: 100,
    $lte: 500
  }
});
```

Create a compound index:

```javascript
db.orders.createIndex({
  customerId: 1,
  total: 1
});
```

MongoDB can use the equality condition on `customerId` and the range condition on `total`.

This is a common compound index pattern.

For complex queries involving equality, range, and sorting, test different index arrangements rather than assuming one ordering is optimal.

# 🗁 Compound Index Direction

Each field in a compound index can have its own direction.

Example:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1,
  total: 1
});
```

The index directions are:

| Field | Direction |
| --- | --- |
| `customerId` | Ascending |
| `createdAt` | Descending |
| `total` | Ascending |

Direction becomes especially important when supporting compound sorting.

For example:

```javascript
db.orders.find({
  customerId: 1001
}).sort({
  createdAt: -1,
  total: 1
});
```

This sort pattern matches the relevant index ordering after the equality condition on `customerId`.

# 🗁 Compound Index with Unique Constraint

A compound unique index enforces uniqueness across the combination of indexed field values.

Example:

```javascript
db.users.createIndex(
  {
    country: 1,
    username: 1
  },
  {
    unique: true
  }
);
```

This allows the same username to exist in different countries but prevents duplicate combinations of `country` and `username`.

Example:

```javascript
{
  country: "Bangladesh",
  username: "alice"
}
```

This combination cannot appear twice.

However, this is allowed:

```javascript
{
  country: "India",
  username: "alice"
}
```

Because the complete indexed combination is different.

Compound unique indexes are useful for enforcing business rules involving multiple fields.

# 🗁 Compound Index with Partial Filter

A compound index can also be partial.

Example:

```javascript
db.orders.createIndex(
  {
    customerId: 1,
    createdAt: -1
  },
  {
    partialFilterExpression: {
      status: "pending"
    }
  }
);
```

This index includes only documents whose status is `pending`.

A matching query:

```javascript
db.orders.find({
  status: "pending",
  customerId: 1001
}).sort({
  createdAt: -1
});
```

MongoDB can use the index because the query includes the partial filter condition.

This approach can reduce index storage when only a subset of documents is relevant to a particular workload.

# 🗁 Compound Index and Multikey Fields

Compound indexes can include array fields, but multikey indexes have additional restrictions.

Example:

```javascript
db.products.insertOne({
  name: "Laptop",
  category: "Electronics",
  tags: ["computer", "portable"]
});
```

Create a compound index:

```javascript
db.products.createIndex({
  category: 1,
  tags: 1
});
```

MongoDB creates a compound multikey index because `tags` is an array.

An important restriction is that a compound multikey index cannot index more than one array-valued field in the same document.

For example, this index may fail when a document contains arrays in both fields:

```javascript
db.products.createIndex({
  tags: 1,
  categories: 1
});
```

If both fields contain arrays in the same document, MongoDB cannot create this compound multikey index.

# 🗁 Compound Index and Index Intersection

MongoDB can sometimes combine separate indexes to support a query.

Suppose these indexes exist:

```javascript
db.orders.createIndex({
  customerId: 1
});

db.orders.createIndex({
  status: 1
});
```

Query:

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
});
```

MongoDB may consider index intersection.

However, a compound index may be more efficient:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1
});
```

A compound index directly represents the combined query pattern.

Index intersection is not guaranteed, and MongoDB may select a different execution plan based on its cost estimates.

# 🗁 Viewing Compound Indexes

Use `getIndexes()` to inspect existing indexes:

```javascript
db.orders.getIndexes();
```

Example output:

```javascript
[
  {
    v: 2,
    key: {
      _id: 1
    },
    name: "_id_"
  },
  {
    v: 2,
    key: {
      customerId: 1,
      status: 1,
      createdAt: -1
    },
    name: "customerId_1_status_1_createdAt_-1"
  }
]
```

The `key` object shows:

* Which fields are indexed.
* The order of the fields.
* The direction of each field.

# 🗁 Analyzing Compound Indexes with explain()

Use `explain("executionStats")` to understand how MongoDB executes a query.

Example:

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
}).sort({
  createdAt: -1
}).explain("executionStats");
```

Important execution statistics:

| Property | Description |
| --- | --- |
| `winningPlan` | Selected execution plan. |
| `IXSCAN` | Index scan stage. |
| `COLLSCAN` | Collection scan stage. |
| `SORT` | Separate sorting stage. |
| `totalKeysExamined` | Index entries examined. |
| `totalDocsExamined` | Documents examined. |
| `nReturned` | Documents returned. |

A well-designed compound index may:

* Reduce the number of index entries examined.
* Reduce document examination.
* Support the requested sorting.
* Avoid an additional `SORT` stage.

Example:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1,
  createdAt: -1
});
```

Run the query again and inspect the execution plan.

Do not assume that the presence of `IXSCAN` alone proves an efficient query. Examine the number of keys and documents examined relative to the number of results returned.

# 🗁 Common Compound Index Design Mistakes

**Ignoring Field Order**

An index on:

```javascript
{
  customerId: 1,
  status: 1
}
```

is not equivalent to:

```javascript
{
  status: 1,
  customerId: 1
}
```

The leading field determines the index prefixes.

**Creating Separate Indexes for Every Field**

Separate indexes may work, but a compound index can better support recurring combinations of filters and sorts.

**Ignoring Sort Requirements**

An index may support filtering but still require a separate sorting stage.

**Creating Oversized Indexes**

Adding unnecessary fields increases index storage and write overhead.

**Assuming ESR Is Absolute**

Different data distributions and query patterns may require different field arrangements.

**Ignoring Actual Query Plans**

Always examine execution statistics using representative data.

# 🗁 Compound Index Design Workflow

A practical index design process:

**Understand the Query**

Identify the fields used for filtering, sorting, and range conditions.

**Identify Query Frequency**

Prioritize frequently executed and performance-critical queries.

**Choose Field Order**

Use the ESR guideline as a starting point.

**Create the Index**

Create an index matching the intended query pattern.

**Inspect the Execution Plan**

Use `explain("executionStats")`.

**Measure Performance**

Compare keys examined, documents examined, execution time, and resource consumption.

**Review Index Usage**

Remove indexes that are unnecessary or redundant after evaluating the complete application workload.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.orders.insertMany([
  {
    orderId: 1,
    customerId: 1001,
    status: "pending",
    total: 250,
    createdAt: ISODate("2026-01-10")
  },
  {
    orderId: 2,
    customerId: 1001,
    status: "completed",
    total: 500,
    createdAt: ISODate("2026-01-12")
  },
  {
    orderId: 3,
    customerId: 1002,
    status: "pending",
    total: 150,
    createdAt: ISODate("2026-01-15")
  },
  {
    orderId: 4,
    customerId: 1002,
    status: "completed",
    total: 700,
    createdAt: ISODate("2026-01-18")
  },
  {
    orderId: 5,
    customerId: 1001,
    status: "pending",
    total: 350,
    createdAt: ISODate("2026-01-20")
  }
]);
```

**Exercise: Create a Compound Index**

Create an index on:

```javascript
{
  customerId: 1,
  status: 1
}
```

Execute queries using:

* `customerId`
* `customerId` and `status`
* `status` alone

Inspect the execution plans and compare their index usage.

**Exercise: Test Index Prefixes**

Create:

```javascript
db.orders.createIndex({
  customerId: 1,
  status: 1,
  createdAt: -1
});
```

Test the following query patterns:

```javascript
db.orders.find({
  customerId: 1001
});
```

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
});
```

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending"
}).sort({
  createdAt: -1
});
```

Then test a query using only `status` and explain the difference.

**Exercise: Test Sorting**

Create:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1
});
```

Test these sort patterns:

```javascript
db.orders.find({
  customerId: 1001
}).sort({
  createdAt: -1
});
```

```javascript
db.orders.find({
  customerId: 1001
}).sort({
  createdAt: 1
});
```

Inspect whether a separate `SORT` stage is needed.

**Exercise: Apply ESR**

Consider:

```javascript
db.orders.find({
  customerId: 1001,
  status: "pending",
  total: {
    $gte: 200
  }
}).sort({
  createdAt: -1
});
```

Identify equality, sort, and range fields.

Design an ESR-based compound index and explain why the fields appear in that order.

**Exercise: Unique Compound Index**

Create a collection containing `country` and `username`.

Create a unique compound index on both fields.

Verify that:

* The same username can exist in different countries.
* The same country and username combination cannot appear twice.

**Exercise: Performance Comparison**

* Execute a multi-field query without a compound index.
* Inspect its execution plan.
* Create an appropriate compound index.
* Execute the query again.
* Compare `totalKeysExamined`, `totalDocsExamined`, and sorting stages.

# 🗁 Knowledge Check

* What is a compound index?
* How is it different from a single-field index?
* Why does field order matter?
* What is the compound index prefix property?
* Which prefixes are supported by an index on `country`, `city`, and `age`?
* Why is a query using only the second field generally less efficient?
* What does the Equality-Sort-Range guideline mean?
* How can a compound index support sorting?
* Why are index directions important?
* What is a compound unique index?
* How does a partial compound index work?
* What restrictions apply to compound multikey indexes?
* What is index intersection?
* When might a compound index be preferable to separate indexes?
* How do you analyze a compound index using `explain()`?
* Why should index design be based on real query patterns?

# 🗁 Key Takeaways

* A compound index contains multiple indexed fields.
* Field order determines index ordering and supported prefixes.
* Queries using leading index fields can benefit from the prefix property.
* The ESR guideline helps organize equality, sort, and range fields.
* Compound indexes can support filtering and sorting together.
* Index directions matter for compound sort patterns.
* Unique compound indexes enforce uniqueness across field combinations.
* Partial compound indexes can reduce unnecessary index entries.
* Compound multikey indexes have restrictions on multiple array fields.
* Index intersection is possible, but a compound index may better represent recurring query patterns.
* `explain("executionStats")` helps evaluate compound index effectiveness.
* Good index design balances query performance, write overhead, and storage.

# 🗁 Further Reading

* Compound Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/>
* Compound Index Prefixes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/#index-prefixes>
* Compound Index Sort Order: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/sort-order/>
* ESR Guideline: <https://www.mongodb.com/docs/manual/tutorial/equality-sort-range-guideline/>
* Unique Indexes: <https://www.mongodb.com/docs/manual/core/index-unique/>
* Partial Indexes: <https://www.mongodb.com/docs/manual/core/index-partial/>
* Multikey Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-multikey/>
* Index Intersection: <https://www.mongodb.com/docs/manual/core/index-intersection/>
* Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
