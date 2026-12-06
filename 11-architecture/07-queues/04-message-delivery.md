# Message Delivery

Message delivery describes how messages move from producers through a messaging system to consumers, including how the system handles successful processing, failures, acknowledgements, and redelivery.

Understanding message delivery is essential for building reliable distributed applications because network failures, consumer crashes, and processing errors can affect whether messages are successfully handled.

# 🗁 What Is Message Delivery?

Message delivery is the process of transferring a message from a messaging destination to a consumer for processing.

A typical delivery process involves:

1. A producer publishes a message.
2. The broker accepts the message.
3. The message becomes available in a queue.
4. A consumer receives the message.
5. The consumer processes the message.
6. The consumer acknowledges successful processing.
7. The broker removes or marks the message as completed according to its delivery model.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as Queue
    participant C as Consumer

    P->>Q: Publish Message
    Q-->>P: Publish Confirmation
    C->>Q: Request Message
    Q-->>C: Deliver Message
    C->>C: Process Message
    C->>Q: Acknowledge
    Q-->>C: Acknowledgement Accepted
```

The exact sequence depends on the messaging technology and its configuration.

# 🗁 Message Delivery Lifecycle

A message typically moves through several states during delivery.

**Created**

The producer creates a message containing the required payload and metadata.

**Published**

The producer sends the message to the broker.

**Accepted**

The broker accepts the message and stores or routes it according to its configuration.

**Available**

The message becomes available for consumer retrieval.

**In Flight**

The message has been delivered to a consumer but has not yet been acknowledged.

**Acknowledged**

The consumer confirms successful processing.

**Completed**

The broker considers the message successfully handled and removes it or marks it as completed.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Published
    Published --> Accepted
    Accepted --> Available
    Available --> InFlight
    InFlight --> Acknowledged: Success
    InFlight --> Available: Redelivery
    Acknowledged --> Completed
    Completed --> [*]
```

Some systems use different internal states or combine several of these stages.

# 🗁 Delivery Semantics

Delivery semantics define the guarantees a messaging system provides when transferring messages to consumers.

The three commonly discussed delivery models are:

* At-most-once delivery.
* At-least-once delivery.
* Exactly-once delivery.

These models describe message delivery guarantees, not necessarily the correctness of the business operation performed by a consumer.

# 🗁 At-Most-Once Delivery

At-most-once delivery means a message is delivered zero or one times.

The system does not retry a message when delivery or processing fails under this model.

A message may be lost, but duplicate delivery is avoided by the delivery strategy.

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer

    Q->>C: Deliver Message
    Note over C: Processing Fails
    Note over Q,C: No Redelivery
```

**Advantages**

* Lower duplicate-processing risk.
* Simpler consumer behavior.
* Potentially lower processing overhead.

**Disadvantages**

* Messages may be lost.
* Processing failures may not be recovered automatically.
* Unsuitable for workflows requiring guaranteed completion.

**Common use cases**

* Non-critical telemetry.
* Best-effort notifications.
* Some real-time metrics pipelines.

# 🗁 At-Least-Once Delivery

At-least-once delivery means the system attempts to deliver a message one or more times until it is successfully acknowledged or otherwise reaches a configured terminal condition.

A message may be delivered multiple times.

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer

    Q->>C: Deliver Message
    C->>C: Processing Fails
    Note over Q,C: Message Not Acknowledged
    Q->>C: Redeliver Message
    C->>C: Process Successfully
    C->>Q: Acknowledge
```

**Advantages**

* Supports recovery from temporary failures.
* Reduces the likelihood of losing unprocessed messages.
* Suitable for important background jobs.

**Disadvantages**

* Duplicate messages are possible.
* Consumers must handle repeated processing safely.
* Retry and acknowledgement policies require careful configuration.

**Common use cases**

* Order processing.
* Payment workflows.
* Background jobs.
* Data synchronization.
* Notification delivery.

At-least-once delivery is common in distributed queue systems.

# 🗁 Exactly-Once Delivery

Exactly-once delivery is commonly used to describe a guarantee that a message or its effects are processed exactly once within a defined system boundary.

In practice, this guarantee is difficult to achieve across independent services, databases, and external APIs.

A messaging platform may provide exactly-once processing capabilities within particular transactions or supported boundaries. That does not automatically guarantee exactly-once business effects across the entire application.

```mermaid
flowchart TD
    A["Message Published"] --> B["Transactional Processing"]
    B --> C{"Operation Committed?"}
    C -->|Yes| D["Record Processing Result"]
    C -->|No| E["Retry or Recovery"]
    E --> B
    D --> F["Completed"]
```

**Advantages**

* Helps prevent duplicate effects within supported transactional boundaries.
* Useful for financial and event-processing workflows.
* Simplifies certain processing guarantees.

**Challenges**

* Requires coordination between message processing and state changes.
* Often depends on broker-specific transactions.
* External side effects may remain outside the guarantee.
* Can introduce additional implementation complexity.

**Common use cases**

* Transactional event processing.
* Financial data pipelines.
* Stateful stream processing.
* Systems requiring strong processing guarantees.

# 🗁 Delivery Semantics Comparison

| Characteristic | At-Most-Once | At-Least-Once | Exactly-Once |
|---|---|---|---|
| Delivery count | Zero or one | One or more | Exactly one within defined scope |
| Message loss | Possible | Reduced with correct configuration | Prevented within supported guarantees |
| Duplicate delivery | Avoided by model | Possible | Prevented within supported scope |
| Retry behavior | Generally absent | Supported | Transactional or coordinated |
| Implementation complexity | Lower | Moderate | Higher |
| Consumer idempotency | Still useful | Essential | Still useful for external effects |

# 🗁 Message Acknowledgement

An acknowledgement is a signal sent by a consumer to indicate that a message has been successfully handled according to the messaging system's acknowledgement model.

Acknowledgements allow brokers to determine whether messages should be removed, retained, or made available again.

Common acknowledgement approaches include:

**Automatic Acknowledgement**

The broker or client library considers a message acknowledged automatically according to its configured delivery behavior.

This can be convenient, but depending on the implementation, a message may be considered complete before business processing actually finishes.

**Manual Acknowledgement**

The consumer explicitly acknowledges a message after successful processing.

```javascript
async function handleMessage(message) {
  try {
    await processOrder(message);

    await message.ack();
  } catch (error) {
    await message.nack();
  }
}
```

This is illustrative pseudocode. Actual acknowledgement APIs vary by messaging platform.

**Batch Acknowledgement**

A consumer acknowledges multiple messages together when supported.

Batch acknowledgement can improve throughput, but acknowledgement boundaries must be selected carefully to avoid incorrectly marking unprocessed messages as complete.

# 🗁 Positive and Negative Acknowledgements

Consumers commonly use positive or negative acknowledgement operations.

**Positive Acknowledgement (ACK)**

Indicates that the message was successfully processed.

**Negative Acknowledgement (NACK)**

Indicates that the message was not successfully processed.

Depending on broker configuration, a negatively acknowledged message may be:

* Requeued for another attempt.
* Rejected without requeueing.
* Routed to a dead-letter destination.
* Discarded.

```mermaid
flowchart TD
    A["Consumer Receives Message"] --> B["Process Message"]
    B --> C{"Processing Successful?"}
    C -->|Yes| D["ACK"]
    C -->|No| E["NACK"]
    E --> F{"Requeue?"}
    F -->|Yes| G["Return to Queue"]
    F -->|No| H["Dead-Letter or Discard"]
```

Negative acknowledgement behavior is broker-specific.

# 🗁 Message Redelivery

Redelivery occurs when a previously delivered message becomes available to a consumer again.

Common reasons include:

* Consumer crashes before acknowledgement.
* Processing exceeds the visibility timeout.
* Network connection is interrupted.
* Consumer explicitly rejects or requeues the message.
* Broker detects an incomplete delivery.

Example:

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer

    Q->>C: Deliver Message A
    C->>C: Begin Processing
    Note over C: Consumer Crashes
    Note over Q: Acknowledgement Not Received
    Q->>C: Redeliver Message A
    C->>C: Process Message A
    C->>Q: ACK
```

Redelivery is important for reliability, but consumers must be prepared for duplicate execution.

# 🗁 Visibility Timeout

A visibility timeout is a period during which a delivered message is temporarily hidden from other consumers.

If the consumer does not successfully complete the message before the timeout expires, the message may become visible again.

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer

    C->>Q: Receive Message
    Q-->>C: Deliver Message
    Note over Q: Visibility Timeout Starts
    C->>C: Process Message
    C->>Q: Delete or Acknowledge Message
    Note over Q: Message No Longer Available
```

If processing exceeds the visibility timeout:

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C1 as Consumer 1
    participant C2 as Consumer 2

    C1->>Q: Receive Message
    Q-->>C1: Message Delivered
    Note over Q: Visibility Timeout Expires
    Q->>C2: Redeliver Message
    Note over C1,C2: Both Consumers May Process It
```

Visibility timeouts are particularly important in systems such as Amazon SQS.

The timeout should account for normal processing duration, but excessively long timeouts can delay recovery after consumer failures.

Some systems support extending the visibility timeout while processing is underway.

# 🗁 Message Retention

Message retention determines how long messages remain stored in a messaging system.

Retention policies differ between queue-based and event-streaming systems.

In traditional queues, successfully acknowledged messages are commonly removed.

Unprocessed messages may remain until they are consumed, expire, or reach a configured retention limit.

In event-streaming systems, messages may remain available for a configured retention period even after consumers have read them.

Retention decisions should consider:

* Message importance.
* Storage capacity.
* Recovery requirements.
* Replay requirements.
* Regulatory requirements.
* Message expiration policies.

# 🗁 Duplicate Message Delivery

Duplicate delivery occurs when the same logical message is delivered more than once.

For example:

1. A consumer receives a payment-processing message.
2. The payment operation succeeds.
3. The consumer crashes before acknowledging the message.
4. The broker redelivers the message.
5. The consumer receives the same payment operation again.

This can result in duplicate business effects unless processing is designed safely.

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer
    participant P as Payment Service

    Q->>C: Payment Message
    C->>P: Charge Customer
    P-->>C: Payment Successful
    Note over C: Consumer Crashes Before ACK
    Q->>C: Redeliver Message
    C->>P: Charge Customer Again
```

Common solutions include:

* Idempotency keys.
* Message identifiers.
* Deduplication records.
* Database uniqueness constraints.
* Transactional processing.
* Safe retry handling.

# 🗁 Idempotent Message Processing

An operation is idempotent when executing it multiple times produces the same intended final result as executing it once.

For example, updating an order to a specific status is generally easier to make idempotent than repeatedly charging a payment method.

```javascript
async function processPayment(message) {
  const existing = await paymentRepository.findByMessageId(
    message.messageId
  );

  if (existing) {
    return existing;
  }

  return paymentRepository.create({
    messageId: message.messageId,
    orderId: message.orderId,
    amount: message.amount
  });
}
```

This is illustrative application logic. In production, the lookup and creation should be protected by an appropriate database transaction or unique constraint to prevent concurrent duplicate processing.

Idempotency is especially important for at-least-once delivery systems.

# 🗁 Delivery Guarantees and Business Transactions

Message delivery and database transactions are separate concerns.

Consider a consumer that updates a database and then acknowledges a message.

```mermaid
flowchart TD
    A["Receive Message"] --> B["Update Database"]
    B --> C["Database Commit"]
    C --> D["Acknowledge Message"]
    D --> E["Complete"]
```

If the database update succeeds but the acknowledgement fails, the message may be delivered again.

The consumer must prevent the repeated delivery from producing duplicate business effects.

If the acknowledgement happens before the database commit, a crash may cause the message to be lost from the queue even though the business operation was never completed.

This is why processing order, transaction boundaries, and idempotency must be designed together.

# 🗁 Publisher Confirmations

Publisher confirmations allow a producer to determine whether the broker accepted a published message.

They are different from consumer acknowledgements.

| Mechanism | Purpose | Sent By |
|---|---|---|
| Publisher confirmation | Confirms broker acceptance | Broker |
| Consumer acknowledgement | Confirms successful message handling | Consumer |

For example, RabbitMQ supports publisher confirms to help producers detect publishing failures.

A producer should not assume that a successful local network write automatically means the broker has durably accepted the message.

# 🗁 Delivery Guarantees in Common Technologies

Different technologies implement delivery guarantees differently.

| Technology | Relevant Delivery Behavior |
|---|---|
| RabbitMQ | Acknowledgements, publisher confirms, redelivery |
| Amazon SQS Standard | At-least-once delivery |
| Amazon SQS FIFO | Ordered message groups and deduplication features |
| Apache Kafka | Producer acknowledgements, consumer offsets, transactional processing |
| Redis Streams | Consumer groups and pending-entry tracking |
| Azure Service Bus | Peek-lock and receive-and-delete modes |

Always verify the exact guarantees, limitations, and configuration options of the selected technology.

# 🗁 Choosing the Right Delivery Model

Choose delivery semantics according to business requirements.

**At-Most-Once**

Use when occasional message loss is acceptable and duplicate processing must be avoided.

**At-Least-Once**

Use when processing should be retried and consumers can safely handle duplicate messages.

**Exactly-Once Capabilities**

Use when a technology provides a suitable transactional guarantee within the required processing boundary.

For most business-oriented queue consumers, at-least-once delivery combined with idempotent processing is a practical design approach.

# 🗁 Best Practices

* Understand the broker's delivery semantics.
* Use manual acknowledgements when processing completion must control message removal.
* Acknowledge messages only after required work succeeds.
* Make consumers idempotent.
* Use unique message identifiers.
* Configure visibility timeouts or acknowledgement timeouts appropriately.
* Handle redelivery safely.
* Monitor acknowledgement failures.
* Distinguish publisher confirmations from consumer acknowledgements.
* Define message retention policies.
* Test consumer crashes and network interruptions.
* Coordinate database transactions with message acknowledgement.

# 🗁 Summary

Message delivery defines how messages reach consumers and how the messaging system handles successful processing and failures.

The most important concepts include:

* At-most-once delivery.
* At-least-once delivery.
* Exactly-once processing guarantees.
* Positive and negative acknowledgements.
* Message redelivery.
* Visibility timeouts.
* Message retention.
* Duplicate delivery and idempotency.
* Publisher confirmations.

Understanding delivery guarantees is essential before designing retry mechanisms and dead-letter handling.
