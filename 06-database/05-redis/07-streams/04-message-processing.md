# Redis Stream Message Processing

Redis Streams provides the foundation for building asynchronous message-processing systems.

Consumer groups allow multiple workers to share a workload, track delivered messages, acknowledge successful processing, and recover unfinished work.

However, building a reliable message-processing system requires more than reading and acknowledging entries.

Applications must also handle:

* Message delivery guarantees.
* Processing failures.
* Duplicate message delivery.
* Retries.
* Pending messages.
* Dead-letter queues.
* Idempotency.
* Consumer recovery.
* Message ordering.
* Concurrency and backpressure.

This document explores practical message-processing strategies using Redis Streams and consumer groups.

# 🗁 Understanding the Message Processing Lifecycle

A typical Redis Stream message-processing lifecycle looks like this:

```text
        Producer
           |
           v
      XADD Message
           |
           v
      Redis Stream
           |
           v
     Consumer Group
           |
           v
      XREADGROUP
           |
           v
      Pending Entry
           |
           v
      Process Message
           |
       +---+---+
       |       |
    Success  Failure
       |       |
       v       v
     XACK    Retry or
             Recovery
       |
       v
   Processing
   Completed
```

The important distinction is that Redis tracks message delivery separately from application-level processing.

When a consumer receives a message through `XREADGROUP`, Redis normally records it in the group's Pending Entries List.

After successful processing, the consumer acknowledges it with `XACK`.

If processing fails before acknowledgment, the message remains pending and can be inspected or recovered.

# 🗁 Message Delivery Guarantees

Redis Streams consumer groups provide message-delivery behavior that applications must understand when designing reliability.

### 🖆 At-Most-Once Processing

A message is delivered and processed without retrying failed work.

For example:

```text
Read Message
     |
     v
Process Message
     |
     v
Acknowledge
```

Using `NOACK` disables pending-entry tracking for newly delivered messages.

If a worker fails during processing, Redis does not retain that message in the Pending Entries List for recovery.

This approach can be appropriate when occasional message loss is acceptable.

### 🖆 At-Least-Once Processing

A message remains pending until it is acknowledged.

If a worker fails before acknowledgment, another worker can recover the pending message.

```text
Read Message
     |
     v
Process Message
     |
     v
Worker Failure?
     |
     v
Message Remains Pending
     |
     v
Another Worker Claims It
     |
     v
Process Again
     |
     v
Acknowledge
```

This approach improves reliability but can result in duplicate processing.

Redis Streams consumer groups are commonly used to implement at-least-once processing workflows.

### 🖆 Exactly-Once Business Effects

Exactly-once business effects are not automatically guaranteed by Redis Streams.

Consider this scenario:

* A worker processes an order.
* The database transaction succeeds.
* The worker crashes before executing `XACK`.
* Another worker claims the pending message.
* The same order is processed again.

Redis cannot determine whether the external database operation already succeeded.

Applications must use idempotency, transactional coordination, or other mechanisms to prevent duplicate business effects.

| Delivery model | Behavior | Main trade-off |
| --- | --- | --- |
| At-most-once | No automatic recovery of unacknowledged delivery | Possible message loss |
| At-least-once | Unacknowledged entries can be recovered | Possible duplicate processing |
| Exactly-once business effect | Duplicate effects are prevented through application design | Requires additional coordination |

# 🗁 Message Processing With Acknowledgments

Acknowledgment is an essential part of reliable consumer-group processing.

### 🖆 Basic Processing Example

```redis
XREADGROUP GROUP order-workers worker-1
    COUNT 5
    STREAMS orders:stream >
```

Redis delivers up to five new entries.

After successful processing:

```redis
XACK orders:stream order-workers 1000-0
```

The acknowledgment removes the entry from the group's Pending Entries List.

### 🖆 Acknowledge Multiple Messages

```redis
XACK orders:stream order-workers 1000-0 1001-0 1002-0
```

A worker can acknowledge multiple entries after successfully processing them.

Only acknowledge entries whose processing has completed successfully.

### 🖆 Inspect Unacknowledged Messages

```redis
XPENDING orders:stream order-workers
```

Inspect detailed pending-entry information:

```redis
XPENDING orders:stream order-workers - + 20
```

This helps identify messages that need investigation or recovery.

# 🗁 Handling Processing Failures

Message-processing failures can happen for many reasons:

* Database temporarily unavailable.
* External API timeout.
* Invalid message structure.
* Application exception.
* Network interruption.
* Worker process termination.
* Insufficient system resources.

A reliable worker should distinguish between temporary failures and permanent failures.

### 🖆 Transient Failures

Transient failures may succeed if processing is attempted again.

Examples:

* Temporary database outage.
* Network timeout.
* HTTP 503 response.
* Rate limiting.
* Temporary dependency failure.

These failures are candidates for retry.

### 🖆 Permanent Failures

Permanent failures are unlikely to succeed without changing the message or application behavior.

Examples:

* Missing required fields.
* Invalid event type.
* Unsupported schema version.
* Invalid business data.
* Impossible state transition.

These messages should be investigated or moved to a dead-letter stream rather than retried indefinitely.

### 🖆 Failure Handling Strategy

```text
             Receive Message
                    |
                    v
              Validate Data
                    |
             +------+------+
             |             |
           Valid         Invalid
             |             |
             v             v
          Process       Dead-Letter
             |           Stream
        +----+----+
        |         |
     Success    Failure
        |         |
        v         v
      XACK      Classify
                  |
             +----+----+
             |         |
          Transient  Permanent
             |         |
             v         v
           Retry    Dead-Letter
```

# 🗁 Retry Strategies

Retries allow workers to attempt failed processing again.

A retry mechanism should avoid repeatedly processing the same failing message without limits.

### 🖆 Immediate Retry

The worker attempts processing again immediately.

```text
Process
   |
 Failure
   |
Retry Immediately
   |
Process Again
```

This is simple but can increase pressure on an already unhealthy dependency.

Use it for failures that are likely to disappear immediately.

### 🖆 Delayed Retry

The worker waits before attempting another processing operation.

Example retry schedule:

| Attempt | Delay |
| --- | ---: |
| First retry | 1 second |
| Second retry | 2 seconds |
| Third retry | 4 seconds |
| Fourth retry | 8 seconds |
| Fifth retry | 16 seconds |

This is exponential backoff.

The delay can be calculated as:

\[
delay = \min(baseDelay \times 2^{attempt-1}, maxDelay)
\]

A random jitter can be added to prevent many workers from retrying simultaneously.

### 🖆 Maximum Retry Attempts

Set a retry limit to avoid infinite processing loops.

Example policy:

```text
Maximum attempts: 5

If processing succeeds:
    Acknowledge the original entry.

If processing fails and attempts remain:
    Schedule another attempt.

If all attempts fail:
    Move the message to a dead-letter stream.
```

Redis does not automatically implement a complete retry policy for consumer groups. The application must maintain retry metadata and coordinate retry scheduling.

### 🖆 Store Retry Metadata

One approach is to include retry information in a separate retry stream.

```redis
XADD orders:retry * \
    originalId 1000-0 \
    orderId 1001 \
    attempts 2 \
    nextAttemptAt 1763971200000 \
    reason "Database temporarily unavailable"
```

A scheduler or worker can inspect retry records and re-enqueue eligible work.

Avoid treating a normal Redis Stream as a time-based scheduler without implementing the scheduling logic.

# 🗁 Dead-Letter Queues

A Dead-Letter Queue (DLQ) stores messages that cannot be processed successfully after the configured retry policy.

With Redis Streams, a DLQ can be implemented as another stream.

Example:

```text
orders:stream
     |
     v
Consumer Group
     |
     v
Processing
     |
     v
Retry Limit Reached
     |
     v
orders:dead-letter
```

### 🖆 Create a Dead-Letter Stream

Append a failed message:

```redis
XADD orders:dead-letter * \
    originalStream orders:stream \
    originalId 1000-0 \
    orderId 1001 \
    reason "Invalid payment status" \
    attempts 5
```

The DLQ entry should preserve enough information to investigate the failure.

Useful metadata includes:

* Original stream name.
* Original stream entry ID.
* Business identifier.
* Original payload.
* Failure reason.
* Retry count.
* Failure timestamp.
* Application version.

### 🖆 Acknowledge the Original Entry

After successfully writing the message to the DLQ:

```redis
XACK orders:stream order-workers 1000-0
```

The application should coordinate these operations carefully.

Redis commands executed separately are not automatically atomic as a group.

If the DLQ write succeeds but acknowledgment fails, the original message may be delivered again and produce duplicate DLQ records.

Use an idempotent DLQ strategy or an appropriate Redis transaction or Lua script when atomic coordination is required.

### 🖆 Inspect Dead-Letter Messages

```redis
XRANGE orders:dead-letter - +
```

Count failed entries:

```redis
XLEN orders:dead-letter
```

### 🖆 Replay Dead-Letter Messages

After fixing the underlying issue, a failed message can be reintroduced into the original stream.

For example:

```redis
XADD orders:stream * \
    orderId 1001 \
    status retrying
```

In a real application, replay the original payload and preserve the relevant business identifiers and event metadata.

A replayed entry receives a new stream ID.

Keep the original entry ID in the payload when traceability matters.

# 🗁 Idempotent Message Processing

Idempotency ensures that processing the same message multiple times does not produce unintended duplicate business effects.

It is especially important with at-least-once delivery.

### 🖆 Example of a Non-Idempotent Operation

Suppose a payment event instructs the application to increase an account balance by 100.

```sql
UPDATE accounts
SET balance = balance + 100
WHERE id = 10;
```

If the same message is processed twice, the balance increases by 200.

### 🖆 Example of Idempotent Processing

Store processed event IDs in a database table with a unique constraint.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The application processes an event inside a database transaction:

```sql
BEGIN;

INSERT INTO processed_events (event_id)
VALUES ('event-1001')
ON CONFLICT DO NOTHING
RETURNING event_id;
```

If the insert succeeds, perform the business operation in the same transaction.

If the event ID already exists, skip the business operation.

```sql
UPDATE accounts
SET balance = balance + 100
WHERE id = 10;

COMMIT;
```

The application must check whether the `INSERT ... RETURNING` statement returned a row before performing the update.

Both the idempotency record and the business operation must commit or roll back together.

This prevents duplicate database effects when the same event is delivered again.

### 🖆 Use Business-Level Idempotency Keys

An event can contain a stable identifier:

```redis
XADD payments:stream * \
    eventId payment-event-1001 \
    paymentId payment-501 \
    amount 100 \
    currency USD
```

The application uses `eventId` to detect duplicate processing.

Do not rely on a Redis Stream ID alone as a business-level idempotency key because replaying an event creates a new stream entry with a different ID.

# 🗁 Recovering Abandoned Messages

A consumer may receive an entry and terminate before acknowledging it.

The entry remains pending.

Another consumer can recover it after it has remained idle for an appropriate period.

### 🖆 Inspect Pending Messages

```redis
XPENDING orders:stream order-workers
```

Inspect individual entries:

```redis
XPENDING orders:stream order-workers - + 10
```

### 🖆 Recover With XCLAIM

```redis
XCLAIM orders:stream order-workers worker-2 \
    60000 1000-0
```

This transfers the specified pending entry to `worker-2` if its idle time satisfies the minimum threshold.

### 🖆 Recover With XAUTOCLAIM

```redis
XAUTOCLAIM orders:stream order-workers worker-2 \
    60000 0-0 COUNT 10
```

`XAUTOCLAIM` scans pending entries and claims eligible entries.

Use its returned cursor to continue scanning.

### 🖆 Choose an Appropriate Idle Threshold

The minimum idle threshold should be longer than normal processing time.

For example:

```text
Typical processing time: 5 seconds
Expected maximum time: 20 seconds
Recovery idle threshold: 60 seconds
```

These are example values, not universal defaults.

If the threshold is too short, a second worker may claim an entry while the original worker is still processing it.

The application should also account for long-running tasks, network delays, and worker pauses.

# 🗁 Message Ordering

Redis Streams preserves the order of entries within a stream according to their IDs.

However, distributed processing can change the order in which business operations complete.

Consider:

```text
Entry 1 -> Worker A
Entry 2 -> Worker B
Entry 3 -> Worker C
```

If Worker C finishes first, the completion order may be:

```text
Entry 3
Entry 2
Entry 1
```

The stream's insertion order has not changed, but parallel processing has produced out-of-order completion.

### 🖆 When Ordering Matters

If events for the same entity must be processed sequentially, consider:

* Partitioning work by entity.
* Assigning related events to the same consumer.
* Using a single consumer for strictly ordered workflows.
* Implementing sequence-number validation.
* Rejecting or delaying events that arrive out of sequence.

### 🖆 Use Entity Identifiers

Include a business identifier in each event:

```redis
XADD orders:stream * \
    orderId 1001 \
    sequence 1 \
    eventType order.created
```

Subsequent events for the same order can increment the sequence number.

The application can use that sequence to detect missing or out-of-order events.

A consumer group does not automatically guarantee per-entity ordering across parallel consumers.

# 🗁 Batch Processing

Batch processing allows a consumer to retrieve multiple entries in one read operation.

Example:

```redis
XREADGROUP GROUP order-workers worker-1 \
    COUNT 100 \
    STREAMS orders:stream >
```

This requests up to 100 entries.

### 🖆 Benefits of Batching

* Fewer Redis network round trips.
* Better throughput for small processing operations.
* More efficient database bulk operations.
* Reduced per-message overhead.

### 🖆 Batch Processing Trade-offs

* Higher memory consumption.
* Longer acknowledgment delays.
* Larger pending-entry lists.
* More work affected by worker failures.
* Potentially uneven workload distribution.

Use a batch size appropriate for the application's processing capacity.

# 🗁 Concurrency and Backpressure

Concurrency allows a worker to process multiple messages simultaneously.

However, unlimited concurrency can overload the database, external APIs, or the worker itself.

### 🖆 Example Processing Capacity

Suppose a worker can process 20 messages concurrently.

A reasonable design might use:

```text
Maximum concurrent tasks: 20
Maximum batch size: 20
```

The application should not retrieve an unlimited number of entries and create an unbounded number of processing tasks.

### 🖆 Backpressure

Backpressure controls how quickly messages are consumed when downstream dependencies cannot keep up.

Useful strategies include:

* Limiting the number of in-flight messages.
* Reducing batch sizes.
* Limiting concurrent database operations.
* Pausing consumption during dependency outages.
* Monitoring pending-entry counts.
* Applying rate limits to external APIs.

### 🖆 Monitor Processing Lag

Important indicators include:

| Metric | Meaning |
| --- | --- |
| Stream length | Number of retained entries |
| Pending entries | Delivered but unacknowledged entries |
| Consumer count | Number of registered consumers |
| Last-delivered ID | Group delivery position |
| Consumer idle time | Time since consumer activity |
| Processing latency | Time required to complete a message |
| Retry count | Number of processing attempts |
| DLQ length | Number of failed messages |

`XINFO GROUPS` and `XINFO CONSUMERS` provide useful Redis metadata, while application-level metrics are needed for processing duration, success rate, and business outcomes.

# 🗁 Atomic Processing and Redis Transactions

Some message-processing operations involve multiple Redis commands.

For example:

1. Write a failed message to a dead-letter stream.
2. Acknowledge the original entry.

Executing these commands separately introduces a failure window.

Redis transactions can group Redis commands:

```redis
MULTI
XADD orders:dead-letter * originalId 1000-0 reason failed
XACK orders:stream order-workers 1000-0
EXEC
```

The transaction executes its queued commands together without interleaving commands from other clients.

However, Redis transactions do not provide rollback of commands that have already executed because another queued command encounters a runtime error.

For more complex conditional logic, Lua scripting or Redis Functions can provide server-side atomic execution.

External database operations still require their own transaction and idempotency design.

# 🗁 Node.js Reliable Message Processing Example

The following example demonstrates:

* Consumer-group creation.
* Message consumption.
* Basic validation.
* Idempotent database-processing placeholder.
* Acknowledgment after successful processing.
* Failed-message handling.
* Dead-letter stream publishing.

Install:

```bash
npm install redis
```

Implementation:

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", console.error);

await redis.connect();

const STREAM = "orders:stream";
const GROUP = "order-workers";
const DLQ = "orders:dead-letter";

const CONSUMER = `worker-${process.pid}`;

const MAX_RETRIES = 5;

try {
  await redis.xGroupCreate(
    STREAM,
    GROUP,
    "0",
    { MKSTREAM: true },
  );
} catch (error) {
  if (!error.message.includes("BUSYGROUP")) {
    throw error;
  }
}

async function processOrder(message) {
  const orderId = message.orderId;
  const status = message.status;

  if (!orderId || !status) {
    throw new Error("Invalid order event");
  }

  // Replace this placeholder with an idempotent
  // database transaction or business operation.

  console.log("Processing:", orderId, status);
}

async function moveToDeadLetter(entry, error) {
  await redis.xAdd(DLQ, "*", {
    originalStream: STREAM,
    originalId: entry.id,
    ...entry.message,
    reason: error.message,
    failedAt: new Date().toISOString(),
  });

  await redis.xAck(
    STREAM,
    GROUP,
    entry.id,
  );
}

async function consume() {
  while (true) {
    const results = await redis.xReadGroup(
      GROUP,
      CONSUMER,
      [
        {
          key: STREAM,
          id: ">",
        },
      ],
      {
        COUNT: 10,
        BLOCK: 5000,
      },
    );

    if (!results) {
      continue;
    }

    for (const stream of results) {
      for (const entry of stream.messages) {
        try {
          await processOrder(entry.message);

          await redis.xAck(
            STREAM,
            GROUP,
            entry.id,
          );
        } catch (error) {
          console.error(
            "Processing failed:",
            entry.id,
            error,
          );

          // This simplified example sends invalid
          // messages directly to the DLQ.
          //
          // Production retry handling should maintain
          // durable attempt metadata and delayed scheduling.

          await moveToDeadLetter(entry, error);
        }
      }
    }
  }
}

await consume();
```

This example illustrates the processing flow, but it is not a complete production retry system.

The DLQ write and original acknowledgment are separate commands. A crash between them can result in duplicate DLQ records.

A production implementation should use idempotent DLQ publishing or atomic Redis-side coordination and should distinguish transient failures from permanent failures.

# 🗁 Practical Lab: Build a Message Processing Pipeline

### 🖆 Create the Main Stream

```redis
XADD tasks:stream * taskId 1 type email
XADD tasks:stream * taskId 2 type report
XADD tasks:stream * taskId 3 type notification
XADD tasks:stream * taskId 4 type payment
```

### 🖆 Create a Consumer Group

```redis
XGROUP CREATE tasks:stream task-workers 0
```

### 🖆 Read Messages

```redis
XREADGROUP GROUP task-workers worker-1 \
    COUNT 2 STREAMS tasks:stream >
```

### 🖆 Simulate a Processing Failure

Do not acknowledge one of the received messages.

Inspect pending entries:

```redis
XPENDING tasks:stream task-workers
```

### 🖆 Recover the Pending Message

```redis
XAUTOCLAIM tasks:stream task-workers worker-2 \
    1000 0-0 COUNT 10
```

Use the returned entry IDs and cursor to inspect the recovery result.

### 🖆 Complete Processing

After successfully processing a recovered entry:

```redis
XACK tasks:stream task-workers <entry-id>
```

Replace `<entry-id>` with the actual ID returned by Redis.

### 🖆 Simulate a Dead-Letter Workflow

Append a failed task:

```redis
XADD tasks:dead-letter * \
    taskId 99 \
    type invalid-task \
    reason "Unsupported task type"
```

Inspect the DLQ:

```redis
XRANGE tasks:dead-letter - +
```

### 🖆 Inspect the Pipeline

```redis
XINFO GROUPS tasks:stream
XINFO CONSUMERS tasks:stream task-workers
XPENDING tasks:stream task-workers
XLEN tasks:dead-letter
```

# 🗁 Common Mistakes

### 🖆 Acknowledging Before Processing

Acknowledging a message before its business operation succeeds can cause unfinished work to disappear from pending-entry tracking.

Acknowledge after successful processing.

### 🖆 Assuming Redis Provides Exactly-Once Processing

Consumer groups provide pending-entry tracking and acknowledgment, not automatic exactly-once business effects.

Use idempotency keys and transactional business operations.

### 🖆 Retrying Forever

Infinite retries can consume resources and prevent healthy messages from progressing.

Set retry limits and use a DLQ.

### 🖆 Using an Idle Threshold That Is Too Short

An overly aggressive recovery threshold can cause another consumer to claim a message that is still being processed.

Choose thresholds based on real processing duration.

### 🖆 Ignoring Pending Entries

Pending entries can accumulate indefinitely when workers fail or forget to acknowledge messages.

Monitor pending counts and recovery activity.

### 🖆 Creating Unbounded Concurrency

Unlimited processing can overload downstream services.

Use bounded concurrency and backpressure.

### 🖆 Assuming Stream Order Means Completion Order

Parallel workers can complete messages in a different order from their insertion order.

Implement explicit ordering rules when business requirements demand them.

### 🖆 Ignoring DLQ Duplicates

A DLQ write followed by a separate acknowledgment can fail between the two operations.

Make DLQ publishing idempotent or coordinate the operations atomically.

# 🗁 Knowledge Check

* What is the difference between at-most-once and at-least-once delivery?
* Why does Redis Streams not automatically guarantee exactly-once business effects?
* Why should a consumer acknowledge a message after processing?
* What happens when a worker crashes before acknowledging an entry?
* What is exponential backoff?
* Why should retry attempts be limited?
* What is a Dead-Letter Queue?
* Which metadata should a DLQ entry preserve?
* How does idempotency prevent duplicate business effects?
* Why should an idempotency record and its business operation share a database transaction?
* What is the difference between `XCLAIM` and `XAUTOCLAIM`?
* Why must recovery thresholds account for normal processing time?
* How can multiple workers cause out-of-order completion?
* What is backpressure?
* Why should message-processing concurrency be bounded?
* How can Redis transactions help coordinate DLQ publishing and acknowledgment?

# 🗁 Key Takeaways

* Redis Streams consumer groups support reliable asynchronous message-processing workflows.
* At-least-once delivery allows pending entries to be recovered but can produce duplicate processing.
* Acknowledge messages only after successful processing.
* Use idempotency to protect business operations from duplicate delivery.
* Implement bounded retries with exponential backoff and jitter.
* Use a Dead-Letter Queue for messages that cannot be processed successfully.
* Recover abandoned messages using `XCLAIM` or `XAUTOCLAIM`.
* Monitor pending entries, consumer activity, processing latency, and retry counts.
* Use bounded concurrency and backpressure to protect downstream dependencies.
* Design ordering explicitly when parallel processing is involved.
* Coordinate multiple Redis operations carefully, especially when handling DLQ publishing and acknowledgment.

# 🗁 Further Reading

* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/)
* [Redis XACK](https://redis.io/docs/latest/commands/xack/)
* [Redis XPENDING](https://redis.io/docs/latest/commands/xpending/)
* [Redis XCLAIM](https://redis.io/docs/latest/commands/xclaim/)
* [Redis XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
