# Caching Basics

Caching is a technique that stores frequently accessed or computationally expensive data in a temporary storage layer so that future requests can retrieve it faster.

Instead of repeatedly accessing the original data source, an application checks whether the requested information is already available in the cache.

If the data exists, the application returns the cached value. Otherwise, it retrieves the data from the original source and may store it in the cache for future requests.

For example, an API might retrieve product information from PostgreSQL:

```text
Client
  |
  v
API Server
  |
  v
PostgreSQL
  |
  v
Product Information
```

If many clients request the same product, repeatedly querying PostgreSQL creates unnecessary database workload.

With caching:

```text
Client
  |
  v
API Server
  |
  v
Cache
  |
  +---- Cache Hit ----> Return Cached Data
  |
  +---- Cache Miss ---> PostgreSQL
                            |
                            v
                       Store in Cache
                            |
                            v
                       Return Data
```

The cache acts as a faster access layer between the application and the original data source.

# 🗁 Why Caching Is Important

Caching improves application performance by reducing repeated work.

Consider an application that retrieves a product from a database. A database query might take several milliseconds, while retrieving the same value from an in-memory cache may take considerably less time.

Caching can provide several benefits:

* Faster API responses.
* Fewer database queries.
* Reduced database CPU and memory usage.
* Lower infrastructure costs.
* Reduced requests to external services.
* Better handling of high traffic.
* Improved application scalability.
* Reduced repeated computation.

Caching is especially useful when the same data is requested frequently but does not change on every request.

# 🗁 How Caching Works

A typical cache lookup follows a simple process:

* The client sends a request.
* The application generates a cache key.
* The application checks the cache for that key.
* If the key exists, the application retrieves the cached value.
* If the key does not exist, the application accesses the original data source.
* The application stores the retrieved value in the cache.
* The application returns the result to the client.

Example:

```text
Request: GET /products/100

Cache Lookup:
    product:100

If Found:
    Return cached product

If Not Found:
    Query database
    Store product in cache
    Return product
```

This common approach is called the Cache-Aside pattern, which is covered in the cache-strategies document.

# 🗁 Cache Hit

A cache hit occurs when the requested data is already available in the cache.

Example:

```text
Application
    |
    v
Cache: product:100
    |
    v
Product Found
    |
    v
Return Cached Product
```

A cache hit avoids accessing the original data source.

A higher cache hit rate generally means that more requests are being served from the cache.

However, a high hit rate does not automatically mean the caching system is well designed. Cached data must also be correct and useful.

# 🗁 Cache Miss

A cache miss occurs when the requested data is not available in the cache.

Possible reasons include:

* The data has never been cached.
* The cache entry has expired.
* The entry was explicitly deleted.
* The cache was restarted or cleared.
* The cache evicted the entry because of memory pressure.
* The requested cache key is incorrect.

Example:

```text
Application
    |
    v
Cache: product:100
    |
    v
Product Not Found
    |
    v
Query Database
    |
    v
Store Result in Cache
    |
    v
Return Product
```

Cache misses are expected. A caching system does not need to contain every possible record.

# 🗁 Cache Key

A cache key uniquely identifies a cached value.

Applications use keys to store and retrieve information.

Examples:

```text
user:1
user:2
product:100
product:101
order:500
category:electronics
```

A good cache key should be:

* Unique for the intended data.
* Consistent across requests.
* Easy to understand.
* Efficient to generate.
* Specific enough to avoid collisions.

For example, using only `user` as a cache key would be incorrect if the application caches multiple users.

Instead:

```text
user:1
user:2
user:3
```

For queries involving filters or pagination, include relevant query parameters in the key.

```text
products:category:electronics:page:1
products:category:electronics:page:2
```

The key must represent every input that can change the result.

For sensitive or multi-tenant data, include the appropriate tenant or authorization context in the cache key, and ensure that authorization is still enforced.

# 🗁 Cache Value

A cache value is the data stored under a cache key.

Example:

```json
{
  "id": 100,
  "name": "Mechanical Keyboard",
  "price": 75,
  "category": "electronics"
}
```

The corresponding cache entry might be:

```text
Key:
product:100

Value:
{
  "id": 100,
  "name": "Mechanical Keyboard",
  "price": 75,
  "category": "electronics"
}
```

Values can represent:

* Strings.
* Numbers.
* Serialized objects.
* JSON documents.
* Database query results.
* Computed values.
* API responses.

The cache system determines which data types it supports and how values must be encoded.

For example, Redis supports strings, hashes, lists, sets, sorted sets, and other data structures.

# 🗁 Time to Live (TTL)

TTL stands for Time to Live.

It defines how long a cache entry remains valid before it expires.

Example:

```text
Key: product:100
Value: Product Data
TTL: 300 seconds
```

The entry expires after five minutes.

TTL helps prevent cached information from remaining available indefinitely.

Different types of data may require different expiration periods.

| Data | Example TTL |
| --- | ---: |
| Product information | 5 minutes |
| Category list | 10 minutes |
| User profile | 2 minutes |
| Exchange rates | 1 minute |
| Static configuration | 1 hour |
| Temporary verification data | Application-defined |

These are illustrative values, not universal recommendations. Choose TTL according to data freshness requirements and update frequency.

TTL is covered in detail in the dedicated TTL document.

# 🗁 Cache Expiration

Cache expiration is the process of making cached data unavailable after its validity period ends.

Suppose an application caches product information for five minutes.

```text
00:00 - Product cached
00:01 - Cache hit
00:02 - Cache hit
00:03 - Cache hit
00:04 - Cache hit
00:05 - Cache entry expires
00:06 - Cache miss
```

After expiration, the application retrieves fresh information from the original data source.

Expiration can be implemented through:

* Time-based expiration.
* Explicit deletion.
* Cache refresh.
* Version-based keys.

Expiration and invalidation are related but different concepts. Expiration is usually triggered by time, while invalidation can happen immediately when the underlying data changes.

# 🗁 Cache Eviction

Cache eviction is the process of removing entries to free memory or enforce storage limits.

Unlike expiration, eviction does not necessarily mean that an entry has reached its TTL.

A cache may evict entries when memory becomes limited.

Common eviction policies include:

**LRU (Least Recently Used)**

Removes entries that have not been accessed recently.

**LFU (Least Frequently Used)**

Removes entries that are accessed less frequently.

**FIFO (First In, First Out)**

Removes entries according to insertion order.

**Random Eviction**

Removes randomly selected entries.

**TTL-Based Eviction**

Removes entries based on expiration.

Different cache systems implement different eviction policies. The correct choice depends on the workload and the importance of retaining frequently accessed data.

# 🗁 Cache Hit Rate

Cache hit rate measures how frequently requested data is found in the cache.

Formula:

\[
\text{Hit Rate} =
\frac{\text{Cache Hits}}
{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

Example:

```text
Total Requests: 1,000

Cache Hits: 800

Cache Misses: 200

Hit Rate: 80%
```

Calculation:

\[
\frac{800}{800+200}\times100=80\%
\]

A higher hit rate generally indicates that the cache is serving a larger proportion of requests.

However, cache hit rate should be evaluated alongside latency, database load, memory usage, and data freshness.

# 🗁 Cache Miss Rate

Cache miss rate measures how frequently requested data is not found in the cache.

Formula:

\[
\text{Miss Rate} =
\frac{\text{Cache Misses}}
{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

Example:

```text
Total Requests: 1,000

Cache Hits: 800

Cache Misses: 200

Miss Rate: 20%
```

Calculation:

\[
\frac{200}{1000}\times100=20\%
\]

Hit rate and miss rate should total 100% when measured over the same requests.

# 🗁 Cache Latency

Cache latency is the time required to retrieve or store information in a cache.

Different caching layers have different performance characteristics.

For example:

| Storage | Typical Access Characteristics |
| --- | --- |
| CPU Cache | Extremely low latency |
| Application Memory | Very low latency |
| Local Disk | Higher latency than memory |
| Remote Redis | Includes network latency |
| Database | Depends on query and workload |
| External API | Depends on network and remote service |

These are general comparisons, not fixed performance guarantees.

The actual latency depends on hardware, network conditions, serialization, data size, and workload.

# 🗁 Cache Consistency

Cache consistency describes how closely cached data reflects the current state of the original data source.

Suppose a product has a price of `$75`.

The application caches that value:

```text
Database:
Product Price = $75

Cache:
Product Price = $75
```

Later, an administrator changes the price:

```text
Database:
Product Price = $90

Cache:
Product Price = $75
```

The cache now contains stale data.

This is a cache consistency problem.

Possible solutions include:

* Explicit cache invalidation.
* Updating cached values after database writes.
* Shorter TTL values.
* Event-driven invalidation.
* Versioned cache keys.
* Avoiding caching data that requires immediate consistency.

Caching often introduces a trade-off between performance and freshness.

# 🗁 Cache Invalidation

Cache invalidation removes or refreshes cached information when the original data changes.

For example, after updating a product:

```text
Update Product in Database
          |
          v
Invalidate product:100
          |
          v
Next Request
          |
          v
Cache Miss
          |
          v
Retrieve Updated Product
          |
          v
Store New Cache Value
```

Invalidation helps prevent applications from repeatedly returning outdated information.

Common strategies include:

* Delete the affected key.
* Update the cached value.
* Expire the entry.
* Publish an invalidation event.
* Use versioned cache keys.

Cache invalidation receives detailed coverage in its own document.

# 🗁 Cache Stampede

A cache stampede occurs when many requests attempt to retrieve the same missing or expired value simultaneously.

Suppose a popular product cache entry expires.

```text
Request 1 ----+
Request 2 ----+
Request 3 ----+----> Cache Miss
Request 4 ----+          |
Request 5 ----+          v
                       Database
```

Instead of one database query, many requests execute the same expensive query.

This can overload the database.

Common prevention techniques include:

* Request coalescing.
* Distributed locking.
* Early cache refresh.
* TTL jitter.
* Background refresh.
* Serving stale data temporarily where appropriate.

# 🗁 Cache Penetration

Cache penetration occurs when repeated requests for data that does not exist bypass the cache and repeatedly reach the original data source.

Example:

```text
GET /users/999999

Cache:
Not Found

Database:
Not Found
```

If attackers or clients repeatedly request nonexistent identifiers, the database may receive unnecessary queries.

Possible solutions include:

* Short-lived negative caching.
* Input validation.
* Rate limiting.
* Bloom filters for suitable workloads.
* Rejecting obviously invalid identifiers.

Negative caching stores information that a requested record does not exist.

For example:

```text
Key: user:999999
Value: NOT_FOUND
TTL: 30 seconds
```

The application must distinguish a negative cache entry from a cache miss.

# 🗁 Cache Avalanche

A cache avalanche occurs when many cached entries expire or become unavailable around the same time.

The application suddenly receives many cache misses.

```text
Cache Entries Expire
        |
        v
Large Number of Cache Misses
        |
        v
Increased Database Queries
        |
        v
Database Overload
```

Prevention techniques include:

* Adding random variation to TTL values.
* Refreshing entries gradually.
* Using cache warming.
* Scaling the database appropriately.
* Implementing request throttling.
* Using fallback mechanisms.

# 🗁 Cache Warming

Cache warming is the process of populating a cache before requests require the data.

For example, an online store may preload popular product categories when the application starts.

```text
Application Starts
       |
       v
Identify Popular Data
       |
       v
Query Database
       |
       v
Populate Cache
       |
       v
Accept User Requests
```

Cache warming can reduce initial cache misses after deployments, restarts, or cache failures.

However, preloading too much data can waste memory and increase startup time.

Warm only data that is likely to be requested.

# 🗁 Cache-Aside Fundamentals

Cache-Aside is a caching strategy in which the application manages cache reads and writes.

The application checks the cache first.

If the data is missing, it retrieves the information from the original data source and stores it in the cache.

```typescript
async function getProduct(id: number) {
  const key = `product:${id}`;

  const cached = await cache.get(key);

  if (cached) {
    return JSON.parse(cached);
  }

  const product = await database.product.findUnique({
    where: { id },
  });

  if (!product) {
    return null;
  }

  await cache.set(
    key,
    JSON.stringify(product),
    "EX",
    300
  );

  return product;
}
```

This example illustrates the basic workflow. Production implementations should also handle cache failures, serialization, negative caching, and invalidation.

The complete strategy is covered in the cache-strategies document.

# 🗁 Choosing What to Cache

Not every piece of data should be cached.

Good caching candidates include:

* Frequently accessed product information.
* Public configuration.
* Category lists.
* Reference data.
* Expensive database query results.
* Computed statistics.
* External API responses.
* Frequently requested read-only content.

Poor caching candidates may include:

* Highly volatile data.
* Information requiring immediate consistency.
* Large values with very low reuse.
* Sensitive data without suitable protection.
* Data that is inexpensive to retrieve.

Before introducing caching, consider:

* How frequently is the data requested?
* How expensive is it to retrieve?
* How frequently does it change?
* How stale can the data become?
* How much memory will it consume?
* How will it be invalidated?

# 🗁 Cache Security Considerations

Caching can introduce security vulnerabilities if access controls and data isolation are not considered.

Important practices include:

* Avoid caching sensitive information unnecessarily.
* Include tenant context in multi-tenant cache keys.
* Do not assume cache access replaces authorization.
* Restrict access to distributed cache services.
* Use authentication and network restrictions.
* Encrypt connections when required.
* Avoid storing passwords or private keys in ordinary cache entries.
* Protect cached session and authentication data.
* Apply appropriate expiration policies.
* Prevent cache poisoning through untrusted input.

A cache must not allow one user's data to be returned to another user because of an incorrect cache key.

# 🗁 Cache Monitoring

Monitoring helps determine whether caching is actually improving application performance.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Hit Rate | Percentage of requests served from cache |
| Miss Rate | Percentage of requests not found in cache |
| Cache Latency | Time spent retrieving cached values |
| Memory Usage | Amount of cache memory consumed |
| Eviction Count | Number of entries removed |
| Expiration Count | Number of expired entries |
| Connection Count | Number of active cache connections |
| Error Rate | Frequency of cache operation failures |

Also monitor database query volume and application response times.

A high cache hit rate is useful, but the ultimate objective is better application performance and reliability.

# 🗁 Common Caching Mistakes

**Caching Everything**

Caching data without considering its access frequency or update behavior can waste memory.

**Using Poor Cache Keys**

Incomplete keys can return incorrect results, especially when requests have different filters or tenant contexts.

**Ignoring Invalidation**

Cached values may remain outdated after database updates.

**Using Excessively Long TTL Values**

Long expiration periods may cause applications to serve stale data.

**Using Excessively Short TTL Values**

Very short TTL values can produce frequent cache misses and unnecessary database queries.

**Ignoring Cache Failures**

Applications should have a deliberate strategy for cache outages.

**Caching Sensitive Data Carelessly**

Cached information still requires appropriate access control and protection.

**Measuring Only Hit Rate**

A high hit rate does not necessarily mean the cache is reducing overall latency or infrastructure costs.

# 🗁 Best Practices

* Cache frequently requested and expensive-to-retrieve data.
* Use consistent and meaningful cache keys.
* Configure TTL according to data freshness requirements.
* Design cache invalidation before introducing caching.
* Monitor hit rate, miss rate, latency, and memory usage.
* Handle cache failures gracefully.
* Prevent cache stampedes.
* Use TTL jitter where synchronized expiration is a concern.
* Apply negative caching where appropriate.
* Avoid caching unnecessary sensitive information.
* Consider multi-tenant isolation in cache keys.
* Measure actual performance improvements.
* Keep cache responsibilities separate from business logic where practical.

# 🗁 Practical Exercises

* Create an in-memory cache using JavaScript `Map`.
* Implement a cache lookup with hit and miss handling.
* Design cache keys for users, products, and orders.
* Implement TTL-based expiration in a simple in-memory cache.
* Calculate cache hit and miss rates from sample request data.
* Compare database query performance with and without caching.
* Implement negative caching for nonexistent users.
* Simulate a cache stampede using concurrent requests.
* Add random TTL variation to cache entries.
* Design a cache invalidation strategy for product updates.
* Identify which endpoints in an existing API would benefit from caching.
* Design a monitoring dashboard for cache performance.

# 🗁 Key Takeaways

* Caching stores reusable data in a faster storage layer.
* A cache hit means the requested value exists in the cache.
* A cache miss means the application must retrieve the value elsewhere.
* Cache keys identify stored values.
* TTL controls how long cached entries remain valid.
* Eviction removes entries to manage cache capacity.
* Cache hit rate and miss rate help evaluate cache behavior.
* Cache consistency determines how closely cached data reflects the original source.
* Cache invalidation removes or refreshes outdated data.
* Cache stampedes, penetration, and avalanches can increase database workload.
* Cache warming preloads frequently requested data.
* Cache security must account for authorization, tenant isolation, and sensitive information.
* Effective caching requires balancing performance, memory usage, and data freshness.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/)
* [Redis Data Types](https://redis.io/docs/latest/develop/data-types/)
* [MDN — HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
* [AWS — Caching Best Practices](https://aws.amazon.com/caching/)
* [Google Cloud — Memorystore Documentation](https://cloud.google.com/memorystore/docs)
