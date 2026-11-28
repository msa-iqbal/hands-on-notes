# Redis Transaction Patterns

Redis transactions provide mechanisms for executing multiple commands as a coordinated operation.

However, building reliable application workflows requires more than simply combining commands with `MULTI` and `EXEC`.

Developers must consider concurrency, atomicity, retries, idempotency, failure handling, and data consistency.

This document explores practical Redis transaction patterns and explains when to use each approach.

# 🗁 Understanding Redis Transaction Design

Redis provides several mechanisms for coordinating operations:

* **Atomic commands:** Individual commands such as `INCR`, `HSET`, and `SET NX`.
* **MULTI and EXEC:** Execute a group of queued commands without interleaving.
* **WATCH:** Detect concurrent modifications before executing a transaction.
* **Lua scripts:** Execute conditional logic and multiple commands atomically.
* **Redis Functions:** Deploy reusable server-side functions for atomic operations.

The correct mechanism depends on the complexity of the operation.

### 🖆 Choosing the Right Mechanism

| Requirement | Recommended mechanism |
| --- | --- |
| Increment a counter | `INCR` |
| Set a value only if absent | `SET NX` |
| Execute several unconditional commands | `MULTI` and `EXEC` |
| Update data based on previously read values | `WATCH` with `MULTI` |
| Perform conditional updates atomically | Lua script or Redis Function |
| Reuse server-side business logic | Redis Functions |
| Coordinate Redis with an external database | Transactional outbox or saga pattern |

Avoid using a transaction when a single atomic command already provides the required behavior.

# 🗁 Pattern: Atomic Counter Updates

Counters are among the simplest Redis transaction patterns.

Redis provides atomic numeric operations such as:

* `INCR`
* `INCRBY`
* `DECR`
* `DECRBY`
* `INCRBYFLOAT`

Example:

```redis
INCR page:views
INCRBY product:501:views 10
DECR inventory:501
```

Each command executes atomically.

Multiple clients can increment the same counter without losing updates.

### 🖆 Example: Page View Counter

```redis
INCR page:home:views
```

Read the current count:

```redis
GET page:home:views
```

You do not need `MULTI` for this operation.

### 🖆 When a Transaction Is Useful

Suppose you want to increment a counter and update a timestamp together:

```redis
MULTI
INCR page:home:views
SET page:home:last-viewed "2026-11-24T09:00:00Z"
EXEC
```

Both commands execute as one non-interleaved transaction sequence.

The timestamp in this example is illustrative; applications should generate the actual timestamp.

# 🗁 Pattern: Conditional Updates

A conditional update changes data only when a business rule is satisfied.

Examples include:

* Purchase inventory only when stock is available.
* Reserve a seat only when it is unoccupied.
* Deduct account balance only when sufficient funds exist.
* Accept a job only when it is still pending.

`MULTI` alone cannot perform arbitrary conditional logic based on a value read before the transaction.

There are two common approaches.

### 🖆 WATCH With MULTI

Example: inventory reservation.

Initial stock:

```redis
SET product:501:stock 10
```

Monitor the key:

```redis
WATCH product:501:stock
```

Read the current stock:

```redis
GET product:501:stock
```

Suppose the application reads `10` and wants to reserve `3`.

Start the transaction:

```redis
MULTI
DECRBY product:501:stock 3
EXEC
```

If another client modifies the watched key before `EXEC`, Redis aborts the transaction.

The application must retry with a fresh read and validation.

### 🖆 Lua Script

For a short conditional operation, Lua can perform the complete read-check-update sequence atomically.

```lua
local stock = tonumber(redis.call("GET", KEYS[1]))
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

redis.call("DECRBY", KEYS[1], quantity)

return 1
```

Execute:

```redis
EVAL "local stock = tonumber(redis.call('GET', KEYS[1])); local quantity = tonumber(ARGV[1]); if not stock then return -1 end; if not quantity or quantity <= 0 then return -2 end; if stock < quantity then return 0 end; redis.call('DECRBY', KEYS[1], quantity); return 1" 1 product:501:stock 3
```

Possible results:

| Result | Meaning |
| --- | --- |
| `1` | Reservation successful |
| `0` | Insufficient stock |
| `-1` | Inventory key missing |
| `-2` | Invalid quantity |

For production applications, use reusable script files or Redis Functions rather than maintaining long inline scripts.

# 🗁 Pattern: Atomic Balance Transfers

A balance transfer involves at least two values:

* Sender balance.
* Receiver balance.

A simple transaction can update both values together.

Initial balances:

```redis
SET account:101:balance 1000
SET account:202:balance 500
```

Transfer 100 units:

```redis
MULTI
DECRBY account:101:balance 100
INCRBY account:202:balance 100
EXEC
```

The commands execute sequentially without interleaving.

### 🖆 Why MULTI Alone Is Not Enough

The previous example does not check whether the sender has sufficient funds.

A sender with a balance of 50 could still be debited by 100.

A safer implementation uses a Lua script:

```lua
local senderBalance = tonumber(
    redis.call("GET", KEYS[1])
)

local receiverBalance = tonumber(
    redis.call("GET", KEYS[2])
)

local amount = tonumber(ARGV[1])

if not senderBalance or not receiverBalance then
    return redis.error_reply("Account not found")
end

if not amount or amount <= 0 then
    return redis.error_reply("Invalid transfer amount")
end

if senderBalance < amount then
    return 0
end

redis.call("DECRBY", KEYS[1], amount)
redis.call("INCRBY", KEYS[2], amount)

return 1
```

Execute:

```redis
EVAL "local s=tonumber(redis.call('GET',KEYS[1])); local r=tonumber(redis.call('GET',KEYS[2])); local a=tonumber(ARGV[1]); if not s or not r then return redis.error_reply('Account not found') end; if not a or a<=0 then return redis.error_reply('Invalid amount') end; if s<a then return 0 end; redis.call('DECRBY',KEYS[1],a); redis.call('INCRBY',KEYS[2],a); return 1" 2 account:101:balance account:202:balance 100
```

The script performs validation and updates as one atomic server-side operation.

For financial systems, Redis should not automatically be treated as the authoritative ledger. Durable accounting, auditability, reconciliation, and external payment coordination require an appropriate persistent system.

# 🗁 Pattern: Idempotent Operations

Idempotency means that repeating an operation produces the same intended result as executing it once.

This is important because applications may retry requests after:

* Network timeouts.
* Connection failures.
* Client retries.
* Application restarts.
* Uncertain transaction outcomes.

Consider an API request that deducts 100 units from an account.

If the application sends the same request twice, the balance should not be deducted twice.

### 🖆 Idempotency Key

Generate a unique identifier for each business operation.

Example:

```text
payment:request:order-1001
```

A simple Redis pattern uses `SET NX`:

```redis
SET payment:request:order-1001 processing NX EX 3600
```

If the key does not exist, Redis creates it and returns `OK`.

If it already exists, Redis returns a null result.

This prevents multiple requests from independently claiming the same operation key.

However, a separate claim and business update are not automatically atomic together.

### 🖆 Atomic Idempotent Processing With Lua

A simplified pattern can store the result and perform the operation in one script.

```lua
local existing = redis.call("GET", KEYS[1])

if existing then
    return existing
end

local amount = tonumber(ARGV[1])

if not amount or amount <= 0 then
    return redis.error_reply("Invalid amount")
end

local balance = tonumber(
    redis.call("GET", KEYS[2])
)

if not balance then
    return redis.error_reply("Account not found")
end

if balance < amount then
    return "INSUFFICIENT_FUNDS"
end

redis.call("DECRBY", KEYS[2], amount)

redis.call(
    "SET",
    KEYS[1],
    "SUCCESS",
    "EX",
    3600
)

return "SUCCESS"
```

Execute:

```redis
EVAL "local existing=redis.call('GET',KEYS[1]); if existing then return existing end; local amount=tonumber(ARGV[1]); if not amount or amount<=0 then return redis.error_reply('Invalid amount') end; local balance=tonumber(redis.call('GET',KEYS[2])); if not balance then return redis.error_reply('Account not found') end; if balance<amount then return 'INSUFFICIENT_FUNDS' end; redis.call('DECRBY',KEYS[2],amount); redis.call('SET',KEYS[1],'SUCCESS','EX',3600); return 'SUCCESS'" 2 payment:request:order-1001 account:101:balance 100
```

Repeated calls with the same key return the stored result instead of deducting the balance again.

This example is a simplified Redis-only implementation. A production idempotency design should also consider:

* Request payload validation.
* Reusing an idempotency key with different parameters.
* Storing the complete operation result.
* Failure and recovery states.
* Retention periods.
* Persistence and durability.
* External side effects.
* Atomicity across Redis Cluster keys.

A Redis key with a short TTL is not, by itself, a complete exactly-once processing guarantee.

# 🗁 Pattern: Atomic Lock Acquisition

Sometimes an application needs to ensure that only one worker acquires a resource at a time.

Redis supports a basic lock-acquisition pattern using `SET NX EX`.

Example:

```redis
SET lock:report-generation worker-101 NX EX 30
```

Meaning:

* `lock:report-generation`: Lock key.
* `worker-101`: Owner token.
* `NX`: Create only when the key does not exist.
* `EX 30`: Set a 30-second expiration.

If acquired successfully, Redis returns:

```text
OK
```

If another worker already holds the lock, the command returns a null result.

### 🖆 Why Use an Owner Token?

The value should identify the process that acquired the lock.

A worker must not delete a lock belonging to another worker.

A plain `DEL` is unsafe because the original lock may expire and another worker may acquire it before the first worker attempts release.

Use a token-checked Lua script:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end

return 0
```

Execute:

```redis
EVAL "if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('DEL',KEYS[1]) end return 0" 1 lock:report-generation worker-101
```

This ensures that a worker releases only its own lock.

A basic Redis lock is not automatically a complete distributed locking system. Long-running operations need lease renewal, ownership validation, and consideration of stale workers. For stronger correctness, downstream resources may also need fencing tokens.

# 🗁 Pattern: Atomic Rate Limiting

Rate limiting restricts how frequently a client can perform an operation.

A simple fixed-window counter can use Redis commands.

Example:

```redis
INCR rate-limit:user:101
EXPIRE rate-limit:user:101 60 NX
```

The first command increments the counter.

The second assigns an expiration when the key does not already have one.

However, sending these commands separately introduces a possible failure window between the increment and expiration.

### 🖆 Atomic Fixed-Window Rate Limiter

Use Lua to combine both operations:

```lua
local count = redis.call("INCR", KEYS[1])

if count == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end

return count
```

Execute:

```redis
EVAL "local count=redis.call('INCR',KEYS[1]); if count==1 then redis.call('EXPIRE',KEYS[1],ARGV[1]) end; return count" 1 rate-limit:user:101 60
```

Application logic:

```text
If count <= allowed limit:
    Allow request
Else:
    Reject request
```

The script atomically increments the counter and assigns its expiration on the first increment.

This implements a fixed-window rate limiter.

For more advanced requirements, consider sliding-window or token-bucket algorithms.

# 🗁 Pattern: Atomic Queue Operations

Redis Lists can implement simple queues.

A producer adds jobs:

```redis
LPUSH jobs:email "job:1001"
LPUSH jobs:email "job:1002"
```

A worker retrieves a job:

```redis
RPOP jobs:email
```

The individual list commands are atomic.

However, if a worker removes a job and crashes before processing it, the job is lost.

### 🖆 Reliable Queue With Processing Lists

Use `BLMOVE` to atomically move a job from a pending list into a processing list.

Producer:

```redis
LPUSH jobs:pending "job:1001"
```

Worker:

```redis
BLMOVE jobs:pending jobs:processing RIGHT LEFT 0
```

The job is removed from the pending list and placed in the processing list.

After successful processing:

```redis
LREM jobs:processing 1 "job:1001"
```

If a worker crashes, another worker can inspect the processing list and recover abandoned jobs.

This requires additional coordination to determine whether a job is genuinely abandoned and to prevent duplicate processing.

For more sophisticated processing, use Redis Streams with consumer groups, pending-entry tracking, acknowledgments, and recovery.

# 🗁 Pattern: Transactional Outbox

A transactional outbox addresses a common distributed application problem.

Suppose an application:

* Updates a database record.
* Publishes a Redis notification.

What happens if the database update succeeds but publishing fails?

The database and Redis can become inconsistent.

A transactional outbox solves this by recording the business change and an event in the same database transaction.

### 🖆 Architecture

```text
        Application
             |
             v
       Database Transaction
             |
       +-----+------+
       |            |
       v            v
   Update Data   Insert Outbox Event
       |            |
       +-----+------+
             |
             v
          COMMIT
             |
             v
       Outbox Publisher
             |
             v
       Publish to Redis
             |
             v
       Subscribers / Workers
```

Example database transaction:

```sql
BEGIN;

UPDATE orders
SET status = 'confirmed'
WHERE id = 1001;

INSERT INTO outbox_events (
    event_type,
    aggregate_id,
    payload
)
VALUES (
    'order.confirmed',
    1001,
    '{"orderId":1001,"status":"confirmed"}'
);

COMMIT;
```

A background publisher reads unpublished outbox events and publishes them to Redis.

After successful publication, it marks the event as published.

### 🖆 Why Use an Outbox?

The database update and event creation are committed together.

If the publisher crashes, the event remains available for later processing.

The publisher may send an event more than once if it crashes after publishing but before recording success.

Consumers should therefore be idempotent.

The outbox provides reliable event publication coordination without pretending that Redis and the database share one distributed transaction.

# 🗁 Pattern: Saga for Multi-Service Workflows

A saga coordinates a business process that spans multiple independent services.

For example, an order workflow may involve:

* Reserving inventory.
* Charging payment.
* Scheduling shipment.

These operations cannot generally be wrapped in one Redis transaction.

A saga divides the workflow into smaller operations.

Each operation may have a compensating action.

### 🖆 Example Workflow

```text
        Create Order
             |
             v
      Reserve Inventory
             |
             v
       Charge Payment
             |
        +----+----+
        |         |
      Success   Failure
        |         |
        v         v
   Schedule     Release
   Shipment    Inventory
        |         |
        v         v
    Complete   Compensate
```

A compensation reverses or offsets a previously completed business operation.

For example:

| Operation | Compensation |
| --- | --- |
| Reserve inventory | Release inventory |
| Charge payment | Refund payment |
| Schedule shipment | Cancel shipment |

Redis can store workflow state, coordinate notifications, or distribute events.

However, the saga's correctness depends on durable state, retry handling, idempotency, and well-defined compensating actions.

# 🗁 Pattern: Redis Cluster Transaction Keys

Redis Cluster distributes data across hash slots.

A transaction involving multiple keys must satisfy Redis Cluster's same-slot requirement.

For example, these keys may belong to different slots:

```redis
MULTI
DECRBY account:101:balance 100
INCRBY account:202:balance 100
EXEC
```

The transaction may fail with a cross-slot error.

### 🖆 Using Hash Tags

Redis supports hash tags to force related keys into the same slot.

Example:

```redis
SET account:{transfer-1001}:sender 1000
SET account:{transfer-1001}:receiver 500
```

The substring inside `{}` determines the hash input.

Both keys therefore map to the same hash slot.

A transaction can operate on them:

```redis
MULTI
DECRBY account:{transfer-1001}:sender 100
INCRBY account:{transfer-1001}:receiver 100
EXEC
```

The same-slot rule also applies to multi-key operations in Lua scripts and Redis Functions.

### 🖆 Hash Tag Design Considerations

Hash tags should group keys that must participate in the same atomic operation.

Avoid using one global hash tag for an entire application.

Overusing a single tag can concentrate traffic on one hash slot and create a hotspot.

# 🗁 MULTI vs WATCH vs Lua vs Redis Functions

| Feature | MULTI/EXEC | WATCH | Lua | Redis Functions |
| --- | --- | --- | --- | --- |
| Queue multiple commands | Yes | With MULTI | Not applicable | Not applicable |
| Conditional logic | Limited | Application-side | Yes | Yes |
| Detect concurrent changes | No | Yes | Atomic execution avoids interleaving | Atomic execution avoids interleaving |
| Application retries | Not inherently | Often needed | Usually not for internal conflicts | Usually not for internal conflicts |
| Server-side execution | No | No | Yes | Yes |
| Reusable server-side logic | No | No | Via script loading | Yes |
| Cluster key restrictions | Same slot | Same slot for transaction keys | Same slot for declared keys | Same slot for declared keys |

### 🖆 Practical Selection

Choose `MULTI` and `EXEC` for simple groups of unconditional commands.

Choose `WATCH` when application-side logic must use values read before committing an update.

Choose Lua when multiple reads, validations, and writes must happen atomically.

Choose Redis Functions when server-side business operations should be deployed and reused as named functions.

# 🗁 Production Best Practices

### 🖆 Design for Idempotency

Assume network failures can leave clients uncertain about whether an operation succeeded.

Use operation identifiers and durable result tracking where necessary.

### 🖆 Keep Atomic Operations Small

Long-running scripts and transactions block other Redis command execution while they run.

Keep scripts short and computationally bounded.

### 🖆 Validate Inputs

Validate numeric values, key existence, expected data types, and business constraints before modifying data.

Remember that Redis scripts do not automatically roll back earlier writes if a later command produces a runtime error.

### 🖆 Understand Connection State

`WATCH`, `MULTI`, and `EXEC` form a connection-scoped workflow.

Use a dedicated connection while a watched transaction is active.

### 🖆 Handle Uncertain Outcomes

A client timeout does not prove that Redis did not execute a command.

Design retry behavior around idempotency rather than blindly repeating mutations.

### 🖆 Consider Persistence and Durability

Atomic execution does not automatically guarantee survival across every failure scenario.

Choose persistence, replication, and acknowledgment settings according to the application's durability requirements.

### 🖆 Monitor Contention

Frequent optimistic transaction conflicts indicate contention.

Monitor retries and consider redesigning the data model or moving conditional logic into a short server-side operation.

### 🖆 Plan for Redis Cluster

Ensure all keys used by a multi-key transaction, script, or function belong to the same hash slot.

Use hash tags where atomic grouping is required.

# 🗁 Common Mistakes

* Using `MULTI` for a single atomic command.
* Assuming Redis transactions provide SQL-style rollback.
* Using `WATCH` without handling transaction conflicts.
* Performing external API calls inside a retryable workflow.
* Treating a Redis lock as a complete distributed coordination solution.
* Assuming idempotency keys guarantee exactly-once processing without durable state.
* Assuming a successful Redis transaction guarantees database consistency.
* Running long Lua scripts that block other clients.
* Forgetting Redis Cluster hash-slot restrictions.
* Assuming Redis replication replaces backups.
* Ignoring the possibility of duplicate event delivery.

# 🗁 Hands-on Practice

### 🖆 Exercise: Atomic Counter

Implement a page-view counter using `INCR`.

Then use `MULTI` and `EXEC` to update the counter and a last-viewed timestamp together.

Explain why the individual counter increment does not need a transaction.

### 🖆 Exercise: Inventory Reservation

Implement an inventory reservation using Lua.

Requirements:

* Reject invalid quantities.
* Reject missing inventory.
* Reject insufficient stock.
* Decrease stock only when valid.
* Return meaningful status codes.

### 🖆 Exercise: Idempotent Payment Request

Implement an operation key for a payment request.

Requirements:

* Generate a unique operation identifier.
* Prevent duplicate deductions.
* Store the operation result.
* Return the previous result on retries.
* Reject reuse of an identifier with different request parameters.

### 🖆 Exercise: Distributed Lock

Implement a basic Redis lock.

Requirements:

* Use `SET NX EX`.
* Generate a unique owner token.
* Release the lock using a token-checking Lua script.
* Test what happens when the lock expires before release.

### 🖆 Exercise: Fixed-Window Rate Limiter

Implement a rate limiter using Lua.

Requirements:

* Increment the request counter.
* Set expiration on the first request.
* Return the current request count.
* Reject requests beyond a configured limit.

### 🖆 Exercise: Reliable Background Jobs

Implement a basic queue with pending and processing lists.

Requirements:

* Add jobs to the pending list.
* Move jobs atomically into the processing list.
* Remove jobs after successful processing.
* Recover abandoned jobs.
* Make job processing idempotent.

### 🖆 Exercise: Transactional Outbox

Design a database-backed outbox workflow.

Requirements:

* Update an order.
* Insert an outbox event in the same database transaction.
* Publish events to Redis from a background worker.
* Track publication state.
* Handle duplicate delivery.

# 🗁 Knowledge Check

* When should you use `MULTI` and `EXEC`?
* Why does `WATCH` require application-side retry logic?
* When is Lua preferable to optimistic transactions?
* What does idempotency mean?
* Why is `SET NX EX` useful for lock acquisition?
* Why should lock release verify an owner token?
* How can Redis implement a fixed-window rate limiter?
* Why can a worker lose a job when using a simple List queue?
* How does `BLMOVE` improve a List-based queue?
* What problem does the transactional outbox solve?
* How does a saga coordinate multiple services?
* Why do Redis Cluster multi-key operations require keys in the same hash slot?
* What is the difference between atomic execution and durable execution?

# 🗁 Key Takeaways

* Redis offers several mechanisms for coordinating application operations.
* Use native atomic commands whenever possible.
* `MULTI` and `EXEC` group unconditional commands.
* `WATCH` provides optimistic concurrency control.
* Lua scripts and Redis Functions support atomic conditional business logic.
* Idempotency protects against duplicate requests and uncertain retries.
* Redis locks require ownership validation and careful lease management.
* Lists can implement basic queues, while Streams provide more advanced message-processing features.
* Transactional outbox and saga patterns help coordinate workflows across independent systems.
* Redis Cluster requires related multi-key operations to use the same hash slot.
* Atomicity, durability, and distributed consistency are separate concerns.

# 🗁 Further Reading

* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis MULTI](https://redis.io/docs/latest/commands/multi/)
* [Redis EXEC](https://redis.io/docs/latest/commands/exec/)
* [Redis WATCH](https://redis.io/docs/latest/commands/watch/)
* [Redis Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Redis Functions](https://redis.io/docs/latest/develop/programmability/functions-intro/)
* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Redis Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
* [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
* [Saga Pattern](https://microservices.io/patterns/data/saga.html)
