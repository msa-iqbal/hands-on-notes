# Redis Read Replicas

Redis Read Replicas are Redis instances that maintain copies of data from a primary server and serve read requests.

They allow applications to distribute read workloads across multiple Redis servers instead of sending every request to a single primary.

Read replicas are particularly useful for read-heavy applications where many clients access the same dataset.

This document covers read replica architecture, read distribution, consistency, Node.js integration, monitoring, performance considerations, and practical implementation patterns.

# 🗁 Understanding Read Replicas

In a basic Redis deployment, the primary handles both reads and writes.

```text
             Application
                  |
                  v
             Redis Primary
               Reads
               Writes
```

As traffic increases, read operations can consume a significant portion of the primary's resources.

Read replicas help distribute that workload.

```text
                Application
                     |
           +---------+---------+
           |         |         |
           v         v         v
        Primary   Replica 1  Replica 2
        Writes      Reads      Reads
```

The primary remains responsible for write operations.

Replicas receive changes from the primary and can serve suitable read operations.

Redis replication is asynchronous by default, so replicas may temporarily return stale data.

# 🗁 Read Replica Architecture

A read replica is a Redis server configured to follow a primary.

Consider the following architecture:

```text
                 Application
                      |
                Read/Write Layer
                      |
             +--------+--------+
             |                 |
             v                 v
        Redis Primary     Read Router
             |             /       \
             |            v         v
             |        Replica 1  Replica 2
             |            ^         ^
             +------------+---------+
                  Replication
```

The application or its connection-management layer decides where each operation should go.

Typical routing:

| Operation | Destination |
| --- | --- |
| `SET` | Primary |
| `GET` | Primary or replica |
| `INCR` | Primary |
| `HSET` | Primary |
| `HGET` | Primary or replica |
| `LPUSH` | Primary |
| `LRANGE` | Primary or replica |
| `DEL` | Primary |
| `EXISTS` | Primary or replica |

The distinction is based on whether the operation changes data or reads data.

Some commands that appear to be reads can still have side effects or require special consideration. Routing decisions should be based on command semantics rather than command names alone.

# 🗁 Configure Redis Read Replicas

Read replicas use the same replication configuration as ordinary Redis replicas.

### 🖆 Configure the Primary

Suppose the primary has this address:

```text
192.168.1.10:6379
```

It accepts writes and propagates changes to replicas.

### 🖆 Configure Replica 1

In Replica 1's configuration file:

```conf
replicaof 192.168.1.10 6379
replica-read-only yes
```

### 🖆 Configure Replica 2

In Replica 2's configuration file:

```conf
replicaof 192.168.1.10 6379
replica-read-only yes
```

Both replicas maintain copies of the primary's dataset.

### 🖆 Verify the Replication Relationship

On the primary:

```redis
INFO replication
```

Look for:

```text
role:master
connected_slaves:2
```

The output may also include individual replica addresses, ports, states, and offsets.

On each replica:

```redis
ROLE
```

Verify that it reports a replica role and a connected primary.

# 🗁 Read Distribution Strategies

Redis does not automatically distribute application reads across ordinary replicas.

The application, client library, proxy, or service-discovery layer must implement read routing.

Several strategies are commonly used.

### 🖆 Primary-Only Reads

All reads and writes go to the primary.

```text
Application
     |
     v
  Primary
```

Advantages:

* Simplest architecture.
* Avoids replica lag for ordinary reads.
* Easier consistency management.
* No read-routing complexity.

Disadvantages:

* All read traffic consumes primary resources.
* Limited read scaling.

This approach is appropriate when the workload does not require replica-based read scaling.

### 🖆 Round-Robin Reads

Distribute read requests across available replicas in sequence.

```text
Read 1 -> Replica 1
Read 2 -> Replica 2
Read 3 -> Replica 1
Read 4 -> Replica 2
```

Advantages:

* Simple distribution.
* Spreads requests across replicas.
* Easy to implement.

Disadvantages:

* Does not account for different server capacities.
* Does not account for replica lag.
* A slow replica can still receive requests.

### 🖆 Random Read Distribution

Choose a replica randomly for each read request.

```text
                Read Request
                     |
                     v
                Read Router
                  /     \
                 v       v
             Replica 1 Replica 2
```

Advantages:

* Simple implementation.
* Can distribute traffic across replicas.
* Avoids maintaining a strict request sequence.

Disadvantages:

* Distribution may be uneven over short intervals.
* Does not account for replica health or lag.

### 🖆 Least-Connections Routing

Route requests to the replica with the fewest active connections.

This is useful when connection workloads differ significantly.

However, connection count does not always reflect actual Redis processing load.

A replica with fewer connections can still be slower because of CPU, memory, or network constraints.

### 🖆 Weighted Routing

Assign different traffic weights to replicas according to their capacity.

Example:

| Replica | Weight |
| --- | ---: |
| Replica 1 | 70% |
| Replica 2 | 30% |

Replica 1 receives approximately 70% of eligible read requests, while Replica 2 receives approximately 30%.

Weighted routing is useful when replicas have different hardware resources.

# 🗁 Read Consistency

Read replicas introduce an important consistency consideration: replication lag.

Redis replication is asynchronous by default.

A successful write on the primary does not necessarily mean every replica has already applied that write.

### 🖆 Stale Read Example

Suppose an application updates a user's balance:

```redis
SET user:101:balance 500
```

The primary now contains:

```text
user:101:balance = 500
```

A replica may still contain:

```text
user:101:balance = 450
```

If the application immediately reads from that replica, it may receive `450`.

This is called a stale read.

### 🖆 Eventual Consistency

Under normal conditions, replicas continue processing replication data until they catch up with the primary.

Eventually, they should reflect the primary's replicated changes.

This behavior is commonly described as eventual consistency.

However, network failures, disconnections, or primary changes can affect synchronization.

### 🖆 Read-After-Write Consistency

Read-after-write consistency means that after a client successfully updates a value, its subsequent read observes that update.

A straightforward strategy is to route consistency-sensitive reads to the primary.

Example:

```text
Write Request
     |
     v
  Primary
     |
     v
Read Immediately
     |
     v
  Primary
```

This avoids depending on replica synchronization timing.

### 🖆 Session-Based Read Routing

An application can route reads to the primary immediately after a write and use replicas for other reads.

For example:

* User updates profile information.
* Application writes to the primary.
* Application reads the updated profile from the primary.
* Other unrelated profile reads may use replicas.

This approach can improve scalability without sacrificing immediate visibility for selected operations.

# 🗁 WAIT and Replica Acknowledgments

Redis provides the `WAIT` command to wait for acknowledgments from replicas for writes previously issued by the current client connection.

Example:

```redis
SET user:101:balance 500

WAIT 1 1000
```

This waits for one replica to acknowledge the relevant replication offset, with a timeout of 1,000 milliseconds.

The returned integer indicates how many replicas acknowledged the write before the command completed.

### 🖆 Important Considerations

`WAIT` can reduce the probability of losing recent writes during certain failure scenarios.

However:

* It does not guarantee that every replica has applied the write.
* It does not guarantee that a specific read replica is already suitable for the next read.
* It does not guarantee disk persistence.
* It does not provide strong consistency.
* A timeout does not mean the original write was rolled back.

Use primary reads when immediate read-after-write visibility is required.

# 🗁 Node.js Read Replica Architecture

A Node.js application can use separate Redis clients for primary writes and replica reads.

Install the Redis package:

```bash
npm install redis
```

### 🖆 Create the Primary Client

```javascript
import { createClient } from "redis";

const primary = createClient({
  url: "redis://192.168.1.10:6379",
});

primary.on("error", (error) => {
  console.error("Primary Redis error:", error);
});

await primary.connect();
```

### 🖆 Create Replica Clients

```javascript
import { createClient } from "redis";

const replica1 = createClient({
  url: "redis://192.168.1.20:6379",
});

const replica2 = createClient({
  url: "redis://192.168.1.30:6379",
});

for (const client of [replica1, replica2]) {
  client.on("error", (error) => {
    console.error("Replica Redis error:", error);
  });

  await client.connect();
}
```

### 🖆 Implement Round-Robin Read Routing

```javascript
const replicas = [replica1, replica2];

let currentReplica = 0;

function getReadClient() {
  const client = replicas[currentReplica];

  currentReplica = (currentReplica + 1) % replicas.length;

  return client;
}
```

The function returns replicas in sequence.

### 🖆 Implement a Redis Service

```javascript
async function setValue(key, value) {
  return primary.set(key, value);
}

async function getValue(key) {
  const client = getReadClient();

  return client.get(key);
}

async function getValueFromPrimary(key) {
  return primary.get(key);
}

async function deleteValue(key) {
  return primary.del(key);
}
```

Usage:

```javascript
await setValue("user:101:name", "Alice");

const value = await getValueFromPrimary("user:101:name");

console.log(value);
```

The example deliberately uses the primary for the immediate read after the write.

For production systems, add connection health checks, replica selection based on availability, failure handling, and reconnection management.

### 🖆 Close Connections

```javascript
await Promise.all([
  primary.close(),
  replica1.close(),
  replica2.close(),
]);
```

# 🗁 Handling Unavailable Replicas

A read router should not blindly select a replica that is unavailable.

Consider:

```text
                Read Router
                 /       \
                v         v
           Replica 1   Replica 2
             Healthy   Unavailable
```

If Replica 2 is unavailable, the router should avoid sending requests to it.

Common strategies include:

* Checking connection status.
* Monitoring Redis health.
* Maintaining a healthy replica pool.
* Removing unhealthy replicas from rotation.
* Retrying eligible reads.
* Falling back to the primary when appropriate.

### 🖆 Example: Basic Health-Aware Selection

```javascript
function getHealthyReplica(clients, currentIndex) {
  for (let i = 0; i < clients.length; i++) {
    const index = (currentIndex + i) % clients.length;
    const client = clients[index];

    if (client.isReady) {
      return {
        client,
        nextIndex: (index + 1) % clients.length,
      };
    }
  }

  return null;
}
```

This example checks the client's readiness state.

It is not a complete health-management system. Production systems should also consider command timeouts, replica lag, connection recovery, and repeated failures.

# 🗁 Read Replicas and Redis Sentinel

Redis Sentinel monitors primary-replica deployments and provides automatic failover.

It also provides information about the current primary and available replicas.

An application can discover replicas through Sentinel.

Useful commands include:

```redis
SENTINEL MASTER mymaster
```

```redis
SENTINEL REPLICAS mymaster
```

```redis
SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
```

Sentinel does not automatically distribute application reads across replicas.

The application still needs a read-routing strategy.

### 🖆 Sentinel-Aware Architecture

```text
             Application
                  |
             Redis Client
                  |
              Sentinel
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Primary Replica Replica
                 1       2
```

The client discovers the current primary through Sentinel.

It can also discover replicas and distribute suitable reads.

After failover, the application should refresh its topology information.

# 🗁 Read Replicas and Redis Cluster

Redis Cluster also supports replicas.

In a cluster, each primary shard can have one or more replicas.

Example:

```text
              Redis Cluster

       +-----------------------+
       |                       |
       v                       v
   Primary A               Primary B
       |                       |
       v                       v
   Replica A1              Replica B1
```

Each primary owns a range of hash slots.

Its replicas maintain copies of that primary's shard.

Cluster-aware clients can use read-scaling features such as replica reads.

### 🖆 READONLY Command

Redis Cluster clients can issue:

```redis
READONLY
```

This enables a connection to read from replica nodes in a cluster.

The client can then send eligible read requests to replicas.

To return the connection to the normal read-write routing mode:

```redis
READWRITE
```

`READONLY` is a connection-level mode for Redis Cluster. It does not make an ordinary standalone replica writable.

### 🖆 READONLY Limitations

Replica reads in Redis Cluster can return stale data.

They should be used when the application can tolerate replication lag.

Writes must still be routed to the appropriate primary.

# 🗁 Read Replica Performance Considerations

Read replicas improve capacity only when they are configured and used appropriately.

### 🖆 Read Throughput

Multiple replicas can handle additional read requests.

However, throughput depends on:

* CPU capacity.
* Memory performance.
* Network bandwidth.
* Command complexity.
* Number of concurrent clients.
* Dataset size.
* Replication workload.

### 🖆 Replication Overhead

Replicas consume resources to receive and apply updates from the primary.

A write-heavy workload can reduce the resources available for read requests.

### 🖆 Memory Requirements

Each ordinary replica maintains its own copy of the dataset.

Adding replicas increases total memory consumption across the deployment.

### 🖆 Network Bandwidth

The primary must send replication data to connected replicas.

Adding replicas increases network traffic and can increase the primary's replication overhead.

### 🖆 Connection Management

Each Redis client connection consumes server resources.

Use connection pooling or a carefully managed number of long-lived connections rather than creating a new connection for every request.

### 🖆 Read Distribution Is Not Always Faster

A replica may be slower than the primary because of hardware differences, network latency, or replication workload.

Measure actual performance before choosing a routing strategy.

# 🗁 Monitoring Read Replicas

Read replica monitoring should cover both availability and replication health.

### 🖆 Check Replica Role

```redis
ROLE
```

Verify that the instance is operating as a replica.

### 🖆 Inspect Replication Information

```redis
INFO replication
```

Important fields include:

| Field | Purpose |
| --- | --- |
| `role` | Current server role |
| `master_host` | Primary address |
| `master_port` | Primary port |
| `master_link_status` | Primary connection status |
| `master_last_io_seconds_ago` | Time since last primary interaction |
| `master_sync_in_progress` | Synchronization status |
| `slave_repl_offset` | Replica replication offset |

### 🖆 Monitor Memory

```redis
INFO memory
```

Useful fields include:

* `used_memory`.
* `used_memory_peak`.
* `used_memory_rss`.
* `maxmemory`.

### 🖆 Monitor Command Statistics

```redis
INFO commandstats
```

This provides command execution statistics that can help identify read-heavy workloads.

### 🖆 Monitor Client Connections

```redis
INFO clients
```

Inspect connection counts and client-related resource usage.

### 🖆 Monitor Latency

```redis
LATENCY LATEST
```

This reports recent latency events when latency monitoring is enabled and applicable.

Monitoring should include application-level read latency, error rates, replica availability, and replication lag indicators.

# 🗁 Common Read Replica Problems

### 🖆 Stale Data

Possible causes:

* Normal asynchronous replication.
* High write throughput.
* Network latency.
* Replica processing delays.

Use primary reads for consistency-sensitive operations.

### 🖆 Uneven Read Distribution

Possible causes:

* Incorrect round-robin implementation.
* Different request patterns.
* Unequal replica capacity.
* Unhealthy replica connections.

Use weighted routing or health-aware load balancing when appropriate.

### 🖆 Replica Overload

Possible causes:

* Too many read requests.
* Expensive commands.
* Large key operations.
* Insufficient hardware resources.

Inspect command statistics, CPU utilization, latency, and memory.

### 🖆 Primary Network Overload

Possible causes:

* Too many replicas.
* High replication throughput.
* Large full synchronizations.
* Insufficient network capacity.

Inspect replication traffic and consider network and hardware improvements.

### 🖆 Read Requests Fail During Failover

Possible causes:

* The application uses stale topology information.
* The replica is promoted.
* Connections to old nodes are no longer valid.
* The client does not rediscover the topology.

Use Sentinel-aware or Cluster-aware clients as appropriate.

# 🗁 When to Use Read Replicas

Read replicas are useful when:

* Applications have a high read-to-write ratio.
* Read requests can tolerate eventual consistency.
* A single primary is approaching its read capacity.
* Multiple application services need read access.
* Read workloads can be distributed geographically or across infrastructure.

Typical examples include:

* Product catalog reads.
* Public profile information.
* Frequently accessed reference data.
* Cached configuration.
* Read-heavy dashboards.
* Analytics that tolerate slightly stale data.

Avoid routing consistency-sensitive operations to replicas without an explicit consistency strategy.

# 🗁 Hands-on Practice

### 🖆 Exercise: Create Multiple Read Replicas

Requirements:

* Create one primary.
* Create two replicas.
* Configure both replicas.
* Verify synchronization.
* Read the same key from both replicas.

### 🖆 Exercise: Implement Round-Robin Routing

Requirements:

* Connect a Node.js application to two replicas.
* Implement round-robin selection.
* Send repeated read requests.
* Log the selected replica.
* Verify request distribution.

### 🖆 Exercise: Test Read-After-Write Behavior

Requirements:

* Write a value to the primary.
* Immediately read from a replica.
* Compare the result with a primary read.
* Observe replication timing.
* Implement a primary-read fallback.

### 🖆 Exercise: Simulate Replica Failure

Requirements:

* Stop one replica.
* Attempt read distribution.
* Verify that unavailable replicas are excluded.
* Restore the replica.
* Confirm that it synchronizes.

### 🖆 Exercise: Monitor Replication Lag

Requirements:

* Generate repeated writes.
* Inspect replication offsets.
* Monitor replica connection state.
* Observe synchronization under load.

### 🖆 Exercise: Integrate Sentinel

Requirements:

* Create a primary-replica deployment.
* Configure three Sentinel instances.
* Discover the primary and replicas.
* Route writes to the primary.
* Route suitable reads to replicas.
* Trigger failover and verify topology rediscovery.

### 🖆 Exercise: Benchmark Read Distribution

Compare:

* Primary-only reads.
* Round-robin replica reads.
* Weighted replica reads.

Measure:

* Requests per second.
* Average latency.
* p95 latency.
* p99 latency.
* Error rate.
* Primary CPU utilization.
* Replica CPU utilization.

Use the results to determine whether replica-based read scaling benefits the workload.

# 🗁 Knowledge Check

* What is a Redis read replica?
* Why are read replicas useful?
* Does Redis automatically distribute reads across ordinary replicas?
* What is round-robin read routing?
* What is weighted read routing?
* What causes stale reads?
* What is eventual consistency?
* How can an application provide read-after-write consistency?
* What does the `WAIT` command do?
* Why does `WAIT` not guarantee strong consistency?
* How can an application avoid sending reads to unavailable replicas?
* How do Sentinel and Redis Cluster support replica discovery?
* What does the Redis Cluster `READONLY` command do?
* Why does adding replicas increase memory and network requirements?
* Which Redis commands help monitor replica health?
* When should an application read from the primary instead of a replica?

# 🗁 Key Takeaways

* Read replicas maintain copies of primary data and serve suitable read requests.
* The primary remains responsible for writes.
* Redis does not automatically load-balance ordinary application reads across standalone replicas.
* Applications need an explicit read-routing strategy.
* Round-robin, random, least-connections, and weighted routing are common approaches.
* Asynchronous replication can cause stale reads.
* Primary reads are appropriate when immediate read-after-write visibility is required.
* `WAIT` improves replica acknowledgment but does not provide strong consistency.
* Sentinel supports replica monitoring and discovery but does not automatically distribute application reads.
* Redis Cluster supports replica reads through connection-level read-only mode.
* Replicas increase memory, CPU, and network requirements.
* Monitoring replication health and application-level latency is essential.

# 🗁 Further Reading

* [Redis Replication Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
* [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [Redis READONLY](https://redis.io/docs/latest/commands/readonly/)
* [Redis READWRITE](https://redis.io/docs/latest/commands/readwrite/)
* [Redis WAIT](https://redis.io/docs/latest/commands/wait/)
* [Redis ROLE](https://redis.io/docs/latest/commands/role/)
* [Redis INFO](https://redis.io/docs/latest/commands/info/)
* [node-redis Documentation](https://github.com/redis/node-redis)
