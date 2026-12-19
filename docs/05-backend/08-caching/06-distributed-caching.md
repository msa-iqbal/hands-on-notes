# Distributed Caching

Distributed caching is a caching architecture in which cached data is stored in a cache system that can be accessed by multiple application instances, servers, or services over a network.

Instead of maintaining all cached data inside an individual application's memory, applications use a shared or distributed cache infrastructure.

For example, consider an application running on three server instances:

```text
                 Load Balancer
                       |
          +------------+------------+
          |            |            |
          v            v            v
       App A         App B         App C
          |            |            |
          +------------+------------+
                       |
                       v
                 Redis Cluster
                       |
                       v
                    Database
```

All application instances can access the same distributed cache.

If App A caches a user's profile, App B and App C can access that cached entry without querying the database again.

A distributed cache is especially useful for horizontally scaled applications, microservices, and systems that require shared cached state.

# 🗁 Local Cache vs Distributed Cache

Applications commonly use two types of caching architectures.

**Local Cache**

A local cache stores data inside the memory of an individual application process.

Examples include:

* JavaScript `Map`.
* Node.js in-memory objects.
* LRU cache libraries.
* Process-level memoization.

Example:

```typescript
const cache = new Map<string, unknown>();

cache.set("user:101", {
  id: 101,
  name: "Alice",
});

const user = cache.get("user:101");
```

Each application instance maintains its own cache.

```text
App A                  App B
  |                      |
  v                      v
Local Cache            Local Cache
  |                      |
  v                      v
Independent Data       Independent Data
```

Advantages:

* Extremely low access latency.
* No network communication.
* Simple implementation.
* No external cache infrastructure required.

Disadvantages:

* Cache data is not shared between instances.
* Each process consumes its own memory.
* Cache entries can become inconsistent.
* Cache contents disappear when the process restarts.
* Cache invalidation must account for every instance.

**Distributed Cache**

A distributed cache stores data in an external cache system accessible over a network.

Examples include:

* Redis.
* Valkey.
* Memcached.

Example:

```typescript
await redis.set(
  "user:101",
  JSON.stringify({
    id: 101,
    name: "Alice",
  }),
);

const cachedUser = await redis.get("user:101");
```

Multiple application instances can access the same cached data.

Advantages:

* Shared cache across application instances.
* Centralized cache management.
* Supports horizontal application scaling.
* Can provide persistence and replication features, depending on the system.
* Reduces repeated database queries across instances.

Disadvantages:

* Requires network communication.
* Introduces additional infrastructure.
* Cache availability becomes an architectural concern.
* Network latency can affect request performance.
* Distributed consistency and invalidation require careful design.

# 🗁 Local vs Distributed Cache Comparison

| Feature | Local Cache | Distributed Cache |
| --- | --- | --- |
| Storage | Application memory | External cache infrastructure |
| Access | In-process | Network-based |
| Latency | Very low | Higher than local memory |
| Data sharing | Per process | Shared across clients |
| Application scaling | Independent caches | Shared cache infrastructure |
| Memory usage | Per application instance | Centralized or distributed cache nodes |
| Failure impact | Usually limited to one process | May affect multiple application instances |
| Invalidation | Per process | Shared or coordinated |
| Examples | Map, LRU Cache | Redis, Valkey, Memcached |

# 🗁 Why Distributed Caching Matters

Distributed caching becomes valuable when applications run across multiple processes or servers.

Consider an application that runs on five instances:

```text
                 Load Balancer
                       |
       +-------+-------+-------+-------+
       |       |       |       |       |
       v       v       v       v       v
     App A   App B   App C   App D   App E
       |       |       |       |       |
       v       v       v       v       v
   Independent Local Caches
```

If each application instance uses its own local cache, the same database record may be loaded and cached five separate times.

This can cause:

* Duplicate cache entries.
* Increased memory consumption.
* Inconsistent cached values.
* Repeated database queries.
* Difficult cache invalidation.

With a shared distributed cache:

```text
                 Load Balancer
                       |
       +-------+-------+-------+-------+
       |       |       |       |       |
       v       v       v       v       v
     App A   App B   App C   App D   App E
       |       |       |       |       |
       +-------+-------+-------+-------+
                       |
                       v
                Distributed Cache
                       |
                       v
                    Database
```

All instances can reuse the same cached data.

# 🗁 Distributed Cache Architecture

A distributed caching system can use different architectures depending on its storage and scaling requirements.

Common architectural approaches include:

* Centralized cache.
* Replicated cache.
* Sharded cache.
* Clustered cache.
* Multi-level cache.

# 🗁 Centralized Cache

A centralized cache uses one shared cache service for multiple application instances.

```text
        App A      App B      App C
           \         |         /
            \        |        /
             v       v       v
                Redis
                  |
                  v
               Database
```

All application instances connect to the same cache service.

Advantages:

* Simple architecture.
* Shared cache entries.
* Centralized invalidation.
* Easy integration with multiple application instances.

Disadvantages:

* The cache service can become a bottleneck.
* A single cache node can become a single point of failure.
* Capacity is limited by the node's resources.
* Network latency affects every application instance.

A centralized Redis instance is often a reasonable starting point for small and medium-sized applications.

# 🗁 Replicated Cache

Replication maintains copies of cache data on multiple nodes.

```text
              Primary Cache
                    |
             Replication
              /         \
             v           v
         Replica A    Replica B
```

Depending on the caching technology and configuration, replicas can provide:

* Read scalability.
* High availability.
* Redundancy.
* Faster recovery after node failures.

Replication does not necessarily mean that every replica is immediately consistent.

Asynchronous replication can introduce replication lag.

For example:

```text
Primary:
user:101 -> New Data

Replica:
user:101 -> Old Data
```

If a read is served by the replica before replication completes, the application may receive stale data.

# 🗁 Sharded Cache

Sharding divides cached data across multiple cache nodes.

Each node stores only a portion of the overall keyspace.

```text
                Application
                     |
                     v
              Cache Router
               /    |    \
              v     v     v
           Node A Node B Node C
```

For example:

```text
Node A:
user:101
user:104
user:107

Node B:
user:102
user:105
user:108

Node C:
user:103
user:106
user:109
```

The application or cache system determines which node owns a particular key.

Advantages:

* Distributes storage across multiple nodes.
* Increases total available cache capacity.
* Can distribute request load.
* Supports horizontal scaling.

Disadvantages:

* Requires key distribution and routing.
* Node changes may require data redistribution.
* Cross-node operations become more complicated.
* Node failures can affect the keys assigned to that node.

# 🗁 Clustered Cache

A cache cluster consists of multiple nodes working together as one logical caching system.

A cluster may combine sharding and replication.

For example, Redis Cluster distributes keyspaces across hash slots and assigns slots to primary nodes. Replicas can provide redundancy for primary nodes.

```text
                 Application
                      |
                      v
                 Redis Cluster
                /      |      \
               v       v       v
          Primary A Primary B Primary C
              |         |         |
              v         v         v
          Replica A Replica B Replica C
```

The exact topology and number of replicas depend on deployment configuration.

Clustering can improve:

* Storage capacity.
* Throughput.
* Fault tolerance.
* Horizontal scalability.

However, clustering also introduces operational complexity.

# 🗁 Redis as a Distributed Cache

Redis is commonly used as a distributed cache because it provides:

* In-memory data storage.
* Key-value operations.
* Multiple data structures.
* Expiration and eviction.
* Replication.
* Redis Sentinel.
* Redis Cluster.
* Pub/Sub.
* Redis Streams.
* Atomic commands and transactions.

A typical architecture looks like:

```text
              Node.js Application
                       |
                       v
                  Redis Client
                       |
                       v
                 Redis Server
                       |
                       v
                    Database
```

For distributed applications, multiple Node.js instances can connect to the same Redis infrastructure.

# 🗁 Connecting Multiple Node.js Instances to Redis

Install the Redis client:

```bash
npm install redis
```

Create a shared Redis connection module:

```typescript
// redis.ts

import { createClient } from "redis";

export const redis = createClient({
  url: process.env.REDIS_URL ?? "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis connection error:", error);
});

export async function connectRedis(): Promise<void> {
  if (!redis.isOpen) {
    await redis.connect();
  }
}
```

Each application instance can initialize its own Redis connection:

```typescript
// server.ts

import { connectRedis } from "./redis";

async function bootstrap() {
  await connectRedis();

  console.log("Application connected to Redis");

  // Start the HTTP server here.
}

bootstrap().catch(console.error);
```

The instances share the same Redis data, even though each process maintains its own network connection.

```text
App Instance A ----+
                   |
App Instance B ----+----> Redis
                   |
App Instance C ----+
```

# 🗁 Implementing Cache-Aside with a Distributed Cache

Cache-Aside is a common strategy for distributed caching.

The application checks Redis first. If the data is missing, it loads the data from the database and stores it in Redis.

Example:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

async function getUser(id: number): Promise<User | null> {
  const cacheKey = `user:${id}`;

  const cachedUser = await redis.get(cacheKey);

  if (cachedUser) {
    return JSON.parse(cachedUser) as User;
  }

  const user = await database.users.findUnique({
    where: { id },
  });

  if (!user) {
    return null;
  }

  await redis.set(
    cacheKey,
    JSON.stringify(user),
    {
      EX: 300,
    },
  );

  return user;
}
```

Every application instance can use the same function.

```text
App A ----+
          |
App B ----+----> Redis ----> Database
          |
App C ----+
```

If App A populates `user:101`, App B can reuse the same cached entry.

# 🗁 Multi-Level Caching

Multi-level caching combines multiple cache layers.

A common architecture is:

```text
             Application
                  |
                  v
             L1: Local Cache
                  |
             Cache Miss
                  |
                  v
          L2: Distributed Cache
                  |
             Cache Miss
                  |
                  v
               Database
```

**L1 Cache**

The first-level cache is usually local to the application process.

Examples:

* In-memory `Map`.
* LRU cache.
* Process-level memoization.

**L2 Cache**

The second-level cache is shared across application instances.

Examples:

* Redis.
* Valkey.
* Memcached.

**Database**

The authoritative data source used when all cache layers miss.

The read sequence is:

```text
1. Check local cache.
2. If missing, check distributed cache.
3. If missing, query database.
4. Store result in distributed cache.
5. Store result in local cache.
6. Return result.
```

Multi-level caching can reduce network requests to Redis, but it introduces additional consistency challenges.

# 🗁 Implementing Multi-Level Caching in Node.js

Install an LRU cache library:

```bash
npm install lru-cache redis
```

Create a local cache:

```typescript
import { LRUCache } from "lru-cache";

interface User {
  id: number;
  name: string;
  email: string;
}

const localCache = new LRUCache<string, User>({
  max: 1000,
  ttl: 30_000,
});
```

Implement a multi-level read:

```typescript
async function getUser(id: number): Promise<User | null> {
  const cacheKey = `user:${id}`;

  // L1: Local cache
  const localUser = localCache.get(cacheKey);

  if (localUser) {
    return localUser;
  }

  // L2: Distributed cache
  const distributedUser = await redis.get(cacheKey);

  if (distributedUser) {
    const user = JSON.parse(distributedUser) as User;

    localCache.set(cacheKey, user);

    return user;
  }

  // Database
  const user = await database.users.findUnique({
    where: { id },
  });

  if (!user) {
    return null;
  }

  // Populate L2
  await redis.set(
    cacheKey,
    JSON.stringify(user),
    {
      EX: 300,
    },
  );

  // Populate L1
  localCache.set(cacheKey, user);

  return user;
}
```

The local cache uses a shorter TTL than the distributed cache.

This limits how long an application instance can reuse its own copy without checking the shared cache.

# 🗁 Multi-Level Cache Invalidation

Multi-level caching introduces a significant problem: invalidating one layer does not automatically invalidate the others.

Consider:

```text
App A:
L1 -> Old User Data

App B:
L1 -> Old User Data

Redis:
L2 -> Old User Data

Database:
    -> New User Data
```

If App A updates the database and deletes the Redis key, App B may still return its local cached value.

Therefore, a multi-level caching system needs an invalidation mechanism for local caches.

Possible approaches include:

**Short Local TTL**

Use a short expiration time for L1 entries.

```typescript
const localCache = new LRUCache<string, User>({
  max: 1000,
  ttl: 10_000,
});
```

This limits the stale-data window but does not provide immediate invalidation.

**Broadcast Invalidation Events**

Publish invalidation messages so that all application instances can remove affected local entries.

```text
App A
  |
  v
Update Database
  |
  v
Delete Redis Entry
  |
  v
Publish Invalidation Event
  |
  +------------+------------+
  |            |            |
  v            v            v
 App A        App B        App C
  |            |            |
  v            v            v
Clear L1      Clear L1     Clear L1
```

Redis Pub/Sub can broadcast these messages, but disconnected subscribers miss them.

For stronger delivery guarantees, use a durable messaging system or design local-cache TTL and version checks as additional safeguards.

**Version-Based Validation**

Store a version with cached data and verify that the local entry still matches the current version.

This reduces reliance on individual key deletion but requires a reliable way to obtain the current version.

# 🗁 Redis Pub/Sub for Local Cache Invalidation

Each application instance can subscribe to a shared invalidation channel.

Create a dedicated subscriber connection:

```typescript
import { createClient } from "redis";

const subscriber = createClient({
  url: process.env.REDIS_URL ?? "redis://localhost:6379",
});

subscriber.on("error", (error) => {
  console.error("Subscriber error:", error);
});

await subscriber.connect();
```

Subscribe to invalidation events:

```typescript
await subscriber.subscribe(
  "cache:invalidate",
  (message) => {
    const event = JSON.parse(message) as {
      key: string;
    };

    localCache.delete(event.key);
  },
);
```

When data changes, publish an invalidation message:

```typescript
await redis.publish(
  "cache:invalidate",
  JSON.stringify({
    key: "user:101",
  }),
);
```

Every connected subscriber receives the message.

Important: Redis Pub/Sub does not persist messages. A disconnected instance can miss invalidation events.

For production systems that cannot tolerate missed invalidations, use durable events, reconciliation, or another mechanism that ensures stale local entries cannot remain indefinitely.

# 🗁 Distributed Cache Consistency

Consistency describes how cached data reflects changes made to the authoritative data source.

Distributed caching introduces consistency challenges because multiple clients can read and write cached data concurrently.

Common consistency models include:

**Strong Consistency**

Readers observe the latest committed value according to the system's defined consistency guarantees.

Achieving strong consistency across multiple systems can be expensive and difficult.

**Eventual Consistency**

Cached data may temporarily differ from the source of truth but is expected to converge after updates propagate.

Example:

```text
Database:
New Data

Redis:
Old Data

After Invalidation:
Redis:
New Data on Next Read
```

Eventual consistency is common in distributed caching systems.

**Read-Your-Writes Consistency**

A client should observe its own successful writes in subsequent reads.

For example, after updating a profile, the same client should not immediately receive the old profile from a stale local cache.

Possible implementations include:

* Bypassing local cache after writes.
* Updating the local cache directly.
* Using versioned cache entries.
* Routing reads through an authoritative data source for a limited period.

# 🗁 Cache Stampede in Distributed Systems

A cache stampede occurs when many requests simultaneously encounter an expired or missing cache entry and query the database.

Example:

```text
                Cache Expired
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        App A       App B       App C
          |           |           |
          v           v           v
      Database    Database    Database
```

Instead of one database query, many requests execute the same query simultaneously.

This can overload the database.

Common mitigation techniques include:

* Distributed locks.
* Request coalescing.
* Cache warming.
* TTL jitter.
* Stale-while-revalidate.
* Background refresh.

# 🗁 Distributed Locks for Cache Population

A distributed lock coordinates cache population across multiple application instances.

The objective is to ensure that only one instance performs an expensive database query for a particular cache key at a time.

A simple Redis lock can use `SET` with `NX` and an expiration:

```typescript
const lockKey = "lock:user:101";

const lockToken = crypto.randomUUID();

const acquired = await redis.set(
  lockKey,
  lockToken,
  {
    NX: true,
    PX: 10_000,
  },
);

if (acquired === "OK") {
  try {
    // Load data from the database.
  } finally {
    // Release the lock safely.
  }
}
```

The lock should be released only if the stored token still matches the lock owner's token.

Use a Lua script for safe release:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end

return 0
```

Execute the script from Node.js:

```typescript
const releaseLockScript = `
  if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
  end

  return 0
`;

await redis.eval(releaseLockScript, {
  keys: [lockKey],
  arguments: [lockToken],
});
```

The lock expiration must be selected carefully.

If the database operation takes longer than the lock lifetime, another instance may acquire the lock while the first operation is still running.

For critical distributed coordination, consider lease renewal, fencing tokens, and the failure characteristics of the chosen lock design.

# 🗁 Distributed Cache Failure Handling

A distributed cache is an external dependency.

It can become unavailable because of:

* Network interruptions.
* Redis process failures.
* Node restarts.
* Memory exhaustion.
* Connection exhaustion.
* Failover events.
* Configuration errors.

Applications should define how they behave when the cache is unavailable.

A common approach is graceful degradation.

```typescript
async function getCachedUser(
  id: number,
): Promise<User | null> {
  const cacheKey = `user:${id}`;

  try {
    const cachedUser = await redis.get(cacheKey);

    if (cachedUser) {
      return JSON.parse(cachedUser) as User;
    }
  } catch (error) {
    logger.error(
      "Redis read failed",
      error,
    );
  }

  return database.users.findUnique({
    where: { id },
  });
}
```

This implementation falls back to the database when Redis reads fail.

However, the fallback can increase database load during a Redis outage.

Production systems should consider:

* Connection and command timeouts.
* Circuit breakers.
* Database load protection.
* Request rate limiting.
* Controlled fallback behavior.
* Cache recovery and warming.
* Health checks and alerting.

# 🗁 Cache Availability and High Availability

High availability means that a cache service can continue operating despite certain failures.

Redis provides different deployment options.

**Redis Replication**

A primary Redis node replicates data to one or more replicas.

```text
Primary
   |
   +---- Replica A
   |
   +---- Replica B
```

Replication provides additional copies of the data.

**Redis Sentinel**

Redis Sentinel monitors Redis deployments and supports automatic failover when the primary becomes unavailable.

It provides:

* Monitoring.
* Notifications.
* Automatic failover.
* Configuration discovery for clients that support Sentinel.

Sentinel does not shard the keyspace.

**Redis Cluster**

Redis Cluster distributes data across multiple primary nodes using hash slots.

It supports:

* Data sharding.
* Replication.
* Automatic failover.
* Horizontal scaling.

Redis Cluster requires clients that understand cluster redirection and topology.

# 🗁 Redis Cluster and Hash Slots

Redis Cluster uses 16,384 hash slots.

Each key is assigned to a slot using a hash function.

The cluster distributes slots across primary nodes.

```text
Redis Cluster
    |
    +---- Primary A
    |       |
    |       +---- Slots 0–5500
    |
    +---- Primary B
    |       |
    |       +---- Slots 5501–11000
    |
    +---- Primary C
            |
            +---- Slots 11001–16383
```

The exact slot distribution depends on cluster configuration.

Redis Cluster uses hash slots rather than simply assigning each key permanently to a specific server.

A key's slot can be inspected with:

```redis
CLUSTER KEYSLOT user:101
```

# 🗁 Hash Tags in Redis Cluster

Redis Cluster supports hash tags.

A substring enclosed in `{}` determines the portion of the key used for hash-slot calculation.

Example:

```text
user:{101}:profile
user:{101}:permissions
user:{101}:sessions
```

All three keys use `101` as their hash tag and therefore map to the same hash slot.

This is useful when an operation needs to involve multiple related keys.

For example:

```typescript
await redis.del(
  "user:{101}:profile",
  "user:{101}:permissions",
);
```

Multi-key commands and transactions in Redis Cluster generally require the involved keys to belong to the same hash slot.

Hash tags allow applications to deliberately colocate related keys.

However, overusing a single hash tag can create uneven data distribution.

# 🗁 Redis Cluster Connection in Node.js

The `node-redis` package supports Redis Cluster through `createCluster`.

Example:

```typescript
import { createCluster } from "redis";

const cluster = createCluster({
  rootNodes: [
    {
      url: "redis://localhost:7000",
    },
    {
      url: "redis://localhost:7001",
    },
    {
      url: "redis://localhost:7002",
    },
  ],
});

cluster.on("error", (error) => {
  console.error("Redis Cluster error:", error);
});

await cluster.connect();
```

Read and write data:

```typescript
await cluster.set(
  "user:101",
  JSON.stringify({
    id: 101,
    name: "Alice",
  }),
  {
    EX: 300,
  },
);

const user = await cluster.get("user:101");
```

Close the connection when the application shuts down:

```typescript
await cluster.close();
```

The cluster client discovers topology and routes commands to the appropriate nodes.

The node addresses must be reachable by the application, including addresses advertised by the cluster.

# 🗁 Cache Eviction in Distributed Systems

Distributed caches have finite memory.

When memory reaches configured limits, Redis may evict keys according to its eviction policy.

Common Redis eviction policies include:

| Policy | Behavior |
| --- | --- |
| `noeviction` | Rejects writes that require additional memory |
| `allkeys-lru` | Evicts less recently used keys across all keys |
| `allkeys-lfu` | Evicts less frequently used keys across all keys |
| `volatile-lru` | Evicts less recently used keys with expiration |
| `volatile-lfu` | Evicts less frequently used keys with expiration |
| `allkeys-random` | Randomly evicts keys across all keys |
| `volatile-random` | Randomly evicts keys with expiration |
| `volatile-ttl` | Prefers keys with shorter remaining TTL |

The correct policy depends on the application's cache workload.

For example, `allkeys-lru` may be suitable when all Redis keys are disposable cache entries.

If Redis also stores important non-cache data, eviction policy selection requires additional care.

# 🗁 Distributed Cache Security

A distributed cache often contains sensitive application data.

Security practices include:

* Keep Redis inaccessible from public networks.
* Use private network connectivity.
* Enable authentication and ACLs.
* Use TLS when traffic crosses untrusted networks.
* Apply least-privilege access.
* Separate environments and tenants appropriately.
* Avoid storing unnecessary sensitive information.
* Protect backups and persistence files.
* Monitor unusual access patterns.
* Rotate credentials according to operational policy.

For multi-tenant systems, include tenant identity in cache keys:

```text
tenant:10:user:101
tenant:20:user:101
```

Never assume that a globally shared cache key is safe merely because the application database uses tenant isolation.

# 🗁 Distributed Cache Monitoring

Distributed caches need infrastructure-level and application-level monitoring.

Important Redis metrics include:

| Metric | Purpose |
| --- | --- |
| Memory usage | Measures cache memory consumption |
| Connected clients | Tracks active client connections |
| Cache hit rate | Measures cache effectiveness |
| Evicted keys | Tracks memory-pressure eviction |
| Expired keys | Tracks natural expiration |
| Command latency | Measures Redis operation performance |
| Network throughput | Tracks incoming and outgoing traffic |
| Replication lag | Measures replication delay |
| Rejected connections | Detects connection pressure |
| Keyspace size | Tracks the number of stored keys |

Useful Redis commands include:

```redis
INFO
```

```redis
INFO memory
```

```redis
INFO stats
```

```redis
INFO replication
```

```redis
INFO clients
```

```redis
SLOWLOG GET 10
```

For application monitoring, also measure:

* L1 cache hit rate.
* L2 cache hit rate.
* Database fallback frequency.
* Cache timeout rate.
* Cache invalidation failures.
* Local cache staleness.
* Cache stampede frequency.

# 🗁 When to Use Distributed Caching

Distributed caching is particularly useful for:

* Horizontally scaled web applications.
* Microservices.
* Shared session storage.
* Frequently accessed database records.
* Product catalogs.
* Search result caching.
* API response caching.
* Distributed rate limiting.
* Shared application configuration.
* Expensive computation results.
* Cross-instance coordination.

Local caching may be more appropriate when:

* Data is process-specific.
* Extremely low latency is required.
* The data changes infrequently.
* Sharing cached data is unnecessary.
* The application runs as a single process.

A multi-level architecture is useful when both very low local latency and shared cache access are important.

# 🗁 Best Practices

* Use a shared distributed cache when multiple application instances need the same cached data.
* Keep the authoritative database separate from disposable cache data.
* Choose centralized, replicated, or clustered architecture according to scale and availability requirements.
* Use local caching only when its consistency limitations are acceptable.
* Keep L1 TTLs relatively short when using multi-level caching.
* Design explicit invalidation for every cache layer.
* Use durable messaging when invalidation events must not be lost.
* Avoid treating Redis Pub/Sub as a durable event system.
* Implement timeouts and graceful degradation.
* Protect the database from excessive fallback traffic during cache outages.
* Monitor memory usage, latency, eviction, and replication lag.
* Use Redis Cluster hash tags carefully for multi-key operations.
* Avoid cross-slot multi-key assumptions in Redis Cluster.
* Apply authentication, network isolation, and least-privilege access.
* Test failover, node loss, network partitions, and cache recovery.
* Document consistency guarantees and acceptable stale-data windows.

# 🗁 Practical Exercises

**Exercise: Shared Redis Cache**

Create two independent Node.js application instances.

Connect both instances to the same Redis server.

From App A:

```typescript
await redis.set(
  "shared:message",
  "Hello from App A",
);
```

From App B, retrieve the same key.

Verify that both instances access the same cached value.

**Exercise: Local vs Distributed Cache**

Create an in-memory cache in two application instances.

Store the same key with different values.

Compare the result with a shared Redis cache.

Observe the differences in data sharing and consistency.

**Exercise: Multi-Level Caching**

Implement:

```text
L1 -> Local LRU Cache
L2 -> Redis
L3 -> Database
```

Measure the number of database queries and Redis requests.

**Exercise: Local Cache Invalidation**

Run three application instances.

Use Redis Pub/Sub to broadcast invalidation messages.

Verify that all connected instances remove the specified local cache entry.

Then disconnect one instance before publishing an event and observe why Pub/Sub alone does not provide durable invalidation.

**Exercise: Redis Replication**

Set up a primary Redis instance and a replica.

Write data to the primary and inspect replication behavior.

Observe how replication lag can affect reads from replicas.

**Exercise: Redis Cluster**

Create a local Redis Cluster.

Store keys across different hash slots.

Inspect key slots using:

```redis
CLUSTER KEYSLOT user:101
```

Then use hash tags:

```text
user:{101}:profile
user:{101}:permissions
```

Verify that related keys map to the same slot.

**Exercise: Cache Failure Simulation**

Temporarily make Redis unavailable.

Observe application behavior and implement:

* Redis operation timeouts.
* Database fallback.
* Error logging.
* Database load protection.

# 🗁 Key Takeaways

* Distributed caching allows multiple application instances to share cached data.
* Local caches are faster but isolated to individual processes.
* Redis, Valkey, and Memcached are common distributed caching technologies.
* Centralized caches are simple but can become bottlenecks or single points of failure.
* Replication provides additional copies but may introduce replication lag.
* Sharding distributes cached data across multiple nodes.
* Redis Cluster combines sharding and replication.
* Multi-level caching combines local and distributed cache layers.
* Every cache layer requires an invalidation strategy.
* Redis Pub/Sub can broadcast invalidation messages but does not guarantee delivery to disconnected subscribers.
* Distributed locks can coordinate expensive cache population operations.
* Graceful degradation is important when the cache becomes unavailable.
* Redis Sentinel and Redis Cluster solve different availability and scaling problems.
* Distributed cache consistency, security, and monitoring must be designed deliberately.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis Documentation — Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis Documentation — Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
* [Redis Documentation — Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [Redis Documentation — Client-side Caching](https://redis.io/docs/latest/develop/clients/client-side-caching/)
* [Redis Documentation — Eviction](https://redis.io/docs/latest/develop/reference/eviction/)
* [node-redis — GitHub Repository](https://github.com/redis/node-redis)
* [Valkey Documentation](https://valkey.io/)
* [Memcached Documentation](https://docs.memcached.org/)
