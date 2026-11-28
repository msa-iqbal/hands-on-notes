# Redis Expiration Patterns

Redis expiration patterns are architectural techniques for managing temporary data throughout an application's lifecycle.

Redis provides expiration commands such as `EXPIRE`, `PEXPIRE`, `EXPIREAT`, and `PERSIST`. However, using these commands effectively requires understanding how expiration interacts with application behavior, concurrency, caching, sessions, and memory management.

Expiration patterns are commonly used in:

* Session management
* Cache management
* Authentication and authorization
* OTP verification
* API rate limiting
* Distributed locks
* Temporary reservations
* Idempotency keys
* Background processing

# 🗁 Fixed Expiration Pattern

Fixed expiration means a key expires after a predefined duration, regardless of how frequently it is accessed.

For example, an authentication token may remain valid for 30 minutes after creation.

### 🖆 Implementation

```redis
SET auth:token:abc123 "user:1001" EX 1800
```

The token expires after 1,800 seconds.

Reading the key does not extend its expiration:

```redis
GET auth:token:abc123
```

Check the remaining lifetime:

```redis
TTL auth:token:abc123
```

### 🖆 Use Cases

* Password reset tokens
* Email verification tokens
* OTP codes
* Temporary invitations
* Fixed-duration authentication sessions
* Temporary download links

### 🖆 Advantages

* Predictable expiration deadlines.
* Simple implementation.
* Limits the lifetime of temporary data.
* Reduces the chance of stale temporary records remaining available.

### 🖆 Disadvantages

* Active users may lose access when their session expires.
* Users may need to authenticate again.
* Applications must handle expiration and renewal appropriately.

# 🗁 Sliding Expiration Pattern

Sliding expiration extends a key's lifetime whenever an eligible activity occurs.

For example, a session expires after 30 minutes of inactivity.

Every valid request resets the expiration to another 30 minutes.

### 🖆 Implementation

Create a session:

```redis
SET session:abc123 "user:1001" EX 1800
```

After a valid user request:

```redis
EXPIRE session:abc123 1800
```

The session receives a new 30-minute expiration deadline.

### 🖆 Node.js Implementation

```javascript
async function refreshSession(sessionId) {
  const key = `session:${sessionId}`;

  const session = await redis.get(key);

  if (!session) {
    return null;
  }

  await redis.expire(key, 1800);

  return session;
}
```

This implementation demonstrates the basic pattern.

For stronger concurrency guarantees, consider a Lua script that reads the session and refreshes its expiration atomically.

### 🖆 Use Cases

* Web application sessions
* Shopping carts
* Temporary user activity records
* Inactivity-based authentication
* Short-lived application state

### 🖆 Advantages

* Active users maintain their sessions.
* Inactive sessions eventually disappear.
* Reduces unnecessary reauthentication.

### 🖆 Disadvantages

* Continuously active sessions may never expire.
* Frequent requests generate additional Redis writes.
* A maximum session lifetime may still be necessary.

### 🖆 Sliding Expiration with an Absolute Lifetime

A useful production design combines:

* Idle timeout: expires after a period of inactivity.
* Absolute timeout: expires after a maximum lifetime regardless of activity.

For example:

```text
Idle timeout:     30 minutes
Absolute timeout: 12 hours
```

Refreshing a session should never extend it beyond its absolute deadline.

# 🗁 Cache Expiration Pattern

Cache expiration limits how long cached information remains available.

This prevents cached values from being retained indefinitely.

### 🖆 Basic Cache Entry

```redis
SET cache:product:101 '{"name":"Keyboard","price":79.99}' EX 600
```

The cached product expires after ten minutes.

When the key expires, the application can retrieve the latest information from its primary database.

### 🖆 Cache Refresh

```javascript
async function getProduct(productId) {
  const key = `cache:product:${productId}`;

  const cached = await redis.get(key);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await database.product.findUnique({
    where: {
      id: productId,
    },
  });

  if (!product) {
    return null;
  }

  await redis.set(key, JSON.stringify(product), {
    EX: 600,
  });

  return product;
}
```

This is an example of the cache-aside pattern.

### 🖆 Choosing a TTL

TTL should reflect the application's consistency requirements.

| Data Type | Example TTL |
| --- | --- |
| Product catalog | 5–30 minutes |
| User profile | 5–15 minutes |
| Application configuration | 1–24 hours |
| Search suggestions | 1–10 minutes |
| Frequently changing stock | A few seconds or less |
| Temporary dashboard data | 30–120 seconds |

These are illustrative starting points, not universal rules.

# 🗁 Cache Stampede Prevention

A cache stampede occurs when many requests try to regenerate the same expired cache entry simultaneously.

For example:

* A popular cache entry expires.
* Hundreds of requests arrive simultaneously.
* Every request finds a cache miss.
* Every request queries the database.
* Database load increases dramatically.

### 🖆 Basic Lock-Based Prevention

Use a temporary lock to allow one request to regenerate the cache.

```redis
SET lock:cache:product:101 "worker-1" NX EX 30
```

If Redis returns success, the application owns the lock.

Other requests can wait briefly, retry the cache lookup, or use a controlled fallback.

### 🖆 Node.js Example

```javascript
async function getProductWithLock(productId) {
  const cacheKey = `cache:product:${productId}`;
  const lockKey = `lock:product:${productId}`;

  const cached = await redis.get(cacheKey);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const lockToken = crypto.randomUUID();

  const acquired = await redis.set(lockKey, lockToken, {
    NX: true,
    EX: 30,
  });

  if (!acquired) {
    return null;
  }

  try {
    const product = await database.product.findUnique({
      where: {
        id: productId,
      },
    });

    if (!product) {
      return null;
    }

    await redis.set(cacheKey, JSON.stringify(product), {
      EX: 600,
    });

    return product;
  } finally {
    await redis.eval(
      `
        if redis.call("GET", KEYS[1]) == ARGV[1] then
          return redis.call("DEL", KEYS[1])
        end

        return 0
      `,
      {
        keys: [lockKey],
        arguments: [lockToken],
      }
    );
  }
}
```

The ownership token ensures that a worker only deletes its own lock.

This is an illustrative single-instance lock-based cache regeneration pattern. Production implementations also need bounded waiting, timeout handling, appropriate database query limits, and a fallback strategy.

# 🗁 Randomized TTL Pattern

Randomized TTL, also called TTL jitter, adds a random duration to expiration times.

It helps prevent many cache entries from expiring simultaneously.

### 🖆 The Problem

Imagine an application caching 10,000 products at the same time:

```redis
SET cache:product:101 "data" EX 600
SET cache:product:102 "data" EX 600
SET cache:product:103 "data" EX 600
```

If all entries are created together, they may expire around the same time.

This can produce a large number of cache misses simultaneously.

### 🖆 Adding TTL Jitter

Instead of assigning every entry exactly 600 seconds, use a random additional duration.

```javascript
function getCacheTTL() {
  const baseTTL = 600;
  const jitter = Math.floor(Math.random() * 120);

  return baseTTL + jitter;
}

async function cacheProduct(productId, product) {
  const ttl = getCacheTTL();

  await redis.set(
    `cache:product:${productId}`,
    JSON.stringify(product),
    {
      EX: ttl,
    }
  );
}
```

The resulting expiration duration ranges from 600 to 719 seconds.

### 🖆 Advantages

* Distributes cache expiration over time.
* Reduces synchronized cache misses.
* Helps smooth database traffic.
* Simple to implement.

# 🗁 Negative Caching Pattern

Negative caching stores the result of a failed lookup, usually when a requested record does not exist.

Without negative caching, repeated requests for a nonexistent resource can repeatedly hit the database.

### 🖆 Example

A user requests a nonexistent product:

```text
GET /products/999999
```

The application checks Redis first.

If the cache contains a special marker indicating that the product does not exist, the application can return a not-found response without querying the database again.

### 🖆 Implementation

```javascript
const NOT_FOUND = "__NOT_FOUND__";

async function getProduct(productId) {
  const key = `cache:product:${productId}`;

  const cached = await redis.get(key);

  if (cached === NOT_FOUND) {
    return null;
  }

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await database.product.findUnique({
    where: {
      id: productId,
    },
  });

  if (!product) {
    await redis.set(key, NOT_FOUND, {
      EX: 60,
    });

    return null;
  }

  await redis.set(key, JSON.stringify(product), {
    EX: 600,
  });

  return product;
}
```

### 🖆 Why Use a Shorter TTL?

A nonexistent product might be created later.

Using a short negative-cache TTL reduces the time during which the application continues reporting that the product does not exist after it has been created.

### 🖆 Use Cases

* User lookup
* Product lookup
* DNS-style negative caching
* API resource lookup
* Database existence checks

# 🗁 Temporary Lock Pattern

Redis expiration is frequently used to implement temporary locks.

A lock prevents multiple workers from performing the same protected operation simultaneously.

### 🖆 Acquiring a Lock

```redis
SET lock:order:1001 "unique-token" NX PX 30000
```

Explanation:

* `lock:order:1001` identifies the protected resource.
* `unique-token` identifies the lock owner.
* `NX` prevents replacing an existing lock.
* `PX 30000` automatically expires the lock after 30 seconds.

If the command succeeds, the worker acquired the lock.

If it fails, another worker may already hold it.

### 🖆 Releasing a Lock Safely

Never blindly delete a lock without checking its ownership.

A lock may have expired and been acquired by another worker.

Use a Lua script:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end

return 0
```

Execute it through Node.js:

```javascript
async function releaseLock(lockKey, token) {
  return redis.eval(
    `
      if redis.call("GET", KEYS[1]) == ARGV[1] then
        return redis.call("DEL", KEYS[1])
      end

      return 0
    `,
    {
      keys: [lockKey],
      arguments: [token],
    }
  );
}
```

### 🖆 Important Lock Considerations

* Generate a unique token for each lock acquisition.
* Set an expiration to avoid permanent locks after worker failure.
* Release locks only when ownership matches.
* Choose a TTL based on expected operation duration.
* Handle lock expiration while work is still running.
* Consider fencing tokens for operations where an expired lock holder could continue modifying shared resources.
* Understand Redis replication and failover behavior before using locks for critical distributed coordination.

A simple Redis lock is not automatically a complete distributed locking solution.

# 🗁 API Rate-Limiting Expiration Pattern

Expiration is useful for implementing time-window counters.

For example, an API may allow 100 requests per user per minute.

### 🖆 Fixed-Window Counter

Create a counter with a one-minute expiration:

```redis
SET rate:user:1001 1 EX 60 NX
```

Increment it:

```redis
INCR rate:user:1001
```

Check its current value:

```redis
GET rate:user:1001
```

When the key expires, the next request starts a new counter window.

### 🖆 Atomic Initialization and Increment

A production implementation should avoid races between counter creation and expiration assignment.

Use a Lua script:

```lua
local current = redis.call("INCR", KEYS[1])

if current == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end

return current
```

Execute it through Node.js:

```javascript
async function incrementRateLimit(userId) {
  const key = `rate:user:${userId}`;

  return redis.eval(
    `
      local current = redis.call("INCR", KEYS[1])

      if current == 1 then
          redis.call("EXPIRE", KEYS[1], ARGV[1])
      end

      return current
    `,
    {
      keys: [key],
      arguments: ["60"],
    }
  );
}
```

The script increments the counter and assigns expiration atomically.

### 🖆 Limitation of Fixed Windows

A fixed-window limiter can allow bursts around window boundaries.

For example, a user could make 100 requests immediately before expiration and another 100 immediately afterward.

For more controlled traffic shaping, consider sliding-window counters, sliding-window logs, or token-bucket algorithms.

# 🗁 Idempotency Key Expiration Pattern

Idempotency keys prevent duplicate processing when clients retry requests.

For example, a payment API may receive the same request multiple times because the client did not receive the original response.

### 🖆 Basic Implementation

Create an idempotency key:

```redis
SET idempotency:payment:abc123 "processing" NX EX 86400
```

The key remains valid for 24 hours.

If the same request arrives again, the application checks whether the idempotency key already exists.

If it exists, the application should return the previously stored result or indicate that processing is already underway rather than executing the operation again.

### 🖆 Recommended Data Lifecycle

```text
Request received
      |
      v
Check idempotency key
      |
      +---- Existing result
      |         |
      |         v
      |    Return stored result
      |
      +---- No existing key
                |
                v
        Reserve idempotency key
                |
                v
        Process the operation
                |
                v
        Store the final result
                |
                v
        Retain until expiration
```

### 🖆 Important Considerations

* Use a unique key for each logical operation.
* Store the request identity or fingerprint to detect conflicting reuse.
* Distinguish processing, successful, and failed states.
* Store the completed response for safe retries.
* Use database transactions or an appropriate coordination strategy when the business operation and idempotency record must remain consistent.
* Choose a retention period that covers the expected retry window.

Expiration alone does not guarantee exactly-once execution.

# 🗁 Choosing an Expiration Strategy

| Pattern | Expiration Behavior | Typical Use |
| --- | --- | --- |
| Fixed expiration | Deadline never moves | OTP and reset tokens |
| Sliding expiration | Extended after activity | User sessions |
| Cache expiration | Cached value expires | Database caching |
| TTL jitter | Randomized expiration | Large cache collections |
| Negative caching | Short expiration for missing data | Resource lookups |
| Temporary lock | Lock automatically expires | Worker coordination |
| Rate limiting | Counter expires after a window | API protection |
| Idempotency | Request identity expires after retention | Payment APIs |

# 🗁 Best Practices

* Choose expiration durations based on actual application requirements.
* Prefer atomic commands or Lua scripts when multiple operations must work together.
* Use unique ownership tokens for temporary locks.
* Add TTL jitter to large groups of synchronized cache entries.
* Use short TTLs for negative-cache entries.
* Combine sliding and absolute expiration for long-lived sessions.
* Do not rely on expiration alone for authorization or payment correctness.
* Monitor expiration rates and memory usage.
* Avoid unnecessarily long-lived temporary data.
* Consider Redis eviction policies alongside expiration.
* Ensure application and Redis clocks are synchronized when using absolute expiration.
* Test expiration behavior under concurrent requests and Redis restarts.
* Remember that expired keys become logically unavailable even if physical memory reclamation occurs later.

# 🗁 Hands-on Practice

### 🖆 Exercise: Session Management

Implement a session system using Redis.

Requirements:

* Create a session with a 30-minute idle timeout.
* Refresh the idle timeout after valid activity.
* Enforce a separate maximum session lifetime.
* Remove the session on logout.
* Reject expired sessions.

### 🖆 Exercise: Cache Stampede Prevention

Build a product cache with multiple concurrent requests.

Requirements:

* Retrieve cached data when available.
* Acquire a temporary lock on a cache miss.
* Allow only the lock owner to regenerate the cache.
* Release the lock using an ownership token.
* Add randomized TTL values.
* Handle requests that cannot acquire the lock.

### 🖆 Exercise: API Rate Limiting

Implement a fixed-window rate limiter.

Requirements:

* Allow 100 requests per minute per user.
* Increment counters atomically.
* Set expiration only when initializing a counter.
* Reject requests after the limit is reached.
* Return the remaining request allowance.

### 🖆 Exercise: Idempotent Payment API

Build a simplified payment endpoint.

Requirements:

* Accept an idempotency key.
* Prevent duplicate execution.
* Store processing and completed states.
* Return the original result for repeated requests.
* Expire idempotency records after 24 hours.
* Handle concurrent requests using an atomic design.

# 🗁 Knowledge Check

* What is the difference between fixed and sliding expiration?
* Why might an application combine idle and absolute session expiration?
* What is a cache stampede?
* How does TTL jitter reduce synchronized cache expiration?
* What is negative caching?
* Why should negative-cache entries generally have shorter TTLs?
* How can Redis expiration support temporary distributed locks?
* Why should a lock have a unique ownership token?
* Why is atomic counter initialization important for rate limiting?
* What problem do idempotency keys solve?
* Does expiration alone guarantee exactly-once execution?
* Why should expiration not be treated as a replacement for proper authorization and transaction design?

# 🗁 Key Takeaways

* Redis expiration is a building block for many application-level patterns.
* Fixed expiration provides predictable deadlines.
* Sliding expiration supports inactivity-based session management.
* Cache expiration limits the lifetime of cached information.
* TTL jitter helps prevent cache stampedes caused by synchronized expiration.
* Negative caching reduces repeated lookups for nonexistent resources.
* Temporary locks use expiration to recover from abandoned lock ownership.
* Rate limiters use expiring counters to manage request windows.
* Idempotency keys use expiration to control duplicate-request protection periods.
* Atomic operations, ownership checks, and appropriate TTL selection are essential for reliable implementations.

# 🗁 Further Reading

* [Redis Key Expiration](https://redis.io/docs/latest/develop/using-commands/keyspace/)
* [Redis EXPIRE Command](https://redis.io/docs/latest/commands/expire/)
* [Redis SET Command](https://redis.io/docs/latest/commands/set/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Lua Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Redis Node.js Client](https://redis.io/docs/latest/develop/clients/nodejs/)
