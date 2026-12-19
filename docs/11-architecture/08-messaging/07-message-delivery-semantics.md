# Message Delivery Semantics

Message delivery semantics define the guarantees a messaging system provides about how messages are delivered from producers to consumers.

In distributed systems, messages can be delayed, duplicated, lost, or processed more than once because of network failures, application crashes, broker interruptions, and acknowledgment problems.

Delivery semantics help architects understand these behaviors and design reliable message-processing systems.

The three commonly discussed delivery models are:

* At-most-once delivery.
* At-least-once delivery.
* Exactly-once processing semantics.

Choosing the appropriate model depends on the application's reliability requirements, performance constraints, and tolerance for duplicate or missing messages.

# 🗁 What Are Message Delivery Semantics?

Message delivery semantics describe the expected behavior of a messaging system when transferring messages between producers and consumers.

They answer important questions:

* Can a message be lost?
* Can a message be delivered more than once?
* When is a message considered successfully delivered?
* What happens if a consumer crashes?
* What happens if an acknowledgment is lost?
* Can a message be processed again after a failure?

Consider a producer sending an order event to a message broker.

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Message Broker
    participant C as Consumer

    P->>B: Publish Order Event
    B-->>P: Publish Acknowledgment
    B->>C: Deliver Order Event
    C->>C: Process Event
    C-->>B: Consumer Acknowledgment
```

The producer acknowledgment and consumer acknowledgment represent different stages.

* Producer acknowledgment indicates that the broker accepted the message according to its configured guarantees.
* Consumer acknowledgment indicates that the consumer has completed the broker-defined delivery or processing step.

Neither acknowledgment automatically guarantees that a business operation has been committed successfully across every external system.

# 🗁 At-Most-Once Delivery

At-most-once delivery guarantees that a message is delivered zero or one times.

A message is not intentionally redelivered after the system considers it handled.

However, a message can be lost if a failure occurs before successful processing.

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Message Broker
    participant C as Consumer

    P->>B: Publish Message
    B->>C: Deliver Message
    C->>C: Process Message
    C-->>B: Acknowledge

    Note over B,C: Message is not redelivered
```

If the message is lost before delivery or processing, the consumer may never receive it.

# 🗁 Characteristics of At-Most-Once Delivery

* Messages are delivered zero or one times.
* Duplicate delivery is avoided by the delivery model.
* Message loss is possible.
* Processing is generally simpler.
* Lower retry overhead may be possible.
* Suitable when occasional message loss is acceptable.

# 🗁 At-Most-Once Example

Consider an application that publishes non-critical telemetry information.

```javascript
async function publishTelemetry(message) {
  try {
    await telemetryBroker.publish(message);
  } catch (error) {
    console.error("Telemetry publish failed:", error);
  }
}
```

The application does not retry failed publication attempts.

This may be acceptable when telemetry can be lost without affecting critical business operations.

# 🗁 At-Most-Once Use Cases

* Non-critical telemetry.
* Temporary application metrics.
* Best-effort notifications.
* Disposable status updates.
* High-volume information where occasional loss is acceptable.

# 🗁 At-Least-Once Delivery

At-least-once delivery guarantees that a message is delivered one or more times, assuming the system eventually recovers and the message remains eligible for delivery.

The system may redeliver a message when it does not receive the expected acknowledgment.

This improves delivery reliability but introduces the possibility of duplicate processing.

```mermaid
sequenceDiagram
    participant B as Message Broker
    participant C as Consumer

    B->>C: Deliver Message
    C->>C: Process Message
    Note over C: Consumer crashes before acknowledgment
    B->>C: Redeliver Message
    C->>C: Process Message Again
    C-->>B: Acknowledge
```

In this example, the consumer processes the message before crashing.

Because the broker does not receive an acknowledgment, it delivers the message again.

The same business operation may therefore execute twice unless the consumer protects against duplicate processing.

# 🗁 Characteristics of At-Least-Once Delivery

* Messages are eligible for redelivery.
* Message loss is reduced when the broker provides durable storage and appropriate recovery guarantees.
* Duplicate delivery is possible.
* Consumers must handle repeated messages safely.
* Acknowledgment management is important.
* Retries improve recovery from temporary failures.

# 🗁 At-Least-Once Example

Consider an order-processing consumer.

```javascript
async function handleOrderCreated(message) {
  try {
    await processOrder(message);

    await message.ack();
  } catch (error) {
    console.error("Order processing failed:", error);

    throw error;
  }
}
```

The message is acknowledged only after processing succeeds.

If processing fails before acknowledgment, the messaging system may deliver the message again.

The consumer must therefore ensure that repeated delivery does not create duplicate business effects.

# 🗁 At-Least-Once Use Cases

* Order processing.
* Payment event processing.
* Inventory updates.
* Background jobs.
* Data synchronization.
* Business notifications.
* Financial transaction workflows.

At-least-once delivery is widely used when losing messages is more harmful than occasionally receiving duplicates.

# 🗁 Exactly-Once Processing Semantics

Exactly-once processing semantics aim to ensure that a message's processing effect is applied once within a defined system boundary.

This is more difficult than simply delivering a message once.

Distributed systems can experience failures between different stages of processing.

For example:

1. A consumer receives a message.
2. The consumer updates a database.
3. The database commits the transaction.
4. The consumer crashes before acknowledging the message.
5. The broker redelivers the message.
6. The consumer receives the same message again.

The database operation may execute twice unless the application prevents duplicate effects.

```mermaid
sequenceDiagram
    participant B as Message Broker
    participant C as Consumer
    participant D as Database

    B->>C: Deliver Message
    C->>D: Update Database
    D-->>C: Commit Successful
    Note over C: Consumer crashes before acknowledgment

    B->>C: Redeliver Message
    C->>D: Check Duplicate or Apply Safely
    D-->>C: Existing Result
    C-->>B: Acknowledge
```

Exactly-once behavior generally requires coordination between message delivery, state updates, and transaction boundaries.

It is important to distinguish exactly-once delivery from exactly-once processing effects.

A system may redeliver a message but still ensure that the business operation is applied only once.

# 🗁 Challenges of Exactly-Once Processing

Exactly-once processing is challenging because:

* Networks can fail at any time.
* Consumers can crash after committing changes.
* Acknowledgments can be lost.
* Brokers and databases maintain separate states.
* External services may not support transactional coordination.
* Multiple consumers may process related events concurrently.

No single acknowledgment mechanism automatically guarantees exactly-once business effects across independent distributed services.

# 🗁 Delivery Semantics Comparison

| Feature | At-Most-Once | At-Least-Once | Exactly-Once Processing |
|---|---|---|---|
| Delivery count | Zero or one | One or more | May involve redelivery |
| Message loss | Possible | Minimized with suitable guarantees | Depends on system guarantees |
| Duplicate delivery | Avoided by model | Possible | May still occur internally |
| Duplicate business effects | Not expected from redelivery | Possible without protection | Prevented within defined boundary |
| Complexity | Lower | Moderate | Higher |
| Typical priority | Avoid duplicates | Avoid message loss | Avoid duplicate effects |

# 🗁 Delivery vs Processing vs Business Effects

These three concepts should not be treated as interchangeable.

**Message delivery**

The message is transferred from the broker to the consumer.

**Message processing**

The consumer executes its processing logic.

**Business effect**

The operation changes application state or triggers an external action.

For example, a payment event may be delivered twice and processed twice, but an idempotent payment handler can ensure that the customer is charged only once.

# 🗁 Producer Acknowledgment

Producer acknowledgment confirms that the broker has accepted a published message according to its configured acknowledgment policy.

The acknowledgment may be returned after:

* The broker receives the message.
* The message is written to local storage.
* The message is replicated to other nodes.
* A configured durability condition is satisfied.

The exact guarantee depends on the broker.

For example, a producer receiving an acknowledgment does not necessarily mean that a consumer has processed the message.

# 🗁 Consumer Acknowledgment

Consumer acknowledgment informs the broker that the consumer has completed the required handling stage.

A common workflow is:

1. Broker delivers a message.
2. Consumer processes the message.
3. Consumer commits its business changes.
4. Consumer acknowledges the message.
5. Broker marks the delivery as completed.

Acknowledging too early can result in message loss if the consumer crashes before completing its work.

Acknowledging too late can cause unnecessary redelivery and duplicate processing.

# 🗁 Automatic Acknowledgment

With automatic acknowledgment, the messaging system considers a message acknowledged according to the configured automatic delivery behavior.

Depending on the broker and client, this may happen when the message is delivered rather than after business processing finishes.

Potential consequences include:

* Faster message handling.
* Less acknowledgment management.
* Possible message loss if processing fails after acknowledgment.

Automatic acknowledgment is appropriate only when its failure characteristics are acceptable.

# 🗁 Manual Acknowledgment

With manual acknowledgment, the consumer explicitly acknowledges a message after processing it.

```javascript
channel.consume("orders", async (message) => {
  if (!message) return;

  try {
    const order = JSON.parse(
      message.content.toString()
    );

    await processOrder(order);

    channel.ack(message);
  } catch (error) {
    channel.nack(message, false, false);
  }
});
```

Manual acknowledgment provides more control over message completion and failure handling.

The application must still handle duplicate delivery safely.

# 🗁 Negative Acknowledgment

A negative acknowledgment indicates that the consumer cannot successfully process a message.

Depending on the broker and configuration, the message can be:

* Requeued.
* Rejected without requeueing.
* Routed to a dead-letter destination.

Example using RabbitMQ:

```javascript
channel.nack(message, false, true);
```

The third argument requests requeueing.

Repeated immediate requeueing can create a tight failure loop, so delayed retry strategies are often preferable.

# 🗁 Message Redelivery

Redelivery occurs when a broker delivers a previously delivered message again.

Common causes include:

* Consumer crash.
* Connection interruption.
* Missing acknowledgment.
* Acknowledgment timeout.
* Explicit message rejection with requeueing.
* Consumer shutdown during processing.

```mermaid
sequenceDiagram
    participant B as Broker
    participant C as Consumer

    B->>C: Deliver Message
    C->>C: Begin Processing
    Note over C: Processing Interrupted
    C-->>B: Connection Lost

    B->>C: Redeliver Message
    C->>C: Process Again
    C-->>B: Acknowledge
```

Consumers should be designed to tolerate redelivery.

# 🗁 Idempotent Message Processing

Idempotency means that repeating the same operation produces the same intended final result as performing it once.

It is one of the most important techniques for handling at-least-once delivery.

Consider a consumer that updates an order status.

A non-idempotent implementation might append the same payment record every time it receives the event.

An idempotent implementation checks whether the event has already been processed.

```javascript
async function handlePaymentEvent(event) {
  await database.transaction(async (tx) => {
    const existing = await tx.processedEvents.findOne({
      eventId: event.id
    });

    if (existing) {
      return;
    }

    await tx.payments.create({
      paymentId: event.paymentId,
      amount: event.amount
    });

    await tx.processedEvents.create({
      eventId: event.id,
      processedAt: new Date()
    });
  });
}
```

The event record and payment update are committed within the same database transaction.

A unique constraint on the event identifier should also enforce duplicate protection under concurrent processing.

# 🗁 Message Deduplication

Deduplication identifies and ignores messages that have already been processed.

A typical implementation uses a unique message identifier.

```json
{
  "messageId": "evt-10001",
  "eventType": "order.created",
  "occurredAt": "2026-12-02T09:00:00Z",
  "payload": {
    "orderId": 101
  }
}
```

The consumer stores processed message identifiers.

When another message with the same identifier arrives, the consumer can skip repeating the business operation.

Deduplication records should have an appropriate retention period based on the broker's redelivery and replay behavior.

# 🗁 Transactional Message Processing

A transaction helps ensure that related database operations succeed or fail together.

For message processing, this can include:

* Updating business data.
* Recording the processed message identifier.
* Updating related records.

```mermaid
flowchart TD
    A[Receive Message] --> B[Begin Database Transaction]
    B --> C[Check Message Identifier]
    C --> D{Already Processed?}
    D -->|Yes| E[Skip Business Operation]
    D -->|No| F[Apply Business Changes]
    F --> G[Record Processed Identifier]
    E --> H[Commit Transaction]
    G --> H
    H --> I[Acknowledge Message]
```

The database transaction and broker acknowledgment are not automatically one atomic transaction.

A crash can still happen after the database commit and before the acknowledgment. Idempotent processing handles this situation.

# 🗁 Transactional Outbox Pattern

The transactional outbox pattern helps prevent inconsistencies between database updates and event publication.

Consider an order service that saves an order and publishes an `order.created` event.

Without an outbox, two failures are possible:

* The database transaction succeeds but event publication fails.
* The event is published but the database transaction fails.

The outbox pattern stores the business change and outgoing event in the same database transaction.

```mermaid
flowchart TD
    A[Order Request] --> B[Begin Database Transaction]
    B --> C[Save Order]
    C --> D[Insert Outbox Event]
    D --> E[Commit Transaction]
    E --> F[Outbox Publisher]
    F --> G[Message Broker]
    G --> H[Consumers]
```

An independent publisher reads pending outbox records and publishes them to the broker.

The publisher must also handle the possibility of duplicate publication, so consumers should remain idempotent.

# 🗁 Inbox Pattern

The inbox pattern records incoming message identifiers to prevent duplicate business processing.

A consumer stores an incoming message in an inbox table and coordinates its processing with business database updates.

```mermaid
flowchart TD
    A[Receive Message] --> B[Check Inbox]
    B --> C{Message Exists?}
    C -->|Yes| D[Skip Duplicate]
    C -->|No| E[Store Message]
    E --> F[Process Business Operation]
    F --> G[Commit Transaction]
    D --> H[Acknowledge]
    G --> H
```

The inbox pattern is useful when reliable, repeatable message processing is required.

# 🗁 Ordering and Delivery Semantics

Delivery semantics do not automatically guarantee message ordering.

For example, a consumer may receive two messages in order but complete processing them in the opposite order because of concurrency.

```mermaid
sequenceDiagram
    participant B as Broker
    participant C1 as Consumer 1
    participant C2 as Consumer 2

    B->>C1: Event 1
    B->>C2: Event 2
    C2->>C2: Finish Event 2
    C1->>C1: Finish Event 1
```

Applications that require ordering should consider:

* Partition keys.
* Single-consumer processing.
* Sequence numbers.
* Per-entity ordering.
* Controlled concurrency.
* Version checks.

Ordering guarantees must be verified for the selected broker and consumer configuration.

# 🗁 Apache Kafka Delivery Semantics

Apache Kafka provides producer, broker, and consumer mechanisms that support different delivery guarantees.

Important concepts include:

**Producer acknowledgments**

The `acks` configuration controls the level of broker acknowledgment required for a producer request.

**Idempotent producer**

An idempotent producer helps prevent duplicate records caused by producer retries within Kafka's supported producer semantics.

**Transactions**

Kafka transactions can support atomic writes across multiple Kafka partitions and transactional consumption-production workflows.

**Consumer offsets**

Offsets track consumer progress within partitions.

**At-least-once processing**

A consumer can process a record and then commit its offset. If a failure occurs before the offset is committed, the record may be processed again.

**Exactly-once processing**

Kafka supports transactional processing patterns for certain read-process-write workflows within Kafka. External databases and services require additional coordination.

Example producer configuration:

```javascript
const kafka = require("kafkajs");

const client = new kafka.Kafka({
  clientId: "order-service",
  brokers: ["localhost:9092"]
});

const producer = client.producer({
  idempotent: true
});
```

An idempotent producer does not automatically make arbitrary consumer-side business operations exactly once.

# 🗁 RabbitMQ Delivery Semantics

RabbitMQ supports acknowledgment-based message delivery.

Important mechanisms include:

* Publisher confirms.
* Manual consumer acknowledgments.
* Durable queues.
* Persistent messages.
* Message redelivery.
* Dead-letter exchanges.
* Quorum queues.

Publisher confirms help producers determine whether the broker accepted responsibility for a published message.

Consumer acknowledgments help the broker determine whether a delivered message can be removed from the queue.

For reliable processing, producers and consumers should both handle failures and retries appropriately.

# 🗁 Delivery Semantics and Message Retention

Message retention determines how long messages remain available in a messaging system.

Retention behavior differs by technology.

For example:

* Traditional queues commonly remove messages after successful acknowledgment.
* Kafka retains records according to configured retention policies, independently of whether a consumer has read them.
* Some messaging systems support expiration policies.
* Dead-letter messages may have separate retention settings.

Retention and delivery semantics should be designed together.

# 🗁 Common Failure Scenarios

| Failure Scenario | Possible Result | Design Consideration |
|---|---|---|
| Producer crashes before publishing | Event may never be sent | Transactional outbox |
| Broker fails before durable storage | Message may be lost | Persistence and replication |
| Consumer crashes before processing | Message may be redelivered | Retry handling |
| Consumer crashes after database commit | Duplicate processing | Idempotency |
| Acknowledgment is lost | Redelivery may occur | Deduplication |
| External API times out | Operation outcome may be unknown | Idempotency keys and reconciliation |
| Consumer processes events out of order | Inconsistent state | Ordering controls |

# 🗁 Choosing the Right Delivery Semantics

The appropriate delivery model depends on the business impact of message loss and duplicate processing.

| Requirement | Suitable Approach |
|---|---|
| Occasional message loss is acceptable | At-most-once |
| Message loss must be minimized | At-least-once |
| Duplicate business effects must be prevented | Idempotent processing |
| Reliable database update and event publication | Transactional outbox |
| Duplicate incoming messages must be controlled | Inbox or deduplication |
| Atomic Kafka read-process-write workflow | Kafka transactions |

For many business applications, at-least-once delivery combined with idempotent consumers is a practical and robust design.

# 🗁 Best Practices

* Define delivery guarantees explicitly.
* Understand producer acknowledgment behavior.
* Use durable storage where required.
* Acknowledge messages only after successful processing.
* Design consumers to handle duplicate delivery.
* Use unique message identifiers.
* Implement idempotent business operations.
* Apply bounded retries and backoff.
* Configure dead-letter handling.
* Use transactions for related database changes.
* Consider transactional outbox and inbox patterns.
* Monitor redelivery rates.
* Test consumer crashes and broker failures.
* Understand the difference between delivery guarantees and business-level guarantees.
* Document the boundaries of any exactly-once guarantee.

# 🗁 Practical Example: Reliable Order Processing

Consider an e-commerce platform that publishes order-created events.

The order service writes the order and an outbox event in one database transaction.

An outbox publisher sends the event to a message broker.

The inventory consumer receives the event and uses its unique identifier to prevent duplicate stock reservations.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant D as Order Database
    participant P as Outbox Publisher
    participant B as Message Broker
    participant I as Inventory Consumer
    participant ID as Inventory Database

    O->>D: Save Order and Outbox Event
    D-->>O: Transaction Committed

    P->>D: Read Pending Outbox Event
    D-->>P: Return Event

    P->>B: Publish Order Event
    B-->>P: Publisher Confirmation

    B->>I: Deliver Event
    I->>ID: Check Event Identifier

    alt Event Not Processed
        I->>ID: Reserve Inventory
        I->>ID: Record Processed Event
    else Duplicate Event
        I->>ID: Skip Duplicate Operation
    end

    I-->>B: Acknowledge Message
```

This design combines reliable event publication, at-least-once delivery, and idempotent consumer processing.

It reduces the risk of losing important order events or applying the same inventory operation more than once.

# 🗁 Message Delivery Semantics Checklist

* [ ] Identify the required delivery guarantee.
* [ ] Define acceptable message-loss behavior.
* [ ] Define duplicate-processing behavior.
* [ ] Configure producer acknowledgments.
* [ ] Configure consumer acknowledgments.
* [ ] Enable appropriate message persistence.
* [ ] Use unique message identifiers.
* [ ] Implement idempotent consumers.
* [ ] Configure retry limits.
* [ ] Configure dead-letter handling.
* [ ] Protect database operations with transactions.
* [ ] Consider transactional outbox and inbox patterns.
* [ ] Define message ordering requirements.
* [ ] Monitor delivery failures and redelivery.
* [ ] Test failures at every processing stage.

# 🗁 Summary

Message delivery semantics define how reliably messages move from producers to consumers and what happens when failures occur.

The three major delivery models are:

* **At-most-once:** A message is delivered zero or one times.
* **At-least-once:** A message is delivered one or more times, so duplicate delivery is possible.
* **Exactly-once processing semantics:** Processing effects are applied once within a clearly defined boundary, even if internal delivery or execution is repeated.

Reliable distributed messaging requires more than selecting a delivery model. It also requires appropriate acknowledgments, persistence, retries, idempotency, deduplication, and transactional coordination.

For many business systems, at-least-once delivery combined with idempotent processing provides a practical foundation for reliable message handling.
