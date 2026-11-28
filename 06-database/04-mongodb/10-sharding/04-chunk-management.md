# Chunk Management

Chunk management is a fundamental part of MongoDB sharding. MongoDB divides a sharded collection into smaller logical data ranges called **chunks** and distributes those chunks across shards.

Chunks allow MongoDB to distribute data, balance storage, and move portions of a collection between shards without requiring applications to manage data placement manually.

Understanding chunks is important for maintaining an evenly distributed sharded cluster and avoiding performance bottlenecks.

# 🗁 What Is a Chunk?

A **chunk** is a logical range of shard-key values belonging to a sharded collection.

MongoDB uses the collection's shard key to determine which chunk contains a document.

For example, consider a collection sharded using:

```javascript
{
  customerId: 1
}
```

The shard-key space could be divided into ranges:

```text
Chunk 1: customerId < 1000

Chunk 2: 1000 <= customerId < 2000

Chunk 3: 2000 <= customerId < 3000

Chunk 4: customerId >= 3000
```

These chunks can be distributed across different shards:

```text
                    Sharded Collection
                       orders
                          |
             Shard Key: customerId
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
           Shard 1     Shard 2     Shard 3
              |           |           |
           Chunk 1    Chunk 2     Chunk 3
           Chunk 4
```

The example illustrates logical ranges, not a required distribution pattern.

**Important characteristics:**

* Chunks belong to a specific sharded collection.
* Each chunk represents a range of shard-key values.
* A chunk is assigned to one shard at a time.
* MongoDB tracks chunk ownership through cluster metadata.
* MongoDB can split eligible chunks and migrate them between shards.
* Applications do not directly manage chunk placement during normal operations.

# 🗁 Chunk Boundaries

Every range-based chunk has a lower and upper shard-key boundary.

The lower boundary is inclusive, while the upper boundary is exclusive.

For example:

```text
Chunk A:
[MinKey, 1000)

Chunk B:
[1000, 2000)

Chunk C:
[2000, MaxKey)
```

This means:

* Chunk A contains values below `1000`.
* Chunk B contains values greater than or equal to `1000` but below `2000`.
* Chunk C contains values greater than or equal to `2000`.

The boundaries ensure that a shard-key value belongs to exactly one chunk.

MongoDB uses special BSON values such as `MinKey` and `MaxKey` to represent the extreme boundaries of a shard-key range.

For compound shard keys, chunk boundaries contain multiple fields.

Example:

```javascript
{
  region: 1,
  customerId: 1
}
```

The range is based on the lexicographic ordering of the compound shard-key values.

# 🗁 Default Chunk Size

MongoDB uses a configured maximum chunk size as a threshold for automatic splitting and balancing behavior.

The commonly used default maximum chunk size is **128 MiB**.

However, chunk size is not a strict guarantee that every chunk will contain exactly that amount of data.

Actual chunk sizes can vary because:

* Documents have different sizes.
* Splitting occurs at shard-key boundaries.
* A suitable split point may not exist.
* Some shard-key distributions are difficult to divide evenly.
* Chunk size settings can be changed.

A smaller chunk size creates more chunks and potentially more metadata and balancing activity.

A larger chunk size reduces the number of chunks but can make individual migrations larger.

The appropriate setting depends on workload characteristics and operational requirements.

# 🗁 Automatic Chunk Splitting

MongoDB can split a chunk when its estimated data size exceeds the configured chunk-size threshold and an appropriate split point is available.

Consider this range:

```text
Chunk:
[1000, 5000)
```

Suppose the range grows beyond the configured threshold.

MongoDB may divide it into smaller ranges:

```text
Before:

[1000, 5000)


After:

[1000, 3000)
[3000, 5000)
```

The new chunks initially remain associated with the same shard unless a migration changes their ownership.

**Important:** Chunk splitting and chunk migration are separate operations.

* Splitting creates smaller logical ranges.
* Migration moves an existing chunk from one shard to another.

Modern MongoDB versions use different splitting and balancing behavior than older releases. Do not assume that every version performs splitting at exactly the same time or through the same mechanism.

# 🗁 Chunk Migration

**Chunk migration** is the process of moving a chunk from one shard to another.

MongoDB uses migrations to redistribute data and maintain a balanced cluster.

For example:

```text
Before Migration:

Shard 1:
  Chunk A
  Chunk B
  Chunk C

Shard 2:
  Chunk D

Shard 3:
  Chunk E


After Migration:

Shard 1:
  Chunk A
  Chunk B

Shard 2:
  Chunk C
  Chunk D

Shard 3:
  Chunk E
```

In this example, Chunk C moves from Shard 1 to Shard 2.

The migration process involves several steps:

* The cluster identifies a chunk that should move.
* The destination shard receives the chunk's documents and relevant index data.
* Changes made during the migration are tracked and applied.
* MongoDB coordinates the ownership change through cluster metadata.
* The source shard completes cleanup after ownership has changed and the migration is safe to finalize.

The exact internal sequence depends on the MongoDB version and migration implementation.

Applications continue using `mongos` while migrations occur. MongoDB manages routing and migration coordination.

# 🗁 The Balancer

The **balancer** is a background process responsible for coordinating chunk distribution across shards.

Its purpose is to prevent significant data-distribution imbalances when the configured balancing policy determines that migrations are appropriate.

The balancer evaluates chunk distribution and coordinates migrations between shards.

Example:

```text
Initial Distribution:

Shard 1: 12 chunks
Shard 2:  3 chunks
Shard 3:  2 chunks


After Balancing:

Shard 1: 6 chunks
Shard 2: 6 chunks
Shard 3: 5 chunks
```

This is an illustrative example, not a guaranteed final distribution.

The balancer does not simply guarantee equal storage usage or equal query load.

A shard can still become a performance bottleneck even when chunk counts are similar.

# 🗁 Checking Balancer Status

Connect to the cluster through `mongos`.

Check the balancer status:

```javascript
sh.getBalancerState();
```

Check whether balancing is currently enabled:

```javascript
sh.getBalancerState() === true;
```

Inspect cluster information:

```javascript
sh.status();
```

Check whether the balancer is currently running:

```javascript
sh.isBalancerRunning();
```

These commands help distinguish between the configured balancer state and whether balancing activity is currently taking place.

A balancer can be enabled without actively migrating chunks.

# 🗁 Enabling and Disabling the Balancer

Enable balancing:

```javascript
sh.startBalancer();
```

Disable balancing:

```javascript
sh.stopBalancer();
```

Check the current state:

```javascript
sh.getBalancerState();
```

Disabling the balancer stops automatic balancing activity. It does not stop application queries or writes.

**Operational considerations:**

* Do not disable balancing permanently without a clear reason.
* Avoid interrupting migrations unnecessarily.
* Monitor migration activity during large data redistribution operations.
* Plan maintenance windows when migrations could interfere with resource-intensive workloads.
* Verify the behavior of administrative commands for the MongoDB version being used.

# 🗁 Balancer Windows

A balancing window defines when the balancer is allowed to perform balancing work.

For example, an administrator might schedule balancing during low-traffic hours.

Inspect the balancer configuration:

```javascript
use config;

db.settings.find({
  _id: "balancer"
});
```

A balancing window can be configured through the balancer settings:

```javascript
db.settings.updateOne(
  {
    _id: "balancer"
  },
  {
    $set: {
      activeWindow: {
        start: "01:00",
        stop: "05:00"
      }
    }
  },
  {
    upsert: true
  }
);
```

This example configures a daily window from 01:00 to 05:00.

The time window uses the cluster's configured time interpretation. Verify the deployment's timezone and current MongoDB documentation before applying operational schedules.

A balancing window restricts when new balancing work is initiated. It should not be treated as a guarantee that every migration will finish before the window closes.

# 🗁 Inspecting Chunk Distribution

MongoDB provides commands for inspecting how data is distributed across shards.

Connect through `mongos` and select the database:

```javascript
use shop;
```

Inspect collection distribution:

```javascript
db.orders.getShardDistribution();
```

Inspect cluster status:

```javascript
sh.status();
```

Inspect registered shards:

```javascript
db.adminCommand({
  listShards: 1
});
```

These commands provide useful information about the cluster's structure and data distribution.

For detailed operational analysis, use MongoDB monitoring tools and supported administrative interfaces rather than depending on internal metadata collections as an application interface.

# 🗁 Chunk Metadata

MongoDB maintains cluster metadata on the config server replica set.

This metadata describes:

* Sharded collections.
* Shard-key patterns.
* Chunk boundaries.
* Chunk ownership.
* Collection placement information.
* Migration-related state.

For learning purposes, administrators can inspect metadata through the `config` database.

For example:

```javascript
use config;

db.collections.find();

db.chunks.find();
```

The structure and availability of internal metadata collections can vary across MongoDB versions.

Older MongoDB releases used different metadata organization from newer releases.

**Important:** Never manually modify internal chunk metadata to move data or repair distribution. Use supported sharding administration commands and procedures.

# 🗁 Jumbo Chunks

A **jumbo chunk** is a chunk that MongoDB cannot split into smaller chunks at a suitable shard-key boundary, even though it exceeds the configured chunk-size threshold.

This can happen when:

* Many documents share the same shard-key value.
* The shard key has insufficient cardinality.
* A large number of documents occupy one indivisible key range.
* The distribution is highly skewed.

For example, imagine a collection sharded by:

```javascript
{
  country: 1
}
```

If millions of documents have:

```javascript
{
  country: "Bangladesh"
}
```

MongoDB cannot divide documents with the same shard-key value across separate range chunks using that single-field shard key.

This can create an oversized chunk that is difficult to redistribute.

**Potential consequences:**

* Uneven shard storage.
* Migration limitations.
* Write hotspots.
* Reduced scalability.

The correct long-term solution is usually to evaluate the shard-key design rather than attempting to force arbitrary chunk splits.

# 🗁 Chunk Imbalance vs Data Imbalance

Chunk count and data size are not the same thing.

Consider:

```text
Shard 1:
  10 chunks
  20 GB

Shard 2:
  10 chunks
  80 GB

Shard 3:
  10 chunks
  25 GB
```

All three shards contain the same number of chunks, but their storage usage differs significantly.

Possible reasons include:

* Different document sizes.
* Different data density across key ranges.
* Different index sizes.
* Different collection growth patterns.

Therefore, cluster balancing should be evaluated using multiple metrics:

* Chunk distribution.
* Data size.
* Storage usage.
* CPU utilization.
* Query latency.
* Write throughput.
* Network traffic.

A balanced chunk count does not automatically mean a balanced workload.

# 🗁 Resharding and Chunk Redistribution

**Resharding** changes the shard key of an existing sharded collection.

It is different from ordinary chunk migration.

Chunk migration changes where existing shard-key ranges are stored.

Resharding changes the partitioning strategy itself and redistributes collection data using a new shard key.

For example:

```text
Existing shard key:

{ customerId: 1 }


New shard key:

{ region: 1, customerId: 1 }
```

Resharding may be necessary when the original shard key causes:

* Poor distribution.
* Hotspots.
* Inefficient query routing.
* Limited scalability.

MongoDB provides a supported resharding command:

```javascript
db.adminCommand({
  reshardCollection: "shop.orders",
  key: {
    region: 1,
    customerId: 1
  }
});
```

Resharding is an operationally significant procedure. Consider resource consumption, workload impact, backup availability, and version-specific requirements before running it.

For some workloads, shard-key refinement may be more appropriate than full resharding.

# 🗁 Moving Chunks and Manual Balancing

MongoDB generally manages chunk placement automatically.

Manual chunk movement is not the preferred routine method for balancing a cluster.

Older releases provided commands such as `moveChunk`, but these interfaces and their availability have changed across MongoDB versions.

For current deployments:

* Prefer the automatic balancer.
* Use supported administrative procedures for exceptional placement requirements.
* Understand zone-based sharding when data placement must follow defined boundaries.
* Consult version-specific documentation before performing manual migrations.

# 🗁 Zone-Based Sharding

**Zone-based sharding** allows administrators to associate shard-key ranges with named zones and assign those zones to specific shards.

This is useful when data placement must follow application or infrastructure requirements.

Examples include:

* Geographic data placement.
* Regulatory or residency requirements.
* Workload isolation.
* Dedicated hardware for specific data ranges.

Example concept:

```text
Zone: ASIA
  Shard 1
  Shard-key range: Asian region

Zone: EUROPE
  Shard 2
  Shard-key range: European region

Zone: AMERICAS
  Shard 3
  Shard-key range: American region
```

Zone configuration involves assigning zones to shards and defining the corresponding shard-key ranges.

Example commands:

```javascript
sh.addShardToZone(
  "shard1",
  "ASIA"
);

sh.addShardToZone(
  "shard2",
  "EUROPE"
);

sh.addShardToZone(
  "shard3",
  "AMERICAS"
);
```

Define a zone range:

```javascript
sh.updateZoneKeyRange(
  "shop.orders",
  {
    region: "ASIA",
    customerId: MinKey
  },
  {
    region: "ASIA",
    customerId: MaxKey
  },
  "ASIA"
);
```

This example assumes the collection uses a compatible ranged compound shard key:

```javascript
{
  region: 1,
  customerId: 1
}
```

Zone ranges must align with the collection's shard-key pattern and valid range boundaries.

Zones influence where chunks are allowed to reside. They do not automatically guarantee equal data size or balanced query traffic.

# 🗁 Chunk Management Best Practices

**Choose an appropriate shard key**

* Prefer sufficient cardinality.
* Avoid extreme frequency skew.
* Consider write distribution.
* Evaluate application query patterns.
* Avoid shard keys that create concentrated write hotspots.

**Monitor distribution**

* Inspect chunk counts and storage usage.
* Monitor migration activity.
* Watch for jumbo chunks.
* Investigate persistent shard imbalance.

**Manage migrations carefully**

* Avoid unnecessary manual interventions.
* Schedule balancing work when appropriate.
* Monitor network and disk activity.
* Account for migrations when planning maintenance.

**Plan for growth**

* Estimate future data volume.
* Consider index overhead.
* Evaluate whether existing shard keys will remain effective.
* Plan capacity across all shards.

**Protect cluster metadata**

* Maintain healthy config server replica sets.
* Follow supported backup and recovery procedures.
* Avoid direct modifications to internal metadata collections.

# 🗁 Practical Exercise

Create a development sharded cluster with at least two shards.

Use an `orders` collection with a ranged shard key:

```javascript
{
  customerId: 1
}
```

Insert enough documents to observe distribution:

```javascript
const orders = [];

for (let i = 1; i <= 10000; i++) {
  orders.push({
    orderId: i,
    customerId: i,
    total: Math.floor(Math.random() * 1000),
    status: i % 2 === 0
      ? "completed"
      : "pending"
  });
}

db.orders.insertMany(orders);
```

Inspect the collection:

```javascript
db.orders.getShardDistribution();
```

Inspect the cluster:

```javascript
sh.status();
```

Check balancer status:

```javascript
sh.getBalancerState();

sh.isBalancerRunning();
```

**Additional challenges:**

* Observe how chunks are distributed across shards.
* Investigate how MongoDB handles chunk splitting.
* Compare chunk counts with actual storage usage.
* Examine how the balancer responds to an imbalance.
* Identify the symptoms of a jumbo chunk.
* Experiment with a different shard-key pattern in a separate test collection.
* Explore zone-based sharding.

# 🗁 Knowledge Check

* What is a MongoDB chunk?
* How do chunk boundaries work?
* What is the commonly used default maximum chunk size?
* What is the difference between splitting and migrating a chunk?
* What is the purpose of the balancer?
* How can you inspect the balancer's state?
* What is a balancing window?
* Why can equal chunk counts still result in unequal storage usage?
* What is a jumbo chunk?
* How can poor shard-key cardinality contribute to jumbo chunks?
* What is the difference between chunk migration and resharding?
* What are the benefits of zone-based sharding?
* Why should administrators avoid manually modifying internal chunk metadata?

# 🗁 Key Takeaways

* MongoDB divides sharded collections into logical shard-key ranges called chunks.
* Every chunk belongs to one shard at a time.
* Chunk splitting creates smaller ranges.
* Chunk migration moves ranges between shards.
* The balancer coordinates automatic data redistribution.
* Chunk count does not necessarily represent actual storage or workload balance.
* Jumbo chunks can prevent effective redistribution.
* Resharding changes the partitioning strategy.
* Zones provide controlled shard-key range placement.
* Proper shard-key design is essential for effective chunk management.

# 🗁 Further Reading

* [MongoDB Sharding](https://www.mongodb.com/docs/manual/sharding/)
* [Sharding Data Partitioning](https://www.mongodb.com/docs/manual/core/sharding-data-partitioning/)
* [Sharded Cluster Balancer](https://www.mongodb.com/docs/manual/core/sharding-balancer-administration/)
* [Chunk Migration](https://www.mongodb.com/docs/manual/core/sharding-balancer-administration/)
* [Jumbo Chunks](https://www.mongodb.com/docs/manual/core/sharding-data-partitioning/#jumbo-chunks)
* [Zone Sharding](https://www.mongodb.com/docs/manual/core/zone-sharding/)
* [Resharding](https://www.mongodb.com/docs/manual/core/sharding-reshard-a-collection/)
