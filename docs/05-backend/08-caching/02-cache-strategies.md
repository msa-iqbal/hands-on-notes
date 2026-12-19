# Cache Strategies

Cache strategies define how an application reads, writes, updates, and removes cached data.

A caching strategy determines how the cache interacts with the original data source, such as a database, API, or external service.

Choosing the right strategy affects:

* Application performance.
* Database workload.
* Data consistency.
* Cache freshness.
* Application availability.
* Infrastructure complexity.

Different workloads require different caching strategies. A read-heavy application may benefit from a different approach than a system that frequently updates data.

# 🗁 Cache-Aside (Lazy Loading)

Cache-Aside is one of the most common caching strategies.

The application manages the cache directly. It first checks the cache and retrieves data from the original source only when the cache does not contain the requested value.

**How It Works**

* The application receives a request.
* It checks the cache.
* If the data exists, it returns the cached value.
* If the data is missing, it queries the original data source.
* It stores the retrieved data in the cache.
* It returns the result.

```text
        Client Request
              |
              v
        Application
              |
              v
         Check Cache
              |
       +------+------+
       |             |
    Cache Hit     Cache Miss
       |             |
       v             v
  Return Data    Query Database
                     |
                     v
                 Store Cache
                     |
                     v
                 Return Data
```

**Node.js Example**

```typescript
async function getProduct(id: number) {
  const key = `product:${id}`;

  const cached = await redis.get(key);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await database.product.findUnique({
    where: { id },
  });

  if (!product) {
    return null;
  }

  await redis.set(
    key,
    JSON.stringify(product),
    "EX",
    300
  );

  return product;
}
```

**Advantages**

* Simple to implement.
* Cache contains only data that has been requested.
* Cache failures can often be handled by falling back to the database.
* Works well for read-heavy applications.
* The application controls cache behavior.

**Disadvantages**

* The first request experiences a cache miss.
* Cached data may become stale.
* Application code must manage cache reads and writes.
* Concurrent cache misses can cause a cache stampede.

**Best Use Cases**

* Product catalogs.
* User profiles.
* Blog articles.
* Frequently accessed database records.
* Read-heavy REST APIs.

# 🗁 Read-Through Caching

In Read-Through caching, the application reads data through the cache layer.

The cache is responsible for retrieving missing data from the original data source and populating itself.

The application does not explicitly implement the cache-miss retrieval logic.

**How It Works**

* The application requests a value from the cache.
* The cache checks whether the value exists.
* If it exists, the cache returns it.
* If it does not exist, the cache retrieves it from the configured data source.
* The cache stores the retrieved value.
* The cache returns the value to the application.

```text
       Client Request
             |
             v
        Application
             |
             v
       Read-Through Cache
             |
       +-----+-----+
       |           |
    Cache Hit   Cache Miss
       |           |
       v           v
  Return Data   Load Data
                    |
                    v
                Database
                    |
                    v
              Populate Cache
                    |
                    v
                Return Data
```

**Conceptual Example**

```typescript
const product = await cache.getOrLoad(
  `product:${id}`,
  async () => {
    return database.product.findUnique({
      where: { id },
    });
  }
);
```

The `getOrLoad` method represents a cache abstraction that handles cache lookup and loading. It is not a built-in Redis method.

**Advantages**

* Simplifies application-level read logic.
* Centralizes cache loading behavior.
* Reduces repeated implementation of cache-miss handling.
* Can improve consistency in cache access behavior.

**Disadvantages**

* Requires a cache implementation or abstraction that supports loading.
* Cache loading behavior may be less flexible.
* Cache failures and source failures still need handling.
* The first request for a value may still be slower.

**Best Use Cases**

* Applications with reusable data-access abstractions.
* Systems that want centralized cache loading.
* Frequently accessed reference data.
* Applications with standardized read-through infrastructure.

# 🗁 Write-Through Caching

In Write-Through caching, every write operation updates both the cache and the original data source.

The application writes through the caching layer, which ensures that both locations are updated as part of the write workflow.

**How It Works**

* The application receives a write request.
* It sends the new data to the cache layer.
* The cache layer writes the data to the original data source.
* The cache is updated with the new value.
* The write operation completes after the required updates succeed.

```text
       Client Update
             |
             v
        Application
             |
             v
       Write-Through Cache
             |
             v
          Database
             |
             v
        Update Cache
             |
             v
       Confirm Operation
```

**Conceptual Example**

```typescript
async function updateProduct(
  id: number,
  data: ProductUpdate
) {
  const updatedProduct = await database.product.update({
    where: { id },
    data,
  });

  await redis.set(
    `product:${id}`,
    JSON.stringify(updatedProduct),
    "EX",
    300
  );

  return updatedProduct;
}
```

This example demonstrates the desired write-through behavior at the application level. It does not provide an atomic transaction across PostgreSQL and Redis. A failure between the database update and cache update must be handled separately.

**Advantages**

* Cached data is updated during write operations.
* Reduces stale reads after successful cache updates.
* Useful when frequently read data is also frequently updated.
* Can centralize write behavior.

**Disadvantages**

* Write operations become more expensive.
* Every write involves cache-related work.
* Partial failures can leave the cache inconsistent.
* Data that is written but rarely read may unnecessarily occupy cache memory.

**Best Use Cases**

* Frequently accessed user profiles.
* Product information.
* Application configuration.
* Systems requiring fresh cached values after updates.

# 🗁 Write-Behind (Write-Back) Caching

Write-Behind caching updates the cache first and writes changes to the original data source asynchronously.

The application can acknowledge a write after the cache accepts it, without waiting for the database write to complete.

**How It Works**

* The application receives a write request.
* The cache stores the updated value.
* The application acknowledges the write according to the cache's durability guarantees.
* The cache or supporting mechanism queues the database update.
* The database is updated asynchronously.

```text
       Client Update
             |
             v
        Application
             |
             v
       Write-Behind Cache
             |
             v
       Store Updated Data
             |
             v
       Acknowledge Request
             |
             v
      Background Write Queue
             |
             v
          Database
```

**Conceptual Example**

```typescript
async function updateProduct(
  id: number,
  data: ProductUpdate
) {
  const updatedProduct = {
    id,
    ...data,
  };

  await cache.set(
    `product:${id}`,
    JSON.stringify(updatedProduct)
  );

  await writeQueue.add("update-product", {
    id,
    data,
  });

  return updatedProduct;
}
```

The `writeQueue` represents a durable background job system. A real implementation must ensure that queued writes are retried, monitored, and not lost.

**Advantages**

* Can reduce write latency.
* Groups or batches database writes.
* Reduces immediate database workload.
* Useful for workloads with many updates.

**Disadvantages**

* Database data may temporarily lag behind cached data.
* Cache or queue failures can cause data loss if durability is inadequate.
* Requires reliable background processing.
* Retry and ordering behavior must be designed carefully.
* More complex to implement.

**Best Use Cases**

* Analytics aggregation.
* Event counters.
* High-volume activity tracking.
* Systems that can tolerate eventual consistency.
* Workloads that benefit from batching writes.

Do not use write-behind casually for critical financial or transactional data unless the durability, recovery, and consistency requirements are fully addressed.

# 🗁 Refresh-Ahead Caching

Refresh-Ahead caching refreshes cached values before they expire.

Instead of waiting for a cache miss, the application or cache infrastructure refreshes frequently accessed entries proactively.

**How It Works**

* The cache stores a value with an expiration time.
* The system monitors the remaining TTL.
* When the entry approaches expiration, it retrieves fresh data.
* It updates the cached value.
* Subsequent requests continue using the refreshed entry.

```text
      Cache Entry Created
              |
              v
       Cache TTL Running
              |
              v
       Approaching Expiry
              |
              v
       Refresh Data Early
              |
              v
        Update Cache
              |
              v
       Continue Serving Data
```

**Conceptual Example**

```typescript
async function refreshProduct(id: number) {
  const product = await database.product.findUnique({
    where: { id },
  });

  if (!product) {
    await redis.del(`product:${id}`);
    return;
  }

  await redis.set(
    `product:${id}`,
    JSON.stringify(product),
    "EX",
    300
  );
}
```

A background scheduler or request-triggered refresh mechanism can call this function before expiration.

**Advantages**

* Reduces cache misses for popular data.
* Helps maintain low response latency.
* Can reduce sudden database traffic.
* Useful for frequently accessed data.

**Disadvantages**

* May refresh data that nobody requests.
* Requires refresh scheduling or background processing.
* Can increase database workload.
* Needs coordination when multiple application instances refresh the same key.

**Best Use Cases**

* Popular product catalogs.
* Frequently accessed dashboards.
* Reference data.
* Expensive computations.
* Data with predictable access patterns.

# 🗁 Cache Strategy Comparison

| Strategy | Read Behavior | Write Behavior | Main Characteristic |
| --- | --- | --- | --- |
| Cache-Aside | Application checks cache | Application manages updates | Application-controlled |
| Read-Through | Cache loads missing values | Depends on write strategy | Cache-controlled reads |
| Write-Through | Reads use cache | Cache and source updated together | Synchronous write workflow |
| Write-Behind | Reads use cache | Source updated asynchronously | Deferred writes |
| Refresh-Ahead | Reads use cache | Refresh before expiration | Proactive refresh |

These strategies are not mutually exclusive. An application can combine them.

For example, an application might use Cache-Aside for ordinary records and Refresh-Ahead for popular reference data.

# 🗁 Cache-Aside vs Read-Through

Both strategies retrieve missing data from the original data source and populate the cache.

The main difference is where the loading responsibility lives.

**Cache-Aside**

```text
Application
    |
    v
Check Cache
    |
    v
Cache Miss
    |
    v
Application Queries Database
    |
    v
Application Updates Cache
```

**Read-Through**

```text
Application
    |
    v
Request Cache Value
    |
    v
Cache Miss
    |
    v
Cache Loads From Database
    |
    v
Cache Returns Value
```

Cache-Aside gives the application direct control over loading. Read-Through centralizes loading inside the cache layer or its abstraction.

# 🗁 Write-Through vs Write-Behind

Both strategies update the cache and eventually update the original data source.

The main difference is when the original data source receives the write.

**Write-Through**

```text
Application
    |
    v
Update Database
    |
    v
Update Cache
    |
    v
Complete Write
```

The application waits for the required write operations.

**Write-Behind**

```text
Application
    |
    v
Update Cache
    |
    v
Queue Database Write
    |
    v
Complete Request
    |
    v
Update Database Later
```

Write-Through prioritizes keeping the cache and source synchronized during the write workflow.

Write-Behind prioritizes write performance by allowing asynchronous persistence.

# 🗁 Combining Cache Strategies

Real applications frequently combine several strategies.

For example, an e-commerce backend might use:

| Data | Possible Strategy |
| --- | --- |
| Product details | Cache-Aside |
| Product categories | Read-Through |
| Product updates | Write-Through or explicit invalidation |
| Popular homepage content | Refresh-Ahead |
| Analytics counters | Write-Behind |

A practical architecture might look like:

```text
                Client
                   |
                   v
              API Server
                   |
                   v
              Cache Layer
                   |
          +--------+--------+
          |                 |
       Cache Hit         Cache Miss
          |                 |
          v                 v
      Return Data       PostgreSQL
                            |
                            v
                       Populate Cache
```

Writes follow a separately designed workflow:

```text
              Update Request
                    |
                    v
                API Server
                    |
                    v
                 Database
                    |
                    v
          Invalidate or Update Cache
                    |
                    v
              Return Response
```

The right combination depends on data freshness requirements, access patterns, and failure-handling requirements.

# 🗁 Handling Cache Failures

A caching system should not become an unnecessary single point of failure.

For many applications, a cache is an optimization rather than the source of truth.

When the cache becomes unavailable, the application may fall back to the original data source.

**Conceptual Example**

```typescript
async function getProduct(id: number) {
  const key = `product:${id}`;

  try {
    const cached = await redis.get(key);

    if (cached !== null) {
      return JSON.parse(cached);
    }
  } catch (error) {
    logger.error("Cache read failed", error);
  }

  const product = await database.product.findUnique({
    where: { id },
  });

  if (!product) {
    return null;
  }

  try {
    await redis.set(
      key,
      JSON.stringify(product),
      "EX",
      300
    );
  } catch (error) {
    logger.error("Cache write failed", error);
  }

  return product;
}
```

This example allows database reads to continue when Redis operations fail.

However, a fallback strategy must account for database capacity. If Redis fails under heavy traffic, sending every request to the database may overload it.

Additional techniques include:

* Circuit breakers.
* Request rate limiting.
* Database connection limits.
* Short-lived local fallback caches.
* Graceful degradation.
* Operational alerts.

# 🗁 Preventing Cache Stampedes

Multiple requests may attempt to load the same missing key simultaneously.

One solution is request coalescing: requests for the same key share one in-progress loading operation.

**Conceptual Example**

```typescript
const inFlight = new Map<string, Promise<unknown>>();

async function loadOnce<T>(
  key: string,
  loader: () => Promise<T>
): Promise<T> {
  const existing = inFlight.get(key);

  if (existing) {
    return existing as Promise<T>;
  }

  const pending = loader();

  inFlight.set(key, pending);

  try {
    return await pending;
  } finally {
    inFlight.delete(key);
  }
}
```

This coordinates requests inside a single Node.js process.

For multiple application instances, a shared coordination mechanism may be necessary.

Other solutions include distributed locks, TTL jitter, and background refresh.

# 🗁 Choosing the Right Strategy

Consider the following factors before selecting a caching strategy.

**Read-to-Write Ratio**

Read-heavy systems often benefit from Cache-Aside or Read-Through.

Write-heavy systems may need a different approach.

**Data Freshness**

If data must remain fresh after updates, consider Write-Through or explicit invalidation.

**Consistency Requirements**

If temporary inconsistency is acceptable, asynchronous approaches such as Write-Behind may be suitable.

**Access Patterns**

Frequently accessed data may benefit from Refresh-Ahead.

**Operational Complexity**

Cache-Aside is often a practical starting point because it is straightforward and gives the application direct control.

**Failure Recovery**

Consider what happens if the cache, database, or background queue becomes unavailable.

# 🗁 Best Practices

* Start with a simple strategy that matches the workload.
* Use Cache-Aside for common read-heavy use cases.
* Separate cache responsibilities from business logic where practical.
* Design invalidation behavior alongside write operations.
* Use TTL values appropriate to data freshness requirements.
* Prevent duplicate loading for popular missing keys.
* Handle cache failures without blindly overwhelming the database.
* Use durable queues for asynchronous write-behind workflows.
* Monitor cache hit rate, latency, memory, and database workload.
* Test concurrent reads and writes.
* Document consistency guarantees for each cached data type.
* Avoid introducing complex caching strategies without measurable benefits.

# 🗁 Practical Exercises

* Implement Cache-Aside for product records using Redis.
* Create a reusable Read-Through cache abstraction.
* Implement Write-Through behavior for user profiles.
* Design a Write-Behind workflow using a background job queue.
* Implement a scheduled Refresh-Ahead process.
* Compare Cache-Aside and Read-Through using the same dataset.
* Simulate simultaneous cache misses for a popular key.
* Implement request coalescing.
* Simulate Redis failure and implement database fallback.
* Design a caching strategy for an e-commerce application.
* Document the consistency requirements of each cached resource.

# 🗁 Key Takeaways

* Cache strategies define how applications interact with cached data.
* Cache-Aside gives the application control over cache reads and population.
* Read-Through delegates cache-miss loading to the cache layer.
* Write-Through updates the cache and original data source during the write workflow.
* Write-Behind defers persistence to an asynchronous process.
* Refresh-Ahead proactively refreshes frequently accessed data.
* Multiple strategies can be combined in one application.
* Cache failure handling is essential for reliable systems.
* Cache strategy selection depends on performance, freshness, consistency, and operational complexity.
* The best strategy is the simplest one that satisfies the application's requirements.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/)
* [AWS — Caching Best Practices](https://aws.amazon.com/caching/)
* [Microsoft — Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
* [Microsoft — Cache-Aside Pattern Implementation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
* [Google Cloud — Memorystore](https://cloud.google.com/memorystore/docs)
