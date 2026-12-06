# Caching Fundamentals

Caching fundamentals cover the core concepts, mechanisms, design considerations, and performance characteristics of caching systems.

Caching is one of the most important techniques for improving application performance and reducing infrastructure workload.

A well-designed cache can significantly reduce database queries, network communication, repeated computations, and response latency.

However, caching introduces additional concerns involving data freshness, consistency, memory management, and invalidation.

Understanding these fundamentals is essential before implementing specific caching strategies.

# 🗁 Cache Architecture

A cache is an intermediate storage layer between an application and its original data source.

It stores selected data so that subsequent requests can retrieve it without repeating the original operation.

A typical architecture looks like this:

```mermaid
flowchart TD
    A["Client"] --> B["Application"]
    B --> C["Cache Layer"]
    C --> D{"Cache Hit?"}
    D -->|Yes| E["Return Cached Data"]
    D -->|No| F["Original Data Source"]
    F --> G["Store Result in Cache"]
    G --> H["Return Data"]
```

The cache may exist inside the application process, on a separate server, or across geographically distributed infrastructure.

# 🗁 Cache Entry

A cache entry is an individual item stored in a cache.

A typical cache entry contains:

* Key.
* Value.
* Creation timestamp.
* Expiration information.
* Optional metadata.

Example:

```json
{
  "key": "user:101",
  "value": {
    "id": 101,
    "name": "John",
    "role": "admin"
  },
  "createdAt": "2026-12-02T08:00:00Z",
  "ttl": 300
}
```

The key identifies the cached item, while the value contains the stored data.

Metadata may be maintained by the caching system rather than embedded in the value.

# 🗁 Cache Key

A cache key uniquely identifies a cached entry.

A good key design helps applications retrieve the correct data efficiently.

Examples:

```text
user:101
product:5001
category:electronics
session:abc123
order:9001
```

For more complex queries, keys may include multiple parameters:

```text
products:category:electronics:page:1:limit:20
```

Cache key design should consider:

* Uniqueness.
* Predictability.
* Naming conventions.
* Query parameters.
* Tenant or user boundaries.
* Versioning requirements.
* Data ownership.

Avoid using ambiguous keys that may cause unrelated requests to retrieve the same cached value.

# 🗁 Cache Value

A cache value contains the data associated with a cache key.

Values may be stored as:

* Strings.
* Numbers.
* JSON objects.
* Serialized objects.
* Binary data.
* Application-specific data structures.

Example:

```javascript
const user = {
  id: 101,
  name: "John",
  email: "john@example.com"
};

await cache.set(
  "user:101",
  JSON.stringify(user)
);
```

The value format depends on the caching technology and application requirements.

# 🗁 Cache Hit

A cache hit occurs when a requested entry exists in the cache and can be used.

Example:

```javascript
const value = await cache.get("product:5001");

if (value !== null) {
  return JSON.parse(value);
}
```

Cache hits avoid unnecessary access to the original data source.

# 🗁 Cache Miss

A cache miss occurs when the requested entry is unavailable.

Common reasons include:

* The key has never been stored.
* The entry has expired.
* The entry was evicted.
* The entry was explicitly deleted.
* The cache was restarted or cleared.
* The request generated a different cache key.

Example:

```javascript
let product = await cache.get("product:5001");

if (product === null) {
  product = await database.getProduct(5001);

  await cache.set(
    "product:5001",
    JSON.stringify(product)
  );
}

return product;
```

Applications should treat cache misses as a normal condition rather than an exceptional failure.

# 🗁 Cache Hit Ratio

The cache hit ratio indicates how frequently requested entries are available in the cache.

\[
\text{Hit Ratio} =
\frac{\text{Hits}}{\text{Hits}+\text{Misses}}
\times 100
\]

Example:

* Hits: 9,000.
* Misses: 1,000.
* Total requests: 10,000.

\[
\text{Hit Ratio} =
\frac{9000}{10000}\times100
=90\%
\]

A 90% hit ratio means that nine out of every ten cache lookups are served from the cache.

A high hit ratio is not automatically proof of an effective caching design. Cache latency, correctness, memory usage, and the cost of the underlying operation also matter.

# 🗁 Cache Miss Ratio

The cache miss ratio represents the percentage of requests that cannot be served from the cache.

\[
\text{Miss Ratio} =
\frac{\text{Misses}}{\text{Total Requests}}
\times 100
\]

The hit ratio and miss ratio are complementary:

\[
\text{Hit Ratio}+\text{Miss Ratio}=100\%
\]

A high miss ratio may indicate poor key design, low data reuse, an unsuitable expiration policy, or insufficient cache capacity.

# 🗁 Cache Latency

Cache latency is the time required to retrieve or store data in a cache.

It is usually lower than the latency of retrieving equivalent data from a remote database or external service, but this depends on the architecture.

Common factors affecting cache latency include:

* Network distance.
* Serialization and deserialization.
* Cache server workload.
* Memory access.
* Connection overhead.
* Data size.
* Concurrent requests.

Useful latency measurements include:

* Average latency.
* Median latency.
* P95 latency.
* P99 latency.
* Maximum observed latency.

Tail latency is especially important because a small number of slow cache operations can affect overall application response times.

# 🗁 Cache Capacity

Cache capacity defines how much data a cache can store.

Capacity may be measured in:

* Bytes.
* Megabytes.
* Gigabytes.
* Number of entries.
* Allocated memory.

A cache with limited capacity must decide which entries to remove when new entries are added.

This process is called cache eviction.

Capacity planning should account for:

* Average entry size.
* Number of unique keys.
* Expected traffic.
* Memory overhead.
* Data expiration.
* Growth over time.

# 🗁 Cache Eviction

Cache eviction removes entries from a cache to free resources.

Eviction may occur because of:

* Memory limits.
* Entry-count limits.
* Expiration policies.
* Explicit administrative actions.
* Cache maintenance.

Common eviction policies include:

| Policy | Description |
|---|---|
| LRU | Removes the least recently used entry |
| LFU | Removes the least frequently used entry |
| FIFO | Removes the oldest inserted entry |
| Random | Removes a randomly selected entry |
| TTL-Based | Removes entries after their expiration time |

Different caching systems support different eviction policies.

# 🗁 Cache Expiration

Cache expiration determines how long an entry remains valid.

A common approach is Time to Live (TTL).

For example, a cache entry with a TTL of 300 seconds becomes expired after five minutes.

```javascript
await cache.set(
  "product:5001",
  JSON.stringify(product),
  { EX: 300 }
);
```

Expiration is useful for controlling data freshness and limiting the lifetime of cached entries.

The appropriate expiration period depends on how frequently the underlying data changes and how much staleness the application can tolerate.

# 🗁 Cache Invalidation

Cache invalidation removes or updates cached data when the original data changes.

For example, if a product's price changes in the database, its cached representation may no longer be correct.

The application must ensure that future requests do not continue returning an outdated price beyond the accepted freshness period.

Common invalidation techniques include:

* Deleting the affected cache entry.
* Updating the cached value.
* Using short expiration periods.
* Publishing invalidation events.
* Using versioned cache keys.

Cache invalidation is one of the most challenging aspects of caching because multiple copies of data may exist across different application instances and cache layers.

# 🗁 Cache Consistency

Cache consistency describes how accurately cached data reflects changes in its original data source.

Consider a database record containing:

```json
{
  "id": 101,
  "name": "John"
}
```

The application updates the database:

```json
{
  "id": 101,
  "name": "Jonathan"
}
```

If the cache still contains the previous value, a subsequent request may return outdated information.

This creates a consistency problem.

Common approaches include:

* Synchronous cache updates.
* Cache deletion after database updates.
* Event-driven invalidation.
* Short TTL values.
* Version-based cache keys.
* Explicit consistency guarantees.

The correct approach depends on application requirements.

# 🗁 Cache Freshness

Cache freshness describes how current a cached value is compared with the authoritative data source.

Some data can tolerate temporary staleness.

Examples:

* Product descriptions.
* Public content.
* Frequently accessed reference data.
* Recommendation results.

Other data may require stronger freshness guarantees.

Examples:

* Account balances.
* Payment status.
* Inventory reservations.
* Financial transaction results.

The caching policy should reflect the business impact of stale data.

# 🗁 Cache Stampede

A cache stampede occurs when many requests attempt to regenerate the same cached entry simultaneously after it expires or becomes unavailable.

Example:

1. A popular cache entry expires.
2. Hundreds of requests arrive.
3. Every request detects a cache miss.
4. Every request queries the database.
5. The database experiences a sudden workload spike.

```mermaid
flowchart TD
    A["Popular Cache Entry Expires"] --> B["Many Concurrent Requests"]
    B --> C["Cache Miss"]
    C --> D["Multiple Database Queries"]
    D --> E["Database Overload"]
```

Possible prevention techniques include:

* Request coalescing.
* Distributed locks.
* Background refresh.
* Randomized expiration.
* Stale-while-revalidate.
* Controlled cache regeneration.

# 🗁 Cache Penetration

Cache penetration occurs when requests repeatedly target data that does not exist in the original data source.

For example, an attacker or faulty client may repeatedly request nonexistent product identifiers.

If these requests always result in cache misses, the database may receive unnecessary queries.

Common mitigation techniques include:

* Negative caching.
* Input validation.
* Bloom filters.
* Request rate limiting.
* Query restrictions.

Negative caching stores information about a nonexistent result for a limited period.

# 🗁 Cache Avalanche

A cache avalanche occurs when many cache entries expire or become unavailable at approximately the same time.

The resulting cache misses can overwhelm the original data source.

For example, thousands of entries may have been created with exactly the same TTL.

When they expire together, the application suddenly generates a large number of database queries.

Possible mitigation techniques include:

* Randomized TTL values.
* Gradual cache warming.
* Multiple cache layers.
* Controlled background refresh.
* Rate limiting.
* Database capacity planning.

# 🗁 Cache Warm-Up

Cache warm-up is the process of populating a cache before normal traffic requires the data.

It can happen:

* During application startup.
* Before a planned traffic event.
* After a cache restart.
* During a deployment.
* Through scheduled background jobs.

Example:

```javascript
async function warmProductCache() {
  const products = await database.getPopularProducts();

  for (const product of products) {
    await cache.set(
      `product:${product.id}`,
      JSON.stringify(product)
    );
  }
}
```

Cache warm-up can reduce initial cache misses, but it should be controlled to avoid overwhelming the database during startup.

# 🗁 Cache-Aside Overview

Cache-aside is a common caching strategy in which the application manages cache reads and writes.

The application checks the cache first.

If data is missing, it retrieves the data from the original source and stores it in the cache.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant D as Database

    A->>C: Read Key
    alt Cache Hit
        C-->>A: Cached Value
    else Cache Miss
        C-->>A: Missing
        A->>D: Read Data
        D-->>A: Result
        A->>C: Store Result
    end
```

Cache-aside is widely used because it gives the application direct control over cache access and population.

# 🗁 Cache Observability

Cache observability helps developers understand cache performance and behavior.

Important metrics include:

| Metric | Purpose |
|---|---|
| Hit Count | Number of successful cache lookups |
| Miss Count | Number of unsuccessful cache lookups |
| Hit Ratio | Percentage of cache hits |
| Cache Latency | Time spent accessing the cache |
| Memory Usage | Amount of cache memory consumed |
| Eviction Count | Number of entries removed |
| Expiration Count | Number of expired entries |
| Connection Errors | Cache connectivity problems |
| Cache Throughput | Number of operations per second |

Monitoring should also consider the performance of the original data source.

A cache may have a high hit ratio but still fail to provide meaningful benefits if cache operations are slow or the cached values are too expensive to maintain.

# 🗁 Caching Best Practices

* Identify frequently accessed data.
* Use consistent cache-key naming.
* Define suitable expiration policies.
* Choose an appropriate cache capacity.
* Monitor cache hit and miss ratios.
* Design invalidation carefully.
* Understand consistency requirements.
* Protect against cache stampedes.
* Use negative caching where appropriate.
* Avoid caching unnecessary or oversized data.
* Secure sensitive cached information.
* Test behavior when the cache is unavailable.
* Measure performance before and after introducing caching.

# 🗁 Summary

Caching fundamentals provide the foundation for designing efficient caching systems.

Important concepts include:

* Cache entries, keys, and values.
* Cache hits and misses.
* Hit and miss ratios.
* Cache latency and capacity.
* Eviction and expiration.
* Cache invalidation and consistency.
* Cache freshness.
* Cache stampedes, penetration, and avalanches.
* Cache warm-up.
* Cache observability.

Understanding these concepts helps developers choose appropriate caching strategies while balancing performance, data freshness, consistency, and resource consumption.
