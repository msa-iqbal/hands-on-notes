# Time to Live (TTL)

Time to Live (TTL) is a caching mechanism that defines how long a cached entry remains valid before it expires.

TTL specifies a duration after which cached data is considered expired. Depending on the cache implementation, expired entries may be deleted immediately, removed during periodic cleanup, or treated as cache misses when accessed.

TTL helps control cache freshness, memory usage, and data lifecycle.

It is commonly used in:

* Application caching.
* Distributed caching.
* Database query caching.
* API response caching.
* Session management.
* DNS caching.
* Content delivery networks.

# 🗁 What Is TTL?

TTL stands for Time to Live.

It defines the maximum configured lifetime of a cached entry.

For example, an application stores a product record in Redis with a TTL of 300 seconds.

The entry remains available for up to five minutes, after which it expires.

```mermaid
flowchart TD
    A["Store Cache Entry"] --> B["Set TTL: 300 Seconds"]
    B --> C["Entry Available"]
    C --> D["TTL Countdown"]
    D --> E{"TTL Expired?"}
    E -->|No| C
    E -->|Yes| F["Entry Expires"]
    F --> G["Next Read Becomes Cache Miss"]
```

TTL does not necessarily mean that the cache physically deletes an entry at the exact expiration instant.

Some systems remove expired entries lazily when they are accessed, while others also perform background expiration cleanup.

# 🗁 How TTL Works

A typical TTL workflow follows these steps:

1. The application stores data in the cache.
2. The cache assigns an expiration duration.
3. The entry remains available while valid.
4. The expiration duration elapses.
5. The entry becomes unavailable.
6. A subsequent read may retrieve fresh data from the original source.
7. The application can populate the cache again.

Example:

```javascript
await cache.set(
  "user:101",
  JSON.stringify({
    id: 101,
    name: "Muhammad"
  }),
  {
    ttl: 300
  }
);
```

In this conceptual example, the cache entry expires after 300 seconds.

The actual API and TTL units depend on the cache provider.

# 🗁 TTL Timeline

Consider a cache entry created at 10:00 AM with a TTL of five minutes.

| Time | Cache State |
|---|---|
| 10:00 AM | Entry created |
| 10:01 AM | Entry valid |
| 10:02 AM | Entry valid |
| 10:03 AM | Entry valid |
| 10:04 AM | Entry valid |
| 10:05 AM | Entry expires |

```mermaid
flowchart LR
    A["10:00<br/>Created"] --> B["10:01<br/>Valid"]
    B --> C["10:02<br/>Valid"]
    C --> D["10:03<br/>Valid"]
    D --> E["10:04<br/>Valid"]
    E --> F["10:05<br/>Expired"]
```

The exact boundary behavior depends on the cache implementation and how expiration is evaluated.

# 🗁 Setting TTL

TTL can be configured when creating a cache entry.

Different cache providers use different configuration formats.

Example:

```javascript
const user = {
  id: 101,
  name: "Muhammad"
};

await cache.set(
  "user:101",
  JSON.stringify(user),
  300
);
```

Here, the cache provider is assumed to interpret `300` as seconds.

Another abstraction might use an options object:

```javascript
await cache.set(
  "user:101",
  JSON.stringify(user),
  {
    ttl: 300
  }
);
```

Always check the cache provider's documentation to determine the expected unit and API.

# 🗁 TTL in Redis

Redis supports expiration when storing keys.

Example using Redis CLI:

```bash
SET user:101 "Muhammad" EX 300
```

The `EX` option specifies the expiration time in seconds.

Using milliseconds:

```bash
SET user:101 "Muhammad" PX 300000
```

The `PX` option specifies the expiration time in milliseconds.

An expiration can also be assigned to an existing key:

```bash
EXPIRE user:101 300
```

Inspect the remaining TTL:

```bash
TTL user:101
```

For millisecond precision:

```bash
PTTL user:101
```

Redis expiration commands can return:

* A non-negative integer representing the remaining lifetime.
* `-1` when the key exists without an expiration.
* `-2` when the key does not exist.

# 🗁 TTL and Cache Reads

When an application reads a cache entry, the cache checks whether the entry is still valid.

If the entry has expired, the application treats it as unavailable.

A Cache-Aside implementation might look like this:

```javascript
async function getUser(userId) {
  const key = `user:${userId}`;

  const cachedUser = await cache.get(key);

  if (cachedUser !== null) {
    return JSON.parse(cachedUser);
  }

  const user = await database.getUser(userId);

  if (!user) {
    return null;
  }

  await cache.set(
    key,
    JSON.stringify(user),
    {
      ttl: 300
    }
  );

  return user;
}
```

When the cache entry expires, the next request retrieves the data from the database and stores a new cache entry.

# 🗁 Fixed TTL

Fixed TTL assigns a predefined expiration duration when an entry is created.

For example:

```javascript
await cache.set("products:featured", data, {
  ttl: 600
});
```

The entry expires after ten minutes, regardless of how frequently it is accessed.

Advantages:

* Predictable expiration behavior.
* Simple configuration.
* Automatic limitation of stale-data duration.
* Useful for frequently refreshed data.

Disadvantages:

* Frequently accessed entries may expire unnecessarily.
* Many entries may expire simultaneously.
* The cache may experience sudden increases in database traffic.

# 🗁 Sliding TTL

Sliding TTL, also called idle expiration, extends an entry's expiration time when it is accessed.

For example, suppose an entry has a 300-second TTL.

If the application reads the entry after 200 seconds and resets its TTL to 300 seconds, its expiration is extended.

```mermaid
flowchart LR
    A["Entry Created"] --> B["200 Seconds Pass"]
    B --> C["Entry Accessed"]
    C --> D["TTL Reset to 300 Seconds"]
    D --> E["Entry Remains Valid"]
```

Example pseudocode:

```javascript
async function getSession(sessionId) {
  const key = `session:${sessionId}`;

  const session = await cache.get(key);

  if (!session) {
    return null;
  }

  await cache.expire(key, 300);

  return JSON.parse(session);
}
```

Advantages:

* Frequently used entries remain available.
* Useful for active user sessions.
* Reduces unnecessary reloads.

Disadvantages:

* Frequently accessed entries may remain cached indefinitely.
* Expiration behavior becomes less predictable.
* Additional expiration updates create cache operations.

Sliding TTL should often be combined with an absolute maximum lifetime when entries must not live indefinitely.

# 🗁 Absolute Expiration

Absolute expiration defines a fixed expiration timestamp.

Unlike sliding TTL, accessing the entry does not extend its lifetime.

For example, an authentication session may expire at a specific time regardless of activity.

```javascript
const expiresAt = new Date(
  "2026-12-02T18:00:00Z"
);
```

Absolute expiration is useful for:

* Authentication tokens.
* Temporary access permissions.
* Verification codes.
* Time-limited application data.
* Scheduled cache cleanup.

A system may combine absolute expiration with sliding expiration to enforce both idle-time and maximum-lifetime limits.

# 🗁 TTL and Sliding Expiration Comparison

| Aspect | Fixed TTL | Sliding TTL | Absolute Expiration |
|---|---|---|---|
| Expiration basis | Creation time | Last access or refresh | Fixed timestamp |
| Extended on access | No | Yes | No |
| Predictability | High | Lower | High |
| Typical use | API responses | User sessions | Authentication expiry |
| Risk | Unnecessary expiration | Long-lived entries | Expiration despite activity |

# 🗁 Choosing the Right TTL

TTL should reflect the expected update frequency and acceptable stale-data window.

Examples:

| Data Type | Example TTL |
|---|---:|
| Frequently changing dashboard metrics | 30–60 seconds |
| Product catalog data | 5–15 minutes |
| User profile data | 5–30 minutes |
| Application configuration | 5–60 minutes |
| Static reference data | 1–24 hours |
| Temporary verification data | A few minutes |

These are illustrative starting points, not universal defaults.

A production TTL should be determined by data freshness requirements, traffic patterns, update frequency, and cache capacity.

# 🗁 TTL and Cache Invalidation

TTL and cache invalidation solve related but different problems.

TTL expires cached entries after a configured duration.

Cache invalidation removes or updates cached entries when the underlying data changes.

For example:

1. A product is cached for ten minutes.
2. An administrator updates its price.
3. The application invalidates the product cache immediately.
4. The next read retrieves the updated price.
5. A new cache entry receives a fresh TTL.

TTL acts as an additional protection when explicit invalidation is delayed or fails.

It should not replace explicit invalidation when immediate freshness is required.

# 🗁 TTL and Cache Stampede

A cache stampede can occur when many frequently accessed entries expire around the same time.

Multiple requests may then attempt to reload the same data simultaneously.

```mermaid
flowchart TD
    A["Popular Cache Entries Expire"] --> B["Many Requests Receive Cache Miss"]
    B --> C["Concurrent Database Queries"]
    C --> D["Database Load Increases"]
    D --> E["Potential Performance Degradation"]
```

Common prevention techniques include:

* TTL jitter.
* Request coalescing.
* Single-flight loading.
* Distributed locks.
* Stale-while-revalidate.
* Background cache refresh.

# 🗁 TTL Jitter

TTL jitter introduces a small random variation in expiration times.

Instead of assigning exactly 600 seconds to every entry, an application can assign a duration within a range.

Example:

```javascript
function getJitteredTTL(baseTTL, jitterPercent = 10) {
  const variation = baseTTL * jitterPercent / 100;

  return Math.floor(
    baseTTL - variation +
    Math.random() * variation * 2
  );
}

const ttl = getJitteredTTL(600);

await cache.set("product:501", product, {
  ttl
});
```

For a base TTL of 600 seconds and 10% jitter, the resulting TTL is approximately 540–660 seconds.

This distributes expiration times and helps reduce synchronized cache misses.

# 🗁 TTL and Stale-While-Revalidate

Stale-While-Revalidate is a caching technique that allows an application to serve a previously cached value while refreshing it in the background.

It can reduce response latency when a cached entry becomes stale.

```mermaid
flowchart TD
    A["Request Arrives"] --> B{"Fresh Cache Available?"}
    B -->|Yes| C["Return Fresh Value"]
    B -->|No| D{"Stale Value Available?"}
    D -->|Yes| E["Return Stale Value"]
    E --> F["Refresh in Background"]
    D -->|No| G["Load from Database"]
    F --> H["Update Cache"]
    G --> H
```

This approach requires an explicit distinction between fresh, stale-but-servable, and fully expired data.

TTL alone does not implement Stale-While-Revalidate.

# 🗁 TTL and Negative Caching

Negative caching stores information about unsuccessful lookups.

For example, when a user does not exist, the application can temporarily cache that result.

```javascript
async function getUser(userId) {
  const key = `user:${userId}`;

  const cached = await cache.get(key);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const user = await database.getUser(userId);

  if (!user) {
    await cache.set(
      key,
      JSON.stringify({
        found: false
      }),
      {
        ttl: 30
      }
    );

    return null;
  }

  await cache.set(
    key,
    JSON.stringify({
      found: true,
      user
    }),
    {
      ttl: 300
    }
  );

  return user;
}
```

Negative cache entries should generally have shorter TTL values because previously missing data may become available.

The application must also distinguish a cached negative result from a cache miss.

# 🗁 TTL and Cache Memory Management

TTL can help control cache memory consumption by limiting how long entries remain eligible for use.

However, expiration does not guarantee immediate physical memory reclamation.

Some cache systems perform expiration lazily or periodically.

Memory usage also depends on:

* Entry size.
* Number of cache entries.
* Cache eviction policy.
* Access frequency.
* Expiration cleanup behavior.
* Cache capacity.

TTL and eviction policies solve different problems.

TTL controls entry lifetime, while eviction policies determine which entries are removed when the cache needs space.

# 🗁 Common TTL Mistakes

**TTL Too Long**

Cached data may remain outdated for an unacceptable period.

**TTL Too Short**

Frequent expiration increases database traffic and reduces cache hit rates.

**No TTL Configuration**

Entries may remain indefinitely unless explicitly invalidated or evicted.

**Synchronized Expiration**

Many entries may expire together and generate a sudden workload spike.

**Incorrect TTL Units**

Confusing seconds, milliseconds, and other time units can produce unexpected expiration behavior.

**Sliding TTL Without a Maximum Lifetime**

Frequently accessed entries may remain available longer than intended.

**Treating TTL as Immediate Synchronization**

TTL limits the lifetime of cached data but does not guarantee that changes become visible immediately.

# 🗁 TTL Monitoring

Important TTL-related metrics include:

| Metric | Purpose |
|---|---|
| Cache hit rate | Measures successful cache reads |
| Cache miss rate | Measures requests requiring fallback loading |
| Expiration count | Tracks expired entries |
| Average entry age | Measures typical cached-data age |
| Cache memory usage | Tracks memory consumption |
| Database fallback traffic | Measures load caused by expired or missing entries |
| Refresh failures | Tracks unsuccessful background refreshes |
| Expiration distribution | Identifies synchronized expiration patterns |

Monitoring these metrics helps determine whether TTL values are appropriate for the workload.

# 🗁 TTL Best Practices

* Choose TTL values based on data freshness requirements.
* Use shorter TTL values for frequently changing data.
* Use longer TTL values for stable reference data.
* Combine TTL with explicit invalidation when necessary.
* Introduce jitter for high-volume caches.
* Use sliding TTL for appropriate idle-expiration workloads.
* Enforce maximum lifetimes where required.
* Handle negative cache entries separately.
* Monitor expiration rates and cache hit ratios.
* Confirm TTL units in the cache provider's documentation.
* Consider cache stampede protection.
* Test expiration behavior under concurrent access.

# 🗁 TTL Implementation Checklist

**Configuration**

* [ ] Appropriate TTL values are defined.
* [ ] TTL units are verified.
* [ ] Maximum lifetimes are configured where needed.
* [ ] Expiration policies are documented.

**Correctness**

* [ ] Expired entries are treated as unavailable.
* [ ] Cache misses retrieve fresh data.
* [ ] Negative cache entries have appropriate TTL values.
* [ ] Explicit invalidation works independently of TTL.

**Performance**

* [ ] Cache hit and miss rates are monitored.
* [ ] Synchronized expiration is considered.
* [ ] TTL jitter is evaluated.
* [ ] Cache memory usage is tracked.

**Testing**

* [ ] Expiration behavior is tested.
* [ ] Sliding expiration is tested where applicable.
* [ ] Cache stampede scenarios are tested.
* [ ] Database fallback behavior is verified.

# 🗁 Summary

Time to Live (TTL) defines how long cached data remains valid before expiration.

Common expiration models include:

* Fixed TTL.
* Sliding TTL.
* Absolute expiration.

TTL helps control cached-data freshness and memory usage. It also works alongside explicit cache invalidation, eviction policies, and refresh strategies.

A well-designed TTL policy balances cache hit rates, database load, memory consumption, and acceptable data freshness.
