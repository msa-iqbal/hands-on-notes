# Redis

Redis is an open-source, in-memory data structure store commonly used as a database, cache, message broker, and streaming platform.

Unlike traditional relational databases that primarily organize data into tables and rows, Redis provides specialized data structures such as strings, lists, sets, sorted sets, hashes, bitmaps, HyperLogLogs, and streams.

Redis is designed for low-latency data access and high-throughput workloads.

It is widely used in modern backend architectures for:

* Application caching.
* Session management.
* Authentication and authorization.
* Rate limiting.
* Real-time leaderboards.
* Message processing.
* Background job queues.
* Pub/Sub messaging.
* Distributed coordination.
* Real-time analytics.

This section covers Redis fundamentals, installation, data structures, commands, expiration, persistence, messaging, streams, transactions, caching, replication, clustering, and practical application patterns.

# 🗁 Contents

| #   | Topic            | What You'll Learn                                                                                      |
| --- | ---------------- | ------------------------------------------------------------------------------------------------------ |
| 01  | Basics           | Redis fundamentals, installation, client tools, configuration, and initial setup                       |
| 02  | Data Types       | Strings, lists, sets, sorted sets, hashes, bitmaps, and HyperLogLogs                                   |
| 03  | Commands         | Key, string, list, set, sorted-set, and hash commands                                                  |
| 04  | Expiration & TTL | Key expiration, TTL, PTTL, expiration commands, and expiration patterns                                |
| 05  | Persistence      | Persistence fundamentals, RDB, AOF, persistence strategies, and configuration                          |
| 06  | Pub/Sub          | Publish/subscribe fundamentals, publishing, subscribing, pattern subscriptions, and messaging patterns |
| 07  | Streams          | Streams, stream commands, consumer groups, message processing, and stream patterns                     |
| 08  | Transactions     | Transactions, `MULTI`, `EXEC`, `WATCH`, and transaction patterns                                       |
| 09  | Caching          | Cache fundamentals, cache-aside, write-through, write-behind, and cache invalidation                   |
| 10  | Replication      | Replication fundamentals, replica configuration, failover, and read replicas                           |
| 11  | Clustering       | Redis Cluster, hash slots, cluster configuration, failover, and cluster management                     |

# 🗁 Structure

The notes progress from **Redis fundamentals → data types and commands → expiration and persistence → Pub/Sub and Streams → transactions and caching → replication → clustering**.

The early topics focus on Redis data structures and everyday operations, while later topics cover persistence, messaging, distributed systems, high availability, scaling, and production-oriented usage.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 What Is Redis?

Redis is an in-memory data structure store.

The name Redis originally stood for **Remote Dictionary Server**.

Redis stores data primarily in memory, allowing applications to access it with very low latency.

A simplified architecture:

```text
       Application
            |
            | Redis Client
            |
            v
       Redis Server
            |
            v
       In-Memory Data
            |
       +----+----+
       |    |    |
       v    v    v
     String List Hash
       |    |    |
       v    v    v
      Set Sorted Set
            |
            v
        Persistence
```

Applications communicate with Redis through a Redis client using the Redis protocol.

Redis processes commands and operates on its in-memory data structures.

Depending on configuration, Redis can also persist data to disk.

# 🗁 Why Use Redis?

Traditional database queries may involve disk I/O, query planning, indexing, and other processing overhead.

Redis keeps its primary working dataset in memory, making many common operations extremely fast.

Common reasons to use Redis include:

**Low latency**

Redis supports fast data access for workloads requiring quick responses.

**Flexible data structures**

Instead of storing everything as simple key-value pairs, Redis provides specialized structures for different use cases.

**Caching**

Frequently accessed application data can be stored temporarily to reduce database queries.

**Real-time processing**

Redis supports counters, rankings, queues, and event-oriented workloads.

**Expiration**

Keys can automatically expire after a configured period.

**Messaging**

Redis provides Pub/Sub and Streams for different messaging requirements.

**Scalability**

Redis supports replication and Redis Cluster for distributing data and improving availability.

# 🗁 Redis vs Traditional Databases

Redis and traditional databases have different design priorities.

| Feature | Redis | Traditional Relational Database |
| --- | --- | --- |
| Primary storage | Memory-oriented | Commonly disk-backed |
| Data model | Data structures and key-value | Tables and rows |
| Query language | Redis commands | SQL |
| Relationships | Application-managed or modeled with structures | Foreign keys and joins |
| Transactions | Command grouping and isolation features | ACID transactions |
| Persistence | Configurable | Generally persistent by default |
| Common use cases | Caching, real-time data, messaging | General-purpose transactional data |
| Complex joins | Not a native relational feature | Supported |
| Data access | Key-based operations | SQL queries |

Redis is not a universal replacement for relational databases.

A typical application can use PostgreSQL or MySQL as its primary database and Redis as a caching or real-time processing layer.

# 🗁 Redis Architecture

Redis follows a client-server architecture.

**Redis Client**

The client is the application or command-line tool that sends commands to Redis.

Examples:

* `redis-cli`
* Node.js Redis client.
* Python Redis client.
* Java Redis client.
* PHP Redis client.

**Redis Server**

The Redis server receives commands, processes them, and returns responses.

It manages:

* Keys.
* Values.
* Data structures.
* Expiration.
* Memory.
* Persistence.
* Replication.
* Client connections.

**Redis Storage**

Redis keeps its active dataset in memory.

Depending on persistence configuration, it can also maintain data on disk through RDB snapshots, AOF logging, or a combination of both.

# 🗁 How Redis Stores Data

Redis uses a key-value model.

Each key identifies a value.

For example:

```text
Key:   user:1001:name
Value: Alice
```

Another example:

```text
Key:   user:1001:email
Value: alice@example.com
```

Redis supports different value types.

```text
user:1001:name       -> String
user:1001:profile    -> Hash
user:1001:followers  -> Set
user:1001:activity   -> List
leaderboard          -> Sorted Set
```

Keys are generally strings, while values can be strings or specialized Redis data structures.

# 🗁 Redis Data Types

Redis provides multiple data types for different application requirements.

| Data Type | Description | Common Use Case |
| --- | --- | --- |
| String | Binary-safe string value | Cache, counters, tokens |
| List | Ordered sequence of values | Queues, activity feeds |
| Set | Unordered collection of unique members | Tags, membership |
| Sorted Set | Unique members ordered by score | Leaderboards, rankings |
| Hash | Field-value collection | User profiles, objects |
| Bitmap | Bit-level operations on strings | Activity tracking |
| HyperLogLog | Approximate cardinality estimation | Unique visitor counting |
| Stream | Append-only event log | Event processing, messaging |

Each data type has specialized commands and operational characteristics.

These are covered in detail throughout the Redis section.

# 🗁 Redis Persistence

Redis is primarily memory-oriented, but it can persist data to disk.

Its main persistence mechanisms are:

**RDB (Redis Database)**

RDB creates point-in-time snapshots of the dataset.

Example:

```text
Redis Memory
     |
     v
 RDB Snapshot
     |
     v
 dump.rdb
```

**AOF (Append Only File)**

AOF records write operations so Redis can reconstruct the dataset during startup.

Example:

```text
SET user:1 Alice
INCR visits
LPUSH tasks task-1
```

These operations are recorded in the AOF file according to the configured persistence policy.

**RDB and AOF Together**

Redis can use both mechanisms to balance recovery speed and durability requirements.

Persistence configuration and trade-offs are covered in the Redis persistence section.

# 🗁 Redis Expiration and TTL

Redis supports automatic key expiration.

A key can be configured to expire after a specified period.

Example:

```redis
SET session:1001 active EX 3600
```

This stores a session value with a one-hour expiration.

TTL means Time To Live.

Inspect the remaining lifetime:

```redis
TTL session:1001
```

Redis can automatically remove expired keys.

Expiration is especially useful for:

* Sessions.
* Temporary authentication tokens.
* Cache entries.
* Verification codes.
* Temporary application state.
* Rate-limiting windows.

# 🗁 Redis Pub/Sub

Redis Pub/Sub provides a messaging mechanism based on channels.

Publishers send messages to channels, and subscribers receive messages from the channels they subscribe to.

```text
         Publisher
              |
              v
        Redis Channel
              |
         +----+----+
         |         |
         v         v
      Subscriber Subscriber
          1           2
```

Example:

```redis
SUBSCRIBE notifications
```

Publish a message:

```redis
PUBLISH notifications "New order received"
```

Redis delivers the message to currently subscribed clients.

Traditional Pub/Sub does not provide message persistence or guaranteed delivery to disconnected subscribers.

For durable message processing, Redis Streams may be more appropriate.

# 🗁 Redis Streams

Redis Streams provide an append-only log of messages.

They support:

* Message IDs.
* Event storage.
* Consumer groups.
* Message acknowledgment.
* Pending message tracking.
* Message claiming and recovery.

A simplified architecture:

```text
         Producers
              |
              v
        Redis Stream
              |
       +------+------+
       |             |
       v             v
   Consumer Group  Consumer Group
       |
       +----+----+
            |
       +----+----+
       |         |
       v         v
   Consumer 1 Consumer 2
```

Streams are useful for:

* Background job processing.
* Event-driven systems.
* Activity tracking.
* Asynchronous workflows.
* Message processing pipelines.

# 🗁 Redis Transactions

Redis provides transaction commands for grouping operations.

The main commands include:

* `MULTI`
* `EXEC`
* `DISCARD`
* `WATCH`

Example:

```redis
MULTI
SET user:1001 Alice
INCR user:1001:visits
EXEC
```

Redis queues the commands after `MULTI` and executes them when `EXEC` is called.

`WATCH` provides optimistic concurrency control by allowing a transaction to be aborted if watched keys change before execution.

Redis transactions have different semantics from relational database transactions. In particular, they do not provide general rollback of commands that have already executed.

# 🗁 Redis Replication

Redis supports primary-replica replication.

A primary accepts writes and replicates data to connected replicas.

```text
          Application
               |
               v
          Redis Primary
               |
        +------+------+
        |             |
        v             v
     Replica 1     Replica 2
```

Replication helps:

* Maintain additional data copies.
* Distribute read workloads.
* Support failover architectures.
* Improve availability when combined with monitoring and failover management.

Redis replication is generally asynchronous, so replicas may temporarily lag behind the primary.

# 🗁 Redis Clustering

Redis Cluster distributes data across multiple nodes.

It uses hash slots to determine where keys are stored.

Redis Cluster provides:

* Data partitioning.
* Horizontal scalability.
* Distributed key storage.
* Replication within the cluster.
* Automatic failover for supported failure scenarios.

A simplified architecture:

```text
             Redis Cluster
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
     Node A      Node B      Node C
    Slots       Slots       Slots
     0-5460    5461-10922  10923-16383
```

Redis Cluster uses 16,384 hash slots.

Each key is mapped to a slot, and the cluster routes operations to the appropriate node.

# 🗁 Common Redis Use Cases

**Application caching**

Store frequently accessed database results.

```text
Application
     |
     v
  Redis Cache
     |
     | Cache Miss
     v
Primary Database
```

**Session storage**

Store application session information with expiration.

```redis
SET session:abc123 "user:1001" EX 1800
```

**Rate limiting**

Track request counts over a time window.

```redis
INCR rate:user:1001
EXPIRE rate:user:1001 60
```

**Leaderboards**

Use sorted sets to rank players by score.

```redis
ZADD leaderboard 1500 player:1001
```

**Background jobs**

Use lists or streams to coordinate asynchronous work.

**Real-time notifications**

Use Pub/Sub to distribute transient messages.

**Distributed coordination**

Use atomic commands and carefully designed locking patterns to coordinate processes.

# 🗁 Redis and Backend Architecture

Redis is commonly integrated into backend applications as an additional infrastructure component.

Example architecture:

```text
              Client
                |
                v
           Backend API
                |
         +------+------+
         |             |
         v             v
      Redis        Database
      Cache        PostgreSQL
         |
         v
   Fast Data Access
```

A backend application may use Redis for:

* Caching database queries.
* Managing sessions.
* Storing temporary state.
* Rate limiting API endpoints.
* Processing asynchronous jobs.
* Coordinating distributed workers.

For example, a Node.js API can check Redis before querying PostgreSQL.

```javascript
const cachedUser = await redis.get("user:1001");

if (cachedUser) {
  return JSON.parse(cachedUser);
}

const user = await database.user.findUnique({
  where: {
    id: 1001
  }
});

if (user) {
  await redis.set(
    "user:1001",
    JSON.stringify(user),
    {
      EX: 300
    }
  );
}

return user;
```

This example uses the cache-aside pattern.

The application checks the cache first and queries the primary database only when the cache does not contain the requested data.

# 🗁 Redis Advantages

* Very low-latency data access for suitable workloads.
* Rich built-in data structures.
* Atomic execution of individual commands.
* Automatic key expiration.
* Built-in messaging capabilities.
* Replication support.
* Redis Cluster for horizontal partitioning.
* Multiple persistence mechanisms.
* Broad programming language support.
* Useful integration with modern backend architectures.

# 🗁 Redis Limitations

* Memory capacity can become a major cost factor.
* Persistence requires appropriate configuration.
* Complex relational queries are not a native strength.
* Traditional Pub/Sub does not provide durable delivery.
* Large values and expensive commands can affect latency.
* Replication can experience lag.
* Cluster operations introduce architectural complexity.
* Application-level data consistency must be designed carefully.

Redis should be selected according to workload requirements rather than simply because it is fast.

# 🗁 Redis Learning Roadmap

This Redis curriculum follows a practical learning sequence.

| Section | Topics |
| --- | --- |
| Basics | Redis fundamentals, installation, clients, configuration |
| Data Types | Strings, lists, sets, sorted sets, hashes, bitmaps, HyperLogLogs |
| Commands | Key, string, list, set, sorted-set, and hash commands |
| Expiration and TTL | Expiration, TTL, PTTL, expiration patterns |
| Persistence | RDB, AOF, persistence configuration |
| Pub/Sub | Publishing, subscribing, pattern subscriptions |
| Streams | Stream commands, consumer groups, message processing |
| Transactions | MULTI, EXEC, WATCH, transaction patterns |
| Caching | Cache basics, cache-aside, write-through, write-behind, invalidation |
| Replication | Replication configuration, failover, read replicas |
| Clustering | Hash slots, cluster configuration, failover, management |

# 🗁 Recommended Learning Environment

For practical Redis learning, prepare the following tools:

| Tool | Purpose |
| --- | --- |
| Redis Server | Runs the Redis database |
| redis-cli | Interacts with Redis through commands |
| Docker | Runs isolated Redis environments |
| Redis Insight | GUI for inspecting Redis data |
| Node.js | Backend integration and application examples |
| Redis client library | Connects applications to Redis |

Useful resources:

* [Redis Official Documentation](https://redis.io/docs/latest/)
* [Redis Commands Reference](https://redis.io/docs/latest/commands/)
* [Redis Download](https://redis.io/downloads/)
* [Redis Insight](https://redis.io/insight/)
* [Redis GitHub Repository](https://github.com/redis/redis)

# 🗁 Practical Learning Projects

After completing the Redis sections, build these projects:

**Redis-powered API cache**

* Connect a backend API to Redis.
* Cache database query results.
* Implement cache expiration.
* Handle cache misses.
* Implement cache invalidation.

**Session management system**

* Store user sessions in Redis.
* Configure session expiration.
* Implement logout and session deletion.
* Integrate Redis with authentication middleware.

**API rate limiter**

* Track requests by user or IP.
* Implement fixed-window rate limiting.
* Explore sliding-window approaches.
* Return appropriate HTTP 429 responses.

**Real-time leaderboard**

* Store player scores using sorted sets.
* Retrieve top-ranked players.
* Update scores atomically.
* Display player rankings.

**Background job processor**

* Use Redis Streams.
* Create consumer groups.
* Process messages.
* Acknowledge completed work.
* Recover pending messages.

**Redis high-availability lab**

* Configure a primary and replicas.
* Observe replication.
* Test failover.
* Explore Redis Sentinel and Redis Cluster.

# 🗁 Key Takeaways

* Redis is an in-memory data structure store.
* It is commonly used for caching, sessions, messaging, and real-time processing.
* Redis supports strings, lists, sets, sorted sets, hashes, bitmaps, HyperLogLogs, and streams.
* Redis can persist data through RDB snapshots and AOF logging.
* TTL enables automatic key expiration.
* Pub/Sub supports transient messaging, while Streams support persisted event processing.
* Redis transactions group commands and provide optimistic concurrency through `WATCH`.
* Replication maintains additional data copies.
* Redis Cluster distributes data across 16,384 hash slots.
* Redis frequently complements relational databases rather than replacing them.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis Data Types](https://redis.io/docs/latest/develop/data-types/)
* [Redis Commands](https://redis.io/docs/latest/commands/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
