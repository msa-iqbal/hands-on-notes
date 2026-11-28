# Redis MULTI and EXEC

`MULTI` and `EXEC` are the two primary commands used to execute Redis transactions.

They allow clients to group multiple Redis commands into a single execution sequence.

When a client sends `MULTI`, Redis enters transaction mode for that connection. Subsequent commands are queued instead of being executed immediately.

When the client sends `EXEC`, Redis executes the queued commands sequentially without interleaving commands from other clients.

Understanding these commands is essential for implementing coordinated updates, maintaining application consistency, and handling concurrent requests.

# 🗁 Understanding MULTI

`MULTI` starts a new transaction.

Syntax:

```redis
MULTI
```

After executing `MULTI`, Redis queues subsequent commands until the client executes `EXEC` or `DISCARD`.

Example:

```redis
MULTI
SET user:101:name "Alice"
SET user:101:email "alice@example.com"
SET user:101:status "active"
```

Redis responds:

```text
OK
QUEUED
QUEUED
QUEUED
```

The commands are queued but have not executed.

### 🖆 What Happens Internally?

Consider the following sequence:

```text
Client
  |
  v
MULTI
  |
  v
Transaction Mode
  |
  +---- SET user:101:name "Alice"
  |          |
  |          v
  |        QUEUED
  |
  +---- SET user:101:email "alice@example.com"
  |          |
  |          v
  |        QUEUED
  |
  +---- SET user:101:status "active"
             |
             v
           QUEUED
```

Redis maintains a transaction queue for the client.

Each command is added to this queue with its arguments.

# 🗁 Understanding EXEC

`EXEC` executes all commands queued after `MULTI`.

Syntax:

```redis
EXEC
```

Example:

```redis
MULTI
SET user:101:name "Alice"
SET user:101:email "alice@example.com"
SET user:101:status "active"
EXEC
```

Example response:

```text
1) OK
2) OK
3) OK
```

Each result corresponds to a queued command in execution order.

### 🖆 Execution Order

Redis executes queued commands in the order they were received.

Example:

```redis
MULTI
SET counter 10
INCR counter
INCRBY counter 5
GET counter
EXEC
```

Results:

```text
1) OK
2) (integer) 11
3) (integer) 16
4) "16"
```

The commands execute sequentially:

```text
SET counter 10
       |
       v
INCR counter
       |
       v
INCRBY counter 5
       |
       v
GET counter
       |
       v
Result: 16
```

The `GET` command sees the effects of the earlier commands in the same transaction.

# 🗁 Complete MULTI and EXEC Workflow

The standard transaction workflow is:

```text
       Client
          |
          v
        MULTI
          |
          v
   Start Transaction
          |
          v
    Queue Commands
          |
          v
         EXEC
          |
          v
   Execute Commands
          |
          v
    Return Results
          |
          v
   End Transaction
```

After `EXEC`, the transaction is complete.

Subsequent commands execute normally unless another transaction is started.

Example:

```redis
MULTI
SET counter 10
INCR counter
EXEC

INCR counter
GET counter
```

The first two commands execute inside the transaction.

The final `INCR` and `GET` execute normally outside it.

# 🗁 Command Responses Inside MULTI

Commands sent after `MULTI` generally return `QUEUED`.

Example:

```redis
MULTI
SET app:name "Hands-on-Notes"
GET app:name
INCR app:visits
EXEC
```

Before `EXEC`:

```text
OK
QUEUED
QUEUED
QUEUED
```

After `EXEC`:

```text
1) OK
2) "Hands-on-Notes"
3) (integer) 1
```

Notice that the `GET` command is not executed when it is submitted.

Its result is returned as part of the `EXEC` response.

# 🗁 EXEC Result Structure

The `EXEC` response contains an ordered result for every queued command that executes.

Example:

```redis
MULTI
SET user:101:name "Alice"
INCR user:101:login-count
LPUSH notifications:user:101 "Welcome"
EXEC
```

Possible response:

```text
1) OK
2) (integer) 1
3) (integer) 1
```

The response positions correspond to the commands:

| Position | Command | Result |
| --- | --- | --- |
| 1 | `SET` | `OK` |
| 2 | `INCR` | `1` |
| 3 | `LPUSH` | `1` |

Applications should inspect individual results rather than assuming every queued command succeeded.

# 🗁 Transaction Queue and Command Validation

Redis checks commands when they are submitted to the transaction queue.

Some errors can prevent the transaction from executing.

### 🖆 Queue-Time Errors

Consider:

```redis
MULTI
SET user:101:name
SET user:101:status "active"
EXEC
```

The first `SET` command has an invalid number of arguments.

Redis reports an error and marks the transaction as invalid.

When `EXEC` is issued, the transaction is aborted.

The valid `SET` command does not execute either.

### 🖆 Execution-Time Errors

Execution-time errors happen when Redis executes queued commands.

Example:

```redis
SET counter "hello"

MULTI
INCR counter
SET user:101:status "active"
EXEC
```

The `INCR` command fails because the value is not an integer.

However, the second command still executes.

The response contains an error for `INCR` and a successful result for `SET`.

This is a critical difference:

| Error type | Result |
| --- | --- |
| Queue-time error | Entire transaction is aborted at `EXEC` |
| Execution-time error | Failed command returns an error; remaining commands continue |

Redis does not automatically roll back successful commands after an execution-time error.

# 🗁 Empty Transactions

A transaction can be started and executed without queuing commands.

Example:

```redis
MULTI
EXEC
```

The transaction completes with an empty result.

This is valid but normally unnecessary.

# 🗁 Nested Transactions

Redis does not support nested transactions.

You cannot start a second independent transaction inside an active transaction.

Example:

```redis
MULTI
SET user:101:name "Alice"
MULTI
SET user:101:status "active"
EXEC
```

The second `MULTI` produces an error because a transaction is already active.

The transaction is marked invalid, so the subsequent `EXEC` aborts it.

If an application needs multiple logical operations, organize the commands into one transaction or use appropriate server-side scripting.

# 🗁 MULTI and EXEC With Different Data Types

Redis transactions can combine commands that operate on different data structures.

### 🖆 String Commands

```redis
MULTI
SET user:101:name "Alice"
SET user:101:status "active"
INCR user:101:login-count
EXEC
```

### 🖆 List Commands

```redis
MULTI
LPUSH notifications:user:101 "New message"
LPUSH notifications:user:101 "New follower"
LTRIM notifications:user:101 0 99
EXEC
```

### 🖆 Set Commands

```redis
MULTI
SADD user:101:roles "admin"
SADD user:101:permissions "user:read"
SADD user:101:permissions "user:write"
EXEC
```

### 🖆 Hash Commands

```redis
MULTI
HSET user:101 name "Alice"
HSET user:101 email "alice@example.com"
HINCRBY user:101 loginCount 1
EXEC
```

### 🖆 Sorted Set Commands

```redis
MULTI
ZADD leaderboard 1000 "player:101"
ZINCRBY leaderboard 100 "player:101"
ZADD leaderboard 1500 "player:102"
EXEC
```

All queued commands execute in their original order.

# 🗁 MULTI and EXEC for Account Transfers

Consider a simple application that transfers money between two accounts.

Initial balances:

```redis
SET account:101:balance 1000
SET account:202:balance 500
```

A transfer of 100 units can be performed using:

```redis
MULTI
DECRBY account:101:balance 100
INCRBY account:202:balance 100
EXEC
```

Check the balances:

```redis
MGET account:101:balance account:202:balance
```

Expected result:

```text
1) "900"
2) "600"
```

The debit and credit commands execute consecutively.

### 🖆 Important Business Logic Limitation

The transaction does not automatically verify:

* Whether the sender has sufficient funds.
* Whether the receiver account exists.
* Whether the transfer amount is valid.
* Whether the transfer has already been processed.

These checks must be implemented separately or inside an atomic server-side operation.

For conditional account transfers, a Lua script or Redis Function is often more appropriate.

# 🗁 MULTI and EXEC With Node.js

The `redis` package provides transaction support through its `multi()` API.

Install the package:

```bash
npm install redis
```

### 🖆 Connect to Redis

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

### 🖆 Execute a Transaction

```javascript
const result = await redis
  .multi()
  .set("user:101:name", "Alice")
  .set("user:101:email", "alice@example.com")
  .set("user:101:status", "active")
  .exec();

console.log(result);
```

The transaction is executed when `exec()` is called.

### 🖆 Read Values After Execution

```javascript
const user = await redis.mGet([
  "user:101:name",
  "user:101:email",
  "user:101:status",
]);

console.log(user);
```

### 🖆 Execute a Mixed-Data Transaction

```javascript
const result = await redis
  .multi()
  .set("user:101:name", "Alice")
  .sAdd("user:101:roles", "admin")
  .hSet("user:101:profile", {
    email: "alice@example.com",
    status: "active",
  })
  .lPush("notifications:user:101", "Welcome")
  .exec();

console.log(result);
```

### 🖆 Close the Connection

```javascript
await redis.close();
```

For production applications, connection lifecycle should normally be managed by the application's Redis client module rather than closing the shared client after every transaction.

# 🗁 MULTI and EXEC Best Practices

### 🖆 Keep Transactions Short

Long transactions can delay other clients because their commands execute without interleaving.

Queue only the commands required for the operation.

### 🖆 Validate Inputs Before MULTI

Validate command arguments and application data before submitting a transaction.

This reduces queue-time and execution-time failures.

### 🖆 Inspect EXEC Results

A transaction can complete even when individual commands return runtime errors.

Inspect the results and handle failures appropriately.

### 🖆 Use WATCH for Conditional Updates

If the transaction depends on values read before `MULTI`, use `WATCH` to detect concurrent modifications.

The next document covers this mechanism in detail.

### 🖆 Prefer Native Atomic Commands When Possible

For a single operation, use the appropriate Redis command.

For example:

```redis
INCR page:views
```

does not need a transaction wrapper.

### 🖆 Use Server-Side Logic for Complex Operations

Lua scripts and Redis Functions are useful when conditional logic and multiple data changes must execute atomically.

# 🗁 Common Mistakes

* Expecting commands to execute immediately after `MULTI`.
* Forgetting to execute `EXEC`.
* Assuming `EXEC` automatically rolls back runtime failures.
* Assuming transaction commands can be nested.
* Ignoring individual command errors in the `EXEC` response.
* Using transactions for operations already provided by a single atomic Redis command.
* Performing complex business validation outside the transaction without protecting against concurrent changes.
* Sending transaction commands through different connections. A transaction belongs to the connection that started it.

# 🗁 Hands-on Practice

### 🖆 Exercise: User Profile

Create a transaction that updates:

* User name.
* User email.
* User status.
* User login count.

Execute the transaction and verify the values.

### 🖆 Exercise: Transaction Queue

Start a transaction and queue five commands.

Observe the `QUEUED` responses.

Execute `EXEC` and inspect the ordered results.

### 🖆 Exercise: Execution Order

Create a counter and execute:

```redis
MULTI
SET counter 5
INCR counter
INCRBY counter 10
GET counter
EXEC
```

Explain why the final result is `16`.

### 🖆 Exercise: Runtime Error

Create a string key containing `"hello"`.

Queue an `INCR` operation against it and follow it with a valid `SET`.

Execute the transaction and inspect both results.

### 🖆 Exercise: Account Transfer

Create two account balance keys.

Transfer an amount using `MULTI` and `EXEC`.

Verify that the total balance remains unchanged.

Then investigate how you would prevent an account from having a negative balance.

# 🗁 Knowledge Check

* What does `MULTI` do?
* What does `EXEC` do?
* Why does Redis return `QUEUED`?
* In what order are transaction commands executed?
* How does Redis return command results?
* What happens when a command has invalid syntax during queueing?
* What happens when a command fails during execution?
* Does Redis support nested transactions?
* Can commands from different clients interleave during transaction execution?
* Why must a transaction remain on the same connection?
* How does `WATCH` improve transaction safety?
* When should Lua scripting be preferred over `MULTI` and `EXEC`?

# 🗁 Key Takeaways

* `MULTI` starts a Redis transaction.
* Commands submitted after `MULTI` are queued.
* `EXEC` executes queued commands sequentially.
* Results are returned in the same order as queued commands.
* Queue-time errors can abort the transaction.
* Execution-time errors do not automatically roll back successful commands.
* Redis transactions prevent command interleaving during execution.
* Transactions belong to the connection that started them.
* `WATCH` provides optimistic concurrency control for conditional operations.
* Lua scripting and Redis Functions are useful for more complex atomic workflows.

# 🗁 Further Reading

* [Redis MULTI](https://redis.io/docs/latest/commands/multi/)
* [Redis EXEC](https://redis.io/docs/latest/commands/exec/)
* [Redis DISCARD](https://redis.io/docs/latest/commands/discard/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis WATCH](https://redis.io/docs/latest/commands/watch/)
* [Redis Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
