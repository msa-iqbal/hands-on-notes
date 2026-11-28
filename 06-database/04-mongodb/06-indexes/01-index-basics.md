# MongoDB Index Basics

Indexes are special data structures that MongoDB uses to improve the speed of queries and certain database operations.

Without an appropriate index, MongoDB may need to examine every document in a collection to find matching records. This process is called a **collection scan**.

With an appropriate index, MongoDB can locate matching documents more efficiently by searching indexed values instead of examining the entire collection.

Indexes are essential for building high-performance MongoDB applications, especially when collections contain large amounts of data.

# 🗁 Understanding Indexes

Consider a collection containing thousands of users:

```javascript
db.users.find({
  email: "alice@example.com"
});
```

Without an index on `email`, MongoDB may examine every document to find the matching user.

This is a collection scan.

Now create an index:

```javascript
db.users.createIndex({
  email: 1
});
```

MongoDB can use this index to locate matching documents more efficiently.

An index stores selected field values in an ordered data structure, along with references to the corresponding documents.

Conceptually, an index might look like this:

```text
Email Index

alice@example.com  -> Document A
bob@example.com    -> Document B
charlie@example.com -> Document C
david@example.com  -> Document D
```

The actual internal structure depends on the index type. MongoDB's default index type is B-tree-based.

# 🗁 Why Indexes Are Important

Indexes improve several database operations.

**Faster Query Execution**

Indexes help MongoDB find matching documents without scanning the entire collection.

**Efficient Sorting**

An appropriate index can provide documents in the requested sort order without requiring an in-memory sort.

**Unique Value Enforcement**

Unique indexes prevent duplicate values in indexed fields or combinations of fields.

**Efficient Range Queries**

Indexes can support comparisons such as:

```javascript
db.products.find({
  price: {
    $gte: 100,
    $lte: 500
  }
});
```

**Improved Data Access**

Indexes are particularly useful for frequently queried fields, filtering, sorting, and certain aggregation operations.

# 🗁 How MongoDB Indexes Work

MongoDB stores index entries separately from the actual documents.

For example, consider:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 22
  }
]);
```

Create an index on `email`:

```javascript
db.users.createIndex({
  email: 1
});
```

Conceptually, MongoDB maintains an index structure:

```text
Index: email_1

alice@example.com
  |
  +-- Reference to Alice's document

bob@example.com
  |
  +-- Reference to Bob's document

charlie@example.com
  |
  +-- Reference to Charlie's document
```

When executing:

```javascript
db.users.find({
  email: "bob@example.com"
});
```

MongoDB can:

* Search the email index.
* Locate the matching index entry.
* Retrieve the corresponding document.
* Return the result.

The exact execution strategy depends on the query, index availability, data distribution, and query planner decisions.

# 🗁 Collection Scan vs Index Scan

MongoDB uses different execution stages depending on whether an index is selected.

**Collection Scan (COLLSCAN)**

A collection scan examines documents in the collection to find matching records.

```javascript
db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

Without a suitable index, the execution plan may contain:

```text
COLLSCAN
```

**Index Scan (IXSCAN)**

An index scan searches an index to locate matching entries.

```javascript
db.users.createIndex({
  email: 1
});

db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

The execution plan may contain:

```text
IXSCAN
```

**Comparison**

| Feature | COLLSCAN | IXSCAN |
| --- | --- | --- |
| Search method | Examines collection documents | Searches an index |
| Performance | Can become expensive for large collections | Often faster for selective queries |
| Index required | No | Yes |
| Document examination | May examine many documents | Often examines fewer documents |
| Storage overhead | No additional index required | Requires index storage |

An index scan is not automatically faster for every query. When a query returns a large proportion of the collection, a collection scan can sometimes be more efficient.

# 🗁 The Default _id Index

MongoDB automatically creates a unique index on the `_id` field when a collection is created.

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

MongoDB generates an `_id` value if one is not supplied.

The default index is:

```javascript
{
  _id: 1
}
```

Inspect the index:

```javascript
db.users.getIndexes();
```

The `_id` index provides:

* Efficient lookup by document identifier.
* Unique `_id` values.
* Index-based sorting by `_id`.
* A default index for every ordinary collection.

The `_id` field is immutable after document creation.

The `_id` index cannot be dropped through ordinary index-management operations.

# 🗁 Index Direction

MongoDB supports ascending and descending index directions.

**Ascending Index**

```javascript
db.users.createIndex({
  age: 1
});
```

The value `1` represents ascending order.

**Descending Index**

```javascript
db.users.createIndex({
  age: -1
});
```

The value `-1` represents descending order.

Both index directions can support equality queries and some sorting patterns.

For a single-field index, MongoDB can traverse the index in either direction to support ascending or descending sorting.

Example:

```javascript
db.users.find()
  .sort({
    age: 1
  });
```

Or:

```javascript
db.users.find()
  .sort({
    age: -1
  });
```

For compound indexes, field direction and sort direction combinations matter.

# 🗁 Types of MongoDB Indexes

MongoDB provides several index types for different data structures and query requirements.

| Index Type | Purpose |
| --- | --- |
| Single-field index | Indexes one field. |
| Compound index | Indexes multiple fields. |
| Multikey index | Indexes values stored in arrays. |
| Text index | Supports text search. |
| Geospatial index | Supports location-based queries. |
| Hashed index | Indexes hashed field values. |
| Wildcard index | Supports queries across unknown or changing field names. |
| TTL index | Automatically removes expired documents. |
| Unique index | Prevents duplicate indexed values. |
| Partial index | Indexes only documents matching a filter. |
| Sparse index | Includes only documents containing the indexed field. |
| Clustered index | Stores collection documents according to an index key. |

Some of these describe index structures, while others describe index options or specialized behavior. For example, a unique index can be a single-field or compound index.

# 🗁 Creating an Index

Use `createIndex()` to create an index.

Syntax:

```javascript
db.collection.createIndex(
  {
    field: direction
  }
);
```

Example:

```javascript
db.users.createIndex({
  email: 1
});
```

MongoDB creates an ascending index on `email`.

Create a descending index:

```javascript
db.products.createIndex({
  price: -1
});
```

Create an index with a custom name:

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

Custom names make indexes easier to identify and manage.

# 🗁 Creating Multiple Indexes

Use `createIndexes()` to create multiple indexes in one command.

Example:

```javascript
db.users.createIndexes([
  {
    key: {
      email: 1
    },
    name: "email_index"
  },
  {
    key: {
      age: 1
    },
    name: "age_index"
  },
  {
    key: {
      createdAt: -1
    },
    name: "created_at_index"
  }
]);
```

This creates multiple indexes on the collection.

Creating multiple indexes should be based on actual query requirements because each additional index consumes storage and adds write overhead.

# 🗁 Viewing Existing Indexes

Use `getIndexes()` to inspect indexes on a collection.

```javascript
db.users.getIndexes();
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
      email: 1
    },
    name: "email_1"
  }
]
```

Important properties:

| Property | Description |
| --- | --- |
| `v` | Index version. |
| `key` | Indexed fields and their directions or index types. |
| `name` | Index name. |
| `unique` | Indicates whether the index enforces uniqueness. |
| `sparse` | Indicates whether the index is sparse. |
| `expireAfterSeconds` | TTL expiration setting, when applicable. |
| `partialFilterExpression` | Filter defining a partial index. |

Not every index contains every property.

# 🗁 Checking Index Usage with explain()

The `explain()` method helps analyze how MongoDB executes queries.

Example:

```javascript
db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

Important execution statistics include:

| Property | Description |
| --- | --- |
| `nReturned` | Number of documents returned. |
| `totalKeysExamined` | Number of index entries examined. |
| `totalDocsExamined` | Number of documents examined. |
| `executionTimeMillis` | Reported execution time in milliseconds. |
| `winningPlan` | Selected execution plan. |
| `rejectedPlans` | Alternative plans considered by the query planner, when available. |

Common execution stages:

* `COLLSCAN` — collection scan.
* `IXSCAN` — index scan.
* `FETCH` — retrieves documents after index scanning.
* `SORT` — performs a sort stage.
* `LIMIT` — limits the number of returned documents.

Example:

```javascript
db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

After creating an index:

```javascript
db.users.createIndex({
  email: 1
});
```

Run the same explain command again and compare the execution plans.

**Important:** `executionTimeMillis` is affected by caching, system load, data size, and other environmental factors. Do not evaluate an index solely from one timing measurement.

# 🗁 Covered Queries

A covered query is a query that MongoDB can satisfy entirely using an index without retrieving the corresponding collection documents.

Example collection:

```javascript
{
  name: "Alice",
  email: "alice@example.com",
  age: 25
}
```

Create a compound index:

```javascript
db.users.createIndex({
  email: 1,
  age: 1
});
```

Execute a query using only indexed fields:

```javascript
db.users.find(
  {
    email: "alice@example.com"
  },
  {
    _id: 0,
    email: 1,
    age: 1
  }
);
```

The index contains the filter field and the projected fields.

MongoDB may satisfy this query without fetching the original document.

Check the execution plan:

```javascript
db.users.find(
  {
    email: "alice@example.com"
  },
  {
    _id: 0,
    email: 1,
    age: 1
  }
).explain("executionStats");
```

A covered query generally has:

* An index scan.
* No document fetch stage for the query result.
* `totalDocsExamined: 0`.

The default `_id` field must be excluded if it is not present in the index and the query is intended to be covered.

# 🗁 Index Selectivity

Index selectivity describes how effectively an index narrows down the documents matching a query.

A highly selective field has many distinct values relative to the number of documents.

Example:

```text
Collection: 100,000 users

email:
  Most values are unique.

country:
  Many users share the same country.

active:
  Only true or false.
```

An index on `email` is generally more selective than an index on `active`.

**High Selectivity**

```javascript
db.users.createIndex({
  email: 1
});
```

An email query usually identifies very few documents.

**Low Selectivity**

```javascript
db.users.createIndex({
  active: 1
});
```

A query for `active: true` may match a large proportion of the collection.

Low selectivity does not automatically make an index useless. Its value depends on the query, data distribution, and other fields involved.

# 🗁 Indexes and Write Performance

Indexes improve read performance but introduce additional write costs.

When MongoDB inserts a document, it must update relevant indexes.

When an indexed field changes, MongoDB must update the corresponding index entries.

When a document is deleted, its relevant index entries must also be removed.

**Benefits**

* Faster queries.
* Efficient sorting.
* Efficient range lookups.
* Unique constraint enforcement.
* Support for covered queries.

**Costs**

* Additional disk storage.
* Additional memory usage when index pages are cached.
* Slower insert operations.
* Additional update overhead.
* Additional delete overhead.
* Index maintenance and operational complexity.

The goal is not to create as many indexes as possible. The goal is to create the right indexes for the application's workload.

# 🗁 Index Storage and Memory

Indexes consume disk space and may use memory through MongoDB's storage engine cache.

Inspect collection statistics:

```javascript
db.users.stats();
```

Important statistics include:

| Property | Description |
| --- | --- |
| `count` | Number of documents. |
| `size` | Logical data size. |
| `storageSize` | Allocated storage size for collection data. |
| `totalIndexSize` | Total index storage size. |
| `totalSize` | Combined collection and index storage size, where reported. |
| `indexSizes` | Storage size of individual indexes. |

Index memory requirements depend on workload, index size, access patterns, and available system memory.

A frequently accessed index that fits in the effective cache can provide better performance than an index that repeatedly requires disk reads.

# 🗁 Dropping an Index

Use `dropIndex()` to remove an index.

Syntax:

```javascript
db.collection.dropIndex("index_name");
```

Example:

```javascript
db.users.dropIndex("email_1");
```

Remove an index using its key specification:

```javascript
db.users.dropIndex({
  email: 1
});
```

Remove all removable indexes:

```javascript
db.users.dropIndexes();
```

The default `_id` index cannot be removed through this command.

Before removing an index, inspect the application's query workload to ensure it is not needed by important operations.

# 🗁 Rebuilding Indexes

MongoDB provides index management and maintenance commands.

For example:

```javascript
db.users.reIndex();
```

However, `reIndex()` is deprecated in modern MongoDB versions and is not recommended as a routine index-maintenance operation.

MongoDB generally manages index maintenance automatically.

For a specific index that needs to be recreated, an operational approach may involve dropping and recreating it, with appropriate planning for production workloads.

# 🗁 Index Intersection

MongoDB can sometimes use multiple indexes to satisfy a query. This is known as index intersection.

Suppose a collection has separate indexes:

```javascript
db.users.createIndex({
  age: 1
});

db.users.createIndex({
  city: 1
});
```

A query filters on both fields:

```javascript
db.users.find({
  age: 25,
  city: "Dhaka"
});
```

MongoDB's query planner may consider combining index results.

However, index intersection is not guaranteed and may not be as efficient as a compound index.

For frequently executed queries involving the same combination of fields, a compound index may be a better design.

# 🗁 Index Design Fundamentals

Good index design starts with understanding application queries.

Consider:

```javascript
db.orders.find({
  status: "pending",
  customerId: 1001
}).sort({
  createdAt: -1
});
```

A compound index might be:

```javascript
db.orders.createIndex({
  status: 1,
  customerId: 1,
  createdAt: -1
});
```

The index is designed around the query's filter and sort fields.

Important considerations:

* Identify frequent queries.
* Identify equality, range, and sort conditions.
* Consider compound indexes when multiple fields are queried together.
* Consider field order carefully.
* Evaluate index selectivity.
* Avoid unnecessary duplicate indexes.
* Use `explain("executionStats")` to verify query plans.
* Measure performance with realistic data and workloads.

A common starting guideline for compound index ordering is the Equality-Sort-Range principle:

* Equality fields first.
* Sort fields next.
* Range fields after those, depending on the query and index design.

This is a guideline rather than an absolute rule. Workload characteristics and query requirements determine the best index.

# 🗁 Indexes in Production Applications

Index creation and removal can affect production workloads.

MongoDB supports index builds designed to operate while applications continue accessing the collection.

However, index builds still consume CPU, memory, disk I/O, and storage resources.

Production index management should consider:

* Collection size.
* Write traffic.
* Available disk space.
* Replication behavior.
* Index build duration.
* Application query patterns.
* Deployment and rollback procedures.

Use index names that clearly describe their purpose.

Example:

```javascript
db.orders.createIndex(
  {
    customerId: 1,
    createdAt: -1
  },
  {
    name: "customer_orders_by_date"
  }
);
```

A meaningful name makes index inspection and operational troubleshooting easier.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "Electronics",
    price: 1200,
    stock: 10
  },
  {
    name: "Smartphone",
    category: "Electronics",
    price: 800,
    stock: 25
  },
  {
    name: "Keyboard",
    category: "Accessories",
    price: 80,
    stock: 50
  },
  {
    name: "Monitor",
    category: "Electronics",
    price: 350,
    stock: 15
  },
  {
    name: "Mouse",
    category: "Accessories",
    price: 40,
    stock: 100
  }
]);
```

**Exercise: Basic Indexes**

* Inspect the default `_id` index.
* Create an ascending index on `name`.
* Create a descending index on `price`.
* Inspect all indexes using `getIndexes()`.

**Exercise: Query Performance**

* Execute a query filtering by `category`.
* Inspect the execution plan.
* Create an index on `category`.
* Execute the query again.
* Compare `COLLSCAN` and `IXSCAN`.

**Exercise: Index Management**

* Create an index with a custom name.
* Inspect index storage using `stats()`.
* Remove the custom index.
* Verify that it no longer exists.

**Exercise: Covered Queries**

* Create a compound index on `category` and `price`.
* Query only those fields.
* Exclude `_id` from the projection.
* Inspect the execution plan.
* Determine whether MongoDB can satisfy the query using only the index.

**Exercise: Index Design**

Consider this query:

```javascript
db.products.find({
  category: "Electronics",
  stock: {
    $gt: 10
  }
}).sort({
  price: -1
});
```

* Identify the equality field.
* Identify the range field.
* Identify the sort field.
* Design a compound index.
* Compare the execution plan before and after creating it.

**Exercise: Index Selectivity**

* Compare indexes on `category` and `name`.
* Observe the number of matching documents.
* Inspect `totalKeysExamined`.
* Inspect `totalDocsExamined`.
* Explain how selectivity affects index usefulness.

# 🗁 Knowledge Check

* What is a MongoDB index?
* Why are indexes important?
* What is a collection scan?
* What does `IXSCAN` mean?
* What is the default index created by MongoDB?
* What is the difference between ascending and descending indexes?
* What does `createIndex()` do?
* How can multiple indexes be created?
* How can existing indexes be inspected?
* What does `explain("executionStats")` provide?
* What is a covered query?
* What does index selectivity mean?
* How do indexes affect write performance?
* Why do indexes consume additional storage?
* How can an index be removed?
* What is index intersection?
* What is the purpose of compound indexes?
* What is the Equality-Sort-Range guideline?
* Why should unnecessary indexes be avoided?
* How should indexes be evaluated in production?

# 🗁 Key Takeaways

* Indexes improve query performance by providing efficient access paths to documents.
* MongoDB automatically creates a unique index on `_id`.
* `createIndex()` creates indexes, while `getIndexes()` inspects them.
* `COLLSCAN` represents a collection scan, and `IXSCAN` represents an index scan.
* Indexes can support filtering, sorting, range queries, and covered queries.
* Selectivity influences how effectively an index narrows query results.
* Indexes consume storage and introduce write overhead.
* Compound indexes support queries involving multiple fields.
* `explain("executionStats")` helps evaluate query execution.
* Effective index design should reflect real application workloads.

# 🗁 Further Reading

* MongoDB Indexes: <https://www.mongodb.com/docs/manual/indexes/>
* Create Indexes: <https://www.mongodb.com/docs/manual/core/indexes/create-index/>
* Default `_id` Index: <https://www.mongodb.com/docs/manual/indexes/#default-_id-index>
* Index Types: <https://www.mongodb.com/docs/manual/core/indexes/index-types/>
* Index Properties: <https://www.mongodb.com/docs/manual/core/indexes/index-properties/>
* Index Intersection: <https://www.mongodb.com/docs/manual/core/index-intersection/>
* Covered Queries: <https://www.mongodb.com/docs/manual/core/query-optimization/#run-covered-queries>
* Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
* Index Strategies: <https://www.mongodb.com/docs/manual/applications/indexes/>
