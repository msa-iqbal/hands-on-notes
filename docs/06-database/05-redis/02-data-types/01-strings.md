# Redis Strings

Redis Strings are the most basic and versatile Redis data type.

A Redis string stores a sequence of bytes and can represent text, numbers, serialized JSON, binary data, tokens, counters, and other values.

Strings are commonly used for caching, session storage, counters, application configuration, rate limiting, and temporary data.

This document covers string fundamentals, string commands, numeric operations, atomic counters, expiration, bitwise operations, JSON storage patterns, and practical application examples.

# 🗁 What Are Redis Strings?

A Redis String is a binary-safe sequence of bytes associated with a key.

Unlike a traditional programming-language string, Redis does not require the stored value to contain text.

It can store:

* Text.
* Numbers.
* JSON documents.
* Serialized objects.
* Binary data.
* Tokens.
* Encoded application data.

Example:

```redis
SET user:1001:name "Alice"
```

Here:

* `SET` is the command.
* `user:1001:name` is the key.
* `Alice` is the string value.

Retrieve the value:

```redis
GET user:1001:name
```

Output:

```text
"Alice"
```

# 🗁 Redis String Characteristics

Important characteristics of Redis Strings:

| Characteristic | Description |
| --- | --- |
| Data type | Binary-safe string |
| Maximum value size | 512 MB |
| Encoding | Internal representation optimized by Redis |
| Mutability | Supports replacement and modification operations |
| Atomicity | Individual commands execute atomically |
| Expiration | Keys can have TTL |
| Numeric operations | Supports integer and floating-point operations |
| Binary support | Can store arbitrary byte sequences |

Redis uses an internal representation called Simple Dynamic Strings (SDS) for string values.

SDS provides efficient string management and supports binary-safe data.

# 🗁 SET Command

`SET` stores a string value under a key.

Syntax:

```redis
SET key value
```

Example:

```redis
SET app:name "Shop API"
```

Output:

```text
OK
```

Retrieve the value:

```redis
GET app:name
```

Output:

```text
"Shop API"
```

If the key already exists, `SET` replaces its previous value and, unless otherwise specified, removes its existing expiration.

Example:

```redis
SET user:1001:name "Alice"

EXPIRE user:1001:name 300

SET user:1001:name "Bob"

TTL user:1001:name
```

The final command returns `-1` because the replacement `SET` removed the previous expiration.

# 🗁 GET Command

`GET` retrieves the string value associated with a key.

Syntax:

```redis
GET key
```

Example:

```redis
SET user:1001:name "Alice"

GET user:1001:name
```

Output:

```text
"Alice"
```

If the key does not exist:

```redis
GET user:9999:name
```

Output:

```text
(nil)
```

`GET` is designed for string values. Using it on a key containing another Redis data type results in a `WRONGTYPE` error.

# 🗁 MSET Command

`MSET` stores multiple key-value pairs in one command.

Syntax:

```redis
MSET key1 value1 key2 value2 ...
```

Example:

```redis
MSET \
  user:1001:name "Alice" \
  user:1001:email "alice@example.com" \
  user:1001:role "admin"
```

Retrieve an individual value:

```redis
GET user:1001:name
```

`MSET` is atomic: either all specified key-value assignments are performed or none are performed due to a command-level error.

This is useful when an application needs to update several related string keys together.

# 🗁 MGET Command

`MGET` retrieves multiple string values in one command.

Syntax:

```redis
MGET key1 key2 key3
```

Example:

```redis
MSET \
  product:1:name "Laptop" \
  product:2:name "Keyboard" \
  product:3:name "Mouse"

MGET \
  product:1:name \
  product:2:name \
  product:3:name
```

Output:

```text
1) "Laptop"
2) "Keyboard"
3) "Mouse"
```

If a requested key does not exist, its corresponding result is `nil`.

`MGET` is useful for retrieving multiple cached values while reducing network round trips.

# 🗁 SETNX Command

`SETNX` means Set if Not eXists.

It stores a value only when the key does not already exist.

Syntax:

```redis
SETNX key value
```

Example:

```redis
SETNX user:1001:name "Alice"
```

Output:

```text
(integer) 1
```

Run it again:

```redis
SETNX user:1001:name "Bob"
```

Output:

```text
(integer) 0
```

The existing value remains unchanged.

`SETNX` is equivalent to:

```redis
SET key value NX
```

The modern `SET` command supports additional options, making it more flexible for conditional writes.

# 🗁 Conditional SET Options

Redis `SET` supports options that control when a value is stored.

**NX**

Set the key only if it does not exist.

```redis
SET lock:order:1001 "worker-1" NX
```

**XX**

Set the key only if it already exists.

```redis
SET user:1001:status "active" XX
```

**EX**

Set expiration in seconds.

```redis
SET session:1001 "authenticated" EX 3600
```

**PX**

Set expiration in milliseconds.

```redis
SET session:1001 "authenticated" PX 60000
```

**EXAT**

Set expiration using an absolute Unix timestamp in seconds.

```redis
SET session:1001 "authenticated" EXAT 1800000000
```

**PXAT**

Set expiration using an absolute Unix timestamp in milliseconds.

```redis
SET session:1001 "authenticated" PXAT 1800000000000
```

**KEEPTTL**

Preserve an existing expiration when replacing the value.

```redis
SET session:1001 "refreshed-value" KEEPTTL
```

These options can be combined when supported by the command syntax.

Example:

```redis
SET lock:payment:1001 "worker-1" NX EX 30
```

This creates the lock only if it does not exist and assigns it a 30-second expiration.

For distributed locks, safe release and ownership verification are also necessary. Do not release a lock by blindly deleting its key.

# 🗁 APPEND Command

`APPEND` adds a string to the end of an existing string value.

Syntax:

```redis
APPEND key value
```

Example:

```redis
SET message "Hello"

APPEND message " Redis"

GET message
```

Output:

```text
"Hello Redis"
```

If the key does not exist, Redis creates it with the appended value.

`APPEND` returns the resulting string length in bytes.

# 🗁 STRLEN Command

`STRLEN` returns the length of a string value in bytes.

Syntax:

```redis
STRLEN key
```

Example:

```redis
SET greeting "Hello"

STRLEN greeting
```

Output:

```text
(integer) 5
```

Redis measures bytes, not necessarily the number of visible characters.

For example:

```redis
SET language "বাংলা"

STRLEN language
```

The returned length can be greater than the number of visible characters because UTF-8 characters can occupy multiple bytes.

# 🗁 GETRANGE Command

`GETRANGE` retrieves a substring using byte offsets.

Syntax:

```redis
GETRANGE key start end
```

Example:

```redis
SET greeting "Hello Redis"

GETRANGE greeting 0 4
```

Output:

```text
"Hello"
```

Retrieve the final five bytes:

```redis
GETRANGE greeting -5 -1
```

Output:

```text
"Redis"
```

Important details:

* Indexing starts at `0`.
* The end index is inclusive.
* Negative indexes count backward from the end.
* Out-of-range indexes are handled without producing an error.
* Offsets represent bytes, not Unicode character positions.

# 🗁 SETRANGE Command

`SETRANGE` overwrites part of a string beginning at a specified byte offset.

Syntax:

```redis
SETRANGE key offset value
```

Example:

```redis
SET greeting "Hello World"

SETRANGE greeting 6 "Redis"

GET greeting
```

Output:

```text
"Hello Redis"
```

If the key does not exist, Redis treats its initial value as an empty string.

If the offset is beyond the current string length, Redis fills the gap with null bytes.

Example:

```redis
SETRANGE example 5 "Redis"

STRLEN example
```

The resulting string contains five leading null bytes followed by `Redis`.

# 🗁 INCR Command

`INCR` increments an integer value by one.

Syntax:

```redis
INCR key
```

Example:

```redis
SET page:views 100

INCR page:views
```

Output:

```text
(integer) 101
```

If the key does not exist, Redis treats its value as `0`.

Example:

```redis
INCR page:views
```

If the current value is `101`, the result becomes `102`.

`INCR` performs the increment atomically.

This makes it useful for:

* Page view counters.
* API request counters.
* Download counters.
* User activity counters.
* Event counts.

# 🗁 INCRBY Command

`INCRBY` increments an integer value by a specified amount.

Syntax:

```redis
INCRBY key increment
```

Example:

```redis
SET account:1001:points 500

INCRBY account:1001:points 100
```

Output:

```text
(integer) 600
```

This is useful when counters need to increase by more than one.

# 🗁 DECR Command

`DECR` decrements an integer value by one.

Syntax:

```redis
DECR key
```

Example:

```redis
SET inventory:product:1001 50

DECR inventory:product:1001
```

Output:

```text
(integer) 49
```

If the key does not exist, Redis treats the value as zero before decrementing.

# 🗁 DECRBY Command

`DECRBY` decrements an integer value by a specified amount.

Syntax:

```redis
DECRBY key decrement
```

Example:

```redis
SET inventory:product:1001 50

DECRBY inventory:product:1001 5
```

Output:

```text
(integer) 45
```

This is useful for inventory counters and remaining-capacity tracking.

# 🗁 INCRBYFLOAT Command

`INCRBYFLOAT` increments a numeric string by a floating-point amount.

Syntax:

```redis
INCRBYFLOAT key increment
```

Example:

```redis
SET account:balance 100.50

INCRBYFLOAT account:balance 25.75
```

Output:

```text
"126.25"
```

Redis stores the result as a string representation of the resulting number.

Floating-point arithmetic can introduce precision issues.

For financial calculations requiring exact decimal arithmetic, use an appropriate decimal representation and application-level strategy rather than relying on binary floating-point behavior.

# 🗁 GETSET Command

`GETSET` atomically replaces a string value and returns the previous value.

Syntax:

```redis
GETSET key value
```

Example:

```redis
SET app:status "maintenance"

GETSET app:status "active"
```

Output:

```text
"maintenance"
```

Check the current value:

```redis
GET app:status
```

Output:

```text
"active"
```

`GETSET` is deprecated in modern Redis command documentation. Prefer `SET` with `GET` when its semantics fit your requirement.

Example:

```redis
SET app:status "active" GET
```

This returns the previous value while setting the new one.

# 🗁 GETDEL Command

`GETDEL` retrieves a value and deletes its key atomically.

Syntax:

```redis
GETDEL key
```

Example:

```redis
SET verification:1001 "123456"

GETDEL verification:1001
```

Output:

```text
"123456"
```

Verify deletion:

```redis
EXISTS verification:1001
```

Output:

```text
(integer) 0
```

This can be useful for one-time values, verification tokens, and consume-once workflows.

# 🗁 GETEX Command

`GETEX` retrieves a value and optionally modifies its expiration.

Example:

```redis
SET session:1001 "authenticated"

GETEX session:1001 EX 3600
```

This returns the value and assigns a one-hour expiration.

Remove the expiration:

```redis
GETEX session:1001 PERSIST
```

`GETEX` is useful for workflows where reading a value should also refresh or remove its expiration.

# 🗁 MSETNX Command

`MSETNX` stores multiple key-value pairs only if none of the specified keys already exist.

Syntax:

```redis
MSETNX key1 value1 key2 value2
```

Example:

```redis
MSETNX \
  user:1001:name "Alice" \
  user:1001:role "admin"
```

Output:

```text
(integer) 1
```

If any specified key already exists, none of the supplied values are written.

This makes `MSETNX` useful for creating a group of related keys without overwriting existing entries.

# 🗁 Redis String Bit Operations

Redis Strings support bit-level operations.

These operations treat string values as sequences of bits.

They are useful for compact boolean storage and activity tracking.

**SETBIT**

Sets or clears a bit at a specified offset.

Syntax:

```redis
SETBIT key offset value
```

Example:

```redis
SETBIT user:1001:activity 0 1

SETBIT user:1001:activity 1 0

SETBIT user:1001:activity 2 1
```

Here:

* Bit `0` is set to `1`.
* Bit `1` is set to `0`.
* Bit `2` is set to `1`.

**GETBIT**

Reads the bit at a specified offset.

```redis
GETBIT user:1001:activity 0
```

Output:

```text
(integer) 1
```

**BITCOUNT**

Counts the number of set bits.

```redis
BITCOUNT user:1001:activity
```

**BITOP**

Performs bitwise operations across strings.

Supported operations include:

* `AND`
* `OR`
* `XOR`
* `NOT`

Example:

```redis
SETBIT user:1001:activity 0 1
SETBIT user:1001:activity 1 1

SETBIT user:1002:activity 0 1
SETBIT user:1002:activity 1 0

BITOP AND active:both user:1001:activity user:1002:activity
```

Retrieve the resulting bits:

```redis
GETBIT active:both 0
GETBIT active:both 1
```

`BITOP` writes the result to a destination key.

**BITPOS**

Finds the position of the first bit matching `0` or `1`.

Example:

```redis
BITPOS user:1001:activity 1
```

This returns the offset of the first set bit, or `-1` if no matching bit exists within the searched range.

# 🗁 Redis String JSON Storage

Redis Strings can store serialized JSON documents.

Example:

```redis
SET user:1001 '{"name":"Alice","email":"alice@example.com","role":"admin"}'
```

Retrieve the JSON:

```redis
GET user:1001
```

Output:

```text
"{\"name\":\"Alice\",\"email\":\"alice@example.com\",\"role\":\"admin\"}"
```

Redis treats this value as a string.

It does not automatically understand the JSON fields or validate the document structure.

Applications commonly serialize and deserialize JSON through their programming-language libraries.

Example using Node.js:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

await redis.connect();

const user = {
  id: 1001,
  name: "Alice",
  email: "alice@example.com",
  role: "admin",
};

await redis.set(
  `user:${user.id}`,
  JSON.stringify(user)
);

const result = await redis.get(`user:${user.id}`);

const storedUser = result
  ? JSON.parse(result)
  : null;

console.log(storedUser);

await redis.close();
```

For applications requiring server-side JSON operations, Redis also provides RedisJSON through the Redis Stack ecosystem and supported Redis deployments.

# 🗁 Redis String Expiration

String keys can have expiration times.

Example:

```redis
SET verification:1001 "123456" EX 300
```

The key expires after five minutes.

Check the remaining lifetime:

```redis
TTL verification:1001
```

Set expiration after storing:

```redis
SET session:1001 "authenticated"

EXPIRE session:1001 3600
```

Expiration can also be specified in milliseconds:

```redis
SET cache:homepage "cached-content" PX 30000
```

A key's expiration applies to the key, not to an individual part of its string value.

# 🗁 Redis String Use Cases

Redis Strings are used in many application scenarios.

**Application caching**

Store frequently requested data:

```redis
SET cache:product:1001 '{"name":"Laptop","price":1200}' EX 300
```

**User sessions**

```redis
SET session:abc123 "user:1001" EX 3600
```

**API rate limiting counters**

```redis
INCR rate-limit:user:1001
EXPIRE rate-limit:user:1001 60
```

This is a simplified counter pattern. In production, incrementing and assigning expiration should be coordinated atomically to avoid races when creating the key.

**Page view counters**

```redis
INCR page:views:homepage
```

**Temporary verification codes**

```redis
SET verification:user:1001 "839201" EX 300
```

**Feature flags**

```redis
SET feature:checkout:enabled "true"
```

**Distributed coordination**

```redis
SET lock:invoice:1001 "worker-1" NX EX 30
```

For reliable distributed locking, use a unique ownership token and an atomic compare-and-delete release operation. A fixed lock value is not sufficient for safe lock ownership.

# 🗁 Redis String Performance Considerations

Redis Strings are efficient for simple key-value operations.

However, good key and value design is still important.

**Avoid unnecessarily large values**

Large values increase memory consumption and network transfer costs.

**Use MGET for multiple reads**

Prefer one multi-key request when appropriate:

```redis
MGET user:1 user:2 user:3
```

**Use atomic numeric commands**

Prefer:

```redis
INCR page:views
```

Instead of separate application-level reads and writes.

**Choose appropriate expiration times**

Temporary cache entries should have suitable TTL values.

**Use structured key names**

Examples:

```text
cache:product:1001
session:user:1001
counter:page:homepage
```

**Avoid unnecessary JSON rewrites**

If an application frequently modifies individual fields inside a JSON string, repeatedly retrieving, parsing, modifying, and rewriting the entire document may be inefficient.

Consider Redis Hashes or RedisJSON when partial field operations are important.

# 🗁 Practical Exercise

Use `redis-cli` to complete the following exercises.

**Create basic string values**

```redis
SET user:1001:name "Alice"
SET user:1001:email "alice@example.com"
SET user:1001:role "admin"
```

**Retrieve multiple values**

```redis
MGET user:1001:name user:1001:email user:1001:role
```

**Update an existing value**

```redis
SET user:1001:name "Bob"
```

**Append additional text**

```redis
SET message "Hello"
APPEND message " Redis"
GET message
```

**Inspect string length**

```redis
STRLEN message
```

**Work with numeric values**

```redis
SET product:1001:views 100

INCR product:1001:views

INCRBY product:1001:views 50

DECR product:1001:views

DECRBY product:1001:views 10

GET product:1001:views
```

**Work with expiration**

```redis
SET temporary:token "abc123" EX 120

TTL temporary:token
```

**Work with conditional writes**

```redis
SET lock:resource:1 "worker-1" NX EX 30
```

**Work with bitmaps**

```redis
SETBIT user:1001:activity 0 1
SETBIT user:1001:activity 1 1
SETBIT user:1001:activity 2 0

GETBIT user:1001:activity 0

BITCOUNT user:1001:activity
```

**Work with JSON**

```redis
SET product:1001 '{"name":"Laptop","price":1200,"stock":15}'

GET product:1001
```

# 🗁 Mini Project: Redis-Based Page View Counter

Build a simple page view counter using Redis Strings.

**Requirements**

* Store page view counts.
* Increment views when a page is accessed.
* Retrieve the current view count.
* Reset a counter.
* Track multiple pages independently.

**Redis implementation**

Initialize counters:

```redis
SET page:views:home 0
SET page:views:products 0
SET page:views:about 0
```

Increment page views:

```redis
INCR page:views:home
INCR page:views:products
```

Retrieve counts:

```redis
MGET page:views:home page:views:products page:views:about
```

Reset a counter:

```redis
SET page:views:home 0
```

**Node.js implementation**

Install the Redis client:

```bash
npm install redis
```

Create `page-views.js`:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();

async function incrementPageView(page) {
  return redis.incr(`page:views:${page}`);
}

async function getPageViews(page) {
  const value = await redis.get(`page:views:${page}`);

  return Number(value ?? 0);
}

async function resetPageViews(page) {
  await redis.set(`page:views:${page}`, 0);
}

await incrementPageView("home");
await incrementPageView("home");
await incrementPageView("products");

console.log("Home:", await getPageViews("home"));
console.log("Products:", await getPageViews("products"));

await resetPageViews("home");

console.log("Home after reset:", await getPageViews("home"));

await redis.close();
```

Run the application:

```bash
node page-views.js
```

Expected behavior:

```text
Home: 2
Products: 1
Home after reset: 0
```

# 🗁 Knowledge Check

* What is a Redis String?
* Why are Redis Strings described as binary-safe?
* What is the maximum Redis String value size?
* What does `SET` do?
* What is the difference between `MSET` and `MGET`?
* What does `SETNX` do?
* What is the difference between `NX` and `XX`?
* How does `KEEPTTL` affect an existing key?
* What does `APPEND` do?
* What is the difference between `GETRANGE` and `SETRANGE`?
* What does `STRLEN` measure?
* Why are Redis String lengths measured in bytes?
* What is the difference between `INCR` and `INCRBY`?
* Why is `INCR` useful for concurrent counters?
* What does `GETDEL` do?
* What is the purpose of `GETEX`?
* What are Redis bitmaps?
* How can Redis Strings store JSON?
* When should an application consider Redis Hashes instead of JSON strings?
* Why should distributed lock release verify ownership?

# 🗁 Key Takeaways

* Redis Strings store binary-safe sequences of bytes.
* Strings are suitable for text, numbers, JSON, tokens, and binary data.
* `SET`, `GET`, `MSET`, and `MGET` are fundamental string commands.
* Conditional writes can use `NX` and `XX`.
* `EX`, `PX`, `EXAT`, and `PXAT` support expiration.
* `INCR`, `DECR`, and related commands provide atomic numeric operations.
* `APPEND`, `GETRANGE`, and `SETRANGE` support string manipulation.
* Redis Strings support bit-level operations through bitmap commands.
* JSON can be stored as a string, but Redis does not automatically parse it.
* Strings are widely used for caching, counters, sessions, and temporary application data.

# 🗁 Further Reading

* [Redis Strings](https://redis.io/docs/latest/develop/data-types/strings/)
* [SET Command](https://redis.io/docs/latest/commands/set/)
* [GET Command](https://redis.io/docs/latest/commands/get/)
* [MSET Command](https://redis.io/docs/latest/commands/mset/)
* [MGET Command](https://redis.io/docs/latest/commands/mget/)
* [INCR Command](https://redis.io/docs/latest/commands/incr/)
* [INCRBY Command](https://redis.io/docs/latest/commands/incrby/)
* [GETEX Command](https://redis.io/docs/latest/commands/getex/)
* [GETDEL Command](https://redis.io/docs/latest/commands/getdel/)
* [Redis Bitmaps](https://redis.io/docs/latest/develop/data-types/bitmaps/)
