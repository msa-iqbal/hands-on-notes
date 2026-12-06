# Cloud Caching

Cloud caching is the practice of temporarily storing frequently accessed data in a fast storage layer to reduce response time, database workload, and infrastructure costs.

Instead of retrieving the same information repeatedly from a primary database or remote service, an application can retrieve it from a cache.

Caching is widely used in cloud-native applications, distributed systems, APIs, web platforms, and microservices.

Common caching technologies include Redis, Memcached, managed in-memory database services, content delivery networks, and application-level caches.

# 🗁 What Is Caching?

A cache is a temporary storage layer that keeps copies of data for faster retrieval.

For example, an e-commerce application may retrieve product information from a database.

Without caching:

```mermaid id="6n52fd"
flowchart TD
    A[Client Request] --> B[Application]
    B --> C[Database]
    C --> B
    B --> D[Client Response]
```

With caching:

```mermaid id="1j4qkn"
flowchart TD
    A[Client Request] --> B[Application]
    B --> C{Cache Hit?}
    C -->|Yes| D[Return Cached Data]
    C -->|No| E[Query Database]
    E --> F[Store Result in Cache]
    F --> D
```

A cache hit occurs when the requested data is already available in the cache.

A cache miss occurs when the application must retrieve the data from its original source.

# 🗁 Why Caching Is Important

Caching provides several benefits.

**Reduced latency**

In-memory or edge caches can return data much faster than repeated database or remote API requests.

**Reduced database workload**

Frequently accessed records can be served without repeatedly querying the primary database.

**Improved scalability**

A cache can absorb repeated reads and reduce pressure on backend infrastructure.

**Lower infrastructure costs**

Reducing database queries, compute consumption, and network requests can reduce operational expenses.

**Improved resilience**

A carefully designed cache can temporarily serve previously stored data when a backend dependency is unavailable, provided the application can safely tolerate stale data.

# 🗁 Types of Cloud Caching

Cloud applications commonly use multiple caching layers.

| Cache type | Purpose | Example |
|---|---|---|
| Browser cache | Store client-side resources | Images, CSS, JavaScript |
| CDN cache | Cache content near users | Static websites and media |
| Application cache | Store computed application data | Product details |
| Database cache | Reduce repeated database reads | Query result caching |
| Distributed cache | Share cached data across application instances | Redis |
| DNS cache | Store DNS lookup results | Resolver and client caches |
| API cache | Cache HTTP responses | Frequently requested API endpoints |

Each layer has different expiration, invalidation, consistency, and security considerations.

# 🗁 Cache Architecture

A cloud application can combine multiple caching layers.

```mermaid id="l3q2we"
flowchart TB
    A[User] --> B[Browser Cache]
    B --> C[CDN]
    C --> D[Load Balancer]
    D --> E[Application Instances]
    E --> F[Distributed Cache]
    F --> G[Primary Database]
    E --> G
```

The browser and CDN can cache public content close to users.

The application cache can store frequently accessed application data.

The primary database remains the authoritative source for persistent records.

# 🗁 Cache Hit and Cache Miss

Cache effectiveness is often measured using the cache hit ratio.

\[
Hit\ Ratio =
\frac{Cache\ Hits}{Cache\ Hits + Cache\ Misses}
\times 100
\]

Example:

```text
Total cache requests: 10,000
Cache hits:            8,500
Cache misses:          1,500

Hit ratio = 85%
```

A high hit ratio generally indicates effective reuse of cached data.

However, a high hit ratio does not automatically mean that the application is performing well. Cache latency, stale data, memory pressure, and the cost of misses also matter.

# 🗁 Cache-Aside Pattern

Cache-aside is one of the most common application caching strategies.

The application checks the cache first. If the data is missing, it retrieves the data from the database and stores the result in the cache.

```mermaid id="e9o4x7"
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant D as Database
    A->>C: GET product:100
    C-->>A: Cache Miss
    A->>D: SELECT product
    D-->>A: Product Data
    A->>C: SET product:100
    A->>C: Return Product
```

Example pseudocode:

```javascript
async function getProduct(productId) {
  const key = `product:${productId}`;

  const cached = await redis.get(key);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await database.findProduct(productId);

  if (product === null) {
    return null;
  }

  await redis.set(
    key,
    JSON.stringify(product),
    { EX: 300 }
  );

  return product;
}
```

Advantages:

* Cache only data that is requested.
* Database remains the source of truth.
* Cache failures can often be handled by querying the database.
* Expiration can be configured per record.

Disadvantages:

* The first request experiences a cache miss.
* Application code must manage cache reads and writes.
* Cached data may become stale.
* Concurrent misses can create a database load spike.

# 🗁 Read-Through Caching

In read-through caching, the cache layer is responsible for retrieving missing data from the underlying data source.

```mermaid id="0m9gxy"
flowchart TD
    A[Application] --> B[Read-Through Cache]
    B --> C{Data Available?}
    C -->|Yes| D[Return Cached Data]
    C -->|No| E[Load from Database]
    E --> F[Populate Cache]
    F --> D
```

The application interacts with the cache abstraction rather than explicitly managing every cache miss.

This pattern can simplify application logic when the caching platform or library provides a suitable loader mechanism.

# 🗁 Write-Through Caching

Write-through caching updates the cache as part of the write operation.

```mermaid id="4zbrpq"
flowchart TD
    A[Application Write] --> B[Cache Layer]
    B --> C[Database]
    C --> D[Update Cache]
    D --> E[Return Success]
```

Advantages:

* Cached data is updated immediately after a successful coordinated write.
* Frequently accessed records are more likely to remain in the cache.
* Reduces stale-cache windows caused by delayed population.

Disadvantages:

* Write latency may increase.
* Every write can generate cache work.
* Partial failures require careful handling.

Write-through does not automatically guarantee atomic consistency between independent cache and database systems.

# 🗁 Write-Behind Caching

Write-behind caching updates the cache first and persists changes to the database asynchronously.

```mermaid id="0jplmu"
flowchart TD
    A[Application Write] --> B[Cache]
    B --> C[Return Response]
    B --> D[Background Persistence]
    D --> E[Database]
```

Advantages:

* Lower synchronous write latency.
* Can combine multiple writes.
* Useful for workloads that tolerate delayed persistence.

Disadvantages:

* Data can be lost if the cache fails before persistence.
* Persistence queues may fall behind.
* Recovery and retry logic become more complicated.
* Not suitable for every transactional workload.

Use durable queues, write acknowledgments, and recovery mechanisms when the application depends on asynchronous persistence.

# 🗁 Cache-Throughput and Expiration

A cache should not retain data indefinitely unless the application explicitly requires that behavior.

Time to Live (TTL) defines how long an entry remains valid.

Example using Redis:

```bash
SET product:100 '{"name":"Laptop","price":1200}' EX 300
```

The key expires after 300 seconds.

Inspect the remaining TTL:

```bash
TTL product:100
```

Remove an entry manually:

```bash
DEL product:100
```

TTL helps limit stale data and control memory usage.

Choose expiration values according to:

* Data update frequency.
* Acceptable staleness.
* Cache memory capacity.
* Backend request cost.
* Business requirements.

TTL expiration is generally not an exact scheduling mechanism. Expired entries may be physically removed asynchronously.

# 🗁 Cache Invalidation

Cache invalidation removes or updates cached data when the original data changes.

Consider a product whose price changes.

If the application updates the database but leaves the old cached product intact, users may see an outdated price.

Common invalidation strategies include:

**Time-based expiration**

Allow cached data to expire after a configured duration.

**Explicit deletion**

Delete the corresponding cache key after a successful database update.

**Cache refresh**

Replace the cached value with the new database value.

**Event-driven invalidation**

Publish an event when data changes and allow cache consumers to update or remove affected entries.

Example:

```javascript
async function updateProduct(productId, changes) {
  const product = await database.updateProduct(
    productId,
    changes
  );

  await redis.del(`product:${productId}`);

  return product;
}
```

This example assumes the database update succeeds before the cache is invalidated.

For more complex systems, use durable event delivery or an outbox pattern to avoid missing invalidation events.

# 🗁 Cache Stampede

A cache stampede occurs when many requests simultaneously experience a cache miss for the same key.

All requests then query the database, potentially overwhelming it.

```mermaid id="t73ms4"
flowchart TD
    A[Cache Entry Expires] --> B[Many Concurrent Requests]
    B --> C[Simultaneous Cache Misses]
    C --> D[Database Overload]
    D --> E[High Latency or Failure]
```

Mitigation techniques include:

* Request coalescing.
* Distributed locks.
* Early cache refresh.
* Randomized TTL.
* Background refresh.
* Rate limiting.
* Stale-while-revalidate.

A common strategy is to allow one request to refresh the cache while other requests wait briefly or receive an acceptable stale value.

# 🗁 Cache Penetration

Cache penetration occurs when requests repeatedly query records that do not exist in the underlying database.

For example, an attacker or malfunctioning client may request thousands of nonexistent product IDs.

Mitigation techniques include:

* Short-lived negative caching.
* Input validation.
* Rate limiting.
* Bloom filters for suitable workloads.
* Monitoring repeated missing-record requests.

Negative caching should use an appropriate expiration period because records may be created after the original lookup.

# 🗁 Cache Avalanche

A cache avalanche occurs when many cached entries expire or become unavailable around the same time.

This can create a sudden increase in backend traffic.

Mitigation techniques include:

* Randomized TTL values.
* Gradual cache warming.
* Staggered expiration.
* Backend request throttling.
* High-availability cache configurations.
* Controlled cache refresh.

# 🗁 Cache Consistency

Cached data may differ from the latest database state.

This is known as cache staleness.

Consider:

```text
Database:
  product.price = 100

Cache:
  product.price = 90
```

The application may return the old price until the cache is updated or invalidated.

Choose a consistency strategy based on the business requirements.

| Requirement | Suitable approach |
|---|---|
| Frequently changing public content | Short TTL |
| Product catalog | Cache-aside with invalidation |
| User preferences | Cache-aside or write-through |
| Financial balances | Stronger authoritative reads and carefully controlled caching |
| Static assets | Long-lived CDN caching with versioned filenames |
| Real-time dashboards | Short TTL or event-driven refresh |

Do not treat a cache as the authoritative source for financial or security-sensitive decisions unless the architecture explicitly guarantees the required correctness.

# 🗁 Distributed Caching

A distributed cache is shared across multiple application instances.

```mermaid id="xwqv2h"
flowchart TB
    A[Load Balancer] --> B[Application 1]
    A --> C[Application 2]
    A --> D[Application 3]
    B --> E[Shared Redis Cache]
    C --> E
    D --> E
    E --> F[Database]
```

Advantages:

* Shared cached data.
* Consistent cache access across application instances.
* Reduced duplication of in-memory data.
* Better support for horizontally scaled applications.

Challenges:

* Network latency.
* Cache availability.
* Connection management.
* Data serialization.
* Eviction behavior.
* Cluster configuration.
* Security and access control.

Distributed caching is useful when application instances must share cached information.

# 🗁 Redis as a Cloud Cache

Redis is an in-memory data structure store commonly used for caching and other low-latency workloads.

It supports data structures such as:

* Strings.
* Hashes.
* Lists.
* Sets.
* Sorted sets.
* Streams.
* Bitmaps.
* HyperLogLogs.

Example commands:

```bash
SET user:1001:name "Alex"

GET user:1001:name
```

Store a hash:

```bash
HSET user:1001 name "Alex" email "alex@example.com"

HGETALL user:1001
```

Store a list:

```bash
LPUSH recent:users "user-1001"

LRANGE recent:users 0 9
```

Store a sorted set:

```bash
ZADD leaderboard 950 "player-1"

ZREVRANGE leaderboard 0 9 WITHSCORES
```

Redis can also support distributed locks, rate limiting, session storage, and lightweight messaging patterns. These use cases require additional correctness and operational considerations beyond ordinary caching.

# 🗁 Memcached as a Cloud Cache

Memcached is a distributed in-memory key-value caching system.

It is designed for simple and efficient storage of serialized values.

Example commands:

```text
set product:100 0 300 20
{"name":"Laptop","price":1200}
```

Retrieve a value:

```text
get product:100
```

Memcached is suitable for straightforward object caching where advanced data structures and persistence features are not required.

# 🗁 Managed Cloud Caching Services

Cloud providers offer managed caching platforms.

| Provider | Service | Technology or capability |
|---|---|---|
| AWS | ElastiCache | Managed Redis-compatible and Memcached options |
| AWS | MemoryDB | Durable in-memory database service using Redis OSS-compatible APIs |
| Google Cloud | Memorystore | Managed Redis and other supported caching options |
| Azure | Azure Managed Redis | Managed Redis-based service |
| Azure | Azure Cache for Redis | Legacy managed Redis offering; availability and migration status should be checked |

Service names, supported engines, tiers, and regional availability can change. Verify the current provider documentation before designing a new deployment.

# 🗁 CDN Caching

A Content Delivery Network (CDN) caches content at geographically distributed edge locations.

When a user requests a resource, the CDN may serve it from a nearby edge cache rather than retrieving it from the origin server.

```mermaid id="8t6xv3"
flowchart TB
    A[User] --> B[Nearest CDN Edge]
    B --> C{Cached Content?}
    C -->|Yes| D[Serve Content]
    C -->|No| E[Origin Server]
    E --> F[Populate Edge Cache]
    F --> D
```

CDN caching is commonly used for:

* Images.
* CSS and JavaScript.
* Videos.
* Downloads.
* Public API responses.
* Static website content.

HTTP cache headers influence caching behavior.

Example:

```http
Cache-Control: public, max-age=3600
```

This allows public caching for up to one hour, subject to cache behavior and other applicable directives.

For user-specific or sensitive content, use appropriate private or no-store policies rather than public caching.

# 🗁 HTTP Cache-Control

The `Cache-Control` response header defines caching directives.

Common directives:

| Directive | Meaning |
|---|---|
| `public` | Response may be stored by shared caches |
| `private` | Response is intended for private caches |
| `no-cache` | Stored responses must be revalidated before reuse |
| `no-store` | Do not store the response |
| `max-age` | Maximum freshness lifetime in seconds |
| `s-maxage` | Freshness lifetime for shared caches |
| `must-revalidate` | Revalidate when the response becomes stale |
| `stale-while-revalidate` | Allow stale reuse while revalidation occurs, where supported |

Example:

```http
Cache-Control: public, max-age=300, s-maxage=600
ETag: "product-catalog-v12"
```

An ETag can help caches validate whether a resource has changed.

# 🗁 Application-Level Cache

An application can maintain a local in-memory cache inside each application instance.

Example:

```javascript
const cache = new Map();

async function getConfiguration(key) {
  if (cache.has(key)) {
    return cache.get(key);
  }

  const value = await database.getConfiguration(key);

  cache.set(key, value);

  return value;
}
```

Advantages:

* Very low access latency.
* No network request to a separate cache service.
* Simple implementation.

Disadvantages:

* Cache is not shared across instances.
* Data disappears when the process restarts.
* Memory usage must be controlled.
* Cache invalidation across instances is difficult.

Local caches are suitable for small, frequently accessed data that can tolerate per-instance copies.

# 🗁 Cache Security

Caching introduces security and privacy considerations.

Important practices include:

* Require authentication for distributed cache endpoints.
* Restrict network access.
* Use TLS where supported.
* Apply access controls.
* Avoid storing sensitive information unnecessarily.
* Protect cached user-specific responses from shared-cache exposure.
* Configure appropriate expiration.
* Rotate credentials.
* Monitor access patterns.
* Use encryption options where available.

A cache should not become an uncontrolled secondary data store containing sensitive information.

# 🗁 Monitoring Cache Performance

Monitor cache metrics to evaluate effectiveness and detect problems.

| Metric | Purpose |
|---|---|
| Hit ratio | Measures successful cache lookups |
| Miss ratio | Measures cache lookup failures |
| Latency | Measures cache response time |
| Memory usage | Tracks allocated memory |
| Evictions | Counts removed entries due to memory pressure or policy |
| Expired keys | Tracks entries reaching their TTL |
| Connections | Measures client connections |
| Network throughput | Tracks cache traffic |
| CPU utilization | Identifies processing pressure |
| Error rate | Detects failed cache operations |

Useful operational questions include:

* Is the cache hit ratio improving?
* Are frequently accessed keys being evicted?
* Is the cache becoming a bottleneck?
* Are requests creating too many connections?
* Are backend database queries reduced?
* Is stale data affecting application behavior?

Measure end-to-end application latency rather than optimizing cache metrics in isolation.

# 🗁 Practical Lab: Implement Redis Cache-Aside

Build a simple Node.js application that retrieves product data using Redis.

**Requirements**

* Node.js.
* Redis or a compatible managed Redis service.
* A database or mock data source.
* A Redis client library.

Install dependencies:

```bash
npm init -y
npm install redis
```

Create `cache.js`:

```javascript
const { createClient } = require("redis");

const redis = createClient({
  url: process.env.REDIS_URL || "redis://localhost:6379"
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

async function connectCache() {
  if (!redis.isOpen) {
    await redis.connect();
  }
}

module.exports = {
  redis,
  connectCache
};
```

Create `products.js`:

```javascript
const { redis, connectCache } = require("./cache");

const products = new Map([
  ["100", {
    id: "100",
    name: "Laptop",
    price: 1200
  }],
  ["200", {
    id: "200",
    name: "Keyboard",
    price: 75
  }]
]);

async function getProduct(productId) {
  await connectCache();

  const key = `product:${productId}`;

  const cached = await redis.get(key);

  if (cached !== null) {
    console.log("Cache hit");
    return JSON.parse(cached);
  }

  console.log("Cache miss");

  const product = products.get(productId);

  if (!product) {
    return null;
  }

  await redis.set(
    key,
    JSON.stringify(product),
    { EX: 300 }
  );

  return product;
}

async function updateProduct(productId, changes) {
  await connectCache();

  const current = products.get(productId);

  if (!current) {
    return null;
  }

  const updated = {
    ...current,
    ...changes
  };

  products.set(productId, updated);

  await redis.del(`product:${productId}`);

  return updated;
}

module.exports = {
  getProduct,
  updateProduct
};
```

Create `index.js`:

```javascript
const {
  getProduct,
  updateProduct
} = require("./products");

async function main() {
  console.log(await getProduct("100"));
  console.log(await getProduct("100"));

  console.log(
    await updateProduct("100", {
      price: 1100
    })
  );

  console.log(await getProduct("100"));
}

main().catch(console.error);
```

Run Redis locally:

```bash
docker run -d \
  --name redis-cache \
  -p 6379:6379 \
  redis:latest
```

Run the application:

```bash
node index.js
```

Expected behavior:

```text
Cache miss
{ id: '100', name: 'Laptop', price: 1200 }

Cache hit
{ id: '100', name: 'Laptop', price: 1200 }

{ id: '100', name: 'Laptop', price: 1100 }

Cache miss
{ id: '100', name: 'Laptop', price: 1100 }
```

The example uses an in-memory JavaScript map as a mock database. It demonstrates cache-aside behavior and invalidation; production applications should use a persistent database and a managed secrets and connection configuration.

**Lab tasks**

1. Set different TTL values for different product categories.
2. Implement negative caching for nonexistent products.
3. Add request coalescing to reduce simultaneous cache misses.
4. Measure cache hit and miss counts.
5. Add error handling for cache unavailability.
6. Compare response latency with and without caching.
7. Implement a background cache refresh strategy.

**Expected outcome**

A working cache-aside implementation that demonstrates cache hits, misses, expiration, and invalidation.

# 🗁 Common Caching Mistakes

**Caching everything**

Caching data that is rarely accessed can waste memory and increase complexity.

**Using excessive TTL values**

Long expiration periods can cause stale information to remain available.

**Ignoring invalidation**

Updating the database without managing cached copies can produce incorrect application responses.

**Treating the cache as the source of truth**

A volatile cache should not replace persistent storage unless the chosen service explicitly provides the required durability guarantees.

**Ignoring cache stampedes**

Concurrent cache misses can overload the database.

**Using shared caches for private responses**

Incorrect HTTP cache headers can expose user-specific information.

**Ignoring memory pressure**

Evictions and memory exhaustion can reduce cache effectiveness.

# 🗁 Best Practices

* Cache frequently accessed and expensive-to-retrieve data.
* Select cache patterns according to workload requirements.
* Define TTL values based on acceptable staleness.
* Implement deliberate cache invalidation.
* Monitor hit ratio, latency, memory, and evictions.
* Protect against cache stampedes.
* Use distributed caches when application instances must share state.
* Apply appropriate HTTP cache directives.
* Keep sensitive data out of public caches.
* Treat the persistent database as the authoritative source where appropriate.
* Test application behavior when the cache becomes unavailable.
* Benchmark end-to-end performance before and after introducing caching.

# 🗁 Knowledge Check

1. What is cloud caching?
2. What is the difference between a cache hit and a cache miss?
3. How is the cache hit ratio calculated?
4. What is the cache-aside pattern?
5. How does read-through caching differ from cache-aside?
6. What are the differences between write-through and write-behind caching?
7. Why is cache invalidation important?
8. What is a cache stampede?
9. What causes cache penetration?
10. What is the purpose of TTL?
11. How does a CDN reduce latency?
12. What is the difference between local and distributed caching?
13. Why should sensitive responses use appropriate HTTP cache directives?
14. Which cache metrics should be monitored?

# 🗁 Key Takeaways

* Cloud caching stores frequently accessed data in faster storage layers.
* Caching reduces latency, database workload, and infrastructure consumption.
* Cache-aside, read-through, write-through, and write-behind are common caching patterns.
* TTL and invalidation control cached-data freshness.
* Cache stampedes, penetration, and avalanches can create backend performance problems.
* Redis and Memcached are common in-memory caching technologies.
* CDN caching improves content delivery by serving data from distributed edge locations.
* Distributed caching supports horizontally scaled application architectures.
* Security, consistency, and monitoring are essential parts of cache design.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Amazon ElastiCache Documentation](https://docs.aws.amazon.com/elasticache/)
* [Amazon MemoryDB Documentation](https://docs.aws.amazon.com/memorydb/)
* [Google Cloud Memorystore Documentation](https://cloud.google.com/memorystore/docs)
* [Azure Managed Redis Documentation](https://learn.microsoft.com/azure/redis/)
* [MDN HTTP Caching](https://developer.mozilla.org/docs/Web/HTTP/Caching)
* [Cloudflare CDN Caching](https://developers.cloudflare.com/cache/)
