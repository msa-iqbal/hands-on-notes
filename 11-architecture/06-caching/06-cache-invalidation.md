# Cache Invalidation

Cache Invalidation is the process of removing, expiring, or updating cached data when it is no longer valid or when the original data changes.

A cache stores copies of data to improve application performance. However, cached values can become outdated when the underlying data changes.

Cache invalidation ensures that applications do not continue using obsolete cached values beyond the intended consistency requirements.

It is one of the most important challenges in caching systems because a cache must balance performance, freshness, and consistency.

Cache invalidation is commonly used in:

* Database-backed applications.
* Distributed caching systems.
* REST APIs.
* Content delivery networks.
* Microservices.
* Frequently updated application data.

# 🗁 What Is Cache Invalidation?

Suppose an application stores a user's profile in a cache.

Initially, the database contains:

```json
{
  "id": 101,
  "name": "Muhammad",
  "city": "Dhaka"
}
```

The application retrieves the profile and stores it in the cache.

Later, the user changes their city to Gazipur.

The database is updated, but the cache still contains the previous value.

```mermaid
flowchart TD
    A["Application"] --> B["Database"]
    B --> C["Cache Stores User Data"]
    D["User Updates City"] --> B
    B --> E["Database Contains New Value"]
    C --> F["Cache Contains Old Value"]
    F --> G["Stale Cache Data"]
```

The cached value is now stale.

Cache invalidation solves this problem by removing or updating the outdated cache entry.

# 🗁 Why Cache Invalidation Is Necessary

Cached data is a temporary representation of the original data.

When the original data changes, the cache may no longer represent the current state.

Without invalidation, applications can experience:

* Stale data.
* Incorrect application responses.
* Inconsistent user interfaces.
* Incorrect calculations.
* Outdated product information.
* Unexpected behavior across application instances.

For example, an e-commerce application must avoid displaying an outdated product price after a successful price update.

Cache invalidation helps maintain the expected freshness of cached information.

# 🗁 Cache Invalidation Workflow

A basic invalidation workflow looks like this:

1. The application updates the original data.
2. The application identifies affected cache entries.
3. The outdated entries are removed or updated.
4. A subsequent read retrieves fresh data.
5. The cache stores the newly retrieved value when appropriate.

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Database
    participant C as Cache

    A->>D: Update Product
    D-->>A: Update Successful
    A->>C: Invalidate Product Cache
    C-->>A: Cache Entry Removed

    A->>C: Read Product
    C-->>A: Cache Miss
    A->>D: Load Updated Product
    D-->>A: Return Updated Product
    A->>C: Store Fresh Product
    A-->>A: Return Product
```

The exact sequence depends on the caching strategy and the consistency requirements.

# 🗁 Cache Deletion

Cache deletion is the simplest invalidation technique.

When the original data changes, the application removes the corresponding cache entry.

Example:

```javascript
async function updateUser(userId, updates) {
  const updatedUser = await database.updateUser(
    userId,
    updates
  );

  await cache.delete(`user:${userId}`);

  return updatedUser;
}
```

The next request encounters a cache miss and retrieves the latest data from the database.

Advantages:

* Simple implementation.
* Prevents continued use of the deleted entry.
* Works naturally with Cache-Aside.
* Avoids manually reconstructing cached values.

Disadvantages:

* The next request must access the database.
* Cache deletion failures require handling.
* Related cache entries may also need invalidation.

# 🗁 Cache Update

Instead of deleting a cache entry, an application can update it with the latest persisted value.

Example:

```javascript
async function updateUser(userId, updates) {
  const updatedUser = await database.updateUser(
    userId,
    updates
  );

  await cache.set(
    `user:${userId}`,
    JSON.stringify(updatedUser)
  );

  return updatedUser;
}
```

This approach keeps the cache populated after a successful write.

It is useful when the updated record is frequently accessed.

However, updating a cache entry correctly requires knowing all relevant cached representations and maintaining their consistency.

# 🗁 Time-Based Invalidation

Time-based invalidation removes cached data after a predefined duration.

This is commonly implemented through Time to Live (TTL).

For example:

```javascript
await cache.set(
  "products:featured",
  JSON.stringify(products),
  {
    ttl: 300
  }
);
```

The cached value expires after 300 seconds, assuming the cache provider supports this TTL interface.

Time-based invalidation is useful when immediate synchronization is unnecessary.

It does not guarantee that cached data remains fresh during its lifetime.

A separate TTL-focused document covers expiration behavior and configuration in detail.

# 🗁 Invalidation Strategies

Different applications use different invalidation strategies.

Common approaches include:

* Time-based expiration.
* Write-based invalidation.
* Explicit deletion.
* Event-driven invalidation.
* Version-based invalidation.
* Tag-based invalidation.

The appropriate strategy depends on how frequently data changes and how quickly updates must become visible.

# 🗁 Write-Based Invalidation

Write-based invalidation removes cached data whenever the original data is modified.

For example:

```javascript
async function updateProduct(productId, updates) {
  const product = await database.updateProduct(
    productId,
    updates
  );

  await cache.delete(`product:${productId}`);

  return product;
}
```

This approach is useful when the application controls all relevant write operations.

However, it can fail when data is modified outside the application, such as through administrative database tools or another service.

# 🗁 Event-Driven Invalidation

Event-driven invalidation uses events to notify interested services that cached data has changed.

For example, when a product is updated, the product service publishes an event.

Other services consume the event and invalidate their corresponding cache entries.

```mermaid
flowchart TD
    A["Product Service"] --> B["Update Database"]
    B --> C["Publish ProductUpdated Event"]
    C --> D["Message Broker"]
    D --> E["Catalog Service"]
    D --> F["Search Service"]
    D --> G["Recommendation Service"]
    E --> H["Invalidate Catalog Cache"]
    F --> I["Invalidate Search Cache"]
    G --> J["Invalidate Recommendation Cache"]
```

Example event:

```json
{
  "eventId": "evt-1001",
  "eventType": "ProductUpdated",
  "productId": 501,
  "version": 12,
  "occurredAt": "2026-12-02T09:30:00Z"
}
```

Advantages:

* Supports distributed applications.
* Reduces direct service dependencies.
* Allows multiple consumers to react to changes.
* Supports centralized change notification.

Disadvantages:

* Events may be delayed.
* Events may be delivered more than once.
* Consumers may become temporarily unavailable.
* Event ordering must be considered.

A reliable event-delivery mechanism is important when invalidation must not be lost.

# 🗁 Version-Based Invalidation

Version-based invalidation uses version identifiers to distinguish different representations of the same data.

For example:

```text
product:501:v11
product:501:v12
```

When a product changes, the application moves to a new version.

Old cache entries are no longer referenced by the current version.

```mermaid
flowchart TD
    A["Product Updated"] --> B["Increment Version"]
    B --> C["Current Version: 12"]
    C --> D["Read product:501:v12"]
    E["Old Cache: product:501:v11"] --> F["No Longer Referenced"]
```

Advantages:

* Avoids some deletion coordination problems.
* Helps distinguish old and new values.
* Useful in distributed caching systems.

Disadvantages:

* Old entries may remain until expiration.
* Version management adds complexity.
* Version reads must themselves be reliable.

# 🗁 Tag-Based Invalidation

Tag-based invalidation associates multiple cache entries with a shared logical tag.

For example, an e-commerce application may cache:

```text
product:501
product:502
category:electronics
category:featured
```

Several entries may share the tag:

```text
category:electronics
```

When the electronics category changes, all related entries can be invalidated.

```mermaid
flowchart TD
    A["Electronics Category Updated"] --> B["Find Related Cache Tag"]
    B --> C["Invalidate Tagged Entries"]
    C --> D["product:501"]
    C --> E["product:502"]
    C --> F["category:electronics"]
```

Tag-based invalidation is useful when one change affects multiple cached resources.

It requires a cache system that supports tag tracking or an application-managed mapping between tags and keys.

# 🗁 Cache Invalidation in Distributed Systems

Distributed applications may have multiple application instances and cache nodes.

An update performed by one instance may not automatically invalidate entries held by other instances.

```mermaid
flowchart TD
    A["Application Instance A"] --> D["Shared Database"]
    B["Application Instance B"] --> D
    C["Application Instance C"] --> D

    A --> E["Cache Node A"]
    B --> F["Cache Node B"]
    C --> G["Cache Node C"]

    A --> H["Update Product"]
    H --> D
    H --> I["Invalidation Event"]
    I --> E
    I --> F
    I --> G
```

Distributed invalidation can use:

* Shared cache infrastructure.
* Publish/subscribe messaging.
* Invalidation events.
* Version identifiers.
* Distributed cache management.
* Coordinated expiration policies.

A shared cache reduces some cross-instance invalidation problems, but it does not eliminate replication lag or failures in distributed cache infrastructure.

# 🗁 Cache Invalidation Race Conditions

A race condition can occur when an application loads data while another operation updates and invalidates the same cache entry.

Consider this sequence:

1. Request A reads an old value from the database.
2. Request B updates the database.
3. Request B invalidates the cache.
4. Request A finishes loading the old value.
5. Request A writes the old value into the cache.

The cache now contains stale data even though invalidation succeeded.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant D as Database
    participant C as Cache

    A->>C: Read Product
    C-->>A: Cache Miss
    A->>D: Load Product Version 10

    B->>D: Update Product to Version 11
    D-->>B: Update Successful
    B->>C: Invalidate Product
    C-->>B: Entry Removed

    D-->>A: Return Version 10
    A->>C: Store Version 10
    Note over C: Stale value reintroduced
```

Possible solutions include:

* Version-based cache writes.
* Conditional updates.
* Distributed locking where justified.
* Shorter cache lifetimes.
* Revalidation before storing.
* Consistent invalidation event handling.

Version checks are particularly useful because they can prevent an older database result from overwriting a newer cached version.

# 🗁 Cache Invalidation Failure Handling

Cache invalidation can fail because of:

* Cache server unavailability.
* Network failures.
* Authentication errors.
* Incorrect cache keys.
* Messaging failures.
* Consumer processing errors.

The application should define what happens when invalidation fails after a database update succeeds.

Possible approaches include:

* Retry invalidation.
* Publish a durable invalidation event.
* Record pending invalidation work.
* Use a transactional outbox.
* Apply a bounded TTL as a fallback.
* Alert when invalidation remains unresolved.

For critical workflows, an application should not silently ignore invalidation failures.

# 🗁 Transactional Outbox for Invalidation

The transactional outbox pattern can improve reliability when a database update must trigger a cache invalidation event.

The application writes both the business data and an outbox event within the same database transaction.

A background publisher later sends the event to a message broker.

```mermaid
flowchart TD
    A["Application Update"] --> B["Database Transaction"]
    B --> C["Update Business Record"]
    B --> D["Insert Outbox Event"]
    C --> E["Commit Transaction"]
    D --> E
    E --> F["Outbox Publisher"]
    F --> G["Message Broker"]
    G --> H["Cache Consumer"]
    H --> I["Invalidate Cache Entry"]
```

This prevents the common failure where the database commits successfully but the application crashes before publishing the invalidation event.

Consumers should still be idempotent because events may be delivered more than once.

# 🗁 Cache Invalidation and Cache Stampede

Invalidating a frequently accessed cache entry can cause many requests to encounter a cache miss simultaneously.

If all requests attempt to retrieve the same data from the database, the database may experience a sudden load increase.

This problem is commonly associated with cache stampedes.

Possible solutions include:

* Request coalescing.
* Single-flight loading.
* Distributed locks.
* Stale-while-revalidate.
* Controlled cache warming.
* Randomized expiration.

Cache invalidation should therefore consider both data correctness and the load generated by subsequent cache misses.

# 🗁 Cache Invalidation Best Practices

* Define which operations invalidate each cache key.
* Keep cache key construction consistent.
* Invalidate only the affected data where possible.
* Prefer reliable invalidation events for distributed systems.
* Use version checks when concurrent updates are possible.
* Make invalidation consumers idempotent.
* Handle invalidation failures explicitly.
* Monitor invalidation latency and failures.
* Avoid relying exclusively on long TTL values for frequently changing critical data.
* Consider cache stampede protection.
* Test updates from every service that can modify the underlying data.
* Document acceptable stale-data windows.

# 🗁 Cache Invalidation Testing Checklist

**Basic Behavior**

* [ ] Cache entries are removed after relevant updates.
* [ ] Updated values are available after invalidation.
* [ ] Unrelated cache entries remain available.
* [ ] Missing cache entries are handled correctly.

**Distributed Behavior**

* [ ] Multiple application instances receive invalidation events.
* [ ] Duplicate events do not cause incorrect behavior.
* [ ] Delayed events are handled.
* [ ] Offline consumers recover pending events.

**Failure Handling**

* [ ] Cache unavailability is tested.
* [ ] Database update and cache invalidation failures are tested separately.
* [ ] Retry behavior is verified.
* [ ] Pending invalidation work can be recovered.

**Performance**

* [ ] Invalidation latency is measured.
* [ ] Cache stampedes are considered.
* [ ] Database load after invalidation is monitored.
* [ ] Large-scale invalidation operations are tested.

# 🗁 Summary

Cache Invalidation is the process of removing, updating, or expiring cached data when it becomes outdated.

Common invalidation strategies include:

* Explicit cache deletion.
* Cache updates.
* Time-based expiration.
* Write-based invalidation.
* Event-driven invalidation.
* Version-based invalidation.
* Tag-based invalidation.

In distributed systems, reliable invalidation requires careful handling of concurrent updates, event delivery, failures, and stale-data windows.

A good invalidation strategy balances cache performance with the application's consistency requirements.
