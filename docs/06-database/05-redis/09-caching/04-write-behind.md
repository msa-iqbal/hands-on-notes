# Redis Write-Behind Caching

Write-Behind is a caching strategy in which an application writes data to the cache first and persists the changes to the underlying database asynchronously.

It is also known as *Write-Back Caching*.

Unlike Write-Through, which waits for the database write to complete as part of the write workflow, Write-Behind allows the application to acknowledge a write before the database has necessarily been updated.

This can significantly reduce write latency and improve throughput, especially for workloads that generate frequent updates.

However, it introduces additional complexity around durability, retries, ordering, and data consistency.

# 🗁 Understanding Write-Behind

Consider an application that tracks product views.

Every time a user views a product, the application increments its view counter.

Updating the database for every individual view can generate substantial write traffic.

With Write-Behind, the application updates Redis immediately and persists accumulated changes to the database asynchronously.

```text
          Client Request
                 |
                 v
             Application
                 |
                 v
             Update Redis
                 |
                 v
           Return Response
                 |
                 v
          Background Worker
                 |
                 v
          Persist to Database
```

Redis temporarily holds changes that have not yet been persisted to the database.

The background worker is responsible for processing those changes.

Redis does not automatically implement this external database synchronization. The application must build the write queue, persistence worker, retry mechanism, and recovery strategy.

# 🗁 Write-Behind Workflow

Suppose a product initially has 100 views in the database.

A user views the product.

The application increments the Redis counter:

```redis
INCR product:501:views
```

Redis now contains:

```text
101
```

The application immediately returns a response without waiting for a database update.

Later, a background worker persists the new counter value.

```text
       Client
          |
          v
      Application
          |
          v
     Increment Redis
          |
          v
     Redis: 101 views
          |
          v
     Return Response
          |
          |
          v
    Background Worker
          |
          v
     Update Database
          |
          v
     Database: 101 views
```

The application can process many increments in Redis before writing an accumulated result to the database.

# 🗁 Write-Behind vs Write-Through

The most important difference is when the database is updated.

| Feature | Write-Through | Write-Behind |
| --- | --- | --- |
| Cache update | During write workflow | Immediately |
| Database update | Synchronous workflow | Asynchronous |
| Response latency | Includes database persistence | Can be lower |
| Database consistency | Updated before successful completion | Temporarily delayed |
| Data durability | Database write completed | Depends on durable buffering |
| Complexity | Moderate | High |
| Typical use | Frequently read data | High-volume write workloads |

Write-Through prioritizes synchronizing writes with the database.

Write-Behind prioritizes fast write acknowledgment and deferred persistence.

# 🗁 Write-Behind Architecture

A production-oriented Write-Behind architecture usually contains several components.

### 🖆 Application

Receives requests and performs immediate cache updates.

### 🖆 Redis

Stores the current cached values and potentially pending work.

### 🖆 Write Queue

Tracks changes that must be persisted.

### 🖆 Background Worker

Consumes pending changes and writes them to the database.

### 🖆 Database

Stores the durable application data.

```text
                 Application
                      |
                      v
                    Redis
                 +----+----+
                 |         |
                 v         v
              Cache    Pending Queue
                           |
                           v
                     Background Worker
                           |
                           v
                        Database
```

The cache and the pending queue have different responsibilities.

* Cache: provides fast access to current values.
* Pending queue: tracks changes awaiting persistence.

They may be implemented using different Redis data structures or separate messaging infrastructure.

# 🗁 Implementing Write-Behind With Redis

Consider a product view counter.

Instead of writing every increment directly to the database, the application:

* Increments a Redis counter.
* Records the product as requiring persistence.
* Returns immediately.
* Allows a worker to persist pending counters.

For this example, Redis Strings and Sets are used.

The Set stores unique product IDs that need to be flushed.

### 🖆 Redis Connection

Install the Redis client:

```bash
npm install redis
```

Create a connection:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

### 🖆 Increment a Product Counter

```javascript
async function incrementProductViews(productId) {
  const counterKey = `product:${productId}:views`;
  const pendingKey = "write-behind:pending-products";

  const transaction = redis.multi();

  transaction.incr(counterKey);
  transaction.sAdd(pendingKey, String(productId));

  const results = await transaction.exec();

  return results[0];
}
```

Usage:

```javascript
const views = await incrementProductViews(501);

console.log("Current views:", views);
```

The Redis transaction groups the counter increment and pending-product registration.

The application does not wait for the database write.

This example assumes the counter key is initialized consistently with the database's existing count.

### 🖆 Background Worker

A simple worker can retrieve pending product IDs and persist their current counters.

```javascript
async function flushProductViews() {
  const pendingKey = "write-behind:pending-products";

  const productIds = await redis.sMembers(pendingKey);

  for (const productId of productIds) {
    const counterKey = `product:${productId}:views`;

    const views = await redis.get(counterKey);

    if (views === null) {
      continue;
    }

    await db.product.update({
      where: {
        id: Number(productId),
      },
      data: {
        views: Number(views),
      },
    });

    await redis.sRem(pendingKey, productId);
  }
}
```

Run the worker periodically or from a dedicated background process.

However, this basic example is not safe for production.

A concurrent increment can happen while the worker is persisting the counter. The worker may remove the pending marker after a newer increment has occurred.

It also has no durable acknowledgment, lease, or recovery mechanism for worker crashes.

The next sections explain these problems and how to address them.

# 🗁 The Lost Update Problem

Consider the following sequence:

* Redis contains 100 views.
* A worker reads 100.
* Another request increments Redis to 101.
* The worker writes 100 to the database.
* The worker removes the pending marker.

The database now contains 100, while Redis contains 101.

Worse, the pending marker has been removed, so the new increment may never be persisted.

This is a lost update.

```text
Worker                 Redis              Database
  |                      |                    |
  | Read counter         |                    |
  |--------------------->|                    |
  |                      |                    |
  |                    100                    |
  |                      |                    |
  |                      |<--- Increment -----|
  |                      |                    |
  |                    101                    |
  |                      |                    |
  | Write 100            |                    |
  |------------------------------------------>|
  |                      |                    |
  | Remove pending       |                    |
  |--------------------->|                    |
  |                      |                    |
  |                  Pending lost             |
```

### 🖆 Safer Pending-Queue Handling

A safer design separates pending work from work currently being processed.

A common pattern is to atomically move an item from a pending queue into a processing queue.

```text
       Pending Queue
             |
             v
       Claim Work Item
             |
             v
      Processing Queue
             |
             v
       Persist Database
             |
             v
          Acknowledge
             |
             v
        Remove Item
```

If a worker crashes, unacknowledged processing items can be reclaimed.

Redis Streams provide consumer groups, pending-entry tracking, and acknowledgment mechanisms that help implement this workflow.

However, reliable processing still requires careful handling of retries, duplicates, and database transactions.

# 🗁 Write-Behind With Redis Streams

Redis Streams are useful when every individual write event must be processed.

Instead of storing only the latest counter value, the application records each increment as an event.

Example:

```redis
XADD product:view-events * productId 501 increment 1
```

Another request:

```redis
XADD product:view-events * productId 501 increment 1
```

The Stream contains two independent events.

A background worker consumes these events and persists them.

### 🖆 Create a Consumer Group

```redis
XGROUP CREATE product:view-events view-workers 0 MKSTREAM
```

The group can now distribute events among its consumers.

### 🖆 Read Events

```redis
XREADGROUP GROUP view-workers worker-1 \
  COUNT 10 BLOCK 5000 \
  STREAMS product:view-events >
```

The worker receives entries that have not previously been delivered to a consumer in this group.

### 🖆 Persist Events

Conceptual Node.js processing:

```javascript
async function processViewEvent(event) {
  const productId = Number(event.message.productId);
  const increment = Number(event.message.increment);

  await db.product.update({
    where: {
      id: productId,
    },
    data: {
      views: {
        increment,
      },
    },
  });
}
```

### 🖆 Acknowledge Events

After successful persistence:

```redis
XACK product:view-events view-workers 1730000000000-0
```

The actual event ID must be obtained from the delivered message.

If the database operation fails, do not acknowledge the event. It remains pending and can be recovered.

This pattern is useful when individual changes must be retained for processing.

# 🗁 Aggregated Writes vs Event-Based Writes

There are two common Write-Behind approaches.

### 🖆 Aggregated State

Store the latest value in Redis and periodically persist it.

Example:

```redis
SET product:501:views 1000
```

Advantages:

* Fewer database writes.
* Simple reads of the current aggregate.
* Useful for counters and metrics.

Disadvantages:

* Individual updates are not preserved.
* Concurrent flushes require careful coordination.
* Recovery must account for unpersisted state.

### 🖆 Event-Based Persistence

Store every change as a separate event.

Example:

```redis
XADD product:view-events * productId 501 increment 1
```

Advantages:

* Individual changes are preserved.
* Events can be retried.
* Consumer groups support distributed processing.
* Processing progress can be monitored.

Disadvantages:

* More storage consumption.
* More complex processing.
* Requires retention and acknowledgment management.
* Duplicate processing must be handled.

The choice depends on whether the application needs the latest aggregate value or a durable history of individual changes.

# 🗁 Handling Duplicate Processing

Background workers can crash after a database operation succeeds but before acknowledging the Redis message.

For example:

1. Worker reads a Stream entry.
2. Worker increments the database counter.
3. Worker crashes.
4. The Stream entry remains pending.
5. Another worker processes the same entry again.

The database counter is incremented twice.

This is why event processing must be idempotent.

### 🖆 Idempotency With Processed Event IDs

Create a database table to track processed events.

Example schema:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The worker can use a database transaction:

```javascript
async function processEvent(eventId, productId, increment) {
  await db.$transaction(async (tx) => {
    const existing = await tx.processedEvent.findUnique({
      where: {
        eventId,
      },
    });

    if (existing) {
      return;
    }

    await tx.product.update({
      where: {
        id: productId,
      },
      data: {
        views: {
          increment,
        },
      },
    });

    await tx.processedEvent.create({
      data: {
        eventId,
      },
    });
  });
}
```

The event record and business update are committed together.

A unique constraint on `event_id` prevents duplicate event registration.

In a production implementation, concurrent attempts must also handle unique-constraint conflicts correctly.

This approach makes repeated delivery safe at the database-processing boundary.

# 🗁 Write Ordering

When multiple updates affect the same record, processing order may matter.

Suppose two events arrive:

```text
Event A: Set price = 60
Event B: Set price = 70
```

If Event B is processed first and Event A afterward, the database ends with the older value.

Possible solutions include:

* Process events for the same entity sequentially.
* Include monotonically increasing versions.
* Reject events older than the stored version.
* Use conditional database updates.
* Partition work by entity identifier.

For example, an update can include a version:

```json
{
  "productId": 501,
  "price": 70,
  "version": 11
}
```

The database update should only apply when the incoming version is newer than the stored version.

# 🗁 Write-Behind Durability

Write-Behind introduces a critical question:

What happens if Redis loses data before the background worker persists it?

Consider:

```text
       Application
            |
            v
       Write to Redis
            |
            v
       Return Success
            |
            v
       Redis Failure
            |
            v
       Pending Changes Lost
            |
            v
       Database Never Updated
```

The application acknowledged a write that had not yet reached durable database storage.

Redis persistence can reduce this risk, but it does not automatically provide a complete end-to-end durability guarantee.

### 🖆 Redis Persistence

Redis supports:

* RDB snapshots.
* Append Only File (AOF).
* Combined RDB and AOF persistence.

AOF configured with `appendfsync everysec` can still lose recent writes in some failure scenarios.

For workloads where losing acknowledged updates is unacceptable, evaluate the complete durability design rather than relying on a persistence setting alone.

### 🖆 Durable Message Storage

For critical business updates, consider a durable messaging system or a database-backed outbox.

The system should define:

* When a write is considered accepted.
* Where pending changes are durably stored.
* How failed events are retried.
* How duplicate processing is prevented.
* How unprocessed work is recovered.
* How data is reconciled after failures.

# 🗁 Monitoring Write-Behind

Write-Behind requires monitoring both Redis and the background processing system.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Pending event count | Measures queued work |
| Oldest pending event age | Detects processing delays |
| Worker throughput | Measures persistence capacity |
| Processing latency | Measures time to database persistence |
| Retry count | Identifies repeated failures |
| Failed event count | Tracks processing errors |
| Redis memory usage | Detects queue growth |
| Database write latency | Measures persistence performance |
| Consumer lag | Identifies workers falling behind |

A growing queue can indicate that the database cannot process changes as quickly as the application generates them.

If the backlog grows continuously, increasing Redis capacity alone will not solve the underlying throughput problem.

# 🗁 When to Use Write-Behind

Write-Behind is useful when:

* Write throughput is high.
* Database writes are expensive.
* Small persistence delays are acceptable.
* Multiple updates can be aggregated.
* Background processing is available.
* The system can tolerate or mitigate eventual consistency.

Common use cases include:

* Page-view counters.
* Click tracking.
* Analytics events.
* Usage statistics.
* Telemetry ingestion.
* Non-critical activity metrics.
* High-volume aggregate updates.

It is generally less suitable for operations where the user expects an immediate, durable database commit.

Examples include:

* Financial transactions.
* Account balance updates.
* Inventory reservations.
* Critical order state transitions.
* Payment processing.

These operations need stronger durability and consistency guarantees.

# 🗁 Advantages of Write-Behind

### 🖆 Lower Write Latency

The application can acknowledge a write without waiting for database persistence.

### 🖆 Higher Write Throughput

Multiple updates can be aggregated before reaching the database.

### 🖆 Reduced Database Load

The application can batch writes and reduce repeated database operations.

### 🖆 Asynchronous Processing

Background workers can process updates independently of request handling.

### 🖆 Flexible Scaling

Workers can be scaled according to the volume of pending changes.

# 🗁 Disadvantages of Write-Behind

### 🖆 Eventual Consistency

The database may temporarily contain older data than Redis.

### 🖆 Data-Loss Risk

Unpersisted changes can be lost if the pending data is not durably stored.

### 🖆 Complex Failure Recovery

Workers must recover unacknowledged work and handle partial failures.

### 🖆 Duplicate Processing

Retries can cause the same event to be processed more than once.

### 🖆 Ordering Challenges

Concurrent workers can process updates out of order.

### 🖆 Queue Management

The system needs monitoring, backpressure, retention, and retry policies.

# 🗁 Best Practices

### 🖆 Define Durability Requirements

Decide whether acknowledged writes may be lost and what recovery guarantees are required.

### 🖆 Use Durable Queues for Important Events

Do not rely solely on an in-memory cache for critical pending work.

### 🖆 Make Workers Idempotent

A retry must not apply the same business update twice.

### 🖆 Track Processing State

Use acknowledgments, pending-entry inspection, and recovery mechanisms.

### 🖆 Control Event Ordering

Partition processing by entity or use version-based conditional updates.

### 🖆 Implement Retry Policies

Use bounded retries, exponential backoff, and a dead-letter strategy for permanently failing events.

### 🖆 Apply Backpressure

Prevent unbounded queue growth when database persistence falls behind.

### 🖆 Monitor Queue Age

The oldest pending event is often more informative than queue length alone.

### 🖆 Plan for Reconciliation

Provide a way to compare Redis aggregates against durable database records and repair discrepancies.

### 🖆 Keep Critical Transactions Synchronous

Do not use asynchronous persistence where the application must guarantee that a business operation is durably committed before acknowledging success.

# 🗁 Hands-on Practice

### 🖆 Exercise: Product View Counter

Create a Write-Behind counter.

Requirements:

* Increment a Redis counter.
* Register the product as pending.
* Return the updated count.
* Persist pending counters through a worker.

### 🖆 Exercise: Redis Streams Worker

Create a Stream-based event-processing system.

Requirements:

* Publish product view events.
* Create a consumer group.
* Read events with `XREADGROUP`.
* Persist each event to the database.
* Acknowledge successful processing with `XACK`.

### 🖆 Exercise: Duplicate Event Processing

Simulate a worker crash after database persistence but before acknowledgment.

Requirements:

* Recover the pending event.
* Process it again.
* Implement event-ID-based idempotency.
* Verify that the database count is incremented only once.

### 🖆 Exercise: Concurrent Updates

Publish multiple events for the same product.

Requirements:

* Process events with multiple workers.
* Observe ordering problems.
* Introduce entity-based partitioning or version checks.
* Verify the final database state.

### 🖆 Exercise: Failure Recovery

Simulate Redis and database failures.

Requirements:

* Track pending work.
* Retry failed operations.
* Inspect consumer pending entries.
* Recover unacknowledged messages.
* Design a reconciliation procedure.

### 🖆 Exercise: Performance Comparison

Compare direct database writes with Write-Behind.

Measure:

* Request latency.
* Database write count.
* Worker throughput.
* Queue size.
* Persistence delay.
* Memory consumption.

# 🗁 Knowledge Check

* What is Write-Behind caching?
* Why is it also called Write-Back caching?
* How does it differ from Write-Through?
* Why can Write-Behind reduce write latency?
* What is eventual consistency?
* What is a lost update?
* Why is a pending queue necessary?
* How can Redis Streams support background persistence?
* Why must processed events be acknowledged?
* What happens when a worker crashes before acknowledging an event?
* Why is idempotency important?
* How can version numbers prevent out-of-order updates?
* Why does Redis persistence not automatically guarantee end-to-end durability?
* What is the Transactional Outbox pattern?
* When should Write-Behind not be used?

# 🗁 Key Takeaways

* Write-Behind updates the cache immediately and persists changes asynchronously.
* It is also known as Write-Back caching.
* It can reduce write latency and database load.
* Redis can store cached state and pending work.
* Background workers perform database persistence.
* Redis Streams provide useful consumer-group and acknowledgment mechanisms.
* Duplicate processing, ordering, and lost updates must be handled.
* Idempotency is essential for safe retries.
* Durability must be designed explicitly.
* Write-Behind is best suited to workloads that tolerate delayed persistence.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis XADD](https://redis.io/docs/latest/commands/xadd/)
* [Redis XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/)
* [Redis XACK](https://redis.io/docs/latest/commands/xack/)
* [Redis XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
