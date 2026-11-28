# Redis Stream Patterns

Redis Streams can be used to implement several application-level messaging and event-processing patterns.

These patterns combine stream commands, consumer groups, acknowledgments, retention policies, and application logic to solve common distributed-system problems.

Understanding these patterns helps developers design scalable and maintainable asynchronous architectures.

This document covers:

* Event-driven architecture.
* Producer-consumer architecture.
* Work queues.
* Fan-out processing.
* Event sourcing.
* Delayed message processing.
* Retry and dead-letter patterns.
* Real-time data pipelines.
* Stream partitioning.
* Event replay.
* Database change propagation.
* Microservices communication.

# 🗁 Producer-Consumer Pattern

The Producer-Consumer pattern separates message creation from message processing.

A producer publishes messages to a Redis Stream, while one or more consumers process them independently.

<text weight="medium" size="sm">Architecture</text>

```text
       Producer
           |
           | XADD
           v
      Redis Stream
           |
           | XREADGROUP
           v
      Consumer Group
           |
      +----+----+
      |         |
      v         v
   Worker A  Worker B
      |         |
      v         v
   Process   Process
      |         |
      +----+----+
           |
           v
          XACK
```

### 🖆 Example: Background Job Processing

A web application receives a request to generate a report.

Instead of generating the report during the HTTP request, the application publishes a task:

```redis
XADD reports:stream * \
    reportId 501 \
    userId 1001 \
    type monthly-sales
```

A background worker reads the task:

```redis
XREADGROUP GROUP report-workers worker-1 \
    COUNT 10 STREAMS reports:stream >
```

After generating the report, the worker acknowledges the entry:

```redis
XACK reports:stream report-workers <entry-id>
```

### 🖆 Benefits

* Producers do not need to wait for consumers.
* Processing can happen asynchronously.
* Multiple workers can share the workload.
* Workers can scale independently.
* Pending entries support recovery after failures.

### 🖆 Suitable Use Cases

* Email delivery.
* PDF generation.
* Image processing.
* Background imports.
* Data synchronization.
* Notification processing.

# 🗁 Work Queue Pattern

A work queue distributes jobs among multiple workers.

Each job is represented by a stream entry, and a consumer group distributes new entries among its consumers.

```text
                 Job Producer
                      |
                      v
                 jobs:stream
                      |
                      v
                 job-workers
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Worker 1    Worker 2    Worker 3
          |           |           |
          v           v           v
        Process     Process     Process
          |           |           |
          +-----------+-----------+
                      |
                      v
                     XACK
```

### 🖆 Publish Jobs

```redis
XADD jobs:stream * \
    jobId 101 \
    type resize-image \
    imageId img-501
```

```redis
XADD jobs:stream * \
    jobId 102 \
    type generate-report \
    reportId report-100
```

### 🖆 Create the Worker Group

```redis
XGROUP CREATE jobs:stream job-workers 0 MKSTREAM
```

### 🖆 Consume Jobs

```redis
XREADGROUP GROUP job-workers worker-1 \
    COUNT 5 BLOCK 5000 \
    STREAMS jobs:stream >
```

### 🖆 Acknowledge Completed Jobs

```redis
XACK jobs:stream job-workers <entry-id>
```

### 🖆 Design Considerations

A production work queue should include:

* Unique job identifiers.
* Message validation.
* Idempotent processing.
* Retry limits.
* Dead-letter handling.
* Consumer recovery.
* Bounded concurrency.
* Job status tracking.

Redis Streams stores the messages, but application-level job lifecycle management remains the application's responsibility.

# 🗁 Fan-Out Pattern

Fan-out allows multiple independent processing systems to receive the same events.

With Redis Streams, this can be implemented using multiple consumer groups on one stream.

Each group maintains its own delivery position and pending-entry state.

```text
                   events:stream
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
        notification  analytics   audit
           group       group      group
             |           |           |
             v           v           v
         Workers     Workers      Workers
```

### 🖆 Create Independent Consumer Groups

```redis
XGROUP CREATE events:stream notification-group 0 MKSTREAM
```

```redis
XGROUP CREATE events:stream analytics-group 0
```

```redis
XGROUP CREATE events:stream audit-group 0
```

Each group can process the same stream entries independently.

### 🖆 Publish an Event

```redis
XADD events:stream * \
    eventId evt-1001 \
    type user.registered \
    userId 501
```

### 🖆 Consume From Different Groups

Notification service:

```redis
XREADGROUP GROUP notification-group notification-worker \
    STREAMS events:stream >
```

Analytics service:

```redis
XREADGROUP GROUP analytics-group analytics-worker \
    STREAMS events:stream >
```

Audit service:

```redis
XREADGROUP GROUP audit-group audit-worker \
    STREAMS events:stream >
```

Each group receives its own delivery of the event.

### 🖆 Important Considerations

* Every consumer group maintains independent progress.
* Acknowledgment in one group does not acknowledge an entry for another group.
* Each group needs its own failure-recovery strategy.
* Retention policies must account for all groups that need historical entries.
* Creating a group with `$` starts at the current end rather than replaying historical entries.

Fan-out is useful when several services need to react to the same business event.

# 🗁 Event-Driven Architecture

Event-driven architecture uses events to communicate changes between application components.

An event describes something that has already happened.

Examples:

* `user.registered`
* `order.created`
* `order.paid`
* `payment.failed`
* `inventory.updated`
* `shipment.dispatched`

Redis Streams can serve as an event transport between services.

```text
              E-Commerce Application
                       |
                       v
                 events:stream
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Inventory    Notification  Analytics
       Service       Service      Service
```

### 🖆 Publish Business Events

```redis
XADD events:stream * \
    eventId evt-2001 \
    eventType order.created \
    orderId 1001 \
    userId 501 \
    occurredAt 2026-11-24T10:30:00Z
```

### 🖆 Define an Event Structure

A well-designed event should contain:

| Field | Purpose |
| --- | --- |
| `eventId` | Unique event identifier |
| `eventType` | Type of business event |
| `aggregateId` | Related business entity |
| `occurredAt` | Event occurrence timestamp |
| `version` | Event schema version |
| `payload` | Event-specific information |

Example logical event:

```json
{
  "eventId": "evt-2001",
  "eventType": "order.created",
  "aggregateId": "order-1001",
  "occurredAt": "2026-11-24T10:30:00Z",
  "version": 1,
  "payload": {
    "userId": 501,
    "total": 250.75
  }
}
```

Redis Stream fields are strings, so structured payloads can be serialized as JSON.

### 🖆 Advantages

* Loose coupling between services.
* Independent processing.
* Easier asynchronous workflows.
* Multiple consumers for different business purposes.
* Better separation of business responsibilities.

### 🖆 Design Considerations

Use stable event identifiers, version event schemas, and make consumers idempotent.

Also distinguish business events from commands:

* An event states that something happened.
* A command requests that something happen.

# 🗁 Event Sourcing Pattern

Event sourcing stores changes as a sequence of events rather than storing only the latest state.

Instead of directly storing an order's current status, an application records events describing how that order changed.

Example:

```text
Order Created
      |
      v
Payment Completed
      |
      v
Order Confirmed
      |
      v
Order Shipped
      |
      v
Order Delivered
```

A Redis Stream can store these events.

### 🖆 Append Events

```redis
XADD orders:events * \
    orderId 1001 \
    eventType OrderCreated \
    total 250.75
```

```redis
XADD orders:events * \
    orderId 1001 \
    eventType PaymentCompleted \
    paymentId pay-501
```

```redis
XADD orders:events * \
    orderId 1001 \
    eventType OrderShipped \
    trackingId track-1001
```

### 🖆 Reconstruct State

A consumer can read the events and build the current order state.

For example:

```javascript
const order = {
  id: 1001,
  status: "pending",
  paid: false,
  shipped: false,
};

function applyEvent(order, event) {
  switch (event.eventType) {
    case "OrderCreated":
      order.status = "created";
      break;

    case "PaymentCompleted":
      order.paid = true;
      order.status = "paid";
      break;

    case "OrderShipped":
      order.shipped = true;
      order.status = "shipped";
      break;
  }

  return order;
}
```

The actual application would deserialize stream fields and apply events in the correct order.

### 🖆 Snapshotting

Rebuilding state from a large event history can become expensive.

A snapshot stores the state at a particular event position.

```text
Events:
E1 -> E2 -> E3 -> E4 -> E5 -> E6

Snapshot after E4:
                 |
                 v
              Snapshot

Recovery:
Snapshot + E5 + E6
```

Snapshots reduce the number of events required to rebuild current state.

### 🖆 Important Limitations

Redis Streams can be used as an event log, but a production event-sourcing architecture needs careful design around:

* Durable persistence.
* Backup and recovery.
* Event schema evolution.
* Event retention.
* Idempotent projections.
* Snapshot consistency.
* Replay and migration.
* Ordering guarantees.

Trimming events that are needed to reconstruct state can break the event-sourcing model.

For long-lived authoritative event histories, a dedicated durable event store may be more appropriate.

# 🗁 Delayed Message Processing Pattern

Sometimes a message should not be processed immediately.

Examples:

* Send a reminder after 30 minutes.
* Retry a failed payment later.
* Schedule an email.
* Process a subscription renewal.
* Execute a task at a specified time.

Redis Streams does not provide a built-in delayed-delivery scheduler.

A delayed-message architecture can be implemented using a sorted set as a scheduling index and a stream as the processing queue.

```text
             Producer
                 |
                 v
          Scheduled Tasks
             (Sorted Set)
                 |
                 v
          Scheduling Worker
                 |
                 v
           Due Task Check
                 |
                 v
            XADD Stream
                 |
                 v
          Consumer Group
```

### 🖆 Schedule a Task

Store a task with its execution timestamp as the sorted-set score.

```redis
ZADD scheduled:tasks 1795528800000 task-501
```

The score represents the scheduled Unix timestamp in milliseconds.

Store the associated task payload separately:

```redis
HSET task:501 \
    type send-reminder \
    userId 1001 \
    message "Your appointment is approaching"
```

### 🖆 Find Due Tasks

A scheduling worker can query:

```redis
ZRANGEBYSCORE scheduled:tasks - 1795528800000 LIMIT 0 100
```

For newer command syntax, use:

```redis
ZRANGE scheduled:tasks - 1795528800000 BYSCORE LIMIT 0 100
```

The worker finds tasks whose scheduled timestamp is less than or equal to the current time.

### 🖆 Publish Due Tasks

After safely claiming a due task, the scheduler can publish it:

```redis
XADD reminders:stream * \
    taskId task-501 \
    type send-reminder
```

The consumer group then processes the task.

### 🖆 Important Considerations

The scheduler must coordinate task claiming, stream publishing, and removal from the scheduling index.

Otherwise, a crash between operations can cause missing or duplicate jobs.

Use atomic Redis-side coordination, idempotency keys, or a durable scheduling design.

Do not use stream IDs or TTL expiration as substitutes for an actual scheduling mechanism.

# 🗁 Retry and Dead-Letter Pattern

Retry and dead-letter handling allow applications to manage messages that cannot be processed successfully.

```text
            Main Stream
                 |
                 v
             Consumer
                 |
                 v
             Process
                 |
            +----+----+
            |         |
         Success    Failure
            |         |
            v         v
           XACK     Retry Policy
                       |
                  +----+----+
                  |         |
               Retry     Exhausted
                  |         |
                  v         v
             Retry Queue    DLQ
```

### 🖆 Separate Retry Streams

An application can use different streams for different retry delays:

```text
orders:stream
orders:retry:short
orders:retry:long
orders:dead-letter
```

For example:

| Stream | Purpose |
| --- | --- |
| `orders:stream` | Normal processing |
| `orders:retry:short` | Short retry delays |
| `orders:retry:long` | Longer retry delays |
| `orders:dead-letter` | Permanently failed messages |

A scheduler moves eligible retry messages back to the main stream.

### 🖆 Retry Metadata

Include:

* Original event ID.
* Business identifier.
* Retry count.
* Last error.
* Next retry timestamp.
* Original payload.

This allows workers to make consistent retry decisions.

# 🗁 Database Change Propagation Pattern

Applications frequently need to publish events when database records change.

For example:

```text
        PostgreSQL
             |
             v
        New Order
             |
             v
       Event Publisher
             |
             v
       Redis Stream
             |
       +-----+-----+
       |           |
       v           v
    Search      Analytics
    Service      Service
```

A straightforward implementation might:

1. Insert an order into PostgreSQL.
2. Publish an event to Redis Streams.
3. Allow other services to consume the event.

However, this introduces a dual-write problem.

### 🖆 Understanding the Dual-Write Problem

Consider:

```text
Database Transaction
        |
        v
Order Inserted
        |
        v
Database Commit
        |
        v
Redis XADD
```

If the database commit succeeds but Redis publication fails, the order exists without its event being published.

The opposite ordering can also create inconsistencies.

### 🖆 Transactional Outbox Pattern

A common solution is the transactional outbox.

Store the business record and an outbox event in the same database transaction.

```sql
BEGIN;

INSERT INTO orders (id, status, total)
VALUES (1001, 'created', 250.75);

INSERT INTO outbox_events (
    event_id,
    event_type,
    aggregate_id,
    payload
)
VALUES (
    'evt-1001',
    'order.created',
    '1001',
    '{"orderId":1001,"total":250.75}'
);

COMMIT;
```

A separate publisher reads unpublished outbox records and writes them to Redis Streams.

After successful publication, the publisher marks the outbox record as published.

The publisher must be idempotent because it can crash after publishing but before updating the outbox record.

This pattern prevents database changes from being committed without a corresponding durable publication record.

# 🗁 Real-Time Data Pipeline Pattern

Redis Streams can connect data producers with multiple processing stages.

Example:

```text
             Data Sources
                  |
                  v
             raw:stream
                  |
                  v
             Validation
                  |
                  v
          validated:stream
                  |
                  v
            Transformation
                  |
                  v
          processed:stream
                  |
             +----+----+
             |         |
             v         v
         Analytics   Storage
```

### 🖆 Example: IoT Sensor Data

Publish sensor readings:

```redis
XADD sensors:raw * \
    sensorId sensor-101 \
    temperature 28.5 \
    humidity 65
```

A validation worker checks the data and publishes valid readings:

```redis
XADD sensors:validated * \
    sensorId sensor-101 \
    temperature 28.5 \
    humidity 65
```

A transformation worker can calculate additional metrics and publish processed results.

### 🖆 Benefits

* Independent processing stages.
* Asynchronous communication.
* Multiple downstream consumers.
* Temporary buffering between stages.
* Easier isolation of processing responsibilities.

### 🖆 Operational Considerations

Monitor:

* Stream growth.
* Consumer-group lag.
* Pending entries.
* Processing throughput.
* Memory consumption.
* Retention policies.

A pipeline with multiple streams needs clear ownership and failure-recovery rules for every stage.

# 🗁 Stream Partitioning Pattern

A single stream can become a processing bottleneck when message volume grows significantly.

Partitioning distributes messages across multiple streams.

Example:

```text
                 Producer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       shard:0   shard:1   shard:2
          |         |         |
          v         v         v
       Workers   Workers   Workers
```

### 🖆 Partition by Entity ID

A producer can calculate a partition using a hash of the business identifier.

```javascript
function getPartition(orderId, partitionCount) {
  let hash = 0;

  for (const char of String(orderId)) {
    hash = (hash * 31 + char.charCodeAt(0)) >>> 0;
  }

  return hash % partitionCount;
}

const partition = getPartition(1001, 3);

console.log(partition);
```

The producer publishes to the corresponding stream:

```javascript
const stream = `orders:stream:${partition}`;

await redis.xAdd(stream, "*", {
  orderId: "1001",
  status: "created",
});
```

### 🖆 Benefits

* Higher potential processing throughput.
* Workload distribution.
* Independent consumer groups per partition.
* Better isolation between workloads.

### 🖆 Trade-offs

* More streams and consumer groups to manage.
* More complex monitoring.
* Partition rebalancing considerations.
* Cross-partition ordering is not automatic.
* Changing the partition count can change entity-to-partition mapping.

Partition by a stable entity key when events for the same entity need to remain together.

# 🗁 Event Replay Pattern

Event replay allows applications to process previously stored events again.

This is useful for:

* Rebuilding projections.
* Recalculating analytics.
* Recovering derived application state.
* Testing updated event handlers.
* Reprocessing data after a bug fix.

### 🖆 Replay From the Beginning

Create a new consumer group starting at `0`:

```redis
XGROUP CREATE events:stream analytics-v2 0
```

The new group can process retained historical entries independently.

### 🖆 Replay From the Current End

```redis
XGROUP CREATE events:stream live-analytics $
```

This group processes only entries added after its creation.

### 🖆 Replay Considerations

* Historical entries must still exist.
* The new consumer should be idempotent.
* Replaying events must not repeat external business effects unintentionally.
* Event schemas may have changed.
* Stream retention must be sufficient for the replay requirement.

A consumer group cannot replay entries that have already been removed from the stream.

# 🗁 Stream Pattern Comparison

| Pattern | Main purpose | Typical use |
| --- | --- | --- |
| Producer-consumer | Separate publishing and processing | Background jobs |
| Work queue | Distribute work across workers | Image processing |
| Fan-out | Deliver events to independent groups | Microservices |
| Event-driven | Communicate business events | Order workflows |
| Event sourcing | Reconstruct state from events | Order history |
| Delayed processing | Schedule future work | Reminders |
| Retry and DLQ | Handle failed messages | Payment processing |
| Data pipeline | Connect processing stages | IoT ingestion |
| Partitioning | Distribute high-volume workloads | Large event systems |
| Event replay | Reprocess retained history | Analytics rebuilds |
| Transactional outbox | Reliably publish database changes | Database integration |

# 🗁 Practical Project: Build an Order Processing System

Build a small asynchronous order-processing architecture using Redis Streams and Node.js.

### 🖆 Architecture

```text
                 API Application
                       |
                       v
                  PostgreSQL
                       |
                       v
                 Outbox Publisher
                       |
                       v
                 orders:stream
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Payment   Inventory Notification
          Workers    Workers    Workers
             |         |         |
             v         v         v
          Payment   Inventory   Email
          Service   Service     Service
             |         |         |
             +---------+---------+
                       |
                       v
                    Results
```

### 🖆 Suggested Streams

```text
orders:stream
payments:stream
inventory:stream
notifications:stream
orders:dead-letter
```

### 🖆 Suggested Consumer Groups

```text
orders:stream
    |
    +-- payment-workers
    +-- inventory-workers
    +-- notification-workers
```

Each group handles its own business responsibility.

### 🖆 Implementation Requirements

* Publish events with `XADD`.
* Use consumer groups for independent processing.
* Implement unique event IDs.
* Track pending entries.
* Acknowledge successful messages.
* Implement idempotent database operations.
* Add retry policies.
* Add a dead-letter stream.
* Recover abandoned messages.
* Monitor processing failures.
* Implement graceful worker shutdown.

### 🖆 Suggested Project Structure

```text
redis-stream-order-system/
├── src/
│   ├── config/
│   │   └── redis.js
│   ├── producers/
│   │   └── order-producer.js
│   ├── workers/
│   │   ├── payment-worker.js
│   │   ├── inventory-worker.js
│   │   └── notification-worker.js
│   ├── services/
│   │   ├── payment-service.js
│   │   ├── inventory-service.js
│   │   └── notification-service.js
│   ├── messaging/
│   │   ├── consumer.js
│   │   ├── retry.js
│   │   └── dead-letter.js
│   └── index.js
├── package.json
└── README.md
```

# 🗁 Best Practices

### 🖆 Design Clear Event Schemas

Use consistent event names, stable identifiers, timestamps, and schema versions.

### 🖆 Use Consumer Groups for Shared Workloads

Use multiple consumer groups when independent applications need their own delivery progress.

### 🖆 Make Consumers Idempotent

Assume that an event can be delivered more than once.

### 🖆 Implement Explicit Retry Policies

Use bounded retries, backoff, jitter, and dead-letter handling.

### 🖆 Monitor Consumer Health

Track pending entries, consumer activity, processing latency, and failure rates.

### 🖆 Control Stream Retention

Avoid unbounded growth, but do not trim entries before required consumers have finished processing them.

### 🖆 Use Transactional Outbox for Database Integration

Avoid unreliable dual writes between a relational database and Redis.

### 🖆 Partition Only When Necessary

Start with a manageable number of streams and introduce partitioning when workload requirements justify the additional complexity.

### 🖆 Separate Business Events From Internal Messages

Use clear event contracts so different services can evolve independently.

# 🗁 Common Mistakes

* Using Pub/Sub when durable message processing is required.
* Assuming consumer groups automatically provide exactly-once processing.
* Acknowledging messages before business operations finish.
* Retrying failed messages indefinitely.
* Ignoring pending-entry recovery.
* Creating duplicate business effects because consumers are not idempotent.
* Using `$` when historical entries must be replayed.
* Trimming streams without considering consumer requirements.
* Assuming parallel consumers preserve completion order.
* Publishing database events outside the database transaction without a recovery mechanism.
* Treating Redis Streams as a replacement for a dedicated long-term event store without evaluating durability and retention requirements.

# 🗁 Knowledge Check

* How does the Producer-Consumer pattern work?
* How can consumer groups implement a work queue?
* How does fan-out work with multiple consumer groups?
* What is the difference between a business event and a command?
* How can Redis Streams support event sourcing?
* Why are snapshots useful in event-sourcing systems?
* Does Redis Streams provide built-in delayed message delivery?
* How can a sorted set support delayed message scheduling?
* What is a Dead-Letter Queue?
* How does the transactional outbox pattern prevent dual-write inconsistencies?
* Why is idempotency important when replaying events?
* How can stream partitioning improve throughput?
* What are the ordering limitations of multiple consumers?
* How can a new consumer group replay retained historical entries?
* What operational metrics should be monitored in a stream-based pipeline?

# 🗁 Key Takeaways

* Redis Streams supports multiple messaging and event-processing patterns.
* Producer-consumer architecture separates message creation from processing.
* Consumer groups implement distributed work queues.
* Multiple consumer groups provide independent fan-out processing.
* Event-driven architecture allows services to communicate through business events.
* Streams can support event-sourcing designs, provided retention and durability requirements are carefully managed.
* Delayed processing requires additional scheduling logic.
* Retry and dead-letter patterns improve failure handling.
* Transactional outbox provides reliable database-to-stream publication.
* Partitioning can improve throughput but adds operational complexity.
* Event replay requires retained history and idempotent consumers.
* Reliable stream architectures require explicit decisions about delivery, recovery, ordering, and retention.

# 🗁 Further Reading

* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis Consumer Groups](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis Sorted Sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
* [Redis Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
* [Redis Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
* [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
* [Event Sourcing Pattern](https://martinfowler.com/eaaDev/EventSourcing.html)
* [Node.js Redis Client](https://github.com/redis/node-redis)
