# Sharded Cluster

A **MongoDB sharded cluster** is a distributed database architecture that partitions a collection's documents across multiple shards. It allows MongoDB to distribute data storage and query processing across multiple machines.

A sharded cluster combines three major components:

* **Shards:** Store the actual application data.
* **Query routers (`mongos`):** Receive client requests and route operations to the appropriate shards.
* **Config servers:** Store metadata and configuration information about the cluster.

Understanding how these components interact is essential before deploying, managing, or troubleshooting a production sharded cluster.

# 🗁 Sharded Cluster Architecture

A typical MongoDB sharded cluster looks like this:

```text
                    Application
                         |
                         |
                    mongos Router
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Shard 1     Shard 2     Shard 3
          Replica     Replica     Replica
           Set         Set         Set
             |           |           |
          Data A      Data B      Data C

                  Config Server
                   Replica Set
                         |
                  Cluster Metadata
```

Each component has a specific responsibility.

| Component | Responsibility |
| --- | --- |
| Application | Sends database operations |
| `mongos` | Routes queries and writes |
| Shards | Store partitioned application data |
| Config server replica set | Stores cluster metadata |
| Balancer | Manages data distribution between shards |

In production, each shard is normally configured as a replica set to provide redundancy and high availability.

# 🗁 Shards

A **shard** is an individual data-bearing component of a sharded cluster.

MongoDB distributes a sharded collection across multiple shards according to its shard key.

For example, consider an `orders` collection containing millions of documents:

```javascript
{
  _id: ObjectId("..."),
  orderId: 1001,
  customerId: 501,
  total: 250,
  status: "completed"
}
```

Suppose the collection is distributed across three shards:

```text
Shard 1:
  Orders belonging to one portion of the shard-key space

Shard 2:
  Orders belonging to another portion

Shard 3:
  Orders belonging to the remaining portion
```

The exact distribution depends on the shard-key strategy and the cluster's data placement.

**Important characteristics:**

* Each shard stores only a portion of a sharded collection.
* A shard can contain multiple sharded collections.
* Different collections can use different shard keys.
* A shard can also contain unsharded collections.
* Production shards are generally replica sets.

A shard is not necessarily a single MongoDB server. It is commonly a replica set consisting of a primary and secondary members.

# 🗁 Query Router (`mongos`)

`mongos` is the query router used by applications to communicate with a sharded cluster.

Applications connect to `mongos` rather than directly accessing individual shards.

Its responsibilities include:

* Receiving application queries and write operations.
* Reading cluster metadata to understand data placement.
* Determining which shards must participate in an operation.
* Forwarding operations to the appropriate shards.
* Combining results returned by multiple shards.
* Coordinating certain distributed operations.

Example connection:

```bash
mongosh "mongodb://mongos1:27017,mongos2:27017/"
```

An application can also connect through a single router:

```bash
mongosh "mongodb://localhost:27017/"
```

The second example assumes a `mongos` process is listening on port `27017`.

**Why use multiple routers?**

Multiple `mongos` instances allow applications to distribute incoming database traffic across query routers.

For example:

```text
Application Servers
        |
   Load Balancer
        |
   +----+----+
   |         |
 mongos-1  mongos-2
   |         |
   +----+----+
        |
  Sharded Cluster
```

`mongos` instances are stateless with respect to persistent application data. They obtain routing information from the config servers and can be deployed independently.

# 🗁 Config Server Replica Set

The **config server replica set (CSRS)** stores metadata required to operate the sharded cluster.

Its metadata includes:

* Sharded database and collection information.
* Shard membership and identifiers.
* Shard-key definitions.
* Chunk ranges and their shard ownership.
* Cluster configuration information.

Config servers do not normally store the application's sharded collection data. They store the metadata describing how that data is distributed.

A production config server deployment uses a replica set to provide redundancy.

Example configuration:

```text
Config Server Replica Set

       config-1
          |
     +----+----+
     |         |
  config-2  config-3
```

The replica set maintains consistent metadata across its members.

**Important:** Config servers are critical infrastructure. If their metadata becomes unavailable, cluster operations that require metadata access can be affected.

# 🗁 How Query Routing Works

When an application sends a query through `mongos`, MongoDB determines which shard or shards contain the relevant data.

The routing decision depends heavily on whether the query includes the shard key.

Consider a collection sharded using:

```javascript
{ customerId: 1 }
```

A query containing the shard key:

```javascript
db.orders.find({
  customerId: 501
});
```

MongoDB can use the shard-key value to identify the relevant shard.

This is called **targeted query routing**.

A query without the shard key:

```javascript
db.orders.find({
  status: "completed"
});
```

May require MongoDB to contact multiple shards.

This is called **scatter-gather routing**.

```text
Targeted Query

Application
    |
  mongos
    |
    +-------> Shard 2
                 |
              Results
                 |
              mongos
                 |
             Application


Scatter-Gather Query

Application
    |
  mongos
    |
    +-------> Shard 1
    |
    +-------> Shard 2
    |
    +-------> Shard 3
                 |
          Combined Results
                 |
              mongos
                 |
             Application
```

Targeted operations are generally more efficient because they avoid unnecessary communication with unrelated shards.

However, some queries legitimately require multiple shards, even when they contain shard-key predicates, depending on the shard-key pattern and predicate.

# 🗁 Database and Collection Sharding

MongoDB supports sharding at the collection level.

A database can contain both sharded and unsharded collections.

Example:

```text
shop
 |
 +-- customers
 |     Unsharded collection
 |
 +-- orders
 |     Sharded collection
 |
 +-- products
       Unsharded collection
```

A database's primary shard stores its unsharded collections.

The primary shard is not necessarily the replica-set primary of a shard. These are different concepts:

* **Database primary shard:** The shard assigned to store a database's unsharded collections.
* **Replica-set primary:** The member responsible for accepting writes within a replica set.

To inspect database and cluster information:

```javascript
sh.status();
```

To inspect the shards registered in the cluster:

```javascript
db.adminCommand({
  listShards: 1
});
```

# 🗁 Deploying a Development Sharded Cluster

A development environment can help demonstrate how MongoDB's sharded architecture works.

A simple local topology might contain:

```text
mongos
 |
 +---- Shard 1
 |
 +---- Shard 2
 |
 +---- Config Server Replica Set
```

For a realistic replica-set-based development environment, use:

* One config server replica set.
* Two shard replica sets.
* One or more `mongos` routers.

Each replica set should have its own members and configuration.

A local deployment can use separate MongoDB processes and data directories on different ports.

Example port allocation:

| Component | Port |
| --- | ---: |
| Config server member 1 | 27019 |
| Config server member 2 | 27020 |
| Config server member 3 | 27021 |
| Shard 1 member 1 | 27101 |
| Shard 1 member 2 | 27102 |
| Shard 1 member 3 | 27103 |
| Shard 2 member 1 | 27201 |
| Shard 2 member 2 | 27202 |
| Shard 2 member 3 | 27203 |
| `mongos` | 27017 |

These are example ports, not mandatory MongoDB defaults.

The config server and shard replica sets must be initialized and configured before the router can use them.

# 🗁 Starting a Config Server

A config server runs with the `configsvr` role.

Example:

```bash
mongod \
  --configsvr \
  --replSet configRS \
  --port 27019 \
  --dbpath /data/config1 \
  --bind_ip localhost
```

Start the other config server members using their own ports and data directories.

Connect to the first member:

```bash
mongosh --port 27019
```

Initialize the replica set:

```javascript
rs.initiate({
  _id: "configRS",
  configsvr: true,
  members: [
    { _id: 0, host: "localhost:27019" },
    { _id: 1, host: "localhost:27020" },
    { _id: 2, host: "localhost:27021" }
  ]
});
```

Check the replica-set status:

```javascript
rs.status();
```

Wait until the replica set has elected a primary and its members reach the appropriate states.

# 🗁 Starting a Shard Replica Set

A shard server runs with the `shardsvr` role.

Example:

```bash
mongod \
  --shardsvr \
  --replSet shard1RS \
  --port 27101 \
  --dbpath /data/shard1-1 \
  --bind_ip localhost
```

Start the remaining shard members using separate data directories and ports.

Connect to the first member:

```bash
mongosh --port 27101
```

Initialize the first shard replica set:

```javascript
rs.initiate({
  _id: "shard1RS",
  members: [
    { _id: 0, host: "localhost:27101" },
    { _id: 1, host: "localhost:27102" },
    { _id: 2, host: "localhost:27103" }
  ]
});
```

Repeat the process for the second shard using:

```javascript
rs.initiate({
  _id: "shard2RS",
  members: [
    { _id: 0, host: "localhost:27201" },
    { _id: 1, host: "localhost:27202" },
    { _id: 2, host: "localhost:27203" }
  ]
});
```

Wait for both replica sets to become healthy.

# 🗁 Starting the `mongos` Router

Start a `mongos` process and provide the config server replica-set connection string.

Example:

```bash
mongos \
  --configdb configRS/localhost:27019,localhost:27020,localhost:27021 \
  --port 27017 \
  --bind_ip localhost
```

Connect to the router:

```bash
mongosh --port 27017
```

The shell is now connected to the sharded cluster through `mongos`.

# 🗁 Adding Shards to the Cluster

Use `sh.addShard()` to register shard replica sets with the cluster.

Add the first shard:

```javascript
sh.addShard(
  "shard1RS/localhost:27101,localhost:27102,localhost:27103"
);
```

Add the second shard:

```javascript
sh.addShard(
  "shard2RS/localhost:27201,localhost:27202,localhost:27203"
);
```

Inspect the cluster:

```javascript
sh.status();
```

Or list registered shards:

```javascript
db.adminCommand({
  listShards: 1
});
```

The cluster now recognizes both shards.

# 🗁 Enabling Sharding for a Database

Create or select a database:

```javascript
use shop;
```

Enable sharding for the database:

```javascript
sh.enableSharding("shop");
```

This command is supported for compatibility and is optional in newer MongoDB versions where explicit database-level enablement is no longer required.

The database must still have a primary shard for its unsharded collections.

# 🗁 Sharding a Collection

Create a collection:

```javascript
db.orders.insertMany([
  {
    orderId: 1001,
    customerId: 501,
    total: 250
  },
  {
    orderId: 1002,
    customerId: 502,
    total: 400
  },
  {
    orderId: 1003,
    customerId: 503,
    total: 150
  }
]);
```

Create an index compatible with the intended ranged shard key:

```javascript
db.orders.createIndex({
  customerId: 1
});
```

Shard the collection:

```javascript
sh.shardCollection(
  "shop.orders",
  {
    customerId: 1
  }
);
```

The collection is now sharded using `customerId` as its shard key.

MongoDB uses this key to determine how documents are partitioned and routed.

The exact index requirements depend on the shard-key pattern and MongoDB version. A compatible index must exist when required.

# 🗁 Verifying the Sharded Collection

Check the cluster status:

```javascript
sh.status();
```

Inspect collection statistics:

```javascript
db.orders.stats();
```

Inspect the collection's shard distribution:

```javascript
db.orders.getShardDistribution();
```

You can also inspect sharding metadata:

```javascript
db.adminCommand({
  listCollections: 1,
  filter: {
    name: "orders"
  },
  nameOnly: false
});
```

For sharded collection metadata, use:

```javascript
db.getSiblingDB("config").collections.find({
  _id: "shop.orders"
});
```

The `config` database is internal cluster metadata. Direct inspection can be useful for learning and troubleshooting, but applications should not modify its contents directly.

# 🗁 Connecting an Application to a Sharded Cluster

Applications should connect through `mongos`.

Example using the MongoDB Node.js driver:

```javascript
import { MongoClient } from "mongodb";

const uri = "mongodb://mongos1:27017,mongos2:27017/shop";

const client = new MongoClient(uri);

await client.connect();

const db = client.db("shop");

const orders = db.collection("orders");

const result = await orders.find({
  customerId: 501
}).toArray();

console.log(result);

await client.close();
```

The application does not need to know which shard stores a particular document.

The router handles shard selection and communication.

For production applications, configure authentication, TLS, appropriate connection pooling, timeouts, and suitable retry behavior.

# 🗁 Sharded Cluster Monitoring

Monitoring is important because problems in any cluster component can affect database availability or performance.

Useful commands include:

**Cluster status**

```javascript
sh.status();
```

**Registered shards**

```javascript
db.adminCommand({
  listShards: 1
});
```

**Current server information**

```javascript
db.adminCommand({
  serverStatus: 1
});
```

**Collection statistics**

```javascript
db.orders.stats();
```

**Shard distribution**

```javascript
db.orders.getShardDistribution();
```

Monitor these operational areas:

| Area | What to monitor |
| --- | --- |
| Shards | CPU, memory, disk usage, replication health |
| `mongos` | Request volume, latency, connection count |
| Config servers | Replica-set health and metadata availability |
| Balancer | Migration activity and balancing failures |
| Replication | Replication lag and oplog window |
| Queries | Targeted operations and scatter-gather activity |
| Storage | Data growth and disk capacity |

MongoDB monitoring tools and logs can provide additional information about routing, replication, and balancing behavior.

# 🗁 Production Deployment Considerations

A production sharded cluster requires careful planning.

**High availability**

* Deploy shards as replica sets.
* Deploy config servers as a replica set.
* Maintain enough voting members for elections.
* Avoid concentrating all replica-set members on one failure domain.

**Network architecture**

* Keep shard and config server access restricted to trusted cluster infrastructure.
* Allow application access through designated `mongos` routers.
* Use TLS for network encryption.
* Configure authentication and internal cluster authentication.

**Capacity planning**

* Monitor storage capacity on every shard.
* Account for indexes, replication overhead, and operational headroom.
* Plan for growth and data redistribution.
* Avoid adding shards without evaluating the actual bottleneck.

**Shard-key design**

* Choose a shard key based on application query patterns.
* Consider cardinality and frequency distribution.
* Avoid concentrating writes on a single shard.
* Evaluate the impact of shard-key changes.

**Backups and recovery**

* Maintain independent backup procedures.
* Test restoration regularly.
* Understand how to recover the entire cluster, including its metadata.
* Account for consistency across shards when designing recovery procedures.

**Security**

* Enable authentication.
* Use TLS.
* Apply least-privilege access.
* Restrict administrative interfaces.
* Protect internal cluster communication.

# 🗁 Common Sharded Cluster Problems

| Problem | Possible cause | Investigation |
| --- | --- | --- |
| Router cannot connect | Config server unavailable | Check CSRS health and connectivity |
| Shard unavailable | Replica-set failure | Inspect `rs.status()` |
| Slow queries | Scatter-gather operations | Inspect query routing and explain plans |
| Uneven distribution | Poor shard-key characteristics | Inspect shard distribution |
| Migration failures | Resource pressure or connectivity issues | Review balancer and server logs |
| High write latency | Hot shard or write contention | Analyze write distribution |
| Stale metadata errors | Cluster metadata or connectivity issue | Inspect router and config server health |

A sharded cluster is a distributed system. Troubleshooting should consider the entire architecture rather than treating each shard as an isolated database.

# 🗁 Practical Exercise

Build a local development sharded cluster using MongoDB processes.

**Exercise requirements:**

* Create a three-member config server replica set.
* Create two three-member shard replica sets.
* Start a `mongos` router.
* Register both shards.
* Create a database named `shop`.
* Create an `orders` collection.
* Choose a suitable shard key.
* Shard the collection.
* Insert sample documents.
* Verify the shard distribution.
* Connect through `mongos` using `mongosh` or a Node.js application.

**Verification commands:**

```javascript
sh.status();

db.adminCommand({
  listShards: 1
});

db.orders.getShardDistribution();

db.orders.stats();
```

**Additional challenges:**

* Start a second `mongos` router.
* Connect an application through the second router.
* Compare a query containing the shard key with one that does not.
* Examine how shard distribution changes as more documents are inserted.
* Inspect replica-set health for each shard.

# 🗁 Knowledge Check

* What are the three main components of a MongoDB sharded cluster?
* What is the responsibility of `mongos`?
* Why does MongoDB use a config server replica set?
* Where is application data stored?
* Why should applications connect through `mongos`?
* What is the difference between a database primary shard and a replica-set primary?
* What is targeted query routing?
* What is scatter-gather routing?
* How do you register a shard with `sh.addShard()`?
* Which command displays the current sharded cluster status?
* Why should production shards normally use replica sets?
* Why must cluster metadata be protected and backed up?

# 🗁 Key Takeaways

* A sharded cluster distributes collection data across multiple shards.
* Shards store application data.
* `mongos` routes application operations to the appropriate shards.
* Config servers store cluster metadata.
* Production shards are normally replica sets.
* Applications should connect through `mongos`.
* Targeted queries can reduce unnecessary shard communication.
* Scatter-gather operations may involve multiple shards.
* Shard-key design has a major impact on cluster performance and scalability.
* Monitoring, security, backups, and capacity planning are essential for reliable operation.

# 🗁 Further Reading

* [MongoDB Sharding](https://www.mongodb.com/docs/manual/sharding/)
* [Sharded Cluster Components](https://www.mongodb.com/docs/manual/core/sharded-cluster-components/)
* [Deploy a Sharded Cluster](https://www.mongodb.com/docs/manual/tutorial/deploy-shard-cluster/)
* [Add Shards to a Cluster](https://www.mongodb.com/docs/manual/tutorial/add-shards-to-shard-cluster/)
* [Connect to a Sharded Cluster](https://www.mongodb.com/docs/manual/reference/program/mongos/)
* [Sharded Cluster Administration](https://www.mongodb.com/docs/manual/administration/sharded-cluster-administration/)
