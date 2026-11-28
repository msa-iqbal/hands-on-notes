# Caching

Caching is a performance optimization technique that stores frequently accessed data in a temporary or reusable storage layer so that future requests can retrieve it faster.

Instead of repeatedly performing expensive operations, an application can reuse previously computed or retrieved results.

Caching can reduce:

* Database queries.
* API response times.
* CPU utilization.
* Network communication.
* Repeated computations.
* Infrastructure costs.

Caching is widely used in backend systems, web applications, distributed systems, and high-traffic APIs.

# 🗁 What Is Caching?

Caching stores copies of data in a location that allows faster access than the original data source.

Example without caching:

```text
Client
  |
  v
Backend API
  |
  v
Database
  |
  v
Return Data
```

Every request retrieves data from the database.

Example with caching:

```text
Client
  |
  v
Backend API
  |
  v
Cache
  |
  +---- Cache Hit ----> Return Cached Data
  |
  +---- Cache Miss
          |
          v
       Database
          |
          v
      Store in Cache
          |
          v
      Return Data
```

If the requested data already exists in the cache, the application can return it without querying the original data source.

# 🗁 Cache Hit and Cache Miss

Two important caching concepts are cache hits and cache misses.

**Cache Hit**

A cache hit occurs when requested data is available in the cache.

```text
Request
   |
   v
Cache
   |
   v
Data Found
   |
   v
Return Cached Data
```

**Cache Miss**

A cache miss occurs when requested data is not available in the cache.

```text
Request
   |
   v
Cache
   |
   v
Data Not Found
   |
   v
Database
   |
   v
Retrieve Data
   |
   v
Store in Cache
   |
   v
Return Data
```

A higher cache hit ratio generally indicates that the cache is serving more requests successfully.

However, a high hit ratio does not necessarily mean the application is performing well. Cached data might be inexpensive to retrieve, while uncached operations may still be extremely slow.

# 🗁 Cache Hit Ratio

The cache hit ratio measures the proportion of cache requests successfully served by the cache.

Formula:

```text
Cache Hit Ratio =
    Cache Hits / Total Cache Requests
    × 100
```

Example:

```text
Total Cache Requests = 10,000
Cache Hits           = 8,500
Cache Misses         = 1,500

Hit Ratio = 8,500 / 10,000 × 100

Hit Ratio = 85%
```

The cache miss ratio is:

```text
Cache Miss Ratio =
    Cache Misses / Total Cache Requests
    × 100
```

In this example:

```text
Miss Ratio = 15%
```

Monitoring hit and miss ratios helps evaluate cache effectiveness.

# 🗁 Cache Latency

Cache latency is the time required to retrieve data from a cache.

Different cache layers have different latency characteristics.

Typical comparison:

| Storage | General Latency Characteristics |
| --- | --- |
| CPU Cache | Extremely low |
| RAM Cache | Very low |
| Local In-Memory Cache | Very low |
| Redis | Low network and processing overhead |
| Database Buffer Cache | Depends on database workload |
| Database Query | Depends on query and storage |
| Remote API | Depends on network and service |

These are qualitative comparisons rather than fixed performance guarantees.

A local in-memory cache may be faster than Redis because it avoids network communication, but it is not automatically suitable for distributed applications.

# 🗁 Types of Caching

Caching can be implemented at different architectural layers.

**Browser Cache**

Stores resources in the user's browser.

Examples:

* Images.
* CSS files.
* JavaScript files.
* Fonts.
* Static documents.

**CDN Cache**

Stores content at geographically distributed edge locations.

Examples:

* Images.
* Videos.
* JavaScript bundles.
* Stylesheets.
* Public API responses.

**Reverse Proxy Cache**

Stores HTTP responses in front of backend servers.

Examples:

* Nginx proxy caching.
* Varnish.

**Application Cache**

Stores frequently accessed application data.

Examples:

* User profiles.
* Product details.
* Configuration data.
* Computed results.

**Database Cache**

Stores database pages or query-related data in memory.

Examples:

* PostgreSQL shared buffers.
* MySQL InnoDB buffer pool.

**Distributed Cache**

Stores reusable data in a shared caching service.

Examples:

* Redis.
* Memcached.

# 🗁 Local In-Memory Caching

Local in-memory caching stores data inside an application's process memory.

Example:

```typescript
const cache = new Map<string, unknown>();

cache.set("user:1", {
  id: 1,
  name: "Alice",
});

const user = cache.get("user:1");

console.log(user);
```

A reusable cache implementation:

```typescript
class MemoryCache<T> {
  private store = new Map<
    string,
    {
      value: T;
      expiresAt: number;
    }
  >();

  set(
    key: string,
    value: T,
    ttlMs: number
  ): void {
    this.store.set(key, {
      value,
      expiresAt: Date.now() + ttlMs,
    });
  }

  get(key: string): T | undefined {
    const entry = this.store.get(key);

    if (!entry) {
      return undefined;
    }

    if (Date.now() >= entry.expiresAt) {
      this.store.delete(key);
      return undefined;
    }

    return entry.value;
  }

  delete(key: string): void {
    this.store.delete(key);
  }

  clear(): void {
    this.store.clear();
  }
}
```

Usage:

```typescript
const cache = new MemoryCache<{
  id: number;
  name: string;
}>();

cache.set(
  "user:1",
  {
    id: 1,
    name: "Alice",
  },
  60_000
);

const user = cache.get("user:1");

console.log(user);
```

Advantages:

* Very fast access.
* No network communication.
* Simple implementation.
* No separate caching infrastructure.

Disadvantages:

* Data is not shared between application instances.
* Cache disappears when the process restarts.
* Memory is limited.
* Each instance may contain different cached values.
* Cache invalidation becomes more complicated across instances.

Local memory caching is useful for small, frequently accessed data that can safely be duplicated across application instances.

# 🗁 Distributed Caching

Distributed caching stores cached data in a separate service accessible by multiple application instances.

Example:

```text
          Application Instances
             /      |      \
            /       |       \
           v        v        v
       Server 1  Server 2  Server 3
            \       |       /
             \      |      /
              v     v     v
             Redis Cluster
```

All application instances can access shared cached data.

Advantages:

* Shared cache across application instances.
* Independent cache infrastructure.
* Suitable for horizontally scaled applications.
* Centralized cache management.
* Support for expiration and eviction policies.

Disadvantages:

* Network communication overhead.
* Additional infrastructure.
* Cache availability becomes important.
* Serialization and deserialization overhead.
* Distributed consistency challenges.

Distributed caching is especially useful when multiple backend instances need access to the same frequently requested data.

# 🗁 Redis Caching

Redis is an in-memory data structure store commonly used as a distributed cache.

It supports:

* Strings.
* Hashes.
* Lists.
* Sets.
* Sorted sets.
* Expiration.
* Atomic operations.
* Pub/Sub.
* Streams.

Redis can store application data using keys and values.

Example:

```bash
SET user:1 Alice
```

Retrieve the value:

```bash
GET user:1
```

Set an expiration:

```bash
SET user:1 Alice EX 300
```

The key expires after 300 seconds.

Redis is particularly useful for:

* Frequently accessed database records.
* Session storage.
* API response caching.
* Rate-limiting counters.
* Temporary application data.
* Computed results.

# 🗁 Cache-Aside Pattern

Cache-aside is one of the most commonly used caching strategies.

The application checks the cache first. If the data is missing, it retrieves the data from the original source and stores it in the cache.

Workflow:

```text
Request
   |
   v
Check Cache
   |
   +---- Hit ----> Return Data
   |
   +---- Miss
          |
          v
       Database
          |
          v
       Store Cache
          |
          v
       Return Data
```

Example:

```typescript
async function getUser(
  userId: number
) {
  const key = `user:${userId}`;

  const cachedUser = await redis.get(key);

  if (cachedUser !== null) {
    return JSON.parse(cachedUser);
  }

  const user = await db.user.findUnique({
    where: {
      id: userId,
    },
  });

  if (!user) {
    return null;
  }

  await redis.set(
    key,
    JSON.stringify(user),
    "EX",
    300
  );

  return user;
}
```

Advantages:

* Cache is populated only when needed.
* Unused data does not need to be cached.
* Application controls cache behavior.
* Cache failures can often be handled independently.

Disadvantages:

* Initial requests experience cache misses.
* Data can become stale.
* Cache population requires additional logic.
* Cache stampedes can occur.

# 🗁 Read-Through Caching

In read-through caching, the application requests data from the cache layer, and the cache layer retrieves missing data from the original source.

```text
Application
     |
     v
Cache Layer
     |
     +---- Hit ----> Return Data
     |
     +---- Miss
            |
            v
         Database
            |
            v
       Store in Cache
            |
            v
       Return Data
```

The caching layer is responsible for loading missing values.

Unlike cache-aside, the application does not directly manage the cache-miss loading process.

This approach can simplify application code when the caching system or library supports it.

# 🗁 Write-Through Caching

Write-through caching writes data to the cache and the underlying data store as part of the same logical operation.

```text
Application
     |
     v
Cache Layer
     |
     +----> Cache
     |
     +----> Database
```

Advantages:

* Cache is updated during writes.
* Reduces the chance of stale cached values.
* Suitable for frequently read data.

Disadvantages:

* Write latency may increase.
* Every write involves cache and database operations.
* Failure handling becomes more complex.

The exact consistency guarantees depend on how the two writes are coordinated. Writing to both systems does not automatically provide an atomic distributed transaction.

# 🗁 Write-Behind Caching

Write-behind caching updates the cache first and writes changes to the underlying data store asynchronously.

```text
Application
     |
     v
Cache
     |
     v
Return Quickly
     |
     v
Background Processing
     |
     v
Database
```

Advantages:

* Lower write latency for the application.
* Can combine multiple writes.
* Useful for high-volume write workloads.

Disadvantages:

* Data may be lost if cached changes disappear before persistence.
* Database data may temporarily be stale.
* Failure recovery is more complicated.
* Requires reliable background processing.

Write-behind caching should only be used when the system can tolerate its consistency and durability characteristics.

# 🗁 Time To Live (TTL)

TTL defines how long cached data remains valid before expiration.

Example:

```bash
SET product:100 '{"name":"Keyboard"}' EX 600
```

The cached product expires after 600 seconds.

TTL helps prevent cached data from remaining indefinitely.

Common TTL choices depend on data characteristics:

| Data Type | Example TTL |
| --- | ---: |
| Frequently changing prices | Short |
| Product descriptions | Medium |
| Application configuration | Long |
| Temporary verification data | Very short |
| Immutable assets | Long or version-based |

These are design categories, not universal TTL values.

TTL is an expiration mechanism, not a complete cache invalidation strategy.

# 🗁 Cache Invalidation

Cache invalidation removes or updates cached data when the underlying data changes.

Example:

```typescript
async function updateUser(
  userId: number,
  name: string
) {
  const user = await db.user.update({
    where: {
      id: userId,
    },
    data: {
      name,
    },
  });

  await redis.del(`user:${userId}`);

  return user;
}
```

Deleting the cached value forces the next request to retrieve fresh data.

Common invalidation approaches include:

* Explicit deletion.
* Updating cached values.
* TTL-based expiration.
* Versioned cache keys.
* Event-driven invalidation.
* Namespace-based invalidation.

Cache invalidation is one of the most challenging parts of designing reliable caching systems.

# 🗁 Cache Stampede

A cache stampede occurs when many requests simultaneously encounter an expired or missing cache entry and all attempt to retrieve the same data from the original source.

Example:

```text
Cache Entry Expires
        |
        v
  1,000 Requests
        |
        v
   Cache Misses
        |
        v
  1,000 Database Queries
```

This can overload the database.

Common prevention strategies include:

**Request Coalescing**

Allow only one request to retrieve missing data while other requests wait for the same result.

**Distributed Locking**

Use a lock to coordinate cache population across application instances.

**TTL Jitter**

Add a random variation to expiration times so many cache entries do not expire simultaneously.

**Stale-While-Revalidate**

Serve an older cached value temporarily while refreshing it in the background.

Example of TTL jitter:

```typescript
const baseTtl = 300;

const jitter = Math.floor(
  Math.random() * 60
);

const ttl = baseTtl + jitter;
```

The expiration time varies between 300 and 359 seconds.

# 🗁 Cache Penetration

Cache penetration occurs when requests repeatedly access data that does not exist in the original data source.

Example:

```text
Request user:999999
       |
       v
Cache Miss
       |
       v
Database
       |
       v
User Not Found
       |
       v
No Cache Entry
```

Repeated requests can continuously reach the database.

Prevention strategies include:

* Negative caching.
* Input validation.
* Rate limiting.
* Bloom filters.
* Appropriate authorization.

Negative caching example:

```typescript
const NOT_FOUND = "NOT_FOUND";

async function findUser(
  userId: number
) {
  const key = `user:${userId}`;

  const cached = await redis.get(key);

  if (cached === NOT_FOUND) {
    return null;
  }

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const user = await db.user.findUnique({
    where: {
      id: userId,
    },
  });

  if (!user) {
    await redis.set(
      key,
      NOT_FOUND,
      "EX",
      60
    );

    return null;
  }

  await redis.set(
    key,
    JSON.stringify(user),
    "EX",
    300
  );

  return user;
}
```

Negative caching should use a short expiration because previously missing records may be created later.

# 🗁 Cache Avalanche

A cache avalanche occurs when many cache entries expire or become unavailable around the same time.

This can suddenly redirect a large amount of traffic toward the database.

Example:

```text
Thousands of Cache Entries Expire
                |
                v
        Massive Cache Misses
                |
                v
        Database Overload
                |
                v
        Application Slowdown
```

Prevention strategies include:

* TTL jitter.
* Staggered expiration.
* Cache warming.
* Rate limiting.
* Database capacity planning.
* Graceful cache degradation.
* Circuit breakers.

Cache avalanche and cache stampede are related but different:

* Stampede usually involves concurrent requests for the same missing key.
* Avalanche usually involves many keys becoming unavailable or expiring together.

# 🗁 Cache Eviction Policies

An eviction policy determines which cached items should be removed when the cache needs to free memory.

Common policies include:

**LRU — Least Recently Used**

Removes items that have not been accessed recently.

**LFU — Least Frequently Used**

Removes items that have been accessed less frequently.

**FIFO — First In, First Out**

Removes the oldest inserted items first.

**Random Eviction**

Removes randomly selected items.

**No Eviction**

Rejects new memory-consuming writes when the configured memory limit is reached.

Redis supports multiple eviction policies, including:

* `noeviction`
* `allkeys-lru`
* `allkeys-lfu`
* `allkeys-random`
* `volatile-lru`
* `volatile-lfu`
* `volatile-random`
* `volatile-ttl`

Choose an eviction policy according to the workload and the importance of cached entries.

# 🗁 Cache Key Design

Cache keys identify individual cached values.

A good cache key should be:

* Predictable.
* Unique.
* Consistent.
* Easy to understand.
* Based on all relevant query parameters.

Example:

```text
user:100
product:500
order:200
```

For filtered or paginated API responses:

```text
products:category:electronics:page:1
products:category:electronics:page:2
```

For user-specific data:

```text
user:100:profile
user:100:permissions
user:100:preferences
```

Avoid ambiguous keys that can cause different records or query results to overwrite each other.

# 🗁 Cache Key Versioning

Versioning allows applications to distinguish between different representations of cached data.

Example:

```text
v1:user:100
v2:user:100
```

When the cached data structure changes, a new version can be introduced.

Versioning helps avoid accidentally interpreting old serialized data using a new application schema.

It can also simplify invalidation during deployments.

# 🗁 Cache Serialization

Distributed caches usually store data in a serialized representation.

Example:

```typescript
const user = {
  id: 1,
  name: "Alice",
};

const serialized = JSON.stringify(user);

await redis.set(
  "user:1",
  serialized
);
```

Retrieve and deserialize:

```typescript
const cached = await redis.get("user:1");

const user = cached
  ? JSON.parse(cached)
  : null;
```

Serialization considerations:

* JSON is readable and widely supported.
* Binary formats can reduce payload size.
* Serialization adds CPU overhead.
* Large objects increase network transfer time.
* Schema changes require compatibility planning.

Never assume cached data is always valid or matches the current application schema.

# 🗁 HTTP Caching

HTTP caching allows browsers, proxies, and CDNs to reuse HTTP responses.

Important HTTP headers include:

* `Cache-Control`.
* `ETag`.
* `Last-Modified`.
* `Expires`.
* `Vary`.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=300
ETag: "abc123"
```

This allows a shared cache to reuse the response for up to 300 seconds, subject to the applicable caching rules.

For private user-specific responses:

```http
Cache-Control: private, max-age=60
```

For responses that should not be stored:

```http
Cache-Control: no-store
```

`no-cache` and `no-store` are not interchangeable:

* `no-cache` permits storage but requires revalidation before reuse.
* `no-store` instructs caches not to store the response.

# 🗁 Conditional Requests

Conditional requests allow clients to validate whether a cached response is still current.

Example response:

```http
HTTP/1.1 200 OK
ETag: "product-v5"
Cache-Control: public, max-age=60
```

Later, the client sends:

```http
GET /products/100 HTTP/1.1
If-None-Match: "product-v5"
```

If the resource has not changed:

```http
HTTP/1.1 304 Not Modified
ETag: "product-v5"
```

The client can reuse its cached representation instead of downloading the complete response again.

Conditional requests can reduce bandwidth and response transfer costs.

# 🗁 Cache Security

Caching can introduce security and privacy problems when sensitive data is stored or shared incorrectly.

Important practices:

* Never cache authentication secrets unnecessarily.
* Avoid exposing user-specific data through shared caches.
* Include authorization context in cache key design where appropriate.
* Use private caching for private responses.
* Prevent cache poisoning.
* Validate data retrieved from external sources.
* Apply suitable network access controls.
* Protect cache credentials.
* Encrypt network communication when required.
* Set appropriate data retention and expiration policies.

A shared cache must never return one user's private response to another user.

# 🗁 Cache Monitoring

Caching should be monitored like any other performance-critical infrastructure component.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Cache Hit Ratio | Measures successful cache lookups |
| Cache Miss Ratio | Measures unsuccessful cache lookups |
| Cache Latency | Measures lookup duration |
| Memory Usage | Tracks memory consumption |
| Evictions | Tracks removed cache entries |
| Expirations | Tracks expired entries |
| Operations Per Second | Measures cache workload |
| Network Traffic | Measures cache communication |
| Connection Count | Tracks active clients |
| Cache Errors | Tracks failed operations |

For Redis, useful commands include:

```bash
redis-cli INFO memory
```

```bash
redis-cli INFO stats
```

```bash
redis-cli INFO clients
```

```bash
redis-cli INFO keyspace
```

Inspect individual key expiration:

```bash
redis-cli TTL user:100
```

A TTL result of `-1` means the key exists without an expiration.

A result of `-2` means the key does not exist.

# 🗁 Choosing a Caching Strategy

Different workloads benefit from different caching approaches.

| Requirement | Suitable Approach |
| --- | --- |
| Simple repeated lookups | Cache-Aside |
| Centralized data loading | Read-Through |
| Keep cache updated during writes | Write-Through |
| Reduce write latency | Write-Behind |
| Share cache across instances | Distributed Cache |
| Cache static assets | CDN / Browser Cache |
| Cache HTTP responses | HTTP / Reverse Proxy Cache |
| Prevent repeated expensive computation | Application Cache |

The correct choice depends on:

* Read-to-write ratio.
* Data freshness requirements.
* Consistency requirements.
* Traffic patterns.
* Cache size.
* Failure tolerance.
* Infrastructure complexity.

# 🗁 Practical Exercise

Build a caching layer for a backend application using Node.js, PostgreSQL, and Redis.

**Application Requirements**

Create API endpoints for:

* Retrieving users.
* Retrieving products.
* Retrieving product categories.
* Retrieving order summaries.
* Retrieving dashboard statistics.

**Caching Tasks**

* Implement cache-aside.
* Use Redis as a distributed cache.
* Cache frequently accessed database records.
* Configure TTL for different data types.
* Design consistent cache keys.
* Implement cache invalidation after updates.
* Cache missing records temporarily.
* Handle Redis connection failures.
* Add cache hit and miss counters.

**Performance Tasks**

* Measure database query latency without caching.
* Measure response latency with caching.
* Calculate cache hit ratio.
* Compare local memory caching with Redis.
* Test different TTL values.
* Simulate high-concurrency requests.
* Reproduce a cache stampede.
* Implement request coalescing.
* Test cache behavior when Redis becomes unavailable.

**HTTP Caching Tasks**

* Configure `Cache-Control`.
* Implement ETag support.
* Test conditional requests.
* Compare public and private cache behavior.
* Verify that private responses are not shared between users.

**Monitoring Tasks**

Track:

* Cache hits.
* Cache misses.
* Cache latency.
* Redis memory usage.
* Evictions.
* Expirations.
* Database query count.
* API response latency.

Record your results:

| Measurement | Without Cache | With Cache |
| --- | --- | --- |
| Average API Latency | Measure | Measure |
| P95 API Latency | Measure | Measure |
| Database Queries | Measure | Measure |
| Cache Hit Ratio | N/A | Measure |
| Database CPU Usage | Measure | Measure |
| Throughput | Measure | Measure |

The objective is to understand how caching reduces repeated work and how cache design affects application consistency and reliability.

# 🗁 Knowledge Check

* What is caching?
* What are cache hits and cache misses?
* How is cache hit ratio calculated?
* What is cache latency?
* What is the difference between local and distributed caching?
* Why is Redis commonly used for caching?
* What is cache-aside?
* How does read-through caching work?
* What is write-through caching?
* What is write-behind caching?
* What is TTL?
* What is cache invalidation?
* Why is cache invalidation difficult?
* What is a cache stampede?
* How does request coalescing help?
* What is cache penetration?
* What is negative caching?
* What is cache avalanche?
* How does TTL jitter help prevent synchronized expiration?
* What is an eviction policy?
* What are LRU and LFU?
* Why is cache key design important?
* What is cache key versioning?
* Why is serialization necessary for distributed caching?
* What are the differences between `no-cache` and `no-store`?
* How do ETags support HTTP caching?
* How can incorrect caching expose private user data?
* Which cache metrics should be monitored?

# 🗁 Key Takeaways

* Caching stores reusable data to reduce repeated expensive operations.
* Cache hits avoid retrieving data from the original source.
* Cache misses require the application to retrieve or compute the requested data.
* Cache hit ratio helps evaluate cache effectiveness.
* Local caching is fast but isolated to an application process.
* Distributed caching allows multiple application instances to share cached data.
* Cache-aside is a common application-managed caching strategy.
* Write-through and write-behind have different consistency and durability characteristics.
* TTL controls how long cached entries remain available.
* Cache invalidation is essential for managing stale data.
* Cache stampedes, penetration, and avalanches can overload backend systems.
* Eviction policies help manage limited cache memory.
* HTTP caching reduces unnecessary network transfers.
* Cache keys and serialization should be designed carefully.
* Cache security is essential when handling private or user-specific data.
* Effective caching requires monitoring, measurement, and workload-aware design.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis Data Types](https://redis.io/docs/latest/develop/data-types/)
* [Redis Key Expiration](https://redis.io/docs/latest/develop/use/keyspace/)
* [Redis Eviction](https://redis.io/docs/latest/develop/reference/eviction/)
* [Redis Monitoring](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
* [MDN HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
* [MDN Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
* [MDN ETag](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/ETag)
* [Nginx Proxy Cache](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
* [Varnish Documentation](https://varnish-cache.org/docs/)
