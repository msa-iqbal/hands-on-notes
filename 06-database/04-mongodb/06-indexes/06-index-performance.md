# MongoDB Index Performance

MongoDB indexes improve query performance by allowing the database to locate documents without scanning an entire collection.

However, indexes are not automatically beneficial for every query.

Each index requires storage and maintenance. Insert, update, and delete operations may become more expensive when a collection contains many indexes.

**Index performance optimization** is the process of designing, analyzing, and maintaining indexes so that queries execute efficiently without introducing unnecessary storage and write overhead.

# 🗁 Why Index Performance Matters

Consider a collection containing millions of user documents:

```javascript
{
  _id: ObjectId("..."),
  name: "Alice",
  email: "alice@example.com",
  age: 28,
  city: "Dhaka",
  status: "active"
}
```

Suppose you execute:

```javascript
db.users.find({
  email: "alice@example.com"
});
```

Without an appropriate index, MongoDB may perform a collection scan.

A collection scan examines documents to identify matching records.

With an index:

```javascript
db.users.createIndex({
  email: 1
});
```

MongoDB can use the index to locate matching documents more efficiently.

The performance difference becomes especially important as collections grow.

# 🗁 Collection Scan vs Index Scan

MongoDB uses different execution strategies depending on available indexes and query requirements.

**Collection Scan (`COLLSCAN`)**

A collection scan examines documents in the collection.

Example:

```javascript
db.users.find({
  city: "Dhaka"
}).explain("executionStats");
```

If no suitable index exists, the execution plan may contain:

```javascript
{
  stage: "COLLSCAN"
}
```

Characteristics:

* Examines collection documents.
* Can be expensive for large collections.
* May be appropriate for small collections.
* Can be efficient when a query returns a large proportion of documents.

**Index Scan (`IXSCAN`)**

An index scan reads entries from an index.

Example:

```javascript
db.users.createIndex({
  city: 1
});

db.users.find({
  city: "Dhaka"
}).explain("executionStats");
```

The execution plan may contain:

```javascript
{
  stage: "IXSCAN"
}
```

Characteristics:

* Uses index entries to locate matching documents.
* Can reduce the number of documents examined.
* Requires index storage.
* Adds maintenance overhead to write operations.

An index scan is not automatically faster than a collection scan. The best execution strategy depends on selectivity, collection size, query shape, and other factors.

# 🗁 Understanding explain()

MongoDB provides `explain()` to inspect how queries are executed.

Syntax:

```javascript
db.collection.find(filter).explain();
```

Example:

```javascript
db.users.find({
  email: "alice@example.com"
}).explain("executionStats");
```

The `executionStats` mode executes the query and returns execution statistics.

Important fields include:

| Field | Description |
| --- | --- |
| `queryPlanner` | Information about query planning |
| `winningPlan` | Selected execution plan |
| `rejectedPlans` | Alternative plans considered by the planner |
| `executionStats` | Execution statistics |
| `nReturned` | Number of returned documents |
| `totalKeysExamined` | Number of index keys examined |
| `totalDocsExamined` | Number of documents examined |
| `executionTimeMillis` | Reported execution time in milliseconds |

Example simplified output:

```javascript
{
  executionStats: {
    nReturned: 1,
    totalKeysExamined: 1,
    totalDocsExamined: 1,
    executionTimeMillis: 2
  }
}
```

These values help determine whether an index is being used effectively.

# 🗁 Understanding totalKeysExamined

`totalKeysExamined` represents the number of index entries examined during query execution.

Example:

```javascript
{
  nReturned: 10,
  totalKeysExamined: 10
}
```

This indicates that ten index entries were examined to return ten documents.

A high number of examined keys relative to returned documents can indicate that an index is not sufficiently selective or that the query requires additional scanning.

However, a high key count is not automatically a problem. Some queries legitimately require many index entries.

# 🗁 Understanding totalDocsExamined

`totalDocsExamined` represents the number of documents examined during query execution.

Example:

```javascript
{
  nReturned: 10,
  totalDocsExamined: 10000
}
```

MongoDB examined ten thousand documents to return ten results.

This may indicate an inefficient execution plan.

Compare it with:

```javascript
{
  nReturned: 10,
  totalDocsExamined: 10
}
```

The second example examines substantially fewer documents.

The ratio between examined documents and returned documents is a useful diagnostic metric.

For example:

```text
Documents examined: 10,000
Documents returned: 10

Examination ratio: 1,000:1
```

A high ratio deserves investigation, but it does not prove that an index is missing. Query semantics, data distribution, and residual filtering also matter.

# 🗁 Understanding Execution Stages

MongoDB execution plans contain stages describing the work performed by the query engine.

Common stages include:

| Stage | Description |
| --- | --- |
| `COLLSCAN` | Scans collection documents |
| `IXSCAN` | Scans index entries |
| `FETCH` | Retrieves documents from the collection |
| `SORT` | Performs an in-memory sort |
| `LIMIT` | Restricts the number of returned documents |
| `SKIP` | Skips a specified number of results |
| `PROJECTION_SIMPLE` | Applies a simple projection |
| `OR` | Combines results from multiple query branches |

Example execution plan:

```javascript
{
  stage: "FETCH",
  inputStage: {
    stage: "IXSCAN",
    keyPattern: {
      email: 1
    }
  }
}
```

This simplified structure indicates that MongoDB scans the email index and fetches matching documents.

The actual execution plan may contain additional stages and metadata.

# 🗁 Covered Queries

A covered query is a query that MongoDB can satisfy entirely using an index without fetching documents from the collection.

Consider:

```javascript
db.users.find(
  {
    email: "alice@example.com"
  },
  {
    _id: 0,
    email: 1,
    name: 1
  }
);
```

Create a suitable compound index:

```javascript
db.users.createIndex({
  email: 1,
  name: 1
});
```

The index contains both fields required by the filter and projection.

Because `_id` is included by default in query results, it is explicitly excluded here.

MongoDB may satisfy the query directly from the index.

Inspect it:

```javascript
db.users.find(
  {
    email: "alice@example.com"
  },
  {
    _id: 0,
    email: 1,
    name: 1
  }
).explain("executionStats");
```

A covered query commonly has an execution plan that does not require a `FETCH` stage.

It can also be identified by comparing the examined-document count with the returned-document count:

```javascript
{
  nReturned: 1,
  totalKeysExamined: 1,
  totalDocsExamined: 0
}
```

Benefits:

* Reduces document retrieval.
* Can reduce disk I/O.
* Can improve query efficiency.
* Is useful for frequently executed read operations.

Covered queries have limitations. For example, multikey indexes and certain query operators impose additional restrictions.

# 🗁 Index Selectivity

Index selectivity describes how effectively an index distinguishes matching records from the rest of a collection.

A highly selective index identifies a relatively small subset of documents.

Consider a collection with one million users.

**High-selectivity field:**

```javascript
{
  email: "alice@example.com"
}
```

An email address is usually unique or nearly unique.

**Low-selectivity field:**

```javascript
{
  gender: "female"
}
```

Many documents may share the same value.

A query using a highly selective field can often benefit more from an index.

Example:

```javascript
db.users.createIndex({
  email: 1
});
```

Compare with:

```javascript
db.users.createIndex({
  gender: 1
});
```

The gender index may still be useful depending on the query, data distribution, and workload, but it may provide less filtering benefit.

Index selection should consider actual query patterns rather than field names alone.

# 🗁 Compound Index Performance

Compound indexes can support queries that filter or sort using multiple fields.

Example collection:

```javascript
{
  name: "Alice",
  city: "Dhaka",
  status: "active",
  age: 28
}
```

Suppose the application frequently executes:

```javascript
db.users.find({
  city: "Dhaka",
  status: "active"
}).sort({
  age: -1
});
```

A suitable compound index is:

```javascript
db.users.createIndex({
  city: 1,
  status: 1,
  age: -1
});
```

This index follows the Equality-Sort-Range guideline when the query has equality predicates on `city` and `status`, followed by sorting on `age`.

**ESR Guideline**

* Equality: fields matched using equality conditions.
* Sort: fields used for sorting.
* Range: fields matched using range conditions.

Example:

```javascript
db.orders.createIndex({
  status: 1,
  createdAt: -1,
  total: 1
});
```

This index may support:

```javascript
db.orders.find({
  status: "completed",
  total: {
    $gte: 100
  }
}).sort({
  createdAt: -1
});
```

ESR is a design guideline, not an absolute rule. A highly selective range predicate may justify a different field order, particularly when sorting is not required.

Always inspect the execution plan using representative data.

# 🗁 Indexing and Sorting

Sorting without a suitable index may require MongoDB to perform a blocking sort.

Example:

```javascript
db.users.find({
  city: "Dhaka"
}).sort({
  age: -1
}).explain("executionStats");
```

A plan containing a `SORT` stage indicates that MongoDB performs a sort operation rather than obtaining the requested order directly from the index.

Create a compound index:

```javascript
db.users.createIndex({
  city: 1,
  age: -1
});
```

Execute the query again:

```javascript
db.users.find({
  city: "Dhaka"
}).sort({
  age: -1
}).explain("executionStats");
```

A suitable index may allow MongoDB to return documents in the requested order without a blocking sort.

Index direction and field order matter for compound sorting.

A compound index can generally support its defined sort pattern or the complete inverse of that pattern, subject to the query's equality constraints and other index rules.

# 🗁 Index Intersection

MongoDB can sometimes use multiple indexes to satisfy a query.

This is known as index intersection.

Suppose the collection has two indexes:

```javascript
db.users.createIndex({
  city: 1
});

db.users.createIndex({
  status: 1
});
```

Query:

```javascript
db.users.find({
  city: "Dhaka",
  status: "active"
});
```

MongoDB may use both indexes and combine their results.

However, index intersection is not guaranteed.

For frequently executed queries involving both fields, a compound index may provide a more predictable and efficient access path:

```javascript
db.users.createIndex({
  city: 1,
  status: 1
});
```

Use `explain()` to determine which strategy MongoDB selects.

# 🗁 Index Cardinality

Cardinality refers to the number of distinct values in a field.

Examples:

| Field | Typical cardinality |
| --- | --- |
| Email | Very high |
| Username | Very high |
| City | Medium |
| Account status | Low |
| Boolean flag | Very low |

Fields with high cardinality often provide greater selectivity.

However, cardinality alone does not determine whether an index is useful.

A low-cardinality field can still be valuable when:

* A partial index targets a frequently queried subset.
* The application frequently filters by that field.
* The matching documents represent a small portion of the collection.
* The index supports an important sorting pattern.

# 🗁 Partial Index Performance

A partial index indexes only documents matching a specified filter expression.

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

This index contains email entries only for active users.

Query:

```javascript
db.users.find({
  status: "active",
  email: "alice@example.com"
});
```

MongoDB can use the partial index because the query includes the condition required by the index filter.

A query that does not establish the partial filter condition cannot safely use the index to answer the complete query.

Benefits:

* Smaller index size.
* Reduced index maintenance for excluded documents.
* Efficient access to frequently queried subsets.
* Useful for conditional uniqueness.

Partial indexes are especially valuable when only a subset of documents participates in common application queries.

# 🗁 Index Storage and Memory

Indexes consume disk storage and may also occupy memory through the storage engine's cache.

A collection with many large indexes can increase:

* Disk usage.
* Memory pressure.
* Write latency.
* Index maintenance overhead.
* Cache competition.

Inspect index statistics:

```javascript
db.users.stats();
```

Inspect individual index sizes:

```javascript
db.users.aggregate([
  {
    $indexStats: {}
  }
]);
```

The `$indexStats` stage reports index usage statistics for the current node.

It includes information such as:

* Index name.
* Number of accesses.
* Most recent access time.
* Host information.

Index usage statistics are not a complete measure of index value. An index may be used infrequently but still be important for critical operations.

# 🗁 Identifying Unused Indexes

MongoDB provides `$indexStats` to inspect index access patterns.

Example:

```javascript
db.users.aggregate([
  {
    $indexStats: {}
  }
]);
```

Example simplified result:

```javascript
{
  name: "city_1",
  accesses: {
    ops: 1200,
    since: ISODate("2026-01-01T00:00:00Z")
  }
}
```

The `ops` value represents recorded index accesses since the statistics began accumulating.

An index with zero recorded accesses may be a candidate for investigation.

Before removing an index, consider:

* How long the statistics have been collected.
* Whether the application has seasonal workloads.
* Whether scheduled jobs use the index.
* Whether rare but critical operations depend on it.
* Whether the index supports constraints such as uniqueness.

Do not remove an index solely because its access count is low.

# 🗁 Hidden Indexes

MongoDB supports hidden indexes.

A hidden index remains maintained by MongoDB but is not considered by the query planner.

Hidden indexes are useful for evaluating the impact of removing an index without immediately dropping it.

Hide an index:

```javascript
db.users.hideIndex("city_1");
```

Unhide it:

```javascript
db.users.unhideIndex("city_1");
```

Inspect index information:

```javascript
db.users.getIndexes();
```

A hidden index:

* Still consumes storage.
* Is still maintained during writes.
* Cannot be selected by the query planner.
* Can be restored without rebuilding the index.

A practical evaluation workflow:

* Identify a potentially unnecessary index.
* Hide it.
* Monitor query performance and application behavior.
* Unhide it if performance degrades.
* Drop it only after confirming that it is unnecessary.

Hidden indexes do not provide a complete guarantee that removing an index will be safe, especially if the evaluation period does not include all workload patterns.

# 🗁 Index Hints

MongoDB's query planner normally chooses an execution plan automatically.

The `hint()` method can force a query to use a specific index.

Example:

```javascript
db.users.find({
  city: "Dhaka"
}).hint({
  city: 1
});
```

You can also use an index name:

```javascript
db.users.find({
  city: "Dhaka"
}).hint("city_1");
```

Hints are useful for:

* Comparing execution strategies.
* Diagnosing query planner behavior.
* Controlled performance testing.
* Addressing a verified query-planning issue.

Avoid using hints as a default optimization technique.

A forced index may become inefficient when data distribution or workload patterns change.

# 🗁 Index Build Considerations

Creating an index on a large collection requires resources.

Index builds can consume:

* CPU.
* Memory.
* Disk I/O.
* Temporary storage.
* Replication and deployment resources.

Example:

```javascript
db.users.createIndex({
  email: 1
});
```

For large production collections, plan index creation carefully.

Consider:

* Collection size.
* Current workload.
* Available disk capacity.
* Replication topology.
* Deployment version.
* Operational impact.

Modern MongoDB index builds use an optimized build process. Older instructions involving explicit `background: true` index creation should not be treated as a current general requirement.

# 🗁 Index Maintenance

MongoDB maintains indexes automatically when documents are inserted, updated, or deleted.

For example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

If an email index exists, MongoDB adds the corresponding index entry.

When an indexed field changes:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      email: "alice.new@example.com"
    }
  }
);
```

MongoDB updates the relevant index entries.

When a document is deleted:

```javascript
db.users.deleteOne({
  email: "alice.new@example.com"
});
```

MongoDB removes the corresponding entries.

This automatic maintenance means application developers generally do not manually update index entries.

However, unnecessary indexes increase the amount of work MongoDB must perform during writes.

# 🗁 Write Performance and Indexes

Indexes improve many read operations but introduce write overhead.

Consider a collection with these indexes:

```javascript
db.users.createIndex({
  email: 1
});

db.users.createIndex({
  username: 1
});

db.users.createIndex({
  city: 1
});

db.users.createIndex({
  status: 1
});
```

Every insert may require MongoDB to maintain all relevant indexes.

Updates to indexed fields may also require index changes.

A practical indexing strategy should balance:

* Read performance.
* Write performance.
* Index storage.
* Query frequency.
* Query importance.
* Data distribution.

Do not create an index for every field simply because it might be useful someday.

# 🗁 Query Optimization Workflow

Use a repeatable process to improve query performance.

**Understand the Query**

Identify:

* Filter conditions.
* Sort requirements.
* Projection fields.
* Pagination behavior.
* Expected result size.
* Query frequency.

**Measure the Existing Plan**

```javascript
db.users.find({
  city: "Dhaka",
  status: "active"
}).explain("executionStats");
```

Record:

* Winning execution plan.
* `nReturned`.
* `totalKeysExamined`.
* `totalDocsExamined`.
* `executionTimeMillis`.

**Identify the Bottleneck**

Look for:

* Unexpected `COLLSCAN`.
* Excessive documents examined.
* Excessive index keys examined.
* Blocking `SORT`.
* Large result sets.
* Expensive document retrieval.

**Design an Appropriate Index**

Example:

```javascript
db.users.createIndex({
  city: 1,
  status: 1,
  createdAt: -1
});
```

**Measure Again**

```javascript
db.users.find({
  city: "Dhaka",
  status: "active"
}).sort({
  createdAt: -1
}).explain("executionStats");
```

Compare the execution statistics.

**Validate Under Realistic Workloads**

Test with representative document volumes, data distributions, and concurrent application traffic.

**Monitor Continuously**

Revisit index decisions as the application and dataset evolve.

# 🗁 Common Index Performance Mistakes

**Creating Too Many Indexes**

Every additional index introduces storage and write overhead.

**Ignoring Compound Index Field Order**

A compound index does not support every possible combination of its fields equally well.

**Indexing Low-Value Fields**

An index that rarely supports important queries may add cost without sufficient benefit.

**Ignoring Sort Requirements**

A query can use an index for filtering and still require a separate blocking sort.

**Using Regex Without Considering Indexability**

Case-insensitive regular expressions and patterns with leading wildcards often cannot efficiently use ordinary indexes.

**Using Large skip() Values**

Large offset pagination can require MongoDB to scan and discard many results.

Range-based pagination can be more efficient for deep pagination.

**Assuming IXSCAN Always Means Fast**

An index scan may still examine many keys and documents.

**Ignoring Write Overhead**

An index that improves a rarely executed read query may negatively affect a heavily written collection.

**Dropping Indexes Too Quickly**

Index usage statistics need sufficient observation time before making removal decisions.

# 🗁 Practical Performance Lab

Create a sample collection:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    city: "Dhaka",
    status: "active",
    age: 28
  },
  {
    name: "Bob",
    email: "bob@example.com",
    city: "Gazipur",
    status: "active",
    age: 32
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    city: "Dhaka",
    status: "inactive",
    age: 25
  },
  {
    name: "David",
    email: "david@example.com",
    city: "Dhaka",
    status: "active",
    age: 35
  }
]);
```

**Lab: Collection Scan**

Run:

```javascript
db.users.find({
  city: "Dhaka"
}).explain("executionStats");
```

Identify:

* Winning plan.
* Execution stage.
* Documents examined.
* Documents returned.

**Lab: Single-Field Index**

Create:

```javascript
db.users.createIndex({
  city: 1
});
```

Run the same query again.

Compare the execution plans.

**Lab: Compound Index**

Create:

```javascript
db.users.createIndex({
  city: 1,
  status: 1,
  age: -1
});
```

Execute:

```javascript
db.users.find({
  city: "Dhaka",
  status: "active"
}).sort({
  age: -1
}).explain("executionStats");
```

Investigate whether the index supports both filtering and sorting.

**Lab: Covered Query**

Create:

```javascript
db.users.createIndex({
  email: 1,
  name: 1
});
```

Run:

```javascript
db.users.find(
  {
    email: "alice@example.com"
  },
  {
    _id: 0,
    email: 1,
    name: 1
  }
).explain("executionStats");
```

Check whether MongoDB can execute the query without fetching documents.

**Lab: Index Statistics**

Run:

```javascript
db.users.aggregate([
  {
    $indexStats: {}
  }
]);
```

Identify which indexes have recorded accesses.

**Lab: Hidden Index**

Hide the city index:

```javascript
db.users.hideIndex("city_1");
```

Execute the city query again and inspect its plan.

Restore the index:

```javascript
db.users.unhideIndex("city_1");
```

Compare the results.

# 🗁 Knowledge Check

* What is the difference between `COLLSCAN` and `IXSCAN`?
* What does `explain("executionStats")` provide?
* What does `totalKeysExamined` represent?
* What does `totalDocsExamined` represent?
* What is a covered query?
* Why is `_id` sometimes excluded from a projection?
* What is index selectivity?
* How does cardinality influence index design?
* What is the ESR guideline?
* How can a compound index support sorting?
* What is index intersection?
* What is a partial index?
* What does `$indexStats` report?
* Why should unused indexes be investigated before removal?
* What is a hidden index?
* How does `hint()` influence query planning?
* How do indexes affect write performance?
* Why is an index scan not always faster than a collection scan?
* How would you investigate a slow MongoDB query?

# 🗁 Key Takeaways

* Indexes reduce the amount of data MongoDB may need to examine.
* `COLLSCAN` scans collection documents, while `IXSCAN` scans index entries.
* `explain("executionStats")` is essential for investigating query execution.
* `totalKeysExamined` and `totalDocsExamined` help identify inefficient access patterns.
* Covered queries can avoid fetching documents from the collection.
* Index selectivity and cardinality influence index effectiveness.
* Compound index field order matters.
* The ESR guideline helps organize compound indexes.
* Partial indexes can reduce storage and maintenance costs.
* `$indexStats` helps investigate index usage.
* Hidden indexes allow controlled evaluation before dropping an index.
* `hint()` is useful for testing but should not replace normal query planning.
* Excessive indexing increases storage and write overhead.
* Index design should be based on measured application workloads.

# 🗁 Further Reading

* Indexes: <https://www.mongodb.com/docs/manual/indexes/>
* Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
* Query Optimization: <https://www.mongodb.com/docs/manual/core/query-optimization/>
* Covered Queries: <https://www.mongodb.com/docs/manual/core/query-optimization/#covered-query>
* Index Selectivity: <https://www.mongodb.com/docs/manual/tutorial/create-queries-that-ensure-selectivity/>
* Compound Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/>
* Partial Indexes: <https://www.mongodb.com/docs/manual/core/index-partial/>
* Hidden Indexes: <https://www.mongodb.com/docs/manual/core/index-hidden/>
* Index Statistics: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/indexStats/>
* Index Hints: <https://www.mongodb.com/docs/manual/reference/method/cursor.hint/>
