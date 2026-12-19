# Redis Cache-Aside Pattern

The Cache-Aside pattern is one of the most widely used caching strategies in application development.

It allows an application to manage cached data explicitly by checking Redis before accessing the primary data source.

When the requested data is available in Redis, the application returns it immediately.

When the data is missing, the application retrieves it from the database, stores a copy in Redis, and returns the result.

Cache-Aside is also known as *Lazy Loading* because data is loaded into the cache only when an application requests it.

# 🗁 Understanding Cache-Aside

Without caching, an application typically retrieves data directly from its database.

```text
       Client
          |
          v
     Application
          |
          v
       Database
          |
          v
      Return Data
```

With Cache-Aside, Redis becomes an intermediate storage layer.

```text
             Client
                |
                v
          Application
                |
                v
           Check Redis
                |
          +-----+-----+
          |           |
        HIT          MISS
          |           |
          v           v
      Return Data  Query Database
                      |
                      v
                  Store in Redis
                      |
                      v
                  Return Data
```

The application is responsible for:

* Checking Redis.
* Retrieving data from the database on a cache miss.
* Storing retrieved data in Redis.
* Returning the result.
* Invalidating or updating cached data after database writes.

Redis does not automatically retrieve missing records from the database.

# 🗁 Cache-Aside Read Workflow

Consider an application that retrieves user profiles.

The database contains:

| ID | Name | Email |
| --- | --- | --- |
| 101 | Alice | <alice@example.com> |
| 102 | Bob | <bob@example.com> |

The application uses Redis to cache frequently requested profiles.

### 🖆 First Request: Cache Miss

The client requests user `101`.

The application checks Redis:

```redis
GET user:101:profile
```

Redis returns:

```text
(nil)
```

The requested profile is not cached.

The application queries the database:

```sql
SELECT id, name, email
FROM users
WHERE id = 101;
```

Database result:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

The application stores the result in Redis:

```redis
SET user:101:profile '{"id":101,"name":"Alice","email":"alice@example.com"}' EX 300
```

Finally, the application returns the database result to the client.

<badge color="warning">Cache Miss</badge>

### 🖆 Second Request: Cache Hit

The client requests user `101` again.

The application executes:

```redis
GET user:101:profile
```

Redis returns the cached profile.

The application returns the cached result without querying the database.

<badge color="success">Cache Hit</badge>

### 🖆 Request Comparison

| Operation | First request | Second request |
| --- | --- | --- |
| Check Redis | Yes | Yes |
| Redis result | Missing | Found |
| Query database | Yes | No |
| Store in Redis | Yes | No |
| Return data | Database | Redis |

The database query is avoided on subsequent cache hits.

# 🗁 Cache-Aside Read Implementation

The following example demonstrates Cache-Aside using Node.js, Redis, and a database abstraction.

### 🖆 Redis Connection

Install the Redis client:

```bash
npm install redis
```

Create a Redis client:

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
async function findUserById(userId) {
  return db.user.findUnique({
    where: {
      id: userId,
    },
    select: {
      id: true,
      name: true,
      email: true,
    },
  });
}
```

The example uses a Prisma-style database API. The actual query depends on the database client.

### 🖆 Cache-Aside Function

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}:profile`;

  // Check Redis.
  const cachedUser = await redis.get(cacheKey);

  if (cachedUser !== null) {
    return {
      source: "cache",
      data: JSON.parse(cachedUser),
    };
  }

  // Cache miss: query the database.
  const user = await findUserById(userId);

  if (user === null) {
    return {
      source: "database",
      data: null,
    };
  }

  // Populate Redis.
  await redis.set(
    cacheKey,
    JSON.stringify(user),
    {
      EX: 300,
    },
  );

  return {
    source: "database",
    data: user,
  };
}
```

Usage:

```javascript
const result = await getUser(101);

console.log(result);
```

Possible first-request output:

```json
{
  "source": "database",
  "data": {
    "id": 101,
    "name": "Alice",
    "email": "alice@example.com"
  }
}
```

Possible subsequent output:

```json
{
  "source": "cache",
  "data": {
    "id": 101,
    "name": "Alice",
    "email": "alice@example.com"
  }
}
```

# 🗁 Cache-Aside Write Workflow

Cache-Aside also requires a strategy for handling database updates.

A common approach is:

1. Update the database.
2. Delete the corresponding Redis cache entry.
3. Allow the next read request to repopulate the cache.

This is called *write invalidation*.

### 🖆 Example: Updating a User

Suppose Alice changes her email address.

The database contains:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

The application updates the database:

```sql
UPDATE users
SET email = 'alice.new@example.com'
WHERE id = 101;
```

After the database update succeeds, invalidate the cached profile:

```redis
DEL user:101:profile
```

The next request results in a cache miss.

The application retrieves the updated profile and stores the new value in Redis.

### 🖆 Node.js Update Implementation

```javascript
async function updateUser(userId, changes) {
  // Update the authoritative database first.
  const updatedUser = await db.user.update({
    where: {
      id: userId,
    },
    data: changes,
  });

  // Invalidate the cached profile.
  await redis.del(`user:${userId}:profile`);

  return updatedUser;
}
```

The database remains the authoritative source.

Redis is populated again when the application next requests the user profile.

# 🗁 Cache Invalidation Strategies

Cache invalidation determines how an application handles cached values after the underlying data changes.

### 🖆 Delete-Based Invalidation

Remove the cached entry after a successful database update.

```redis
DEL user:101:profile
```

Advantages:

* Simple implementation.
* Avoids keeping an outdated entry.
* Next read retrieves fresh data.

Disadvantages:

* The next request causes a database query.
* Concurrent reads and writes can create race conditions.

### 🖆 Update-Based Invalidation

Update the cached value after modifying the database.

```redis
SET user:101:profile '{"id":101,"name":"Alice","email":"alice.new@example.com"}' EX 300
```

Advantages:

* Subsequent requests can immediately use the updated cache.
* Avoids a cache miss after the update.

Disadvantages:

* The application must construct the correct cached representation.
* Multiple cache entries may depend on the updated database record.
* Partial failures can cause inconsistencies.

### 🖆 TTL-Based Invalidation

Allow cached data to expire automatically.

```redis
SET user:101:profile '{"id":101,"name":"Alice"}' EX 300
```

This limits how long an unchanged cache entry remains available.

However, TTL alone does not guarantee that stale data disappears immediately after a database update.

### 🖆 Event-Based Invalidation

A database update publishes an event that tells application instances to invalidate affected cache entries.

```text
       Database Update
              |
              v
        Publish Event
              |
              v
       Event Consumer
              |
              v
       Delete Redis Key
```

This approach is useful in distributed applications with multiple application instances.

Redis Pub/Sub can deliver live invalidation signals, but it does not provide durable delivery or replay. For reliable event processing, use a durable outbox and a suitable message-processing mechanism.

# 🗁 Cache-Aside Consistency

Cache-Aside introduces a consistency challenge because the database and Redis are separate systems.

Consider this sequence:

```text
Application A       Database       Redis
     |                  |             |
     | Read cache       |             |
     |-------------------------------->|
     | Cache miss       |             |
     |<--------------------------------|
     | Read old data    |             |
     |----------------->|             |
     |                  |             |
     |                  |             |
     |                  |             |
     |             Update record      |
     |                  |             |
     |                  |             |
     |                  | Delete key  |
     |                  |------------>|
     |                  |             |
     | Store old data                 |
     |-------------------------------->|
```

This race condition can repopulate Redis with stale data after another request has invalidated it.

### 🖆 Understanding the Race Condition

Suppose:

* Request A reads an old user profile from the database.
* Request B updates the profile in the database.
* Request B deletes the Redis key.
* Request A writes its previously read profile into Redis.

The cache now contains stale information even though the update succeeded.

Deleting a key after a database update is useful, but it does not eliminate every concurrency problem.

### 🖆 Mitigation Strategies

Possible approaches include:

* Shorter TTL values.
* Versioned cache entries.
* Per-entity synchronization.
* Controlled cache population.
* Event-based invalidation.
* Database change events.
* Rechecking source versions before publishing cached values.

The appropriate solution depends on how much staleness the application can tolerate.

# 🗁 Cache-Aside With Negative Caching

Negative caching means temporarily caching the fact that a requested record does not exist.

Without negative caching, repeated requests for nonexistent users can repeatedly query the database.

Example:

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}:profile`;

  const cachedUser = await redis.get(cacheKey);

  if (cachedUser !== null) {
    const parsed = JSON.parse(cachedUser);

    return parsed;
  }

  const user = await findUserById(userId);

  if (user === null) {
    await redis.set(
      cacheKey,
      JSON.stringify({
        notFound: true,
      }),
      {
        EX: 30,
      },
    );

    return null;
  }

  await redis.set(
    cacheKey,
    JSON.stringify({
      notFound: false,
      data: user,
    }),
    {
      EX: 300,
    },
  );

  return user;
}
```

In this example:

* Existing users are cached for five minutes.
* Missing users are cached for 30 seconds.
* Repeated requests for nonexistent users avoid repeated database queries.

The application must distinguish a cached negative result from a cache miss.

It should also invalidate the negative entry when a previously nonexistent record is created.

# 🗁 Cache-Aside With TTL Jitter

If many cache entries receive the same TTL, they may expire around the same time.

This can increase database load.

TTL jitter introduces a small random variation in expiration times.

Example:

```javascript
function getCacheTTL() {
  const baseTTL = 300;
  const jitter = Math.floor(Math.random() * 60);

  return baseTTL + jitter;
}
```

Use it when storing cached data:

```javascript
await redis.set(
  "user:101:profile",
  JSON.stringify(user),
  {
    EX: getCacheTTL(),
  },
);
```

The expiration time varies between 300 and 359 seconds.

This helps distribute cache expiration across time and reduce synchronized cache misses.

# 🗁 Cache-Aside and Cache Stampede

A cache stampede occurs when many requests simultaneously encounter an expired or missing popular key.

For example:

```text
       1,000 Requests
              |
              v
       Redis Cache Miss
              |
       +------+------+
       |      |      |
       v      v      v
    Query   Query   Query
    DB      DB      DB
       |      |      |
       +------+------+
              |
              v
       Database Overload
```

One possible mitigation is request coalescing.

Request coalescing ensures that only one operation performs the expensive database lookup while other requests wait for the result.

Another option is a Redis-based refresh lock.

### 🖆 Basic Refresh Lock

```redis
SET lock:user:101:profile worker-101 NX EX 30
```

If the lock is acquired, the worker refreshes the cache.

Other workers avoid performing the same refresh simultaneously.

The lock must be released using an owner-token check, and the application must handle lock expiration and refresh failures.

A lock is not a replacement for bounded database concurrency or robust cache-refresh logic.

# 🗁 Cache-Aside With Redis Hashes

Redis Strings are convenient for caching complete serialized objects.

Redis Hashes are useful when individual fields need to be accessed separately.

Example:

```redis
HSET user:101:profile \
  id 101 \
  name Alice \
  email alice@example.com
```

Retrieve the cached profile:

```redis
HGETALL user:101:profile
```

Retrieve only the email:

```redis
HGET user:101:profile email
```

Set the expiration:

```redis
EXPIRE user:101:profile 300
```

The entire Hash expires together.

For cache-aside operations, choose between Strings and Hashes according to the application's access patterns.

# 🗁 Cache-Aside With Express.js

A common use case is caching API responses.

The following example uses Express and Redis.

Install:

```bash
npm install express redis
```

### 🖆 Application Setup

```javascript
import express from "express";
import { createClient } from "redis";

const app = express();

const redis = createClient({
  url: process.env.REDIS_URL,
});

redis.on("error", console.error);

await redis.connect();

app.use(express.json());
```

### 🖆 Database Abstraction

```javascript
async function findProductById(productId) {
  return db.product.findUnique({
    where: {
      id: Number(productId),
    },
  });
}
```

### 🖆 Cached Product Endpoint

```javascript
app.get("/products/:id", async (req, res) => {
  try {
    const productId = Number(req.params.id);

    if (!Number.isSafeInteger(productId) || productId <= 0) {
      return res.status(400).json({
        message: "Invalid product ID",
      });
    }

    const cacheKey = `product:${productId}:details`;

    const cachedProduct = await redis.get(cacheKey);

    if (cachedProduct !== null) {
      return res
        .set("X-Cache", "HIT")
        .json(JSON.parse(cachedProduct));
    }

    const product = await findProductById(productId);

    if (product === null) {
      return res
        .set("X-Cache", "MISS")
        .status(404)
        .json({
          message: "Product not found",
        });
    }

    await redis.set(
      cacheKey,
      JSON.stringify(product),
      {
        EX: 300,
      },
    );

    return res
      .set("X-Cache", "MISS")
      .json(product);
  } catch (error) {
    console.error(error);

    return res.status(500).json({
      message: "Internal server error",
    });
  }
});
```

### 🖆 Start the Server

```javascript
app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

The `X-Cache` response header helps distinguish cache hits from misses during testing.

For production systems, consider cache failures separately from database failures. A Redis outage should not automatically be treated as a database query failure if a controlled database fallback is appropriate.

# 🗁 Cache-Aside Best Practices

### 🖆 Keep the Database Authoritative

The database should remain the source of truth for data that requires persistent storage.

Redis should hold a derived copy of that data.

### 🖆 Choose TTL Values Carefully

TTL should reflect the acceptable staleness of each data type.

Avoid applying one expiration policy to every cached record.

### 🖆 Invalidate After Successful Writes

Invalidate cached entries only after the corresponding database update succeeds.

### 🖆 Use Predictable Cache Keys

Include identifiers and query parameters that affect the result.

For example:

```text
products:category:electronics:page:1:limit:20
```

### 🖆 Handle Missing Records

Use negative caching when nonexistent records are repeatedly requested.

### 🖆 Prevent Cache Stampedes

Use request coalescing, refresh locks, or background regeneration for popular keys.

### 🖆 Monitor Cache Effectiveness

Track:

* Cache hit ratio.
* Cache miss ratio.
* Redis latency.
* Database query count.
* Cache refresh failures.
* Key expiration rates.
* Redis memory usage.

### 🖆 Plan for Redis Unavailability

Define whether the application should fall back to the database, return an error, or serve a previously available result.

Protect the database from excessive fallback traffic.

### 🖆 Avoid Caching User-Specific Data Under Shared Keys

Include the relevant user, tenant, authorization scope, and query parameters in cache keys.

A cache key that omits access-control context can expose one user's data to another.

# 🗁 Common Mistakes

* Assuming Redis automatically loads data from the database.
* Querying the database before checking Redis.
* Updating the database without invalidating related cache entries.
* Treating TTL as an immediate consistency guarantee.
* Assuming deleting a key eliminates every concurrent stale-write race.
* Caching missing records indefinitely.
* Using the same TTL for every type of data.
* Ignoring cache stampedes.
* Using incomplete cache keys.
* Sharing cached user-specific data across authorization boundaries.
* Treating Redis as the authoritative database.
* Assuming Redis Pub/Sub guarantees reliable cache invalidation.

# 🗁 Hands-on Practice

### 🖆 Exercise: Build a User Cache

Create a Node.js function that retrieves user profiles through Cache-Aside.

Requirements:

* Check Redis before querying the database.
* Store successful database results.
* Use a five-minute TTL.
* Return the source of the result.

### 🖆 Exercise: Implement Negative Caching

Modify the user cache to cache missing users.

Requirements:

* Use a shorter TTL for missing records.
* Distinguish negative cache entries from cache misses.
* Invalidate the entry when a user is created.

### 🖆 Exercise: Cache Invalidation

Implement a user update endpoint.

Requirements:

* Update the database.
* Delete the cached user profile.
* Verify that the next read retrieves fresh data.

### 🖆 Exercise: TTL Jitter

Implement a randomized TTL strategy.

Requirements:

* Use a base TTL.
* Add random variation.
* Inspect expiration times for multiple keys.

### 🖆 Exercise: Cache Stampede

Simulate multiple requests for one expired key.

Requirements:

* Track how many database queries occur.
* Implement request coalescing.
* Compare the database query count before and after.

### 🖆 Exercise: API Response Caching

Create a product listing endpoint.

Requirements:

* Cache paginated results.
* Include pagination and filtering parameters in the cache key.
* Invalidate relevant cached listings after product changes.
* Inspect `X-Cache` response headers.

### 🖆 Exercise: Concurrent Cache Updates

Simulate one request reading a record while another updates it.

Observe how an old value can be repopulated after invalidation.

Investigate version-based cache keys or another synchronization strategy.

# 🗁 Knowledge Check

* What is the Cache-Aside pattern?
* Why is it also called Lazy Loading?
* What happens during a cache miss?
* Which component is responsible for populating the cache?
* Why is the database usually updated before cache invalidation?
* What is the difference between delete-based and update-based invalidation?
* What is negative caching?
* How does TTL jitter reduce cache avalanches?
* What causes a cache stampede?
* What is request coalescing?
* How can concurrent reads and writes repopulate stale cache entries?
* Why should cache keys include relevant query parameters?
* Why must authorization context be considered in cache-key design?
* What should an application do when Redis becomes unavailable?

# 🗁 Key Takeaways

* Cache-Aside is an application-managed caching strategy.
* The application checks Redis before querying the database.
* Cache misses trigger database reads and cache population.
* Cache hits avoid repeated database queries.
* Database updates commonly invalidate the corresponding Redis keys.
* Negative caching reduces repeated queries for nonexistent records.
* TTL jitter helps distribute cache expiration.
* Request coalescing and refresh locks can reduce cache stampedes.
* Concurrent reads and writes can still create stale-cache race conditions.
* Cache keys must include all parameters that affect the cached result.
* Redis should generally remain a derived caching layer rather than the authoritative data source.

# 🗁 Further Reading

* [Cache-Aside Pattern — Microsoft Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
* [Redis Commands](https://redis.io/docs/latest/commands/)
* [Redis SET](https://redis.io/docs/latest/commands/set/)
* [Redis GET](https://redis.io/docs/latest/commands/get/)
* [Redis DEL](https://redis.io/docs/latest/commands/del/)
* [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
