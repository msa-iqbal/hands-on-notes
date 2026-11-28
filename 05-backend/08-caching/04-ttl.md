# TTL (Time to Live)

TTL stands for **Time to Live**. It defines how long a piece of data remains valid or available before it expires.

In caching systems, TTL determines how long a cached entry should be retained.

For example, an application might cache product information for five minutes:

```text
Key: product:100
Value: Mechanical Keyboard
TTL: 300 seconds
```

After 300 seconds, Redis considers the key expired and makes it unavailable through normal key lookup.

TTL helps applications balance:

* Data freshness.
* Cache hit rate.
* Memory consumption.
* Database workload.
* Application performance.

# 🗁 Why TTL Is Important

Without expiration, cached data may remain in memory indefinitely unless explicitly removed.

This can create several problems:

* Outdated information.
* Unnecessary memory consumption.
* Increased cache maintenance.
* Stale API responses.
* Old session data remaining available.
* Temporary records accumulating over time.

TTL provides an automatic expiration mechanism.

For example, an application can store an OTP for five minutes without implementing a separate cleanup process for every OTP.

```text
OTP Created
    |
    v
Store OTP in Redis
    |
    v
TTL: 300 Seconds
    |
    v
OTP Expires Automatically
```

# 🗁 How TTL Works

When an application creates a cache entry with TTL, Redis associates an expiration time with its key.

Conceptually:

```text
Key: user:1
Value: Muhammad
Created: 10:00:00
TTL: 300 seconds
Expires: 10:05:00
```

If the application requests the key before expiration, Redis returns the value.

After expiration, the key is no longer available.

```text
10:00:00  Key Created
10:01:00  Key Available
10:02:00  Key Available
10:03:00  Key Available
10:04:00  Key Available
10:05:00  Key Expired
```

Expiration does not necessarily mean Redis removes the key's memory at the exact expiration instant. Redis uses expiration mechanisms that include passive checks when keys are accessed and active expiration work in the background.

# 🗁 Setting TTL in Redis

Redis supports several commands for assigning expiration times.

# 🗁 EXPIRE

`EXPIRE` sets a key's expiration time in seconds.

```redis
SET user:1 "Muhammad"

EXPIRE user:1 300
```

The key expires after 300 seconds.

The command returns:

```text
(integer) 1
```

A return value of `1` indicates that the expiration was successfully assigned.

A return value of `0` means the key did not exist or the expiration could not be applied.

# 🗁 PEXPIRE

`PEXPIRE` sets expiration in milliseconds.

```redis
SET temporary:data "Hello"

PEXPIRE temporary:data 5000
```

The key expires after five seconds.

Use milliseconds when an application needs finer expiration control.

# 🗁 SET With EX

Redis allows expiration to be configured directly when storing a string.

```redis
SET session:abc123 "user:1" EX 1800
```

The key expires after 1,800 seconds, or 30 minutes.

This is generally preferable to issuing separate `SET` and `EXPIRE` commands because the value and expiration are assigned together.

# 🗁 SET With PX

`PX` assigns expiration in milliseconds.

```redis
SET temporary:token "abc123" PX 10000
```

The key expires after 10,000 milliseconds.

# 🗁 EXAT and PXAT

Redis also supports absolute expiration timestamps.

**EXAT**

Sets expiration at a Unix timestamp expressed in seconds.

```redis
SET session:abc123 "user:1" EXAT 1790000000
```

**PXAT**

Sets expiration at a Unix timestamp expressed in milliseconds.

```redis
SET session:abc123 "user:1" PXAT 1790000000000
```

These commands are useful when expiration must correspond to a specific absolute time rather than a duration from the current moment.

# 🗁 Checking TTL

Redis provides commands to inspect the remaining lifetime of a key.

**TTL**

Returns the remaining expiration time in seconds.

```redis
TTL session:abc123
```

Possible results:

```text
(integer) 120
```

The key has approximately 120 seconds remaining.

```text
(integer) -1
```

The key exists but has no expiration.

```text
(integer) -2
```

The key does not exist, including when it has already expired.

**PTTL**

Returns the remaining expiration time in milliseconds.

```redis
PTTL session:abc123
```

Use `PTTL` when millisecond-level precision is useful.

# 🗁 Removing TTL

Redis allows an expiration time to be removed without deleting the key.

Use `PERSIST`:

```redis
PERSIST user:1
```

After this command, the key no longer has an expiration time.

Check the result:

```redis
TTL user:1
```

Expected result:

```text
(integer) -1
```

The key remains available until it is explicitly deleted or otherwise removed.

# 🗁 Updating TTL

Setting a new expiration replaces the existing expiration time.

Example:

```redis
SET session:abc123 "user:1" EX 300

EXPIRE session:abc123 600
```

The key now has a new expiration duration of 600 seconds from the time the second command executes.

Updating a key's value with ordinary `SET` also removes its existing TTL unless a new expiration is specified or the appropriate `KEEPTTL` option is used.

Example:

```redis
SET session:abc123 "updated"
```

The key now has no expiration.

To preserve its existing TTL:

```redis
SET session:abc123 "updated" KEEPTTL
```

This distinction is important when updating cached records or session information.

# 🗁 Redis Expiration Conditions

Redis supports conditions that control when expiration can be assigned or changed.

Common options include:

| Option | Meaning |
| --- | --- |
| NX | Set expiration only if the key has no expiration |
| XX | Set expiration only if the key already has an expiration |
| GT | Set expiration only if the new expiration is greater |
| LT | Set expiration only if the new expiration is smaller |

Example:

```redis
EXPIRE session:abc123 600 NX
```

This sets an expiration only if the key does not already have one.

Example:

```redis
EXPIRE session:abc123 1200 GT
```

This changes the expiration only if the new expiration is greater than the existing expiration.

These options are useful when multiple parts of an application may update expiration policies.

# 🗁 Absolute TTL vs Sliding TTL

TTL can be implemented using different expiration behaviors.

**Absolute TTL**

The expiration time is established when the entry is created and does not change when the entry is accessed.

Example:

```text
Session Created: 10:00
TTL: 30 Minutes

10:05  User Activity
10:10  User Activity
10:20  User Activity
10:30  Session Expires
```

Even though the user remains active, the session expires at its original expiration time unless the application explicitly extends it.

**Sliding TTL**

The expiration time is extended whenever the entry is accessed or refreshed.

Example:

```text
Session Created: 10:00
TTL: 30 Minutes

10:05  Access -> Expires at 10:35
10:20  Access -> Expires at 10:50
10:40  Access -> Expires at 11:10
```

The session remains valid while activity continues within the configured inactivity window.

Sliding expiration is useful for inactivity-based sessions.

# 🗁 Implementing Absolute TTL

A simple Redis example:

```redis
SET session:abc123 "user:1" EX 1800
```

The session expires after 30 minutes regardless of subsequent reads.

Reading the key does not automatically reset its TTL.

# 🗁 Implementing Sliding TTL

A sliding expiration policy can be implemented by extending the expiration whenever the session is accessed.

```typescript
async function getSession(sessionId: string) {
  const key = `session:${sessionId}`;

  const session = await redis.get(key);

  if (session === null) {
    return null;
  }

  await redis.expire(key, 1800);

  return JSON.parse(session);
}
```

Every successful access extends the session lifetime by 30 minutes.

For security-sensitive sessions, the application should also enforce an absolute maximum lifetime. Otherwise, continuous activity may keep a session alive indefinitely.

# 🗁 TTL for Different Application Data

Different data types require different expiration policies.

| Data | Example TTL | Reason |
| --- | ---: | --- |
| OTP | 5 minutes | Short validity period |
| Password Reset Token | 15 minutes | Limited recovery window |
| API Response Cache | 5 minutes | Balance freshness and performance |
| User Session | 30 minutes | Inactivity-based expiration |
| Rate Limit Counter | 60 seconds | Fixed counting window |
| Temporary Verification Code | 5 minutes | Prevent indefinite validity |
| Product Information | 5 minutes | Reduce repeated database queries |
| Static Reference Data | 1 hour | Relatively infrequent changes |

These values are examples. Real expiration periods should follow business rules, security requirements, and data update frequency.

# 🗁 TTL for API Caching

TTL is frequently used to cache API responses.

Example:

```typescript
async function getProduct(id: number) {
  const key = `product:${id}`;

  const cached = await redis.get(key);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await database.product.findUnique({
    where: { id },
  });

  if (!product) {
    return null;
  }

  await redis.set(
    key,
    JSON.stringify(product),
    {
      EX: 300,
    }
  );

  return product;
}
```

The product is cached for five minutes.

After expiration, the next request retrieves fresh data from the database and repopulates the cache.

TTL alone does not guarantee that data is immediately fresh after an update. Explicit invalidation may still be required.

# 🗁 TTL for User Sessions

Redis can store temporary session information.

Example:

```typescript
interface SessionData {
  userId: number;
  role: string;
  createdAt: number;
}

async function createSession(
  sessionId: string,
  session: SessionData
) {
  await redis.set(
    `session:${sessionId}`,
    JSON.stringify(session),
    {
      EX: 1800,
    }
  );
}
```

The session expires after 30 minutes.

Retrieve it:

```typescript
async function getSession(sessionId: string) {
  const value = await redis.get(`session:${sessionId}`);

  if (value === null) {
    return null;
  }

  return JSON.parse(value) as SessionData;
}
```

Delete it during logout:

```typescript
async function deleteSession(sessionId: string) {
  await redis.del(`session:${sessionId}`);
}
```

A session should also be invalidated when the account is disabled, credentials are compromised, or the application requires explicit revocation.

# 🗁 TTL for OTP Verification

One-time passwords should have a limited validity period.

Example:

```typescript
async function createOtp(
  userId: number,
  otp: string
) {
  const key = `otp:${userId}`;

  await redis.set(
    key,
    otp,
    {
      EX: 300,
    }
  );
}
```

Verify the OTP:

```typescript
async function verifyOtp(
  userId: number,
  submittedOtp: string
) {
  const key = `otp:${userId}`;

  const storedOtp = await redis.get(key);

  if (storedOtp === null) {
    return false;
  }

  if (storedOtp !== submittedOtp) {
    return false;
  }

  await redis.del(key);

  return true;
}
```

This is a basic illustration. Production verification should also include cryptographically secure OTP generation, attempt limits, secure storage, and protection against concurrent verification attempts.

# 🗁 TTL for Rate Limiting

TTL is useful for implementing time-window counters.

Suppose an API allows five requests per minute.

Redis can track the number of requests made by a client.

```typescript
async function checkRateLimit(
  userId: number
): Promise<boolean> {
  const key = `rate-limit:${userId}`;

  const count = await redis.incr(key);

  if (count === 1) {
    await redis.expire(key, 60);
  }

  return count <= 5;
}
```

This illustrates a fixed-window counter.

There is a small failure window between `INCR` and `EXPIRE`. If the process fails after incrementing but before setting expiration, the key may remain without TTL.

For production use, combine the counter and expiration assignment atomically, for example with a Redis Lua script or a suitable transactional approach.

# 🗁 TTL Jitter

TTL jitter adds a random variation to expiration times.

It helps prevent many cache entries from expiring simultaneously.

Suppose an application caches 10,000 products with exactly the same TTL:

```text
Product 1 -> 300 seconds
Product 2 -> 300 seconds
Product 3 -> 300 seconds
...
Product 10000 -> 300 seconds
```

Many entries may expire around the same time, producing a large number of cache misses.

With TTL jitter:

```text
Product 1 -> 287 seconds
Product 2 -> 314 seconds
Product 3 -> 296 seconds
Product 4 -> 321 seconds
Product 5 -> 305 seconds
```

Expiration becomes more distributed.

**Node.js Example**

```typescript
function getTTL(
  baseTTL: number,
  jitter: number
): number {
  const variation = Math.floor(
    Math.random() * (jitter + 1)
  );

  return baseTTL + variation;
}
```

Usage:

```typescript
const ttl = getTTL(300, 60);

await redis.set(
  "product:100",
  JSON.stringify(product),
  {
    EX: ttl,
  }
);
```

The resulting TTL ranges from 300 to 360 seconds.

TTL jitter is particularly useful for large caches containing many entries created together.

# 🗁 TTL and Cache Stampede

A cache stampede occurs when many requests attempt to retrieve the same value after it expires.

Example:

```text
Popular Product Cache Expires
             |
             v
       Cache Miss
             |
     +-------+-------+
     |       |       |
     v       v       v
  Request Request Request
     |       |       |
     +-------+-------+
             |
             v
          Database
```

All requests may independently query the database.

TTL-related prevention techniques include:

* Adding TTL jitter.
* Refreshing popular entries before expiration.
* Using request coalescing.
* Using distributed locks.
* Serving stale data temporarily where appropriate.

TTL jitter helps distribute expiration times, but it does not guarantee that a particular popular key will not cause a stampede.

# 🗁 TTL and Memory Management

TTL helps remove temporary data, but it is not a complete memory-management strategy.

Redis can still consume significant memory when:

* Too many keys are created.
* Values are very large.
* Keys have excessively long TTL values.
* Some keys have no expiration.
* Application traffic generates large amounts of temporary data.

Monitor memory usage:

```redis
INFO memory
```

Inspect the memory used by a key:

```redis
MEMORY USAGE product:100
```

Check whether a key has expiration:

```redis
TTL product:100
```

A production cache should have an intentional memory limit and an appropriate eviction policy.

# 🗁 TTL and Eviction

TTL expiration and eviction are different mechanisms.

**Expiration**

A key becomes invalid because its configured lifetime has ended.

**Eviction**

Redis removes keys to make room when memory usage reaches its configured limit and the selected eviction policy permits removal.

Example:

```text
Redis Memory Limit Reached
          |
          v
   Eviction Policy Runs
          |
          v
    Selected Keys Removed
```

A key may be evicted before its TTL expires.

Likewise, a key without TTL may still be evicted under an appropriate memory policy.

TTL controls the intended lifetime of an entry. Eviction manages memory pressure.

# 🗁 Keyspace Notifications

Redis supports keyspace notifications, which can publish events when certain key operations occur.

Expiration notifications can be useful for reacting to expired keys.

Example configuration:

```redis
CONFIG SET notify-keyspace-events Ex
```

Subscribe to expiration events for database zero:

```redis
PSUBSCRIBE __keyevent@0__:expired
```

When a key expires, Redis may publish its name to the relevant channel.

Important considerations:

* Notifications are disabled by default.
* They add some processing overhead.
* Expiration events are not guaranteed to occur at the exact TTL boundary.
* Notifications are not a durable event-processing mechanism.
* Subscribers may miss events while disconnected.

Do not use keyspace notifications as the only mechanism for critical business workflows.

# 🗁 Common TTL Mistakes

**Forgetting to Set TTL**

Temporary cache entries may remain indefinitely.

**Using One TTL for Every Data Type**

Different data requires different freshness and expiration requirements.

**Resetting TTL Accidentally**

A normal `SET` operation removes an existing expiration unless a new expiration is specified or `KEEPTTL` is used.

**Using Excessively Short TTL Values**

Frequent expiration can cause repeated database queries and reduce cache effectiveness.

**Using Excessively Long TTL Values**

Long-lived entries may become stale.

**Confusing TTL With Eviction**

Expiration and memory-based eviction are different mechanisms.

**Assuming Exact Expiration Timing**

Redis expiration processing is not guaranteed to remove memory at the exact expiration timestamp.

**Using Sliding TTL Without an Absolute Limit**

A continuously active session may remain valid indefinitely.

**Ignoring Atomicity**

Separate counter and expiration commands can introduce race conditions or failure windows.

# 🗁 Best Practices

* Set TTL for temporary data.
* Choose expiration periods based on data freshness requirements.
* Use `SET` with `EX` or `PX` when storing values with expiration.
* Use `TTL` and `PTTL` to inspect remaining lifetime.
* Use `PERSIST` only when removing expiration is intentional.
* Understand how `SET` affects existing TTL.
* Use `KEEPTTL` when preserving an existing expiration is required.
* Add TTL jitter for large groups of simultaneously created cache entries.
* Use sliding expiration carefully.
* Enforce maximum lifetimes for security-sensitive sessions.
* Monitor Redis memory and eviction metrics.
* Design cache invalidation independently of TTL.
* Use atomic operations or scripts for counters that require reliable expiration.
* Do not depend on expiration notifications for critical processing.

# 🗁 Practical Exercises

* Store a Redis key with a five-minute TTL.
* Check the remaining lifetime using `TTL`.
* Compare `TTL` and `PTTL`.
* Update a key without expiration and observe its TTL.
* Use `KEEPTTL` to preserve an existing expiration.
* Remove expiration using `PERSIST`.
* Implement absolute TTL for an API response.
* Implement sliding TTL for a session.
* Create an OTP verification system with expiration.
* Build a fixed-window rate limiter.
* Add random TTL jitter to cached products.
* Simulate simultaneous expiration of many cache keys.
* Monitor memory usage while creating temporary entries.
* Compare expiration behavior with memory-based eviction.

# 🗁 Key Takeaways

* TTL defines how long a cached entry remains valid.
* Redis supports expiration in seconds and milliseconds.
* `EXPIRE` and `PEXPIRE` set expiration on existing keys.
* `SET EX` and `SET PX` store values with expiration.
* `TTL` and `PTTL` inspect remaining lifetime.
* `PERSIST` removes a key's expiration.
* `KEEPTTL` preserves an existing expiration when updating a string.
* Absolute TTL does not extend automatically when a key is accessed.
* Sliding TTL extends expiration after activity.
* TTL jitter distributes expiration times.
* TTL can help reduce stale data and unnecessary memory usage.
* Expiration and eviction are separate mechanisms.
* TTL must be combined with appropriate invalidation and monitoring strategies.

# 🗁 Further Reading

* [Redis EXPIRE Command](https://redis.io/docs/latest/commands/expire/)
* [Redis PEXPIRE Command](https://redis.io/docs/latest/commands/pexpire/)
* [Redis TTL Command](https://redis.io/docs/latest/commands/ttl/)
* [Redis PTTL Command](https://redis.io/docs/latest/commands/pttl/)
* [Redis PERSIST Command](https://redis.io/docs/latest/commands/persist/)
* [Redis SET Command](https://redis.io/docs/latest/commands/set/)
* [Redis Key Expiration](https://redis.io/docs/latest/develop/use/keyspace/)
* [Redis Keyspace Notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)
