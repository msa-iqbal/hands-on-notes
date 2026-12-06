# Write-Through Caching

Write-Through Caching is a caching strategy in which every write operation passes through the cache layer, which coordinates updating both the cache and the original data source.

When an application writes new data or modifies existing data, the caching system ensures that the corresponding cached value is updated as part of the write operation.

This approach helps keep cached data synchronized with the original data source and reduces the likelihood of serving outdated values after successful writes.

Write-Through caching is commonly used in:

* Enterprise applications.
* Database-backed systems.
* Distributed caching architectures.
* High-read applications with frequent updates.
* Systems requiring predictable cache freshness.

# 🗁 What Is Write-Through Caching?

In Write-Through caching, the application sends write operations to the cache layer rather than independently updating the database and cache.

The cache coordinates the write to the original data source.

After the underlying write succeeds, the cache updates its stored value.

The application typically receives a successful response only after the required write operations have completed.

```mermaid id="p7x3km"
flowchart TD
    A["Application Write Request"] --> B["Write-Through Cache"]
    B --> C["Update Original Data Source"]
    C --> D{"Write Successful?"}
    D -->|Yes| E["Update Cache Entry"]
    D -->|No| F["Return Failure"]
    E --> G["Return Success"]
```

The exact ordering and failure-handling behavior depend on the cache implementation.

# 🗁 Write-Through Architecture

A typical Write-Through architecture contains three components:

**Application**

Sends write operations through the caching interface.

**Cache Layer**

Coordinates the write and maintains the corresponding cached representation.

**Original Data Source**

Stores the authoritative application data.

```mermaid id="k3w8qb"
flowchart LR
    A["Application"] --> B["Cache Layer"]
    B --> C["Database"]
    C --> D["Write Result"]
    D --> B
    B --> E["Update Cache"]
    E --> A
```

The application does not need to independently implement every cache update operation.

# 🗁 How Write-Through Works

A typical Write-Through workflow follows these steps:

1. The application receives a write request.
2. The application sends the operation to the cache layer.
3. The cache forwards the write to the original data source.
4. The original data source processes the operation.
5. The cache receives the write result.
6. If the write succeeds, the cache updates the corresponding entry.
7. The application receives the operation result.

This ensures that the cache update is coordinated with the write operation.

# 🗁 Write-Through Read Operation

After a successful Write-Through operation, subsequent reads can retrieve the updated value from the cache.

```mermaid id="q4n9vz"
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant D as Database

    A->>C: Write Updated User
    C->>D: Update User Record
    D-->>C: Write Successful
    C->>C: Update Cached User
    C-->>A: Write Successful

    A->>C: Read User
    C-->>A: Return Updated Cached User
```

This behavior reduces the likelihood that subsequent reads will return an older cached version after the write has completed successfully.

# 🗁 Write-Through Write Example

Consider a user-management application that updates user information.

A simplified implementation can be represented as follows:

```javascript id="z7q2mp"
class WriteThroughCache {
  constructor(storage, repository) {
    this.storage = storage;
    this.repository = repository;
  }

  async set(key, value) {
    const result = await this.repository.save(key, value);

    await this.storage.set(
      key,
      JSON.stringify(result)
    );

    return result;
  }
}
```

Usage:

```javascript id="a1v6kc"
const userCache = new WriteThroughCache(
  cacheStorage,
  userRepository
);

async function updateUser(userId, updates) {
  const key = `user:${userId}`;

  const updatedUser = {
    id: userId,
    ...updates
  };

  return userCache.set(key, updatedUser);
}
```

This example demonstrates the coordination between the original data source and cache.

A production implementation should use the repository's actual persisted result rather than assuming that the submitted object represents the final stored record.

# 🗁 Write-Through with Database Persistence

The database remains the authoritative source of data in most Write-Through architectures.

The cache should only be updated after the database confirms that the operation succeeded.

Example:

```javascript id="x4k8nw"
async function updateUser(userId, updates) {
  const updatedUser = await database.updateUser(
    userId,
    updates
  );

  if (!updatedUser) {
    throw new Error("User update failed");
  }

  await cache.set(
    `user:${userId}`,
    JSON.stringify(updatedUser)
  );

  return updatedUser;
}
```

This ordering prevents the application from intentionally caching a value before the database update succeeds.

However, a cache failure after a successful database write can still leave the cache outdated.

Write-Through does not automatically provide an atomic transaction across independent database and cache systems.

# 🗁 Write-Through Failure Handling

A Write-Through operation involves two separate operations:

* Persisting data to the original source.
* Updating the cache.

These operations may not succeed together.

Consider this scenario:

1. The database successfully updates a user record.
2. The cache update fails.
3. The database contains the new value.
4. The cache still contains the previous value.

This creates a consistency problem.

Possible handling strategies include:

* Retry the cache update.
* Invalidate the affected cache entry.
* Publish a reliable invalidation event.
* Use an outbox mechanism.
* Use short TTL values.
* Reconcile cache entries asynchronously.

The application should avoid returning a result that implies both systems are synchronized when the cache update has failed.

# 🗁 Write-Through Failure Flow

```mermaid id="b5n2qj"
flowchart TD
    A["Application Write"] --> B["Database Update"]
    B --> C{"Database Successful?"}
    C -->|No| D["Return Failure"]
    C -->|Yes| E["Update Cache"]
    E --> F{"Cache Update Successful?"}
    F -->|Yes| G["Return Success"]
    F -->|No| H["Retry or Invalidate Cache"]
    H --> I["Record Synchronization Failure"]
    I --> J["Return Result According to Consistency Policy"]
```

A cache update failure after a successful database commit should be treated as a synchronization problem, not as proof that the database write failed.

# 🗁 Write-Through and Data Consistency

Write-Through caching helps coordinate cache updates with database writes.

However, consistency depends on the implementation.

Important considerations include:

* Write ordering.
* Cache update failures.
* Concurrent writes.
* Cache invalidation.
* Multiple application instances.
* Database transaction results.
* Distributed cache replication.

A cache update should reflect the actual persisted result, including generated identifiers, normalized values, and database-side changes.

# 🗁 Concurrent Write Operations

Concurrent writes can create cache consistency problems.

For example:

1. Request A updates a user's name to `Alice`.
2. Request B updates the same user's name to `Bob`.
3. Both requests update the database.
4. Their cache updates complete in a different order.

If the cache receives the older result last, it may contain a value that no longer matches the database.

Possible solutions include:

* Optimistic concurrency control.
* Version numbers.
* Conditional cache updates.
* Serialized updates per key.
* Database-generated version identifiers.
* Event ordering.

Example versioned cache entry:

```json id="d3k7wf"
{
  "id": 101,
  "name": "Bob",
  "version": 12
}
```

The cache can reject an update with an older version if its implementation supports conditional writes.

# 🗁 Write-Through vs Cache-Aside

These strategies have different responsibilities.

| Aspect | Write-Through | Cache-Aside |
|---|---|---|
| Write handling | Cache coordinates database and cache updates | Application updates database and usually invalidates cache |
| Cache population | Often updated during writes | Usually populated after a cache miss |
| Read behavior | Depends on the associated read strategy | Application checks cache first |
| Data loading | Not its primary responsibility | Application loads missing data |
| Main benefit | Coordinated cache updates | Simple and flexible implementation |
| Main concern | Additional write latency | Stale entries after failed invalidation |

Write-Through is useful when the application wants cache updates to be part of the write workflow.

Cache-Aside is useful when reads dominate and cache population should happen on demand.

# 🗁 Write-Through vs Write-Behind

Write-Through and Write-Behind differ mainly in when the original data source is updated.

| Aspect | Write-Through | Write-Behind |
|---|---|---|
| Database update | During the write operation | Deferred |
| Cache update | During the write operation | Immediately |
| Write latency | Includes source update latency | Can be lower |
| Durability concern | Cache synchronization failure | Pending writes may be lost |
| Complexity | Coordination between writes | Queueing, persistence, ordering, recovery |
| Typical use | Applications needing coordinated updates | Workloads that can tolerate deferred persistence |

Write-Through prioritizes coordinated persistence.

Write-Behind prioritizes faster cache writes and delayed persistence.

# 🗁 Write-Through vs Read-Through

These strategies address different operations.

| Aspect | Read-Through | Write-Through |
|---|---|---|
| Primary operation | Reading | Writing |
| Cache miss | Cache invokes a loader | Not its main responsibility |
| Write behavior | Depends on a separate write strategy | Cache coordinates the write |
| Main purpose | Simplify missing-data retrieval | Keep cache updated during writes |

They can be combined into a single caching architecture.

A system using both strategies can retrieve missing data through a loader and coordinate updates through a Write-Through mechanism.

# 🗁 Write-Through Advantages

**Improved Cache Freshness**

Successful writes can update the cached value immediately.

**Reduced Stale Reads**

Subsequent requests can retrieve the updated value from the cache.

**Centralized Write Handling**

The cache abstraction coordinates the write process.

**Predictable Write Workflow**

Cache updates become part of the application's defined write sequence.

**Suitable for Read-Heavy Workloads**

Frequently read data can remain available in the cache after updates.

# 🗁 Write-Through Disadvantages

**Additional Write Latency**

The write operation includes the time required to update the original source and cache.

**Cache Failure Handling**

A cache update may fail after the original data source has committed the write.

**Distributed Consistency Challenges**

Multiple cache instances may require synchronization.

**More Complex Write Coordination**

The implementation must handle partial failures and concurrent updates.

**Additional Cache Traffic**

Every relevant write operation produces cache operations, including data that may rarely be read.

# 🗁 Write-Through Use Cases

Write-Through caching is useful when frequently accessed data is also updated regularly.

Common use cases include:

**User Profiles**

Update cached user information when profile changes are persisted.

**Product Catalogs**

Keep frequently accessed product details current after successful updates.

**Application Configuration**

Coordinate changes to configuration records and cached representations.

**Account Metadata**

Maintain updated non-authoritative account metadata in the cache.

**Reference Data**

Update cached categories, labels, and other frequently accessed records.

For financial balances, transaction state, and other critical data, the database or transactional system should remain authoritative. Cache updates must not replace transactional correctness.

# 🗁 Write-Through Best Practices

* Persist data to the authoritative source before updating the cache.
* Use the actual persisted result for cache updates.
* Handle cache update failures explicitly.
* Consider invalidating the cache when synchronization fails.
* Use versioning to manage concurrent updates.
* Monitor database and cache write latency.
* Avoid caching data that has little reuse value.
* Define consistency expectations across application instances.
* Use reliable events when cache synchronization must survive process failures.
* Test partial failures and concurrent writes.

# 🗁 Write-Through Implementation Checklist

**Architecture**

* [ ] The cache is integrated into the write path.
* [ ] The authoritative data source is identified.
* [ ] Cache keys are consistent.
* [ ] Write responsibilities are documented.

**Write Operations**

* [ ] Database writes complete before cache updates.
* [ ] Persisted values are used for cache updates.
* [ ] Failed database writes do not update the cache.
* [ ] Cache update failures are handled.

**Consistency**

* [ ] Concurrent updates are considered.
* [ ] Cache invalidation is available.
* [ ] Versioning is considered where needed.
* [ ] Distributed synchronization behavior is documented.

**Monitoring and Testing**

* [ ] Cache write failures are monitored.
* [ ] Write latency is measured.
* [ ] Partial failures are tested.
* [ ] Concurrent writes are tested.
* [ ] Recovery procedures are defined.

# 🗁 Summary

Write-Through Caching is a strategy in which cache updates are coordinated with writes to the original data source.

Its typical workflow is:

1. The application sends a write operation through the cache layer.
2. The cache coordinates the database update.
3. The database confirms the write.
4. The cache updates the corresponding entry.
5. The application receives the result.

Write-Through caching can improve cache freshness and reduce stale reads after successful writes.

However, it introduces additional write latency and requires careful handling of partial failures, concurrent updates, and distributed consistency.
