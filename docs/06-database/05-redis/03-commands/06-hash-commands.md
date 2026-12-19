# Redis Hash Commands

Redis Hashes store collections of field-value pairs inside a single Redis key. They are useful for representing objects such as users, products, settings, sessions, and configuration records.

Hash commands allow you to create fields, retrieve values, update individual properties, remove fields, and perform numeric operations without replacing the entire object.

# 🗁 Hash Command Overview

| Command | Purpose |
| --- | --- |
| `HSET` | Set one or more field-value pairs |
| `HGET` | Retrieve one field |
| `HMGET` | Retrieve multiple fields |
| `HGETALL` | Retrieve all fields and values |
| `HDEL` | Delete one or more fields |
| `HEXISTS` | Check whether a field exists |
| `HLEN` | Count fields |
| `HKEYS` | Retrieve all field names |
| `HVALS` | Retrieve all field values |
| `HINCRBY` | Increment an integer field |
| `HINCRBYFLOAT` | Increment a floating-point field |
| `HSETNX` | Set a field only if it does not exist |
| `HRANDFIELD` | Retrieve random field names |
| `HSCAN` | Iterate through hash fields |

# 🗁 Creating and Updating Hashes

### 🖆 HSET

Sets one or more field-value pairs in a hash.

```redis
HSET user:1001 name "John Doe"
```

Set multiple fields at once:

```redis
HSET user:1001 name "John Doe" email "john@example.com" age 28
```

If the key does not exist, Redis creates the hash automatically.

If a field already exists, its value is overwritten.

**Return value:** The number of fields newly added, excluding existing fields whose values were updated.

### 🖆 HSETNX

Sets a field only if that field does not already exist.

```redis
HSETNX user:1001 username "johndoe"
```

If `username` already exists, Redis leaves its value unchanged.

**Return value:**

* `1` — Field was created.
* `0` — Field already existed.

Useful for initializing default values without overwriting existing data.

```redis
HSETNX user:1001 role "customer"
```

### 🖆 HDEL

Removes one or more fields from a hash.

```redis
HDEL user:1001 age
```

Remove multiple fields:

```redis
HDEL user:1001 age email
```

The hash key is automatically removed when its final field is deleted.

**Return value:** Number of fields successfully removed.

# 🗁 Retrieving Hash Data

### 🖆 HGET

Retrieves the value associated with a field.

```redis
HGET user:1001 name
```

Example result:

```text
"John Doe"
```

If the key or field does not exist, Redis returns a nil response.

### 🖆 HMGET

Retrieves multiple field values from a hash.

```redis
HMGET user:1001 name email age
```

Example result:

```text
1) "John Doe"
2) "john@example.com"
3) "28"
```

Missing fields return nil entries in the corresponding positions.

### 🖆 HGETALL

Retrieves every field and value in a hash.

```redis
HGETALL user:1001
```

Example result:

```text
1) "name"
2) "John Doe"
3) "email"
4) "john@example.com"
5) "age"
6) "28"
```

Use `HGETALL` when the entire object is reasonably small.

For very large hashes, consider `HSCAN` to iterate incrementally.

### 🖆 HKEYS

Returns all field names.

```redis
HKEYS user:1001
```

Example result:

```text
1) "name"
2) "email"
3) "age"
```

### 🖆 HVALS

Returns all field values.

```redis
HVALS user:1001
```

Example result:

```text
1) "John Doe"
2) "john@example.com"
3) "28"
```

### 🖆 HEXISTS

Checks whether a field exists.

```redis
HEXISTS user:1001 email
```

**Return value:**

* `1` — Field exists.
* `0` — Field does not exist.

### 🖆 HLEN

Returns the number of fields in a hash.

```redis
HLEN user:1001
```

Example result:

```text
3
```

# 🗁 Numeric Hash Operations

### 🖆 HINCRBY

Increments an integer field by a specified amount.

```redis
HSET product:101 stock 50

HINCRBY product:101 stock 10
```

Result:

```text
60
```

Decrement a field:

```redis
HINCRBY product:101 stock -5
```

Result:

```text
55
```

If the field does not exist, Redis treats its initial value as `0`.

The operation is atomic.

### 🖆 HINCRBYFLOAT

Increments a floating-point field.

```redis
HSET product:101 price 99.50

HINCRBYFLOAT product:101 price 10.25
```

Result:

```text
109.75
```

Decrement:

```redis
HINCRBYFLOAT product:101 price -5.50
```

Result:

```text
104.25
```

Use this command when the field represents a decimal quantity.

For financial applications, consider storing monetary amounts as integer minor units, such as cents, to avoid floating-point precision issues.

# 🗁 Random Hash Field Retrieval

### 🖆 HRANDFIELD

Returns one or more randomly selected field names.

Retrieve one random field:

```redis
HRANDFIELD user:1001
```

Retrieve multiple unique fields:

```redis
HRANDFIELD user:1001 2
```

Retrieve multiple fields with possible duplicates:

```redis
HRANDFIELD user:1001 -5
```

The count determines the behavior:

* Positive count: Returns up to the requested number of unique fields.
* Negative count: Returns the requested number of fields, allowing duplicates.

Retrieve random fields with their values:

```redis
HRANDFIELD user:1001 2 WITHVALUES
```

Useful for sampling hash fields without retrieving the entire hash.

# 🗁 Iterating Through Hashes

### 🖆 HSCAN

Iterates through hash fields incrementally.

```redis
HSCAN user:1001 0
```

The command returns a cursor and a collection of fields and values.

Example:

```text
1) "0"
2) 1) "name"
   2) "John Doe"
   3) "email"
   4) "john@example.com"
```

The cursor indicates where to continue scanning.

```redis
HSCAN user:1001 0 COUNT 10
```

The `COUNT` option is a work hint, not a guaranteed result count.

Continue scanning until Redis returns cursor `0`.

Example sequence:

```redis
HSCAN user:1001 0 COUNT 10
HSCAN user:1001 12 COUNT 10
HSCAN user:1001 24 COUNT 10
```

The actual cursor values must come from the preceding response; they are not predictable offsets.

Important considerations:

* A complete iteration ends when the cursor returns to `0`.
* A scan call may return zero fields while still returning a non-zero cursor.
* Results may contain duplicates if the hash changes during iteration.
* Elements added or removed during iteration may or may not appear.
* `HSCAN` avoids requiring one large response containing the entire hash.

# 🗁 Practical Hash Examples

### 🖆 User Profile

Store a user profile:

```redis
HSET user:1001 name "John Doe" email "john@example.com" role "admin" age 28
```

Retrieve the profile:

```redis
HGETALL user:1001
```

Update the email:

```redis
HSET user:1001 email "john.doe@example.com"
```

Check whether the role exists:

```redis
HEXISTS user:1001 role
```

Remove the age field:

```redis
HDEL user:1001 age
```

### 🖆 Product Inventory

Create a product:

```redis
HSET product:101 name "Mechanical Keyboard" price 79.99 stock 100
```

Retrieve its stock:

```redis
HGET product:101 stock
```

Decrease stock after a purchase:

```redis
HINCRBY product:101 stock -1
```

Increase stock after a restock:

```redis
HINCRBY product:101 stock 50
```

Update the price:

```redis
HSET product:101 price 89.99
```

### 🖆 Application Configuration

Store application settings:

```redis
HSET app:config environment production debug false max_connections 100
```

Retrieve a specific setting:

```redis
HGET app:config environment
```

Update a setting:

```redis
HSET app:config max_connections 200
```

Retrieve all settings:

```redis
HGETALL app:config
```

# 🗁 Hash Commands with Node.js

The following example uses the official Redis Node.js client.

Install the package:

```bash
npm install redis
```

Connect to Redis:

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

### 🖆 Create and Retrieve a User

```javascript
await redis.hSet("user:1001", {
  name: "John Doe",
  email: "john@example.com",
  role: "admin",
});

const name = await redis.hGet("user:1001", "name");

const user = await redis.hGetAll("user:1001");

console.log(name);
console.log(user);
```

### 🖆 Update and Delete Fields

```javascript
await redis.hSet("user:1001", {
  email: "john.doe@example.com",
});

await redis.hDel("user:1001", "role");
```

### 🖆 Increment a Numeric Field

```javascript
await redis.hIncrBy("product:101", "stock", -1);

await redis.hIncrByFloat("product:101", "price", 5.5);
```

### 🖆 Check Field Existence

```javascript
const exists = await redis.hExists("user:1001", "email");

console.log(exists);
```

Close the connection:

```javascript
await redis.close();
```

# 🗁 Redis Hashes vs Strings

| Feature | Hash | String |
| --- | --- | --- |
| Data structure | Field-value pairs | Single value |
| Object representation | Natural fit | Requires serialization |
| Partial updates | Update individual fields | Usually replace or manipulate whole value |
| Numeric operations | Field-level increments | Key-level increments |
| Field lookup | `HGET` | Not applicable |
| Typical use | User profiles and objects | Counters, tokens, serialized objects |

For example, a user object can be stored as a JSON string:

```redis
SET user:1001 '{"name":"John Doe","email":"john@example.com"}'
```

Or as a Redis Hash:

```redis
HSET user:1001 name "John Doe" email "john@example.com"
```

Use a Hash when individual fields need to be accessed or updated independently.

Use a String when the value is naturally a single value or when storing a serialized document is more appropriate.

Redis also provides JSON capabilities through Redis Stack and Redis modules, which offer functionality beyond ordinary Hash operations.

# 🗁 Performance and Best Practices

* Use meaningful key names such as `user:1001` and `product:101`.
* Keep hash fields reasonably small and avoid unnecessarily large objects.
* Prefer `HGET` or `HMGET` when only specific fields are required.
* Avoid frequent `HGETALL` operations on very large hashes.
* Use `HSCAN` for incremental iteration over large hashes.
* Use `HSET` to update multiple fields in one command.
* Use `HINCRBY` for atomic integer updates.
* Use `HSETNX` when initializing fields without overwriting existing values.
* Remember that Redis Hash fields are strings; numeric operations parse and update their string representations.
* Redis Hashes do not provide independent expiration for individual fields through ordinary key-level TTL commands.
* Applying `EXPIRE` to a hash affects the entire hash key.
* Use pipelining when sending many independent commands to reduce network round trips.
* Use transactions or scripts when multiple operations require coordinated execution.

### 🖆 Command Complexity

| Command | Time Complexity |
| --- | --- |
| `HSET` | O(1) per field |
| `HSETNX` | O(1) |
| `HGET` | O(1) |
| `HMGET` | O(N), where N is the number of requested fields |
| `HGETALL` | O(N), where N is the number of fields |
| `HDEL` | O(N), where N is the number of fields supplied |
| `HEXISTS` | O(1) |
| `HLEN` | O(1) |
| `HKEYS` | O(N) |
| `HVALS` | O(N) |
| `HINCRBY` | O(1) |
| `HINCRBYFLOAT` | O(1) |
| `HRANDFIELD` | Depends on requested count and hash size |
| `HSCAN` | O(1) per call; O(N) for a complete iteration |

N represents the relevant number of fields or requested elements, depending on the command.

# 🗁 Common Mistakes

### 🖆 Confusing HSET and HSETNX

`HSET` overwrites an existing field.

`HSETNX` preserves the existing value and only creates a missing field.

### 🖆 Retrieving Large Hashes Unnecessarily

Using `HGETALL` repeatedly on a very large hash can increase server work and network traffic.

Retrieve only the fields you need or use `HSCAN` for incremental iteration.

### 🖆 Assuming Hash Fields Have Independent TTL

A Redis Hash is one Redis key containing multiple fields.

Ordinary `EXPIRE` applies to the entire key, not an individual field. Redis versions that support hash-field expiration provide additional commands such as `HEXPIRE`, `HPEXPIRE`, and related field-level TTL operations; check your deployed Redis version before relying on them.

### 🖆 Treating HSCAN as a Stable Snapshot

`HSCAN` is not a snapshot of the hash. Concurrent modifications can affect the results, and duplicates are possible.

Do not assume every scan response represents a fixed view of the data.

### 🖆 Storing Complex Nested Objects as Hash Fields

Redis Hashes store flat field-value pairs.

For deeply nested documents or complex JSON structures, consider serialized JSON or Redis JSON capabilities rather than designing an unnecessarily complicated field naming scheme.

# 🗁 Hands-on Practice

### 🖆 Exercise: User Management

Create a hash for three users:

```redis
HSET user:1001 name "Alice" email "alice@example.com" role "admin"
HSET user:1002 name "Bob" email "bob@example.com" role "customer"
HSET user:1003 name "Charlie" email "charlie@example.com" role "customer"
```

Tasks:

* Retrieve Alice's name.
* Retrieve Bob's name and email together.
* Display all fields for Charlie.
* Change Bob's role to `moderator`.
* Check whether Alice has an email field.
* Count the fields in Charlie's hash.
* Remove Charlie's role.
* Increment a user's login count using `HINCRBY`.
* Retrieve random fields from Alice's hash.

### 🖆 Exercise: Inventory Management

Create an inventory hash:

```redis
HSET inventory:keyboard name "Mechanical Keyboard" price 79.99 stock 50
```

Tasks:

* Retrieve the product name and price.
* Decrease stock by three units.
* Increase stock by twenty units.
* Increase the price by five units.
* Add a category field without overwriting it if it already exists.
* Remove the category field.
* Retrieve all inventory information.

# 🗁 Knowledge Check

* What is a Redis Hash?
* What is the difference between `HSET` and `HSETNX`?
* What does `HGETALL` return?
* When should you use `HMGET` instead of `HGETALL`?
* How does `HINCRBY` work?
* What is the difference between `HINCRBY` and `HINCRBYFLOAT`?
* What happens when the final field of a hash is deleted?
* What is the purpose of `HSCAN`?
* Why is `HSCAN` preferable to repeatedly retrieving a very large hash?
* Does `EXPIRE` apply to an individual field or the entire hash key?

# 🗁 Key Takeaways

* Redis Hashes store multiple field-value pairs under one key.
* They are particularly useful for user profiles, product records, application settings, and other object-like data.
* `HSET` creates or updates fields.
* `HGET`, `HMGET`, and `HGETALL` retrieve field values.
* `HDEL` removes fields.
* `HEXISTS` and `HLEN` inspect hash contents.
* `HINCRBY` and `HINCRBYFLOAT` perform atomic numeric updates.
* `HSCAN` supports incremental iteration.
* Hashes provide efficient field-level access without requiring an entire object to be replaced.

# 🗁 Further Reading

* [Redis Hashes Documentation](https://redis.io/docs/latest/develop/data-types/hashes/)
* [Redis HSET Command](https://redis.io/docs/latest/commands/hset/)
* [Redis HGET Command](https://redis.io/docs/latest/commands/hget/)
* [Redis HSCAN Command](https://redis.io/docs/latest/commands/hscan/)
* [Redis Node.js Client](https://redis.io/docs/latest/develop/clients/nodejs/)
