# Redis Cluster Basics

Redis Cluster is a distributed implementation of Redis that provides horizontal data partitioning, high availability, and automatic failover.

Unlike a traditional primary-replica deployment, where every replica maintains a copy of the entire dataset, Redis Cluster divides the dataset across multiple primary nodes.

Each primary owns a portion of the dataset, and its replicas maintain copies of that portion.

Redis Cluster is designed to support large datasets and high-throughput workloads that need to scale across multiple Redis servers.

This document introduces Redis Cluster architecture, sharding, hash slots, node roles, client routing, failover, cluster requirements, and practical deployment concepts.

# 🗁 What Is Redis Cluster?

Redis Cluster is a distributed Redis architecture in which data is partitioned across multiple primary nodes.

Each primary node manages a subset of the dataset.

For example, consider a cluster with three primary nodes:

```text
                 Redis Cluster
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Primary A    Primary B    Primary C
       Slots        Slots        Slots
       0-5460       5461-10922   10923-16383
```

Each primary stores only the keys assigned to its hash slots.

This allows the dataset to grow beyond the practical memory capacity of a single Redis server.

### 🖆 Traditional Replication vs Redis Cluster

Traditional primary-replica architecture:

```text
             Primary
                |
        +-------+-------+
        |               |
        v               v
     Replica 1       Replica 2

   Each replica contains the full dataset.
```

Redis Cluster architecture:

```text
             Redis Cluster
                   |
        +----------+----------+
        |          |          |
        v          v          v
     Primary A  Primary B  Primary C
        |          |          |
        v          v          v
     Replica A  Replica B  Replica C

   Each primary stores a different dataset partition.
   Each replica copies its corresponding primary.
```

The main difference is data distribution.

Traditional replication duplicates the full dataset, while Redis Cluster partitions the dataset across primary nodes.

# 🗁 Why Use Redis Cluster?

A single Redis server has finite CPU, memory, and network capacity.

Vertical scaling can increase these resources, but it eventually becomes expensive or impractical.

Redis Cluster provides horizontal scaling by distributing data and workload across multiple nodes.

### 🖆 Horizontal Scaling

Add more primary nodes to increase the cluster's total data capacity and potential processing throughput.

```text
Before:

     Primary A
       Entire
       Dataset


After:

   Primary A    Primary B    Primary C
   Part A       Part B       Part C
```

### 🖆 High Availability

Each primary can have one or more replicas.

If a primary fails, an eligible replica can be promoted to become its replacement.

### 🖆 Distributed Workload

Different primary nodes handle different portions of the dataset.

This distributes memory usage and command-processing workloads.

### 🖆 Automatic Failover

Redis Cluster uses its own failure detection, voting, and replica promotion mechanisms.

Redis Sentinel is not required for Redis Cluster failover.

### 🖆 Large Dataset Support

The complete dataset can be distributed across multiple machines.

Each node stores only its assigned partition and associated metadata.

# 🗁 Redis Cluster Architecture

A Redis Cluster consists of multiple Redis nodes communicating with one another.

A typical production deployment includes:

* Multiple primary nodes.
* At least one replica for each primary.
* Cluster communication between nodes.
* Cluster-aware application clients.

### 🖆 Primary Nodes

Primary nodes store and serve the dataset partitions assigned to them.

They handle:

* Write operations for their slots.
* Read operations for their slots.
* Replication to their replicas.
* Cluster metadata and topology participation.

### 🖆 Replica Nodes

Replica nodes maintain copies of their corresponding primary's data.

They provide:

* High availability.
* Automatic failover candidates.
* Optional read scaling.

A replica normally follows one primary at a time.

### 🖆 Example Architecture

```text
                    Application
                         |
                         v
                  Cluster Client
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Primary A   Primary B   Primary C
             |           |           |
             v           v           v
          Replica A  Replica B   Replica C
```

Each primary manages a different portion of the dataset.

The application uses a cluster-aware client to determine which node owns a key.

# 🗁 Redis Cluster Hash Slots

Redis Cluster divides the keyspace into a fixed number of hash slots.

The total number of hash slots is:

<math block value="16384"/>

Every key belongs to exactly one hash slot.

Redis calculates the slot using the CRC16 hashing algorithm:

\[
\text{slot} = \operatorname{CRC16}(\text{key}) \bmod 16384
\]

The resulting slot determines which primary owns the key.

### 🖆 Example

Suppose an application stores:

```redis
SET user:101:name "Alice"
SET user:102:name "Bob"
SET product:501:name "Laptop"
```

Redis calculates a hash slot for each key.

```text
user:101:name   -> Hash Slot A
user:102:name   -> Hash Slot B
product:501:name -> Hash Slot C
```

The corresponding primary handles each key.

The exact slot assignment depends on the CRC16 calculation and the key's contents.

### 🖆 Hash Slot Distribution

A three-primary cluster can distribute the 16,384 slots approximately as follows:

| Primary | Hash Slot Range | Number of Slots |
| --- | --- | ---: |
| Primary A | 0–5460 | 5,461 |
| Primary B | 5461–10922 | 5,462 |
| Primary C | 10923–16383 | 5,461 |

These are example assignments, not mandatory ranges.

Redis Cluster allows hash slots to be assigned and redistributed among primary nodes.

# 🗁 Redis Cluster Key Routing

A cluster-aware client calculates or discovers the hash slot associated with a key.

It then sends the command to the primary responsible for that slot.

```text
             Application
                  |
                  v
             Redis Client
                  |
             Calculate Slot
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Primary A Primary B Primary C
```

The client may cache the cluster topology and slot mapping.

If a command reaches the wrong node, Redis can return a redirection response.

### 🖆 MOVED Redirection

`MOVED` indicates that a key belongs to a different primary.

Example:

```text
-MOVED 12000 192.168.1.20:6379
```

This indicates that slot `12000` belongs to the node at `192.168.1.20:6379`.

The client should update its slot mapping and retry the command against the correct node.

### 🖆 ASK Redirection

`ASK` is used during certain slot migration operations.

Example:

```text
-ASK 12000 192.168.1.30:6379
```

The client should temporarily send the redirected command to the specified node.

It should issue `ASKING` on that connection before retrying the command.

Unlike `MOVED`, `ASK` does not mean the permanent slot ownership has changed.

# 🗁 Redis Cluster Hash Tags

Sometimes an application needs multiple related keys to reside in the same hash slot.

Redis Cluster supports hash tags for this purpose.

A hash tag is a substring enclosed in curly braces.

Redis calculates the slot using the contents inside the braces when a valid non-empty hash tag is present.

Example:

```redis
SET user:{101}:profile "Alice"
SET user:{101}:settings "dark"
SET user:{101}:sessions "3"
```

All three keys use the same hash tag:

```text
101
```

Therefore, they belong to the same hash slot.

### 🖆 Why Hash Tags Matter

Many multi-key commands require all participating keys to belong to the same hash slot.

For example:

```redis
MSET user:{101}:name "Alice" user:{101}:email "alice@example.com"
```

Because both keys share the same hash tag, they can be handled by the same primary.

Without a shared hash tag, the keys may be assigned to different slots, resulting in a cross-slot error.

### 🖆 Hash Tag Design Considerations

Good hash tags should:

* Group keys that frequently participate in multi-key operations.
* Avoid concentrating too much data on one slot.
* Reflect actual application access patterns.
* Be stable and predictable.

Poor hash tag design can create uneven data distribution and hot spots.

# 🗁 Redis Cluster Multi-Key Operations

Redis Cluster supports many multi-key commands, but the keys generally must belong to the same hash slot.

Example:

```redis
MSET cart:{1001}:status "active" cart:{1001}:total "250"
```

This works because both keys use the same hash tag.

However:

```redis
MSET user:101:name "Alice" product:501:name "Laptop"
```

The keys may belong to different hash slots.

Redis can reject this operation with a `CROSSSLOT` error.

### 🖆 Common Cross-Slot Restrictions

Operations that may require same-slot keys include:

* `MGET`.
* `MSET`.
* `DEL` with multiple keys.
* `RENAME`.
* Set operations involving multiple keys.
* Transactions involving multiple keys.
* Lua scripts or Redis Functions accessing multiple keys.

Exact command support depends on the command and Redis version.

Design related keys around hash tags when they must participate in atomic or multi-key operations.

# 🗁 Redis Cluster Replication

Redis Cluster supports replication between primary and replica nodes.

A primary can have multiple replicas.

Example:

```text
             Redis Cluster

       +---------------------------+
       |             |             |
       v             v             v
    Primary A     Primary B     Primary C
       |             |             |
       v             v             v
    Replica A     Replica B     Replica C
```

Each replica maintains a copy of its primary's assigned slots.

Replication is asynchronous by default.

This means replicas may temporarily lag behind their primaries.

### 🖆 Benefits of Replicas

* Automatic failover.
* Additional copies of data.
* Potential read scaling.
* Better availability during node failures.

### 🖆 Replication Limitations

* Replicas consume additional memory.
* Replication creates network traffic.
* Recent writes can be lost during failover.
* A primary and all its replicas becoming unavailable can make their slots unavailable.

Replication does not replace backups.

# 🗁 Redis Cluster Automatic Failover

Redis Cluster monitors the health of cluster nodes.

When a primary becomes unavailable, other nodes communicate about its failure.

The cluster uses voting to determine whether the primary is considered failed.

An eligible replica can then be promoted.

Example:

```text
Before Failure:

       Primary A
           |
           v
       Replica A


After Primary Failure:

       Primary A
        DOWN
           |
           v
       Replica A
        PROMOTED
           |
           v
       New Primary A
```

The new primary takes ownership of the slots previously managed by the failed primary.

The cluster updates its topology so clients can route requests to the new owner.

### 🖆 Failover Requirements

Automatic failover depends on:

* Cluster communication.
* A reachable cluster majority.
* An available replica.
* Replica eligibility.
* Successful failure detection and election.

If the cluster cannot reach the required majority, it may be unable to authorize failover.

# 🗁 Redis Cluster Client Requirements

Applications should use a Redis Cluster-aware client.

A standalone Redis client assumes that one Redis server handles the dataset.

That assumption is incorrect for a cluster because different keys belong to different primary nodes.

A cluster-aware client handles:

* Slot discovery.
* Command routing.
* `MOVED` redirections.
* `ASK` redirections.
* Connection management across nodes.
* Topology refresh.
* Cluster-specific transaction and multi-key restrictions.

### 🖆 Node.js Cluster Client

Install the Redis package:

```bash
npm install redis
```

Example:

```javascript
import { createCluster } from "redis";

const cluster = createCluster({
  rootNodes: [
    {
      url: "redis://192.168.1.10:6379",
    },
    {
      url: "redis://192.168.1.20:6379",
    },
    {
      url: "redis://192.168.1.30:6379",
    },
  ],
});

cluster.on("error", (error) => {
  console.error("Redis Cluster error:", error);
});

await cluster.connect();
```

The root nodes provide initial cluster discovery.

The client discovers the cluster topology and routes commands to the appropriate nodes.

Usage:

```javascript
await cluster.set("user:{101}:name", "Alice");

const name = await cluster.get("user:{101}:name");

console.log(name);
```

Close the connection:

```javascript
await cluster.close();
```

For production deployments, verify the client version's configuration, authentication, TLS, reconnect, and topology-refresh behavior.

# 🗁 Redis Cluster Ports

Redis Cluster uses two communication paths:

* Client connections.
* Cluster bus communication.

The default Redis client port is:

```text
6379
```

The default cluster bus port is the client port plus 10,000:

```text
16379
```

For example:

```text
Redis client port: 6379
Cluster bus port:  16379
```

Cluster bus communication is used for internal cluster coordination, node discovery, failure detection, and related cluster operations.

### 🖆 Network Requirements

Cluster nodes need connectivity for:

* Client connections.
* Cluster bus communication.
* Replication traffic.
* Administrative operations.

The cluster bus port must be reachable between cluster nodes.

Firewall rules should restrict access to trusted network segments.

# 🗁 Redis Cluster Requirements and Limitations

Redis Cluster has architectural requirements that affect application design.

### 🖆 Minimum Primary Nodes

A Redis Cluster has 16,384 hash slots.

For practical production deployments, multiple primary nodes are used to distribute those slots.

A commonly recommended starting architecture is three primaries with at least one replica per primary.

### 🖆 Dataset Distribution

Keys are distributed by hash slot, not by individual request volume.

A hot key remains assigned to one slot and therefore one primary.

Adding nodes does not automatically distribute a single hot key's workload.

### 🖆 Multi-Key Operations

Many multi-key operations require the participating keys to belong to the same slot.

Hash tags help satisfy this requirement.

### 🖆 No General Cross-Shard Transactions

Redis Cluster does not provide a general transaction spanning arbitrary hash slots.

Use application-level workflows or redesign key placement when operations need coordinated behavior.

### 🖆 Availability Depends on Slot Ownership

If all nodes responsible for a slot become unavailable, that portion of the keyspace becomes unavailable.

### 🖆 Asynchronous Replication

A failover can lose recent writes that had not reached the promoted replica.

### 🖆 Client Compatibility

Applications must use cluster-aware clients.

A standalone client cannot be assumed to route commands correctly across all cluster nodes.

# 🗁 Redis Cluster vs Redis Sentinel

Redis Sentinel and Redis Cluster both support high availability, but they address different architectural needs.

| Feature | Redis Sentinel | Redis Cluster |
| --- | --- | --- |
| Data partitioning | No | Yes |
| Multiple primaries | Not within one replication group | Yes |
| Replication | Full dataset per replica | Per-shard replication |
| Automatic failover | Yes | Yes |
| Read scaling | Application-managed | Application/client-managed |
| Cluster-aware routing | Not required for ordinary single-group access | Required |
| Hash slots | No | Yes |
| Cross-slot restrictions | Not applicable | Yes |
| Typical use | High availability for one dataset | Distributed datasets and horizontal scaling |

Choose Sentinel when a single primary-replica group meets capacity requirements.

Choose Redis Cluster when the dataset or workload requires horizontal partitioning.

# 🗁 Useful Redis Cluster Commands

Redis provides commands for inspecting and managing cluster nodes and slots.

### 🖆 CLUSTER INFO

Displays cluster state and statistics.

```redis
CLUSTER INFO
```

Important fields include:

* `cluster_state`.
* `cluster_slots_assigned`.
* `cluster_slots_ok`.
* `cluster_slots_pfail`.
* `cluster_slots_fail`.
* `cluster_known_nodes`.
* `cluster_size`.

A healthy cluster should normally report:

```text
cluster_state:ok
```

### 🖆 CLUSTER NODES

Displays known cluster nodes and their roles, flags, addresses, and slot assignments.

```redis
CLUSTER NODES
```

### 🖆 CLUSTER SLOTS

Displays slot ranges and their assigned nodes.

```redis
CLUSTER SLOTS
```

This command is part of the older cluster topology interface. Newer clients may use `CLUSTER SHARDS` for richer topology information.

### 🖆 CLUSTER MYID

Returns the current node's unique cluster node ID.

```redis
CLUSTER MYID
```

### 🖆 CLUSTER KEYSLOT

Calculates the hash slot for a key.

```redis
CLUSTER KEYSLOT user:{101}:profile
```

This is useful for testing hash tag behavior.

### 🖆 CLUSTER COUNTKEYSINSLOT

Returns the number of keys stored in a slot.

```redis
CLUSTER COUNTKEYSINSLOT 12000
```

### 🖆 CLUSTER GETKEYSINSLOT

Returns keys from a specified slot, up to the requested count.

```redis
CLUSTER GETKEYSINSLOT 12000 10
```

This can help inspect slot contents during troubleshooting.

# 🗁 Hands-on Practice

### 🖆 Exercise: Understand Cluster Hash Slots

Requirements:

* Calculate slots for several keys.
* Use `CLUSTER KEYSLOT`.
* Compare keys with different names.
* Test keys sharing a hash tag.
* Explain why matching hash tags produce the same slot.

Example:

```redis
CLUSTER KEYSLOT user:{101}:profile
CLUSTER KEYSLOT user:{101}:settings
CLUSTER KEYSLOT user:{102}:profile
```

### 🖆 Exercise: Inspect Cluster Topology

Requirements:

* Connect to a cluster node.
* Run `CLUSTER INFO`.
* Run `CLUSTER NODES`.
* Inspect primary and replica roles.
* Identify hash slot assignments.

### 🖆 Exercise: Test Multi-Key Operations

Requirements:

* Create two keys with the same hash tag.
* Execute `MGET` on both keys.
* Create two keys without a shared hash tag.
* Test a multi-key operation.
* Observe the `CROSSSLOT` response where applicable.

### 🖆 Exercise: Test Client Routing

Requirements:

* Connect using a cluster-aware Node.js client.
* Write keys with different hash slots.
* Read those keys.
* Observe how the client routes requests.
* Test application behavior when the topology changes.

### 🖆 Exercise: Inspect Cluster Health

Requirements:

* Run `CLUSTER INFO`.
* Identify assigned and failed slots.
* Inspect node connectivity.
* Compare cluster state before and after a node failure.

# 🗁 Knowledge Check

* What is Redis Cluster?
* Why does Redis Cluster use horizontal partitioning?
* How does Redis Cluster differ from ordinary replication?
* What are primary and replica nodes?
* How many hash slots exist in Redis Cluster?
* How does Redis calculate a key's hash slot?
* What is a hash tag?
* Why are hash tags important for multi-key operations?
* What is a `MOVED` redirection?
* What is an `ASK` redirection?
* What is the difference between `MOVED` and `ASK`?
* How does Redis Cluster perform automatic failover?
* Why does an application need a cluster-aware client?
* What is the Redis cluster bus port?
* Why can a hot key remain a bottleneck even after adding nodes?
* What does `CLUSTER INFO` show?
* How does Redis Cluster differ from Redis Sentinel?

# 🗁 Key Takeaways

* Redis Cluster distributes data across multiple primary nodes.
* It uses 16,384 hash slots to partition the keyspace.
* Each key maps to one hash slot using CRC16.
* Primary nodes own slots and handle writes for their assigned data.
* Replicas maintain copies of their corresponding primaries.
* Redis Cluster supports automatic failover without Redis Sentinel.
* Cluster-aware clients route commands to the correct nodes.
* `MOVED` indicates updated slot ownership, while `ASK` handles temporary redirection during migration.
* Hash tags place related keys in the same slot.
* Many multi-key operations require keys to share a hash slot.
* Cluster nodes communicate over a dedicated cluster bus.
* Redis Cluster provides horizontal scaling but introduces distributed-system and application-design considerations.

# 🗁 Further Reading

* [Redis Cluster Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Redis Cluster Tutorial](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [CLUSTER Commands](https://redis.io/docs/latest/commands/?group=cluster)
* [CLUSTER INFO](https://redis.io/docs/latest/commands/cluster-info/)
* [CLUSTER NODES](https://redis.io/docs/latest/commands/cluster-nodes/)
* [CLUSTER KEYSLOT](https://redis.io/docs/latest/commands/cluster-keyslot/)
* [Node Redis Documentation](https://github.com/redis/node-redis)
