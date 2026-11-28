# Redis Key Commands

Redis organizes stored data using keys. Every Redis data structure, including Strings, Lists, Sets, Sorted Sets, Hashes, Bitmaps, HyperLogLogs, and Streams, is accessed through a key.

Understanding Redis key commands is essential for managing stored data, inspecting keys, controlling expiration, and maintaining an organized keyspace.

This document covers the most important commands for working with Redis keys.

# 🗁 Understanding Redis Keys

A Redis key identifies a stored value.

For example:

```redis
SET user:1001 "Muhammad"
SET product:1001 "Mechanical Keyboard"
SET session:abc123 "active"
```

In this example:

* `user:1001` is a key.
* `product:1001` is a key.
* `session:abc123` is a key.

Redis keys are binary-safe strings. They can contain spaces, special characters, and binary data, although applications generally benefit from using predictable naming conventions.

A common naming convention uses colons to separate logical namespaces:

```text
user:1001
user:1002
product:1001
order:5001
session:abc123
cache:products:featured
```

The colon is a convention, not a special Redis operator.

# 🗁 SET

`SET` stores a String value under a key.

Syntax:

```redis
SET key value [options]
```

Example:

```redis
SET user:1001 "Muhammad"
```

Retrieve the value:

```redis
GET user:1001
```

Result:

```text
"Muhammad"
```

If the key already exists, `SET` replaces its previous value.

```redis
SET user:1001 "Iqbal"
```

The new value is now `"Iqbal"`.

`SET` also supports options for conditional writes and expiration:

```redis
SET session:abc123 "active" EX 3600
```

This stores the value and sets a 3,600-second expiration.

Prevent overwriting an existing key:

```redis
SET user:1002 "Ali" NX
```

Only set the value if the key does not already exist.

Set a value only if the key already exists:

```redis
SET user:1001 "Muhammad" XX
```

`SET` is covered in greater detail in the Redis String Commands document.

# 🗁 GET

`GET` retrieves the String value associated with a key.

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

`GET` works with String values. Attempting to use it on a key containing another data type produces a WRONGTYPE error.

# 🗁 DEL

`DEL` removes one or more keys and their associated values.

Syntax:

```redis
DEL key [key ...]
```

Example:

```redis
SET user:1001 "Muhammad"
SET user:1002 "Ali"

DEL user:1001
```

Remove multiple keys:

```redis
DEL user:1001 user:1002
```

Return value:

* The number of keys successfully removed.

Example:

```redis
DEL user:1001 user:1002
```

If only one of the keys exists, Redis returns `1`.

Important: `DEL` is synchronous from the command's perspective and may involve work proportional to the amount of data being freed.

For potentially expensive key deletion, consider `UNLINK`.

# 🗁 UNLINK

`UNLINK` removes keys from the keyspace immediately while deferring most of the memory reclamation work to background threads.

Syntax:

```redis
UNLINK key [key ...]
```

Example:

```redis
UNLINK cache:large-object
```

Remove multiple keys:

```redis
UNLINK cache:user:1001 cache:user:1002 cache:user:1003
```

`UNLINK` is useful when deleting large values could otherwise introduce latency.

The command returns the number of keys removed from the keyspace.

Comparison:

| Command | Behavior |
| --- | --- |
| `DEL` | Removes keys and performs memory freeing synchronously |
| `UNLINK` | Removes keys from the keyspace and defers most memory freeing |

Both commands make the removed keys unavailable immediately after the command executes.

# 🗁 EXISTS

`EXISTS` checks whether one or more keys exist.

Syntax:

```redis
EXISTS key [key ...]
```

Example:

```redis
SET user:1001 "Muhammad"

EXISTS user:1001
```

Result:

```text
1
```

Check multiple keys:

```redis
EXISTS user:1001 user:1002 user:1003
```

The result is the number of supplied key arguments that exist.

For example, if `user:1001` and `user:1003` exist but `user:1002` does not, the result is:

```text
2
```

If the same key is supplied multiple times, each existing occurrence contributes to the count.

# 🗁 TYPE

`TYPE` returns the data type stored at a key.

Syntax:

```redis
TYPE key
```

Example:

```redis
SET user:name "Muhammad"

TYPE user:name
```

Result:

```text
string
```

Check a Hash:

```redis
HSET user:1001 name "Muhammad"

TYPE user:1001
```

Result:

```text
hash
```

Common Redis type names include:

| Redis data type | TYPE result |
| --- | --- |
| String | `string` |
| List | `list` |
| Set | `set` |
| Sorted Set | `zset` |
| Hash | `hash` |
| Stream | `stream` |

Bitmaps and HyperLogLogs use Redis Strings internally, so `TYPE` returns `string` for their keys.

# 🗁 RENAME

`RENAME` changes the name of an existing key.

Syntax:

```redis
RENAME key newkey
```

Example:

```redis
SET user:1001 "Muhammad"

RENAME user:1001 customer:1001
```

The key is now:

```text
customer:1001
```

The original key no longer exists.

If the destination key already exists, Redis overwrites it.

This behavior is important when renaming keys containing valuable data.

# 🗁 RENAMENX

`RENAMENX` renames a key only if the destination key does not already exist.

Syntax:

```redis
RENAMENX key newkey
```

Example:

```redis
SET user:1001 "Muhammad"

RENAMENX user:1001 customer:1001
```

Return values:

* `1`: The rename succeeded.
* `0`: The destination key already exists.

Unlike `RENAME`, `RENAMENX` does not overwrite an existing destination.

# 🗁 COPY

`COPY` copies a key and its value to another key.

Syntax:

```redis
COPY source destination [DB destination-db] [REPLACE]
```

Example:

```redis
SET user:1001 "Muhammad"

COPY user:1001 user:1002
```

The destination now contains a copy of the source value.

Retrieve both:

```redis
GET user:1001
GET user:1002
```

By default, Redis does not overwrite an existing destination.

Use `REPLACE` to overwrite it:

```redis
COPY user:1001 user:1002 REPLACE
```

You can also copy a key into another Redis logical database:

```redis
COPY user:1001 user:1002 DB 1
```

This command is useful when duplicating data without modifying the original key.

# 🗁 MOVE

`MOVE` transfers a key from the current logical database to another logical database on the same Redis server.

Syntax:

```redis
MOVE key db
```

Example:

```redis
SELECT 0

SET user:1001 "Muhammad"

MOVE user:1001 1
```

The key is removed from database `0` and becomes available in database `1`.

Select the destination database:

```redis
SELECT 1

GET user:1001
```

Result:

```text
"Muhammad"
```

Return values:

* `1`: The key was moved successfully.
* `0`: The key does not exist in the current database or the destination already contains the key.

`MOVE` is not a cross-server migration command. It operates between logical databases within the same Redis server.

# 🗁 EXPIRE

`EXPIRE` sets a key's expiration time in seconds.

Syntax:

```redis
EXPIRE key seconds [NX | XX | GT | LT]
```

Example:

```redis
SET session:abc123 "active"

EXPIRE session:abc123 3600
```

The key expires after 3,600 seconds.

Common expiration options:

| Option | Behavior |
| --- | --- |
| `NX` | Set expiration only if the key has no expiration |
| `XX` | Set expiration only if the key already has an expiration |
| `GT` | Set expiration only if the new expiration is greater than the existing expiration |
| `LT` | Set expiration only if the new expiration is less than the existing expiration |

Example:

```redis
EXPIRE session:abc123 7200 NX
```

Set an expiration only if the key does not already have one.

`EXPIRE` returns `1` when the expiration is set and `0` when it is not set, such as when the key does not exist or a condition is not satisfied.

# 🗁 EXPIREAT

`EXPIREAT` sets an absolute expiration time using a Unix timestamp in seconds.

Syntax:

```redis
EXPIREAT key unix-timestamp
```

Example:

```redis
SET promotion:active "true"

EXPIREAT promotion:active 1795555200
```

The key expires at the specified Unix timestamp.

Unlike `EXPIRE`, which uses a relative duration, `EXPIREAT` uses an absolute point in time.

This is useful when an application needs data to expire at a specific date and time.

# 🗁 PEXPIRE

`PEXPIRE` sets a key's expiration time in milliseconds.

Syntax:

```redis
PEXPIRE key milliseconds
```

Example:

```redis
SET temporary:token "abc123"

PEXPIRE temporary:token 5000
```

The key expires after approximately five seconds.

# 🗁 PEXPIREAT

`PEXPIREAT` sets an absolute expiration time using a Unix timestamp in milliseconds.

Syntax:

```redis
PEXPIREAT key unix-timestamp-milliseconds
```

Example:

```redis
PEXPIREAT session:abc123 1795555200000
```

This is useful when an application works with timestamps expressed in milliseconds.

# 🗁 TTL

`TTL` returns the remaining lifetime of a key in seconds.

Syntax:

```redis
TTL key
```

Example:

```redis
SET session:abc123 "active"

EXPIRE session:abc123 120

TTL session:abc123
```

Possible result:

```text
118
```

The value depends on the time elapsed between setting the expiration and checking it.

Special return values:

| Result | Meaning |
| --- | --- |
| Positive integer | Remaining lifetime in seconds |
| `-1` | Key exists but has no expiration |
| `-2` | Key does not exist |

# 🗁 PTTL

`PTTL` returns the remaining lifetime in milliseconds.

Syntax:

```redis
PTTL key
```

Example:

```redis
SET temporary:token "abc123"

PEXPIRE temporary:token 10000

PTTL temporary:token
```

Possible result:

```text
9987
```

Like `TTL`, it returns:

* `-1` when the key exists without an expiration.
* `-2` when the key does not exist.

# 🗁 PERSIST

`PERSIST` removes the expiration time from a key.

Syntax:

```redis
PERSIST key
```

Example:

```redis
SET session:abc123 "active"

EXPIRE session:abc123 300

PERSIST session:abc123
```

The key no longer has an expiration time.

Return values:

* `1`: An existing expiration was successfully removed.
* `0`: The key does not exist or has no expiration.

# 🗁 EXPIRETIME

`EXPIRETIME` returns the absolute expiration timestamp of a key in Unix seconds.

Syntax:

```redis
EXPIRETIME key
```

Example:

```redis
SET session:abc123 "active"

EXPIREAT session:abc123 1795555200

EXPIRETIME session:abc123
```

The command returns the absolute expiration timestamp.

Special return values:

* `-1`: Key exists without expiration.
* `-2`: Key does not exist.

# 🗁 PEXPIRETIME

`PEXPIRETIME` returns the absolute expiration timestamp in milliseconds.

Syntax:

```redis
PEXPIRETIME key
```

Example:

```redis
PEXPIRETIME session:abc123
```

This is useful when applications need the exact expiration timestamp rather than the remaining duration.

# 🗁 KEYS

`KEYS` searches for keys matching a pattern.

Syntax:

```redis
KEYS pattern
```

Examples:

```redis
KEYS *
```

Returns all keys.

Find user keys:

```redis
KEYS user:*
```

Find product keys:

```redis
KEYS product:*
```

Find session keys:

```redis
KEYS session:*
```

Common glob-style patterns:

| Pattern | Meaning |
| --- | --- |
| `*` | Matches zero or more characters |
| `?` | Matches one character |
| `[abc]` | Matches one character from the specified set |
| `[a-z]` | Matches one character in a range |
| `[^abc]` | Matches one character not in the specified set |

Example:

```redis
KEYS user:10?
```

This matches keys such as:

```text
user:100
user:101
user:102
```

**Important:** `KEYS` can block Redis while it searches the keyspace. Avoid using it for broad searches on production instances with large numbers of keys.

For production iteration, prefer `SCAN`.

# 🗁 SCAN

`SCAN` incrementally iterates through the Redis keyspace.

Syntax:

```redis
SCAN cursor [MATCH pattern] [COUNT count] [TYPE type]
```

Example:

```redis
SCAN 0
```

Redis returns a cursor and a batch of keys.

Filter by pattern:

```redis
SCAN 0 MATCH user:* COUNT 100
```

Filter by data type:

```redis
SCAN 0 TYPE hash COUNT 100
```

Continue using the cursor returned by the previous call until Redis returns cursor `0`.

Example:

```text
SCAN 0 MATCH user:* COUNT 100

SCAN 145 MATCH user:* COUNT 100

SCAN 0 MATCH user:* COUNT 100
```

The actual cursor values are returned by Redis; they must not be assumed or hardcoded.

Important characteristics:

* `SCAN` does not require loading the entire keyspace in one response.
* `COUNT` is a work hint, not a guaranteed number of returned keys.
* A scan can return duplicate keys.
* Keys may be added or removed while scanning.
* A complete iteration provides guarantees about elements that remain present throughout the iteration, but it is not a transactional snapshot.

Use `SCAN` for administrative scripts, maintenance operations, and incremental keyspace inspection.

# 🗁 RANDOMKEY

`RANDOMKEY` returns a randomly selected key from the currently selected logical database.

Syntax:

```redis
RANDOMKEY
```

Example:

```redis
RANDOMKEY
```

Possible result:

```text
"user:1001"
```

If the database is empty, Redis returns a null result.

This command can be useful for quick inspection, but it should not be treated as a reliable sampling or business selection algorithm.

# 🗁 OBJECT

`OBJECT` provides internal information about a Redis key.

Syntax:

```redis
OBJECT subcommand key
```

Useful subcommands include:

| Subcommand | Purpose |
| --- | --- |
| `ENCODING` | Returns the internal encoding |
| `FREQ` | Returns the LFU access frequency when applicable |
| `IDLETIME` | Returns the idle time in seconds |
| `REFCOUNT` | Returns the reference count |

Examples:

```redis
OBJECT ENCODING user:1001
```

Possible result:

```text
hashtable
```

Check idle time:

```redis
OBJECT IDLETIME user:1001
```

The exact output depends on the key and Redis configuration.

These commands are primarily useful for debugging and performance investigation.

# 🗁 DUMP

`DUMP` serializes the value stored at a key into a Redis-specific serialized representation.

Syntax:

```redis
DUMP key
```

Example:

```redis
SET user:1001 "Muhammad"

DUMP user:1001
```

The result is a serialized binary-safe payload.

`DUMP` is useful for inspecting or exporting a key's serialized value for operations involving `RESTORE`.

It is not a human-readable data export format.

# 🗁 RESTORE

`RESTORE` creates a key from a serialized payload produced by `DUMP`.

Syntax:

```redis
RESTORE key ttl serialized-value [REPLACE] [ABSTTL] [IDLETIME seconds] [FREQ frequency]
```

Example workflow:

```redis
SET user:1001 "Muhammad"

DUMP user:1001
```

Copy the returned serialized payload and use it as the argument to:

```redis
RESTORE user:1002 0 "<serialized-payload>"
```

The example placeholder is not a valid payload. Use the exact output returned by `DUMP`.

The `ttl` argument is expressed in milliseconds:

* `0`: No expiration.
* Positive value: Expiration duration in milliseconds.

Use `REPLACE` to overwrite an existing destination key.

`RESTORE` is useful for transferring individual serialized Redis values. For large-scale migrations, consider Redis replication, backup and restore, or appropriate migration tooling.

# 🗁 SORT

`SORT` sorts elements stored in a List or Set and can optionally store the sorted result in another key.

Syntax:

```redis
SORT key [BY pattern] [LIMIT offset count] [GET pattern] [ASC | DESC] [ALPHA] [STORE destination]
```

Example with a List:

```redis
RPUSH scores 30 10 20

SORT scores
```

Result:

```text
1) "10"
2) "20"
3) "30"
```

Descending order:

```redis
SORT scores DESC
```

Sort strings alphabetically:

```redis
RPUSH names "Charlie" "Alice" "Bob"

SORT names ALPHA
```

Store the result:

```redis
SORT scores STORE scores:sorted
```

`SORT` can also retrieve external values through `BY` and `GET` patterns, but these options require careful understanding of key naming and data layout.

For modern Sorted Set workloads, prefer Sorted Set commands such as `ZRANGE` with the appropriate ordering options.

# 🗁 TOUCH

`TOUCH` updates the last access time of one or more keys without modifying their values.

Syntax:

```redis
TOUCH key [key ...]
```

Example:

```redis
TOUCH user:1001 user:1002
```

The command returns the number of existing keys touched.

It can be useful when Redis uses LFU or LRU-related eviction policies because access metadata may affect eviction decisions.

It does not change the key's expiration time.

# 🗁 UNLINK vs DEL vs EXPIRE

These commands all affect key lifecycle, but they serve different purposes.

| Command | Purpose | Key removal |
| --- | --- | --- |
| `DEL` | Delete keys | Immediate keyspace removal and synchronous freeing |
| `UNLINK` | Delete keys with deferred memory reclamation | Immediate keyspace removal |
| `EXPIRE` | Schedule expiration | Automatic removal after a duration |
| `PERSIST` | Remove expiration | Key remains without TTL |

Choose the command based on whether you need immediate deletion, asynchronous memory reclamation, or time-based expiration.

# 🗁 Redis Key Naming Best Practices

A consistent key naming convention makes Redis applications easier to maintain.

Use meaningful namespaces:

```text
user:1001
product:1001
order:5001
session:abc123
```

Group related keys:

```text
user:1001:profile
user:1001:settings
user:1001:permissions
```

Use predictable identifiers:

```text
cache:product:1001
cache:category:electronics
analytics:visitors:2026-11-24
```

Recommended practices:

* Use consistent separators, commonly colons.
* Include the entity or domain name.
* Use stable identifiers.
* Avoid unnecessarily long keys.
* Avoid inconsistent naming conventions across services.
* Design key structures around application access patterns.
* Document key namespaces and expiration policies.
* Avoid exposing sensitive information in key names.
* Remember that Redis logical databases are not a substitute for application-level tenant isolation or access control.

# 🗁 Practical Example: Session Management

Create a session:

```redis
SET session:abc123 "user:1001" EX 1800
```

Check whether the session exists:

```redis
EXISTS session:abc123
```

Check its data type:

```redis
TYPE session:abc123
```

Inspect remaining lifetime:

```redis
TTL session:abc123
```

Refresh its expiration:

```redis
EXPIRE session:abc123 1800
```

Remove the session:

```redis
UNLINK session:abc123
```

This demonstrates how key commands support a typical backend session lifecycle.

# 🗁 Practical Example: Cache Management

Create cached product data:

```redis
SET cache:product:1001 '{"name":"Keyboard","price":75.50}' EX 600
SET cache:product:1002 '{"name":"Mouse","price":25.00}' EX 600
SET cache:product:1003 '{"name":"Monitor","price":220.00}' EX 600
```

Inspect a cached key:

```redis
TYPE cache:product:1001
TTL cache:product:1001
```

Iterate through product cache keys:

```redis
SCAN 0 MATCH cache:product:* COUNT 100
```

Delete an obsolete cached value:

```redis
UNLINK cache:product:1001
```

This is a safer production-oriented approach than using `KEYS cache:product:*` for broad keyspace searches.

# 🗁 Important Key Command Considerations

* Redis keys are unique within a logical database.
* Keys can contain any binary-safe string.
* A key can hold one Redis value, which may itself be a collection.
* Commands such as `SET` can replace a key's previous data type and value.
* `RENAME` overwrites an existing destination key.
* `RENAMENX` protects an existing destination.
* `COPY` duplicates data rather than moving it.
* `MOVE` transfers a key between logical databases on the same server.
* Expiration is attached to the key, not normally to individual collection members.
* Overwriting a key with `SET` normally removes its previous TTL unless an expiration-preserving option is used.
* In-place modifications to collections generally preserve the key's existing TTL.
* `SCAN` is designed for incremental iteration, not a consistent snapshot.

# 🗁 Hands-on Exercises

**Basic key operations**

* Create five keys using `SET`.
* Retrieve values using `GET`.
* Check key existence using `EXISTS`.
* Inspect their types using `TYPE`.
* Rename one key using `RENAME`.
* Rename another key using `RENAMENX`.
* Copy a key using `COPY`.
* Delete a key using `DEL`.

**Expiration operations**

* Create a session key.
* Set its expiration to 300 seconds.
* Inspect the remaining TTL.
* Set another expiration using milliseconds.
* Retrieve its absolute expiration time.
* Remove expiration using `PERSIST`.
* Compare the behavior of `TTL` and `PTTL`.

**Keyspace inspection**

* Create several user, product, and order keys.
* Search for keys using `KEYS` in a small development environment.
* Repeat the search using `SCAN`.
* Filter by key pattern.
* Filter by data type.
* Inspect a key's internal encoding using `OBJECT ENCODING`.

**Maintenance operations**

* Create a large test value.
* Delete one key using `DEL`.
* Delete another using `UNLINK`.
* Compare their behavior.
* Use `DUMP` and `RESTORE` to duplicate a test key.

# 🗁 Knowledge Check

* What is a Redis key?
* What is the difference between `DEL` and `UNLINK`?
* What does `EXISTS` return when checking multiple keys?
* How does `TYPE` identify a Redis data structure?
* What is the difference between `RENAME` and `RENAMENX`?
* What is the difference between `COPY` and `MOVE`?
* How do `EXPIRE`, `EXPIREAT`, `PEXPIRE`, and `PEXPIREAT` differ?
* What do `TTL` results `-1` and `-2` mean?
* What is the purpose of `PERSIST`?
* Why should `KEYS` be avoided for broad production searches?
* How does `SCAN` work?
* What is the purpose of `DUMP` and `RESTORE`?
* What happens to a key's TTL when its value is overwritten using `SET` without an expiration-preserving option?

# 🗁 Key Takeaways

* Redis keys identify values stored in the keyspace.
* `SET`, `GET`, `DEL`, and `EXISTS` are fundamental key operations.
* `TYPE` identifies the data structure associated with a key.
* `RENAME`, `RENAMENX`, `COPY`, and `MOVE` manage key names and placement.
* `EXPIRE`, `PEXPIRE`, and their absolute-time variants control key lifetime.
* `TTL`, `PTTL`, `EXPIRETIME`, and `PEXPIRETIME` inspect expiration.
* `PERSIST` removes expiration.
* `SCAN` provides incremental keyspace iteration.
* `UNLINK` is useful for deleting keys with deferred memory reclamation.
* Consistent key naming conventions improve application maintainability.

# 🗁 Further Reading

* [Redis Keys](https://redis.io/docs/latest/develop/use/keyspace/)
* [Redis Commands](https://redis.io/docs/latest/commands/)
* [Redis SET](https://redis.io/docs/latest/commands/set/)
* [Redis DEL](https://redis.io/docs/latest/commands/del/)
* [Redis UNLINK](https://redis.io/docs/latest/commands/unlink/)
* [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/)
* [Redis TTL](https://redis.io/docs/latest/commands/ttl/)
* [Redis SCAN](https://redis.io/docs/latest/commands/scan/)
* [Redis COPY](https://redis.io/docs/latest/commands/copy/)
* [Redis OBJECT](https://redis.io/docs/latest/commands/object/)
