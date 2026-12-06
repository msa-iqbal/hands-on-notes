# Caching

Caching is a technique used to temporarily store frequently accessed data so that future requests can retrieve it faster without repeatedly accessing the original data source.

A cache stores copies of data in a location that can be accessed more quickly than the primary source.

Caching is widely used in:

* Web applications.
* Backend services.
* Databases.
* Content delivery networks.
* Operating systems.
* Distributed systems.
* API platforms.
* Mobile applications.

The primary goals of caching are to improve performance, reduce latency, decrease infrastructure costs, and reduce the workload on underlying systems.

# 🗁 What Is Caching?

Caching stores previously retrieved or computed data for reuse.

Instead of performing an expensive operation every time, an application checks whether the required data already exists in a cache.

If the data exists, the application returns the cached result.

If the data does not exist, the application retrieves it from the original source and may store it in the cache for future requests.

Example:

```mermaid
flowchart TD
    A["Application Request"] --> B["Check Cache"]
    B --> C{"Data Available?"}
    C -->|Yes| D["Return Cached Data"]
    C -->|No| E["Fetch from Original Source"]
    E --> F["Store Data in Cache"]
    F --> G["Return Data"]
```

# 🗁 Why Caching Is Important

Without caching, an application may repeatedly execute expensive operations.

For example, an e-commerce application may retrieve product information from a database whenever a user opens a product page.

If thousands of users request the same product, the database may perform the same query thousands of times.

Caching reduces this repeated workload.

Important benefits include:

* Faster response times.
* Reduced database queries.
* Lower network latency.
* Reduced server workload.
* Improved application scalability.
* Lower infrastructure costs.
* Better handling of traffic spikes.
* Reduced load on external APIs.

# 🗁 How Caching Works

A typical caching process contains the following steps:

1. The application receives a request.
2. It checks the cache for the requested data.
3. If the data exists and is valid, it returns the cached value.
4. Otherwise, it retrieves the data from the original source.
5. The application stores the retrieved data in the cache when appropriate.
6. Future requests can reuse the cached value.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant C as Cache
    participant D as Database

    U->>A: Request Product
    A->>C: Get Product
    alt Cache Hit
        C-->>A: Cached Product
    else Cache Miss
        C-->>A: Not Found
        A->>D: Query Product
        D-->>A: Product Data
        A->>C: Store Product
    end
    A-->>U: Return Product
```

# 🗁 Cache Hit

A cache hit occurs when the requested data is found in the cache and can be returned without retrieving it from the original source.

Example:

```javascript
const cachedUser = await cache.get("user:101");

if (cachedUser) {
  return JSON.parse(cachedUser);
}
```

Cache hits generally improve response time and reduce the workload on the original data source.

# 🗁 Cache Miss

A cache miss occurs when the requested data is not available in the cache.

The application must retrieve it from the original source.

Example:

```javascript
const cachedUser = await cache.get("user:101");

if (!cachedUser) {
  const user = await database.getUser(101);

  await cache.set(
    "user:101",
    JSON.stringify(user)
  );

  return user;
}
```

Cache misses are expected, especially when data is accessed for the first time or has expired.

# 🗁 Cache Hit Ratio

The cache hit ratio measures the percentage of cache requests successfully served from the cache.

\[
\text{Hit Ratio} =
\frac{\text{Cache Hits}}{\text{Total Cache Requests}}
\times 100
\]

For example:

* Total cache requests: 1,000.
* Cache hits: 850.
* Cache misses: 150.

\[
\text{Hit Ratio} =
\frac{850}{1000}\times100 = 85\%
\]

A higher hit ratio often indicates effective cache usage, although the appropriate target depends on the workload and data access patterns.

# 🗁 Cache Miss Ratio

The cache miss ratio represents the percentage of cache requests that cannot be served from the cache.

\[
\text{Miss Ratio} =
\frac{\text{Cache Misses}}{\text{Total Cache Requests}}
\times 100
\]

For the previous example:

\[
\text{Miss Ratio} =
\frac{150}{1000}\times100 = 15\%
\]

A high miss ratio may indicate:

* Poor cache key design.
* Insufficient cache capacity.
* Short expiration periods.
* Frequently changing data.
* Low data reuse.
* An unsuitable caching strategy.

# 🗁 Cache vs Database

A cache and a database serve different purposes.

| Aspect | Cache | Database |
|---|---|---|
| Primary purpose | Fast data access | Persistent data storage |
| Typical speed | Very fast | Depends on storage and query |
| Data lifetime | Often temporary | Usually persistent |
| Data size | Often limited by memory or configured capacity | Designed for larger datasets |
| Data consistency | May contain stale copies | Usually authoritative for stored records |
| Usage | Frequently accessed data | Application records and transactions |

A cache is generally not a replacement for a database.

It usually stores selected copies of data from a primary source.

# 🗁 Cache Storage Locations

Caching can happen at different layers of an application architecture.

**Browser Cache**

Stores resources such as images, stylesheets, scripts, and HTTP responses in the user's browser.

**Application Cache**

Stores frequently used data within an application process.

**Database Cache**

Caches query results, indexes, pages, or other database-related information.

**Distributed Cache**

Stores data in a shared caching service accessible by multiple application instances.

**Operating System Cache**

Uses memory to cache filesystem data and other frequently accessed resources.

**Content Delivery Network Cache**

Stores content at geographically distributed edge locations to reduce delivery latency.

```mermaid
flowchart TD
    A["User Request"] --> B["Browser Cache"]
    B --> C["CDN Cache"]
    C --> D["Application Cache"]
    D --> E["Distributed Cache"]
    E --> F["Database"]
    B -.->|Miss| C
    C -.->|Miss| D
    D -.->|Miss| E
    E -.->|Miss| F
```

# 🗁 Common Caching Use Cases

Caching is particularly useful for:

* Frequently requested product information.
* User profile data.
* API responses.
* Static web assets.
* Configuration settings.
* Search results.
* Reference data.
* Computed reports.
* Session information.
* Frequently accessed database records.

Not every operation benefits from caching. Frequently changing data or data that must always reflect the latest committed state may require a different strategy.

# 🗁 Caching Challenges

Although caching improves performance, it introduces additional design considerations.

**Stale Data**

Cached values may become outdated when the original data changes.

**Cache Invalidation**

Applications must determine when cached values should be updated or removed.

**Cache Consistency**

Multiple application instances may observe different versions of cached data.

**Memory Consumption**

Large caches can consume significant amounts of memory.

**Cache Stampede**

Many requests may attempt to retrieve the same missing or expired data simultaneously.

**Cache Penetration**

Repeated requests for nonexistent data may bypass the cache and overload the original source.

**Cache Avalanche**

Many cached entries may expire at approximately the same time, causing a sudden increase in requests to the original data source.

# 🗁 Caching Best Practices

* Cache data that is frequently accessed.
* Choose appropriate cache keys.
* Define expiration policies.
* Understand data freshness requirements.
* Monitor hit and miss ratios.
* Control memory consumption.
* Plan cache invalidation.
* Protect against cache stampedes.
* Avoid caching sensitive information without appropriate security controls.
* Ensure the original data source remains authoritative.
* Test application behavior when the cache is unavailable.

# 🗁 Summary

Caching temporarily stores frequently accessed data to improve performance and reduce the workload on original data sources.

Important concepts include:

* Cache hits and misses.
* Hit and miss ratios.
* Cache storage locations.
* Cache expiration.
* Cache invalidation.
* Cache consistency.
* Cache capacity.
* Cache stampedes and related failure scenarios.

Caching is an important performance optimization technique, but it must be designed around the application's data freshness, consistency, and availability requirements.
