# Redis WATCH

`WATCH` is a Redis command used to implement optimistic concurrency control in transactions.

It allows an application to monitor one or more keys and detect whether another client modifies them before the transaction executes.

If a watched key changes, Redis aborts the transaction when `EXEC` is issued.

This prevents a transaction from executing based on stale data.

`WATCH` is particularly useful when an application needs to:

* Read a value.
* Make a decision based on that value.
* Update the value only if it has not changed.
* Protect conditional operations from concurrent modifications.

# 🗁 Understanding Optimistic Concurrency Control

Optimistic concurrency control assumes that conflicts are relatively uncommon.

Instead of locking data before reading it, an application reads the data normally and checks whether it changed before committing its update.

The general workflow is:

```text
        Client
           |
           v
       WATCH key
           |
           v
        Read Data
           |
           v
    Calculate Changes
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
      +----+----+
      |         |
   Unchanged  Modified
      |         |
      v         v
   Execute    Abort
 Transaction Transaction
```

If another client modifies a watched key after `WATCH` and before `EXEC`, Redis aborts the transaction.

# 🗁 Understanding WATCH

Syntax:

```redis
WATCH key [key ...]
```

`WATCH` monitors one or more keys for modifications.

Example:

```redis
WATCH account:101:balance
```

Redis begins monitoring the specified key.

If another client modifies the key before the transaction executes, the transaction will fail its optimistic concurrency check.

### 🖆 Watch Multiple Keys

You can monitor multiple keys in one command.

```redis
WATCH account:101:balance account:202:balance
```

If either key is modified before `EXEC`, the transaction is aborted.

### 🖆 What Counts as a Modification?

A watched key is considered modified when an operation changes its value or key state.

Examples include:

* `SET`
* `INCR`
* `DECR`
* `HSET`
* `HDEL`
* `DEL`
* `EXPIRE`
* `RENAME`
* Other commands that modify the watched key.

Expiration of a watched key also counts as a modification.

If a watched key is deleted and recreated, the transaction can also detect the change.

A command that does not actually modify the key does not necessarily invalidate the watch.

# 🗁 Basic WATCH Example

Suppose an application manages a product inventory.

Initial inventory:

```redis
SET product:501:stock 10
```

The application wants to purchase two units only if sufficient stock exists.

### 🖆 Step: Watch the Inventory Key

```redis
WATCH product:501:stock
```

### 🖆 Step: Read the Current Stock

```redis
GET product:501:stock
```

Response:

```text
"10"
```

### 🖆 Step: Validate and Calculate

The application checks whether the stock is sufficient.

```text
Current stock: 10
Requested quantity: 2
Remaining stock: 8
```

### 🖆 Step: Start a Transaction

```redis
MULTI
SET product:501:stock 8
```

The `SET` command is queued.

### 🖆 Step: Execute the Transaction

```redis
EXEC
```

If no other client modified the watched key, Redis executes the transaction.

Result:

```text
1) OK
```

The inventory becomes:

```redis
GET product:501:stock
```

```text
"8"
```

# 🗁 WATCH and Concurrent Modifications

The real value of `WATCH` becomes clear when multiple clients access the same data.

Consider an inventory key containing 10 units.

Two customers attempt to purchase 7 units simultaneously.

Without concurrency protection, both applications might read the same initial value.

```text
             Initial Stock: 10
                     |
             +-------+-------+
             |               |
             v               v
          Client A        Client B
             |               |
             v               v
          Read 10         Read 10
             |               |
             v               v
        Buy 7 units      Buy 7 units
             |               |
             v               v
         Set stock 3     Set stock 3
```

Both clients believe the purchase is valid.

The final stock becomes 3, even though 14 units were requested.

This is a lost-update problem.

### 🖆 Preventing the Lost Update With WATCH

Both clients monitor the same inventory key.

```text
                  Stock: 10
                     |
             +-------+-------+
             |               |
             v               v
          Client A        Client B
             |               |
             v               v
           WATCH           WATCH
             |               |
             v               v
          Read 10         Read 10
             |               |
             v               v
          MULTI            MULTI
             |               |
             v               v
         Queue SET 3     Queue SET 3
             |               |
             v               v
            EXEC            EXEC
             |               |
             v               v
          Success         Aborted
```

One transaction executes first and changes the inventory.

The other transaction detects that its watched key changed.

Its `EXEC` returns a null result instead of executing its queued commands.

The application can then read the updated stock and decide whether to retry.

# 🗁 Understanding EXEC With WATCH

The behavior of `EXEC` changes when a watched key has been modified.

There are two important outcomes.

### 🖆 Successful Transaction

If none of the watched keys changed:

```redis
WATCH product:501:stock

MULTI
DECRBY product:501:stock 2
EXEC
```

Redis executes the transaction and returns the command results.

### 🖆 Aborted Transaction

If another client modifies the watched key before `EXEC`:

```redis
WATCH product:501:stock

MULTI
DECRBY product:501:stock 2
EXEC
```

Redis aborts the transaction.

The response is a null result:

```text
(nil)
```

In RESP3, the corresponding null response is represented using the RESP3 null type.

This is not an execution-time command error.

It means the optimistic concurrency check failed.

The queued commands were not executed.

# 🗁 WATCH and MULTI Workflow

The complete optimistic transaction workflow is:

```text
          WATCH key
              |
              v
           Read Key
              |
              v
       Validate Current Value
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
       +------+------+
       |             |
    Success       Conflict
       |             |
       v             v
    Complete       Retry
```

The application should retry only when the operation remains valid and safe to repeat.

# 🗁 WATCH With Multiple Keys

A transaction can monitor several keys.

Example: transferring money between two accounts.

Initial balances:

```redis
SET account:101:balance 1000
SET account:202:balance 500
```

Monitor both keys:

```redis
WATCH account:101:balance account:202:balance
```

Read their values:

```redis
MGET account:101:balance account:202:balance
```

Suppose the application reads:

```text
1) "1000"
2) "500"
```

It calculates the transfer:

```text
Transfer amount: 100
Sender balance: 900
Receiver balance: 600
```

Execute:

```redis
MULTI
SET account:101:balance 900
SET account:202:balance 600
EXEC
```

If either watched account changes before `EXEC`, the entire transaction is aborted.

This protects the transfer from applying stale balance calculations.

# 🗁 UNWATCH

`UNWATCH` removes all keys currently being monitored by the client.

Syntax:

```redis
UNWATCH
```

Example:

```redis
WATCH product:501:stock

GET product:501:stock

UNWATCH
```

After `UNWATCH`, modifications to the previously watched keys no longer cause a transaction conflict.

### 🖆 When to Use UNWATCH

Use `UNWATCH` when:

* Application validation fails.
* A transaction is no longer needed.
* The application decides not to continue.
* It needs to stop monitoring keys before performing unrelated work.

You can also use `DISCARD` to cancel an active transaction and clear its queued commands and watched keys.

A successful `EXEC` also clears the watch state.

# 🗁 WATCH and Transaction Errors

`WATCH` handles concurrency conflicts, not every possible transaction error.

Consider these cases:

| Situation | Result |
| --- | --- |
| No watched key changes | Transaction executes |
| Watched key changes | `EXEC` aborts |
| Watched key expires | `EXEC` aborts |
| Watched key is deleted | `EXEC` aborts |
| Command has invalid syntax while queueing | Transaction is marked invalid |
| Command fails during execution | Other queued commands can still execute |

Do not confuse an optimistic concurrency conflict with a command execution failure.

They require different application-level handling.

# 🗁 Practical Example: Safe Inventory Purchase

Suppose a customer wants to purchase a specified quantity of a product.

Initial inventory:

```redis
SET product:501:stock 10
```

A simplified transaction:

```redis
WATCH product:501:stock

GET product:501:stock
```

Assume the application reads `10` and wants to purchase `3`.

It validates the quantity and calculates:

```text
Remaining stock = 10 - 3
Remaining stock = 7
```

Then:

```redis
MULTI
SET product:501:stock 7
EXEC
```

If the transaction succeeds, the purchase can proceed to the next application step.

If it aborts, the application should read the latest stock and re-evaluate the purchase.

### 🖆 Important Business Rule

Never treat a successful `WATCH` transaction as a complete payment or order-processing workflow.

Inventory changes and external payment operations require additional coordination, idempotency, and failure-recovery strategies.

# 🗁 Node.js WATCH Example

The Node.js Redis client supports optimistic concurrency through `watch()` and `multi()`.

Install:

```bash
npm install redis
```

### 🖆 Connect to Redis

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", console.error);

await redis.connect();
```

### 🖆 Implement an Inventory Purchase

```javascript
async function purchaseProduct(productId, quantity) {
  const key = `product:${productId}:stock`;

  // Start monitoring the inventory key.
  await redis.watch(key);

  try {
    // Read the current inventory.
    const stock = await redis.get(key);

    if (stock === null) {
      await redis.unwatch();

      return {
        success: false,
        reason: "Product inventory not found",
      };
    }

    const currentStock = Number(stock);

    if (
      !Number.isSafeInteger(currentStock) ||
      !Number.isSafeInteger(quantity) ||
      quantity <= 0
    ) {
      await redis.unwatch();

      return {
        success: false,
        reason: "Invalid inventory or purchase quantity",
      };
    }

    if (currentStock < quantity) {
      await redis.unwatch();

      return {
        success: false,
        reason: "Insufficient stock",
      };
    }

    const remainingStock = currentStock - quantity;

    // Execute the conditional update.
    const result = await redis
      .multi()
      .set(key, remainingStock.toString())
      .exec();

    // A null result means the watched key changed.
    if (result === null) {
      return {
        success: false,
        reason: "Inventory changed; retry required",
      };
    }

    return {
      success: true,
      remainingStock,
    };
  } catch (error) {
    // Do not leave the watched state active on this connection.
    await redis.unwatch().catch(() => {});

    throw error;
  }
}
```

Usage:

```javascript
const result = await purchaseProduct(501, 3);

console.log(result);
```

A production implementation should also define a bounded retry policy and ensure the Redis connection is dedicated to the operation while `WATCH` is active.

# 🗁 Implementing a Retry Strategy

A transaction can fail because another client modified a watched key.

Applications often retry optimistic transactions.

A retry strategy should include:

* A maximum attempt count.
* A fresh read after each conflict.
* Revalidation of business rules.
* A small randomized delay when contention is high.
* A clear response when the retry limit is reached.

Example:

```javascript
import { setTimeout as delay } from "node:timers/promises";

async function purchaseWithRetry(
  productId,
  quantity,
  maxAttempts = 5,
) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const result = await purchaseProduct(productId, quantity);

    if (
      result.success ||
      result.reason !== "Inventory changed; retry required"
    ) {
      return result;
    }

    const backoff = Math.min(20 * 2 ** (attempt - 1), 500);
    const jitter = Math.floor(Math.random() * 20);

    await delay(backoff + jitter);
  }

  return {
    success: false,
    reason: "Maximum retry attempts exceeded",
  };
}
```

The retry operation must reread the current inventory and repeat the validation.

It must not reuse the old calculated balance.

# 🗁 WATCH vs Distributed Locking

`WATCH` and distributed locks both help coordinate concurrent operations, but they use different strategies.

| Feature | WATCH | Distributed Lock |
| --- | --- | --- |
| Coordination model | Optimistic | Lock-based |
| Main idea | Detect concurrent modifications | Restrict concurrent access |
| Lock acquisition | Not required | Required |
| Conflict handling | Abort and retry | Wait or fail to acquire |
| Best suited for | Short conditional updates | Operations requiring exclusive ownership |
| Blocking behavior | Does not block other clients during the read phase | Depends on lock implementation |

`WATCH` is particularly useful when conflicts are relatively uncommon.

A distributed lock may be more appropriate when an application must hold exclusive ownership across a longer operation, although lock correctness requires careful lease and failure handling.

# 🗁 WATCH vs Lua Scripting

Lua scripting provides another way to implement atomic conditional operations.

Consider inventory management.

With `WATCH`, the application:

* Monitors the inventory key.
* Reads the current value.
* Calculates the new value.
* Starts a transaction.
* Attempts execution.
* Retries after conflicts.

With Lua, the application can perform the read, validation, and update inside one server-side script.

Example:

```lua
local stock = tonumber(redis.call("GET", KEYS[1]))

if not stock then
    return redis.error_reply("Inventory not found")
end

local quantity = tonumber(ARGV[1])

if not quantity or quantity <= 0 then
    return redis.error_reply("Invalid quantity")
end

if stock < quantity then
    return 0
end

redis.call("DECRBY", KEYS[1], quantity)

return 1
```

Execute:

```redis
EVAL "local stock = tonumber(redis.call('GET', KEYS[1])); if not stock then return redis.error_reply('Inventory not found') end; local quantity = tonumber(ARGV[1]); if not quantity or quantity <= 0 then return redis.error_reply('Invalid quantity') end; if stock < quantity then return 0 end; redis.call('DECRBY', KEYS[1], quantity); return 1" 1 product:501:stock 3
```

The script runs atomically relative to other Redis commands.

For production applications, prefer loading and invoking a reusable script or using Redis Functions when appropriate rather than repeatedly sending long inline scripts.

# 🗁 WATCH Best Practices

### 🖆 Watch Only Necessary Keys

Monitor the smallest practical set of keys.

Watching unrelated keys can cause unnecessary transaction conflicts.

### 🖆 Keep the Watch-to-EXEC Window Short

Avoid slow network calls, external API requests, and lengthy computations between `WATCH` and `EXEC`.

Longer windows increase the chance of conflicts.

### 🖆 Always Re-read After a Conflict

An aborted transaction means the previously read data may be stale.

Read the current values before attempting another transaction.

### 🖆 Use Bounded Retries

Unlimited retries can create excessive load under high contention.

Set a maximum number of attempts and return a meaningful failure when necessary.

### 🖆 Use a Dedicated Connection

A watched state belongs to a Redis connection.

Do not allow unrelated application operations to share a connection while an optimistic transaction is in progress.

### 🖆 Validate Business Rules Again

Every retry must repeat the original validation using fresh data.

A transaction conflict may change whether the requested operation is valid.

### 🖆 Consider Lua for High-Contention Operations

When the complete operation can be implemented as a short Redis-side script, Lua can avoid application-level retries caused by changes between separate commands.

# 🗁 Common Mistakes

* Using `WATCH` after reading a key instead of before reading it.
* Assuming `WATCH` locks a key.
* Ignoring the null result returned by an aborted `EXEC`.
* Retrying without rereading the latest data.
* Watching too many keys.
* Performing slow external operations while keys are watched.
* Reusing a connection for unrelated commands during a watched transaction.
* Assuming `WATCH` provides rollback for execution-time command errors.
* Retrying business operations without considering duplicate external side effects.
* Assuming `WATCH` coordinates atomic operations across Redis and external databases.

# 🗁 Hands-on Practice

### 🖆 Exercise: Watch a Key

Create a counter:

```redis
SET counter 10
```

Watch it:

```redis
WATCH counter
```

Read it:

```redis
GET counter
```

Start a transaction:

```redis
MULTI
INCR counter
EXEC
```

Observe the result.

### 🖆 Exercise: Simulate a Conflict

Use two independent Redis CLI sessions.

Client A:

```redis
WATCH counter
GET counter
```

Client B:

```redis
INCR counter
```

Client A:

```redis
MULTI
INCR counter
EXEC
```

Observe that Client A's transaction is aborted.

### 🖆 Exercise: Watch Multiple Keys

Create two keys:

```redis
SET account:101:balance 1000
SET account:202:balance 500
```

Monitor both keys:

```redis
WATCH account:101:balance account:202:balance
```

Modify either key from another client.

Execute a transaction from the first client and observe the conflict.

### 🖆 Exercise: UNWATCH

Watch a key:

```redis
WATCH counter
```

Cancel monitoring:

```redis
UNWATCH
```

Modify the key from another client.

Start and execute a transaction.

Observe that the earlier watch no longer affects it.

### 🖆 Exercise: Inventory Purchase

Implement a Node.js function that:

* Watches a product inventory key.
* Reads the current stock.
* Validates the requested quantity.
* Uses `MULTI` and `EXEC`.
* Detects transaction conflicts.
* Retries a limited number of times.
* Returns a clear result.

Test it with multiple concurrent purchase requests.

# 🗁 Knowledge Check

* What is optimistic concurrency control?
* What does `WATCH` do?
* Does `WATCH` lock a Redis key?
* When does Redis abort a watched transaction?
* What happens when a watched key expires?
* Can one transaction watch multiple keys?
* What does a null result from `EXEC` indicate?
* How does `UNWATCH` work?
* Why should the application reread data after a conflict?
* Why should the watch-to-execution period remain short?
* What is the difference between `WATCH` and distributed locking?
* When is Lua scripting preferable to `WATCH`?
* Why should retry operations be bounded?

# 🗁 Key Takeaways

* `WATCH` implements optimistic concurrency control.
* It monitors keys for modifications before transaction execution.
* `WATCH` does not lock or block other clients.
* If a watched key changes before `EXEC`, Redis aborts the transaction.
* `EXEC` returns a null result when the optimistic concurrency check fails.
* Multiple keys can be watched in one command.
* `UNWATCH` removes all watched keys for the connection.
* A successful `EXEC` and `DISCARD` also clear watched state.
* Applications should reread and revalidate data after conflicts.
* Bounded retries help control contention.
* Lua scripting is often more efficient for short conditional operations that can run entirely inside Redis.

# 🗁 Further Reading

* [Redis WATCH](https://redis.io/docs/latest/commands/watch/)
* [Redis UNWATCH](https://redis.io/docs/latest/commands/unwatch/)
* [Redis MULTI](https://redis.io/docs/latest/commands/multi/)
* [Redis EXEC](https://redis.io/docs/latest/commands/exec/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
