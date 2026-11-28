# MongoDB Sharding Basics

Sharding is MongoDB's horizontal scaling mechanism. It distributes data across multiple servers, allowing a database to handle datasets and workloads that exceed the practical capacity of a single server.

Instead of storing an entire dataset on one database server, MongoDB divides the data into smaller logical portions called **chunks** and distributes them across multiple **shards**.

Sharding is particularly useful when:

* The dataset becomes too large for one server.
* A single server cannot provide sufficient storage capacity.
* Read and write workloads exceed one server's practical processing capacity.
* Applications require distributed database infrastructure.
* Horizontal scaling is preferable to continuously upgrading one machine.

# 🗁 What Is Sharding?

Sharding divides a dataset across multiple database servers.

Each shard stores a portion of the overall dataset. Together, the shards represent the logical collection available to the application.

Consider an application storing millions of user records.

Without sharding:

```text
              Application
                   |
                   v
             MongoDB Server
                   |
             Entire Dataset
```

With sharding:

```text
                    Application
                         |
                         v
                   MongoDB Router
                      (mongos)
                         |
              +----------+----------+
              |          |          |
              v          v          v
           Shard A    Shard B    Shard C
           Users      Users      Users
           1-1000     1001-2000  2001-3000
```

Each shard stores only part of the collection's data.

The actual distribution is determined by the shard key and MongoDB's chunk placement mechanism, not necessarily by simple consecutive ranges.

# 🗁 Why Sharding Is Needed

A single database server has finite resources:

* CPU processing capacity.
* RAM.
* Disk storage.
* Disk I/O throughput.
* Network bandwidth.
* Concurrent connection capacity.

As an application grows, its database workload may exceed what one server can handle efficiently.

For example:

```text
Application Growth

Users:       10,000
Orders:      100,000
Products:    50,000

          |
          v

Users:       1,000,000
Orders:      20,000,000
Products:    500,000

          |
          v

Users:       50,000,000
Orders:      500,000,000
Products:    10,000,000
```

A single server may eventually become a bottleneck.

Sharding distributes data and workload across multiple machines.

# 🗁 Horizontal Scaling vs Vertical Scaling

There are two common approaches to scaling database infrastructure.

### 🖆 Vertical Scaling

Vertical scaling means increasing the resources of an existing database server.

Examples:

* More CPU cores.
* More RAM.
* Faster storage.
* Higher network capacity.

```text
Before:

+-------------------+
| MongoDB Server    |
| 4 CPU             |
| 16 GB RAM         |
+-------------------+

After:

+-------------------+
| MongoDB Server    |
| 32 CPU            |
| 128 GB RAM        |
+-------------------+
```

Advantages:

* Relatively simple architecture.
* No need to distribute data across shards.
* Often easier application-level data access.

Limitations:

* Hardware has practical limits.
* Large machines can be expensive.
* Scaling eventually becomes constrained by one server.

### 🖆 Horizontal Scaling

Horizontal scaling means adding more database servers and distributing data across them.

```text
             MongoDB Cluster
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Server A  Server B  Server C
```

Advantages:

* Distributes storage capacity.
* Distributes processing workloads.
* Supports infrastructure growth by adding servers.
* Can provide greater aggregate capacity.

Limitations:

* More complex architecture.
* Requires shard-key design.
* Distributed queries can be expensive.
* Operational monitoring and maintenance become more involved.

# 🗁 MongoDB Sharded Cluster Architecture

A MongoDB sharded cluster consists of three main components:

* Shards.
* Query routers (`mongos`).
* Config servers.

```text
                     Application
                          |
                          v
                    +-----------+
                    |   mongos  |
                    |  Router   |
                    +-----------+
                          |
             +------------+------------+
             |            |            |
             v            v            v
        +---------+  +---------+  +---------+
        | Shard A |  | Shard B |  | Shard C |
        |         |  |         |  |         |
        | Replica |  | Replica |  | Replica |
        |   Set   |  |   Set   |  |   Set   |
        +---------+  +---------+  +---------+

                    Config Server
                    Replica Set
```

Each component has a different responsibility.

# 🗁 Shards

A shard stores a subset of a sharded collection's data.

In production deployments, each shard is normally a replica set rather than a standalone MongoDB server.

Example:

```text
Shard A
  Primary
  Secondary
  Secondary

Shard B
  Primary
  Secondary
  Secondary

Shard C
  Primary
  Secondary
  Secondary
```

Benefits of using replica sets for shards:

* Data redundancy within each shard.
* Automatic failover within each replica set.
* Multiple data-bearing copies.
* Improved infrastructure resilience.

Important points:

* Each shard stores part of the cluster's data.
* A shard can contain multiple databases and collections.
* Sharding distributes collection data according to shard keys.
* A shard's internal replica set handles replication and elections.

# 🗁 Query Router (mongos)

`mongos` is the query router used by applications to access a sharded cluster.

Applications connect to `mongos` instead of connecting directly to individual shards for normal sharded-cluster operations.

Its responsibilities include:

* Receiving application requests.
* Understanding shard-key information.
* Consulting cluster metadata.
* Routing queries to relevant shards.
* Combining results from multiple shards when necessary.
* Coordinating distributed operations.

Example:

```text
Application
     |
     v
   mongos
     |
     +------> Shard A
     |
     +------> Shard B
     |
     +------> Shard C
```

If a query contains a shard-key condition that identifies one shard, `mongos` can target that shard.

If a query does not contain sufficient shard-key information, it may need to contact multiple shards.

This is known as scatter-gather querying.

# 🗁 Config Servers

Config servers store metadata about the sharded cluster.

This metadata includes information such as:

* Shard membership.
* Database and collection sharding configuration.
* Chunk ranges.
* Chunk placement.
* Cluster configuration metadata.

In production, config servers run as a dedicated replica set called the Config Server Replica Set (CSRS).

Example:

```text
       Config Server Replica Set

          +---------+
          | Primary |
          +---------+
               |
          +----+----+
          |         |
          v         v
       Secondary Secondary
```

Important points:

* Config servers are essential to sharded-cluster operation.
* They store cluster metadata, not the application collection data distributed across shards.
* They should be deployed independently from the application shards in a proper production architecture.
* Their replica set must remain available for normal cluster management and routing metadata operations.

# 🗁 Shard Key

A shard key is a field or combination of fields used to distribute documents across shards.

MongoDB uses the shard key to determine how documents are partitioned.

Example collection:

```javascript
{
  _id: ObjectId("..."),
  userId: 1001,
  name: "Alice",
  email: "alice@example.com",
  country: "Bangladesh"
}
```

A possible shard key:

```javascript
{
  userId: 1
}
```

MongoDB uses the `userId` value to distribute documents according to the configured sharding strategy.

Shard-key design is one of the most important decisions in MongoDB sharding.

A poor shard key can create:

* Uneven data distribution.
* Hotspots.
* Unbalanced workloads.
* Expensive queries.
* Limited horizontal scalability.

A detailed discussion of shard-key design is covered in the next document.

# 🗁 Sharding Strategies

MongoDB supports two primary sharding strategies:

* Range-based sharding.
* Hashed sharding.

### 🖆 Range-Based Sharding

Range-based sharding distributes documents according to ranges of shard-key values.

Example shard key:

```javascript
{
  userId: 1
}
```

Possible distribution:

```text
Shard A:
userId 1 - 1000

Shard B:
userId 1001 - 2000

Shard C:
userId 2001 - 3000
```

Advantages:

* Efficient for queries targeting shard-key ranges.
* Supports ordered range access.
* Useful for workloads with suitable key distribution.

Limitations:

* Sequential values can create write hotspots.
* Uneven key distribution can cause unbalanced shards.
* Poor range boundaries can concentrate data on particular shards.

### 🖆 Hashed Sharding

Hashed sharding applies a hash function to the shard-key value before distributing documents.

Example:

```javascript
{
  userId: "hashed"
}
```

Conceptually:

```text
userId
   |
   v
Hash Function
   |
   v
Hashed Value
   |
   v
Shard Distribution
```

Advantages:

* Helps distribute sequential key values more evenly.
* Can reduce hotspots caused by monotonically increasing values.
* Useful for workloads requiring relatively uniform distribution.

Limitations:

* Range queries on the original shard key are less efficient.
* Queries may need to contact multiple shards.
* Hash distribution does not guarantee perfectly balanced workloads.

# 🗁 Chunks

A chunk is a contiguous range of shard-key values associated with a shard.

MongoDB divides sharded collections into chunks and distributes them across shards.

Example:

```text
Collection: users
Shard Key: userId

+----------------------+----------+
| Shard Key Range      | Shard    |
+----------------------+----------+
| 1 - 1000             | Shard A  |
| 1001 - 2000          | Shard B  |
| 2001 - 3000          | Shard C  |
+----------------------+----------+
```

The ranges above are illustrative.

MongoDB manages chunk boundaries and placement through its sharding infrastructure.

When chunks become too large, MongoDB can split them. The balancer can then move chunks between shards to improve distribution.

Chunk management is covered in a later document.

# 🗁 Routing Queries to Shards

MongoDB uses shard-key information to determine which shards should receive a query.

There are two important routing patterns.

### 🖆 Targeted Queries

A targeted query contains sufficient shard-key information to identify one shard or a limited set of relevant shards.

Example:

```javascript
db.users.find({
  userId: 1500
});
```

If the shard-key range containing `userId: 1500` belongs to Shard B, the router can target Shard B.

Benefits:

* Less network communication.
* Lower query coordination overhead.
* Better scalability for appropriately indexed workloads.

### 🖆 Scatter-Gather Queries

A scatter-gather query cannot be restricted to a known subset of shards.

Example:

```javascript
db.users.find({
  name: "Alice"
});
```

If `name` is not part of the shard key and the router cannot determine the relevant shard from the query, it may send the query to every shard.

```text
              mongos
                |
       +--------+--------+
       |        |        |
       v        v        v
    Shard A  Shard B  Shard C
       |        |        |
       +--------+--------+
                |
                v
          Combined Results
```

Scatter-gather operations can increase:

* Network traffic.
* Query execution time.
* CPU usage.
* Coordination overhead.

Queries should be designed with the shard key in mind.

# 🗁 Sharding vs Replication

Sharding and replication solve different scaling and availability problems.

| Feature | Sharding | Replication |
| --- | --- | --- |
| Primary purpose | Horizontal data distribution | Data redundancy and availability |
| Data distribution | Different subsets across shards | Copies within a replica set |
| Storage capacity | Distributed across shards | Replicated across members |
| Write scaling | Can distribute writes across shards | Writes normally go to one primary per replica set |
| Read scaling | Can distribute query workload | Secondary reads are possible |
| Failover | Managed within each shard's replica set | Replica set election |

MongoDB commonly combines both approaches.

Each shard is normally a replica set, providing data distribution across shards and redundancy within each shard.

# 🗁 Enabling Sharding

MongoDB provides commands for enabling sharding on a database and sharding its collections.

These operations are performed through `mongos`.

### 🖆 Enable Sharding on a Database

```javascript
sh.enableSharding("app");
```

This enables sharding for the database.

Modern MongoDB versions can support sharded collections without requiring this preliminary database-level command in every workflow. Follow the requirements of the MongoDB version being deployed.

### 🖆 Shard a Collection

Create a sharded collection using a shard key:

```javascript
sh.shardCollection(
  "app.users",
  {
    userId: 1
  }
);
```

This configures range-based sharding on `userId`.

For hashed sharding:

```javascript
sh.shardCollection(
  "app.users",
  {
    userId: "hashed"
  }
);
```

The collection must satisfy the relevant shard-key index requirements. For an existing populated collection, plan the index and sharding operation according to its data and MongoDB version.

### 🖆 Inspect Cluster Status

```javascript
sh.status();
```

This displays sharded-cluster information, including shards, databases, and collection distribution.

### 🖆 Inspect Shard Membership

```javascript
db.adminCommand({
  listShards: 1
});
```

This returns the configured shard list.

# 🗁 When Should You Use Sharding?

Sharding is useful when a workload has outgrown the practical capacity of a single server and can benefit from distributed data and query execution.

Consider sharding when:

* Dataset size is approaching storage limits.
* CPU and disk I/O are consistently constrained.
* Write throughput exceeds the capacity of one replica set primary.
* Application workloads can be partitioned effectively.
* There is a well-understood shard-key access pattern.
* Infrastructure and operational teams can support a distributed database.

Do not introduce sharding simply because an application is growing.

Before sharding, consider:

* Query optimization.
* Index design.
* Schema design.
* Connection pooling.
* Vertical scaling.
* Caching.
* Read workload distribution.

Sharding introduces architectural and operational complexity.

# 🗁 Best Practices

* Design the shard key before sharding a collection.
* Prefer shard keys with suitable cardinality and distribution.
* Understand application query patterns.
* Prefer targeted queries over scatter-gather queries.
* Monitor shard utilization and data distribution.
* Use replica sets for production shards.
* Deploy a dedicated config server replica set.
* Connect applications through `mongos`.
* Avoid monotonically increasing shard keys when they create write hotspots.
* Test sharding behavior with realistic workloads.
* Monitor chunk migration and balancing activity.
* Avoid sharding collections that do not need horizontal distribution.

# 🗁 Common Mistakes

**Confusing sharding with replication**

Sharding distributes different portions of data across shards. Replication maintains copies of data within a replica set.

**Choosing a shard key based only on uniqueness**

A unique field is not automatically a good shard key. Distribution, cardinality, write patterns, and query patterns matter.

**Assuming every query targets one shard**

Queries without sufficient shard-key information can become scatter-gather operations.

**Assuming adding shards always improves performance**

Poor shard-key design and cross-shard queries can introduce additional overhead.

**Connecting applications directly to individual shards**

Applications should normally connect through `mongos` to use the sharded-cluster routing architecture.

**Ignoring operational complexity**

Sharded clusters require careful monitoring, capacity planning, backup procedures, and maintenance.

# 🗁 Hands-on Practice

Study MongoDB sharding using a development environment or MongoDB Atlas.

* Identify the three main components of a sharded cluster.
* Explain the responsibility of shards, `mongos`, and config servers.
* Compare range-based and hashed sharding.
* Identify a possible shard key for a users collection.
* Identify a possible shard key for an orders collection.
* Explain why sequential identifiers can create hotspots with range-based sharding.
* Enable sharding on a test database.
* Shard a test collection using a range-based shard key.
* Inspect the cluster using `sh.status()`.
* Compare a targeted query with a scatter-gather query.
* Inspect shard distribution and chunk information.
* Explain why each production shard is normally a replica set.

# 🗁 Knowledge Check

* What is MongoDB sharding?
* Why is sharding considered horizontal scaling?
* What are the three main components of a sharded cluster?
* What is the responsibility of `mongos`?
* What information do config servers maintain?
* What is a shard key?
* What is the difference between range-based and hashed sharding?
* What is a chunk?
* What is a targeted query?
* What is a scatter-gather query?
* How is sharding different from replication?
* Why are production shards normally replica sets?
* When should an application consider sharding?

# 🗁 Key Takeaways

* Sharding distributes a collection's data across multiple servers.
* It enables horizontal scaling beyond the practical capacity of a single database server.
* A sharded cluster consists of shards, query routers, and config servers.
* Each production shard is normally a replica set.
* The shard key determines how documents are distributed.
* Range-based and hashed sharding are the primary sharding strategies.
* Targeted queries reduce unnecessary communication across shards.
* Scatter-gather queries can introduce significant overhead.
* Sharding and replication solve different problems and are commonly used together.
* Good shard-key design is essential for a scalable MongoDB deployment.

# 🗁 Further Reading

* [MongoDB Sharding](https://www.mongodb.com/docs/manual/sharding/)
* [Sharded Cluster Components](https://www.mongodb.com/docs/manual/core/sharded-cluster-components/)
* [Shard Keys](https://www.mongodb.com/docs/manual/core/sharding-shard-key/)
* [Range-Based Sharding](https://www.mongodb.com/docs/manual/core/ranged-sharding/)
* [Hashed Sharding](https://www.mongodb.com/docs/manual/core/hashed-sharding/)
* [MongoDB Chunks](https://www.mongodb.com/docs/manual/core/sharding-data-partitioning/)
* [MongoDB Sharding Administration](https://www.mongodb.com/docs/manual/administration/sharded-cluster-administration/)
