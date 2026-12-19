# Cache Invalidation

Cache invalidation is the process of removing, updating, or marking cached data as stale when the original data changes.

A cache stores copies of data to improve performance. However, cached data can become outdated when the underlying database or another source of truth is modified.

Cache invalidation ensures that applications do not continue serving outdated information beyond an acceptable consistency window.

For example, imagine an application caches a user's profile:

```text
Database:
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}

Cache:
user:101 -> {
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

Alice changes her email address.

The database now contains:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice.new@example.com"
}
```

But the cache still contains the old email address.

Until the cache is invalidated or refreshed, the application may return outdated information.

```text
Application
    |
    v
Database Updated
    |
    v
Cached Data Becomes Stale
    |
    v
Invalidate Cache
    |
    v
Next Read Loads Fresh Data
```

# 🗁 Why Cache Invalidation Matters

Cache invalidation is important because cached data is a copy of another data source, not necessarily the authoritative version.

Without an appropriate invalidation strategy, applications can experience:

* Stale user profiles and account information.
* Incorrect product prices and inventory quantities.
* Outdated search results.
* Inconsistent dashboards and analytics.
* Incorrect permissions and authorization decisions.
* Unexpected behavior across multiple application instances.
* Data inconsistencies between services.

Consider an e-commerce application:

```text
Product price in database: $100
Product price in cache:    $80
```

If the product price changes to $100 but the cache continues returning $80, customers may see incorrect pricing.

The application must invalidate or update the relevant cached entry after the database changes.

# 🗁 Cache Invalidation vs Cache Expiration

Cache invalidation and cache expiration are related but different concepts.

| Cache Invalidation | Cache Expiration |
| --- | --- |
| Explicitly removes or updates cached data | Automatically removes or expires data after a configured lifetime |
| Usually triggered by data changes | Usually triggered by TTL |
| Can happen immediately after a successful write | Happens when the expiration time is reached |
| Requires an invalidation mechanism | Requires an expiration configuration |
| Helps maintain data freshness | Limits how long stale data can remain |

For example:

```typescript
// Explicit invalidation
await redis.del("user:101");

// Automatic expiration
await redis.set("user:101", JSON.stringify(user), {
  EX: 300,
});
```

TTL is useful as a safety mechanism, but it does not guarantee immediate consistency.

# 🗁 Delete-Based vs Update-Based Invalidation

There are two common approaches to handling cached data after a database change.

**Delete-Based Invalidation**

Remove the cached entry when the underlying data changes.

```typescript
await database.users.update({
  where: { id: 101 },
  data: {
    name: "Alice Updated",
  },
});

await redis.del("user:101");
```

When the next request needs the user, the application loads fresh data from the database and repopulates the cache.

Advantages:

* Simple implementation.
* Avoids manually reconstructing cached objects.
* Works naturally with Cache-Aside.
* Reduces the risk of updating cached data incorrectly.

Disadvantages:

* The next read may require a database query.
* Related cache entries may also need invalidation.
* A failure between the database update and cache deletion can leave stale data.

**Update-Based Invalidation**

Update the cached value directly after modifying the database.

```typescript
const updatedUser = await database.users.update({
  where: { id: 101 },
  data: {
    name: "Alice Updated",
  },
});

await redis.set(
  "user:101",
  JSON.stringify(updatedUser),
  {
    EX: 300,
  },
);
```

Advantages:

* The next read can immediately use the updated cache.
* Useful when cached data is frequently accessed.
* Can reduce database reads after writes.

Disadvantages:

* Requires correctly rebuilding the cached representation.
* Related cache entries may remain stale.
* Concurrent updates can overwrite newer cache values with older ones.
* Cache update failures require additional handling.

For most Cache-Aside applications, delete-based invalidation is a practical default.

# 🗁 Invalidation During Create, Update, and Delete

Cache invalidation must account for different database operations.

**Create Operation**

Creating a record may affect:

* The individual record cache.
* Collection caches.
* Search results.
* Pagination caches.
* Aggregate or dashboard caches.

Example:

```typescript
async function createUser(input: CreateUserInput) {
  const user = await database.users.create({
    data: input,
  });

  await redis.del("users:list");

  return user;
}
```

The application invalidates the cached user collection because its contents have changed.

**Update Operation**

Updating a record usually requires invalidating both the individual record and relevant collections.

```typescript
async function updateUser(
  id: number,
  input: UpdateUserInput,
) {
  const user = await database.users.update({
    where: { id },
    data: input,
  });

  await redis.del(`user:${id}`);
  await redis.del("users:list");

  return user;
}
```

**Delete Operation**

Deleting a record requires invalidating its individual cache and any collections that might contain it.

```typescript
async function deleteUser(id: number) {
  await database.users.delete({
    where: { id },
  });

  await redis.del(`user:${id}`);
  await redis.del("users:list");
}
```

A production implementation may need to invalidate additional search, pagination, relationship, and aggregate caches.

# 🗁 Cache-Aside Invalidation Order

In the Cache-Aside pattern, the application manages the cache explicitly.

A common write sequence is:

```text
1. Update the database
2. Delete the cached entry
3. Return the result
```

Example:

```typescript
async function updateProduct(
  id: number,
  price: number,
) {
  const product = await database.products.update({
    where: { id },
    data: { price },
  });

  await redis.del(`product:${id}`);

  return product;
}
```

Why update the database first?

The database is the source of truth. If the cache is deleted before the database update succeeds, another request may read the old database value and repopulate the cache with stale data.

Consider this sequence:

```text
Request A:
    Delete cache
        |
        v
Request B:
    Cache miss
        |
        v
    Read old database value
        |
        v
    Repopulate cache with old value
        |
        v
Request A:
    Update database
```

The database now contains the new value, but the cache contains the old value.

Updating the database first and deleting the cache afterward avoids this particular ordering problem.

However, it does not eliminate every race condition.

# 🗁 Failure Windows in Cache Invalidation

Consider this sequence:

```text
Database update succeeds
        |
        v
Application crashes
        |
        v
Cache invalidation never happens
```

The database contains fresh data, but the cache remains stale.

Another failure can occur when Redis is temporarily unavailable:

```typescript
async function updateProduct(
  id: number,
  price: number,
) {
  const product = await database.products.update({
    where: { id },
    data: { price },
  });

  try {
    await redis.del(`product:${id}`);
  } catch (error) {
    console.error("Cache invalidation failed:", error);
  }

  return product;
}
```

This example allows the database operation to succeed even if Redis is unavailable. However, it does not guarantee that the stale cache will eventually be invalidated.

Possible mitigation strategies include:

* Retrying failed invalidation operations.
* Recording invalidation events for later processing.
* Using an outbox pattern.
* Applying short TTLs as a fallback.
* Tracking invalidation failures.
* Temporarily bypassing affected cache entries when necessary.

The appropriate strategy depends on the application's consistency requirements.

# 🗁 Write-Through and Write-Behind Considerations

Invalidation behavior depends on the caching strategy.

**Write-Through**

In Write-Through caching, the application writes data to the cache and database as part of the write workflow.

A typical flow is:

```text
Application
    |
    v
Write Operation
    |
    +------> Database
    |
    +------> Cache
```

When a record changes, the application must ensure that the cache receives the correct updated value or that the previous value is removed.

If the database and cache are separate systems, they do not automatically share one atomic transaction.

**Write-Behind**

In Write-Behind caching, the application writes to the cache first and persists changes to the database asynchronously.

```text
Application
    |
    v
Cache Updated
    |
    v
Background Persistence
    |
    v
Database Updated
```

Invalidation becomes more complicated because the database may temporarily lag behind the cache.

If the cache is invalidated before the database write completes, a subsequent cache miss might load old data from the database.

Write-Behind systems therefore need carefully coordinated persistence, failure recovery, and cache refresh behavior.

# 🗁 Cache Key Design and Invalidation

Cache invalidation becomes easier when cache keys follow a consistent naming convention.

Example:

```text
user:101
user:102

users:list
users:active

product:501
product:502

products:list
products:category:electronics
```

A predictable key structure makes related cache entries easier to identify.

For example, updating product `501` may require invalidating:

```text
product:501
products:list
products:category:electronics
products:search:phone
products:page:1
```

The challenge is that applications often create many derived cache entries.

A single database record may appear in multiple:

* Lists.
* Search results.
* Category pages.
* Pagination results.
* Dashboard summaries.
* Recommendation results.

Invalidating only the individual record does not guarantee that all derived representations are fresh.

# 🗁 Collection and Query Cache Invalidation

Collection caches are often more difficult to invalidate than individual record caches.

Consider:

```text
products:list
products:category:electronics
products:search:laptop
products:page:1
products:page:2
```

If a product changes its category, both the old and new category collections may become stale.

If a product's name changes, search results may also become outdated.

One simple approach is to invalidate the entire collection namespace:

```typescript
async function updateProductCategory(
  id: number,
  category: string,
) {
  const product = await database.products.update({
    where: { id },
    data: { category },
  });

  await redis.del(
    `product:${id}`,
    "products:list",
    "products:category:electronics",
    `products:category:${category}`,
  );

  return product;
}
```

The example assumes the previous category is known to be `electronics`. In a real implementation, retrieve the previous category before updating so that both old and new collections can be invalidated correctly.

Broad invalidation is simple but can cause a temporary reduction in cache hit rates.

# 🗁 Pattern-Based Invalidation with Redis SCAN

Redis supports several commands for finding and deleting keys.

For example:

```text
products:*
```

A naive approach might use:

```redis
KEYS products:*
```

However, `KEYS` scans the entire keyspace and can block Redis while processing a large dataset. Avoid using it for routine production invalidation on large keyspaces.

Use `SCAN` instead.

`SCAN` incrementally iterates through the keyspace.

Example Redis CLI:

```redis
SCAN 0 MATCH products:* COUNT 100
```

The response contains:

* A cursor for the next iteration.
* A batch of matching keys.

A cursor of `0` indicates that iteration is complete.

Node.js example using `node-redis`:

```typescript
async function deleteKeysByPattern(
  pattern: string,
): Promise<number> {
  let cursor = "0";
  let deleted = 0;

  do {
    const result = await redis.scan(cursor, {
      MATCH: pattern,
      COUNT: 100,
    });

    cursor = result.cursor;

    if (result.keys.length > 0) {
      deleted += await redis.del(result.keys);
    }
  } while (cursor !== "0");

  return deleted;
}
```

Usage:

```typescript
await deleteKeysByPattern("products:*");
```

Important considerations:

* `SCAN` is incremental, not a snapshot.
* Keys can be added or removed while iteration is running.
* A key may appear more than once.
* The application should tolerate duplicate deletion attempts.
* `COUNT` is a work hint, not a guaranteed result count.
* In Redis Cluster, scanning must account for individual nodes and cluster topology.

For large keyspaces, use bounded batches and monitor the impact of invalidation work.

# 🗁 Deleting Large Numbers of Keys with UNLINK

Redis provides two common commands for deleting keys:

**DEL**

```redis
DEL product:501
```

`DEL` removes keys synchronously. The time required can depend on the complexity of the stored value.

**UNLINK**

```redis
UNLINK product:501
```

`UNLINK` removes keys from the keyspace immediately and reclaims their memory asynchronously.

It can be useful when deleting large values or many keys without making Redis perform all memory reclamation synchronously.

Node.js example:

```typescript
await redis.unlink(
  "product:501",
  "products:list",
  "products:category:electronics",
);
```

Both commands remove the specified keys. Choose based on the expected deletion workload and operational characteristics.

# 🗁 Tag-Based and Group Invalidation

Tag-based invalidation associates cached entries with logical groups.

For example:

```text
Cache entry:
product:501

Tags:
products
category:electronics
brand:acme
```

Another cache entry may share some of these tags:

```text
products:search:laptop

Tags:
products
category:electronics
```

When a product changes, the application can invalidate all entries associated with the relevant tags.

One implementation uses Redis Sets:

```text
tag:products
    |
    +-- product:501
    +-- products:search:laptop
    +-- products:category:electronics
```

Example:

```typescript
async function registerCacheTag(
  tag: string,
  cacheKey: string,
): Promise<void> {
  await redis.sAdd(
    `tag:${tag}`,
    cacheKey,
  );
}
```

Invalidating a tag:

```typescript
async function invalidateTag(
  tag: string,
): Promise<void> {
  const tagKey = `tag:${tag}`;

  const keys = await redis.sMembers(tagKey);

  if (keys.length > 0) {
    await redis.unlink(keys);
  }

  await redis.del(tagKey);
}
```

This is a basic implementation. It has important limitations:

* A large tag can contain many cache keys.
* Concurrent tag registration and invalidation can race.
* Tag membership must be cleaned up when entries expire or are removed.
* Large sets may require incremental processing.
* Cluster deployments may impose cross-slot restrictions on multi-key operations.

For more advanced systems, use versioned namespaces or generation counters.

# 🗁 Namespace and Versioned Cache Keys

Instead of deleting every cached entry, an application can change the namespace version.

For example:

```text
products:v1:501
products:v1:list
products:v1:category:electronics
```

After invalidation, the application increments the namespace version:

```text
products:v2:501
products:v2:list
products:v2:category:electronics
```

The old keys are no longer referenced by the application and eventually expire.

A simple implementation stores the current generation in Redis:

```typescript
async function getProductCacheVersion(): Promise<string> {
  return (
    await redis.get("products:cache-version")
  ) ?? "1";
}
```

Generating a cache key:

```typescript
async function getProductCacheKey(
  id: number,
): Promise<string> {
  const version = await getProductCacheVersion();

  return `products:v${version}:${id}`;
}
```

Invalidating the namespace:

```typescript
await redis.incr("products:cache-version");
```

Advantages:

* Avoids scanning and deleting many individual keys.
* Makes broad invalidation inexpensive.
* Reduces complexity for large collections.

Disadvantages:

* Old entries remain until expiration or eviction.
* Every relevant read must use the current version.
* Version changes must be coordinated across application instances.
* A version key itself becomes important shared state.

Namespace versioning is especially useful for invalidating large collections and query caches.

# 🗁 Event-Driven Cache Invalidation

In distributed applications, the service that changes data may not be the same service that owns every related cache.

Event-driven invalidation allows services to communicate data changes through events.

Example:

```text
Product Service
      |
      v
Update Database
      |
      v
Publish ProductUpdated Event
      |
      v
Message Broker
      |
      +----------------+
      |                |
      v                v
Catalog Service    Search Service
      |                |
      v                v
Invalidate Cache   Refresh Search Index
```

A domain event might look like:

```typescript
interface ProductUpdatedEvent {
  eventId: string;
  productId: number;
  updatedAt: string;
}
```

Publishing the event:

```typescript
await eventPublisher.publish(
  "product.updated",
  {
    eventId: crypto.randomUUID(),
    productId: 501,
    updatedAt: new Date().toISOString(),
  },
);
```

A consumer handles the event:

```typescript
async function handleProductUpdated(
  event: ProductUpdatedEvent,
): Promise<void> {
  await redis.del(
    `product:${event.productId}`,
    "products:list",
  );
}
```

This separates database writes from cache invalidation responsibilities.

# 🗁 Redis Pub/Sub vs Durable Messaging

Redis supports Pub/Sub for distributing messages to subscribers.

Example:

```typescript
await publisher.publish(
  "product-events",
  JSON.stringify({
    type: "product.updated",
    productId: 501,
  }),
);
```

A subscriber can listen for messages:

```typescript
await subscriber.subscribe(
  "product-events",
  async (message) => {
    const event = JSON.parse(message);

    if (event.type === "product.updated") {
      await redis.del(
        `product:${event.productId}`,
      );
    }
  },
);
```

Redis Pub/Sub is not durable.

If a subscriber is disconnected when a message is published, it misses that message. Redis does not retain it for later delivery.

For reliable event processing, consider:

* Redis Streams with consumer groups.
* RabbitMQ.
* Apache Kafka.
* Cloud-managed message queues.

Durable messaging systems provide mechanisms for retaining events and processing them later.

The application must still handle duplicate delivery, retries, consumer failures, and event ordering.

# 🗁 Idempotency and Retry Handling

A message consumer should ideally be idempotent.

An operation is idempotent when processing the same event multiple times does not produce an incorrect result.

For example:

```typescript
async function handleProductUpdated(
  event: ProductUpdatedEvent,
): Promise<void> {
  await redis.del(
    `product:${event.productId}`,
  );
}
```

Deleting the same key repeatedly is safe from a logical perspective.

However, more complex operations may require event deduplication.

For example, if processing an event sends an external notification or modifies another database record, duplicate handling becomes more important.

An event identifier can help:

```typescript
interface ProductUpdatedEvent {
  eventId: string;
  productId: number;
}
```

The consumer can record processed event IDs and ignore duplicates.

For durable systems, retries should use appropriate backoff, and permanently failing events should be moved to a dead-letter mechanism when supported.

# 🗁 The Transactional Outbox Pattern

One of the most important problems in event-driven invalidation is ensuring that a database update and its corresponding event are not lost independently.

Consider:

```text
1. Database update succeeds.
2. Application crashes before publishing event.
3. Cache invalidation never happens.
```

The transactional outbox pattern addresses this problem.

The application writes both the business change and an event record in the same database transaction.

```text
Database Transaction
    |
    +---- Update Product
    |
    +---- Insert Outbox Event
    |
    v
Commit
```

A separate worker reads unpublished outbox records and publishes them to the message broker.

```text
Database Outbox
      |
      v
Background Worker
      |
      v
Message Broker
      |
      v
Cache Invalidation Consumer
```

Conceptual TypeScript example:

```typescript
await database.transaction(async (tx) => {
  await tx.product.update({
    where: { id: 501 },
    data: { price: 120 },
  });

  await tx.outbox.create({
    data: {
      eventType: "product.updated",
      payload: JSON.stringify({
        productId: 501,
      }),
    },
  });
});
```

A background worker later publishes the outbox event and marks it as processed.

This provides reliable event recording as part of the database transaction.

The worker must still handle duplicate publication safely. A crash after publishing but before marking the record processed can result in the same event being published again.

# 🗁 Distributed Cache Invalidation

A distributed application may have multiple application instances and cache layers.

For example:

```text
             Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
        App A    App B    App C
          |        |        |
          +--------+--------+
                   |
              Shared Redis
                   |
                Database
```

If each application instance maintains its own in-memory cache, invalidating Redis alone is insufficient.

For example:

```text
App A Memory Cache: user:101 -> Old Data
App B Memory Cache: user:101 -> Old Data
Redis:              user:101 -> Old Data
Database:           user:101 -> New Data
```

A successful database update followed by Redis deletion does not automatically remove the entries stored in App A and App B.

Possible solutions include:

* Avoiding local caches for frequently changing data.
* Using short TTLs for local cache entries.
* Broadcasting invalidation events to every application instance.
* Using a shared distributed cache.
* Using versioned cache keys.
* Maintaining a centralized invalidation mechanism.

The correct approach depends on how much staleness the application can tolerate.

# 🗁 Race Conditions During Cache Invalidation

Cache invalidation can still fail to maintain freshness when reads and writes happen concurrently.

Consider this sequence:

```text
Request A: Read Product
    |
    v
Cache Miss
    |
    v
Read Old Database Value
    |
    +-----------------------------+
                                  |
Request B: Update Product        |
    |                            |
    v                            |
Update Database                  |
    |                            |
    v                            |
Delete Cache                     |
    |                            |
    +----------------------------+
                 |
                 v
Request A: Write Old Value to Cache
```

The stale value is repopulated after invalidation.

This is called a stale cache repopulation race.

Possible mitigations include:

**Versioned Cache Entries**

Associate cached data with a version number. Before using a result, verify that its version is still current.

**Generation Counters**

Maintain a generation number for a record or collection. Increment it when data changes.

**Distributed Locks**

Coordinate cache population so that only an authorized request refreshes a particular entry.

**Request Coalescing**

Combine concurrent cache misses into one database request.

**Eventual Reconciliation**

Use background jobs to detect and repair stale or inconsistent cache entries.

No single technique solves every race condition. Choose based on the required consistency guarantees and workload.

# 🗁 Redis Transactions and Atomic Invalidation

Redis supports transactions through `MULTI` and `EXEC`.

For example:

```typescript
const transaction = redis.multi();

transaction.del("product:501");
transaction.del("products:list");
transaction.del("products:category:electronics");

await transaction.exec();
```

This groups Redis commands into one transaction execution.

However, Redis transactions are not equivalent to SQL transactions:

* They do not provide rollback semantics for runtime command errors.
* They cannot make a Redis operation atomic with a separate SQL database transaction.
* In Redis Cluster, multi-key operations may require keys to belong to the same hash slot.

For more complex Redis-only operations, Lua scripts can execute multiple commands atomically within Redis.

Example:

```lua
redis.call("DEL", KEYS[1])
redis.call("DEL", KEYS[2])
redis.call("DEL", KEYS[3])

return 1
```

This script atomically deletes the supplied keys from Redis.

Atomic execution within Redis does not create a distributed transaction across Redis and a relational database.

# 🗁 HTTP Cache Invalidation

Cache invalidation also applies to HTTP caching.

Browsers, proxies, and CDNs may cache HTTP responses independently of Redis or application-level caches.

For example:

```http
GET /api/products/501
```

The response may include:

```http
Cache-Control: public, max-age=300
ETag: "product-501-v3"
Last-Modified: Sun, 22 Nov 2026 08:00:00 GMT
```

These headers control different aspects of HTTP caching.

**Cache-Control**

Defines caching behavior and freshness.

```http
Cache-Control: public, max-age=300
```

The response can be reused for five minutes by caches that are allowed to store it.

Other useful directives include:

```http
Cache-Control: no-store
Cache-Control: no-cache
Cache-Control: private
Cache-Control: max-age=60
Cache-Control: s-maxage=300
```

`no-cache` does not mean that the response cannot be stored. It means that a stored response must be revalidated before reuse.

`no-store` instructs caches not to store the response.

**ETag**

An ETag identifies a particular representation of a resource.

Example:

```http
ETag: "product-501-v3"
```

A client can send the validator in a subsequent request:

```http
If-None-Match: "product-501-v3"
```

If the representation has not changed, the server can return:

```http
HTTP/1.1 304 Not Modified
```

Otherwise, it returns the updated representation with a new validator.

**Last-Modified**

The server can provide the last modification time:

```http
Last-Modified: Sun, 22 Nov 2026 08:00:00 GMT
```

A client can later send:

```http
If-Modified-Since: Sun, 22 Nov 2026 08:00:00 GMT
```

The server uses this information to determine whether a new representation is required.

**Vary**

The `Vary` header tells caches which request headers influence the response representation.

Example:

```http
Vary: Accept-Encoding
```

A cache must account for the `Accept-Encoding` request header when deciding whether a stored representation can be reused.

For personalized content, cache configuration must also account for authorization and user-specific response data.

# 🗁 CDN Cache Purging and Tag Invalidation

CDNs can cache static files and API responses close to users.

For example:

```text
User
  |
  v
CDN Edge Cache
  |
  v
Origin Server
```

When an origin resource changes, the CDN may continue serving its cached version until it expires or is purged.

Common invalidation mechanisms include:

* Purge by URL.
* Purge by cache tag.
* Purge by hostname.
* Purge by namespace or surrogate key.
* Short freshness lifetimes combined with revalidation.

For example, a product page might be associated with:

```text
product-501
category-electronics
brand-acme
```

A product update can trigger invalidation of the corresponding tags.

CDN-specific purge APIs and tag mechanisms vary by provider.

# 🗁 Security Considerations

Cache invalidation is also a security concern.

Imagine a user has permission to access an administrative dashboard.

The application caches the response:

```text
dashboard:user:101
```

Later, the user's administrative permission is revoked.

If the cached response remains available, the application may continue exposing information that the user is no longer authorized to access.

Important practices include:

* Invalidate cached authorization data after permission changes.
* Include tenant identifiers in tenant-specific cache keys.
* Scope user-specific responses to the correct user.
* Avoid sharing private responses between users.
* Do not rely on cached permission decisions indefinitely.
* Ensure role and session revocation reaches all relevant cache layers.

A safer key structure might be:

```text
tenant:10:user:101:profile
tenant:10:user:101:permissions
tenant:20:user:101:profile
```

Tenant isolation is essential. A cache key that omits tenant identity can accidentally return one tenant's data to another tenant.

For highly sensitive authorization decisions, use an authoritative check or a carefully designed short-lived validation mechanism rather than relying on stale cached permissions.

# 🗁 Observability and Monitoring

Cache invalidation should be observable.

Useful metrics include:

| Metric | Purpose |
| --- | --- |
| Cache hit rate | Measures how often cache entries are reused |
| Cache miss rate | Measures how often requests need another data source |
| Invalidation success rate | Tracks successful invalidation operations |
| Invalidation failures | Identifies Redis or event-processing failures |
| Invalidation lag | Measures the delay between a database change and cache invalidation |
| Event processing lag | Tracks delayed invalidation consumers |
| Stale read rate | Measures how often outdated data is served |
| Key cardinality | Tracks the number of cached keys |
| Cache memory usage | Tracks Redis memory consumption |

Example structured log:

```typescript
logger.info({
  event: "cache.invalidated",
  cacheKey: "product:501",
  operation: "DEL",
  durationMs: 4,
});
```

For distributed systems, include event identifiers and entity identifiers in logs so that an invalidation can be traced across services.

Avoid logging sensitive cached values or personal information.

# 🗁 Best Practices

* Treat the database or authoritative service as the source of truth.
* Define cache invalidation rules for every write operation.
* Prefer delete-based invalidation when using Cache-Aside.
* Update the database before deleting the corresponding cache entry.
* Use TTL as a fallback, not as the only invalidation strategy.
* Design cache keys with predictable namespaces.
* Account for list, search, pagination, and aggregate caches.
* Use versioned namespaces for large-scale invalidation when appropriate.
* Avoid Redis `KEYS` for routine production keyspace scans.
* Use `SCAN` for incremental key discovery.
* Use `UNLINK` when asynchronous memory reclamation is beneficial.
* Make event consumers idempotent.
* Use durable messaging when missed invalidation events are unacceptable.
* Consider the transactional outbox pattern for reliable event publication.
* Handle invalidation failures with retries and monitoring.
* Protect tenant boundaries and authorization-related cache entries.
* Test concurrent reads and writes, not only sequential operations.
* Document acceptable consistency and staleness windows.
* Monitor invalidation lag and stale reads.

# 🗁 Practical Exercises

**Exercise: Basic Cache Invalidation**

Create a user service with:

```text
user:101
```

Implement:

* Read user from cache.
* Load from database on cache miss.
* Update user in the database.
* Delete the corresponding cache entry.
* Verify that the next read returns fresh data.

**Exercise: Collection Invalidation**

Create these cache keys:

```text
products:list
products:category:electronics
products:category:books
products:search:laptop
```

Implement an update operation that invalidates every affected cache entry.

**Exercise: Redis Pattern-Based Deletion**

Use Redis `SCAN` to find and delete keys matching:

```text
products:*
```

Test the implementation with enough keys to require multiple scan iterations.

**Exercise: Versioned Cache Namespace**

Implement a generation counter for product caches.

Verify that incrementing the generation makes old cache entries unreachable without deleting them individually.

**Exercise: Event-Driven Invalidation**

Create a product update event.

Publish it through Redis Streams or another durable message broker.

Implement a consumer that invalidates the product cache and safely handles duplicate events.

**Exercise: Simulate a Race Condition**

Create two concurrent operations:

* One request reads an old database value after a cache miss.
* Another request updates the database and deletes the cache.

Observe whether the first request can repopulate the cache with stale data.

Implement a versioning or coordination strategy to mitigate the problem.

# 🗁 Key Takeaways

* Cache invalidation removes or refreshes cached data when its source changes.
* Delete-based invalidation is a practical default for Cache-Aside systems.
* Database updates should generally happen before cache deletion.
* TTL limits stale-data lifetime but does not guarantee immediate consistency.
* Collection and query caches require broader invalidation strategies.
* Redis `SCAN` is preferable to `KEYS` for incremental key discovery in large production keyspaces.
* Tags and namespace versions help manage related cache entries.
* Event-driven invalidation helps coordinate distributed services.
* Redis Pub/Sub is not durable; use Streams or a message broker when events must survive subscriber disconnections.
* The transactional outbox pattern helps prevent database changes and event publication from becoming inconsistent.
* Concurrent reads and writes can introduce stale cache repopulation races.
* HTTP caches and CDNs require their own revalidation and purge strategies.
* Cache invalidation must also preserve tenant isolation and authorization correctness.
* Monitoring invalidation failures and lag is essential for reliable systems.

# 🗁 Further Reading

* [Redis Documentation — Keyspace](https://redis.io/docs/latest/develop/use/keyspace/)
* [Redis Documentation — SCAN](https://redis.io/docs/latest/commands/scan/)
* [Redis Documentation — UNLINK](https://redis.io/docs/latest/commands/unlink/)
* [Redis Documentation — Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Documentation — Pub/Sub](https://redis.io/docs/latest/develop/pubsub/)
* [Redis Documentation — Streams](https://redis.io/docs/latest/develop/data-types/streams/)
* [MDN — HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
* [MDN — Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
* [Martin Fowler — Cache](https://martinfowler.com/bliki/TwoHardThings.html)
