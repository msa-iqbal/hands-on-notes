# Redis

Redis is an open-source, in-memory data store commonly used as a cache, message broker, session store, and real-time data platform.

Redis stores data primarily in memory, allowing applications to retrieve and update information with very low latency.

It supports multiple data structures, including:

* Strings.
* Hashes.
* Lists.
* Sets.
* Sorted Sets.
* Streams.
* Bitmaps.
* HyperLogLogs.
* Geospatial indexes.

Unlike a traditional relational database, Redis does not primarily organize data into tables and rows. Instead, it uses keys to identify values stored in different data structures.

Example:

```text
user:1          -> User Information
product:100     -> Product Information
session:abc123  -> Session Data
cart:1001       -> Shopping Cart
```

Redis is frequently used alongside databases such as PostgreSQL and MySQL.

# 🗁 Why Use Redis?

Redis is useful when an application needs fast access to frequently requested data or efficient coordination between application components.

Common benefits include:

* Very low-latency data access.
* Efficient in-memory operations.
* Multiple built-in data structures.
* Automatic key expiration.
* Atomic operations on individual commands.
* Pub/Sub messaging.
* Persistence options.
* Replication.
* High availability through Redis Sentinel or Redis Cluster.
* Support for distributed application architectures.

Common use cases include:

* Application caching.
* User sessions.
* Shopping carts.
* Rate limiting.
* Temporary verification codes.
* Real-time counters.
* Leaderboards.
* Distributed locks.
* Background job coordination.
* Real-time messaging.

# 🗁 How Redis Works

Redis uses a client-server architecture.

An application connects to a Redis server and sends commands. Redis executes those commands and returns responses.

```text
+----------------------+
|    Client Apps       |
|                      |
|  Node.js API         |
|  Python Service      |
|  Background Worker   |
+----------+-----------+
           |
           | Redis Protocol
           |
           v
+----------------------+
|     Redis Server     |
|                      |
|   Key-Value Store    |
|   Data Structures    |
|   Expiration         |
|   Persistence        |
+----------+-----------+
           |
           v
+----------------------+
|       Memory         |
+----------------------+
```

For example, a Node.js application can store a product:

```text
SET product:100 "Mechanical Keyboard"
```

It can retrieve the same value:

```text
GET product:100
```

Redis looks up the key and returns its associated value.

# 🗁 Redis Architecture

Redis uses an event-driven architecture and processes commands primarily through a single execution thread.

This design helps avoid many synchronization problems associated with multiple threads modifying the same data concurrently.

Redis can also use additional threads for tasks such as certain I/O operations, background work, and persistence.

Important architectural concepts include:

**In-Memory Storage**

Redis keeps its active dataset in memory, allowing fast access to data.

**Event Loop**

Redis uses an event loop to handle client connections and process commands.

**Command Execution**

Commands are generally executed sequentially, which makes individual command operations atomic from the perspective of other clients.

**Persistence**

Redis can save data to disk using mechanisms such as RDB snapshots and AOF logs.

**Replication**

Redis can replicate data from a primary instance to one or more replicas.

**High Availability**

Redis Sentinel and Redis Cluster provide different approaches to availability and scaling.

# 🗁 Installing Redis

Redis can run directly on a supported operating system or inside a container.

For local development, Docker provides a convenient way to run Redis.

**Run Redis Using Docker**

```bash
docker run -d \
  --name redis-server \
  -p 6379:6379 \
  redis:latest
```

This command:

* Downloads the Redis image if necessary.
* Creates a container named `redis-server`.
* Runs Redis in the background.
* Exposes port `6379` on the host.

**Check the Container**

```bash
docker ps
```

**Open the Redis CLI**

```bash
docker exec -it redis-server redis-cli
```

**Check the Redis Server**

```redis
PING
```

Expected response:

```text
PONG
```

For persistent local development, configure a Docker volume instead of relying on the container's writable filesystem.

# 🗁 Redis CLI

Redis CLI is the command-line interface used to interact with a Redis server.

The command is:

```bash
redis-cli
```

For a remote server:

```bash
redis-cli -h 127.0.0.1 -p 6379
```

For a password-protected server:

```bash
redis-cli -h 127.0.0.1 -p 6379 -a your-password
```

Avoid placing production passwords directly in shell command arguments because they may be exposed through shell history or process information.

Useful commands:

```redis
PING
INFO
DBSIZE
KEYS *
TYPE user:1
DEL user:1
FLUSHDB
```

Important:

* `INFO` displays server information and statistics.
* `DBSIZE` returns the number of keys in the selected database.
* `TYPE` identifies the data type associated with a key.
* `DEL` removes one or more keys.
* `FLUSHDB` removes all keys from the selected database.
* `FLUSHALL` removes keys from all Redis databases.

Avoid `KEYS *` on production instances with large datasets because it can block normal command processing while scanning the keyspace. Use `SCAN` for incremental key iteration.

# 🗁 Redis Key-Value Model

Redis organizes data using keys and values.

A key identifies a stored value.

Example:

```redis
SET username "iqbal"
GET username
```

Output:

```text
"iqbal"
```

You can also store numbers as strings:

```redis
SET visits 100
GET visits
```

Redis provides atomic numeric operations:

```redis
INCR visits
```

Output:

```text
(integer) 101
```

Other useful commands:

```redis
DECR visits
INCRBY visits 10
DECRBY visits 5
```

These commands are useful for counters and other simple numeric operations.

# 🗁 Redis Data Types

Redis supports several data structures. Each structure is designed for different access patterns.

# 🗁 Strings

Strings are the simplest Redis data type.

They can store:

* Text.
* Numbers.
* JSON strings.
* Serialized application data.
* Binary data.

**Store a Value**

```redis
SET user:1 "Muhammad"
```

**Retrieve a Value**

```redis
GET user:1
```

**Check Whether a Key Exists**

```redis
EXISTS user:1
```

**Delete a Key**

```redis
DEL user:1
```

**Store a Value Only If the Key Does Not Exist**

```redis
SET lock:order:100 processing NX
```

**Store a Value With an Expiration Time**

```redis
SET otp:123456 "verified" EX 60
```

Strings are commonly used for application caching and simple key-value storage.

# 🗁 Hashes

Hashes store multiple field-value pairs under a single Redis key.

They are useful for representing objects.

Example:

```redis
HSET user:1 name "Muhammad" email "user@example.com" role "admin"
```

Retrieve all fields:

```redis
HGETALL user:1
```

Retrieve one field:

```redis
HGET user:1 name
```

Update one field:

```redis
HSET user:1 role "developer"
```

Remove one field:

```redis
HDEL user:1 role
```

Check whether a field exists:

```redis
HEXISTS user:1 email
```

Hashes can be useful for storing structured records without serializing the entire object into one JSON string.

# 🗁 Lists

Lists are ordered collections of strings.

They support insertion and removal from both ends.

**Push Values to the Left**

```redis
LPUSH tasks "task-1" "task-2"
```

**Push Values to the Right**

```redis
RPUSH tasks "task-3"
```

**Retrieve All Values**

```redis
LRANGE tasks 0 -1
```

**Remove the First Value**

```redis
LPOP tasks
```

**Remove the Last Value**

```redis
RPOP tasks
```

Lists are useful for:

* Simple queues.
* Recent activity.
* Ordered collections.
* Task processing.

For more advanced messaging requirements, Redis Streams may be a better choice.

# 🗁 Sets

Sets are unordered collections of unique strings.

A set does not store duplicate members.

**Add Members**

```redis
SADD user:1:roles "admin" "editor" "developer"
```

**Retrieve Members**

```redis
SMEMBERS user:1:roles
```

**Check Membership**

```redis
SISMEMBER user:1:roles "admin"
```

**Remove a Member**

```redis
SREM user:1:roles "editor"
```

**Count Members**

```redis
SCARD user:1:roles
```

Sets are useful for:

* Unique tags.
* User interests.
* Membership tracking.
* Unique visitor identifiers.
* Relationship collections.

Redis also supports set operations:

```redis
SINTER users:active users:premium
SUNION users:active users:premium
SDIFF users:active users:premium
```

These commands calculate intersection, union, and difference.

# 🗁 Sorted Sets

Sorted Sets store unique members with an associated numeric score.

Members are automatically ordered by score.

Example:

```redis
ZADD leaderboard 100 "user:1"
ZADD leaderboard 250 "user:2"
ZADD leaderboard 180 "user:3"
```

Retrieve members by score order:

```redis
ZRANGE leaderboard 0 -1
```

Retrieve members in descending score order:

```redis
ZREVRANGE leaderboard 0 -1 WITHSCORES
```

Update a member's score:

```redis
ZINCRBY leaderboard 50 "user:1"
```

Remove a member:

```redis
ZREM leaderboard "user:3"
```

Sorted Sets are useful for:

* Leaderboards.
* Ranking systems.
* Priority queues.
* Time-based indexes.
* Scoring systems.

# 🗁 Streams

Redis Streams provide an append-only data structure for storing ordered event records.

They support message identifiers, consumer groups, and message acknowledgment workflows.

**Add an Event**

```redis
XADD orders * orderId 1001 status created
```

Redis generates a unique stream entry ID.

**Read Stream Entries**

```redis
XRANGE orders - +
```

**Read New Entries**

```redis
XREAD COUNT 10 STREAMS orders 0
```

**Create a Consumer Group**

```redis
XGROUP CREATE orders order-workers 0 MKSTREAM
```

**Read Messages Through a Consumer Group**

```redis
XREADGROUP GROUP order-workers worker-1 COUNT 10 STREAMS orders >
```

**Acknowledge a Processed Message**

```redis
XACK orders order-workers 1710000000000-0
```

The acknowledgment ID must be replaced with the actual message ID returned by Redis.

Streams are useful for:

* Event processing.
* Background workers.
* Message processing pipelines.
* Activity logs.
* Distributed task workflows.

Unlike Pub/Sub, Streams retain entries according to their configured retention and trimming policies.

# 🗁 Bitmaps

Redis Bitmaps provide bit-level operations using Redis string values.

They are useful when tracking many Boolean states efficiently.

Example:

```redis
SETBIT attendance:2026-11-22 1001 1
GETBIT attendance:2026-11-22 1001
```

Count the number of set bits:

```redis
BITCOUNT attendance:2026-11-22
```

Possible use cases include:

* Daily attendance tracking.
* Feature flags.
* User activity indicators.
* Compact Boolean datasets.

# 🗁 HyperLogLogs

HyperLogLog is a probabilistic data structure for estimating the number of unique elements.

It uses a small amount of memory compared with storing every unique value in a Set.

Example:

```redis
PFADD visitors user:1 user:2 user:3
PFCOUNT visitors
```

Merge multiple HyperLogLogs:

```redis
PFMERGE all-visitors visitors:day-1 visitors:day-2
```

HyperLogLog is useful for approximate unique counts, such as website visitors.

Its result is an estimate rather than an exact count.

# 🗁 Geospatial Data

Redis supports geospatial operations for storing and querying geographic coordinates.

Add locations:

```redis
GEOADD locations 90.4125 23.8103 dhaka
GEOADD locations 91.7832 22.3569 chittagong
```

Retrieve coordinates:

```redis
GEOPOS locations dhaka
```

Calculate distance:

```redis
GEODIST locations dhaka chittagong km
```

Search for nearby locations:

```redis
GEOSEARCH locations \
  FROMLONLAT 90.4125 23.8103 \
  BYRADIUS 20 km \
  WITHDIST
```

Geospatial features are useful for location-based applications and nearby-place searches.

# 🗁 Redis Expiration and TTL

Redis supports automatic expiration of keys.

This is particularly useful for temporary data such as sessions, OTPs, and cached API responses.

**Set a Key With Expiration**

```redis
SET session:abc123 "user:1" EX 1800
```

The key expires after 30 minutes.

**Set Expiration on an Existing Key**

```redis
EXPIRE session:abc123 1800
```

**Check Remaining TTL**

```redis
TTL session:abc123
```

**Check Expiration in Milliseconds**

```redis
PTTL session:abc123
```

**Remove Expiration**

```redis
PERSIST session:abc123
```

**Set Expiration at a Specific Unix Timestamp**

```redis
EXPIREAT session:abc123 1790000000
```

TTL behavior and expiration policies are covered in greater detail in the dedicated TTL document.

# 🗁 Redis Transactions

Redis transactions allow multiple commands to be queued and executed together using `MULTI` and `EXEC`.

**Example**

```redis
MULTI
SET user:1 "Muhammad"
INCR total-users
GET user:1
EXEC
```

Redis queues the commands after `MULTI` and executes them when `EXEC` is called.

Important characteristics:

* Commands are executed as a group without another client's commands interleaving between them.
* Redis does not provide traditional SQL-style rollback for runtime command errors.
* A command that fails during execution does not automatically undo other commands in the transaction.
* `DISCARD` cancels a transaction before execution.

**Cancel a Transaction**

```redis
MULTI
SET user:1 "Muhammad"
DISCARD
```

**Optimistic Locking With WATCH**

`WATCH` monitors keys for modifications by other clients.

```redis
WATCH account:1

MULTI
SET account:1 "updated"
EXEC
```

If a watched key changes before `EXEC`, Redis aborts the transaction.

Applications can retry the operation after handling the aborted transaction.

Transactions are useful when multiple Redis operations need coordinated execution.

They do not automatically provide atomicity across Redis and an external database.

# 🗁 Redis Pipelining

Pipelining allows an application to send multiple Redis commands without waiting for a response after each individual command.

This reduces network round trips.

Without pipelining:

```text
Client -> Command 1 -> Response 1
Client -> Command 2 -> Response 2
Client -> Command 3 -> Response 3
```

With pipelining:

```text
Client -> Command 1
       -> Command 2
       -> Command 3
              |
              v
         Redis Server
              |
              v
        Multiple Responses
```

Example using the Redis CLI:

```bash
redis-cli --pipe < commands.txt
```

Example using Node.js:

```typescript
const results = await redis
  .multi()
  .set("user:1", "Muhammad")
  .set("user:2", "Iqbal")
  .get("user:1")
  .exec();
```

In node-redis, `multi()` creates a transaction that is executed with `EXEC`. It also batches the commands, but it is not the same as a non-transactional pipeline.

When only network batching is required, use the client's supported pipeline or command batching mechanism.

# 🗁 Redis Pub/Sub

Redis Pub/Sub provides a messaging mechanism based on channels.

Publishers send messages to channels, and subscribers receive messages from the channels they subscribe to.

**Publisher**

```redis
PUBLISH notifications "New order received"
```

**Subscriber**

```redis
SUBSCRIBE notifications
```

A subscriber receives messages published after its subscription is active.

Architecture:

```text
       Publisher
           |
           v
      Redis Channel
           |
      +----+----+
      |         |
      v         v
 Subscriber 1  Subscriber 2
```

Common use cases:

* Real-time notifications.
* Live dashboard updates.
* Application events.
* Lightweight messaging between services.

Important limitation:

Redis Pub/Sub does not retain messages for disconnected subscribers. It provides at-most-once delivery, so messages are lost if a subscriber is unavailable when they are published.

Use Redis Streams or another durable messaging system when message retention and acknowledgment are required.

# 🗁 Redis Persistence

Redis is primarily an in-memory data store, but it supports persistence mechanisms to save data to disk.

Persistence helps recover data after a server restart.

The main persistence options are RDB and AOF.

# 🗁 RDB Snapshots

RDB persistence creates point-in-time snapshots of the Redis dataset.

Redis saves a snapshot of its data to an RDB file.

Typical file name:

```text
dump.rdb
```

Example configuration:

```redis
save 900 1
save 300 10
save 60 10000
```

These rules request snapshots when the configured number of key changes occurs within the specified time interval.

**Advantages**

* Compact snapshot files.
* Fast dataset loading in many situations.
* Useful for backups.
* Suitable for point-in-time recovery.

**Disadvantages**

* Changes since the latest snapshot may be lost after a failure.
* Snapshot creation can require additional system resources.
* It does not record every individual write.

# 🗁 AOF Persistence

AOF stands for Append Only File.

AOF records write operations so Redis can reconstruct the dataset during recovery.

Typical file name:

```text
appendonly.aof
```

Configure the persistence policy:

```redis
appendonly yes
appendfsync everysec
```

Common `appendfsync` settings:

| Setting | Behavior |
| --- | --- |
| always | Synchronizes after every write operation |
| everysec | Synchronizes approximately once per second |
| no | Lets the operating system decide when to synchronize |

**Advantages**

* Provides a more detailed write history.
* Can reduce data loss compared with periodic snapshots.
* Supports configurable durability behavior.

**Disadvantages**

* AOF files may become larger.
* Recovery can take longer.
* Background rewriting may consume resources.

# 🗁 RDB vs AOF

| Feature | RDB | AOF |
| --- | --- | --- |
| Storage Method | Snapshots | Write operation log |
| File Size | Often smaller | Often larger |
| Recovery | Loads snapshot | Replays recorded operations |
| Data Loss Window | Depends on snapshot interval | Depends on fsync policy |
| Main Purpose | Backups and snapshots | More detailed recovery |

Redis can use both persistence mechanisms together.

The appropriate configuration depends on durability, performance, and recovery requirements.

# 🗁 Redis Replication

Redis replication allows one Redis instance to replicate its dataset to other Redis instances.

The primary instance receives writes, while replicas maintain copies of its data.

```text
              Application
                   |
                   v
             Primary Redis
                   |
          +--------+--------+
          |                 |
          v                 v
      Replica 1         Replica 2
```

Common benefits:

* Read scaling.
* Data redundancy.
* Improved availability options.
* Separation of read and write workloads.

Redis replication is generally asynchronous.

This means a replica may temporarily lag behind the primary, and recently acknowledged writes may not yet have reached every replica.

Do not assume that reading from a replica always returns the latest write.

# 🗁 Redis Sentinel

Redis Sentinel provides high availability for Redis deployments using primary-replica replication.

It monitors Redis instances and can initiate automatic failover when the primary becomes unavailable.

Its responsibilities include:

* Monitoring Redis instances.
* Detecting failures.
* Coordinating failover.
* Promoting a replica to primary.
* Providing configuration discovery for clients.

Conceptual architecture:

```text
              Sentinel Group
             /       |       \
            /        |        \
           v         v         v
       Sentinel  Sentinel  Sentinel
           |
           v
       Redis Primary
           |
       +---+---+
       |       |
       v       v
    Replica  Replica
```

Sentinel improves availability but does not shard the dataset across multiple Redis nodes.

# 🗁 Redis Cluster

Redis Cluster distributes data across multiple Redis nodes.

It uses hash slots to determine which node stores a particular key.

Redis Cluster has 16,384 hash slots.

Each key is mapped to a slot, and the slot is assigned to a cluster node.

Conceptual architecture:

```text
             Redis Cluster
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
     Node A      Node B      Node C
   Slots 0-5K  Slots 5K-10K Slots 10K-16K
```

The ranges shown are illustrative.

Redis Cluster provides:

* Data sharding.
* Horizontal scaling.
* Replica support.
* Automatic failover capabilities.
* Distribution of storage and workload.

A key hash tag can force related keys into the same hash slot.

Example:

```text
user:{100}:profile
user:{100}:settings
user:{100}:sessions
```

The text inside `{}` determines the hash input, allowing these keys to be placed in the same slot.

This is useful when related keys must participate in operations that require a shared hash slot.

# 🗁 Redis vs Traditional Databases

Redis and relational databases solve different problems.

| Feature | Redis | PostgreSQL |
| --- | --- | --- |
| Primary Model | Key-value and data structures | Relational |
| Storage | Primarily in-memory | Persistent storage |
| Query Language | Redis commands | SQL |
| Relationships | Application-managed | Relational constraints and joins |
| Transactions | Redis transactions | ACID transactions |
| Typical Role | Cache and real-time data | Primary application database |
| Data Access | Very low latency | Depends on query and workload |

Redis can persist data, and PostgreSQL can cache data in memory. The distinction is their primary architecture and intended workload.

A common architecture uses PostgreSQL as the source of truth and Redis as a fast access layer.

# 🗁 Using Redis With Node.js

Node.js applications can connect to Redis using the official `redis` npm package, commonly called node-redis.

**Install the Package**

```bash
npm install redis
```

**Create a Redis Connection**

```typescript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis Client Error:", error);
});

await redis.connect();

console.log("Redis connected");
```

For a TypeScript application, place connection initialization in a dedicated infrastructure module and manage its lifecycle through the application startup and shutdown process.

**Store a Value**

```typescript
await redis.set("username", "Muhammad");
```

**Retrieve a Value**

```typescript
const username = await redis.get("username");

console.log(username);
```

**Store a Value With TTL**

```typescript
await redis.set(
  "session:abc123",
  "user:1",
  {
    EX: 1800,
  }
);
```

**Store JSON Data**

```typescript
const user = {
  id: 1,
  name: "Muhammad",
  role: "developer",
};

await redis.set(
  "user:1",
  JSON.stringify(user),
  {
    EX: 300,
  }
);
```

**Retrieve JSON Data**

```typescript
const cachedUser = await redis.get("user:1");

const user = cachedUser
  ? JSON.parse(cachedUser)
  : null;
```

In production applications, validate or safely deserialize cached values when cache contents can be modified by other services or deployments.

**Increment a Counter**

```typescript
const visits = await redis.incr("page:visits");

console.log(visits);
```

**Delete a Key**

```typescript
await redis.del("user:1");
```

**Check TTL**

```typescript
const ttl = await redis.ttl("session:abc123");

console.log(ttl);
```

# 🗁 Redis Configuration With Environment Variables

Connection information should be configurable rather than hardcoded throughout the application.

Example `.env`:

```env
REDIS_URL=redis://localhost:6379
```

Connection module:

```typescript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

export async function connectRedis() {
  if (!redis.isOpen) {
    await redis.connect();
  }
}

export async function disconnectRedis() {
  if (redis.isOpen) {
    await redis.quit();
  }
}

export { redis };
```

Use a suitable environment configuration library and validate required variables during application startup.

In production, use appropriate authentication, network restrictions, TLS where required, and secret management.

# 🗁 Building a Redis Cache Service

A dedicated cache service prevents Redis operations from being scattered across business logic.

Example:

```typescript
import { redis } from "./redis";

export class CacheService {
  async get<T>(key: string): Promise<T | null> {
    const value = await redis.get(key);

    if (value === null) {
      return null;
    }

    return JSON.parse(value) as T;
  }

  async set<T>(
    key: string,
    value: T,
    ttl = 300
  ): Promise<void> {
    await redis.set(
      key,
      JSON.stringify(value),
      {
        EX: ttl,
      }
    );
  }

  async delete(key: string): Promise<void> {
    await redis.del(key);
  }

  async exists(key: string): Promise<boolean> {
    return (await redis.exists(key)) > 0;
  }

  async getTTL(key: string): Promise<number> {
    return redis.ttl(key);
  }
}
```

Usage:

```typescript
const cache = new CacheService();

await cache.set(
  "product:100",
  {
    id: 100,
    name: "Mechanical Keyboard",
    price: 75,
  },
  300
);

const product = await cache.get("product:100");
```

This example provides a basic abstraction. A production service should also consider serialization errors, type validation, cache failures, namespacing, and observability.

# 🗁 Redis in Express.js

Redis can be integrated into Express.js to cache API responses.

Example:

```typescript
import express from "express";
import { redis } from "./redis";
import { database } from "./database";

const app = express();

app.get("/products/:id", async (req, res, next) => {
  try {
    const id = Number(req.params.id);

    if (!Number.isInteger(id) || id <= 0) {
      return res.status(400).json({
        message: "Invalid product ID",
      });
    }

    const key = `product:${id}`;

    const cached = await redis.get(key);

    if (cached !== null) {
      return res.json(JSON.parse(cached));
    }

    const product = await database.product.findUnique({
      where: { id },
    });

    if (!product) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    await redis.set(
      key,
      JSON.stringify(product),
      {
        EX: 300,
      }
    );

    return res.json(product);
  } catch (error) {
    next(error);
  }
});
```

This endpoint uses Cache-Aside.

For production use, consider extracting the cache logic into middleware or a service, depending on the application architecture.

# 🗁 Redis in NestJS

NestJS applications can integrate Redis through a dedicated provider or a cache abstraction.

A direct Redis provider can be useful when the application needs Redis-specific features such as hashes, streams, Pub/Sub, or distributed coordination.

Example provider:

```typescript
import {
  Injectable,
  OnModuleDestroy,
  OnModuleInit,
} from "@nestjs/common";

import { createClient, RedisClientType } from "redis";

@Injectable()
export class RedisService
  implements OnModuleInit, OnModuleDestroy
{
  private client: RedisClientType;

  constructor() {
    this.client = createClient({
      url: process.env.REDIS_URL,
    });

    this.client.on("error", (error) => {
      console.error("Redis error:", error);
    });
  }

  async onModuleInit() {
    await this.client.connect();
  }

  async onModuleDestroy() {
    if (this.client.isOpen) {
      await this.client.quit();
    }
  }

  async get(key: string) {
    return this.client.get(key);
  }

  async set(
    key: string,
    value: string,
    ttl = 300
  ) {
    return this.client.set(key, value, {
      EX: ttl,
    });
  }

  async delete(key: string) {
    return this.client.del(key);
  }
}
```

Register the service through a NestJS module and inject it into other providers.

For larger applications, use configuration validation and a centralized connection lifecycle.

# 🗁 Redis Security

Redis must be protected from unauthorized access.

Important security practices include:

* Do not expose Redis directly to the public internet.
* Use private networking.
* Enable authentication where appropriate.
* Configure Redis ACLs with least-privilege permissions.
* Use TLS for encrypted connections when needed.
* Restrict dangerous administrative commands.
* Protect configuration and credentials.
* Keep Redis updated.
* Monitor connection attempts and unusual command activity.
* Avoid storing sensitive information without appropriate protection.

Redis ACLs allow administrators to control which users can execute which commands and access which key patterns.

Example ACL command:

```redis
ACL SETUSER app-user on >strong-password ~app:* +get +set +del +expire
```

This creates a restricted user with access to keys matching `app:*` and a limited command set.

Production ACL configuration should be managed securely and tested carefully.

# 🗁 Redis Performance Best Practices

* Keep frequently accessed values reasonably small.
* Use suitable data structures.
* Avoid unnecessarily large responses.
* Use pipelining for batches of independent commands.
* Avoid expensive operations on large collections.
* Use `SCAN` instead of `KEYS` for incremental key iteration.
* Configure appropriate memory limits.
* Choose an eviction policy based on the workload.
* Set expiration on temporary data.
* Monitor slow commands and latency.
* Reuse connections rather than opening one per request.
* Avoid excessive serialization and deserialization.
* Use connection pooling or client-managed connection reuse where appropriate.
* Consider Redis Cluster when horizontal data distribution is required.

# 🗁 Common Redis Mistakes

**Using Redis as the Only Database Without a Durability Plan**

Redis supports persistence, but its configuration must match the application's durability requirements.

**Not Setting TTL for Temporary Data**

Temporary keys can consume memory indefinitely if expiration is not configured.

**Using KEYS on Large Production Datasets**

`KEYS` can block the server while scanning the keyspace. Prefer `SCAN`.

**Storing Everything as JSON Strings**

JSON strings are convenient, but Redis hashes and other structures may better fit certain workloads.

**Opening a New Connection for Every Request**

Repeated connections create unnecessary overhead. Reuse a managed client connection.

**Ignoring Memory Usage**

Redis stores its active dataset in memory. Uncontrolled growth can cause eviction or out-of-memory problems.

**Using Pub/Sub for Durable Messaging**

Pub/Sub does not retain messages for disconnected subscribers. Use Streams or another durable messaging system when needed.

**Assuming Replicas Always Have the Latest Data**

Replication is generally asynchronous. Replica reads can return stale values.

**Ignoring Cache Invalidation**

Updating a database without managing related cache entries can return outdated information.

# 🗁 Practical Exercises

* Install Redis using Docker.
* Connect to Redis using `redis-cli`.
* Practice all basic string commands.
* Store user objects using Redis hashes.
* Implement a simple task queue using lists.
* Create a unique visitor collection using sets.
* Build a leaderboard using sorted sets.
* Store and retrieve events using Redis Streams.
* Implement a session store with TTL.
* Build a page-view counter using `INCR`.
* Create a simple Express.js API with Redis caching.
* Build a reusable Redis service in NestJS.
* Implement a cache invalidation mechanism.
* Configure Redis persistence.
* Explore Redis replication and Sentinel.
* Set up a local Redis Cluster environment.
* Monitor Redis memory and performance.
* Test application behavior when Redis becomes unavailable.

# 🗁 Key Takeaways

* Redis is an in-memory data store with multiple data structures.
* It is commonly used for caching, sessions, messaging, counters, and real-time workloads.
* Redis organizes data using keys and values.
* Strings, hashes, lists, sets, sorted sets, and streams support different access patterns.
* TTL provides automatic expiration.
* Redis transactions group commands, while pipelining reduces network round trips.
* Pub/Sub provides transient messaging; Streams support retained event processing.
* RDB and AOF provide persistence options.
* Replication, Sentinel, and Cluster support different scaling and availability requirements.
* Node.js applications can integrate Redis using the official `redis` package.
* Redis should be secured, monitored, and configured according to workload requirements.

# 🗁 Further Reading

* [Redis Official Documentation](https://redis.io/docs/)
* [Redis Commands Reference](https://redis.io/docs/latest/commands/)
* [Redis Data Types](https://redis.io/docs/latest/develop/data-types/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
* [Redis Node.js Guide](https://redis.io/docs/latest/develop/clients/nodejs/)
* [node-redis GitHub Repository](https://github.com/redis/node-redis)
* [Redis University](https://university.redis.io/)
