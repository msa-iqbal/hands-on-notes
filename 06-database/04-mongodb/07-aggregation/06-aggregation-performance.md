# MongoDB Aggregation Performance

MongoDB aggregation pipelines can process large amounts of data, perform complex calculations, join collections, and generate analytical results.

However, poorly designed pipelines can consume excessive CPU, memory, disk I/O, and network resources.

Aggregation performance optimization focuses on reducing unnecessary document processing, using indexes effectively, minimizing intermediate data, and understanding how MongoDB executes pipeline stages.

# 🗁 Understanding Aggregation Performance

An aggregation pipeline consists of multiple stages that process documents sequentially.

Example:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $unwind: "$products"
  },
  {
    $group: {
      _id: "$products.category",
      totalRevenue: {
        $sum: {
          $multiply: [
            "$products.price",
            "$products.quantity"
          ]
        }
      }
    }
  },
  {
    $sort: {
      totalRevenue: -1
    }
  }
]);
```

Each stage performs a particular operation.

Performance depends on factors such as:

* Number of input documents.
* Number of documents produced by each stage.
* Document size.
* Index availability.
* Complexity of expressions.
* Memory consumption.
* Disk spilling.
* Join operations.
* Data distribution.
* Server resources.

A pipeline that processes fewer documents and smaller intermediate results will generally require fewer resources.

# 🗁 Understanding Pipeline Optimization

MongoDB includes an aggregation pipeline optimizer.

It analyzes pipeline stages and can transform their execution plan while preserving the pipeline's semantics.

Common optimizations include:

* Moving `$match` before projection stages when possible.
* Splitting filters and moving independent predicates earlier.
* Coalescing compatible stages.
* Optimizing `$sort` and `$limit` combinations.
* Reducing unnecessary field processing.
* Using indexes for eligible initial pipeline operations.

The optimized pipeline may differ from the pipeline written by the developer.

You should not assume that every stage executes exactly where it appears in the original pipeline.

# 🗁 Place $match Early

One of the most important optimization techniques is filtering documents as early as possible.

Consider:

```javascript
db.orders.aggregate([
  {
    $project: {
      orderNumber: 1,
      customer: 1,
      amount: 1,
      status: 1
    }
  },
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  }
]);
```

A better logical pipeline is:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $project: {
      orderNumber: 1,
      customer: 1,
      amount: 1
    }
  },
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  }
]);
```

The early filter reduces the number of documents processed by later stages.

MongoDB can automatically move eligible `$match` predicates before projection stages. Writing pipelines with clear early filters still makes their intent easier to understand and helps expose opportunities for index use.

# 🗁 Use Indexes for Initial Filtering

An initial `$match` can use indexes on the collection.

Example:

```javascript
db.orders.createIndex({
  status: 1
});
```

Aggregation:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$customer",
      totalAmount: {
        $sum: "$amount"
      }
    }
  }
]);
```

The index can help locate matching documents without scanning the entire collection.

For multiple filter fields, a compound index may be more appropriate.

```javascript
db.orders.createIndex({
  status: 1,
  createdAt: -1
});
```

Example query:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed",
      createdAt: {
        $gte: ISODate("2026-01-01T00:00:00Z")
      }
    }
  }
]);
```

Index field order matters. Design compound indexes according to actual query predicates, sort requirements, and data selectivity.

# 🗁 Understanding $sort Performance

Sorting large datasets can require significant resources.

Example:

```javascript
db.orders.aggregate([
  {
    $sort: {
      createdAt: -1
    }
  }
]);
```

If no suitable index supports the requested order, MongoDB may perform a blocking sort.

A blocking sort must collect sufficient input before producing ordered output.

Create an index:

```javascript
db.orders.createIndex({
  createdAt: -1
});
```

This index may allow MongoDB to provide the requested order directly.

For filtering and sorting together:

```javascript
db.orders.createIndex({
  status: 1,
  createdAt: -1
});
```

Pipeline:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $sort: {
      createdAt: -1
    }
  }
]);
```

The compound index supports the equality filter followed by the requested sort.

Always verify index use with `explain()`.

# 🗁 Optimize $sort with $limit

When a pipeline sorts documents and then limits the result, MongoDB can coalesce compatible `$sort` and `$limit` stages.

Example:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: -1
    }
  },
  {
    $limit: 10
  }
]);
```

Instead of retaining the entire sorted result, MongoDB can use a top-k sorting strategy that maintains only the best candidates needed for the limit.

This can significantly reduce memory requirements.

The optimization does not eliminate all sorting work, and a suitable index may be even more efficient.

# 🗁 Minimize Documents Before $unwind

The `$unwind` stage creates additional pipeline documents from array elements.

Consider:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  },
  {
    $match: {
      status: "completed"
    }
  }
]);
```

If an order contains many products, unwinding all orders before filtering can create unnecessary intermediate documents.

Prefer:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $unwind: "$products"
  }
]);
```

This filters parent documents before expanding their arrays.

The number of generated documents can be approximated by:

\[
N_{\text{output}} =
\sum_{i=1}^{N_{\text{input}}} A_i
\]

Where:

* \(N_{\text{input}}\) is the number of input documents.
* \(A_i\) is the number of elements in the array of document \(i\).

Filtering before unwinding can substantially reduce this expansion.

# 🗁 Filter Array Elements Before $unwind

Sometimes only certain elements of an array are needed.

You can use `$filter` to remove unnecessary elements before unwinding.

Example:

```javascript
db.orders.aggregate([
  {
    $set: {
      products: {
        $filter: {
          input: "$products",
          as: "product",
          cond: {
            $gte: [
              "$$product.price",
              100
            ]
          }
        }
      }
    }
  },
  {
    $unwind: "$products"
  }
]);
```

This keeps only products priced at least 100 before creating individual pipeline documents.

For arrays that are potentially missing or null, handle those cases using expressions such as `$ifNull` or `$isArray`.

This approach is useful when a document contains large arrays but only a subset of elements is relevant.

# 🗁 Optimize $lookup

`$lookup` can be expensive when joining large collections.

Example:

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "user"
    }
  }
]);
```

Important optimization techniques:

* Create an appropriate index on the foreign join field.
* Filter unnecessary input documents before the lookup.
* Project only required fields from the foreign collection.
* Avoid producing unnecessarily large joined arrays.
* Use pipeline-based lookup when foreign filtering or transformation is required.
* Inspect the execution plan and lookup statistics.

The `_id` field already has a unique index in ordinary MongoDB collections.

For a custom foreign join field:

```javascript
db.users.createIndex({
  email: 1
});
```

Example:

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "customerEmail",
      foreignField: "email",
      as: "customer"
    }
  }
]);
```

An index on `users.email` can help the foreign equality match.

# 🗁 Use Pipeline-Based $lookup Carefully

A pipeline-based lookup allows filtering foreign documents before they are returned.

Example:

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "payments",
      let: {
        orderId: "$_id"
      },
      pipeline: [
        {
          $match: {
            $expr: {
              $eq: [
                "$orderId",
                "$$orderId"
              ]
            }
          }
        },
        {
          $match: {
            status: "completed"
          }
        },
        {
          $project: {
            _id: 0,
            amount: 1,
            status: 1
          }
        }
      ],
      as: "payments"
    }
  }
]);
```

This limits the joined data to completed payments and selected fields.

For index use with `$expr` inside a lookup pipeline, MongoDB has specific restrictions. Variable comparisons must satisfy supported index-use conditions, and multikey indexes have additional limitations.

Do not assume every correlated lookup condition can use an index.

# 🗁 Optimize $group

The `$group` stage can consume substantial memory when it processes many documents or creates many distinct groups.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalRevenue: {
        $sum: "$amount"
      }
    }
  }
]);
```

Optimization techniques:

* Filter unnecessary documents before grouping.
* Reduce the number of grouping keys where appropriate.
* Avoid collecting large arrays with `$push` unless required.
* Avoid grouping by unnecessarily large embedded documents.
* Use indexes for eligible grouping patterns.
* Monitor memory and disk spilling.
* Consider pre-aggregated or materialized reporting data for repeated expensive calculations.

Grouping by a high-cardinality field can produce many groups.

For example, grouping by a unique order ID creates approximately one group per order and may provide little aggregation benefit.

# 🗁 Index Optimization for $group

Some `$group` operations can benefit from suitable indexes.

For example, when a pipeline sorts by a grouping field and uses `$first` or `$last`, MongoDB can sometimes optimize the operation to retrieve the first or last document of each group using an index.

Example:

```javascript
db.sales.createIndex({
  category: 1,
  price: -1
});
```

Pipeline:

```javascript
db.sales.aggregate([
  {
    $sort: {
      category: 1,
      price: -1
    }
  },
  {
    $group: {
      _id: "$category",
      highestPricedProduct: {
        $first: "$product"
      }
    }
  }
]);
```

This pattern may benefit from the compound index, depending on the exact pipeline and execution plan.

It is an optimization opportunity, not a guarantee.

# 🗁 Reduce Intermediate Document Size

Large intermediate documents increase processing and memory requirements.

Consider:

```javascript
db.orders.aggregate([
  {
    $project: {
      orderNumber: 1,
      customer: 1,
      amount: 1,
      createdAt: 1,
      internalNotes: 1,
      largeMetadata: 1
    }
  }
]);
```

If later stages only require `customer` and `amount`, the other fields are unnecessary.

A narrower projection can make the intended data requirements explicit:

```javascript
db.orders.aggregate([
  {
    $project: {
      customer: 1,
      amount: 1
    }
  },
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  }
]);
```

MongoDB can automatically perform field-pruning optimizations, so an early `$project` is not guaranteed to improve performance.

Use it when it simplifies the pipeline or materially reduces data passed between expensive stages.

# 🗁 Understand $facet Memory Limits

The `$facet` stage runs multiple sub-pipelines over the same input documents.

Example:

```javascript
db.products.aggregate([
  {
    $facet: {
      priceStatistics: [
        {
          $group: {
            _id: null,
            averagePrice: {
              $avg: "$price"
            },
            maximumPrice: {
              $max: "$price"
            }
          }
        }
      ],
      categories: [
        {
          $group: {
            _id: "$category",
            count: {
              $sum: 1
            }
          }
        }
      ]
    }
  }
]);
```

Important considerations:

* Each facet processes the input stream independently.
* The facet result is combined into a single output document.
* `$facet` has a 100 MB limit for its constructed result document during the stage.
* `allowDiskUse` does not remove this `$facet` limit.
* The final BSON document must still satisfy the 16 MiB document size limit.

Avoid using `$facet` to build extremely large arrays or unbounded result sets.

# 🗁 Understanding Memory and Disk Spilling

Some aggregation stages need memory to process their input.

Examples include:

* `$sort`.
* `$group`.
* `$bucket`.
* `$bucketAuto`.
* `$setWindowFields`.

When eligible stages exceed their memory threshold, MongoDB can spill temporary data to disk if disk use is permitted.

Configure disk usage at the command level:

```javascript
db.orders.aggregate(
  [
    {
      $group: {
        _id: "$customer",
        totalSpent: {
          $sum: "$amount"
        }
      }
    }
  ],
  {
    allowDiskUse: true
  }
);
```

MongoDB also provides the `allowDiskUseByDefault` server parameter in supported versions.

When disk use is enabled, eligible stages can write temporary files instead of failing solely because of their memory requirements.

Disk spilling has costs:

* Additional disk I/O.
* Increased execution time.
* Temporary storage consumption.
* More pressure on storage devices.

Use it as a resource-management option, not as the first solution to an inefficient pipeline.

# 🗁 Understanding explain()

`explain()` provides information about how MongoDB executes an aggregation pipeline.

It helps identify:

* Collection scans.
* Index scans.
* Blocking sorts.
* Documents examined.
* Index keys examined.
* Execution statistics.
* Winning query plans.
* Aggregation execution stages.

Basic syntax:

```javascript
db.orders.explain().aggregate([
  {
    $match: {
      status: "completed"
    }
  }
]);
```

For execution statistics:

```javascript
db.orders.explain("executionStats").aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  }
]);
```

For query planner information:

```javascript
db.orders.explain("queryPlanner").aggregate([
  {
    $match: {
      status: "completed"
    }
  }
]);
```

For all supported verbosity information:

```javascript
db.orders.explain("allPlansExecution").aggregate([
  {
    $match: {
      status: "completed"
    }
  }
]);
```

The exact execution-plan structure depends on the MongoDB version and execution engine.

# 🗁 Important explain() Metrics

| Metric | Meaning |
| --- | --- |
| `nReturned` | Number of documents returned by the relevant execution plan |
| `totalKeysExamined` | Number of index keys examined |
| `totalDocsExamined` | Number of documents examined |
| `executionTimeMillis` | Reported execution time |
| `winningPlan` | Selected execution plan |
| `IXSCAN` | Index scan |
| `COLLSCAN` | Collection scan |
| `FETCH` | Retrieves documents after index access |
| `SORT` | Sort operation represented in the execution plan |

These metrics help identify inefficient query patterns.

# 🗁 Understanding totalDocsExamined

Suppose a query returns 100 documents but examines 100,000 documents.

```text
nReturned: 100
totalDocsExamined: 100000
```

This indicates that MongoDB examined many more documents than it returned.

A suitable index or more selective filter may reduce the amount of work.

However, a high examination count is not automatically a problem. It must be interpreted in the context of the query, collection size, data distribution, and execution plan.

# 🗁 Understanding totalKeysExamined

Suppose an index scan examines 50,000 keys but returns only 100 documents.

```text
nReturned: 100
totalKeysExamined: 50000
```

The index may be scanning a large range of entries.

Consider:

* Whether the index field order matches the query.
* Whether the filter is selective.
* Whether a compound index is appropriate.
* Whether the query can use a more restrictive index range.

A useful diagnostic ratio is:

\[
\text{Keys Examined Ratio}
=

\frac{\text{totalKeysExamined}}{\text{nReturned}}
\]

And:

\[
\text{Documents Examined Ratio}
=

\frac{\text{totalDocsExamined}}{\text{nReturned}}
\]

These ratios are useful indicators, not universal performance targets.

Handle zero returned documents separately because division by zero is undefined.

# 🗁 Understanding COLLSCAN and IXSCAN

**COLLSCAN**

A collection scan examines documents directly.

Example plan stage:

```javascript
{
  stage: "COLLSCAN"
}
```

This may be reasonable for small collections or queries that return a large portion of the collection.

**IXSCAN**

An index scan examines index entries.

Example plan stage:

```javascript
{
  stage: "IXSCAN",
  keyPattern: {
    status: 1
  }
}
```

An index scan can reduce document examination, but it is not automatically faster than a collection scan.

The actual performance depends on selectivity, index size, memory, disk access, and the number of documents returned.

# 🗁 Explain Pipeline Optimization

You can inspect an aggregation pipeline using:

```javascript
db.orders.explain("executionStats").aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $sort: {
      createdAt: -1
    }
  },
  {
    $limit: 20
  },
  {
    $project: {
      orderNumber: 1,
      customer: 1,
      amount: 1,
      createdAt: 1
    }
  }
]);
```

Look for:

* Whether the initial filter uses an index.
* Whether the sort is index-supported.
* Whether a blocking sort is necessary.
* How many documents are examined.
* How many documents are returned.
* Whether the pipeline has unnecessary processing stages.

Do not optimize based only on the number of stages. A longer pipeline can be more efficient than a shorter one.

# 🗁 Monitor Aggregation Performance

MongoDB provides multiple tools for investigating database performance.

**Database Profiler**

The database profiler records database operations according to its configured profiling level.

Inspect the current profiling status:

```javascript
db.getProfilingStatus();
```

Enable profiling for slow operations:

```javascript
db.setProfilingLevel(1, {
  slowms: 100
});
```

Inspect recorded operations:

```javascript
db.system.profile.find().sort({
  ts: -1
});
```

The profiler adds overhead and stores records in a capped collection. Configure it carefully and avoid leaving aggressive profiling enabled without a reason.

**Current Operations**

Inspect currently running operations:

```javascript
db.currentOp({
  active: true
});
```

This can help identify long-running operations.

**Server Monitoring**

Monitoring tools can provide information about:

* CPU utilization.
* Memory consumption.
* Disk I/O.
* Query execution.
* Operation latency.
* Connections.
* Replication activity.
* Storage usage.

MongoDB Atlas also provides built-in monitoring and performance analysis features.

# 🗁 Use maxTimeMS

`maxTimeMS` limits how long an aggregation operation may execute.

Example:

```javascript
db.orders.aggregate(
  [
    {
      $match: {
        status: "completed"
      }
    },
    {
      $group: {
        _id: "$customer",
        totalSpent: {
          $sum: "$amount"
        }
      }
    }
  ],
  {
    maxTimeMS: 5000
  }
);
```

The operation is subject to a maximum execution time of 5,000 milliseconds.

If the limit is exceeded, MongoDB can terminate the operation with an execution-time-limit error.

`maxTimeMS` is useful for controlling expensive operations, but it does not make a slow pipeline faster.

# 🗁 Avoid Excessive Data Materialization

In application code, calling `.toArray()` retrieves all remaining cursor results into application memory.

Example:

```javascript
const results = await db.collection("orders")
  .aggregate(pipeline)
  .toArray();
```

For large result sets, this can consume substantial application memory.

An alternative is cursor iteration:

```javascript
const cursor = db.collection("orders")
  .aggregate(pipeline);

for await (const document of cursor) {
  console.log(document);
}
```

Cursor-based processing allows the application to consume results incrementally.

For large exports, reports, and background processing, avoid loading the entire result set into memory unnecessarily.

# 🗁 Use Materialized Results for Repeated Aggregations

Some analytical queries are expensive but do not need to be recalculated for every request.

MongoDB provides `$merge` and `$out` to write aggregation results into collections.

Example using `$merge`:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      },
      totalOrders: {
        $sum: 1
      }
    }
  },
  {
    $merge: {
      into: "customer_sales_summary",
      on: "_id",
      whenMatched: "replace",
      whenNotMatched: "insert"
    }
  }
]);
```

The pipeline stores its results in `customer_sales_summary`.

Subsequent application queries can read the precomputed summary instead of repeating the entire aggregation.

This approach is useful for:

* Dashboards.
* Reporting systems.
* Daily summaries.
* Analytics.
* Expensive recurring calculations.

The summary must be refreshed or incrementally maintained according to the application's data freshness requirements.

# 🗁 Common Performance Mistakes

**Filtering Too Late**

Unnecessary documents are processed by later stages.

Move eligible filters earlier.

**Unnecessary $unwind**

Expanding large arrays creates additional pipeline documents.

Filter parent documents and array elements before unwinding when possible.

**Missing Foreign Indexes**

Lookup operations can become expensive when the foreign join field lacks a suitable index.

Review the join pattern and index requirements.

**Unnecessary $sort**

Sorting a large dataset without a business requirement wastes resources.

Remove unnecessary sorting stages.

**Grouping on High-Cardinality Fields**

Grouping by unique identifiers may create a large number of groups.

Choose grouping keys according to the reporting requirement.

**Excessive $push**

Collecting large arrays can create oversized intermediate documents and memory pressure.

Return only the values required.

**Ignoring Disk Spilling**

Allowing large stages to spill to disk may prevent memory-limit failures, but can introduce substantial I/O overhead.

Investigate why the stage needs so many resources.

**Using explain() Incorrectly**

A single execution-time measurement is not enough to establish performance.

Compare execution statistics, repeat measurements under representative conditions, and consider system load and cache state.

**Returning Too Much Data to Applications**

Loading huge aggregation results into memory can affect application performance.

Use cursors and bounded result sets.

# 🗁 Aggregation Performance Checklist

Use this checklist when reviewing a production pipeline:

* [ ] Filter documents early with selective `$match` stages.
* [ ] Verify indexes support initial filters.
* [ ] Check compound index field order.
* [ ] Avoid unnecessary `$unwind` operations.
* [ ] Filter array elements before unwinding when appropriate.
* [ ] Ensure foreign join fields have suitable indexes.
* [ ] Limit the amount of data returned by `$lookup`.
* [ ] Avoid unnecessary sorting.
* [ ] Use `$sort` with `$limit` for bounded top-N results.
* [ ] Reduce unnecessary grouping keys.
* [ ] Avoid unnecessarily large accumulator arrays.
* [ ] Understand memory limits and disk spilling.
* [ ] Inspect execution plans using `explain()`.
* [ ] Monitor `totalDocsExamined` and `totalKeysExamined`.
* [ ] Use `maxTimeMS` where appropriate.
* [ ] Process large result sets through cursors.
* [ ] Consider materialized results for repeated expensive reports.
* [ ] Benchmark under representative production workloads.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    status: "completed",
    amount: 1200,
    createdAt: ISODate("2026-01-05T10:00:00Z"),
    products: [
      {
        name: "Laptop",
        price: 1200,
        quantity: 1
      },
      {
        name: "Mouse",
        price: 50,
        quantity: 2
      }
    ]
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    status: "pending",
    amount: 100,
    createdAt: ISODate("2026-01-10T10:00:00Z"),
    products: [
      {
        name: "Keyboard",
        price: 100,
        quantity: 1
      }
    ]
  },
  {
    orderNumber: "ORD-003",
    customer: "Alice",
    status: "completed",
    amount: 400,
    createdAt: ISODate("2026-02-10T10:00:00Z"),
    products: [
      {
        name: "Monitor",
        price: 400,
        quantity: 1
      }
    ]
  }
]);
```

**Exercise: Index Optimization**

* Create an index on `status`.
* Create a compound index on `status` and `createdAt`.
* Compare an indexed filter with a collection scan.
* Inspect the execution plan.
* Compare `totalDocsExamined` and `totalKeysExamined`.

**Exercise: Pipeline Optimization**

* Build a pipeline that filters completed orders.
* Calculate total spending per customer.
* Sort customers by spending.
* Inspect the execution plan.
* Identify stages that can be optimized.

**Exercise: Array Optimization**

* Unwind the products array.
* Filter products priced above 100.
* Compare filtering before and after unwinding.
* Measure the number of documents processed.

**Exercise: Lookup Optimization**

* Join orders with users.
* Create an index on the foreign join field.
* Project only the required user fields.
* Compare lookup behavior with and without an appropriate index.

**Exercise: Memory Management**

* Build an aggregation with `$group` and `$sort`.
* Execute it with `allowDiskUse: true`.
* Compare the execution behavior.
* Identify when disk spilling is necessary.

**Exercise: Materialized Reporting**

* Calculate total spending per customer.
* Store results using `$merge`.
* Query the summary collection.
* Update the summary after adding new orders.

# 🗁 Knowledge Check

* What factors influence aggregation performance?
* What does the aggregation pipeline optimizer do?
* Why should selective `$match` stages appear early?
* How can indexes support aggregation pipelines?
* Why can `$sort` be expensive?
* What is the top-k sorting optimization?
* Why can `$unwind` increase processing costs?
* How can `$filter` reduce unnecessary array processing?
* Why are indexes important for `$lookup`?
* What makes pipeline-based lookup expensive?
* Why can `$group` consume substantial memory?
* What is the effect of grouping by a high-cardinality field?
* Why is `$facet` subject to memory constraints?
* What does `allowDiskUse` do?
* What is the difference between `COLLSCAN` and `IXSCAN`?
* What does `totalDocsExamined` measure?
* What does `totalKeysExamined` measure?
* Why should execution plans be inspected?
* What does `maxTimeMS` control?
* Why are cursors useful for large result sets?
* When should materialized aggregation results be considered?

# 🗁 Key Takeaways

* Aggregation performance depends on document volume, indexes, stage complexity, memory, and data distribution.
* MongoDB automatically optimizes eligible pipeline stages.
* Early selective `$match` stages reduce unnecessary processing.
* Suitable indexes can support filtering and sorting.
* `$sort` and `$limit` can benefit from top-k optimization.
* `$unwind` can multiply intermediate document counts.
* `$filter` can reduce array elements before unwinding.
* `$lookup` benefits from suitable indexes on foreign join fields.
* `$group` can consume significant memory, especially with many distinct groups.
* `$facet` has specific memory and document-size constraints.
* `allowDiskUse` permits eligible stages to spill temporary data to disk.
* `explain()` reveals execution plans and performance statistics.
* `totalDocsExamined` and `totalKeysExamined` help identify inefficient queries.
* `maxTimeMS` limits execution time.
* Cursor-based application processing avoids unnecessary result materialization.
* `$merge` and `$out` support materialized aggregation results.
* Performance optimization should be validated using representative workloads.

# 🗁 Further Reading

* Aggregation Pipeline Optimization: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/>
* Aggregation Pipeline Limits: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-limits/>
* Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
* Explain Command: <https://www.mongodb.com/docs/manual/reference/command/explain/>
* Aggregation Pipeline Indexes: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline/>
* Query Optimization: <https://www.mongodb.com/docs/manual/core/query-optimization/>
* Indexing Strategies: <https://www.mongodb.com/docs/manual/applications/indexes/>
* Database Profiler: <https://www.mongodb.com/docs/manual/tutorial/manage-the-database-profiler/>
* `$merge`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/merge/>
* `$out`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/out/>
