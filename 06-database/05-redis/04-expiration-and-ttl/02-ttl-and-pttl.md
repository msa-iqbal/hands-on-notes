# Redis TTL and PTTL Commands

Redis provides `TTL` and `PTTL` commands to inspect how much time remains before a key expires.

Both commands return the remaining lifetime of a key, but they use different time units:

* `TTL` returns the remaining time in seconds.
* `PTTL` returns the remaining time in milliseconds.

These commands are useful for debugging expiration behavior, monitoring temporary data, managing sessions, and implementing cache strategies.

# 🗁 Understanding TTL

TTL stands for **Time To Live**.

It represents the remaining lifetime of a Redis key before it expires.

For example:

```redis
SET session:1001 "authenticated" EX 3600
```

This creates a session key that expires after 3,600 seconds.

Check its remaining lifetime:

```redis
TTL session:1001
```

Example result:

```text
(integer) 3598
```

The remaining lifetime is approximately 3,598 seconds.

The value decreases as time passes.

# 🗁 TTL Command

### 🖆 Syntax

```redis
TTL key
```

Returns the remaining expiration time in seconds.

### 🖆 Basic Example

Create a key with a 60-second expiration:

```redis
SET cache:product:101 "Keyboard" EX 60
```

Check its TTL:

```redis
TTL cache:product:101
```

Possible result:

```text
(integer) 59
```

Check again after some time:

```redis
TTL cache:product:101
```

Possible result:

```text
(integer) 42
```

The remaining lifetime decreases as the expiration deadline approaches.

### 🖆 TTL Return Values

`TTL` has three important return-value cases:

| Return Value | Meaning |
| --- | --- |
| Positive integer | Remaining lifetime in seconds |
| `-1` | Key exists but has no expiration |
| `-2` | Key does not exist or is expired |

Example:

```redis
SET permanent:data "Hello"
SET temporary:data "Hello" EX 60
```

Check both keys:

```redis
TTL permanent:data
TTL temporary:data
TTL missing:data
```

Possible results:

```text
(integer) -1
(integer) 59
(integer) -2
```

The distinction between `-1` and `-2` is important when debugging expiration problems.

# 🗁 PTTL Command

### 🖆 Syntax

```redis
PTTL key
```

Returns the remaining expiration time in milliseconds.

PTTL provides finer-grained expiration information than TTL.

### 🖆 Basic Example

Create a key with a five-second expiration:

```redis
SET otp:1001 "482913" PX 5000
```

Check its remaining lifetime:

```redis
PTTL otp:1001
```

Possible result:

```text
(integer) 4872
```

The key has approximately 4,872 milliseconds remaining.

### 🖆 PTTL Return Values

PTTL uses the same special return values as TTL.

| Return Value | Meaning |
| --- | --- |
| Positive integer | Remaining lifetime in milliseconds |
| `-1` | Key exists but has no expiration |
| `-2` | Key does not exist or is expired |

Example:

```redis
SET permanent:data "Hello"
SET temporary:data "Hello" PX 5000
```

Execute:

```redis
PTTL permanent:data
PTTL temporary:data
PTTL missing:data
```

Possible results:

```text
(integer) -1
(integer) 4872
(integer) -2
```

# 🗁 TTL vs PTTL

| Feature | TTL | PTTL |
| --- | --- | --- |
| Full name | Time To Live | Precise Time To Live |
| Unit | Seconds | Milliseconds |
| Precision | Whole-second representation | Millisecond representation |
| Return for persistent key | `-1` | `-1` |
| Return for missing key | `-2` | `-2` |
| Typical use | General expiration inspection | Finer-grained timing |

Both commands inspect the same expiration deadline.

The difference is their output unit and precision.

### 🖆 Example Comparison

Create a key with a 10-second expiration:

```redis
SET session:1001 "active" EX 10
```

Check using TTL:

```redis
TTL session:1001
```

Possible result:

```text
(integer) 9
```

Check using PTTL:

```redis
PTTL session:1001
```

Possible result:

```text
(integer) 9250
```

The values are not expected to match exactly because they use different units and are executed at slightly different times.

# 🗁 Understanding Persistent and Expiring Keys

Redis keys can be divided into two expiration categories.

### 🖆 Persistent Keys

A persistent key has no expiration time.

Example:

```redis
SET config:environment "production"
```

Check its TTL:

```redis
TTL config:environment
```

Result:

```text
(integer) -1
```

Redis keeps the key until it is explicitly deleted, expires through another operation, or is removed by an applicable eviction policy.

### 🖆 Expiring Keys

An expiring key has an expiration deadline.

Example:

```redis
SET otp:1001 "482913" EX 300
```

Check its TTL:

```redis
TTL otp:1001
```

Possible result:

```text
(integer) 299
```

The key becomes unavailable after its expiration deadline.

### 🖆 Missing or Expired Keys

If a key does not exist:

```redis
TTL missing:key
```

Result:

```text
(integer) -2
```

The same result is returned for an expired key.

This means `TTL` alone cannot distinguish a key that was never created from one that previously existed but has expired.

# 🗁 Removing and Preserving Expiration

### 🖆 PERSIST

Removes the expiration from a key, making it persistent.

Syntax:

```redis
PERSIST key
```

Example:

```redis
SET session:1001 "active" EX 3600
```

Check expiration:

```redis
TTL session:1001
```

Remove expiration:

```redis
PERSIST session:1001
```

Check again:

```redis
TTL session:1001
```

Result:

```text
(integer) -1
```

Return values:

* `1` — Expiration was successfully removed.
* `0` — Key does not exist or has no expiration.

### 🖆 KEEPTTL

Preserves an existing expiration when replacing a string value.

Example:

```redis
SET cache:user:1001 "old-data" EX 600
```

Update the value:

```redis
SET cache:user:1001 "new-data" KEEPTTL
```

The original expiration deadline remains unchanged.

Check:

```redis
TTL cache:user:1001
```

The remaining TTL continues decreasing from its original deadline.

Without `KEEPTTL`, an ordinary `SET` removes the existing expiration.

# 🗁 Practical Expiration Inspection

### 🖆 Session Monitoring

Create a session:

```redis
SET session:abc123 "user:1001" EX 1800
```

Check its remaining lifetime:

```redis
TTL session:abc123
```

Check with millisecond precision:

```redis
PTTL session:abc123
```

Extend the session lifetime:

```redis
EXPIRE session:abc123 1800
```

Check again:

```redis
TTL session:abc123
```

The expiration deadline is reset to approximately 30 minutes from the time `EXPIRE` executes.

### 🖆 Cache Monitoring

Create cache entries:

```redis
SET cache:product:101 "Keyboard" EX 300
SET cache:product:102 "Mouse" EX 600
SET cache:product:103 "Monitor"
```

Inspect their expiration:

```redis
TTL cache:product:101
TTL cache:product:102
TTL cache:product:103
```

Possible results:

```text
(integer) 299
(integer) 599
(integer) -1
```

This helps identify which cache entries are temporary and which are persistent.

### 🖆 OTP Expiration Inspection

Create a verification code:

```redis
SET otp:user:1001 "482913" EX 300
```

Check its remaining lifetime:

```redis
TTL otp:user:1001
```

Check the remaining milliseconds:

```redis
PTTL otp:user:1001
```

If the key expires, both commands return:

```text
(integer) -2
```

# 🗁 Using TTL and PTTL with Node.js

The official Redis Node.js client provides `ttl()` and `pTTL()` methods.

### 🖆 Connecting to Redis

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

### 🖆 Checking TTL

```javascript
await redis.set("session:1001", "active", {
  EX: 3600,
});

const ttl = await redis.ttl("session:1001");

console.log(`Remaining lifetime: ${ttl} seconds`);
```

### 🖆 Checking PTTL

```javascript
const pttl = await redis.pTTL("session:1001");

console.log(`Remaining lifetime: ${pttl} milliseconds`);
```

### 🖆 Handling Special Return Values

```javascript
async function inspectExpiration(key) {
  const ttl = await redis.ttl(key);

  if (ttl === -2) {
    return {
      exists: false,
      expires: false,
      message: "Key does not exist or has expired",
    };
  }

  if (ttl === -1) {
    return {
      exists: true,
      expires: false,
      message: "Key has no expiration",
    };
  }

  return {
    exists: true,
    expires: true,
    remainingSeconds: ttl,
  };
}

const result = await inspectExpiration("session:1001");

console.log(result);
```

This approach distinguishes missing keys, persistent keys, and keys with an active expiration.

Note that checking TTL and reading the key are separate operations. If the application requires an atomic decision based on both the value and its expiration state, use an appropriate Redis script or another atomic design.

### 🖆 Closing the Connection

```javascript
await redis.close();
```

# 🗁 Common Mistakes

### 🖆 Confusing -1 and -2

These values have different meanings:

* `-1` means the key exists without an expiration.
* `-2` means the key is missing or expired.

Treating them as equivalent can lead to incorrect session and cache logic.

### 🖆 Assuming TTL Is Always Exact

TTL returns a whole-second representation.

PTTL provides millisecond representation, but neither should be treated as a real-time scheduling guarantee.

### 🖆 Forgetting That TTL Changes Over Time

TTL is not a static property.

A key with a 60-second expiration may report 59, 45, or 10 seconds depending on when the command executes.

### 🖆 Accidentally Removing Expiration

This command removes an existing TTL:

```redis
SET session:1001 "updated-data"
```

Preserve the TTL when needed:

```redis
SET session:1001 "updated-data" KEEPTTL
```

### 🖆 Assuming TTL -2 Identifies Why a Key Is Missing

`TTL` cannot tell whether a key never existed, was manually deleted, or expired.

All these situations can produce `-2`.

# 🗁 Hands-on Practice

### 🖆 Exercise: TTL Inspection

Create three keys:

```redis
SET permanent:key "Permanent"
SET expiring:key "Temporary" EX 120
SET millisecond:key "Short-lived" PX 5000
```

Tasks:

* Run `TTL` against all three keys.
* Run `PTTL` against all three keys.
* Compare their results.
* Remove the expiration from `expiring:key` using `PERSIST`.
* Check its TTL again.
* Wait for `millisecond:key` to expire.
* Check its TTL and PTTL after expiration.
* Delete `permanent:key`.

### 🖆 Exercise: Session Management

Create a session:

```redis
SET session:user:1001 "authenticated" EX 600
```

Tasks:

* Inspect the session's TTL.
* Inspect its PTTL.
* Update the session while preserving its TTL.
* Remove its expiration.
* Verify that it is now persistent.
* Assign a new expiration.
* Delete the session.

# 🗁 Knowledge Check

* What is the difference between TTL and PTTL?
* What does `TTL key` return when the key has no expiration?
* What does `TTL key` return when the key does not exist?
* Why can TTL values change between consecutive commands?
* What is the purpose of `PERSIST`?
* How does `KEEPTTL` preserve expiration?
* Can TTL distinguish a deleted key from an expired key?
* Which command provides millisecond-level expiration information?
* Why should application logic handle `-1` and `-2` separately?

# 🗁 Key Takeaways

* `TTL` returns a key's remaining expiration time in seconds.
* `PTTL` returns the remaining expiration time in milliseconds.
* `-1` indicates an existing key without expiration.
* `-2` indicates a missing or expired key.
* `PERSIST` removes a key's expiration.
* `KEEPTTL` preserves an existing expiration when updating a string.
* TTL inspection is useful for debugging sessions, temporary tokens, and cache lifetimes.
* TTL and PTTL inspect expiration; they do not extend or create it.

# 🗁 Further Reading

* [Redis TTL Command](https://redis.io/docs/latest/commands/ttl/)
* [Redis PTTL Command](https://redis.io/docs/latest/commands/pttl/)
* [Redis PERSIST Command](https://redis.io/docs/latest/commands/persist/)
* [Redis EXPIRE Command](https://redis.io/docs/latest/commands/expire/)
* [Redis SET Command](https://redis.io/docs/latest/commands/set/)
