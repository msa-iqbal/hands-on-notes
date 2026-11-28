# Redis String Commands

Redis Strings are the most basic and versatile Redis data type. They store binary-safe sequences of bytes and can represent text, numbers, serialized JSON, tokens, counters, and even binary data.

Redis String commands provide operations for creating, retrieving, updating, incrementing, appending, and manipulating values.

This document covers the most important Redis String commands and their practical applications.

# 🗁 Understanding Redis Strings

A Redis String stores one value under a key.

Example:

```redis
SET user:name "Muhammad"
GET user:name
```

Result:

```text
"Muhammad"
```

Redis Strings can store:

* Text values.
* Numeric values.
* JSON documents.
* Serialized application objects.
* Authentication tokens.
* Binary data.
* Bitmaps.

A Redis String can contain up to 512 MB of data.

Although Strings can represent complex objects, Redis does not automatically understand JSON structure. It treats the stored JSON as a String unless you use additional functionality such as RedisJSON.

# 🗁 SET

`SET` creates or updates a String value.

Syntax:

```redis
SET key value [NX | XX] [GET] [EX seconds | PX milliseconds | EXAT timestamp | PXAT timestamp | KEEPTTL]
```

Example:

```redis
SET user:1001 "Muhammad"
```

Retrieve the value:

```redis
GET user:1001
```

Update the value:

```redis
SET user:1001 "Muhammad Iqbal"
```

`SET` replaces the previous value.

### 🖆 NX

Set the value only if the key does not already exist.

```redis
SET user:1002 "Ali" NX
```

This is useful when creating a value without overwriting an existing one.

### 🖆 XX

Set the value only if the key already exists.

```redis
SET user:1001 "Iqbal" XX
```

### 🖆 EX

Set an expiration in seconds.

```redis
SET session:abc123 "active" EX 1800
```

### 🖆 PX

Set an expiration in milliseconds.

```redis
SET temporary:token "abc123" PX 5000
```

### 🖆 EXAT

Set an absolute expiration timestamp in Unix seconds.

```redis
SET promotion:active "true" EXAT 1795555200
```

### 🖆 PXAT

Set an absolute expiration timestamp in Unix milliseconds.

```redis
SET promotion:active "true" PXAT 1795555200000
```

### 🖆 KEEPTTL

Preserve the existing key expiration when replacing its value.

```redis
SET session:abc123 "refreshed" KEEPTTL
```

Without `KEEPTTL`, an ordinary `SET` removes the existing expiration unless a new expiration is supplied.

### 🖆 GET

Return the previous value while setting the new value.

```redis
SET user:1001 "Updated Name" GET
```

This is useful when an application needs to retrieve the previous String value during an update.

# 🗁 GET

`GET` retrieves the value associated with a String key.

Syntax:

```redis
GET key
```

Example:

```redis
SET app:name "Hands-on-Notes"

GET app:name
```

Result:

```text
"Hands-on-Notes"
```

If the key does not exist, Redis returns a null result.

If the key contains a different data type, Redis returns a WRONGTYPE error.

# 🗁 MSET

`MSET` stores multiple key-value pairs in a single command.

Syntax:

```redis
MSET key value [key value ...]
```

Example:

```redis
MSET user:1001 "Muhammad" user:1002 "Ali" user:1003 "Ahmed"
```

Retrieve the values:

```redis
MGET user:1001 user:1002 user:1003
```

`MSET` is atomic: all specified assignments are performed as one command.

If a key already exists, its previous value is overwritten.

# 🗁 MGET

`MGET` retrieves multiple String values in one command.

Syntax:

```redis
MGET key [key ...]
```

Example:

```redis
MGET user:1001 user:1002 user:1003
```

Possible result:

```text
1) "Muhammad"
2) "Ali"
3) "Ahmed"
```

If a key does not exist or contains a non-String value, the corresponding result is null.

This is useful when retrieving multiple cached values while reducing network round trips.

# 🗁 MSETNX

`MSETNX` sets multiple key-value pairs only if none of the specified keys already exist.

Syntax:

```redis
MSETNX key value [key value ...]
```

Example:

```redis
MSETNX user:2001 "Hasan" user:2002 "Karim"
```

Return values:

* `1`: All assignments succeeded.
* `0`: At least one key already existed, so no assignments were performed.

Unlike executing multiple individual `SET NX` commands, `MSETNX` performs the entire conditional operation atomically.

# 🗁 SETNX

`SETNX` sets a value only if the key does not exist.

Syntax:

```redis
SETNX key value
```

Example:

```redis
SETNX lock:payment:1001 "processing"
```

Return values:

* `1`: The key was created.
* `0`: The key already existed.

`SETNX` is a legacy command. Modern Redis applications commonly use:

```redis
SET lock:payment:1001 "processing" NX EX 30
```

This combines conditional creation with expiration in one command.

# 🗁 GETSET

`GETSET` replaces a String value and returns its previous value.

Syntax:

```redis
GETSET key value
```

Example:

```redis
SET user:1001 "Muhammad"

GETSET user:1001 "Iqbal"
```

Result:

```text
"Muhammad"
```

The current value is now `"Iqbal"`.

`GETSET` is deprecated in modern Redis versions in favor of `SET` with the `GET` option.

```redis
SET user:1001 "Muhammad" GET
```

# 🗁 GETDEL

`GETDEL` retrieves a String value and deletes its key in one atomic command.

Syntax:

```redis
GETDEL key
```

Example:

```redis
SET token:temporary "abc123"

GETDEL token:temporary
```

Result:

```text
"abc123"
```

After execution, the key no longer exists.

This is useful for one-time tokens or temporary values that should be consumed exactly once.

# 🗁 GETEX

`GETEX` retrieves a String value and optionally modifies its expiration.

Syntax:

```redis
GETEX key [EX seconds | PX milliseconds | EXAT timestamp | PXAT timestamp | PERSIST]
```

Example:

```redis
SET session:abc123 "user:1001" EX 300
```

Retrieve the value and refresh its expiration:

```redis
GETEX session:abc123 EX 600
```

Retrieve the value and remove its expiration:

```redis
GETEX session:abc123 PERSIST
```

This is useful when retrieving a value and changing its lifetime must happen atomically.

# 🗁 APPEND

`APPEND` adds text or bytes to the end of an existing String.

Syntax:

```redis
APPEND key value
```

Example:

```redis
SET message "Hello"

APPEND message " Redis"
```

Retrieve the result:

```redis
GET message
```

Result:

```text
"Hello Redis"
```

If the key does not exist, Redis creates it with the supplied value.

`APPEND` returns the new String length in bytes.

# 🗁 STRLEN

`STRLEN` returns the length of a String in bytes.

Syntax:

```redis
STRLEN key
```

Example:

```redis
SET username "Muhammad"

STRLEN username
```

Result:

```text
8
```

Important: `STRLEN` measures bytes, not necessarily Unicode characters.

For example, a multibyte UTF-8 character can occupy more than one byte.

If the key does not exist, Redis returns `0`.

# 🗁 INCR

`INCR` increments a String containing an integer by one.

Syntax:

```redis
INCR key
```

Example:

```redis
SET page:views 100

INCR page:views
```

Result:

```text
101
```

If the key does not exist, Redis initializes it to `0` before incrementing.

The final value becomes `1`.

`INCR` is atomic.

# 🗁 INCRBY

`INCRBY` increments an integer value by a specified amount.

Syntax:

```redis
INCRBY key increment
```

Example:

```redis
SET page:views 100

INCRBY page:views 50
```

Result:

```text
150
```

Negative increments can be used to decrement the value:

```redis
INCRBY page:views -10
```

Result:

```text
140
```

The stored value must be a valid signed 64-bit integer.

# 🗁 INCRBYFLOAT

`INCRBYFLOAT` increments a numeric String using a floating-point amount.

Syntax:

```redis
INCRBYFLOAT key increment
```

Example:

```redis
SET product:price 99.99

INCRBYFLOAT product:price 10.50
```

Result:

```text
110.49
```

Another example:

```redis
INCRBYFLOAT product:price -5.25
```

The resulting value is:

```text
105.24
```

Use integer minor units for financial calculations that require exact decimal arithmetic, rather than relying on floating-point representation.

# 🗁 DECR

`DECR` decrements an integer value by one.

Syntax:

```redis
DECR key
```

Example:

```redis
SET product:stock 50

DECR product:stock
```

Result:

```text
49
```

If the key does not exist, Redis initializes it to zero before decrementing.

# 🗁 DECRBY

`DECRBY` decrements an integer value by a specified amount.

Syntax:

```redis
DECRBY key decrement
```

Example:

```redis
SET product:stock 100

DECRBY product:stock 10
```

Result:

```text
90
```

This command is useful for inventory counters, quota tracking, and other decrementing operations.

# 🗁 INCRBY and DECRBY vs HINCRBY

Both Redis Strings and Hashes support atomic numeric increments.

| Command | Data structure | Purpose |
| --- | --- | --- |
| `INCR` | String | Increment by one |
| `INCRBY` | String | Increment by an integer |
| `INCRBYFLOAT` | String | Increment by a floating-point amount |
| `DECR` | String | Decrement by one |
| `DECRBY` | String | Decrement by an integer |
| `HINCRBY` | Hash | Increment an integer field |
| `HINCRBYFLOAT` | Hash | Increment a floating-point field |

Use String counters for standalone numeric values and Hash counters when the numeric value belongs to a structured record.

# 🗁 SETRANGE

`SETRANGE` overwrites part of a String starting at a specified byte offset.

Syntax:

```redis
SETRANGE key offset value
```

Example:

```redis
SET greeting "Hello World"

SETRANGE greeting 6 "Redis"
```

Retrieve the result:

```redis
GET greeting
```

Result:

```text
"Hello Redis"
```

The offset is zero-based and measured in bytes.

If the specified offset is beyond the current String length, Redis fills the gap with zero bytes.

If the key does not exist, Redis treats it as an empty String.

# 🗁 GETRANGE

`GETRANGE` retrieves a substring using inclusive byte offsets.

Syntax:

```redis
GETRANGE key start end
```

Example:

```redis
SET message "Hello Redis"

GETRANGE message 0 4
```

Result:

```text
"Hello"
```

Retrieve another section:

```redis
GETRANGE message 6 10
```

Result:

```text
"Redis"
```

Negative indexes count backward from the end of the String.

For example:

```redis
GETRANGE message -5 -1
```

Result:

```text
"Redis"
```

The command operates on bytes, so ranges can split multibyte UTF-8 characters.

# 🗁 GETRANGE vs SUBSTR

`SUBSTR` is an older alias for `GETRANGE` and is deprecated.

Prefer:

```redis
GETRANGE message 0 4
```

Instead of:

```redis
SUBSTR message 0 4
```

# 🗁 GETBIT and SETBIT

Although Bitmaps are covered in their own data type document, `GETBIT` and `SETBIT` are fundamentally operations on Redis Strings.

`SETBIT` updates one bit:

```redis
SETBIT user:1001:active 0 1
```

`GETBIT` retrieves it:

```redis
GETBIT user:1001:active 0
```

These commands are useful for compact Boolean flags and activity tracking.

# 🗁 BITCOUNT and BITOP

Redis String commands also include bit-level operations.

Count the number of set bits:

```redis
BITCOUNT user:1001:active
```

Perform a bitwise operation:

```redis
BITOP OR users:combined users:active users:premium
```

For detailed Bitmap concepts and practical applications, refer to:

`06-DATABASE/05-REDIS/02-DATA-TYPES/06-bitmaps.md`

# 🗁 String Command Summary

| Command | Purpose |
| --- | --- |
| `SET` | Create or update a String |
| `GET` | Retrieve a String |
| `MSET` | Set multiple key-value pairs |
| `MGET` | Retrieve multiple values |
| `MSETNX` | Set multiple keys only if none exist |
| `SETNX` | Set a value only if the key does not exist |
| `GETSET` | Replace a value and return the old value |
| `GETDEL` | Retrieve and delete a value |
| `GETEX` | Retrieve a value and modify expiration |
| `APPEND` | Append data to a String |
| `STRLEN` | Return String length in bytes |
| `INCR` | Increment by one |
| `INCRBY` | Increment by an integer |
| `INCRBYFLOAT` | Increment by a floating-point amount |
| `DECR` | Decrement by one |
| `DECRBY` | Decrement by an integer |
| `SETRANGE` | Overwrite part of a String |
| `GETRANGE` | Retrieve a substring |
| `GETBIT` | Read a bit |
| `SETBIT` | Update a bit |
| `BITCOUNT` | Count set bits |
| `BITOP` | Perform bitwise operations |

# 🗁 Practical Example: Page View Counter

Redis Strings are frequently used for application counters.

Initialize a counter:

```redis
SET page:home:views 0
```

Record a page view:

```redis
INCR page:home:views
```

Record multiple views:

```redis
INCRBY page:home:views 5
```

Retrieve the current count:

```redis
GET page:home:views
```

Reset the counter:

```redis
SET page:home:views 0
```

Because `INCR` and `INCRBY` are atomic, concurrent requests can increment the same counter safely without a client-side read-modify-write sequence.

# 🗁 Practical Example: Rate Limiting

A simple fixed-window rate limiter can use a String counter with expiration.

The following Lua script increments a counter and sets its expiration only when the counter is first created:

```lua
local count = redis.call("INCR", KEYS[1])

if count == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end

return count
```

Execute it:

```redis
EVAL "local count = redis.call('INCR', KEYS[1]); if count == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end; return count" 1 rate-limit:user:1001 60
```

The application can allow requests while the returned count remains within its configured limit.

For example, a limit of 100 requests per 60-second window:

```text
Request 1   → Allowed
Request 2   → Allowed
...
Request 100 → Allowed
Request 101 → Rejected
```

The Lua script ensures that incrementing the counter and setting its initial expiration happen atomically relative to other Redis commands.

This is a fixed-window strategy. More advanced rate limiters may use sliding windows, token buckets, or leaky buckets.

# 🗁 Practical Example: One-Time Token

A one-time token should be retrieved and removed atomically.

Create the token:

```redis
SET password-reset:token:abc123 "user:1001" EX 600
```

Consume it:

```redis
GETDEL password-reset:token:abc123
```

If the token exists, Redis returns its value and deletes the key.

If the token does not exist, Redis returns null.

This prevents two concurrent requests from successfully consuming the same token through separate `GET` and `DEL` commands.

# 🗁 Practical Example: Node.js Integration

Install the official Redis client:

```bash
npm install redis
```

Create a connection:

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

Create and retrieve a String:

```javascript
await redis.set("app:name", "Hands-on-Notes");

const appName = await redis.get("app:name");

console.log(appName);
```

Set multiple values:

```javascript
await redis.mSet({
  "user:1001": "Muhammad",
  "user:1002": "Ali",
  "user:1003": "Ahmed",
});
```

Retrieve multiple values:

```javascript
const users = await redis.mGet([
  "user:1001",
  "user:1002",
  "user:1003",
]);

console.log(users);
```

Increment a counter:

```javascript
const views = await redis.incr("page:home:views");

console.log(views);
```

Increment by a specific amount:

```javascript
const total = await redis.incrBy("page:home:views", 5);

console.log(total);
```

Append a String:

```javascript
await redis.append("app:description", " Redis integration");
```

Set a value with expiration:

```javascript
await redis.set("session:abc123", "active", {
  EX: 1800,
});
```

Retrieve and delete a one-time token:

```javascript
const token = await redis.getDel(
  "password-reset:token:abc123"
);

console.log(token);
```

Close the connection:

```javascript
await redis.close();
```

# 🗁 Performance and Best Practices

* Use `MSET` and `MGET` when working with multiple independent String keys.
* Use `INCR` and `INCRBY` for atomic counters.
* Use `GETDEL` for atomic one-time value consumption.
* Use `GETEX` when retrieving a value and changing its expiration in one operation.
* Use `SET` with `NX` and an expiration when implementing simple distributed lock acquisition.
* Use `KEEPTTL` when replacing a value without removing its existing expiration.
* Use `APPEND` when building or extending String values.
* Use `GETRANGE` and `SETRANGE` for byte-oriented partial operations.
* Use integer minor units for exact monetary calculations.
* Avoid storing unnecessarily large serialized objects when applications frequently need individual fields.
* Remember that String length and range offsets are measured in bytes.

# 🗁 Common Mistakes

**Overwriting a key unintentionally**

`SET` replaces the existing value. Use `NX` or `XX` when conditional writes are required.

**Accidentally removing expiration**

Replacing a key with ordinary `SET` removes its existing TTL. Use `KEEPTTL` when preserving it is necessary.

**Using client-side read-modify-write counters**

Retrieving a counter, incrementing it in application code, and writing it back can lose updates under concurrency. Use `INCR` or `INCRBY`.

**Assuming MGET works with every data type**

`MGET` returns values for String keys. Missing keys and keys of other types produce null results.

**Confusing bytes with characters**

`STRLEN`, `GETRANGE`, and `SETRANGE` work with bytes, not Unicode character positions.

**Using floating-point values for exact financial calculations**

Floating-point representation can introduce precision issues. Store monetary amounts as integer minor units when exactness matters.

**Treating Redis Strings as automatically structured JSON**

Redis stores JSON submitted through `SET` as a String. It does not automatically provide JSON field queries or updates.

# 🗁 Hands-on Exercises

**Basic String operations**

* Create a key named `app:name`.
* Store `Hands-on-Notes`.
* Retrieve its value.
* Replace its value.
* Append additional text.
* Check its length.
* Retrieve a substring using `GETRANGE`.

**Multiple key operations**

* Create three user keys.
* Set them together using `MSET`.
* Retrieve them together using `MGET`.
* Try `MSETNX` with one existing key.
* Observe whether any assignments occur.

**Numeric operations**

* Initialize a page-view counter.
* Increment it using `INCR`.
* Increase it by 10 using `INCRBY`.
* Decrement it using `DECR`.
* Decrease it by 5 using `DECRBY`.
* Create a floating-point value and modify it using `INCRBYFLOAT`.

**Expiration operations**

* Create a temporary session.
* Set an expiration in seconds.
* Retrieve its value using `GETEX` while changing its expiration.
* Replace its value using `KEEPTTL`.
* Retrieve and delete a temporary token using `GETDEL`.

**Application development**

Build a simple Redis-backed counter service using Node.js.

Requirements:

* Increment page views.
* Retrieve current counts.
* Support multiple page counters.
* Set expiration for temporary counters.
* Retrieve multiple counters in one operation.
* Handle missing keys.
* Implement a fixed-window rate limiter using Lua scripting.

# 🗁 Knowledge Check

* What is a Redis String?
* What is the maximum size of a Redis String?
* What is the difference between `SET` and `SETNX`?
* What do `NX` and `XX` mean?
* What is the purpose of `KEEPTTL`?
* How do `MSET` and `MSETNX` differ?
* What does `GETDEL` do?
* When should you use `GETEX`?
* What is the difference between `INCR` and `INCRBY`?
* Why are Redis increment commands atomic?
* What is the difference between `STRLEN` and a programming language's string character count?
* Why might `GETRANGE` split a Unicode character?
* How can Redis Strings implement a simple rate limiter?

# 🗁 Key Takeaways

* Redis Strings store binary-safe values under individual keys.
* `SET` and `GET` are the fundamental String operations.
* `MSET` and `MGET` support multiple keys in one command.
* Conditional writes are available through `NX` and `XX`.
* Expiration can be configured directly through `SET`.
* `GETDEL` and `GETEX` support atomic retrieval and lifecycle operations.
* `INCR`, `INCRBY`, and `DECRBY` provide atomic numeric updates.
* `APPEND`, `STRLEN`, `GETRANGE`, and `SETRANGE` support String manipulation.
* Bitmaps use Redis Strings internally.
* Strings are widely used for caching, counters, sessions, tokens, and rate limiting.

# 🗁 Further Reading

* [Redis Strings](https://redis.io/docs/latest/develop/data-types/strings/)
* [Redis SET](https://redis.io/docs/latest/commands/set/)
* [Redis GET](https://redis.io/docs/latest/commands/get/)
* [Redis MSET](https://redis.io/docs/latest/commands/mset/)
* [Redis MGET](https://redis.io/docs/latest/commands/mget/)
* [Redis INCR](https://redis.io/docs/latest/commands/incr/)
* [Redis GETDEL](https://redis.io/docs/latest/commands/getdel/)
* [Redis GETEX](https://redis.io/docs/latest/commands/getex/)
* [Redis APPEND](https://redis.io/docs/latest/commands/append/)
* [Redis STRLEN](https://redis.io/docs/latest/commands/strlen/)
* [Redis SETRANGE](https://redis.io/docs/latest/commands/setrange/)
* [Redis GETRANGE](https://redis.io/docs/latest/commands/getrange/)
