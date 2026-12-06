# Read-Through Caching

Read-Through Caching is a caching strategy in which the cache is responsible for retrieving missing data from the original data source through a configured loader.

Unlike Cache-Aside, where the application explicitly queries the database after a cache miss, Read-Through delegates the loading operation to the cache layer.

The application interacts with the cache as its primary read interface. When the requested data is unavailable, the cache invokes the configured loading mechanism, retrieves the data, stores it, and returns the result.

Read-Through caching is commonly used in:

* Enterprise applications.
* Distributed caching systems.
* Database-backed applications.
* Microservices.
* High-traffic APIs.
* Applications with reusable data-access abstractions.

# 🗁 What Is Read-Through Caching?

Read-Through Caching places the data-loading responsibility inside the cache abstraction.

The application requests data from the cache.

If the data exists, the cache returns it immediately.

If the data does not exist, the cache invokes a configured loader to retrieve the data from the original source.

The retrieved data is then stored in the cache and returned to the application.

```mermaid id="a7m3kd"
flowchart TD
    A["Application Request"] --> B["Read-Through Cache"]
    B --> C{"Cache Hit?"}
    C -->|Yes| D["Return Cached Data"]
    C -->|No| E["Invoke Data Loader"]
    E --> F["Query Original Data Source"]
    F --> G["Store Result in Cache"]
    G --> H["Return Data"]
```

The application does not need to implement the cache-miss loading sequence for every read operation.

# 🗁 Read-Through Architecture

A typical Read-Through architecture contains three main components:

**Application**

Requests data through the cache interface.

**Cache Layer**

Checks whether the requested value exists and determines whether loading is necessary.

**Data Loader**

Retrieves missing data from the original data source.

```mermaid id="w8q2fz"
flowchart LR
    A["Application"] --> B["Cache Layer"]
    B --> C{"Entry Exists?"}
    C -->|Yes| D["Return Cached Value"]
    C -->|No| E["Data Loader"]
    E --> F["Database"]
    F --> E
    E --> G["Populate Cache"]
    G --> B
    B --> A
```

The loader may be implemented by a caching library, framework integration, or application-defined callback.

# 🗁 How Read-Through Works

The typical Read-Through workflow follows these steps:

1. The application requests a value using a cache key.
2. The cache checks whether the value exists.
3. If the value exists and is valid, the cache returns it.
4. If the value is missing, the cache invokes its configured loader.
5. The loader queries the original data source.
6. The loader returns the retrieved value.
7. The cache stores the value according to its caching policy.
8. The cache returns the value to the application.

# 🗁 Read-Through Cache Hit

A cache hit occurs when the requested value already exists in the cache.

In this situation:

* The cache does not invoke the loader.
* The original database is not queried.
* The cached value is returned directly.

```mermaid id="n5q3wa"
sequenceDiagram
    participant A as Application
    participant C as Cache
    A->>C: Get user:101
    C->>C: Check Entry
    C-->>A: Return Cached User
```

Cache hits provide the primary performance benefit of Read-Through caching.

# 🗁 Read-Through Cache Miss

A cache miss occurs when the requested value is unavailable.

The cache automatically invokes the configured loader.

```mermaid id="f6j2xe"
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant L as Data Loader
    participant D as Database

    A->>C: Get user:101
    C->>C: Check Entry
    C->>L: Load user:101
    L->>D: Query User
    D-->>L: User Record
    L-->>C: Return User
    C->>C: Store User
    C-->>A: Return User
```

This abstraction allows the application to request data without directly implementing the database fallback logic.

# 🗁 Read-Through Implementation Concept

A simple Read-Through cache can be represented by a cache abstraction that accepts a loader function.

```javascript
class ReadThroughCache {
  constructor(storage, loader) {
    this.storage = storage;
    this.loader = loader;
  }

  async get(key) {
    const cachedValue = await this.storage.get(key);

    if (cachedValue !== null) {
      return cachedValue;
    }

    const value = await this.loader(key);

    if (value !== null && value !== undefined) {
      await this.storage.set(key, value);
    }

    return value;
  }
}
```

The application provides the data loader when creating the cache abstraction.

```javascript
const userCache = new ReadThroughCache(
  cacheStorage,
  async (key) => {
    const userId = key.split(":")[1];

    return database.getUserById(userId);
  }
);
```

Application usage:

```javascript
async function getUser(userId) {
  return userCache.get(`user:${userId}`);
}
```

In this example:

* The application requests a user from the cache.
* The cache checks its storage.
* The loader executes only when the value is missing.
* The retrieved value is stored.
* The application receives the result.

This is an educational implementation. A production implementation should additionally support expiration, serialization, error handling, concurrent request coordination, and cache invalidation.

# 🗁 Read-Through Cache with TTL

Time to Live (TTL) determines how long a cached value remains valid.

Read-Through caches commonly support expiration policies.

For example:

```javascript
class ReadThroughCache {
  constructor(storage, loader, ttlSeconds = 300) {
    this.storage = storage;
    this.loader = loader;
    this.ttlSeconds = ttlSeconds;
  }

  async get(key) {
    const cachedValue = await this.storage.get(key);

    if (cachedValue !== null) {
      return cachedValue;
    }

    const value = await this.loader(key);

    if (value !== null && value !== undefined) {
      await this.storage.set(
        key,
        value,
        { EX: this.ttlSeconds }
      );
    }

    return value;
  }
}
```

The cache stores loaded values with an expiration period.

When an entry expires, a subsequent request triggers the loader again.

# 🗁 Read-Through vs Cache-Aside

Both strategies use a cache to reduce repeated access to the original data source.

Their main difference is where the cache-miss loading logic is implemented.

| Aspect | Read-Through | Cache-Aside |
|---|---|---|
| Cache lookup | Cache abstraction | Application |
| Cache miss handling | Cache invokes loader | Application queries source |
| Data loading | Managed through configured loader | Explicitly managed by application |
| Application logic | Less repetitive caching logic | More direct control |
| Cache integration | Requires loader support | Works with basic cache operations |
| Main responsibility | Cache layer | Application |

**Read-Through Example**

```javascript
const user = await userCache.get("user:101");
```

The cache handles the missing-data loading process.

**Cache-Aside Example**

```javascript
let user = await cache.get("user:101");

if (user === null) {
  user = await database.getUserById(101);
  await cache.set("user:101", user);
}
```

The application explicitly handles the cache miss.

# 🗁 Read-Through vs Write-Through

Read-Through and Write-Through address different operations.

| Aspect | Read-Through | Write-Through |
|---|---|---|
| Primary focus | Reading data | Writing data |
| Cache miss | Loader retrieves data | Not the primary concern |
| Write behavior | Depends on separate write strategy | Cache coordinates writes to the source |
| Main benefit | Centralized read loading | Coordinated cache and source updates |

They can be combined in the same caching architecture.

# 🗁 Read-Through and Data Loaders

The data loader is a key component of Read-Through caching.

It is responsible for retrieving missing values from the original data source.

A loader may access:

* Relational databases.
* Document databases.
* REST APIs.
* GraphQL APIs.
* External services.
* Other data repositories.

Example:

```javascript
async function loadProduct(cacheKey) {
  const productId = cacheKey.split(":")[1];

  return productRepository.findById(productId);
}
```

The loader should have clearly defined responsibilities.

It should also handle appropriate error conditions and avoid returning misleading data.

# 🗁 Concurrent Cache Misses

A potential problem occurs when multiple requests attempt to load the same missing cache entry simultaneously.

For example:

1. A popular cache entry expires.
2. Multiple requests arrive.
3. Every request detects a cache miss.
4. Every request invokes the loader.
5. The database receives duplicate queries.

This behavior can create a cache stampede.

```mermaid id="z4q8bm"
flowchart TD
    A["Cache Entry Missing"] --> B["Request A"]
    A --> C["Request B"]
    A --> D["Request C"]
    B --> E["Loader A"]
    C --> F["Loader B"]
    D --> G["Loader C"]
    E --> H["Database"]
    F --> H
    G --> H
```

Possible prevention techniques include:

* Request coalescing.
* Single-flight loading.
* Distributed locking.
* Background refresh.
* Randomized expiration.
* Controlled loader concurrency.

Request coalescing allows concurrent requests for the same key to share one loading operation.

# 🗁 Request Coalescing Example

The following example demonstrates a simple single-process request-coalescing mechanism.

```javascript
class ReadThroughCache {
  constructor(storage, loader) {
    this.storage = storage;
    this.loader = loader;
    this.pending = new Map();
  }

  async get(key) {
    const cachedValue = await this.storage.get(key);

    if (cachedValue !== null) {
      return cachedValue;
    }

    if (this.pending.has(key)) {
      return this.pending.get(key);
    }

    const loadingPromise = (async () => {
      try {
        const value = await this.loader(key);

        if (value !== null && value !== undefined) {
          await this.storage.set(key, value);
        }

        return value;
      } finally {
        this.pending.delete(key);
      }
    })();

    this.pending.set(key, loadingPromise);

    return loadingPromise;
  }
}
```

This mechanism shares pending loads for the same key within one application process.

In a multi-instance distributed system, a local `Map` does not coordinate requests across instances. Distributed coordination requires a separate mechanism.

# 🗁 Handling Missing Values

A loader may return no result when the requested record does not exist.

Without an explicit policy, repeated requests for nonexistent records can repeatedly invoke the loader.

Possible solutions include:

* Negative caching.
* Short-lived not-found markers.
* Request validation.
* Rate limiting.
* Bloom filters for suitable workloads.

Negative cache entries should have an expiration policy because missing records may be created later.

# 🗁 Handling Loader Failures

A loader may fail because of:

* Database unavailability.
* Network interruptions.
* Query timeouts.
* Connection exhaustion.
* External API failures.

The cache should not store a failed operation as if it were a valid result.

Example:

```javascript
async function loadUser(key) {
  try {
    const userId = key.split(":")[1];

    return await database.getUserById(userId);
  } catch (error) {
    logger.error("User loading failed", error);
    throw error;
  }
}
```

The application should define how loader errors are propagated and whether an existing stale value may be used under an explicitly configured stale-data policy.

# 🗁 Read-Through Cache Invalidation

Read-Through caching simplifies missing-data loading, but it does not automatically solve cache invalidation.

When the original data changes, the corresponding cached value may become outdated.

Common invalidation techniques include:

* Explicit cache deletion.
* TTL expiration.
* Event-driven invalidation.
* Versioned keys.
* Coordinated write strategies.

The application or another cache-management component must ensure that outdated entries are not served beyond the accepted consistency window.

# 🗁 Read-Through Advantages

**Simplified Application Code**

The application does not need to implement cache-miss loading logic repeatedly.

**Centralized Data Loading**

The cache abstraction manages the loading process through a configured loader.

**Lazy Population**

Only requested values are loaded into the cache.

**Reusable Data Access**

Multiple application components can share the same cache and loader abstraction.

**Consistent Read Behavior**

The loading workflow can be implemented and maintained in one place.

**Reduced Database Traffic**

Frequently accessed values can be served directly from the cache.

# 🗁 Read-Through Disadvantages

**Cache Abstraction Complexity**

The caching layer requires a loader mechanism and appropriate configuration.

**Loader Dependency**

Cache reads depend on the loader when entries are missing.

**Cache Miss Latency**

The first request still waits for the original data source.

**Invalidation Challenges**

Changes in the original data source can leave cached values outdated.

**Concurrent Loading Problems**

Multiple requests may trigger duplicate loader operations without coordination.

**Limited Application Control**

The cache abstraction may hide some details of data loading that applications need to control.

# 🗁 Read-Through Use Cases

Read-Through caching is suitable when many application components need access to the same data-loading behavior.

Common use cases include:

**User Profile Retrieval**

Load user information from a database when the cache does not contain it.

**Product Catalogs**

Load product details on demand and reuse them for subsequent requests.

**Reference Data**

Cache country lists, categories, permissions, and other relatively stable information.

**Configuration Data**

Retrieve configuration records through a reusable cache abstraction.

**Service Integration**

Cache selected responses from external services when the business rules allow it.

# 🗁 Read-Through Best Practices

* Keep loaders focused on retrieving data.
* Define clear cache-key conventions.
* Configure appropriate TTL values.
* Handle missing records explicitly.
* Avoid caching failed operations as valid results.
* Coordinate concurrent cache misses.
* Design cache invalidation separately.
* Monitor loader execution time.
* Monitor cache hit and miss ratios.
* Apply timeouts to original data-source requests.
* Consider circuit breakers for unreliable external dependencies.
* Test cache behavior when the original source becomes unavailable.

# 🗁 Read-Through Implementation Checklist

**Architecture**

* [ ] The cache abstraction is defined.
* [ ] Data loaders are configured.
* [ ] Original data sources are identified.
* [ ] Cache keys are consistent.

**Loading**

* [ ] Cache hits return stored values.
* [ ] Cache misses invoke the loader.
* [ ] Successful results are stored.
* [ ] Missing values are handled.
* [ ] Loader failures are propagated correctly.

**Performance**

* [ ] TTL policies are configured.
* [ ] Concurrent cache misses are controlled.
* [ ] Loader concurrency is bounded.
* [ ] Cache latency is monitored.

**Reliability**

* [ ] Cache invalidation is defined.
* [ ] Original data-source timeouts are configured.
* [ ] Cache failures are handled.
* [ ] Stale-data behavior is documented.

# 🗁 Summary

Read-Through Caching is a lazy-loading strategy in which the cache layer is responsible for retrieving missing data through a configured loader.

Its workflow is:

1. The application requests data from the cache.
2. The cache checks for an existing entry.
3. A cache hit returns the stored value.
4. A cache miss invokes the loader.
5. The loader retrieves data from the original source.
6. The cache stores the result.
7. The cache returns the value to the application.

Read-Through caching simplifies application-level data retrieval and centralizes cache-miss handling.

However, reliable implementations still require appropriate expiration, invalidation, concurrency control, error handling, and monitoring.
