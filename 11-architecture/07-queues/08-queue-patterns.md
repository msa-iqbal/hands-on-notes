# Queue Patterns

Queue patterns are reusable architectural approaches for managing asynchronous work, coordinating producers and consumers, and building reliable message-processing systems.

They help applications handle background jobs, distribute workloads, isolate services, recover from failures, and improve scalability.

A queue pattern defines how messages enter a system, how they are stored, how consumers receive them, and how processing results are handled.

Common applications include:

* Background job processing.
* Order fulfillment.
* Email and notification delivery.
* Image and video processing.
* Data pipelines.
* Distributed task execution.
* Event-driven applications.
* Integration between independent services.

# 🗁 Why Queue Patterns Matter

A basic queue provides message storage and retrieval, but real-world systems require additional behavior.

For example, a production application may need to:

* Process messages asynchronously.
* Distribute work across multiple consumers.
* Prevent duplicate processing.
* Recover from consumer failures.
* Retry temporary failures.
* Handle messages that repeatedly fail.
* Preserve ordering where required.
* Control processing capacity.
* Coordinate multiple services.

Queue patterns provide established solutions to these requirements.

# 🗁 Basic Producer-Queue-Consumer Pattern

The producer-queue-consumer pattern is the foundation of asynchronous message processing.

The producer creates messages and publishes them to a queue. Consumers retrieve and process those messages independently.

```mermaid
flowchart LR
    A[Producer] --> B[Message Queue]
    B --> C[Consumer]
    C --> D[Processing Result]
```

Example:

An e-commerce application receives an order.

1. The order service creates the order.
2. It publishes an order-processing message.
3. The queue stores the message.
4. A consumer retrieves the message.
5. The consumer performs background processing.

Advantages:

* Producers and consumers are loosely coupled.
* Processing can happen asynchronously.
* Consumers can scale independently.
* Temporary consumer unavailability can be absorbed by the queue.

Disadvantages:

* Processing is not necessarily immediate.
* Message failures require recovery mechanisms.
* Monitoring and operational complexity increase.

# 🗁 Work Queue Pattern

A work queue distributes tasks among multiple workers.

Each task is generally assigned to one worker for processing rather than being independently delivered to every worker.

```mermaid
flowchart TD
    A[Task Producer] --> B[Work Queue]
    B --> C[Worker 1]
    B --> D[Worker 2]
    B --> E[Worker 3]
    C --> F[Task Processing]
    D --> F
    E --> F
```

Example:

An application receives 1,000 image-processing tasks.

Instead of processing every image in the API request, it publishes tasks to a work queue.

Multiple workers retrieve tasks and process them concurrently.

Typical use cases:

* Image resizing.
* PDF generation.
* Video transcoding.
* Report generation.
* Email delivery.
* Data imports.

Important considerations:

* Worker concurrency.
* Message acknowledgment.
* Task retry policies.
* Duplicate processing.
* Queue capacity.
* Processing timeouts.

# 🗁 Competing Consumers Pattern

The competing consumers pattern uses multiple consumers to process messages from the same queue.

Consumers compete for available messages. Each message is generally delivered to one consumer in a competing-consumer model.

```mermaid
flowchart TD
    A[Producer] --> B[Shared Queue]
    B --> C[Consumer A]
    B --> D[Consumer B]
    B --> E[Consumer C]
    C --> F[Processing]
    D --> F
    E --> F
```

For example:

A payment-processing system may run five consumer instances.

When a new payment task arrives, an available consumer receives it and processes it.

Advantages:

* Horizontal scalability.
* Improved processing throughput.
* Better workload distribution.
* Independent worker deployment.

Challenges:

* Consumers may process messages at different speeds.
* Processing order may not be preserved.
* Shared dependencies can become bottlenecks.
* Duplicate delivery must be handled safely.

This pattern is particularly useful for independent background tasks.

# 🗁 Point-to-Point Messaging Pattern

Point-to-point messaging uses a queue to deliver each message to one receiving consumer.

Multiple consumers may listen to the same queue, but a particular message is assigned to one consumer under the broker's delivery semantics.

```mermaid
flowchart LR
    A[Sender] --> B[Queue]
    B --> C[Receiver]
```

Example:

An order service sends an order-confirmation task to a notification queue.

A notification worker receives and processes the task.

Typical use cases:

* Background jobs.
* Task distribution.
* Order processing.
* Email delivery.
* Command execution.

Point-to-point messaging is appropriate when one successful processing action is expected for each message.

# 🗁 Publish-Subscribe Pattern

Publish-subscribe allows one published message to be delivered to multiple independent subscribers.

Instead of sending a message to a single work queue, the publisher sends it to a topic or exchange that distributes it to subscriber-specific queues.

```mermaid
flowchart TD
    A[Publisher] --> B[Topic or Exchange]
    B --> C[Subscriber Queue A]
    B --> D[Subscriber Queue B]
    B --> E[Subscriber Queue C]
    C --> F[Consumer A]
    D --> G[Consumer B]
    E --> H[Consumer C]
```

Example:

When an order is created:

* The inventory service updates stock.
* The notification service sends a confirmation.
* The analytics service records order activity.

Each subscriber receives an independent copy according to the messaging system's configuration.

Advantages:

* Loose coupling.
* Independent subscribers.
* Easier integration of new services.
* Multiple reactions to one event.

Challenges:

* Duplicate event processing.
* Subscriber-specific failures.
* Message ordering.
* Delivery guarantees.
* Event schema compatibility.

Publish-subscribe is commonly used in event-driven architectures.

# 🗁 Delayed Queue Pattern

A delayed queue holds messages until a specified time or delay has elapsed.

Consumers should not receive the message before its scheduled availability.

```mermaid
flowchart TD
    A[Producer] --> B[Delayed Queue]
    B --> C{Delay Completed?}
    C -->|No| B
    C -->|Yes| D[Ready Queue]
    D --> E[Consumer]
```

Example:

An application schedules a reminder notification for 30 minutes after an order is created.

Instead of continuously checking the order's creation time, the application schedules a delayed task.

Typical use cases:

* Scheduled notifications.
* Appointment reminders.
* Delayed retries.
* Subscription expiration.
* Temporary account verification.
* Scheduled background jobs.

Important considerations:

* Clock accuracy.
* Scheduling precision.
* Message expiration.
* Persistence of scheduled tasks.
* Cancellation and rescheduling.

Some brokers provide native delayed-message functionality, while others require a scheduler or separate storage mechanism.

# 🗁 Scheduled Queue Pattern

A scheduled queue processes messages at a specific future date and time.

Unlike a simple delay, a scheduled message may have an absolute execution time.

For example:

```javascript
const scheduledTask = {
  id: "task-1001",
  type: "send-reminder",
  executeAt: "2026-12-05T09:00:00Z",
  payload: {
    userId: 501
  }
};
```

A scheduler identifies tasks that have reached their execution time and publishes them to a processing queue.

```mermaid
flowchart TD
    A[Create Scheduled Task] --> B[Schedule Storage]
    B --> C[Scheduler]
    C --> D{Execution Time Reached?}
    D -->|No| B
    D -->|Yes| E[Processing Queue]
    E --> F[Consumer]
```

Typical use cases:

* Recurring reports.
* Appointment reminders.
* Subscription renewals.
* Scheduled maintenance.
* Automated notifications.

A scheduled task system should define how it handles missed execution times, duplicate scheduling, cancellation, and scheduler failures.

# 🗁 Retry Queue Pattern

A retry queue temporarily stores messages that failed because of recoverable errors.

Instead of immediately retrying a failed operation, the system schedules another processing attempt after a delay.

```mermaid
flowchart TD
    A[Main Queue] --> B[Consumer]
    B --> C{Processing Successful?}
    C -->|Yes| D[Acknowledge]
    C -->|No| E[Retry Queue]
    E --> F[Wait Before Retry]
    F --> A
```

Example:

A notification service attempts to call an external email provider.

The provider temporarily returns an error.

The application schedules another attempt after a delay.

Common retry strategies:

* Fixed delay.
* Exponential backoff.
* Exponential backoff with jitter.
* Bounded retry attempts.

A retry queue should not allow messages to retry indefinitely.

After the configured retry limit is reached, the message can be sent to a dead-letter queue for investigation.

# 🗁 Dead-Letter Queue Pattern

A dead-letter queue stores messages that cannot be processed successfully under the normal processing policy.

Messages may be moved to a dead-letter queue because of:

* Repeated processing failures.
* Retry limits being exceeded.
* Message expiration.
* Queue-specific rejection rules.
* Invalid message formats.
* Permanent business validation errors.

```mermaid
flowchart TD
    A[Main Queue] --> B[Consumer]
    B --> C{Processing Successful?}
    C -->|Yes| D[Acknowledge]
    C -->|No| E[Retry Policy]
    E --> F{Retry Limit Reached?}
    F -->|No| A
    F -->|Yes| G[Dead-Letter Queue]
    G --> H[Investigation and Recovery]
```

Example:

An order-processing message repeatedly fails because it references an invalid product.

After the retry limit is reached, the message is moved to a dead-letter queue.

Operators can inspect the original message, identify the problem, and decide whether it should be corrected, replayed, or discarded.

Important considerations:

* Preserve original message metadata.
* Record failure reasons.
* Track retry history.
* Restrict access to sensitive payloads.
* Define replay procedures.
* Monitor dead-letter queue growth.

A dead-letter queue is a recovery mechanism, not a substitute for fixing application errors.

# 🗁 Message Expiration Pattern

Message expiration allows messages to become invalid after a configured period.

Expired messages may be removed, moved to another queue, or handled according to broker-specific behavior.

Example:

A real-time location update may no longer be useful after 60 seconds.

Processing an old location update could produce an incorrect result.

A message expiration policy can prevent outdated work from being processed.

Typical use cases:

* Temporary verification messages.
* Time-sensitive notifications.
* Real-time telemetry.
* Short-lived session tasks.
* Expiring business commands.

Expiration should be used carefully for important business transactions because removing a message can result in lost work.

# 🗁 Message Deduplication Pattern

Message deduplication prevents the same logical message from being processed more than once within a defined scope.

Duplicates can occur because of:

* Producer retries.
* Network timeouts.
* Broker redelivery.
* Consumer crashes.
* Repeated API requests.

A common solution is to assign every logical message a unique identifier.

Before processing, the consumer checks whether the identifier has already been handled.

```mermaid
flowchart TD
    A[Receive Message] --> B[Read Message ID]
    B --> C{Already Processed?}
    C -->|Yes| D[Skip Duplicate]
    C -->|No| E[Process Message]
    E --> F[Record Processed ID]
    F --> G[Acknowledge Message]
```

Example:

```javascript
async function processMessage(message, db) {
  const existing = await db.processedMessages.findOne({
    messageId: message.id
  });

  if (existing) {
    return {
      status: "duplicate"
    };
  }

  await performBusinessOperation(message);

  await db.processedMessages.insertOne({
    messageId: message.id,
    processedAt: new Date()
  });

  return {
    status: "processed"
  };
}
```

This simplified example illustrates the concept. In production, the duplicate check, business operation, and processed-message record must be coordinated transactionally or through an equivalent idempotent design.

# 🗁 Idempotent Consumer Pattern

An idempotent consumer produces the same business result when the same message is processed multiple times.

For example, receiving the same payment-status update twice should not cause the application to apply the same financial change twice.

A common approach is to use:

* Unique operation identifiers.
* Database uniqueness constraints.
* Conditional updates.
* Transactional state changes.
* Idempotency keys.

Example:

```sql
UPDATE orders
SET status = 'confirmed'
WHERE id = 1001
  AND status = 'pending';
```

The condition prevents the same state transition from being applied repeatedly.

Idempotency is important because many messaging systems provide at-least-once delivery, where duplicate delivery is possible.

# 🗁 Request-Reply over Queues Pattern

Request-reply over queues allows one service to send a request through a queue and receive the result through another queue or response channel.

The requester publishes a message containing a correlation identifier.

The receiver processes the request and sends a response associated with that identifier.

```mermaid
sequenceDiagram
    participant A as Requester
    participant Q1 as Request Queue
    participant B as Responder
    participant Q2 as Response Queue

    A->>Q1: Request with Correlation ID
    Q1->>B: Deliver Request
    B->>B: Process Request
    B->>Q2: Response with Correlation ID
    Q2->>A: Deliver Response
```

Important message properties include:

* Correlation ID.
* Reply destination.
* Request ID.
* Timeout.
* Response status.

Typical use cases:

* Distributed service integration.
* Background report generation.
* Asynchronous document processing.
* Remote task execution.

This pattern provides asynchronous communication, but it introduces complexity around timeouts, response correlation, and abandoned requests.

# 🗁 Fan-Out Pattern

Fan-out distributes one incoming message to multiple independent processing paths.

Each path handles a different responsibility.

```mermaid
flowchart TD
    A[Message Producer] --> B[Fan-Out Exchange]
    B --> C[Inventory Queue]
    B --> D[Notification Queue]
    B --> E[Analytics Queue]
    C --> F[Inventory Consumer]
    D --> G[Notification Consumer]
    E --> H[Analytics Consumer]
```

Example:

When a customer registers:

* One consumer creates a customer profile.
* Another sends a welcome email.
* Another records analytics information.

The processing paths operate independently.

Advantages:

* Independent scaling.
* Separation of responsibilities.
* Easier extension of the application.
* Reduced direct dependencies between services.

Challenges:

* Different processing times.
* Independent failure handling.
* Duplicate event delivery.
* Eventual consistency.

# 🗁 Fan-In Pattern

Fan-in collects messages from multiple producers or processing sources and sends them into a common queue or aggregation stage.

```mermaid
flowchart TD
    A[Producer A] --> D[Shared Queue]
    B[Producer B] --> D
    C[Producer C] --> D
    D --> E[Consumer]
    E --> F[Central Processing]
```

Example:

An analytics platform receives events from:

* Web applications.
* Mobile applications.
* Backend services.

All events are sent to a shared ingestion queue for centralized processing.

Typical use cases:

* Log aggregation.
* Metrics collection.
* Data ingestion.
* Centralized background processing.

Fan-in simplifies centralized processing but requires careful capacity planning and message classification.

# 🗁 Batch Processing Pattern

Batch processing collects multiple messages and processes them together.

Instead of performing one operation per message, the consumer waits until a batch size or time threshold is reached.

```mermaid
flowchart TD
    A[Message Producer] --> B[Queue]
    B --> C[Batch Collector]
    C --> D{Batch Full or Timeout?}
    D -->|No| C
    D -->|Yes| E[Process Batch]
    E --> F[Complete Processing]
```

Example:

A data-import service collects 500 records before performing a bulk database insert.

Benefits:

* Lower per-message overhead.
* Efficient database operations.
* Improved throughput.
* Better utilization of network connections.

Trade-offs:

* Increased processing latency.
* Larger memory requirements.
* More complex partial-failure handling.
* Batch-size tuning.

# 🗁 Priority Queue Pattern

A priority queue processes messages according to their importance.

For example, payment tasks may be processed before report-generation tasks.

```mermaid
flowchart TD
    A[Producer] --> B{Assign Priority}
    B --> C[High-Priority Queue]
    B --> D[Normal-Priority Queue]
    B --> E[Low-Priority Queue]
    C --> F[Scheduler]
    D --> F
    E --> F
    F --> G[Consumer]
```

Priority scheduling is useful for workloads with different urgency levels.

Important considerations include:

* Priority assignment.
* Fairness.
* Starvation prevention.
* Queue capacity.
* Processing guarantees.

# 🗁 Competing Consumers with Retry Pattern

A production work queue often combines competing consumers with controlled retry behavior.

Multiple workers process messages concurrently.

Failed messages are retried according to a configured policy.

```mermaid
flowchart TD
    A[Producer] --> B[Main Queue]
    B --> C[Worker 1]
    B --> D[Worker 2]
    B --> E[Worker 3]
    C --> F{Success?}
    D --> F
    E --> F
    F -->|Yes| G[Acknowledge]
    F -->|No| H[Retry Policy]
    H --> I{Attempts Remaining?}
    I -->|Yes| J[Retry Queue]
    J --> B
    I -->|No| K[Dead-Letter Queue]
```

This combination provides:

* Parallel processing.
* Better throughput.
* Failure recovery.
* Controlled retry attempts.
* Isolation of permanently failing messages.

Consumers must be designed to handle duplicate delivery safely.

# 🗁 Transactional Outbox Pattern

The transactional outbox pattern solves a common problem in distributed applications: updating a database and publishing a message as two separate operations.

Consider an order service that performs these actions:

1. Inserts an order into the database.
2. Publishes an order-created message.

If the database transaction succeeds but message publishing fails, downstream services never receive the event.

If message publishing succeeds but the database transaction fails, consumers may receive an event for an order that does not exist.

The transactional outbox pattern stores the business update and an outgoing event in the same database transaction.

```mermaid
flowchart TD
    A[Order Request] --> B[Database Transaction]
    B --> C[Insert Order]
    B --> D[Insert Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[Message Broker]
    G --> H[Consumers]
```

Example database tables:

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL
);

CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id BIGINT NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);
```

Both records are written in one database transaction.

A separate publisher reads unpublished outbox events and sends them to the message broker.

Important considerations:

* Publisher retries.
* Duplicate publication.
* Event ordering.
* Outbox cleanup.
* Concurrent publishers.
* Monitoring unpublished events.

The outbox publisher can publish the same event more than once if it crashes after publishing but before marking the event as published. Consumers should therefore be idempotent.

# 🗁 Queue-Based Load Leveling Pattern

Queue-based load leveling absorbs sudden workload spikes by placing incoming requests into a queue before processing them.

The queue separates the rate at which requests arrive from the rate at which workers process them.

```mermaid
flowchart LR
    A[Incoming Requests] --> B[Queue]
    B --> C[Worker Pool]
    C --> D[Processing Service]
    D --> E[Database]
```

Example:

A ticket-booking platform receives a large number of requests during a popular event.

Instead of sending every request directly to a database, it places eligible work into a queue.

Workers process requests at a controlled rate.

Benefits:

* Protects downstream services.
* Smooths temporary workload spikes.
* Supports asynchronous processing.
* Allows independent worker scaling.

However, queue-based load leveling is not always suitable for operations requiring an immediate synchronous result.

The application must communicate processing status and expected delays to users.

# 🗁 Queue-Based Request Buffering Pattern

Request buffering temporarily stores incoming work before it reaches a constrained service.

It is particularly useful when a downstream dependency has limited processing capacity.

Example:

A third-party API allows only 100 requests per second.

An application receives 500 tasks per second.

A queue buffers the tasks while consumers call the external API at a controlled rate.

```mermaid
flowchart TD
    A[Application] --> B[Request Queue]
    B --> C[Rate-Controlled Consumer]
    C --> D[External API]
    D --> E[Processing Result]
```

This pattern can be combined with rate limiting and retry queues.

The queue must have sufficient capacity and an explicit policy for excessive backlog.

# 🗁 Queue Pattern Selection

Different patterns solve different architectural problems.

| Requirement | Suitable Pattern |
|---|---|
| Distribute background tasks | Work queue |
| Increase worker throughput | Competing consumers |
| Deliver one message to one receiver | Point-to-point |
| Notify multiple independent services | Publish-subscribe |
| Execute work later | Delayed queue |
| Execute work at a specific time | Scheduled queue |
| Retry temporary failures | Retry queue |
| Isolate permanently failing messages | Dead-letter queue |
| Remove duplicate processing effects | Deduplication and idempotent consumer |
| Collect multiple messages | Batch processing |
| Prioritize urgent workloads | Priority queue |
| Combine multiple producers | Fan-in |
| Distribute one message to many paths | Fan-out |
| Correlate asynchronous responses | Request-reply |
| Publish database changes reliably | Transactional outbox |
| Smooth workload spikes | Queue-based load leveling |

A production architecture can combine multiple patterns to satisfy different reliability, scalability, and business requirements.

# 🗁 Combining Queue Patterns

Real-world systems rarely use only one queue pattern.

For example, an order-processing system may combine:

* Work queues for background order tasks.
* Competing consumers for horizontal scalability.
* Priority queues for urgent operations.
* Retry queues for temporary failures.
* Dead-letter queues for permanently failing messages.
* Idempotent consumers for duplicate protection.
* Transactional outbox for reliable event publication.

```mermaid
flowchart TD
    A[Order Service] --> B[Transactional Outbox]
    B --> C[Outbox Publisher]
    C --> D[Message Broker]
    D --> E[Priority Work Queue]
    E --> F[Consumer Group]
    F --> G{Processing Successful?}
    G -->|Yes| H[Complete and Acknowledge]
    G -->|No| I[Retry Queue]
    I --> E
    I --> J{Retry Limit Reached?}
    J -->|Yes| K[Dead-Letter Queue]
    J -->|No| E
    K --> L[Investigation and Recovery]
```

The combination should remain understandable and operationally manageable.

Avoid introducing unnecessary queues and scheduling layers when a simpler design satisfies the requirements.

# 🗁 Reliability Considerations

Queue patterns improve system reliability only when their failure behavior is clearly defined.

Consider these requirements:

**Message durability**

Determine whether messages must survive broker restarts or infrastructure failures.

**Delivery semantics**

Choose the required delivery behavior, such as at-most-once or at-least-once.

**Acknowledgment**

Acknowledge a message only after the required processing has completed.

**Idempotency**

Ensure repeated delivery does not create incorrect business results.

**Retry limits**

Prevent messages from retrying forever.

**Dead-letter handling**

Provide a process for inspecting and recovering failed messages.

**Ordering**

Preserve ordering only where the business requirement demands it.

**Observability**

Monitor queue depth, processing latency, failure rates, retries, and message age.

**Capacity management**

Define queue limits, consumer concurrency, and overload behavior.

# 🗁 Common Implementation Mistakes

**Creating too many queues**

Excessive queue fragmentation increases operational overhead and complicates monitoring.

**Using queues without acknowledgment policies**

Messages may be lost or repeatedly processed depending on broker behavior.

**Retrying every error**

Permanent failures should not be retried indefinitely.

**Ignoring duplicate delivery**

At-least-once delivery requires consumers to tolerate duplicates.

**Assuming global ordering**

Ordering guarantees are usually limited by the broker's queue, partition, or message-group semantics.

**Combining unrelated workloads**

Workloads with different processing requirements may need separate queues.

**Ignoring queue capacity**

An unbounded backlog can consume available resources.

**Treating dead-letter queues as permanent storage**

Dead-letter messages need monitoring, retention, investigation, and recovery procedures.

# 🗁 Queue Architecture Design Checklist

* [ ] Producer and consumer responsibilities are defined.
* [ ] The appropriate queue pattern has been selected.
* [ ] Message structure and identifiers are standardized.
* [ ] Delivery guarantees are documented.
* [ ] Acknowledgment behavior is configured.
* [ ] Duplicate processing is handled safely.
* [ ] Retry and dead-letter policies are defined.
* [ ] Message ordering requirements are understood.
* [ ] Queue capacity and retention are configured.
* [ ] Consumer concurrency is controlled.
* [ ] Backpressure and overload handling are implemented.
* [ ] Queue metrics and alerts are configured.
* [ ] Failure recovery procedures are documented.
* [ ] End-to-end behavior has been tested.

# 🗁 Summary

Queue patterns provide reusable solutions for asynchronous processing and distributed communication.

Important patterns include:

* Producer-queue-consumer.
* Work queues.
* Competing consumers.
* Point-to-point messaging.
* Publish-subscribe.
* Delayed and scheduled queues.
* Retry and dead-letter queues.
* Message deduplication.
* Idempotent consumers.
* Request-reply.
* Fan-in and fan-out.
* Batch processing.
* Priority queues.
* Transactional outbox.
* Queue-based load leveling.

The best architecture combines only the patterns required by the application's processing, reliability, and scalability needs.

A well-designed queue system should make message delivery, processing, failure recovery, and operational behavior predictable.
