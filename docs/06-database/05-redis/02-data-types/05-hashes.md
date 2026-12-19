# Redis Hashes

A **Redis Hash** is a data structure that stores multiple field-value pairs under a single Redis key. It is similar to a lightweight object, dictionary, or associative array in programming languages.

Hashes are particularly useful when you need to represent structured data without creating a separate Redis key for every individual field.

For example, a user profile can be stored as a single hash:

```redis
HSET user:1001 name "Muhammad" email "muhammad@example.com" age 28
```

The Redis key is `user:1001`, while `name`, `email`, and `age` are fields inside that hash.

# 🗁 Hash Data Structure

A Redis Hash contains:

* **Key:** The Redis key identifying the hash.
* **Field:** A string identifying an individual property.
* **Value:** A string containing the property's value.

Conceptually:

```text
user:1001
│
├── name  → Muhammad
├── email → muhammad@example.com
└── age   → 28
```

Unlike a Redis String, which stores one value per key, a Hash organizes multiple fields under one key.

Redis Hash fields and values are strings. Applications can serialize more complex values into strings, commonly using JSON.

# 🗁 Creating and Updating Hashes

### 🖆 HSET

`HSET` creates a hash if it does not exist and adds or updates one or more fields.

Syntax:

```redis
HSET key field value [field value ...]
```

Example:

```redis
HSET user:1001 name "Muhammad"
HSET user:1001 email "muhammad@example.com"
HSET user:1001 age 28
```

Multiple fields can be inserted in one command:

```redis
HSET user:1001 name "Muhammad" email "muhammad@example.com" age 28
```

If a field already exists, its value is updated.

```redis
HSET user:1001 age 29
```

The hash now contains:

```text
name  → Muhammad
email → muhammad@example.com
age   → 29
```

`HSET` returns the number of newly added fields, not the number of fields updated.

### 🖆 HSETNX

`HSETNX` sets a field only when that field does not already exist.

Syntax:

```redis
HSETNX key field value
```

Example:

```redis
HSETNX user:1001 role "developer"
```

If `role` does not exist, Redis creates it.

If it already exists, Redis leaves its value unchanged.

This is useful when initializing a field without overwriting an existing value.

### 🖆 HSTRLEN

`HSTRLEN` returns the length of a field's string value.

Syntax:

```redis
HSTRLEN key field
```

Example:

```redis
HSET user:1001 username "muhammad"

HSTRLEN user:1001 username
```

Result:

```text
8
```

If the key or field does not exist, the result is `0`.

# 🗁 Reading Hash Data

### 🖆 HGET

`HGET` retrieves the value of one field.

Syntax:

```redis
HGET key field
```

Example:

```redis
HGET user:1001 name
```

Result:

```text
"Muhammad"
```

If the field does not exist, Redis returns a null result.

### 🖆 HMGET

`HMGET` retrieves multiple fields from one hash.

Syntax:

```redis
HMGET key field [field ...]
```

Example:

```redis
HMGET user:1001 name email age
```

Result:

```text
1) "Muhammad"
2) "muhammad@example.com"
3) "29"
```

If a requested field does not exist, its corresponding result is null.

### 🖆 HGETALL

`HGETALL` retrieves all fields and values from a hash.

Syntax:

```redis
HGETALL key
```

Example:

```redis
HGETALL user:1001
```

Possible result:

```text
1) "name"
2) "Muhammad"
3) "email"
4) "muhammad@example.com"
5) "age"
6) "29"
7) "role"
8) "developer"
```

This is useful when retrieving an entire object.

However, avoid using `HGETALL` on extremely large hashes when only a few fields are needed. Retrieving the entire hash can consume unnecessary network bandwidth and application memory.

### 🖆 HKEYS

`HKEYS` returns all field names in a hash.

```redis
HKEYS user:1001
```

Possible result:

```text
1) "name"
2) "email"
3) "age"
4) "role"
```

### 🖆 HVALS

`HVALS` returns all field values in a hash.

```redis
HVALS user:1001
```

Possible result:

```text
1) "Muhammad"
2) "muhammad@example.com"
3) "29"
4) "developer"
```

### 🖆 HEXISTS

`HEXISTS` checks whether a particular field exists.

Syntax:

```redis
HEXISTS key field
```

Example:

```redis
HEXISTS user:1001 email
```

Result:

```text
1
```

Return values:

* `1`: The field exists.
* `0`: The field does not exist or the hash key does not exist.

### 🖆 HLEN

`HLEN` returns the number of fields in a hash.

```redis
HLEN user:1001
```

Result:

```text
4
```

# 🗁 Modifying Hash Values

### 🖆 HINCRBY

`HINCRBY` increments a field's integer value by a specified amount.

Syntax:

```redis
HINCRBY key field increment
```

Example:

```redis
HSET product:1001 stock 50

HINCRBY product:1001 stock 10
```

Result:

```text
60
```

Decrementing is also possible by using a negative increment:

```redis
HINCRBY product:1001 stock -5
```

Result:

```text
55
```

If the key or field does not exist, Redis treats the initial value as `0`.

The field must contain a valid signed 64-bit integer.

### 🖆 HINCRBYFLOAT

`HINCRBYFLOAT` increments a field using a floating-point amount.

Syntax:

```redis
HINCRBYFLOAT key field increment
```

Example:

```redis
HSET product:1001 price 99.99

HINCRBYFLOAT product:1001 price 10.50
```

Result:

```text
110.49
```

Use this command when a field requires decimal arithmetic. For financial calculations requiring exact decimal precision, consider storing monetary values as integer minor units, such as cents, instead.

### 🖆 HDEL

`HDEL` removes one or more fields from a hash.

Syntax:

```redis
HDEL key field [field ...]
```

Example:

```redis
HDEL user:1001 role
```

Remove multiple fields:

```redis
HDEL user:1001 age role
```

The hash key is automatically removed when its final field is deleted.

### 🖆 HSCAN

`HSCAN` incrementally iterates through hash fields.

Syntax:

```redis
HSCAN key cursor [MATCH pattern] [COUNT count]
```

Example:

```redis
HSCAN user:1001 0
```

Redis returns a cursor and a collection of field-value pairs.

You can filter fields:

```redis
HSCAN user:1001 0 MATCH "profile:*" COUNT 100
```

Continue scanning using the returned cursor until Redis returns cursor `0`.

Important characteristics:

* It avoids retrieving the entire hash in one response.
* It is useful for iterating through large hashes.
* `COUNT` is a work hint, not a guaranteed result count.
* A scan can return duplicate fields while iteration is in progress.
* Changes during iteration can affect which elements are returned.

# 🗁 Setting Expiration on Hashes

Redis expiration applies to the entire hash key, not individual fields.

Example:

```redis
HSET session:abc123 user_id 1001 status active

EXPIRE session:abc123 1800
```

The entire hash expires after 1,800 seconds.

You can inspect the remaining lifetime:

```redis
TTL session:abc123
```

You can also remove the expiration:

```redis
PERSIST session:abc123
```

Modern Redis versions also provide hash-field expiration commands, including `HEXPIRE`, `HPEXPIRE`, `HEXPIREAT`, and related commands. These allow expiration to be applied to individual hash fields rather than the entire key. Availability depends on Redis version.

For example, on a Redis version supporting hash-field expiration:

```redis
HSET session:abc123 access_token "token-value"

HEXPIRE session:abc123 300 FIELDS 1 access_token
```

The `access_token` field expires after 300 seconds, while other fields in the hash can remain available.

# 🗁 Hash Command Summary

| Command | Purpose |
| --- | --- |
| `HSET` | Add or update fields |
| `HSETNX` | Set a field only if it does not exist |
| `HGET` | Retrieve one field |
| `HMGET` | Retrieve multiple fields |
| `HGETALL` | Retrieve all fields and values |
| `HKEYS` | Retrieve all field names |
| `HVALS` | Retrieve all field values |
| `HEXISTS` | Check whether a field exists |
| `HLEN` | Count fields |
| `HSTRLEN` | Get a field value's length |
| `HINCRBY` | Increment an integer field |
| `HINCRBYFLOAT` | Increment a floating-point field |
| `HDEL` | Remove fields |
| `HSCAN` | Iterate through fields incrementally |

# 🗁 Hash vs String

Both Redis Hashes and Strings can represent application objects, but they have different storage and access models.

| Feature | String | Hash |
| --- | --- | --- |
| Structure | One value per key | Multiple field-value pairs |
| Access | Entire value | Individual fields |
| Partial updates | Usually require rewriting the value | Update individual fields |
| Increment | `INCR`, `INCRBY` | `HINCRBY` |
| Best suited for | Counters, tokens, serialized objects | Structured records |
| Field-level operations | Not available | Supported |

Consider a user profile.

Using a String:

```redis
SET user:1001 '{"name":"Muhammad","email":"muhammad@example.com","age":28}'
```

Updating the age generally requires the application to retrieve, deserialize, modify, serialize, and write the complete JSON value again.

Using a Hash:

```redis
HSET user:1001 name "Muhammad" email "muhammad@example.com" age 28
```

Updating the age requires only:

```redis
HSET user:1001 age 29
```

The Hash approach is convenient when applications frequently access or modify individual properties.

# 🗁 Hash vs Other Redis Data Types

| Data type | Structure | Typical use |
| --- | --- | --- |
| String | Single value | Cache values, tokens, counters |
| List | Ordered sequence | Queues, recent activity |
| Set | Unique members | Tags, membership |
| Sorted Set | Members ordered by score | Leaderboards, rankings |
| Hash | Field-value pairs | User profiles, product records |
| Bitmap | Bit-oriented operations | Activity tracking |
| HyperLogLog | Probabilistic cardinality | Unique visitor estimation |

Choose a data type according to the operations your application needs rather than simply choosing the most familiar structure.

# 🗁 Practical Example: User Profile Management

Let's build a small user profile using Redis Hash commands.

Create a user:

```redis
HSET user:1001 name "Muhammad" email "muhammad@example.com" age 28 role "developer"
```

Retrieve the user's name:

```redis
HGET user:1001 name
```

Retrieve selected properties:

```redis
HMGET user:1001 name email role
```

Update the user's age:

```redis
HSET user:1001 age 29
```

Increment the user's login count:

```redis
HINCRBY user:1001 login_count 1
```

Check whether the email field exists:

```redis
HEXISTS user:1001 email
```

Remove the role:

```redis
HDEL user:1001 role
```

Retrieve the complete profile:

```redis
HGETALL user:1001
```

# 🗁 Practical Example: Product Inventory

Hashes are useful for storing product information and updating inventory counters.

Create a product:

```redis
HSET product:1001 name "Mechanical Keyboard" price 75.50 stock 100 category "electronics"
```

Retrieve product information:

```redis
HGETALL product:1001
```

Reduce inventory after a purchase:

```redis
HINCRBY product:1001 stock -2
```

Increase inventory after restocking:

```redis
HINCRBY product:1001 stock 50
```

Check the current inventory:

```redis
HGET product:1001 stock
```

A decrement alone does not prevent stock from becoming negative. For inventory operations that require a guaranteed stock constraint, use an atomic conditional operation, such as a Lua script or Redis Function.

# 🗁 Node.js Integration with Redis Hashes

The following example uses the official Node.js Redis client, `redis`.

Install the package:

```bash
npm install redis
```

Create a Redis connection:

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

Create a user profile:

```javascript
await redis.hSet("user:1001", {
  name: "Muhammad",
  email: "muhammad@example.com",
  age: "28",
  role: "developer",
});
```

Retrieve the complete profile:

```javascript
const user = await redis.hGetAll("user:1001");

console.log(user);
```

Update a field:

```javascript
await redis.hSet("user:1001", "age", "29");
```

Retrieve selected fields:

```javascript
const [name, email] = await redis.hmGet("user:1001", [
  "name",
  "email",
]);

console.log({ name, email });
```

Increment a counter:

```javascript
const loginCount = await redis.hIncrBy(
  "user:1001",
  "login_count",
  1
);

console.log(loginCount);
```

Delete a field:

```javascript
await redis.hDel("user:1001", "role");
```

Close the connection:

```javascript
await redis.close();
```

# 🗁 Atomic Inventory Reservation

A common backend requirement is to decrease inventory only when sufficient stock is available.

A normal sequence of `HGET` followed by `HINCRBY` is not atomic as a combined operation. Concurrent requests could both observe sufficient stock and oversell.

A Lua script can perform the check and update atomically:

```lua
local stock = tonumber(
    redis.call("HGET", KEYS[1], "stock")
)

local quantity = tonumber(ARGV[1])

if not stock then
    return -1
end

if not quantity or quantity <= 0 then
    return -2
end

if stock < quantity then
    return 0
end

return redis.call(
    "HINCRBY",
    KEYS[1],
    "stock",
    -quantity
)
```

Execute it from Redis:

```redis
EVAL "local stock = tonumber(redis.call('HGET', KEYS[1], 'stock')); local quantity = tonumber(ARGV[1]); if not stock then return -1 end; if not quantity or quantity <= 0 then return -2 end; if stock < quantity then return 0 end; return redis.call('HINCRBY', KEYS[1], 'stock', -quantity)" 1 product:1001 2
```

Interpret the result:

* Positive integer: Reservation succeeded; the result is the remaining stock.
* `0`: Insufficient stock.
* `-1`: Product or stock field does not exist.
* `-2`: Invalid quantity.

Redis executes a Lua script atomically relative to other commands. Keep scripts short because other clients cannot execute commands while the script is running.

# 🗁 Performance and Best Practices

* Use Hashes when several related fields belong to one logical record.
* Retrieve only the fields you need with `HGET` or `HMGET`.
* Avoid unnecessary `HGETALL` calls on very large hashes.
* Use `HSET` for both insertion and updates.
* Use `HSETNX` when an existing field must not be overwritten.
* Use `HINCRBY` for atomic integer increments and decrements.
* Use `HSCAN` for incremental iteration through large hashes.
* Remember that key expiration affects the entire hash unless field-level expiration is used.
* Keep field names consistent across application services.
* Avoid storing sensitive information in Redis without an appropriate security design.
* Monitor memory usage when storing large numbers of fields.
* Use atomic scripts or Redis Functions for multi-step operations that must preserve business invariants.

# 🗁 Internal Encoding and Memory Considerations

Redis may use different internal encodings for hashes depending on their size and contents.

Small hashes can use a compact encoding to reduce memory overhead. When configured size or value thresholds are exceeded, Redis can convert the representation to a more general hash-table encoding.

Two relevant configuration settings are:

```redis
CONFIG GET hash-max-listpack-entries
CONFIG GET hash-max-listpack-value
```

These settings control the compact listpack representation thresholds in modern Redis versions.

The exact thresholds depend on Redis configuration and version.

For most applications, Redis's default settings are a reasonable starting point. Tune them only after measuring actual memory usage and workload performance.

# 🗁 Common Mistakes

**Using HSET as if it only inserts new fields**

`HSET` also updates existing fields. Use `HSETNX` when overwriting an existing field is not allowed.

**Assuming every field has an independent TTL**

Ordinary key expiration applies to the entire hash. Use supported hash-field expiration commands when individual field lifetimes are required.

**Retrieving every field unnecessarily**

`HGETALL` is convenient but can become expensive for large hashes. Prefer targeted reads.

**Assuming HINCRBY enforces business rules**

`HINCRBY` performs an atomic increment, but it does not automatically enforce constraints such as minimum inventory values.

**Treating all hash values as native numbers**

Hash values are strings. Numeric commands interpret them as numbers only when their contents are valid for the requested operation.

**Assuming Redis Hashes replace a relational database**

Hashes are useful for fast in-memory access, but they do not automatically provide relational constraints, joins, or the same transactional and query capabilities as a relational database.

# 🗁 Hands-on Exercises

**Basic operations**

* Create a hash named `employee:1001`.
* Store `name`, `department`, `salary`, and `position`.
* Retrieve the employee's name.
* Retrieve all employee fields.
* Update the employee's salary.
* Check whether the `department` field exists.
* Count the total fields.
* Delete the `position` field.

**Numeric operations**

* Create a product hash with `stock` set to `100`.
* Increase stock by `50`.
* Decrease stock by `20`.
* Use `HINCRBYFLOAT` to update a product's decimal rating.
* Retrieve the final values.

**Expiration**

* Create a hash named `session:1001`.
* Add a user ID and session status.
* Set a TTL of 600 seconds.
* Inspect the remaining TTL.
* Remove the expiration using `PERSIST`.

**Application development**

Build a small user-profile service using Node.js and Redis.

Requirements:

* Create a user profile.
* Retrieve a complete profile.
* Retrieve individual fields.
* Update profile properties.
* Increment a login counter.
* Delete a selected field.
* Add session expiration.
* Handle missing users and fields.

# 🗁 Knowledge Check

* What is a Redis Hash?
* What is the difference between a Redis String and a Hash?
* What is the difference between `HSET` and `HSETNX`?
* How do `HGET`, `HMGET`, and `HGETALL` differ?
* What does `HLEN` return?
* How can you increment a numeric hash field?
* What happens when the last field is removed from a hash?
* Does `EXPIRE` affect individual fields or the entire hash?
* When should you use `HSCAN` instead of `HGETALL`?
* Why might a Lua script be necessary for inventory reservation?

# 🗁 Key Takeaways

* Redis Hashes store multiple field-value pairs under one key.
* They are well suited to structured records such as users, products, and sessions.
* `HSET` creates or updates fields.
* `HGET`, `HMGET`, and `HGETALL` retrieve hash data.
* `HINCRBY` and `HINCRBYFLOAT` support numeric updates.
* `HDEL` removes fields, and an empty hash key is automatically removed.
* `HSCAN` provides incremental iteration.
* Ordinary key expiration applies to the entire hash.
* Hash-field expiration is available in modern Redis versions.
* Atomic scripts can enforce application-level rules across multiple hash operations.

# 🗁 Further Reading

* [Redis Hashes](https://redis.io/docs/latest/develop/data-types/hashes/)
* [Redis HSET](https://redis.io/docs/latest/commands/hset/)
* [Redis HGET](https://redis.io/docs/latest/commands/hget/)
* [Redis HSCAN](https://redis.io/docs/latest/commands/hscan/)
* [Redis HINCRBY](https://redis.io/docs/latest/commands/hincrby/)
* [Redis Lua scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
