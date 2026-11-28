# Redis Cache Invalidation

Cache invalidation is the process of removing, updating, or making cached data unusable when the underlying source data changes or becomes outdated.

It is one of the most important challenges in caching systems.

Redis can return cached values extremely quickly, but those values are only useful when they represent sufficiently current data.

Consider an application that caches a user's profile.

Initially, the database contains:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

Redis stores the same information.

Later, Alice changes her email address:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice.new@example.com"
}
```

If Redis still contains the previous value, the application may return outdated information.

Cache invalidation ensures that subsequent requests do not continue using an obsolete cache entry.

# 🗁 Why Cache Invalidation Matters

Caching creates a second copy of application data.

```text
          Application
               |
          +----+----+
          |         |
          v         v
        Redis    Database
        Cache    Source of Truth
```

When the database changes, the cached representation may no longer be correct.

Without an invalidation strategy, several problems can occur:

* Users receive outdated information.
* Product prices remain incorrect.
* Inventory availability becomes inaccurate.
* Authorization changes may not take effect immediately.
* API responses may contain inconsistent data.
* Different application instances may return different values.

Cache invalidation is necessary to control how long outdated information can remain available.

# 🗁 Cache Invalidation Strategies

There are several common approaches to cache invalidation.

* TTL-based invalidation.
* Delete-based invalidation.
* Update-based invalidation.
* Event-based invalidation.
* Version-based invalidation.
* Namespace-based invalidation.
* Explicit administrative invalidation.

Each strategy has different consistency, performance, and complexity characteristics.

# 🗁 TTL-Based Invalidation

TTL stands for Time To Live.

Redis automatically expires a key after its configured expiration period.

Example:

```redis
SET user:101:profile '{"id":101,"name":"Alice"}' EX 300
```

The key expires after 300 seconds.

Check the remaining TTL:

```redis
TTL user:101:profile
```

Example output:

```text
(integer) 245
```

The application can use expiration to limit how long cached data remains available without manual invalidation.

### 🖆 Advantages

* Simple implementation.
* Automatic expiration.
* Limits the lifetime of stale entries.
* Helps control cache memory usage.

### 🖆 Disadvantages

* Data can remain stale until expiration.
* Expired entries may cause a sudden increase in database requests.
* Short TTL values can reduce cache effectiveness.
* Long TTL values can increase the stale-data window.

### 🖆 When to Use

TTL is suitable for data that can tolerate a limited amount of staleness.

Examples:

* Product catalog information.
* Public API responses.
* Frequently accessed metadata.
* Weather information.
* Temporary application configuration.

TTL is not an exact scheduling mechanism. Redis expiration makes keys logically unavailable after their deadlines, while physical memory reclamation can happen later.

# 🗁 Delete-Based Invalidation

Delete-based invalidation removes a cache entry after the underlying database record changes.

This is one of the most common strategies used with Cache-Aside.

### 🖆 Workflow

```text
       Update Request
              |
              v
       Update Database
              |
              v
       Database Success
              |
              v
        Delete Redis Key
              |
              v
        Next Read Request
              |
              v
         Cache Miss
              |
              v
       Read Database
              |
              v
       Populate Redis
```

### 🖆 Redis Example

Existing cache:

```redis
GET user:101:profile
```

After updating the database, delete the cached value:

```redis
DEL user:101:profile
```

The next application request retrieves the updated record from the database and populates Redis again.

### 🖆 Node.js Implementation

```javascript
async function updateUser(userId, changes) {
  const updatedUser = await db.user.update({
    where: {
      id: userId,
    },
    data: changes,
  });

  const cacheKey = `user:${userId}:profile`;

  try {
    await redis.del(cacheKey);
  } catch (error) {
    console.error("Cache invalidation failed:", error);
  }

  return updatedUser;
}
```

The database update happens before cache invalidation.

If Redis is unavailable, the application should record the failure and apply its recovery policy rather than silently assuming the cache was invalidated.

### 🖆 Advantages

* Simple and predictable.
* Avoids manually rebuilding cached values.
* Works naturally with Cache-Aside.
* The next read obtains the latest database value.

### 🖆 Disadvantages

* The next request causes a cache miss.
* Multiple dependent cache entries may need deletion.
* Concurrent operations can repopulate stale values.
* Redis failure can leave outdated entries available.

# 🗁 Update-Based Invalidation

Update-based invalidation replaces the cached value after the database record changes.

Instead of deleting the key, the application writes the new representation into Redis.

### 🖆 Redis Example

Update the cached user profile:

```redis
SET user:101:profile '{"id":101,"name":"Alice","email":"alice.new@example.com"}' EX 300
```

Subsequent reads immediately receive the updated value.

### 🖆 Node.js Implementation

```javascript
async function updateUser(userId, changes) {
  const updatedUser = await db.user.update({
    where: {
      id: userId,
    },
    data: changes,
  });

  const cacheKey = `user:${userId}:profile`;

  try {
    await redis.set(
      cacheKey,
      JSON.stringify(updatedUser),
      {
        EX: 300,
      },
    );
  } catch (error) {
    console.error("Cache update failed:", error);
  }

  return updatedUser;
}
```

### 🖆 Advantages

* Avoids a cache miss immediately after an update.
* Makes the updated value available quickly.
* Useful when recently updated records are frequently accessed.

### 🖆 Disadvantages

* The application must construct the correct cached representation.
* Concurrent writes can cause out-of-order cache updates.
* Multiple cached representations may need updating.
* Partial failures can leave inconsistent data.

Update-based invalidation works best when the application has clear ownership of cached representations and their dependencies.

# 🗁 Event-Based Invalidation

Event-based invalidation uses events to notify one or more application components that cached data has changed.

For example, when a product is updated, the application publishes an event.

A subscriber receives the event and deletes the corresponding Redis key.

### 🖆 Architecture

```text
          Product Update
                 |
                 v
              Database
                 |
                 v
          Publish Event
                 |
                 v
           Event Channel
                 |
          +------+------+
          |             |
          v             v
       Service A     Service B
          |             |
          v             v
       Redis A        Redis B
       Invalidate     Invalidate
```

This is useful when multiple application instances or services maintain separate caches.

### 🖆 Redis Pub/Sub Example

Publish an invalidation event:

```redis
PUBLISH cache:invalidation '{"type":"PRODUCT_UPDATED","productId":501}'
```

Subscribe to the channel:

```redis
SUBSCRIBE cache:invalidation
```

A subscriber receives the event and can invalidate its local or shared cache.

### 🖆 Node.js Publisher

```javascript
async function publishProductUpdate(productId) {
  const event = {
    type: "PRODUCT_UPDATED",
    productId,
  };

  await redis.publish(
    "cache:invalidation",
    JSON.stringify(event),
  );
}
```

### 🖆 Node.js Subscriber

Use a separate Redis connection for subscription:

```javascript
const subscriber = redis.duplicate();

await subscriber.connect();

await subscriber.subscribe(
  "cache:invalidation",
  async (message) => {
    const event = JSON.parse(message);

    if (event.type === "PRODUCT_UPDATED") {
      await redis.del(
        `product:${event.productId}:details`,
      );
    }
  },
);
```

The subscriber connection should be managed independently from ordinary command connections.

### 🖆 Important Pub/Sub Limitation

Redis Pub/Sub provides at-most-once delivery.

If a subscriber is disconnected when an event is published, it does not automatically receive that missed event after reconnecting.

Therefore, Pub/Sub is suitable for best-effort live invalidation notifications, but it should not be the only mechanism when invalidation events must never be lost.

For stronger delivery guarantees, use Redis Streams or a durable messaging mechanism, often combined with the Transactional Outbox pattern.

# 🗁 Version-Based Invalidation

Version-based invalidation associates cached data with a version number.

Whenever the underlying record changes, its version increases.

The application can determine whether a cached representation is older than the current version.

### 🖆 Example

Database record:

```json
{
  "id": 501,
  "name": "Mechanical Keyboard",
  "price": 60,
  "version": 10
}
```

After an update:

```json
{
  "id": 501,
  "name": "Mechanical Keyboard",
  "price": 70,
  "version": 11
}
```

The cached representation may contain version `10`.

The application can compare versions and reject the outdated value.

### 🖆 Versioned Cache Keys

An alternative is to include the version in the cache key.

```text
product:501:v10
product:501:v11
```

After the version changes, the application reads the new key.

```redis
SET product:501:v11 '{"id":501,"price":70,"version":11}' EX 300
```

Old entries can expire naturally.

However, the application still needs a reliable way to obtain the current version.

Versioned keys are particularly useful when stale writes can arrive out of order or when multiple cache representations depend on the same entity.

# 🗁 Namespace-Based Invalidation

Namespace-based invalidation groups cached entries under a shared version or namespace.

This can simplify invalidating many related keys.

Suppose a product listing cache contains:

```text
products:category:electronics:page:1
products:category:electronics:page:2
products:category:electronics:page:3
```

Deleting every matching key can be expensive and operationally awkward.

Instead, include a namespace version:

```text
products:v1:category:electronics:page:1
products:v1:category:electronics:page:2
```

When invalidation is required, increase the namespace version.

New requests use:

```text
products:v2:category:electronics:page:1
```

The old entries are no longer referenced and can expire naturally.

This approach is also called generation-based or versioned-namespace caching.

# 🗁 Invalidating Multiple Keys

A single database record can affect multiple cached values.

For example, updating a product may affect:

```text
product:501:details
product:501:price
products:category:electronics
products:featured
products:search:keyboard
```

Invalidating only the product detail key may leave listing and search caches outdated.

### 🖆 Explicit Cache-Key Tracking

The application can maintain a relationship between entities and their cached representations.

For example:

```redis
SADD product:501:cache-keys \
  product:501:details \
  product:501:price \
  products:category:electronics \
  products:featured
```

When the product changes:

```redis
SMEMBERS product:501:cache-keys
```

The application can retrieve the associated keys and delete them.

A Redis Lua script can perform the retrieval and deletion atomically when all involved keys are accessible under the same Redis Cluster hash slot.

This approach requires maintaining the dependency Set correctly. It is not automatically updated when arbitrary application code creates cache entries.

### 🖆 Key Pattern Deletion

Redis supports key discovery through commands such as:

```redis
KEYS products:*
```

However, `KEYS` can block Redis while scanning a large keyspace and should not be used casually in production.

For incremental discovery, use:

```redis
SCAN 0 MATCH products:* COUNT 100
```

`SCAN` is incremental and generally safer for large keyspaces, but it is not a snapshot and may return duplicates while the keyspace changes.

For predictable application invalidation, explicit key tracking or versioned namespaces are usually preferable to scanning the entire database.

# 🗁 Cache Invalidation Race Conditions

Cache invalidation becomes more difficult when multiple requests operate concurrently.

Consider this sequence:

* Request A reads an old value from the database.
* Request B updates the database.
* Request B deletes the Redis key.
* Request A writes the old value into Redis.

The cache now contains stale data even though invalidation succeeded.

```text
Request A             Database             Redis
    |                     |                   |
    | Read old value      |                   |
    |-------------------->|                   |
    |                     |                   |
    |                     |                   |
Request B                 |                   |
    | Update record       |                   |
    |-------------------->|                   |
    |                     |                   |
    | Delete cache key    |------------------>|
    |                     |                   |
    |                     |                   |
    | Store old value     |------------------>|
    |                     |                   |
    |                     |               Stale Cache
```

This is a stale cache repopulation race.

### 🖆 Mitigation Strategies

Possible approaches include:

* Shorter TTL values.
* Versioned cache keys.
* Atomic version checks.
* Per-entity synchronization.
* Controlled cache refresh.
* Event-driven invalidation with recovery.
* Conditional cache updates.

No single strategy is suitable for every workload.

Choose based on the consistency requirements and the cost of returning stale data.

# 🗁 Cache Invalidation and Redis Transactions

Redis transactions can group multiple Redis commands into one execution sequence.

For example:

```redis
MULTI
DEL product:501:details
DEL product:501:price
DEL products:featured
EXEC
```

These Redis commands execute without interleaving commands from other clients.

However, Redis transactions cannot atomically combine an external SQL database update with Redis invalidation.

For example, the following workflow is not one distributed transaction:

```text
Update PostgreSQL
        |
        v
Delete Redis Keys
```

If the application crashes between these operations, the database may be updated while the old cache remains.

For stronger synchronization, use durable invalidation events and retryable consumers.

# 🗁 Transactional Outbox for Reliable Invalidation

The Transactional Outbox pattern helps prevent lost invalidation events.

When the application updates a database record, it also writes an invalidation event in the same database transaction.

```text
          Application
               |
               v
       Database Transaction
               |
          +----+----+
          |         |
          v         v
       Update    Create Outbox
       Product      Event
          |         |
          +----+----+
               |
               v
         Background Worker
               |
               v
        Invalidation Consumer
               |
               v
          Delete Redis Keys
```

Example:

```javascript
await db.$transaction(async (tx) => {
  const product = await tx.product.update({
    where: {
      id: 501,
    },
    data: {
      price: 70,
    },
  });

  await tx.outboxEvent.create({
    data: {
      type: "PRODUCT_CACHE_INVALIDATION",
      aggregateId: String(product.id),
      payload: JSON.stringify({
        productId: product.id,
      }),
    },
  });
});
```

A background worker reads pending outbox events and invalidates Redis.

The worker should:

* Retry transient failures.
* Track processing status.
* Support duplicate event delivery.
* Acknowledge events only after successful processing.
* Monitor the age of unprocessed events.

The database update and the intent to invalidate are committed together.

The actual cache invalidation remains asynchronous, so a short stale-data window may still exist.

# 🗁 Cache Invalidation in Redis Cluster

Redis Cluster distributes keys across multiple hash slots.

A cache invalidation operation involving multiple keys may encounter cross-slot restrictions.

For example:

```redis
DEL product:501:details product:501:price
```

This is a multi-key command. In Redis Cluster, all keys used by such a command must belong to the same hash slot.

Hash tags can force related keys into the same slot.

Example:

```text
product:{501}:details
product:{501}:price
product:{501}:metadata
```

The substring inside `{}` determines the hash input.

These keys share the same hash slot, allowing supported multi-key operations on them to execute together.

However, grouping too many keys under one hash tag can create uneven distribution and hot slots.

Use hash tags deliberately.

# 🗁 Choosing an Invalidation Strategy

| Strategy | Main advantage | Main limitation |
| --- | --- | --- |
| TTL-based | Simple automatic expiration | Stale data remains until expiration |
| Delete-based | Simple Cache-Aside integration | Cache miss after invalidation |
| Update-based | Updated data immediately available | Must maintain correct representation |
| Pub/Sub | Fast live notifications | Missed messages are not replayed |
| Streams or durable events | Recoverable event processing | More operational complexity |
| Version-based | Protects against outdated representations | Requires version management |
| Namespace-based | Efficient large-scale invalidation | Old entries remain until expiration |
| Explicit key tracking | Targets related cache entries | Dependency tracking overhead |

A practical system may combine several strategies.

For example:

* Delete-based invalidation after database updates.
* TTL as a fallback.
* Durable outbox events for distributed invalidation.
* Version checks for concurrency-sensitive records.

# 🗁 Best Practices

### 🖆 Define Data Freshness Requirements

Different data types have different consistency requirements.

A product description may tolerate several minutes of staleness, while an inventory reservation may require stronger coordination.

### 🖆 Invalidate After Successful Database Writes

Avoid deleting or replacing cache entries before the authoritative database update succeeds unless the application deliberately implements another consistency protocol.

### 🖆 Use TTL as a Safety Net

TTL helps limit the lifetime of stale entries when explicit invalidation fails.

### 🖆 Design Cache Keys Carefully

Include identifiers, query parameters, tenant context, and other values that affect the cached result.

### 🖆 Track Related Cache Entries

Understand which cached representations depend on each database record.

### 🖆 Prevent Stale Repopulation

Use versioning or controlled cache refresh when concurrent operations can repopulate outdated data.

### 🖆 Make Event Consumers Idempotent

The same invalidation event may be delivered more than once.

Deleting an already-missing key should be harmless.

### 🖆 Do Not Rely Only on Pub/Sub for Critical Events

Use durable processing when invalidation notifications must survive disconnections and application failures.

### 🖆 Avoid Uncontrolled Key Scanning

Prefer explicit invalidation or namespace versioning over repeated full-keyspace discovery.

### 🖆 Monitor Invalidation Failures

Track:

* Invalidation event failures.
* Cache update failures.
* Event processing delays.
* Stale cache incidents.
* Cache hit and miss ratios.
* Redis key expiration rates.
* Pending invalidation events.

# 🗁 Common Mistakes

* Assuming Redis automatically synchronizes with the database.
* Treating TTL as an immediate invalidation mechanism.
* Updating the database without invalidating dependent cache entries.
* Invalidating only one key when several cached representations depend on the same record.
* Using `KEYS` for routine production key discovery.
* Assuming Pub/Sub messages are durable.
* Ignoring concurrent cache repopulation.
* Assuming Redis transactions include database transactions.
* Using versioned keys without a reliable current-version source.
* Ignoring Redis Cluster cross-slot restrictions.
* Treating cache invalidation as a substitute for authorization checks.

# 🗁 Hands-on Practice

### 🖆 Exercise: TTL-Based Invalidation

Create a cached product record.

Requirements:

* Set an expiration time.
* Inspect the remaining TTL.
* Wait for expiration.
* Verify that the next request retrieves the database record.

### 🖆 Exercise: Delete-Based Invalidation

Create a product update function.

Requirements:

* Update the database.
* Delete the associated Redis key.
* Read the product again.
* Verify that Redis receives the updated record.

### 🖆 Exercise: Update-Based Invalidation

Modify the update function to refresh the cached value rather than deleting it.

Compare the number of cache misses with delete-based invalidation.

### 🖆 Exercise: Event-Based Invalidation

Create a publisher and subscriber using Redis Pub/Sub.

Requirements:

* Publish a product update event.
* Subscribe to the invalidation channel.
* Delete the affected Redis key.
* Test subscriber disconnection and reconnection.

### 🖆 Exercise: Version-Based Invalidation

Add a version field to product records.

Requirements:

* Increment the version after each database update.
* Store the version in Redis.
* Reject older cache updates.
* Test concurrent updates.

### 🖆 Exercise: Multiple Cache Dependencies

Create multiple cached representations of one product.

Requirements:

* Cache details, price, category listings, and featured products.
* Track related cache keys.
* Invalidate all affected entries after an update.

### 🖆 Exercise: Transactional Outbox

Implement a database-backed invalidation event.

Requirements:

* Update a product and create an outbox event in one transaction.
* Process events through a background worker.
* Invalidate Redis.
* Retry failed events.
* Handle duplicate processing.

# 🗁 Knowledge Check

* What is cache invalidation?
* Why does cached data become stale?
* How does TTL-based invalidation work?
* What is the difference between delete-based and update-based invalidation?
* Why is Cache-Aside commonly combined with delete-based invalidation?
* How does event-based invalidation work?
* Why is Redis Pub/Sub insufficient for guaranteed event delivery?
* What is version-based invalidation?
* How do versioned cache keys work?
* What is namespace-based invalidation?
* Why can one database update affect multiple cache keys?
* What is stale cache repopulation?
* How can the Transactional Outbox pattern improve invalidation reliability?
* Why can Redis Cluster reject multi-key operations?
* What is the purpose of hash tags?

# 🗁 Key Takeaways

* Cache invalidation prevents applications from continuing to use outdated cached data.
* TTL automatically limits the lifetime of cache entries.
* Delete-based invalidation is a common Cache-Aside strategy.
* Update-based invalidation replaces cached values after database changes.
* Event-based invalidation coordinates cache changes across multiple services.
* Pub/Sub provides live notifications but not durable delivery.
* Version-based and namespace-based invalidation can simplify complex cache dependencies.
* Concurrent reads and writes can still repopulate stale cache entries.
* The Transactional Outbox pattern helps ensure invalidation events are not lost after database commits.
* A robust caching system combines explicit invalidation, expiration, monitoring, and recovery strategies.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/)
* [Redis DEL](https://redis.io/docs/latest/commands/del/)
* [Redis SCAN](https://redis.io/docs/latest/commands/scan/)
* [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/)
* [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
* [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
