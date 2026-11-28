# Redis Transaction Basics

Redis transactions allow applications to execute multiple Redis commands as a grouped operation.

They help coordinate related changes to Redis data while preventing commands from other clients from being interleaved during transaction execution.

Redis provides transaction commands such as:

| Command | Purpose |
| --- | --- |
| `MULTI` | Start a transaction |
| `EXEC` | Execute queued commands |
| `DISCARD` | Cancel a transaction |
| `WATCH` | Monitor keys for concurrent modifications |
| `UNWATCH` | Stop monitoring watched keys |

Redis transactions are useful when multiple commands must execute together, such as updating account balances, modifying related data, or coordinating application state.

# 🗁 Understanding Redis Transactions

A Redis transaction groups multiple commands into a single execution sequence.

The basic workflow is:

```text
        Client
          |
          v
        MULTI
          |
          v
    Queue Commands
          |
          v
         EXEC
          |
          v
  Execute Queued Commands
          |
          v
      Return Results
```

When a client executes `MULTI`, Redis enters transaction mode for that client.

Subsequent commands are queued rather than executed immediately.

When the client executes `EXEC`, Redis executes the queued commands sequentially.

Other clients' commands are not interleaved between commands in that transaction.

# 🗁 Why Redis Transactions Are Useful

Consider an application that transfers money between two accounts.

The application needs to:

* Deduct money from the sender.
* Add money to the receiver.

Without coordinated execution, another client could observe or modify the intermediate state.

A Redis transaction groups these commands:

```redis
MULTI
DECRBY account:101:balance 100
INCRBY account:202:balance 100
EXEC
```

Redis executes both queued commands consecutively.

This provides atomic execution with respect to command interleaving.

However, Redis transactions do not provide the same rollback semantics as relational database transactions.

That distinction is important when designing application logic.

# 🗁 Basic Transaction Commands

### 🖆 MULTI

`MULTI` starts a transaction.

Syntax:

```redis
MULTI
```

Example:

```redis
MULTI
SET user:101:name "Alice"
SET user:101:role "admin"
SET user:101:status "active"
```

Redis queues the commands.

Typical response:

```text
OK
QUEUED
QUEUED
QUEUED
```

The commands have not executed yet.

### 🖆 EXEC

`EXEC` executes the commands queued after `MULTI`.

Syntax:

```redis
EXEC
```

Example:

```redis
MULTI
SET user:101:name "Alice"
SET user:101:role "admin"
SET user:101:status "active"
EXEC
```

Redis executes the queued commands and returns their individual results.

Example response:

```text
1) OK
2) OK
3) OK
```

After `EXEC`, the transaction ends.

### 🖆 DISCARD

`DISCARD` cancels the current transaction and removes its queued commands.

Syntax:

```redis
DISCARD
```

Example:

```redis
MULTI
SET user:101:name "Alice"
SET user:101:role "admin"
DISCARD
```

Neither queued command executes.

Use `DISCARD` when application validation fails before transaction execution.

### 🖆 Understanding the Transaction Lifecycle

| Stage | Behavior |
| --- | --- |
| Before `MULTI` | Commands execute normally |
| After `MULTI` | Commands are queued |
| Before `EXEC` | Queued commands have not executed |
| After `EXEC` | Queued commands execute sequentially |
| After `DISCARD` | Queued commands are canceled |

# 🗁 Transaction Atomicity

Redis transactions provide atomic execution in the sense that commands within a transaction execute sequentially without other clients' commands being interleaved.

Consider two clients.

Client A:

```redis
MULTI
SET account:101:status "processing"
INCR account:101:version
EXEC
```

Client B:

```redis
GET account:101:status
```

Client B cannot execute its command between the queued commands of Client A's transaction.

This prevents other clients from observing an intermediate state between those transaction commands.

### 🖆 Important Atomicity Limitation

Redis transactions do not provide automatic rollback when a command encounters a runtime error during `EXEC`.

For example:

```redis
SET account:101:balance 500

MULTI
DECRBY account:101:balance 100
LPUSH account:101:balance "invalid"
INCR account:101:version
EXEC
```

The `LPUSH` command fails because the balance key contains a string.

However:

* The `DECRBY` command may already have succeeded.
* The `LPUSH` command returns an error.
* The `INCR` command still executes.

Redis does not undo the successful `DECRBY` operation.

This differs from relational database transactions that normally roll back the transaction when a statement fails and the application or database aborts it.

# 🗁 Redis Transactions vs Database Transactions

Redis transactions and relational database transactions solve related but different problems.

| Feature | Redis Transactions | PostgreSQL Transactions |
| --- | --- | --- |
| Group commands | Yes | Yes |
| Prevent interleaving | Yes | Yes |
| Automatic rollback on runtime statement error | No | Generally yes |
| Optimistic concurrency | `WATCH` | MVCC and locking mechanisms |
| Isolation model | Transaction commands execute without interleaving | Configurable isolation levels |
| Commit operation | `EXEC` | `COMMIT` |
| Cancel before execution | `DISCARD` | `ROLLBACK` |
| Multi-command atomic execution | Yes, with important error-handling limitations | Yes |

Redis transactions should not be treated as a complete replacement for relational database transaction semantics.

# 🗁 Command Errors During Transactions

Understanding transaction errors is essential for writing reliable applications.

Redis transaction errors generally fall into two categories.

### 🖆 Queue-Time Errors

These occur while commands are being queued.

Examples include:

* Invalid command syntax.
* Wrong number of arguments.
* Unsupported command options.

Example:

```redis
MULTI
SET user:101:name
EXEC
```

The `SET` command has an invalid number of arguments.

Redis reports the error and marks the transaction as invalid.

When `EXEC` is issued, Redis aborts the transaction rather than executing its queued commands.

### 🖆 Execution-Time Errors

These occur when queued commands execute.

For example:

```redis
SET counter "hello"

MULTI
INCR counter
SET user:101:status "active"
EXEC
```

`INCR` fails because the value is not a valid integer.

However, the subsequent `SET` command still executes.

The transaction returns an error for the failed command while preserving successful command results.

### 🖆 Error Handling Summary

| Error type | When it occurs | Transaction behavior |
| --- | --- | --- |
| Queue-time error | While commands are queued | Transaction is marked invalid and `EXEC` aborts |
| Execution-time error | During `EXEC` | Other queued commands continue executing |
| Application error | Before transaction submission | Application can use `DISCARD` |

Applications should validate command arguments and data types before queuing transactions.

# 🗁 Redis Transactions and Isolation

Redis transaction execution is serialized at the command-execution level.

When a transaction executes, other clients cannot interleave commands between its queued commands.

This provides an important consistency property.

However, commands executed before `MULTI` and after `EXEC` are outside the transaction.

Example:

```redis
GET account:101:balance

MULTI
DECRBY account:101:balance 100
INCRBY account:202:balance 100
EXEC

GET account:202:balance
```

The initial read and final read are separate operations.

Another client may modify the accounts between the initial read and transaction execution.

This is why `WATCH` is important when a transaction depends on values read before `MULTI`.

# 🗁 Practical Example: Update User Information

Suppose an application needs to update a user's profile fields together.

### 🖆 Execute the Transaction

```redis
MULTI
SET user:101:name "Alice"
SET user:101:email "alice@example.com"
SET user:101:status "active"
EXEC
```

### 🖆 Verify the Results

```redis
MGET user:101:name user:101:email user:101:status
```

Expected values:

```text
1) "Alice"
2) "alice@example.com"
3) "active"
```

The three updates execute as one transaction sequence.

# 🗁 Practical Example: Inventory Update

Suppose an application tracks product inventory and sold quantities.

```redis
MULTI
DECRBY product:501:stock 2
INCRBY product:501:sold 2
EXEC
```

This updates both counters together.

However, the example does not prevent stock from becoming negative.

A client could read stock as `1`, another client could change it, and the first client could still execute the decrement.

For conditional updates, use `WATCH` or an atomic Lua script.

# 🗁 Transactions With Redis Data Types

Transactions can contain commands that operate on different Redis data types.

### 🖆 Strings

```redis
MULTI
SET user:101:name "Alice"
INCR user:101:login-count
EXEC
```

### 🖆 Lists

```redis
MULTI
LPUSH notifications:user:101 "New message"
LTRIM notifications:user:101 0 99
EXEC
```

### 🖆 Sets

```redis
MULTI
SADD user:101:roles "editor"
SADD user:101:permissions "article:write"
EXEC
```

### 🖆 Hashes

```redis
MULTI
HSET user:101 name "Alice"
HSET user:101 status "active"
HINCRBY user:101 loginCount 1
EXEC
```

### 🖆 Sorted Sets

```redis
MULTI
ZADD leaderboard 1500 "player:101"
ZINCRBY leaderboard 100 "player:101"
EXEC
```

The commands are queued and executed in order.

# 🗁 Node.js Redis Transaction Example

The official Redis Node.js client provides transaction support through `multi()`.

Install:

```bash
npm install redis
```

Example:

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", console.error);

await redis.connect();

const result = await redis
  .multi()
  .set("user:101:name", "Alice")
  .set("user:101:email", "alice@example.com")
  .set("user:101:status", "active")
  .exec();

console.log(result);

await redis.close();
```

### 🖆 Inventory Transaction

```javascript
const result = await redis
  .multi()
  .decrBy("product:501:stock", 2)
  .incrBy("product:501:sold", 2)
  .exec();

console.log(result);
```

This example demonstrates grouped execution, but does not enforce a minimum stock constraint.

### 🖆 Handle Transaction Errors

```javascript
try {
  const result = await redis
    .multi()
    .set("user:101:name", "Alice")
    .set("user:101:status", "active")
    .exec();

  console.log("Transaction results:", result);
} catch (error) {
  console.error("Transaction failed:", error);
}
```

The client should also handle command-level errors returned by the transaction execution, depending on the node-redis version and its error-handling behavior.

A successful `EXEC` response does not necessarily mean every queued command succeeded.

# 🗁 When to Use Redis Transactions

Redis transactions are useful when:

* Multiple Redis commands must execute without interleaving.
* Several related keys need coordinated updates.
* Application logic requires grouped command execution.
* A workflow needs to combine different Redis data types.
* You want to reduce the risk of other clients observing intermediate states.

Examples:

| Scenario | Transaction operations |
| --- | --- |
| User profile update | Multiple `SET` or `HSET` commands |
| Inventory counters | `DECRBY` and `INCRBY` |
| Leaderboard update | `ZADD` and related commands |
| Notification creation | `LPUSH` and `LTRIM` |
| Account transfer | Debit and credit commands |

Use `WATCH` when execution depends on previously read values.

Use Lua scripting or Redis Functions when complex conditional logic must execute atomically on the Redis server.

# 🗁 When Not to Use Redis Transactions

Transactions are not always the best solution.

Avoid using them when:

* A single Redis command already provides the required atomic operation.
* Complex conditional business logic is required.
* Operations span Redis and an external database.
* Automatic rollback is required.
* The transaction contains an unnecessarily large number of commands.
* A Lua script or Redis Function provides a simpler atomic solution.

For example, `HINCRBY` already performs an atomic hash-field increment.

There is no need to wrap a single increment command in `MULTI` and `EXEC`.

# 🗁 Hands-on Practice

### 🖆 Exercise: Basic Transaction

Create a transaction that:

* Sets a user's name.
* Sets a user's email.
* Sets a user's status.
* Executes all commands together.

Verify the values using `MGET`.

### 🖆 Exercise: Cancel a Transaction

Start a transaction, queue several commands, and execute `DISCARD`.

Verify that the queued changes were not applied.

### 🖆 Exercise: Multiple Data Types

Create a transaction that:

* Updates a string.
* Adds an item to a list.
* Adds a member to a set.
* Updates a hash field.

Verify each data structure afterward.

### 🖆 Exercise: Execution-Time Error

Create a string key containing a non-numeric value.

Queue an `INCR` operation against that key along with another valid `SET` command.

Execute the transaction and inspect the results.

Observe that the failed command does not automatically roll back successful commands.

### 🖆 Exercise: Inventory Management

Create two keys:

```redis
SET product:501:stock 100
SET product:501:sold 0
```

Execute:

```redis
MULTI
DECRBY product:501:stock 5
INCRBY product:501:sold 5
EXEC
```

Verify both values.

Then consider how you would prevent stock from becoming negative when multiple customers purchase the same product concurrently.

# 🗁 Common Mistakes

* Assuming `MULTI` executes commands immediately.
* Forgetting to execute `EXEC`.
* Assuming `DISCARD` rolls back commands that have already executed outside the transaction.
* Assuming Redis automatically rolls back successful commands after a runtime error.
* Assuming a transaction automatically protects values read before `MULTI`.
* Using transactions when a single atomic Redis command is sufficient.
* Ignoring command-level errors inside the `EXEC` response.
* Assuming Redis transactions can atomically coordinate changes in external databases.

# 🗁 Knowledge Check

* What is a Redis transaction?
* What does `MULTI` do?
* What happens after executing `EXEC`?
* How does `DISCARD` differ from `EXEC`?
* What does atomic execution mean in Redis?
* Can another client execute commands between commands inside a transaction?
* Does Redis automatically roll back successful commands after an execution-time error?
* What is the difference between queue-time and execution-time errors?
* Why are Redis transactions different from PostgreSQL transactions?
* When should you use `WATCH`?
* When is a Lua script more appropriate than `MULTI`?
* Why should applications inspect transaction results?

# 🗁 Key Takeaways

* Redis transactions group multiple commands using `MULTI` and `EXEC`.
* Commands are queued after `MULTI`.
* `EXEC` executes queued commands sequentially.
* `DISCARD` cancels queued commands before execution.
* Other clients cannot interleave commands during transaction execution.
* Redis transactions do not provide automatic rollback for execution-time command errors.
* Queue-time errors can invalidate and abort a transaction.
* Values read before `MULTI` are not automatically protected against concurrent changes.
* `WATCH` provides optimistic concurrency control.
* Lua scripting and Redis Functions support more complex atomic server-side logic.

# 🗁 Further Reading

* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis MULTI](https://redis.io/docs/latest/commands/multi/)
* [Redis EXEC](https://redis.io/docs/latest/commands/exec/)
* [Redis DISCARD](https://redis.io/docs/latest/commands/discard/)
* [Redis WATCH](https://redis.io/docs/latest/commands/watch/)
* [Redis UNWATCH](https://redis.io/docs/latest/commands/unwatch/)
* [Redis Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
