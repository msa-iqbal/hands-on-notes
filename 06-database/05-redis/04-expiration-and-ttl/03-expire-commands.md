# Redis Expiration Commands

Redis provides several commands for assigning, modifying, inspecting, and removing key expiration times.

These commands allow applications to control how long data remains available in Redis.

Expiration commands are particularly useful for:

* Managing user sessions.
* Automatically removing temporary authentication tokens.
* Implementing cache expiration.
* Managing rate-limiting counters.
* Creating temporary locks.
* Controlling temporary application data.

# 🗁 Expiration Command Overview

| Command | Purpose | Time Unit |
| --- | --- | --- |
| `EXPIRE` | Set relative expiration | Seconds |
| `PEXPIRE` | Set relative expiration | Milliseconds |
| `EXPIREAT` | Set absolute expiration | Unix seconds |
| `PEXPIREAT` | Set absolute expiration | Unix milliseconds |
| `TTL` | Inspect remaining lifetime | Seconds |
| `PTTL` | Inspect remaining lifetime | Milliseconds |
| `EXPIRETIME` | Inspect absolute expiration timestamp | Unix seconds |
| `PEXPIRETIME` | Inspect absolute expiration timestamp | Unix milliseconds |
| `PERSIST` | Remove expiration | None |

# 🗁 Setting Relative Expiration

Relative expiration defines how long a key should remain available from the time the command executes.

### 🖆 EXPIRE

Sets an expiration time in seconds.

**Syntax:**

```redis
EXPIRE key seconds [NX | XX | GT | LT]
```

Example:

```redis id="j8n0fw"
SET session:1001 "authenticated"

EXPIRE session:1001 3600
```

The key expires after 3,600 seconds (one hour).

Check the remaining lifetime:

```redis id="k2c6rq"
TTL session:1001
```

**Return values:**

* `1` — Expiration was successfully set.
* `0` — The expiration was not set, usually because the key does not exist or a condition was not satisfied.

### 🖆 PEXPIRE

Sets an expiration time in milliseconds.

**Syntax:**

```redis
PEXPIRE key milliseconds [NX | XX | GT | LT]
```

Example:

```redis id="y0m2tv"
SET otp:1001 "482913"

PEXPIRE otp:1001 300000
```

The key expires after 300,000 milliseconds (five minutes).

Inspect its remaining lifetime:

```redis id="b9j6xw"
PTTL otp:1001
```

Use `PEXPIRE` when an application requires finer-grained expiration intervals.

### 🖆 EXPIRE vs PEXPIRE

| Feature | EXPIRE | PEXPIRE |
| --- | --- | --- |
| Time unit | Seconds | Milliseconds |
| Example | `EXPIRE key 60` | `PEXPIRE key 60000` |
| Typical use | Sessions and cache entries | Short-lived tokens and temporary data |

Both commands establish a relative expiration deadline.

# 🗁 Setting Absolute Expiration

Absolute expiration defines a specific Unix timestamp at which a key should expire.

Unlike relative expiration, the deadline is based on a timestamp rather than a duration.

### 🖆 EXPIREAT

Sets an expiration time using Unix timestamp seconds.

**Syntax:**

```redis
EXPIREAT key unix-time-seconds [NX | XX | GT | LT]
```

Example:

```redis id="d9r6sq"
SET campaign:1001 "active"

EXPIREAT campaign:1001 1790000000
```

The key expires at the specified Unix timestamp.

Inspect its expiration timestamp:

```redis id="2yx2zz"
EXPIRETIME campaign:1001
```

### 🖆 PEXPIREAT

Sets an expiration time using Unix timestamp milliseconds.

**Syntax:**

```redis
PEXPIREAT key unix-time-milliseconds [NX | XX | GT | LT]
```

Example:

```redis id="3g0ubf"
SET campaign:1002 "active"

PEXPIREAT campaign:1002 1790000000000
```

The key expires at the specified Unix timestamp in milliseconds.

### 🖆 EXPIREAT vs PEXPIREAT

| Feature | EXPIREAT | PEXPIREAT |
| --- | --- | --- |
| Time unit | Unix seconds | Unix milliseconds |
| Input | 10-digit timestamp commonly | 13-digit timestamp commonly |
| Purpose | Absolute expiration | Absolute expiration with millisecond precision |

Both commands require an absolute timestamp, not a duration.

# 🗁 Conditional Expiration Options

Redis expiration commands support conditions that control when expiration can be assigned or changed.

These options are available with `EXPIRE`, `PEXPIRE`, `EXPIREAT`, and `PEXPIREAT`.

### 🖆 NX

Sets expiration only when the key does not already have an expiration.

```redis id="n7f8cw"
SET session:1001 "active"

EXPIRE session:1001 3600 NX
```

If the key already has a TTL, `NX` prevents the new expiration from being assigned.

### 🖆 XX

Sets expiration only when the key already has an expiration.

```redis id="p6j7qu"
EXPIRE session:1001 3600 XX
```

If the key is persistent, the command does not assign an expiration.

### 🖆 GT

Changes expiration only when the new expiration deadline is greater than the existing expiration deadline.

```redis id="n4k2rm"
EXPIRE session:1001 7200 GT
```

This is useful when extending a key's lifetime without accidentally shortening it.

### 🖆 LT

Changes expiration only when the new expiration deadline is less than the existing expiration deadline.

```redis id="x8v4pw"
EXPIRE session:1001 300 LT
```

This is useful when shortening a key's lifetime without accidentally extending it.

For conditional expiration comparisons, a persistent key is treated as having an infinite expiration deadline. Consequently, `GT` does not set an expiration on a persistent key, while `LT` can.

### 🖆 Conditional Options Summary

| Option | Behavior |
| --- | --- |
| `NX` | Only if the key has no expiration |
| `XX` | Only if the key already has an expiration |
| `GT` | Only if the new deadline is later |
| `LT` | Only if the new deadline is earlier |

These options are mutually exclusive; use only one condition per command.

# 🗁 Inspecting Absolute Expiration

Redis provides commands to retrieve the absolute expiration timestamp of a key.

### 🖆 EXPIRETIME

Returns the expiration timestamp in Unix seconds.

```redis id="b8v2qp"
SET session:1001 "active" EX 3600

EXPIRETIME session:1001
```

Possible result:

```text
(integer) 1790000000
```

Return values:

* Positive Unix timestamp — The key has an expiration.
* `-1` — The key exists without expiration.
* `-2` — The key does not exist or has expired.

### 🖆 PEXPIRETIME

Returns the expiration timestamp in Unix milliseconds.

```redis id="w7j4ds"
SET session:1001 "active" EX 3600

PEXPIRETIME session:1001
```

Possible result:

```text
(integer) 1790000000000
```

It uses the same special return values as `EXPIRETIME`.

### 🖆 TTL vs EXPIRETIME

These commands provide different perspectives on expiration.

| Command | Returns |
| --- | --- |
| `TTL` | Remaining lifetime in seconds |
| `PTTL` | Remaining lifetime in milliseconds |
| `EXPIRETIME` | Absolute expiration timestamp in seconds |
| `PEXPIRETIME` | Absolute expiration timestamp in milliseconds |

Use TTL commands to understand how much time remains.

Use expiration-time commands to identify the absolute deadline.

# 🗁 Removing Expiration

### 🖆 PERSIST

Removes the expiration from an existing key.

**Syntax:**

```redis
PERSIST key
```

Example:

```redis id="u2p8nk"
SET session:1001 "active" EX 3600
```

Inspect expiration:

```redis id="e3n6fv"
TTL session:1001
```

Remove expiration:

```redis id="m6r9yc"
PERSIST session:1001
```

Verify:

```redis id="v5h8wx"
TTL session:1001
```

Result:

```text id="j3k7qs"
(integer) -1
```

**Return values:**

* `1` — Expiration successfully removed.
* `0` — Key does not exist or has no expiration.

# 🗁 Removing Expiration by Overwriting a String

An ordinary `SET` command removes the existing TTL.

Example:

```redis id="g4v7nx"
SET cache:user:1001 "old-data" EX 600
```

Update the value:

```redis id="k2w5mz"
SET cache:user:1001 "new-data"
```

The key now has no expiration.

Check:

```redis id="r8p3yd"
TTL cache:user:1001
```

Result:

```text id="t5j9qb"
(integer) -1
```

To preserve the existing expiration:

```redis id="n6c2fx"
SET cache:user:1001 "updated-data" KEEPTTL
```

This behavior is important when implementing session updates and cache refresh operations.

# 🗁 Practical Expiration Patterns

### 🖆 Sliding Session Expiration

A sliding session extends its expiration whenever the user performs an eligible activity.

Create a session:

```redis id="b7m3vp"
SET session:abc123 "user:1001" EX 1800
```

After a valid user request:

```redis id="y4q8nw"
EXPIRE session:abc123 1800
```

The expiration deadline is reset to 30 minutes from the command execution time.

This allows active users to maintain their sessions while inactive sessions eventually expire.

### 🖆 Fixed Session Expiration

A fixed session has an expiration deadline that does not move when the user remains active.

Create a session:

```redis id="z5k2wm"
SET session:abc123 "user:1001" EX 3600
```

Subsequent reads do not extend the expiration.

This is useful when applications require a maximum session lifetime.

### 🖆 Temporary Resource Reservation

Reserve a resource temporarily:

```redis id="w9n3kf"
SET reservation:order:1001 "pending" EX 600 NX
```

The reservation expires after ten minutes.

`NX` prevents overwriting an existing reservation key.

For production reservation systems, resource ownership, atomic state transitions, and race conditions must also be handled.

### 🖆 Temporary Authentication Token

Create a verification token:

```redis id="q6m4vx"
SET auth:reset:1001 "token-value" EX 900
```

The token expires after fifteen minutes.

Inspect its remaining lifetime:

```redis id="p3r8yw"
TTL auth:reset:1001
```

Remove it after successful verification:

```redis id="v2k5nm"
DEL auth:reset:1001
```

# 🗁 Using Expiration Commands with Node.js

The official Redis Node.js client provides methods for Redis expiration operations.

Install the package:

```bash
npm install redis
```

Connect:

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

### 🖆 EXPIRE

```javascript
await redis.set("session:1001", "active");

const result = await redis.expire("session:1001", 3600);

console.log(result);
```

### 🖆 PEXPIRE

```javascript
const result = await redis.pExpire("otp:1001", 300000);

console.log(result);
```

### 🖆 EXPIREAT

```javascript
const expirationDate = new Date("2027-01-01T00:00:00Z");

const unixTimestamp = Math.floor(
  expirationDate.getTime() / 1000
);

await redis.expireAt("campaign:1001", unixTimestamp);
```

### 🖆 PEXPIREAT

```javascript
const expirationDate = new Date("2027-01-01T00:00:00Z");

await redis.pExpireAt(
  "campaign:1002",
  expirationDate.getTime()
);
```

### 🖆 TTL and PTTL

```javascript
const ttl = await redis.ttl("session:1001");

const pttl = await redis.pTTL("session:1001");

console.log({ ttl, pttl });
```

### 🖆 PERSIST

```javascript
const result = await redis.persist("session:1001");

console.log(result);
```

### 🖆 EXPIRETIME and PEXPIRETIME

```javascript
const expireTime = await redis.expireTime("session:1001");

const pExpireTime = await redis.pExpireTime("session:1001");

console.log({
  expireTime,
  pExpireTime,
});
```

### 🖆 Closing the Connection

```javascript
await redis.close();
```

# 🗁 Important Considerations

### 🖆 Relative vs Absolute Expiration

Relative expiration is appropriate when the requirement is expressed as a duration.

```redis
EXPIRE session:1001 3600
```

Absolute expiration is appropriate when the key must expire at a specific timestamp.

```redis
EXPIREAT campaign:1001 1790000000
```

### 🖆 Time Synchronization

Absolute expiration depends on Unix timestamps.

Applications and Redis servers should use synchronized system clocks to avoid unexpected expiration behavior.

### 🖆 Expiration and Atomicity

Individual expiration commands are atomic.

However, a sequence of separate commands is not automatically atomic.

For example:

```redis
SET rate:user:1001 1
EXPIRE rate:user:1001 60
```

If the application needs the counter initialization and expiration assignment to happen together, use a Redis transaction or Lua script.

For simple string keys, this can also be done in one command:

```redis
SET rate:user:1001 1 EX 60
```

### 🖆 Expiration Does Not Guarantee Immediate Memory Reclamation

An expired key is logically unavailable after its deadline.

Physical removal from memory is handled through Redis expiration mechanisms and may happen later.

### 🖆 Version Compatibility

Some expiration features were introduced in different Redis versions.

Check the documentation for your deployed version before using newer options or commands, particularly `EXPIRETIME` and `PEXPIRETIME`.

# 🗁 Hands-on Practice

### 🖆 Exercise: Expiration Management

Create a key:

```redis id="e4k8vn"
SET user:1001 "Alice"
```

Tasks:

* Set its expiration to one hour using `EXPIRE`.
* Inspect its TTL.
* Change its expiration using `PEXPIRE`.
* Set an absolute expiration using `EXPIREAT`.
* Inspect the absolute expiration timestamp.
* Use `PERSIST` to remove expiration.
* Verify that the key is persistent.

### 🖆 Exercise: Conditional Expiration

Create a temporary key:

```redis id="p9w2mx"
SET cache:product:101 "Keyboard" EX 600
```

Tasks:

* Try assigning a new expiration using `NX`.
* Try changing expiration using `XX`.
* Extend its expiration using `GT`.
* Shorten its expiration using `LT`.
* Inspect its remaining TTL after every operation.
* Remove its expiration using `PERSIST`.

### 🖆 Exercise: Session Expiration

Implement a session expiration strategy:

* Create a session with a 30-minute TTL.
* Read the session.
* Extend its lifetime after an eligible request.
* Preserve TTL when updating its value.
* Inspect the absolute expiration timestamp.
* Remove the session when the user logs out.

# 🗁 Knowledge Check

* What is the difference between `EXPIRE` and `PEXPIRE`?
* What is the difference between relative and absolute expiration?
* Which command sets expiration using a Unix timestamp?
* What does the `NX` expiration option do?
* What is the difference between `XX` and `NX`?
* When should `GT` and `LT` be used?
* What does `PERSIST` do?
* What is the difference between `TTL` and `EXPIRETIME`?
* How does an ordinary `SET` affect an existing TTL?
* How can an application preserve expiration when updating a string?
* Why should multi-command expiration workflows use atomic operations when necessary?

# 🗁 Key Takeaways

* `EXPIRE` and `PEXPIRE` assign relative expiration.
* `EXPIREAT` and `PEXPIREAT` assign absolute expiration.
* `NX`, `XX`, `GT`, and `LT` provide conditional expiration control.
* `TTL` and `PTTL` inspect remaining lifetime.
* `EXPIRETIME` and `PEXPIRETIME` inspect absolute expiration timestamps.
* `PERSIST` removes expiration from a key.
* `SET ... KEEPTTL` preserves an existing expiration when replacing a string.
* Redis expiration commands are essential for sessions, caches, temporary tokens, and resource reservations.

# 🗁 Further Reading

* [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/)
* [Redis PEXPIRE](https://redis.io/docs/latest/commands/pexpire/)
* [Redis EXPIREAT](https://redis.io/docs/latest/commands/expireat/)
* [Redis PEXPIREAT](https://redis.io/docs/latest/commands/pexpireat/)
* [Redis EXPIRETIME](https://redis.io/docs/latest/commands/expiretime/)
* [Redis PEXPIRETIME](https://redis.io/docs/latest/commands/pexpiretime/)
* [Redis PERSIST](https://redis.io/docs/latest/commands/persist/)
