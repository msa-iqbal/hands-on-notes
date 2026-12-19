# Sharding Performance

MongoDB sharding improves database scalability by distributing data and workloads across multiple shards. However, adding more shards does not automatically make a database faster.

Sharding performance depends on shard-key design, query routing, data distribution, indexing, network communication, hardware capacity, and application access patterns.

A poorly designed sharded cluster can introduce additional latency, uneven workloads, excessive network traffic, and unnecessary operational complexity.

This document covers the major factors that affect MongoDB sharding performance and explains how to diagnose and optimize them.

# 🗁 Understanding Sharding Performance

A sharded cluster distributes database operations across multiple shards.

For example:

```text
                 Application
                      |
                      v
                 mongos Router
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Shard 1     Shard 2     Shard 3
          |           |           |
       CPU/RAM     CPU/RAM     CPU/RAM
       Storage     Storage     Storage
```

The performance of this architecture depends on how effectively MongoDB distributes operations.

Important performance factors include:

* Query routing efficiency.
* Shard-key cardinality and distribution.
* Read and write workload distribution.
* Index design.
* Chunk distribution.
* Network latency.
* Replication overhead.
* CPU, memory, and storage capacity.
* Connection management.
* Aggregation and transaction behavior.

The goal is not simply to distribute data evenly. The goal is to distribute both data and workload effectively.

# 🗁 Targeted Queries vs Scatter-Gather Queries

Query routing is one of the most important factors affecting sharded cluster performance.

**Targeted queries**

A targeted query includes sufficient shard-key information for MongoDB to identify the relevant shard or shards.

Example shard key:

```javascript
{
  customerId: 1
}
```

Targeted query:

```javascript
db.orders.find({
  customerId: 501
});
```

MongoDB can route this query to the shard responsible for the corresponding shard-key range.

Advantages:

* Fewer shard requests.
* Less unnecessary network traffic.
* Reduced work across the cluster.
* Potentially lower query latency.

**Scatter-gather queries**

A scatter-gather query requires MongoDB to contact multiple shards.

Example:

```javascript
db.orders.find({
  status: "completed"
});
```

Because this query does not contain the shard key, MongoDB may need to query every shard.

```text
                  mongos
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Shard 1    Shard 2    Shard 3
          |          |          |
          +----------+----------+
                     |
               Merge Results
```

Potential disadvantages:

* More network communication.
* Increased CPU consumption.
* More work across multiple shards.
* Higher tail latency.
* Increased coordination and result-merging overhead.

Scatter-gather queries are not inherently incorrect. Some application queries genuinely need data from multiple shards.

The objective is to avoid unnecessary scatter-gather operations on latency-sensitive paths.

# 🗁 Shard-Key Selection and Performance

Shard-key design has a major influence on performance.

A good shard key should consider:

* Cardinality.
* Value frequency.
* Write distribution.
* Read patterns.
* Range-query requirements.
* Data growth.
* Update frequency.

Consider these examples:

**Poor shard-key candidate**

```javascript
{
  status: 1
}
```

If a collection contains only a few possible status values, the key has low cardinality.

This can create large, indivisible key ranges and uneven distribution.

**Another potentially problematic candidate**

```javascript
{
  createdAt: 1
}
```

A monotonically increasing timestamp can concentrate new writes toward the range containing the newest values.

This can create a write hotspot.

**Potentially better compound candidate**

```javascript
{
  region: 1,
  customerId: 1
}
```

This can provide more granular partitioning when the values and application access patterns are sufficiently distributed.

However, a compound key is not automatically better. Its effectiveness depends on actual value distribution and query patterns.

# 🗁 Hashed vs Ranged Sharding Performance

MongoDB supports different shard-key strategies.

| Characteristic | Ranged Sharding | Hashed Sharding |
| --- | --- | --- |
| Distribution | Based on ordered values | Based on hashed values |
| Range queries | Often efficient | Generally less efficient |
| Sequential writes | Can create hotspots | Usually distributes sequential values better |
| Equality queries | Can be targeted | Can be targeted |
| Ordering | Preserves shard-key order | Does not preserve original value order |
| Typical use | Range-oriented workloads | More uniform distribution of values |

**Ranged sharding example:**

```javascript
sh.shardCollection(
  "shop.orders",
  {
    customerId: 1
  }
);
```

Ranged sharding is useful when applications frequently query contiguous shard-key ranges.

**Hashed sharding example:**

```javascript
db.orders.createIndex({
  customerId: "hashed"
});

sh.shardCollection(
  "shop.orders",
  {
    customerId: "hashed"
  }
);
```

Hashed sharding can distribute sequential values more uniformly.

However, range queries on the original shard-key value can require contacting multiple shards.

**Selection principle:**

Choose ranged sharding when ordered access and range queries are important.

Choose hashed sharding when distributing high-volume equality-oriented workloads is more important than preserving key order.

# 🗁 Write Distribution and Hotspots

A write hotspot occurs when a disproportionate amount of write traffic is directed toward one shard or a small portion of the cluster.

Example:

```text
Shard 1:
  10% of writes

Shard 2:
  15% of writes

Shard 3:
  75% of writes
```

Even if the collection's data is distributed across all three shards, the third shard can become a performance bottleneck.

Common causes include:

* Monotonically increasing ranged shard keys.
* Low-cardinality shard keys.
* Highly frequent shard-key values.
* Uneven application traffic.
* Poor compound shard-key design.

**Potential solutions:**

* Reevaluate the shard-key pattern.
* Consider hashed sharding.
* Use a compound shard key with better distribution characteristics.
* Evaluate resharding when the existing key is unsuitable.
* Monitor write distribution rather than only storage distribution.

A shard-key change is an architectural decision and should be based on observed workload behavior.

# 🗁 Read Distribution

Read performance also depends on how queries are distributed.

Consider an application that frequently retrieves customer orders:

```javascript
db.orders.find({
  customerId: 501
});
```

If `customerId` is an appropriate shard key, MongoDB can target the responsible shard.

However, consider:

```javascript
db.orders.find({
  status: "pending"
});
```

This query may require multiple shards to participate.

When designing a read-heavy workload:

* Identify the most frequently executed queries.
* Include shard-key fields in important query predicates when appropriate.
* Create indexes that support filters and sorting.
* Avoid retrieving unnecessary documents.
* Evaluate read preference and replication lag.
* Measure latency across different query patterns.

A read-heavy workload can benefit from secondary reads in some scenarios, but read preference introduces consistency considerations.

# 🗁 Indexing in a Sharded Cluster

Indexes remain essential in sharded MongoDB collections.

Each shard maintains indexes for its local portion of the collection.

A good index reduces the amount of data MongoDB must scan.

Example:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1
});
```

This index can support queries that filter by `customerId` and sort by `createdAt` descending.

Example query:

```javascript
db.orders.find({
  customerId: 501
}).sort({
  createdAt: -1
});
```

For an efficient sharded query, consider both:

* Whether `mongos` can target the appropriate shard or shards.
* Whether the receiving shard can efficiently execute the local query.

An index cannot compensate for an unnecessarily broad scatter-gather operation.

**Indexing considerations:**

* Support common query filters.
* Support sorting requirements.
* Consider compound index field order.
* Avoid redundant indexes.
* Monitor index size and memory usage.
* Account for index maintenance during writes.
* Evaluate index usage on individual shards.

# 🗁 Compound Indexes and Shard Keys

Compound indexes can support queries that combine shard-key fields with additional filtering and sorting fields.

Suppose the shard key is:

```javascript
{
  region: 1,
  customerId: 1
}
```

An additional compound index might be:

```javascript
db.orders.createIndex({
  region: 1,
  customerId: 1,
  createdAt: -1
});
```

This index can support queries such as:

```javascript
db.orders.find({
  region: "asia",
  customerId: 501
}).sort({
  createdAt: -1
});
```

Compound index order matters.

MongoDB can efficiently use index prefixes, but an index is not equally effective for every possible combination of predicates.

Use `explain()` to verify the actual execution plan.

# 🗁 Analyzing Query Execution

MongoDB provides `explain()` to inspect how queries are executed.

Example:

```javascript
db.orders.find({
  customerId: 501
}).explain("executionStats");
```

For a query on a sharded collection, execute the explain through `mongos`.

The output can help identify:

* Which shards participated.
* Whether an index was used.
* Whether a collection scan occurred.
* How many documents were examined.
* How many index keys were examined.
* How many documents were returned.
* Execution statistics for participating shards.

Important fields include:

| Field | Meaning |
| --- | --- |
| `nReturned` | Number of returned documents |
| `totalDocsExamined` | Documents examined |
| `totalKeysExamined` | Index keys examined |
| `executionTimeMillis` | Reported execution time |
| `winningPlan` | Selected execution plan |
| `shards` | Per-shard execution information when applicable |

The exact explain structure varies with query type and MongoDB version.

**Example interpretation:**

```text
nReturned: 10
totalDocsExamined: 10
totalKeysExamined: 10
```

This suggests that the operation examined a relatively small number of documents and index keys to return its results.

However, these values alone do not prove that the query is optimal. Consider shard participation, latency, resource consumption, and the actual execution plan.

# 🗁 Aggregation Pipeline Performance

Aggregation pipelines can involve substantial processing in a sharded cluster.

Example:

```javascript
db.orders.aggregate([
  {
    $match: {
      customerId: 501
    }
  },
  {
    $group: {
      _id: "$status",
      totalOrders: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      totalOrders: -1
    }
  }
]);
```

MongoDB can execute eligible portions of an aggregation pipeline on individual shards and perform additional processing through `mongos` or another appropriate execution location.

The exact split depends on the pipeline, stage requirements, and MongoDB version.

**Aggregation optimization techniques:**

* Use selective `$match` stages early.
* Reduce unnecessary documents with `$project`.
* Avoid unnecessary `$unwind` operations.
* Use indexes for eligible initial filtering and sorting.
* Minimize data transferred between shards and merger stages.
* Avoid unnecessary large intermediate result sets.
* Inspect the aggregation execution plan.

Explain an aggregation:

```javascript
db.orders.explain("executionStats").aggregate([
  {
    $match: {
      customerId: 501
    }
  },
  {
    $group: {
      _id: "$status",
      count: {
        $sum: 1
      }
    }
  }
]);
```

A selective shard-key filter can reduce the number of participating shards, while efficient local indexes reduce processing within each shard.

# 🗁 Sorting and Pagination Performance

Sorting and pagination can become expensive when queries involve multiple shards.

Example:

```javascript
db.orders.find({
  status: "completed"
}).sort({
  createdAt: -1
}).skip(100000).limit(20);
```

Potential problems:

* Multiple shards may need to process the query.
* Results may need to be merged.
* Large offsets require MongoDB to advance through many results.
* Missing indexes can require expensive sorting.
* Deep pagination increases unnecessary processing.

**Prefer cursor-based pagination for large datasets.**

Example:

```javascript
db.orders.find({
  customerId: 501,
  createdAt: {
    $lt: new Date("2026-10-01T00:00:00Z")
  }
}).sort({
  createdAt: -1,
  _id: -1
}).limit(20);
```

The next page uses the last document's `createdAt` and `_id` values as the cursor boundary.

For a compound sort, construct a lexicographic continuation predicate that handles both fields correctly.

An appropriate index might be:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1,
  _id: -1
});
```

Cursor pagination avoids repeatedly skipping large offsets.

# 🗁 Cross-Shard Operations

Some database operations involve multiple shards.

Examples include:

* Scatter-gather queries.
* Distributed aggregations.
* Multi-document transactions spanning shards.
* Queries that require global sorting.
* Operations involving data from multiple shard-key ranges.

Cross-shard operations can introduce additional costs:

* Network communication.
* Coordination overhead.
* Result merging.
* Increased latency.
* More complex failure handling.

For latency-sensitive operations, consider whether the data model and query patterns can reduce cross-shard communication.

However, do not force all application data onto a single shard merely to avoid distributed operations. That can eliminate the scalability benefits of sharding.

# 🗁 Transactions and Sharding Performance

MongoDB supports multi-document transactions in sharded clusters.

Transactions that involve multiple shards require distributed coordination.

This can introduce additional latency compared with operations confined to a single document or shard.

Example:

```javascript
const session = db.getMongo().startSession();

const sessionDb = session.getDatabase("shop");

try {
  session.startTransaction();

  sessionDb.orders.updateOne(
    {
      orderId: 1001
    },
    {
      $set: {
        status: "completed"
      }
    }
  );

  sessionDb.payments.insertOne({
    orderId: 1001,
    amount: 250,
    status: "processed"
  });

  session.commitTransaction();
} catch (error) {
  session.abortTransaction();
  throw error;
} finally {
  session.endSession();
}
```

This is a shell-style example. Transaction support and operation requirements depend on the cluster configuration and MongoDB version.

**Transaction optimization:**

* Keep transactions short.
* Minimize the number of participating shards.
* Avoid unnecessary reads and writes.
* Use appropriate indexes.
* Handle transient transaction errors.
* Keep external side effects outside retryable transaction callbacks.
* Use conditional updates and idempotency where appropriate.

Transactions provide atomicity, but they are not a replacement for careful data modeling.

# 🗁 Connection Pooling and `mongos`

Applications should connect through `mongos` routers.

Connection pooling reduces the overhead of repeatedly establishing database connections.

For Node.js:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://mongos1:27017,mongos2:27017/shop",
  {
    maxPoolSize: 50,
    minPoolSize: 5,
    maxIdleTimeMS: 60000
  }
);

await client.connect();

const db = client.db("shop");

const orders = db.collection("orders");

const result = await orders.find({
  customerId: 501
}).toArray();

console.log(result);
```

The values shown are illustrative. Pool sizes should be tuned according to application concurrency, number of application instances, router capacity, and server resources.

**Connection-pooling recommendations:**

* Reuse a `MongoClient` instead of creating one per request.
* Configure pool limits based on workload.
* Monitor active and idle connections.
* Avoid excessive connection creation.
* Deploy multiple routers when appropriate.
* Use load balancing or appropriate client-side server selection.

# 🗁 Network Latency

A sharded cluster introduces communication between routers, shards, and config servers.

Network latency can affect:

* Query execution.
* Cross-shard operations.
* Chunk migrations.
* Replication.
* Transaction coordination.
* Application response time.

A cluster distributed across multiple geographic regions may experience higher latency than a cluster deployed within one well-connected data center or cloud region.

Consider:

* Network distance between cluster members.
* Bandwidth availability.
* Packet loss.
* Network saturation.
* Firewall and routing configuration.
* Application-to-router latency.

Keep latency-sensitive components close together when deployment requirements allow.

# 🗁 Memory and Storage Performance

MongoDB relies heavily on memory and storage performance.

WiredTiger uses an internal cache and the operating system's filesystem cache.

If frequently accessed data and indexes fit effectively in memory, read performance can improve.

If the working set exceeds available memory, storage reads become more frequent.

Important metrics include:

* WiredTiger cache usage.
* Cache eviction activity.
* Page faults.
* Disk read and write latency.
* IOPS.
* Storage throughput.
* Index size.
* Working-set size.

A shard with insufficient memory or slow storage can become a bottleneck even when data is evenly distributed.

**Optimization techniques:**

* Provide adequate RAM.
* Use suitable storage with sufficient IOPS.
* Monitor cache pressure.
* Remove unnecessary indexes.
* Optimize frequently executed queries.
* Monitor disk capacity and growth.

# 🗁 Replication and Read Performance

Shards commonly use replica sets.

A replica set contains a primary and secondary members.

The primary normally handles writes, while secondary members replicate the primary's operations.

Read preference can influence where read operations are served.

Example:

```javascript
db.orders.find({
  customerId: 501
}).readPref("secondary");
```

This is a shell-style illustration of selecting a read preference.

Possible read preferences include:

* `primary`
* `primaryPreferred`
* `secondary`
* `secondaryPreferred`
* `nearest`

Reading from secondaries can distribute read traffic, but it introduces potential replication lag and stale reads.

Choose read preference based on application consistency requirements rather than performance alone.

# 🗁 Monitoring Sharded Cluster Performance

Performance monitoring should cover the entire cluster.

Useful commands include:

**Cluster status**

```javascript
sh.status();
```

**Shard distribution**

```javascript
db.orders.getShardDistribution();
```

**Shard list**

```javascript
db.adminCommand({
  listShards: 1
});
```

**Query execution statistics**

```javascript
db.orders.find({
  customerId: 501
}).explain("executionStats");
```

**Server status**

```javascript
db.adminCommand({
  serverStatus: 1
});
```

**Replica-set health**

```javascript
rs.status();
```

Run replica-set commands while connected to the relevant replica-set member.

Monitor the following metrics:

| Metric | Why It Matters |
| --- | --- |
| Query latency | Measures application response time |
| CPU utilization | Identifies processing bottlenecks |
| Memory usage | Indicates working-set pressure |
| Disk latency | Reveals storage bottlenecks |
| Network throughput | Shows communication load |
| Replication lag | Indicates secondary synchronization delay |
| Chunk distribution | Reveals data-placement imbalance |
| Write distribution | Identifies write hotspots |
| Index usage | Helps identify inefficient query execution |
| Connection count | Reveals connection pressure |

MongoDB Atlas monitoring, database logs, and external observability platforms can provide deeper performance information.

# 🗁 Common Sharding Performance Problems

| Problem | Possible Cause | Optimization |
| --- | --- | --- |
| High query latency | Scatter-gather operations | Improve query targeting |
| Write hotspot | Monotonically increasing shard key | Reevaluate shard-key strategy |
| Uneven data distribution | Poor shard-key distribution | Evaluate resharding |
| Slow sorting | Missing or unsuitable index | Create an appropriate index |
| Slow pagination | Large `skip()` offsets | Use cursor pagination |
| High network traffic | Cross-shard operations | Reduce unnecessary distributed work |
| High transaction latency | Multi-shard coordination | Minimize transaction scope |
| Slow reads | Insufficient memory or poor indexes | Optimize working set and indexes |
| Replication lag | Resource or network pressure | Investigate replica-set health |
| Router bottleneck | Insufficient router capacity | Scale and distribute `mongos` instances |

# 🗁 Performance Optimization Checklist

**Shard-key design**

* [ ] Verify shard-key cardinality.
* [ ] Analyze value-frequency distribution.
* [ ] Evaluate write hotspots.
* [ ] Review common query predicates.
* [ ] Consider range-query requirements.

**Query optimization**

* [ ] Prefer targeted queries where practical.
* [ ] Use appropriate indexes.
* [ ] Avoid unnecessary document retrieval.
* [ ] Optimize sorting and pagination.
* [ ] Inspect query execution plans.

**Cluster operations**

* [ ] Monitor shard distribution.
* [ ] Inspect balancer activity.
* [ ] Monitor replication lag.
* [ ] Verify router availability.
* [ ] Review resource utilization.

**Application optimization**

* [ ] Reuse database connections.
* [ ] Configure appropriate connection pools.
* [ ] Avoid unnecessary cross-shard transactions.
* [ ] Handle retries correctly.
* [ ] Measure application-level latency.

# 🗁 Practical Exercise

Build a two-shard MongoDB cluster and create an `orders` collection.

Use a ranged shard key:

```javascript
{
  customerId: 1
}
```

Create a supporting compound index:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1
});
```

Insert sample data:

```javascript
const orders = [];

for (let i = 1; i <= 50000; i++) {
  orders.push({
    orderId: i,
    customerId: Math.floor(Math.random() * 5000) + 1,
    status: i % 3 === 0
      ? "completed"
      : "pending",
    createdAt: new Date(
      Date.now() - Math.random() * 30 * 24 * 60 * 60 * 1000
    ),
    total: Math.floor(Math.random() * 1000)
  });
}

db.orders.insertMany(orders);
```

Run a targeted query:

```javascript
db.orders.find({
  customerId: 501
}).explain("executionStats");
```

Run a query without the shard key:

```javascript
db.orders.find({
  status: "completed"
}).explain("executionStats");
```

Compare:

* Participating shards.
* Documents examined.
* Index keys examined.
* Execution plans.
* Execution time.

Next, create an index for the status query:

```javascript
db.orders.createIndex({
  status: 1
});
```

Run the explain operation again.

Observe how indexing can improve local query execution without necessarily reducing the number of participating shards.

**Additional challenges:**

* Compare ranged and hashed sharding in separate test collections.
* Investigate a monotonically increasing shard-key workload.
* Compare offset pagination with cursor pagination.
* Measure the impact of a compound index.
* Inspect shard distribution after inserting more documents.
* Test read preferences and observe replication lag.
* Compare targeted and scatter-gather aggregation pipelines.

# 🗁 Knowledge Check

* Why does adding more shards not automatically improve performance?
* What is the difference between targeted and scatter-gather queries?
* How can a shard key create a write hotspot?
* When is hashed sharding preferable to ranged sharding?
* How do indexes affect query execution within individual shards?
* What does `explain("executionStats")` reveal?
* Why can deep pagination become expensive?
* How can aggregation pipelines introduce cross-shard overhead?
* Why can multi-shard transactions have higher latency?
* What is the purpose of connection pooling?
* How can replication lag affect secondary reads?
* Why is equal chunk distribution not sufficient to guarantee balanced performance?

# 🗁 Key Takeaways

* Sharding performance depends on both data distribution and workload distribution.
* Targeted queries reduce unnecessary shard communication.
* Scatter-gather queries may increase network traffic and latency.
* Shard-key selection is one of the most important performance decisions.
* Hashed sharding can distribute sequential values more uniformly.
* Indexes optimize local query execution but do not automatically eliminate scatter-gather operations.
* Aggregations, transactions, and sorting can introduce distributed processing overhead.
* Connection pooling improves application connection management.
* Memory, storage, networking, and replication all affect cluster performance.
* Continuous monitoring and query-plan analysis are essential for maintaining a healthy sharded cluster.

# 🗁 Further Reading

* [MongoDB Sharding](https://www.mongodb.com/docs/manual/sharding/)
* [Shard Key Selection](https://www.mongodb.com/docs/manual/core/sharding-shard-key/)
* [Query Routing](https://www.mongodb.com/docs/manual/core/sharded-cluster-query-router/)
* [Query Optimization](https://www.mongodb.com/docs/manual/core/query-optimization/)
* [Explain Results](https://www.mongodb.com/docs/manual/reference/explain-results/)
* [Sharded Cluster Balancer](https://www.mongodb.com/docs/manual/core/sharding-balancer-administration/)
* [MongoDB Performance](https://www.mongodb.com/docs/manual/administration/analyzing-mongodb-performance/)
* [MongoDB Node.js Driver Connection Pools](https://www.mongodb.com/docs/drivers/node/current/connect/connection-options/connection-pools/)
