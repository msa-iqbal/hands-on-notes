# Redis Expiration Basics

Redis expiration is a mechanism that automatically removes keys after a specified period of time.

It is one of the most important Redis features because Redis is commonly used for temporary data such as:

* Cached database results
* User sessions
* Authentication tokens
* Password reset tokens
* Temporary verification codes
* Rate-limiting counters
* Temporary locks
* Short-lived application data

Instead of manually deleting temporary data, Redis can expire keys automatically.

# 🗁 Understanding Key Expiration

A Redis key can have an expiration time, also called a TTL (Time To Live).

TTL represents how long a key is allowed to exist before Redis considers it expired.

For example:

```redis
SET session:1001 "user-data"
EXPIRE session:1001 60
```

The key `session:1001` will expire after approximately 60 seconds.

Before expiration:

```redis
GET session:1001
```

Result:

```text
"user-data"
```

After expiration:

```redis
GET session:1001
```

Result:

```text
(nil)
```

Redis treats an expired key as nonexistent.

### 🖆 Expiration Lifecycle

A key with an expiration follows this general lifecycle:

* A key is created.
* An expiration time is assigned.
* The key remains available while its TTL is valid.
* The expiration deadline is reached.
* Redis treats the key as expired.
* Redis removes the expired key from memory.

Expiration does not require an application to continuously monitor the key.

# 🗁 Setting Expiration During Key Creation

Redis supports setting expiration directly when creating or updating a string key.

### 🖆 EX

Sets a key with an expiration measured in seconds.

```redis
SET session:1001 "user-data" EX 3600
```

The key expires after 3,600 seconds (one hour).

### 🖆 PX

Sets a key with an expiration measured in milliseconds.

```redis
SET otp:1001 "482913" PX 300000
```

The key expires after 300,000 milliseconds (five minutes).

### 🖆 EXAT

Sets an absolute expiration time using a Unix timestamp in seconds.

```redis
SET session:1001 "user-data" EXAT 1790000000
```

The key expires at the specified Unix timestamp.

### 🖆 PXAT

Sets an absolute expiration time using a Unix timestamp in milliseconds.

```redis
SET session:1001 "user-data" PXAT 1790000000000
```

### 🖆 KEEPTTL

Preserves the existing expiration when replacing a string value with `SET`.

```redis
SET session:1001 "updated-user-data" KEEPTTL
```

Without `KEEPTTL`, an ordinary `SET` replaces the value and removes the existing TTL.

### 🖆 NX and XX with Expiration

Expiration options can be combined with conditional creation or updating.

Create a key only if it does not already exist:

```redis
SET lock:order:1001 "worker-1" NX EX 30
```

Update an existing key only:

```redis
SET session:1001 "updated-data" XX EX 3600
```

These options are useful for temporary locks and session management.

# 🗁 Expiration Units

Redis provides several expiration-related commands with different time units.

| Command | Time Unit | Purpose |
| --- | --- | --- |
| `EXPIRE` | Seconds | Set relative expiration |
| `PEXPIRE` | Milliseconds | Set relative expiration |
| `EXPIREAT` | Unix seconds | Set absolute expiration |
| `PEXPIREAT` | Unix milliseconds | Set absolute expiration |
| `TTL` | Seconds | Read remaining lifetime |
| `PTTL` | Milliseconds | Read remaining lifetime |

Expiration deadlines are based on absolute time internally.

This means expiration continues to progress even if the Redis server is stopped and restarted, provided the key and its expiration metadata are restored through persistence.

# 🗁 How Redis Handles Expired Keys

Redis uses two complementary expiration mechanisms.

### 🖆 Passive Expiration

Passive expiration happens when a client accesses a key that has already expired.

For example:

```redis
SET otp:1001 "482913" EX 30
```

After the expiration deadline:

```redis
GET otp:1001
```

Redis checks the key's expiration time.

If the key has expired, Redis treats it as missing and removes it as part of expiration processing.

The application does not need to explicitly delete the key.

### 🖆 Active Expiration

Active expiration happens when Redis periodically examines keys that have expiration times.

Redis samples expiring keys and removes those that have passed their deadlines.

This prevents expired keys from remaining in memory indefinitely simply because nobody accesses them.

### 🖆 Why Both Mechanisms Are Necessary

Passive expiration alone would leave expired keys in memory when applications never access them again.

Active expiration alone would require Redis to inspect every expiring key continuously, creating unnecessary processing overhead.

Using both mechanisms provides a practical balance between memory reclamation and server performance.

# 🗁 Expiration and Memory Management

Expiration is particularly important when Redis is used as a cache.

Consider an application that caches database records:

```redis
SET product:101 '{"name":"Keyboard","price":79.99}' EX 600
```

The cached record expires after ten minutes.

When the application requests the product again after expiration:

* Redis no longer provides the expired value.
* The application retrieves the current record from the database.
* The application stores the refreshed value in Redis.

This helps prevent cached data from remaining available indefinitely.

However, expiration is not a complete memory-management strategy.

Redis also provides memory eviction policies that determine what happens when the configured memory limit is reached.

Expiration and eviction are different mechanisms:

| Feature | Expiration | Eviction |
| --- | --- | --- |
| Trigger | Key reaches its deadline | Memory limit requires space |
| Configuration | Per-key TTL | Server-wide eviction policy |
| Scope | Keys with expiration | Depends on eviction policy |
| Main purpose | Remove temporary data | Manage memory pressure |

# 🗁 Important Expiration Behaviors

### 🖆 Updating a Key Can Remove Its TTL

An ordinary `SET` replaces the value and removes the existing expiration.

Example:

```redis
SET session:1001 "original-data" EX 3600

SET session:1001 "updated-data"
```

The second command removes the expiration.

The key now persists until it is explicitly expired, deleted, or evicted.

To preserve its expiration:

```redis
SET session:1001 "updated-data" KEEPTTL
```

### 🖆 Updating a Hash Field Preserves the Key TTL

Redis Hashes are collections of fields stored under one key.

Updating an existing hash field does not remove the expiration associated with the hash key.

```redis
HSET user:1001 name "Alice"

EXPIRE user:1001 3600

HSET user:1001 email "alice@example.com"
```

The hash key retains its original expiration.

### 🖆 Deleting and Recreating a Key

Deleting a key removes its expiration metadata as well.

```redis
SET cache:product:101 "old-value" EX 300

DEL cache:product:101

SET cache:product:101 "new-value"
```

The newly created key has no expiration.

### 🖆 Expiration Applies to the Entire Key

For ordinary key-level expiration:

```redis
HSET user:1001 name "Alice" email "alice@example.com"

EXPIRE user:1001 3600
```

The entire hash expires after one hour.

Both `name` and `email` become unavailable together.

Newer Redis versions also provide hash-field expiration commands for independently expiring hash fields, but ordinary `EXPIRE` remains key-level.

### 🖆 Expiration Is Not an Exact-Time Scheduling Guarantee

Redis expiration is deadline-based, but physical memory reclamation may happen after the deadline.

Redis treats an expired key as nonexistent when it is accessed, even if active expiration has not yet physically removed it.

Do not use key expiration as a precise job scheduler or as a guarantee that a callback will execute at an exact timestamp.

# 🗁 Practical Examples

### 🖆 Temporary OTP

Create a one-time verification code:

```redis
SET otp:user:1001 "482913" EX 300
```

The code is available for five minutes.

Retrieve it:

```redis
GET otp:user:1001
```

After five minutes, Redis treats the key as expired.

For security-sensitive verification workflows, validate and consume the code atomically rather than relying on separate read and delete operations.

### 🖆 User Session

Create a temporary session:

```redis
SET session:abc123 '{"userId":1001,"role":"admin"}' EX 1800
```

The session expires after thirty minutes.

Extend its lifetime:

```redis
EXPIRE session:abc123 1800
```

This is useful for implementing session expiration and sliding session lifetimes.

### 🖆 API Rate-Limiting Counter

Create a request counter:

```redis
SET rate:user:1001 1 EX 60
```

Increment the counter:

```redis
INCR rate:user:1001
```

The counter expires after sixty seconds.

This example demonstrates the basic expiration concept. A production rate limiter should initialize the counter and expiration atomically, typically with a Redis script or another atomic operation.

### 🖆 Temporary Cache

Store a database result:

```redis
SET cache:product:101 '{"name":"Keyboard","price":79.99}' EX 600
```

The cached record expires after ten minutes.

After expiration, the application can retrieve the latest record from the database and cache it again.

# 🗁 Expiration Best Practices

* Assign TTLs to temporary data whenever appropriate.
* Use `SET ... EX` or `SET ... PX` when creating temporary string keys.
* Choose expiration durations based on application requirements.
* Use `KEEPTTL` when replacing a string value without resetting its lifetime.
* Avoid accidentally removing TTLs with ordinary `SET` operations.
* Use atomic scripts or transactions when initialization and expiration must happen together.
* Avoid relying on expiration for precise scheduling.
* Monitor memory usage and expiration behavior.
* Understand the difference between expiration and eviction.
* Use shorter TTLs for highly sensitive temporary data when appropriate.
* Remember that TTL is associated with the key, not automatically with every individual field in a data structure.

# 🗁 Hands-on Practice

### 🖆 Exercise: Session Expiration

Create a session:

```redis
SET session:user:1001 "authenticated" EX 120
```

Tasks:

* Retrieve the session.
* Check its remaining lifetime.
* Update the session value.
* Observe what happens to its TTL.
* Recreate the session using `KEEPTTL`.
* Extend the expiration.
* Delete the session manually.

### 🖆 Exercise: Temporary Cache

Create several temporary cache entries:

```redis
SET cache:product:101 "Keyboard" EX 300
SET cache:product:102 "Mouse" EX 600
SET cache:product:103 "Monitor" EX 900
```

Tasks:

* Retrieve each cache entry.
* Compare their expiration durations.
* Update one value without preserving its TTL.
* Update another value while preserving its TTL.
* Delete one cache entry manually.
* Observe the behavior of expired keys.

# 🗁 Knowledge Check

* What does TTL mean?
* What is the difference between relative and absolute expiration?
* What is the difference between `EX` and `PX`?
* What is the purpose of `KEEPTTL`?
* What happens to a key when its expiration deadline is reached?
* What is passive expiration?
* What is active expiration?
* Why does Redis use both expiration mechanisms?
* Does ordinary `EXPIRE` apply to an entire Hash or an individual field?
* What is the difference between expiration and eviction?
* Why should Redis expiration not be treated as a precise scheduling mechanism?

# 🗁 Key Takeaways

* Redis expiration automatically makes keys unavailable after a specified lifetime.
* TTL means Time To Live.
* `EX` and `PX` define expiration in seconds and milliseconds.
* `EXAT` and `PXAT` define absolute expiration timestamps.
* `KEEPTTL` preserves an existing expiration when replacing a string value.
* Redis uses passive and active expiration mechanisms.
* Expiration helps manage temporary application data and cache lifetimes.
* Expiration and memory eviction are separate Redis mechanisms.
* Ordinary key-level expiration applies to the entire data structure stored under a key.

# 🗁 Further Reading

* [Redis Key Expiration](https://redis.io/docs/latest/develop/using-commands/keyspace/)
* [Redis EXPIRE Command](https://redis.io/docs/latest/commands/expire/)
* [Redis SET Command](https://redis.io/docs/latest/commands/set/)
* [Redis TTL Command](https://redis.io/docs/latest/commands/ttl/)
* [Redis Memory Optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
