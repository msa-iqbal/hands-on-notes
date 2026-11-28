# Message Patterns

Message patterns are reusable architectural approaches for communication between services, applications, and distributed system components.

They define how messages are created, delivered, processed, coordinated, and handled when failures occur.

In backend development, message patterns help solve common distributed system problems such as:

* Service-to-service communication.
* Asynchronous task processing.
* Event distribution.
* Request-response communication.
* Reliable message delivery.
* Distributed workflows.
* Service coordination.
* Duplicate processing.
* Failure recovery.

Understanding these patterns helps developers design messaging systems that are scalable, maintainable, and resilient.

# 🗁 What Are Message Patterns?

A message pattern describes a structured way for components to exchange information.

For example, an application may send a message to a background worker instead of performing a time-consuming operation inside an HTTP request.

```text
             Client
                │
                ▼
          Backend API
                │
                ▼
          Message Broker
                │
                ▼
          Background Worker
                │
                ▼
          Process Task
```

The API can respond quickly while the worker processes the task independently.

Message patterns are not tied to a particular broker. They can be implemented using RabbitMQ, Apache Kafka, Redis Streams, cloud messaging services, or custom messaging infrastructure.

# 🗁 Point-to-Point Messaging

Point-to-point messaging allows one producer to send a message to a queue, where one consumer processes each message.

Multiple consumers may compete for messages, but a particular message is normally delivered to only one competing consumer for successful processing.

```text
       Producer
           │
           ▼
        Queue
           │
      ┌────┴────┐
      │         │
      ▼         ▼
  Consumer A  Consumer B
```

For example, an e-commerce application may place order fulfillment tasks into a queue.

Each task is assigned to one available worker.

**Characteristics**

* One message is intended for one successful processing path.
* Multiple consumers can share the workload.
* Consumers operate independently of producers.
* Suitable for background jobs and task distribution.

**Common Use Cases**

* Sending emails.
* Generating PDF reports.
* Processing uploaded files.
* Creating invoices.
* Running background jobs.
* Processing payment tasks.

**Example**

```typescript
await channel.sendToQueue(
  "email.jobs",
  Buffer.from(
    JSON.stringify({
      to: "customer@example.com",
      subject: "Order confirmation"
    })
  ),
  {
    persistent: true
  }
);
```

A worker consumes the message:

```typescript
channel.consume("email.jobs", async (message) => {
  if (!message) {
    return;
  }

  try {
    const job = JSON.parse(
      message.content.toString()
    );

    await sendEmail(job);

    channel.ack(message);
  } catch (error) {
    channel.nack(message, false, false);
  }
});
```

This is a simplified RabbitMQ example. Production systems should define retry and dead-letter policies rather than immediately dead-lettering every failure.

# 🗁 Publish-Subscribe Pattern

Publish-subscribe (Pub/Sub) allows a publisher to distribute a message or event to multiple independent subscribers.

Each subscriber receives its own copy or delivery of the published message according to the messaging system's subscription semantics.

```text
                 Publisher
                     │
                     ▼
                  Topic
                     │
          ┌──────────┼──────────┐
          │          │          │
          ▼          ▼          ▼
      Subscriber A Subscriber B Subscriber C
```

For example, when an order is created:

* Inventory service reserves stock.
* Notification service sends a confirmation.
* Analytics service records the transaction.
* Loyalty service calculates reward points.

Each subscriber independently reacts to the event.

**Characteristics**

* One publication can reach multiple subscribers.
* Publishers do not need to know individual subscribers.
* Subscribers can evolve independently.
* Useful for event-driven architectures.

**Common Use Cases**

* Domain event distribution.
* Real-time notifications.
* Analytics pipelines.
* Cache invalidation.
* Service integration.
* Activity feeds.

**Example**

```typescript
await publisher.publish(
  "order.created",
  JSON.stringify({
    orderId: "order_123",
    customerId: "user_456"
  })
);
```

Multiple consumers subscribe to the relevant topic.

An important distinction is that not every Pub/Sub implementation guarantees durable delivery. For example, Redis Pub/Sub does not retain messages for disconnected subscribers.

# 🗁 Request-Response Pattern

Request-response messaging allows one component to send a request and receive a corresponding response from another component.

It resembles a traditional function call or HTTP request, but it can be implemented over a message broker.

```text
       Service A
           │
           │ Request
           ▼
        Broker
           │
           ▼
       Service B
           │
           │ Response
           ▼
        Broker
           │
           ▼
       Service A
```

A request generally includes:

* A request identifier.
* A reply destination.
* A correlation identifier.
* Request payload.
* Optional timeout information.

Example request:

```json
{
  "requestId": "req_123",
  "replyTo": "user.lookup.responses",
  "correlationId": "corr_456",
  "payload": {
    "userId": "user_789"
  }
}
```

Example response:

```json
{
  "correlationId": "corr_456",
  "success": true,
  "payload": {
    "userId": "user_789",
    "name": "Alex"
  }
}
```

The correlation identifier allows the requester to match a response to its original request.

**RabbitMQ Example**

Producer:

```typescript
import amqp from "amqplib";

async function requestUser(userId: string) {
  const connection = await amqp.connect(
    "amqp://localhost"
  );

  const channel = await connection.createChannel();

  const replyQueue = await channel.assertQueue(
    "",
    {
      exclusive: true,
      autoDelete: true
    }
  );

  const correlationId = crypto.randomUUID();

  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => {
      reject(new Error("Request timed out"));
    }, 5000);

    channel.consume(
      replyQueue.queue,
      async (message) => {
        if (!message) {
          return;
        }

        if (
          message.properties.correlationId ===
          correlationId
        ) {
          clearTimeout(timeout);

          resolve(
            JSON.parse(message.content.toString())
          );

          await channel.close();
          await connection.close();
        }
      },
      {
        noAck: true
      }
    );

    channel.sendToQueue(
      "user.lookup.requests",
      Buffer.from(JSON.stringify({ userId })),
      {
        correlationId,
        replyTo: replyQueue.queue
      }
    );
  });
}
```

This is an illustrative example. Production implementations should handle connection errors, cancellation, response validation, and cleanup on timeout.

**When to Use**

* A service needs a result from another service.
* The request can tolerate broker-based communication.
* A correlation mechanism is available.
* Asynchronous transport is desirable.

**Limitations**

Request-response messaging still introduces coupling because the requester needs a response from a particular service.

For simple synchronous queries, HTTP or gRPC may be easier to operate.

# 🗁 Competing Consumers Pattern

The competing consumers pattern allows multiple instances of the same consumer to process messages from one queue.

The broker distributes available messages among the consumers.

```text
             Message Queue
                   │
          ┌────────┼────────┐
          │        │        │
          ▼        ▼        ▼
       Worker 1 Worker 2 Worker 3
```

Suppose a system receives 10,000 image-processing tasks.

Instead of processing everything with one worker, several workers can process tasks concurrently.

**Benefits**

* Increased processing capacity.
* Horizontal scalability.
* Improved workload distribution.
* Better utilization of available resources.

**Important Considerations**

* Consumers should handle duplicate delivery.
* Processing should be safe under concurrency.
* Queue acknowledgment must be correct.
* Workers should use appropriate prefetch or concurrency limits.
* Ordering guarantees may be reduced.
* Shared database resources can become bottlenecks.

This pattern is especially useful for background processing systems.

# 🗁 Work Queue Pattern

A work queue distributes independent tasks to background workers.

A producer creates jobs and places them into a queue. Workers retrieve and execute them.

```text
                Application
                     │
                     ▼
                 Job Queue
                     │
           ┌─────────┼─────────┐
           │         │         │
           ▼         ▼         ▼
        Worker A  Worker B  Worker C
           │         │         │
           ▼         ▼         ▼
        Task A    Task B    Task C
```

Example jobs:

```json
{
  "jobId": "job_123",
  "type": "generate-report",
  "payload": {
    "reportId": "report_456"
  }
}
```

A worker processes the job:

```typescript
async function processJob(job: Job) {
  switch (job.type) {
    case "generate-report":
      await generateReport(job.payload);
      break;

    case "send-email":
      await sendEmail(job.payload);
      break;

    default:
      throw new Error("Unsupported job type");
  }
}
```

Work queues are commonly used for:

* Email delivery.
* Report generation.
* Video processing.
* Image resizing.
* Data imports.
* Scheduled background tasks.

A work queue is closely related to point-to-point messaging, but the emphasis is on distributing executable work among workers.

# 🗁 Routing Pattern

Message routing determines which queue, consumer, or destination should receive a message.

The producer sends a message with routing information, and the messaging infrastructure determines where it should go.

```text
                Producer
                    │
                    ▼
                  Exchange
                    │
             ┌──────┼──────┐
             │      │      │
             ▼      ▼      ▼
           Orders Payments Notifications
            Queue   Queue      Queue
```

RabbitMQ supports several exchange types.

| Exchange type | Routing behavior |
| --- | --- |
| Direct | Exact routing-key match |
| Fanout | Broadcast to all bound queues |
| Topic | Pattern-based routing |
| Headers | Match message headers |

Example topic routing keys:

```text
order.created
order.cancelled
payment.completed
payment.failed
```

A queue bound with `order.*` can receive matching order events.

A queue bound with `*.failed` can receive matching failure events.

Routing allows consumers to receive only the messages relevant to their responsibilities.

# 🗁 Message Filtering Pattern

Message filtering allows consumers or messaging infrastructure to process only messages matching specific conditions.

For example, a notification service may only want high-priority order events.

```json
{
  "eventType": "order.created",
  "priority": "high",
  "payload": {
    "orderId": "order_123"
  }
}
```

A filter may evaluate:

```typescript
function shouldProcess(event: OrderEvent): boolean {
  return event.priority === "high";
}
```

Filtering can happen at different layers:

* Producer-side filtering.
* Broker-side routing.
* Consumer-side filtering.

**Producer-Side Filtering**

The producer decides which messages should be published.

**Broker-Side Filtering**

The broker routes messages based on topics, headers, or routing rules.

**Consumer-Side Filtering**

The consumer receives a message and decides whether to process it.

Broker-side routing can reduce unnecessary deliveries, while consumer-side filtering offers more application-level flexibility.

# 🗁 Message Envelope Pattern

The message envelope pattern wraps application data in a standardized structure.

It separates message metadata from the business payload.

Example:

```json
{
  "messageId": "msg_123",
  "messageType": "order.created",
  "version": 1,
  "occurredAt": "2026-11-22T10:30:00.000Z",
  "source": "order-service",
  "correlationId": "req_456",
  "payload": {
    "orderId": "order_789",
    "customerId": "user_123"
  }
}
```

Common envelope fields include:

* Message identifier.
* Message type.
* Schema version.
* Timestamp.
* Source service.
* Correlation identifier.
* Causation identifier.
* Payload.

**Benefits**

* Consistent message structure.
* Easier logging and tracing.
* Better schema evolution.
* Easier message validation.
* Separation of metadata and business data.

A standard envelope is particularly valuable when multiple services exchange messages.

# 🗁 Message Expiration Pattern

Message expiration defines how long a message remains eligible for processing.

A message that is no longer useful after a certain period should not necessarily be processed later.

For example:

* A temporary verification notification.
* A time-sensitive promotional task.
* A short-lived authentication workflow.
* A real-time price update.

Example:

```json
{
  "messageId": "msg_123",
  "type": "verification.requested",
  "expiresAt": "2026-11-22T10:35:00.000Z",
  "payload": {
    "userId": "user_456"
  }
}
```

The application or broker can enforce the expiration policy.

RabbitMQ supports message TTL and queue TTL.

Kafka uses retention policies at the topic or log level, which are different from per-message expiration semantics.

Redis Streams also requires application-level or stream-level retention management rather than RabbitMQ-style message TTL.

# 🗁 Message Retry Pattern

The retry pattern attempts to process a failed message again.

A message may fail because a dependent service is temporarily unavailable.

Example:

```text
       Main Queue
            │
            ▼
         Consumer
            │
            ▼
         Failure
            │
            ▼
        Retry Queue
            │
            ▼
       Main Queue
```

A retry policy may include:

* Maximum attempts.
* Retry delay.
* Exponential backoff.
* Jitter.
* Error classification.
* Overall processing deadline.

Example schedule:

```text
Attempt 1 → Immediate
Attempt 2 → After 1 second
Attempt 3 → After 5 seconds
Attempt 4 → After 15 seconds
Attempt 5 → After 60 seconds
```

Retry mechanisms should be bounded to avoid endless processing loops.

# 🗁 Dead-Letter Pattern

The dead-letter pattern isolates messages that cannot be processed successfully.

After the configured retry policy is exhausted, the message is moved to a separate destination.

```text
             Main Queue
                  │
                  ▼
               Consumer
                  │
                  ▼
                Retry
                  │
                  ▼
             Retry Limit
                  │
                  ▼
                 DLQ
```

A dead-letter destination allows operators to:

* Inspect failed messages.
* Identify processing problems.
* Correct invalid data.
* Replay messages after fixing the problem.
* Monitor permanent failures.

A DLQ should include failure metadata and have explicit retention, access-control, and recovery policies.

# 🗁 Request-Reply vs Publish-Subscribe

These patterns are frequently used for different communication requirements.

| Feature | Request-Reply | Publish-Subscribe |
| --- | --- | --- |
| Communication | Request and response | Publication and subscriptions |
| Participants | Requester and responder | Publisher and multiple subscribers |
| Response | Expected | Not inherently required |
| Coupling | Requester expects a response | Publisher can remain unaware of subscribers |
| Common use | Remote queries or operations | Event distribution |
| Example | Get customer details | Customer registered |

Choose request-reply when the caller needs a result.

Choose publish-subscribe when multiple components should independently react to an occurrence.

# 🗁 Event Notification Pattern

Event notification communicates that something happened without necessarily carrying all the information needed to reconstruct the updated entity.

Example:

```json
{
  "eventType": "product.updated",
  "payload": {
    "productId": "product_123"
  }
}
```

A consumer receives the notification and fetches the latest product information through an API.

**Advantages**

* Small event payloads.
* Less duplication of business data.
* Consumers can retrieve current state when needed.

**Disadvantages**

* Consumers require access to the producer's API.
* Additional network requests are necessary.
* The retrieved state may be newer than the event that triggered the request.

Event notification is useful when the event only needs to signal that a resource has changed.

# 🗁 Event-Carried State Transfer Pattern

Event-carried state transfer includes enough relevant state in the event for consumers to update their own local representations without repeatedly querying the producer.

Example:

```json
{
  "eventType": "customer.updated",
  "payload": {
    "customerId": "customer_123",
    "name": "Alex Morgan",
    "email": "alex@example.com",
    "status": "active"
  }
}
```

A consumer can update its local customer projection directly.

**Advantages**

* Reduces synchronous service dependencies.
* Improves consumer autonomy.
* Reduces repeated API requests.
* Supports independent read models.

**Disadvantages**

* Events may contain more data.
* Consumers must handle schema evolution.
* Data duplication increases.
* Sensitive information must be controlled carefully.

Do not include sensitive fields simply because they might be useful to a future consumer.

# 🗁 Competing Consumers vs Pub/Sub

These patterns are easy to confuse, but their delivery goals are different.

**Competing Consumers**

Multiple workers share a queue, and each message is normally processed by one worker.

```text
          Queue
            │
       ┌────┼────┐
       ▼    ▼    ▼
      W1   W2   W3
```

**Publish-Subscribe**

Each independent subscriber receives the published event according to the broker's subscription model.

```text
         Topic
           │
      ┌────┼────┐
      ▼    ▼    ▼
     S1   S2   S3
```

Use competing consumers to distribute work.

Use Pub/Sub to distribute information to multiple interested components.

# 🗁 Saga Pattern

The saga pattern coordinates a business workflow that spans multiple independent services.

Instead of using one distributed database transaction, a saga consists of a sequence of local transactions.

For example, an order workflow might involve:

```text
Create Order
     │
     ▼
Reserve Inventory
     │
     ▼
Process Payment
     │
     ▼
Arrange Shipment
     │
     ▼
Complete Order
```

If payment fails after inventory reservation, the system may execute a compensating action to release the reserved inventory.

```text
Reserve Inventory
       │
       ▼
Payment Failed
       │
       ▼
Release Inventory
       │
       ▼
Cancel Order
```

Sagas can be implemented using:

**Choreography**

Each service reacts to events and publishes new events.

**Orchestration**

A central coordinator controls the workflow and sends commands to participating services.

The saga pattern is especially useful for long-running distributed business processes.

# 🗁 Outbox Pattern

The transactional outbox pattern ensures that a database update and the intention to publish an event are committed atomically.

Without it, an application may successfully update its database but fail before publishing the corresponding event.

Example:

```text
Database Transaction
       │
       ├───────────────┐
       │               │
       ▼               ▼
  Update Order    Insert Outbox Event
       │               │
       └───────┬───────┘
               │
            Commit
               │
               ▼
          Outbox Relay
               │
               ▼
          Message Broker
```

The outbox pattern is particularly important in microservices where business data and messages must remain consistent.

The relay may publish duplicates if it crashes after publishing but before marking the outbox record as complete. Consumers should therefore be idempotent.

# 🗁 Inbox Pattern

The inbox pattern helps consumers reliably detect and handle duplicate messages.

A consumer stores processed message identifiers in a database.

Example:

```sql
CREATE TABLE inbox_messages (
    message_id UUID PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Before processing a message, the consumer checks whether the identifier already exists.

The business operation and inbox record should be committed in the same database transaction.

```typescript
async function handleMessage(message: Message) {
  await db.$transaction(async (tx) => {
    const existing = await tx.inboxMessage.findUnique({
      where: {
        messageId: message.messageId
      }
    });

    if (existing) {
      return;
    }

    await applyBusinessOperation(tx, message);

    await tx.inboxMessage.create({
      data: {
        messageId: message.messageId
      }
    });
  });
}
```

The actual implementation should enforce a unique constraint and handle concurrent duplicate deliveries safely.

The inbox pattern is useful with at-least-once message delivery.

# 🗁 Message Ordering Pattern

Some business operations require messages to be processed in a particular order.

For example:

```text
1. order.created
2. order.paid
3. order.shipped
4. order.delivered
```

Processing `order.shipped` before `order.paid` may create incorrect business state.

Common ordering techniques include:

* Partitioning by aggregate identifier.
* Sequential processing within a partition.
* Sequence numbers.
* Version checks.
* Detecting stale messages.
* Deferring events that arrive before their prerequisites.

For example:

```json
{
  "eventType": "order.status_changed",
  "aggregateId": "order_123",
  "sequenceNumber": 4,
  "payload": {
    "status": "shipped"
  }
}
```

Ordering guarantees are generally scoped to a queue, partition, or other broker-defined boundary rather than the entire distributed system.

# 🗁 Choosing the Right Message Pattern

Different patterns solve different problems.

| Requirement | Suitable pattern |
| --- | --- |
| Distribute background work | Work Queue |
| Share work among workers | Competing Consumers |
| Notify multiple services | Publish-Subscribe |
| Request a response asynchronously | Request-Response |
| Route messages by topic or key | Message Routing |
| Filter messages by conditions | Message Filtering |
| Standardize message metadata | Message Envelope |
| Retry temporary failures | Retry Pattern |
| Isolate failed messages | Dead-Letter Pattern |
| Transfer entity state to consumers | Event-Carried State Transfer |
| Coordinate distributed workflows | Saga Pattern |
| Publish database changes reliably | Outbox Pattern |
| Prevent duplicate processing | Inbox Pattern |
| Preserve processing order | Message Ordering |

A real application often combines several patterns.

For example, an e-commerce platform might use:

* Pub/Sub for distributing `order.created`.
* Competing consumers for processing image and email jobs.
* Outbox for reliable event publication.
* Inbox for duplicate detection.
* Retry queues for temporary failures.
* DLQs for messages that exhaust retries.
* Saga for coordinating order, payment, and inventory workflows.

# 🗁 Best Practices

* Choose patterns according to business and communication requirements.
* Keep message contracts explicit and versioned.
* Separate commands from events.
* Use correlation identifiers for tracing related messages.
* Make consumers idempotent.
* Use outbox and inbox patterns where reliability requires them.
* Define message ordering requirements explicitly.
* Apply bounded retries with exponential backoff and jitter.
* Configure dead-letter handling for permanently failing messages.
* Avoid putting large or unnecessary payloads into messages.
* Protect sensitive data.
* Monitor queue depth, consumer lag, retries, and failures.
* Design recovery and replay procedures.
* Avoid introducing messaging complexity when a simple synchronous API is sufficient.

# 🗁 Practical Exercises

**Exercise: Work Queue**

Build a background job system using RabbitMQ.

* Create a job producer.
* Create multiple competing workers.
* Distribute jobs among workers.
* Acknowledge successful jobs.
* Handle failed jobs.

**Exercise: Publish-Subscribe**

Create an order service that publishes `order.created`.

Implement independent consumers for:

* Inventory.
* Notifications.
* Analytics.

Verify that each consumer receives the event independently.

**Exercise: Request-Response**

Implement a RabbitMQ request-response workflow.

* Create a requester.
* Create a responder.
* Use a correlation identifier.
* Handle response timeouts.
* Match each response with its request.

**Exercise: Outbox and Inbox**

Build a reliable event-processing workflow.

* Store business data and outbox events in one transaction.
* Publish outbox events through a worker.
* Store processed message identifiers in an inbox.
* Prevent duplicate business operations.

**Exercise: Saga Workflow**

Build a simplified order saga.

* Create an order.
* Reserve inventory.
* Process payment.
* Release inventory if payment fails.
* Complete the order when all required operations succeed.

# 🗁 Key Takeaways

* Message patterns provide reusable solutions for distributed communication.
* Point-to-point messaging distributes individual messages to one successful processing path.
* Publish-subscribe distributes events to multiple independent subscribers.
* Request-response supports asynchronous communication when a result is required.
* Competing consumers and work queues distribute processing workloads.
* Routing and filtering control where messages are delivered.
* Envelope and event-carried state transfer patterns improve message contracts and consumer autonomy.
* Retry and dead-letter patterns provide controlled failure handling.
* Saga coordinates long-running workflows across services.
* Outbox and inbox patterns improve reliability and duplicate handling.
* Message ordering requires explicit design.
* Multiple message patterns are commonly combined in production systems.

# 🗁 Further Reading

* [Microsoft — Asynchronous Messaging](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/messaging)
* [Microsoft — Messaging Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
* [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)
* [RabbitMQ Documentation](https://www.rabbitmq.com/docs)
* [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
* [Microservices.io — Patterns](https://microservices.io/patterns/)
