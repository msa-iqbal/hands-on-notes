# Cache-Aside Pattern

The Cache-Aside pattern is a caching strategy in which the application is responsible for retrieving data from the cache, loading missing data from the original data source, and storing the retrieved data in the cache.

It is also known as *Lazy Loading* because data is loaded into the cache only when an application requests it.

Cache-aside is one of the most commonly used caching strategies in backend applications, REST APIs, microservices, and database-driven systems.

# 🗁 What Is Cache-Aside?

In the Cache-Aside pattern, the application directly manages communication with both the cache and the original data source.

The application follows this sequence:

1. Check whether the requested data exists in the cache.
2. If the data exists, return it.
3. If the data does not exist, retrieve it from the original data source.
4. Store the retrieved data in the cache.
5. Return the data to the caller.

The application controls the caching process rather than relying on the cache to automatically retrieve missing data.

# 🗁 Cache-Aside Architecture

```mermaid
flowchart TD
    A["Client Request"] --> B["Application"]
    B --> C["Check Cache"]
    C --> D{"Cache Hit?"}
    D -->|Yes| E["Return Cached Data"]
    D -->|No| F["Query Database"]
    F --> G["Retrieve Data"]
    G --> H["Store in Cache"]
    H --> I["Return Data"]
```

The cache acts as an intermediate storage layer between the application and the database.

# 🗁 Cache-Aside Read Operation

The read operation is the primary mechanism of cache-aside.

The application checks the cache before querying the original data source.

**Cache Hit Flow**

When the requested value exists in the cache:

1. The application generates the cache key.
2. It requests the value from the cache.
3. The cache returns the stored value.
4. The application returns the result without querying the database.

**Cache Miss Flow**

When the requested value does not exist:

1. The application checks the cache.
2. The cache reports that the key is missing.
3. The application queries the database.
4. The database returns the requested record.
5. The application stores the record in the cache.
6. The application returns the record.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Application
    participant K as Cache
    participant D as Database

    C->>A: Request User 101
    A->>K: GET user:101
    alt Cache Hit
        K-->>A: Cached User
    else Cache Miss
        K-->>A: Not Found
        A->>D: SELECT User 101
        D-->>A: User Record
        A->>K: SET user:101
        K-->>A: Stored
    end
    A-->>C: Return User
```

# 🗁 Cache-Aside Read Example

Consider an application that retrieves user information from a database.

The application first checks whether the user is available in the cache.

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}`;

  const cachedUser = await cache.get(cacheKey);

  if (cachedUser !== null) {
    return JSON.parse(cachedUser);
  }

  const user = await database.getUserById(userId);

  if (user === null) {
    return null;
  }

  await cache.set(
    cacheKey,
    JSON.stringify(user),
    { EX: 300 }
  );

  return user;
}
```

In this example:

* `user:${userId}` identifies the cached user.
* The application checks the cache first.
* A cache hit returns the stored user.
* A cache miss triggers a database query.
* The database result is stored for 300 seconds.
* The retrieved user is returned to the caller.

# 🗁 Cache-Aside Write Operation

In a basic cache-aside design, the application usually updates the original data source first and then invalidates the corresponding cached entry.

This prevents the application from continuing to serve an old cached value after a successful database update.

The sequence is:

1. Receive an update request.
2. Update the database.
3. Confirm that the database update succeeded.
4. Delete the corresponding cache entry.
5. Return the operation result.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Application
    participant D as Database
    participant K as Cache

    C->>A: Update User
    A->>D: UPDATE User
    D-->>A: Update Successful
    A->>K: DELETE user:101
    K-->>A: Cache Entry Removed
    A-->>C: Update Successful
```

The next read request retrieves the updated record from the database and repopulates the cache.

# 🗁 Cache-Aside Write Example

```javascript
async function updateUser(userId, updates) {
  const updatedUser = await database.updateUser(
    userId,
    updates
  );

  if (!updatedUser) {
    return null;
  }

  await cache.del(`user:${userId}`);

  return updatedUser;
}
```

This example updates the database and invalidates the corresponding cache entry.

The cache deletion happens only after the database update succeeds.

# 🗁 Why Invalidate Instead of Updating the Cache?

Cache invalidation is often simpler than directly updating a cached object.

Suppose a user record contains several fields and the application changes multiple values.

Directly updating the cached representation requires the application to keep the database and cache representations synchronized.

Invalidating the cache avoids this additional synchronization logic.

On the next request, the application loads the current database record.

However, invalidation is not atomic with the database update. A failure between the two operations can leave stale data in the cache.

For stronger reliability, applications may use mechanisms such as:

* Transactional outbox patterns.
* Change-data-capture events.
* Reliable invalidation messages.
* Versioned cache keys.
* Short expiration periods.

# 🗁 Cache-Aside Cache Invalidation Flow

```mermaid
flowchart TD
    A["Update Request"] --> B["Update Database"]
    B --> C{"Database Update Successful?"}
    C -->|No| D["Return Failure"]
    C -->|Yes| E["Invalidate Cache Entry"]
    E --> F["Return Update Result"]
    F --> G["Next Read Request"]
    G --> H["Cache Miss"]
    H --> I["Load Updated Database Record"]
    I --> J["Populate Cache"]
```

# 🗁 Handling Missing Database Records

Cache-aside applications should also consider requests for nonexistent records.

If an application does not cache missing results, repeated requests for the same nonexistent record may continuously query the database.

This can increase database workload.

One solution is negative caching.

Negative caching temporarily stores a marker indicating that a requested record does not exist.

Example:

```javascript
const NOT_FOUND = "__NOT_FOUND__";

async function getProduct(productId) {
  const cacheKey = `product:${productId}`;

  const cachedValue = await cache.get(cacheKey);

  if (cachedValue !== null) {
    return cachedValue === NOT_FOUND
      ? null
      : JSON.parse(cachedValue);
  }

  const product = await database.getProduct(productId);

  if (product === null) {
    await cache.set(cacheKey, NOT_FOUND, { EX: 30 });
    return null;
  }

  await cache.set(
    cacheKey,
    JSON.stringify(product),
    { EX: 300 }
  );

  return product;
}
```

Negative cache entries should generally have shorter expiration periods because a previously missing record may be created later.

# 🗁 Handling Cache Failures

A cache is an optimization layer, not necessarily the authoritative data source.

If the cache becomes unavailable, an application may continue retrieving data directly from the database when its architecture and capacity allow it.

Example:

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}`;

  try {
    const cachedUser = await cache.get(cacheKey);

    if (cachedUser !== null) {
      return JSON.parse(cachedUser);
    }
  } catch (error) {
    logger.error("Cache read failed", error);
  }

  const user = await database.getUserById(userId);

  if (user === null) {
    return null;
  }

  try {
    await cache.set(
      cacheKey,
      JSON.stringify(user),
      { EX: 300 }
    );
  } catch (error) {
    logger.error("Cache write failed", error);
  }

  return user;
}
```

This example demonstrates a cache-failure fallback.

However, direct database access during a cache outage can significantly increase database traffic. Production systems should use appropriate concurrency limits, rate limits, and database capacity controls.

# 🗁 Cache-Aside Advantages

**Simple Implementation**

The application controls cache reads, database queries, and cache population.

**Lazy Loading**

Only requested data is loaded into the cache.

**Reduced Database Workload**

Frequently requested data can be served without repeated database queries.

**Independent Cache Management**

The cache can be cleared or replaced without changing the underlying database records.

**Flexible Expiration**

Different records can use different expiration policies.

**Broad Compatibility**

Cache-aside works with many databases and caching technologies.

# 🗁 Cache-Aside Disadvantages

**Cache Miss Latency**

The first request for an uncached record must retrieve it from the original source.

**Stale Data**

Cached values may remain outdated after database updates if invalidation fails.

**Additional Application Logic**

The application must implement cache lookup, population, invalidation, and error handling.

**Cache Stampede**

Concurrent cache misses can generate many simultaneous database requests.

**Cache Consistency Challenges**

Multiple application instances may temporarily observe different versions of cached data.

**Cache Dependency**

The application becomes dependent on the cache for optimal performance, even though the original data source remains authoritative.

# 🗁 Cache-Aside vs Read-Through

Cache-aside and read-through caching both retrieve missing data from an original source.

The primary difference is which component manages the loading process.

| Aspect | Cache-Aside | Read-Through |
|---|---|---|
| Cache lookup | Application | Cache interface |
| Missing data loading | Application | Cache provider or configured loader |
| Database access | Application directly | Usually handled by the loader |
| Control | More application control | More cache-managed behavior |
| Integration | Requires application caching logic | Requires loader integration |

In cache-aside, the application explicitly performs the database query after a cache miss.

In read-through caching, the cache layer is responsible for loading the missing value through its configured loader.

# 🗁 Cache-Aside vs Write-Through

These patterns address different aspects of caching.

| Aspect | Cache-Aside | Write-Through |
|---|---|---|
| Read behavior | Application checks cache | Cache participates in reads |
| Write behavior | Application updates source and usually invalidates cache | Writes update cache and source through the configured mechanism |
| Cache population | Usually on cache miss | Commonly populated during writes |
| Main advantage | Flexible and relatively simple | Cache can remain current after coordinated writes |
| Main concern | Stale entries after failed invalidation | Additional write latency and coordination |

Cache-aside is particularly useful when read operations are frequent and only a subset of available data needs to be cached.

# 🗁 Cache Stampede in Cache-Aside

A cache stampede is an important problem in cache-aside systems.

Suppose a popular product entry expires while hundreds of users request the same product.

Every request may detect a cache miss and independently query the database.

This can overwhelm the original data source.

Possible prevention techniques include:

* Request coalescing.
* Distributed locking.
* Background refresh.
* Randomized TTL values.
* Stale-while-revalidate.
* Controlled concurrency.

Request coalescing allows multiple concurrent requests for the same cache key to share one database operation.

# 🗁 Cache-Aside Best Practices

* Use predictable cache-key naming conventions.
* Keep cache entries appropriately sized.
* Set TTL values according to data freshness requirements.
* Update the database before invalidating the cache.
* Handle cache failures explicitly.
* Use negative caching when appropriate.
* Prevent cache stampedes.
* Monitor cache hit and miss ratios.
* Consider invalidation reliability across multiple application instances.
* Avoid caching sensitive information without suitable security controls.
* Ensure cache outages do not overwhelm the database.
* Test concurrent reads and writes.

# 🗁 Cache-Aside Use Cases

Cache-aside is useful in applications where data is read frequently and does not need to be cached before its first access.

Typical use cases include:

**User Profiles**

Frequently requested user information can be cached by user ID.

**Product Catalogs**

Product names, descriptions, and categories can be cached to reduce repeated database queries.

**Configuration Data**

Application settings and reference data can be cached for faster access.

**API Responses**

Frequently requested API results can be cached using keys derived from request parameters.

**Search Results**

Repeated searches can reuse cached results when the search data and freshness requirements permit it.

# 🗁 Cache-Aside Implementation Checklist

**Read Operations**

* [ ] Generate consistent cache keys.
* [ ] Check the cache before querying the database.
* [ ] Handle cache misses.
* [ ] Populate the cache after successful reads.
* [ ] Configure suitable expiration.

**Write Operations**

* [ ] Update the authoritative data source.
* [ ] Invalidate or update affected cache entries.
* [ ] Handle cache invalidation failures.
* [ ] Consider concurrent read/write behavior.

**Reliability**

* [ ] Handle cache unavailability.
* [ ] Protect the database from excessive cache-miss traffic.
* [ ] Consider negative caching.
* [ ] Prevent cache stampedes.
* [ ] Monitor cache and database performance.

# 🗁 Summary

Cache-aside is a lazy-loading caching pattern in which the application explicitly manages cache access and population.

Its read workflow is:

1. Check the cache.
2. Return cached data when available.
3. Query the original source on a cache miss.
4. Store the retrieved data in the cache.
5. Return the result.

Its common write workflow is:

1. Update the original data source.
2. Invalidate the corresponding cached entry.
3. Repopulate the cache on a subsequent read.

Cache-aside is simple, flexible, and widely applicable, but correct invalidation, cache failure handling, and protection against concurrent cache misses are essential for reliable implementations.
