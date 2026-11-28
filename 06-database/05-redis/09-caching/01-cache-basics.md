# Redis Cache Basics

Caching is a technique used to store frequently accessed data in a faster storage layer so that applications can retrieve it without repeatedly accessing the original data source.

Redis is widely used as an in-memory caching system because it provides fast data access, flexible data structures, expiration policies, and atomic operations.

Caching can significantly improve application performance, reduce database load, and support applications with high read traffic.

# 🗁 Understanding Caching

Consider an application that retrieves user information from a database.

Without caching, every request may require a database query.

```text
       Client Request
              |
              v
       Application Server
              |
              v
          Database
              |
              v
        Return Result
              |
              v
            Client
```

For frequently requested information, repeatedly querying the database introduces unnecessary work.

Caching introduces an intermediate storage layer.

```text
       Client Request
              |
              v
       Application Server
              |
              v
          Redis Cache
              |
        +-----+-----+
        |           |
      HIT          MISS
        |           |
        v           v
     Return      Database
      Data          |
                    v
                Store in
                 Redis
                    |
                    v
                Return Data
```

The application first checks Redis.

* **Cache hit:** The requested data already exists in Redis.
* **Cache miss:** The requested data is unavailable, so the application retrieves it from the original data source.

# 🗁 Why Use Redis for Caching?

Redis is particularly suitable for caching because of several characteristics.

### 🖆 In-Memory Storage

Redis primarily stores data in memory, allowing fast access without repeatedly reading from a disk-based database.

### 🖆 Key-Value Access

Redis provides efficient key-based operations.

Example:

```redis
SET user:101:name "Alice"
GET user:101:name
```

### 🖆 Automatic Expiration

Cached data can expire automatically.

```redis
SET user:101:profile '{"name":"Alice"}' EX 300
```

The key expires after 300 seconds.

### 🖆 Atomic Operations

Redis supports atomic commands such as:

```redis
INCR page:views
SET lock:cache-refresh worker-101 NX EX 30
```

These operations are useful for cache coordination and rate limiting.

### 🖆 Flexible Data Structures

Redis supports several data structures that can represent cached information:

* Strings
* Hashes
* Lists
* Sets
* Sorted Sets
* Streams
* Bitmaps
* HyperLogLogs

### 🖆 Persistence and Replication

Redis can use persistence and replication to support different availability and recovery requirements.

However, a cache should generally be designed so that its contents can be reconstructed from the authoritative data source.

# 🗁 Cache Architecture

A cache is usually positioned between an application and its primary data source.

### 🖆 Cache Layer

```text
       +------------------+
       |      Client      |
       +------------------+
                |
                v
       +------------------+
       |   Application    |
       +------------------+
                |
                v
       +------------------+
       |    Redis Cache   |
       +------------------+
                |
          Cache Miss
                |
                v
       +------------------+
       |    Database      |
       +------------------+
```

The application controls how data is read, written, expired, and invalidated.

Redis does not automatically know which database records should be cached.

The application must implement the caching strategy.

# 🗁 Cache Hit and Cache Miss

Understanding cache hits and misses is fundamental to cache design.

### 🖆 Cache Hit

A cache hit occurs when the requested data exists in the cache.

Example:

```redis
GET user:101:profile
```

Response:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

The application can return the cached value without querying the database.

<badge color="success">Cache Hit</badge>

### 🖆 Cache Miss

A cache miss occurs when the requested key does not exist.

Example:

```redis
GET user:202:profile
```

Response:

```text
(nil)
```

The application retrieves the information from the database and may store it in Redis for future requests.

<badge color="warning">Cache Miss</badge>

### 🖆 Cache Hit Ratio

The cache hit ratio measures how frequently requested data is found in the cache.

Formula:

\[
\text{Hit Ratio} =
\frac{\text{Cache Hits}}
{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

Example:

```text
Cache hits:   8,000
Cache misses: 2,000

Hit ratio = 8,000 / 10,000 × 100

Hit ratio = 80%
```

A higher hit ratio generally means fewer requests reach the database.

However, a high hit ratio does not automatically mean the cache is effective. Data freshness, response latency, memory usage, and database workload also matter.

# 🗁 Common Redis Caching Patterns

There are several ways to integrate Redis with an application's data source.

The most common patterns are:

* Cache-aside.
* Read-through.
* Write-through.
* Write-behind (write-back).

Each pattern has different responsibilities and consistency characteristics.

### 🖆 Cache-Aside

The application checks Redis first.

On a cache miss, it retrieves the data from the database and stores it in Redis.

```text
Application
     |
     v
Check Redis
     |
 +---+---+
 |       |
 HIT    MISS
 |       |
 v       v
Return  Query Database
Data       |
           v
        Update Redis
           |
           v
        Return Data
```

The application explicitly manages cache reads and population.

### 🖆 Read-Through

The application requests data through a caching layer.

The caching layer automatically retrieves missing data from the underlying data source.

```text
Application
     |
     v
Caching Layer
     |
 +---+---+
 |       |
 HIT    MISS
 |       |
 v       v
Return  Load from
Data    Database
           |
           v
        Update Cache
```

The cache-loading behavior is handled by the caching abstraction rather than being explicitly implemented in every application service.

### 🖆 Write-Through

The application writes data through a caching layer that updates the cache and underlying database as part of the write workflow.

```text
Application
     |
     v
Caching Layer
     |
     +----------+
     |          |
     v          v
   Redis     Database
```

The exact ordering and failure behavior depend on the implementation.

### 🖆 Write-Behind

The application updates the cache first.

The caching system records or queues the change for asynchronous persistence to the database.

```text
Application
     |
     v
   Redis
     |
     v
Write Queue
     |
     v
Background Worker
     |
     v
 Database
```

This can reduce synchronous database write latency but introduces additional durability and recovery requirements.

These patterns are explored in detail in the following caching documents.

# 🗁 Redis Cache Data Modeling

Redis keys should be designed consistently.

A predictable naming convention makes cached data easier to manage and invalidate.

### 🖆 User Cache

```text
user:101:profile
user:101:settings
user:101:permissions
```

### 🖆 Product Cache

```text
product:501:details
product:501:price
product:501:inventory
```

### 🖆 Application Configuration

```text
config:application
config:payment
config:feature-flags
```

### 🖆 API Response Cache

```text
api:/products:page:1
api:/products:page:2
api:/users/101
```

Avoid embedding sensitive information in cache keys.

Also consider key length, normalization, and whether the key includes every parameter that affects the cached result.

# 🗁 Storing Cached Data in Redis

Redis Strings are commonly used to cache serialized application objects.

Example:

```redis
SET user:101:profile '{"id":101,"name":"Alice","email":"alice@example.com"}' EX 300
```

Retrieve the value:

```redis
GET user:101:profile
```

Redis returns the stored string.

### 🖆 Using Redis Hashes

Redis Hashes can store individual object fields.

```redis
HSET user:101:profile \
  id 101 \
  name Alice \
  email alice@example.com
```

Retrieve all fields:

```redis
HGETALL user:101:profile
```

### 🖆 Strings vs Hashes

| Feature | Strings | Hashes |
| --- | --- | --- |
| Data representation | Single serialized value | Field-value pairs |
| Read entire object | `GET` | `HGETALL` |
| Read individual field | Application parses value | `HGET` |
| Partial field update | Rewrite serialized value | `HSET` |
| Common use | API response caching | Structured object caching |

Choose the representation according to access patterns.

A serialized JSON value is convenient when the application normally reads and writes the entire object.

A Hash is useful when individual fields need to be accessed or updated independently.

# 🗁 Cache Expiration

Cached data often becomes less useful as it ages.

Redis expiration allows applications to define how long a cached value remains available.

Example:

```redis
SET product:501:details '{"name":"Keyboard","price":50}' EX 600
```

The cache entry expires after 600 seconds.

Useful commands:

```redis
TTL product:501:details
PTTL product:501:details
EXPIRE product:501:details 300
PERSIST product:501:details
```

Common expiration strategies include:

| Strategy | Description |
| --- | --- |
| Fixed TTL | Data expires after a fixed duration |
| Sliding TTL | Expiration is extended when data is accessed |
| Absolute expiration | Data expires at a specific time |
| No expiration | Data remains until explicitly removed or evicted |

Expiration and eviction are different.

* **Expiration:** A key becomes logically unavailable after its configured deadline.
* **Eviction:** Redis removes keys to free memory according to its configured eviction policy.

A key can be evicted before its TTL expires.

# 🗁 Cache Invalidation

Cache invalidation means removing or updating cached data when the underlying source changes.

Consider a product whose price changes in the database.

Previously cached data:

```redis
SET product:501:price "50" EX 3600
```

The database price changes to `60`.

If Redis continues returning `50`, the application serves stale information.

Possible invalidation approaches include:

### 🖆 Delete the Cached Key

```redis
DEL product:501:price
```

The next request retrieves the latest value from the database.

### 🖆 Update the Cached Value

```redis
SET product:501:price "60" EX 3600
```

The application updates the cache after successfully updating the authoritative data source.

### 🖆 Let the Key Expire

A short TTL limits how long stale data can remain available.

However, expiration alone does not guarantee immediate consistency.

Cache invalidation is covered in detail later in this curriculum.

# 🗁 Cache Eviction Policies

Redis uses eviction policies to decide which keys to remove when memory usage reaches the configured `maxmemory` limit.

Important policies include:

| Policy | Behavior |
| --- | --- |
| `noeviction` | Rejects writes that require additional memory |
| `allkeys-lru` | Evicts less recently used keys from all keys |
| `allkeys-lfu` | Evicts less frequently used keys from all keys |
| `allkeys-random` | Evicts random keys from all keys |
| `volatile-lru` | Evicts less recently used keys with expiration |
| `volatile-lfu` | Evicts less frequently used keys with expiration |
| `volatile-random` | Evicts random keys with expiration |
| `volatile-ttl` | Evicts keys with the shortest remaining TTL |

Inspect the current policy:

```redis
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
```

Example configuration:

```redis
maxmemory 512mb
maxmemory-policy allkeys-lru
```

The configuration must be applied through the appropriate Redis configuration mechanism.

### 🖆 LRU vs LFU

**LRU (Least Recently Used)** considers how recently a key was accessed.

**LFU (Least Frequently Used)** considers how frequently a key is accessed.

| Scenario | Potentially suitable policy |
| --- | --- |
| Recently accessed data is likely to be accessed again | LRU |
| Frequently accessed data should remain cached | LFU |
| All cached keys are eligible for removal | `allkeys-lru` or `allkeys-lfu` |
| Only expiring keys should be removed | A `volatile-*` policy |

Redis uses approximate eviction algorithms rather than maintaining a perfectly ordered global LRU or LFU list.

# 🗁 Cache Memory Management

Redis caching requires careful memory planning.

Memory consumption depends on:

* Number of cached keys.
* Size of stored values.
* Key and object metadata overhead.
* Data structure encoding.
* Client output buffers.
* Replication buffers.
* Persistence operations.
* Memory fragmentation.

Inspect memory usage:

```redis
INFO memory
```

Inspect a specific key:

```redis
MEMORY USAGE user:101:profile
```

Check the number of keys:

```redis
DBSIZE
```

### 🖆 Practical Memory Guidelines

* Cache data that provides meaningful performance benefits.
* Avoid storing unnecessarily large values.
* Use appropriate data structures.
* Apply expiration policies where appropriate.
* Monitor memory growth.
* Set a realistic `maxmemory` limit.
* Choose an eviction policy that matches application requirements.
* Account for replication and persistence overhead.

Remember that `maxmemory` is not the same as the total memory required by the Redis process or host.

# 🗁 Redis Cache Performance

Caching should improve application performance, not simply move the bottleneck somewhere else.

Important performance metrics include:

| Metric | Description |
| --- | --- |
| Cache hit ratio | Percentage of requests served by the cache |
| Cache miss ratio | Percentage of requests requiring the original source |
| Cache latency | Time required to access cached data |
| Database query latency | Time required to retrieve uncached data |
| Eviction count | Number of keys removed by eviction |
| Memory usage | Redis memory consumption |
| Expired keys | Number of keys removed through expiration |
| Connection count | Number of connected clients |

Useful Redis commands:

```redis
INFO stats
INFO memory
INFO clients
INFO commandstats
SLOWLOG GET 10
```

The `INFO` command exposes operational metrics, while `SLOWLOG` helps identify slow Redis commands.

# 🗁 Common Caching Problems

Caching introduces additional complexity that must be managed.

### 🖆 Stale Cache

Cached data does not reflect the latest source data.

Possible solutions:

* Invalidate the key after writes.
* Use suitable TTL values.
* Publish invalidation events.
* Apply versioning to cache entries.

### 🖆 Cache Stampede

A frequently accessed key expires, causing many requests to query the database simultaneously.

Possible solutions:

* Request coalescing.
* Lock-based regeneration.
* Background refresh.
* TTL jitter.
* Stale-while-revalidate strategies.

### 🖆 Cache Penetration

Repeated requests for nonexistent records bypass the cache and repeatedly query the database.

Possible solutions:

* Cache negative results.
* Validate requests.
* Use Bloom filters where appropriate.

### 🖆 Cache Avalanche

Many cache keys expire around the same time, causing a sudden increase in database requests.

Possible solutions:

* Add randomized TTL values.
* Refresh popular keys before expiration.
* Distribute expiration times.
* Use background warming.

### 🖆 Memory Pressure

The cache consumes too much memory and starts evicting valuable data or rejecting writes.

Possible solutions:

* Optimize cached values.
* Review eviction policies.
* Set appropriate TTLs.
* Increase available memory.
* Monitor key growth and memory fragmentation.

# 🗁 Cache Consistency

Cache consistency describes how closely cached values reflect the authoritative data source.

Different applications require different consistency guarantees.

### 🖆 Stronger Read Consistency

The application invalidates or updates the cache as part of the write workflow and ensures that subsequent reads observe the updated value.

This still requires careful handling of failures and concurrent requests.

### 🖆 Eventual Consistency

Cached data may temporarily differ from the database but eventually becomes consistent.

For example:

```text
Database Update
       |
       v
Publish Update Event
       |
       v
Cache Invalidation
       |
       v
Future Cache Miss
       |
       v
Load Updated Data
```

This approach is common in distributed systems where immediate consistency is not required.

### 🖆 Choosing a Consistency Model

| Application | Typical requirement |
| --- | --- |
| Product catalog | Eventual consistency may be acceptable |
| User profile | Short-lived staleness may be acceptable |
| Inventory reservation | Stronger coordination required |
| Financial ledger | Authoritative transactional storage required |
| Public content pages | Eventual consistency is often sufficient |
| Feature flags | Depends on the impact of stale configuration |

The cache should not become the accidental source of truth for data that requires stronger durability or consistency guarantees.

# 🗁 Node.js Redis Cache Example

The following example demonstrates a basic cache-aside read operation.

Install dependencies:

```bash
npm install redis
```

Connect to Redis:

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

### 🖆 Database Function

Assume an existing database abstraction:

```javascript
async function findUserById(userId) {
  // Replace this with your database query.
  return {
    id: userId,
    name: "Alice",
    email: "alice@example.com",
  };
}
```

### 🖆 Cache-Aside Function

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}:profile`;

  // Check Redis first.
  const cachedUser = await redis.get(cacheKey);

  if (cachedUser !== null) {
    return {
      source: "cache",
      data: JSON.parse(cachedUser),
    };
  }

  // Retrieve from the database.
  const user = await findUserById(userId);

  if (user === null) {
    return {
      source: "database",
      data: null,
    };
  }

  // Store the result for five minutes.
  await redis.set(
    cacheKey,
    JSON.stringify(user),
    { EX: 300 },
  );

  return {
    source: "database",
    data: user,
  };
}
```

Usage:

```javascript
const firstRequest = await getUser(101);
console.log(firstRequest.source);

const secondRequest = await getUser(101);
console.log(secondRequest.source);
```

Expected output:

```text
database
cache
```

The first request populates the cache.

The second request retrieves the cached value.

### 🖆 Cache Invalidation After Updating a User

```javascript
async function updateUser(userId, changes) {
  // Replace with the actual database update.
  const updatedUser = await updateUserInDatabase(
    userId,
    changes,
  );

  await redis.del(`user:${userId}:profile`);

  return updatedUser;
}
```

Deleting the cache after the database update ensures that subsequent reads reload the record from the authoritative database.

This simple approach still requires additional coordination if concurrent reads and writes can race.

# 🗁 Redis Caching Best Practices

### 🖆 Cache Selectively

Do not cache every database query.

Prioritize data that is frequently accessed, expensive to retrieve, or computationally expensive to generate.

### 🖆 Use Appropriate TTL Values

Different data types have different freshness requirements.

A product description may tolerate a longer TTL than inventory information.

### 🖆 Design Predictable Keys

Use consistent naming conventions and include relevant query parameters.

### 🖆 Avoid Excessively Large Cache Values

Large serialized objects increase memory consumption and network transfer time.

### 🖆 Plan for Cache Failure

Applications should have a defined behavior when Redis is unavailable.

For appropriate workloads, they may fall back to the database while applying connection limits and request protection.

### 🖆 Monitor Cache Effectiveness

Measure hit ratio, latency, eviction rate, and memory usage.

### 🖆 Protect Against Cache Stampedes

Use request coalescing, controlled refresh, or other strategies for frequently accessed keys.

### 🖆 Keep the Database Authoritative

Unless the application is deliberately designed otherwise, treat Redis as a derived performance layer rather than the permanent source of truth.

# 🗁 Hands-on Practice

### 🖆 Exercise: Basic Cache Operations

Store a user profile in Redis.

Requirements:

* Use a predictable key.
* Store the profile as JSON.
* Retrieve the profile.
* Set a TTL of five minutes.
* Inspect the remaining TTL.

### 🖆 Exercise: Cache Hit and Miss

Implement a function that:

* Checks Redis.
* Queries the database on a miss.
* Stores the database result.
* Returns cached data on subsequent requests.

Track cache hits and misses.

### 🖆 Exercise: Cache Hit Ratio

Create counters for:

```text
cache:hits
cache:misses
```

Calculate the hit ratio using:

\[
\text{Hit Ratio} =
\frac{\text{Hits}}{\text{Hits}+\text{Misses}}
\times 100
\]

### 🖆 Exercise: Expiration

Create several cache keys with different TTL values.

Inspect them using `TTL` and observe what happens after expiration.

### 🖆 Exercise: Eviction

Configure a Redis instance with a small `maxmemory` limit.

Test different eviction policies and observe which keys are removed.

### 🖆 Exercise: Cache Invalidation

Create a user profile cache.

Update the corresponding database record and invalidate the cache.

Verify that the next request retrieves the updated data.

### 🖆 Exercise: Cache Stampede

Simulate multiple concurrent requests for the same expired key.

Observe how many database queries occur.

Implement request coalescing or a controlled refresh mechanism.

# 🗁 Knowledge Check

* What is caching?
* Why is Redis suitable for caching?
* What is a cache hit?
* What is a cache miss?
* How do you calculate the cache hit ratio?
* What is the difference between expiration and eviction?
* What is the purpose of `maxmemory`?
* What is the difference between LRU and LFU?
* What is cache invalidation?
* What causes a cache stampede?
* What is cache penetration?
* What is a cache avalanche?
* What is the difference between cache-aside and read-through?
* Why should cached data have appropriate TTL values?
* Why should the authoritative data source remain separate from the cache?

# 🗁 Key Takeaways

* Caching stores frequently accessed data in a faster storage layer.
* Redis is commonly used as an in-memory application cache.
* Cache hits avoid repeated database queries.
* Cache misses require retrieving data from the original source.
* TTL controls how long cached data remains available.
* Eviction policies determine which keys are removed under memory pressure.
* Cache invalidation keeps cached values aligned with their source.
* Cache-aside, read-through, write-through, and write-behind are common caching patterns.
* Cache stampedes, penetration, and avalanches require deliberate mitigation.
* Effective caching requires monitoring, memory planning, consistency design, and failure handling.

# 🗁 Further Reading

* [Redis Caching](https://redis.io/docs/latest/develop/use/patterns/)
* [Redis SET](https://redis.io/docs/latest/commands/set/)
* [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/)
* [Redis Eviction](https://redis.io/docs/latest/develop/reference/eviction/)
* [Redis INFO](https://redis.io/docs/latest/commands/info/)
* [Redis Memory Usage](https://redis.io/docs/latest/commands/memory-usage/)
* [Redis Client Libraries](https://redis.io/docs/latest/develop/clients/)
* [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
