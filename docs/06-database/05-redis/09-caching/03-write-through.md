# Redis Write-Through Caching

Write-Through is a caching strategy in which an application writes data through a caching layer, and the caching layer coordinates updating both the cache and the underlying data source.

The primary objective is to keep cached data synchronized with the authoritative database during write operations.

Unlike Cache-Aside, where the application explicitly populates the cache after a cache miss, Write-Through focuses on keeping the cache updated as part of the write workflow.

# 🗁 Understanding Write-Through

Consider an application that manages user profiles.

When a user updates their profile, the application must update both:

* The primary database.
* The Redis cache.

In a Write-Through architecture, the write operation passes through a caching abstraction that manages both updates.

```text
        Client Request
               |
               v
        Application
               |
               v
        Write-Through
        Caching Layer
               |
          +----+----+
          |         |
          v         v
       Database   Redis
          |         |
          +----+----+
               |
               v
        Return Result
```

The caching layer coordinates the write operation.

Redis does not automatically synchronize itself with an external database. The application or caching abstraction must implement the Write-Through behavior.

# 🗁 Write-Through Workflow

Suppose a product initially has the following information:

```json
{
  "id": 501,
  "name": "Mechanical Keyboard",
  "price": 50
}
```

The database and Redis both contain this product.

A customer changes its price to `60`.

The application sends the update through the Write-Through layer.

### 🖆 Write Operation

The workflow is:

* Receive the update request.
* Validate the new product information.
* Write the updated product to the database.
* Update the corresponding Redis cache entry.
* Return the operation result.

```text
       Update Request
              |
              v
         Application
              |
              v
       Write-Through Layer
              |
              v
         Update Database
              |
              v
          Update Redis
              |
              v
         Return Result
```

After a successful operation, both systems contain:

```json
{
  "id": 501,
  "name": "Mechanical Keyboard",
  "price": 60
}
```

Subsequent reads can retrieve the updated product directly from Redis.

# 🗁 Write-Through vs Cache-Aside

These patterns differ primarily in how they handle cache population and writes.

| Feature | Cache-Aside | Write-Through |
| --- | --- | --- |
| Cache miss | Application loads data | Depends on read implementation |
| Cache population | Usually on demand | During write operations |
| Database update | Application updates database | Write-through layer coordinates updates |
| Cache update | Usually invalidate or refresh | Updated as part of write workflow |
| Read behavior | Check cache, then database | Often reads from cache |
| Main benefit | Simple and flexible | Keeps cache updated on successful writes |
| Main drawback | Cache may become stale | Additional write latency |

Cache-Aside and Write-Through are not mutually exclusive.

An application can use Cache-Aside for reads and Write-Through for writes.

# 🗁 Implementing Write-Through With Redis

Redis does not provide a built-in database Write-Through mechanism.

The application must coordinate database and Redis operations.

A practical implementation generally follows this sequence:

* Update the authoritative database.
* Update Redis with the successfully persisted value.
* Return the result.

Updating the database first avoids placing an uncommitted value into the cache.

### 🖆 Redis Connection

Install the Redis client:

```bash
npm install redis
```

Create a connection:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

### 🖆 Database Function

Assume an existing database client:

```javascript
async function updateProductInDatabase(productId, changes) {
  return db.product.update({
    where: {
      id: productId,
    },
    data: changes,
  });
}
```

The function returns the persisted product record.

### 🖆 Write-Through Function

```javascript
async function updateProduct(productId, changes) {
  const updatedProduct = await updateProductInDatabase(
    productId,
    changes,
  );

  const cacheKey = `product:${productId}:details`;

  await redis.set(
    cacheKey,
    JSON.stringify(updatedProduct),
    {
      EX: 300,
    },
  );

  return updatedProduct;
}
```

Usage:

```javascript
const product = await updateProduct(501, {
  price: 60,
});

console.log(product);
```

The database is updated first, followed by the Redis cache.

If the database update fails, Redis is not updated with the new value.

# 🗁 Read Operations With Write-Through

Write-Through is frequently combined with Cache-Aside-style reads.

The application checks Redis first.

If the value is missing, it retrieves the product from the database and populates Redis.

```javascript
async function getProduct(productId) {
  const cacheKey = `product:${productId}:details`;

  const cachedProduct = await redis.get(cacheKey);

  if (cachedProduct !== null) {
    return JSON.parse(cachedProduct);
  }

  const product = await db.product.findUnique({
    where: {
      id: productId,
    },
  });

  if (product === null) {
    return null;
  }

  await redis.set(
    cacheKey,
    JSON.stringify(product),
    {
      EX: 300,
    },
  );

  return product;
}
```

This creates a hybrid architecture:

* Reads use Cache-Aside.
* Writes use Write-Through.

The application manages both behaviors explicitly.

# 🗁 Handling Cache Update Failures

One important challenge is that the database and Redis are separate systems.

They do not participate in one shared atomic transaction.

Consider this situation:

```text
       Application
            |
            v
       Update Database
            |
            v
       Database Success
            |
            v
        Update Redis
            |
            v
       Redis Failure
```

The database contains the new value, but Redis may still contain the old value.

This is a partial failure.

A successful database write does not guarantee a successful cache write.

### 🖆 Strategy: Invalidate on Cache Failure

If updating Redis fails, delete the cache key when possible.

```javascript
async function updateProduct(productId, changes) {
  const cacheKey = `product:${productId}:details`;

  const updatedProduct = await db.product.update({
    where: {
      id: productId,
    },
    data: changes,
  });

  try {
    await redis.set(
      cacheKey,
      JSON.stringify(updatedProduct),
      {
        EX: 300,
      },
    );
  } catch (error) {
    console.error("Cache update failed:", error);

    try {
      await redis.del(cacheKey);
    } catch (invalidationError) {
      console.error(
        "Cache invalidation also failed:",
        invalidationError,
      );
    }
  }

  return updatedProduct;
}
```

This strategy attempts to remove potentially stale data.

However, if Redis is unavailable, invalidation can fail too.

A robust application must have a defined fallback policy for that situation.

### 🖆 Strategy: Retry Cache Updates

Transient Redis failures can sometimes be resolved by retrying the operation.

A retry mechanism should:

* Use a limited number of attempts.
* Apply exponential backoff.
* Add jitter to avoid synchronized retries.
* Avoid retrying permanent errors indefinitely.
* Record failures for monitoring.

Retries improve resilience but do not guarantee consistency.

# 🗁 The Database and Cache Consistency Problem

Consider two application instances updating the same product.

```text
Application A          Database          Redis
     |                    |                |
     | Update price = 60  |                |
     |------------------->|                |
     |                    |                |
     |                    |                |
     |                    |                |
Application B             |                |
     | Update price = 70  |                |
     |------------------->|                |
     |                    |                |
     |                    |                |
     |                    |                |
     |                    | Update cache  |
     |                    |-------------->|
     |                    |                |
     |                    | Update cache  |
     |                    |-------------->|
```

If operations complete in an unexpected order, an older value may overwrite a newer cached value.

This can happen even when each individual Redis command is atomic.

### 🖆 Version-Based Cache Updates

A useful approach is to associate a version number with each database record.

Example database records:

```json
{
  "id": 501,
  "price": 60,
  "version": 10
}
```

A subsequent update creates:

```json
{
  "id": 501,
  "price": 70,
  "version": 11
}
```

The application should only allow a cached value to be replaced by a newer version.

A simple Redis representation is:

```redis
HSET product:501:details \
  id 501 \
  price 70 \
  version 11
```

However, the application must enforce the version comparison atomically.

A Lua script can perform that comparison and update in one Redis operation.

Conceptual script:

```lua
local currentVersion = redis.call(
  "HGET",
  KEYS[1],
  "version"
)

local incomingVersion = tonumber(ARGV[2])

if currentVersion and
   tonumber(currentVersion) >= incomingVersion then
  return 0
end

redis.call(
  "HSET",
  KEYS[1],
  "id", ARGV[1],
  "price", ARGV[3],
  "version", ARGV[2]
)

return 1
```

Example invocation:

```redis
EVAL "..." 1 product:501:details 501 11 70
```

In production, use a complete script with validated arguments and an explicit expiration policy.

Version-based updates are particularly useful when cache refreshes can arrive asynchronously or out of order.

# 🗁 Write-Through With Database Transactions

A database transaction can ensure that related database changes succeed or fail together.

For example:

```javascript
async function updateProduct(productId, changes) {
  const updatedProduct = await db.$transaction(async (tx) => {
    return tx.product.update({
      where: {
        id: productId,
      },
      data: changes,
    });
  });

  const cacheKey = `product:${productId}:details`;

  await redis.set(
    cacheKey,
    JSON.stringify(updatedProduct),
    {
      EX: 300,
    },
  );

  return updatedProduct;
}
```

The database transaction protects the database operation.

However, Redis is outside that transaction.

Therefore:

* The database transaction can succeed.
* The Redis update can fail afterward.
* The database and cache can temporarily disagree.

A database transaction does not make a database-plus-Redis workflow atomic.

# 🗁 Transactional Outbox Pattern

For applications that require more reliable cache synchronization, the Transactional Outbox pattern is useful.

The application writes both the business change and an event record inside one database transaction.

A background worker later processes the event and updates or invalidates Redis.

```text
        Application
             |
             v
      Database Transaction
             |
        +----+----+
        |         |
        v         v
     Business   Outbox
       Data      Event
        |         |
        +----+----+
             |
             v
        Background
          Worker
             |
             v
           Redis
```

Example conceptual transaction:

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
      type: "PRODUCT_UPDATED",
      aggregateId: String(product.id),
      payload: JSON.stringify({
        id: product.id,
        price: product.price,
      }),
    },
  });
});
```

A background worker reads the outbox event and updates Redis.

The worker should track processing status and support retries.

Outbox events may be processed more than once, so consumers should be idempotent.

This pattern does not provide instantaneous cache consistency, but it makes synchronization more reliable because the database change and the intent to synchronize are committed together.

# 🗁 Write-Through and Multiple Cache Entries

A database record may appear in multiple cached representations.

For example, updating one product may affect:

```text
product:501:details
product:501:price
products:category:electronics
products:featured
products:search:keyboard
```

Updating only `product:501:details` may leave other cached representations stale.

Possible approaches include:

* Updating every affected cache entry.
* Invalidating all dependent entries.
* Using versioned namespaces.
* Publishing a product-update event.
* Keeping cache dependencies explicit.

For complex applications, cache invalidation is often easier to manage than attempting to update every possible cached representation.

# 🗁 Write-Through With Redis Hashes

Redis Hashes are useful when the application caches structured records.

Example:

```redis
HSET product:501:details \
  id 501 \
  name "Mechanical Keyboard" \
  price 50 \
  stock 100
```

After a successful database update:

```redis
HSET product:501:details \
  price 60 \
  stock 90
```

Set expiration:

```redis
EXPIRE product:501:details 300
```

Retrieve the record:

```redis
HGETALL product:501:details
```

A Hash makes individual field updates convenient.

However, the application must ensure that partial updates do not leave unrelated fields inconsistent with the database.

For example, replacing a product record may require removing fields that no longer exist. In that situation, replacing the complete cached representation can be safer than updating selected fields.

# 🗁 When to Use Write-Through

Write-Through is useful when:

* Cached data should be refreshed during successful write operations.
* Read traffic is high.
* The application frequently reads recently updated records.
* The application can coordinate database and cache updates.
* Temporary inconsistency can be handled through retries or invalidation.

It is particularly suitable for relatively stable data that is frequently read and occasionally updated.

Examples include:

* User profiles.
* Product catalogs.
* Application settings.
* Frequently accessed metadata.
* Configuration records.

# 🗁 Advantages of Write-Through

### 🖆 Updated Cache After Successful Writes

The cache is updated as part of the write workflow.

### 🖆 Reduced Stale-Data Window

Successful cache updates reduce the period during which old cached values can be returned.

### 🖆 Efficient Subsequent Reads

Recently updated records are already available in Redis.

### 🖆 Centralized Write Coordination

The caching abstraction can centralize database and cache synchronization logic.

### 🖆 Predictable Read Behavior

Application reads can frequently be served directly from the cache.

# 🗁 Disadvantages of Write-Through

### 🖆 Additional Write Latency

A write may need to wait for both database and Redis operations.

### 🖆 Cache Failure Handling

Redis failures can leave the database and cache inconsistent.

### 🖆 Additional Application Complexity

The application must manage retries, invalidation, synchronization, and partial failures.

### 🖆 Unnecessary Cache Population

Some records may be written into Redis even if they are rarely read.

### 🖆 Distributed Consistency Challenges

Concurrent writes and out-of-order cache updates can still produce stale data.

# 🗁 Write-Through vs Write-Behind

These patterns both coordinate database and cache writes, but their persistence behavior differs.

| Feature | Write-Through | Write-Behind |
| --- | --- | --- |
| Cache update | During write workflow | Immediately |
| Database update | Synchronous workflow | Asynchronous |
| Write latency | Includes database persistence | Can be lower |
| Data durability | Database write completes before success | Depends on durable queued changes |
| Complexity | Moderate | Higher |
| Data-loss risk | Lower when database write succeeds | Higher if queued changes are lost |
| Typical use | Frequently read data | High-volume write workloads |

Write-Through prioritizes synchronization with the database.

Write-Behind prioritizes fast writes and asynchronous persistence.

# 🗁 Write-Through vs Cache-Aside vs Write-Behind

| Characteristic | Cache-Aside | Write-Through | Write-Behind |
| --- | --- | --- | --- |
| Read population | On cache miss | Depends on read implementation | Depends on read implementation |
| Write behavior | Usually invalidate cache | Update database and cache | Update cache, persist later |
| Database write | Synchronous | Synchronous | Asynchronous |
| Read performance | High on cache hit | High on cache hit | High on cache hit |
| Write latency | Depends on database and invalidation | Includes cache update | Often lower |
| Consistency | Requires invalidation strategy | Requires synchronization strategy | Eventually consistent |
| Main concern | Stale cache | Partial failures | Durability and data loss |

# 🗁 Best Practices

### 🖆 Update the Database First

Persist the authoritative change before publishing the updated cache value.

### 🖆 Handle Cache Failures Separately

A successful database operation should not automatically be treated as failed simply because Redis is temporarily unavailable.

Define whether to invalidate, retry, or defer cache synchronization.

### 🖆 Use Appropriate TTL Values

TTL provides a recovery mechanism for stale entries but should not replace deliberate invalidation.

### 🖆 Prevent Out-of-Order Updates

Consider record versions or atomic conditional updates when concurrent writes are possible.

### 🖆 Keep Cache Dependencies Manageable

Understand which cached views depend on each database record.

### 🖆 Make Synchronization Idempotent

Retries and event delivery can cause duplicate operations.

Processing the same update more than once should not corrupt the cache.

### 🖆 Use an Outbox for Reliable Synchronization

When synchronization must survive application crashes, persist synchronization intent in the same database transaction as the business change.

### 🖆 Monitor Cache Synchronization

Track:

* Cache update failures.
* Cache invalidation failures.
* Retry counts.
* Synchronization delays.
* Stale cache incidents.
* Database write latency.
* Redis write latency.

# 🗁 Hands-on Practice

### 🖆 Exercise: Basic Write-Through

Create a product update function using Node.js, Redis, and a database.

Requirements:

* Update the database first.
* Update the Redis cache after success.
* Set a five-minute TTL.
* Return the updated product.

### 🖆 Exercise: Cache Failure Handling

Simulate a Redis failure after a successful database update.

Requirements:

* Preserve the successful database result.
* Attempt cache invalidation.
* Record the failure.
* Design a recovery strategy.

### 🖆 Exercise: Version-Based Updates

Add a version field to product records.

Requirements:

* Increment the version after each successful update.
* Store the version in Redis.
* Reject older cache updates.
* Use an atomic Redis operation.

### 🖆 Exercise: Multiple Cache Entries

Create multiple cached representations of a product.

Requirements:

* Cache product details.
* Cache product listings.
* Cache product category results.
* Update the database.
* Design an invalidation strategy for every affected representation.

### 🖆 Exercise: Transactional Outbox

Implement an outbox table.

Requirements:

* Update a product and create an outbox event in one database transaction.
* Create a background worker.
* Process pending events.
* Update or invalidate Redis.
* Mark successfully processed events.
* Support retries and duplicate event delivery.

# 🗁 Knowledge Check

* What is Write-Through caching?
* How does it differ from Cache-Aside?
* Why does the application need to coordinate database and Redis writes?
* Why is the database commonly updated before Redis?
* What happens when Redis fails after a successful database update?
* Why does a database transaction not make Redis updates atomic?
* What is a partial failure?
* How can version-based updates prevent older values from overwriting newer cache entries?
* What is the Transactional Outbox pattern?
* Why should outbox event consumers be idempotent?
* When is Write-Through more appropriate than Write-Behind?
* Why can updating every cached representation become difficult?

# 🗁 Key Takeaways

* Write-Through coordinates cache and database updates during a write workflow.
* Redis does not automatically synchronize with an external database.
* Updating the database first protects the authoritative data source.
* Redis failures can still leave cached data inconsistent.
* Version-based updates can prevent out-of-order cache writes.
* Database transactions do not include Redis automatically.
* The Transactional Outbox pattern improves synchronization reliability.
* Write-Through increases write latency but can keep frequently accessed cache entries current.
* Write-Through and Cache-Aside can be combined for read and write operations.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis SET](https://redis.io/docs/latest/commands/set/)
* [Redis HSET](https://redis.io/docs/latest/commands/hset/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Lua Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
* [Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
