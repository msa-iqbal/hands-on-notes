# Redis Basics

Redis is an in-memory data structure store used for caching, real-time data processing, messaging, session management, and other low-latency application workloads.

Understanding Redis fundamentals is essential before working with its data types, commands, persistence, replication, and clustering.

This document covers how Redis works, its architecture, key-value model, command execution, memory management, atomic operations, client-server communication, and common terminology.

# 🗁 What Is Redis?

Redis is an open-source data structure server that stores and processes data primarily in memory.

Unlike traditional relational databases, Redis does not organize information into tables with rows and columns.

Instead, Redis uses keys to identify values.

Example:

```redis
SET user:1001:name "Alice"
GET user:1001:name
```

Output:

```text
"Alice"
```

Here:

* `SET` stores a value.
* `user:1001:name` is the key.
* `Alice` is the value.
* `GET` retrieves the value.

Redis supports several specialized data structures, making it suitable for more than simple key-value storage.

# 🗁 Redis Architecture

Redis follows a client-server architecture.

```text
             Application
                  |
                  v
             Redis Client
                  |
                  | RESP Protocol
                  |
                  v
             Redis Server
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Keys    Memory  Commands
          |       |       |
          +-------+-------+
                  |
                  v
              Persistence
                  |
             +----+----+
             |         |
             v         v
            RDB       AOF
```

**Redis Client**

A client sends commands to Redis and receives responses.

Examples include:

* `redis-cli`
* Node.js Redis clients.
* Python Redis clients.
* Java Redis clients.
* PHP Redis clients.

**Redis Server**

The server receives commands, processes them, manages data structures, and returns responses.

**Memory**

Redis keeps its active dataset in memory.

**Persistence**

Redis can write data to disk using configured persistence mechanisms.

# 🗁 How Redis Works

Redis uses a request-response communication model.

A client sends a command, Redis processes it, and the result is returned to the client.

Example:

```redis
SET product:1001 "Laptop"
GET product:1001
EXISTS product:1001
DEL product:1001
```

The operations are:

| Command | Purpose |
|---|---|
| `SET` | Stores a value |
| `GET` | Retrieves a value |
| `EXISTS` | Checks whether a key exists |
| `DEL` | Deletes a key |

Redis commands are generally executed sequentially by the server's command execution engine.

This design helps provide predictable atomic execution for individual commands.

Some Redis operations and background activities use additional threads, so it is not accurate to assume that every part of Redis runs on a single thread.

# 🗁 Redis Key-Value Model

Redis stores data using keys and values.

A key identifies a particular value.

Example:

```redis
SET app:name "My Application"
SET app:version "1.0.0"
SET app:environment "production"
```

Conceptually:

```text
+----------------------+------------------+
| Key                  | Value            |
+----------------------+------------------+
| app:name             | My Application   |
| app:version          | 1.0.0            |
| app:environment      | production       |
+----------------------+------------------+
```

Redis keys are binary-safe strings.

Values can be:

* Strings.
* Lists.
* Sets.
* Sorted sets.
* Hashes.
* Bitmaps.
* HyperLogLogs.
* Streams.

# 🗁 Redis Key Naming Conventions

Redis does not require a specific naming convention, but consistent key naming makes applications easier to maintain.

A common approach uses colons to separate logical components.

Examples:

```text
user:1001
user:1001:profile
user:1001:email
session:abc123
product:5001
order:1001
cache:homepage
rate-limit:user:1001
```

A useful naming pattern is:

```text
<entity>:<identifier>:<attribute>
```

For example:

```text
user:1001:name
user:1001:email
user:1001:status
```

For larger applications, include an application or environment prefix when multiple systems share a Redis deployment.

```text
production:shop:user:1001
development:shop:user:1001
```

Avoid excessively long keys because key names consume memory and make debugging more difficult.

# 🗁 Redis Data Types Overview

Redis provides specialized data structures for different workloads.

**String**

Stores binary-safe string values.

```redis
SET user:1001 "Alice"
GET user:1001
```

Common use cases:

* Caching.
* Tokens.
* Counters.
* Configuration values.

**List**

Stores an ordered sequence of elements.

```redis
LPUSH tasks "task-1"
LPUSH tasks "task-2"
LRANGE tasks 0 -1
```

Common use cases:

* Queues.
* Activity feeds.
* Ordered collections.

**Set**

Stores unique, unordered members.

```redis
SADD skills "JavaScript" "Python" "Go"
SMEMBERS skills
```

Common use cases:

* Unique tags.
* Membership tracking.
* Set operations.

**Sorted Set**

Stores unique members associated with scores.

```redis
ZADD leaderboard 1500 "player:1001"
ZADD leaderboard 1800 "player:1002"
ZRANGE leaderboard 0 -1 WITHSCORES
```

Common use cases:

* Leaderboards.
* Rankings.
* Priority-based data.

**Hash**

Stores field-value pairs.

```redis
HSET user:1001 name "Alice" email "alice@example.com"
HGET user:1001 name
```

Common use cases:

* User profiles.
* Product attributes.
* Structured application data.

**Bitmap**

Supports bit-level operations on string values.

Common use cases:

* Activity tracking.
* Feature flags.
* Compact boolean data.

**HyperLogLog**

Provides approximate cardinality estimation.

Common use cases:

* Unique visitor counting.
* Approximate distinct-item counting.

**Stream**

Stores an append-only sequence of entries.

Common use cases:

* Event processing.
* Message processing.
* Consumer groups.
* Background workflows.

Each data type has its own commands and performance characteristics.

# 🗁 Redis Memory-Based Storage

Redis keeps its active dataset in memory.

This enables fast access because Redis does not need to retrieve every requested value from disk.

Simplified representation:

```text
              Redis Server
                   |
                   v
             Main Memory
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Key A    Key B    Key C
          |        |        |
          v        v        v
        Value A  Value B  Value C
```

Memory usage depends on:

* Number of keys.
* Key length.
* Value size.
* Data structure type.
* Internal encoding.
* Metadata and allocator overhead.
* Replication and persistence configuration.

Redis is not limited to storing data smaller than available physical RAM in every configuration, but memory pressure and operating-system behavior become important when the dataset exceeds available memory.

For predictable performance, monitor memory consumption and configure an appropriate memory policy.

# 🗁 Redis Command Execution

Redis provides commands for creating, reading, updating, and deleting data.

These operations are often described as CRUD.

| Operation | Redis Example |
|---|---|
| Create | `SET user:1 "Alice"` |
| Read | `GET user:1` |
| Update | `SET user:1 "Bob"` |
| Delete | `DEL user:1` |

Redis also provides specialized commands for each data type.

For example:

```redis
HSET user:1 name "Alice"
HGET user:1 name
HSET user:1 name "Bob"
HDEL user:1 name
```

Redis does not use SQL. Applications interact with it through Redis commands.

# 🗁 Atomic Operations

An atomic operation executes as one indivisible operation from the perspective of other Redis commands.

For example:

```redis
INCR page:views
```

Redis increments the counter atomically.

If multiple clients execute this command concurrently, Redis processes each increment without requiring the application to perform a separate read and write.

Consider this unsafe application-level pattern:

```text
Client A reads counter = 10
Client B reads counter = 10
Client A writes counter = 11
Client B writes counter = 11
```

One increment is lost.

Using `INCR` avoids this particular read-modify-write race:

```redis
INCR page:views
```

Atomic individual commands are one of Redis's important strengths.

However, multiple separate commands are not automatically atomic as a group. Use transactions, Lua scripts, or other appropriate Redis mechanisms when a workflow requires coordinated execution.

# 🗁 Redis Protocol (RESP)

Redis clients communicate with the server using RESP, the Redis Serialization Protocol.

RESP defines how commands and responses are represented and transmitted.

For example:

```redis
PING
```

The server responds:

```text
PONG
```

A simplified RESP representation of the command:

```text
*1
$4
PING
```

The components represent:

* `*1`: An array containing one element.
* `$4`: A bulk string containing four bytes.
* `PING`: The command.

RESP supports different data types, including simple strings, errors, integers, bulk strings, arrays, maps, and other protocol structures depending on the RESP version.

Redis clients handle protocol serialization and parsing, so application developers generally interact with normal client methods rather than manually constructing RESP messages.

# 🗁 Redis Databases

Redis supports logical database indexes within a server.

The default logical database is database `0`.

Switch to another database:

```redis
SELECT 1
```

Check the current database using the client connection context.

Store a value:

```redis
SET app:name "Shop API"
```

Switch back:

```redis
SELECT 0
```

Inspect database key counts:

```redis
INFO keyspace
```

Example output:

```text
# Keyspace
db0:keys=10,expires=3,avg_ttl=120000
db1:keys=5,expires=1,avg_ttl=60000
```

Logical databases provide keyspace separation, not strong isolation.

They share server resources and are not independent security boundaries.

Redis Cluster supports only database `0`, so applications designed for cluster deployments should use key prefixes for logical separation instead of relying on `SELECT`.

# 🗁 Redis Expiration Basics

Redis supports expiration for individual keys.

Set a key with an expiration:

```redis
SET session:1001 "active" EX 3600
```

The key expires after 3,600 seconds.

Inspect its remaining lifetime:

```redis
TTL session:1001
```

A key can also be assigned an expiration after creation:

```redis
EXPIRE session:1001 3600
```

Expiration is commonly used for:

* Sessions.
* Temporary tokens.
* Cache entries.
* Verification codes.
* Temporary locks.
* Rate-limiting counters.

Redis expiration is covered in detail in the dedicated expiration and TTL section.

# 🗁 Redis Persistence Basics

Although Redis stores its active dataset in memory, it can preserve data across restarts through persistence.

Redis provides two main persistence mechanisms.

**RDB**

Creates snapshots of the dataset at configured intervals or through explicit commands.

**AOF**

Records write operations so the dataset can be reconstructed during startup.

A simplified comparison:

```text
RDB:
Memory -> Snapshot -> dump.rdb

AOF:
Commands -> Append Log -> appendonly.aof
```

Persistence is configurable, and different workloads require different durability and performance trade-offs.

# 🗁 Redis Memory Management

Redis uses memory to store its dataset and internal structures.

When memory usage grows, Redis may reach its configured memory limit.

Inspect memory information:

```redis
INFO memory
```

Useful fields include:

| Field | Description |
|---|---|
| `used_memory` | Memory allocated by Redis |
| `used_memory_human` | Human-readable memory usage |
| `used_memory_peak` | Peak memory usage |
| `maxmemory` | Configured memory limit |
| `mem_fragmentation_ratio` | Memory fragmentation indicator |

Check configured maximum memory:

```redis
CONFIG GET maxmemory
```

Set a maximum memory limit:

```redis
CONFIG SET maxmemory 512mb
```

This is a runtime configuration change. Its persistence across restarts depends on the configuration management approach.

When the configured limit is reached, behavior depends on the eviction policy.

Redis supports policies such as:

* `noeviction`
* `allkeys-lru`
* `allkeys-lfu`
* `volatile-lru`
* `volatile-lfu`
* `allkeys-random`
* `volatile-random`
* `volatile-ttl`

The correct policy depends on whether Redis is used primarily as a cache or as a store containing data that must not be evicted.

# 🗁 Redis Security Basics

Redis should be deployed with appropriate security controls.

Important practices include:

**Authentication**

Use Redis ACLs to control client authentication and permissions.

**Network isolation**

Restrict Redis access to trusted application networks.

**TLS**

Use TLS where encrypted network communication is required.

**Least privilege**

Give application accounts only the commands and key patterns they need.

**Protected configuration**

Avoid exposing Redis directly to untrusted networks.

**Command restrictions**

Use ACL rules to limit dangerous or unnecessary operations.

Redis security configuration is covered in more detail in the official security documentation.

# 🗁 Redis Common Terminology

| Term | Meaning |
|---|---|
| Key | Identifier used to access a value |
| Value | Data associated with a key |
| Data Structure | Specialized format used to organize values |
| Client | Application or tool connecting to Redis |
| Server | Redis process handling commands |
| TTL | Remaining lifetime of a key |
| Expiration | Automatic removal of a key after its lifetime |
| RDB | Snapshot-based persistence |
| AOF | Append-only persistence log |
| Primary | Redis node accepting writes in a replication topology |
| Replica | Node receiving replicated data |
| Sentinel | Redis monitoring and failover system |
| Cluster | Distributed Redis deployment |
| Hash Slot | Partition identifier used by Redis Cluster |
| RESP | Redis Serialization Protocol |
| Eviction | Removing keys to manage memory limits |
| Pipeline | Sending multiple commands without waiting for each individual response |

# 🗁 Practical Exercise

Use a running Redis server and `redis-cli`.

**Check the server connection**

```redis
PING
```

Expected response:

```text
PONG
```

**Check Redis server information**

```redis
INFO server
```

**Create some keys**

```redis
SET user:1001:name "Alice"

SET user:1001:email "alice@example.com"

SET app:environment "development"
```

**Retrieve values**

```redis
GET user:1001:name

GET user:1001:email

GET app:environment
```

**Check whether a key exists**

```redis
EXISTS user:1001:name
```

**Inspect the value type**

```redis
TYPE user:1001:name
```

**Inspect the number of keys**

```redis
DBSIZE
```

**Set an expiration**

```redis
SET temporary:code "123456" EX 120

TTL temporary:code
```

**Inspect memory information**

```redis
INFO memory
```

**Delete a key**

```redis
DEL user:1001:name
```

**Verify deletion**

```redis
EXISTS user:1001:name
```

Additional challenges:

* Create at least ten keys using consistent naming conventions.
* Experiment with different Redis data types.
* Switch between logical databases.
* Inspect server information.
* Configure a temporary expiration.
* Observe memory usage before and after inserting data.
* Experiment with an atomic counter using `INCR`.
* Explore Redis commands through `redis-cli --help`.

# 🗁 Knowledge Check

* What is Redis?
* Why is Redis described as an in-memory data structure store?
* What architecture does Redis use?
* What is the purpose of a Redis client?
* What is the RESP protocol?
* How does Redis represent data?
* What are the main Redis data types?
* What makes Redis commands atomic?
* Why is `INCR` safer than a separate read-and-write counter operation?
* What is the default Redis logical database?
* How do `SELECT` and key prefixes differ?
* What does TTL mean?
* What are RDB and AOF?
* What is Redis eviction?
* Why should Redis be protected through authentication and network isolation?

# 🗁 Key Takeaways

* Redis is an in-memory data structure store using a key-value model.
* Redis follows a client-server architecture.
* Applications communicate with Redis through RESP.
* Redis supports strings, lists, sets, sorted sets, hashes, bitmaps, HyperLogLogs, and streams.
* Individual Redis commands are generally atomic.
* Redis supports logical databases, with database `0` as the default.
* Key expiration supports temporary data management.
* RDB and AOF provide persistence options.
* Memory management and eviction policies influence application behavior.
* Authentication, ACLs, network isolation, and TLS help secure Redis deployments.

# 🗁 Further Reading

* [Redis Introduction](https://redis.io/docs/latest/get-started/)
* [Redis Architecture](https://redis.io/docs/latest/develop/get-started/)
* [Redis Data Types](https://redis.io/docs/latest/develop/data-types/)
* [Redis Commands Reference](https://redis.io/docs/latest/commands/)
* [Redis Protocol Specification](https://redis.io/docs/latest/develop/reference/protocol-spec/)
* [Redis Memory Optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
* [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
