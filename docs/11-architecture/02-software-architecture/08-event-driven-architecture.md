# Event-Driven Architecture

Event-Driven Architecture (EDA) is a software architectural pattern in which components communicate by producing, detecting, and reacting to events.

An event represents something significant that has happened in a system. Instead of requiring one component to directly invoke another component's operations, the producer publishes an event that interested consumers can process.

For example, when a customer places an order, an application may publish an `OrderPlaced` event. Other components can independently react to that event by:

* Processing payment.
* Reserving inventory.
* Sending an order confirmation email.
* Updating analytics.
* Creating a shipping request.

This approach reduces direct coupling between components and supports asynchronous processing, scalability, and independent service development.

# 🗁 What Is an Event?

An event is an immutable representation of something that has already happened.

Examples:

* `UserRegistered`
* `OrderPlaced`
* `PaymentCompleted`
* `ProductUpdated`
* `InventoryReserved`
* `InvoiceGenerated`

Events are usually expressed in the past tense because they describe completed facts rather than commands requesting future actions.

Consider the difference:

| Message | Meaning |
|---|---|
| `PlaceOrder` | Request to perform an action |
| `OrderPlaced` | An action that has already happened |
| `SendEmail` | Request to perform an action |
| `EmailSent` | An action that has already happened |

A command expresses intent. An event expresses a fact.

# 🗁 Core Principles

Event-Driven Architecture follows several important principles:

* **Event production:** Components publish events when meaningful changes occur.
* **Event consumption:** Interested components subscribe to and process events.
* **Loose coupling:** Producers do not need direct knowledge of consumers.
* **Asynchronous communication:** Consumers can process events independently.
* **Event immutability:** Published events represent historical facts and should not be modified.
* **Independent scalability:** Event consumers can scale according to their workloads.
* **Eventual consistency:** Different components may reflect an event at different times.

# 🗁 Event-Driven Architecture Diagram

```mermaid
flowchart TD
    U["User Action"] --> O["Order Service"]
    O --> DB["Order Database"]
    O --> EP["Event Publisher"]

    EP --> B["Message Broker"]

    B --> P["Payment Service"]
    B --> I["Inventory Service"]
    B --> E["Email Service"]
    B --> A["Analytics Service"]

    P --> PD["Payment Database"]
    I --> ID["Inventory Database"]
    E --> SMTP["Email Provider"]
    A --> AD["Analytics Storage"]
```

The order service publishes an event after creating an order. Multiple consumers receive that event and perform their respective responsibilities.

# 🗁 Event Producers

An event producer is a component that creates and publishes events.

Examples include:

* An order service publishing `OrderPlaced`.
* An authentication service publishing `UserLoggedIn`.
* An inventory service publishing `StockReserved`.
* A payment service publishing `PaymentCompleted`.

The producer should focus on its own responsibility rather than implementing every operation that follows an event.

Example:

```typescript
interface EventPublisher {
  publish(event: DomainEvent): Promise<void>;
}

interface DomainEvent {
  readonly eventId: string;
  readonly occurredAt: Date;
  readonly eventType: string;
}

class OrderPlaced implements DomainEvent {
  readonly eventType = "OrderPlaced";

  constructor(
    public readonly eventId: string,
    public readonly orderId: string,
    public readonly occurredAt: Date
  ) {}
}
```

The event contains information required by consumers without exposing unnecessary internal implementation details.

# 🗁 Event Consumers

An event consumer subscribes to events and executes a particular operation when an event arrives.

For example, a payment consumer can react to an order event.

```typescript
interface EventHandler<T extends DomainEvent> {
  handle(event: T): Promise<void>;
}

class OrderPlacedPaymentHandler
  implements EventHandler<OrderPlaced> {

  constructor(
    private readonly paymentService: PaymentService
  ) {}

  async handle(event: OrderPlaced): Promise<void> {
    await this.paymentService.processPayment(
      event.orderId
    );
  }
}
```

Consumers should be designed to handle duplicate deliveries safely because most messaging systems do not guarantee exactly-once processing across all application and database boundaries.

# 🗁 Event Channels

An event channel is the communication mechanism through which events are delivered.

Common implementations include:

* Message queues.
* Publish-subscribe topics.
* Event streams.
* In-process event dispatchers.
* Distributed event brokers.

Examples of messaging technologies include:

* RabbitMQ.
* Apache Kafka.
* Amazon EventBridge.
* Google Cloud Pub/Sub.
* Azure Service Bus.
* Redis Streams.

Different technologies provide different delivery, ordering, retention, and scalability characteristics.

# 🗁 Message Broker

A message broker receives messages from producers and delivers them to consumers.

Its responsibilities may include:

* Message routing.
* Queue management.
* Topic management.
* Delivery acknowledgment.
* Message persistence.
* Retry handling.
* Dead-letter routing.
* Consumer coordination.

```mermaid
flowchart LR
    P1["Producer A"] --> B["Message Broker"]
    P2["Producer B"] --> B

    B --> Q1["Queue A"]
    B --> Q2["Queue B"]
    B --> T["Topic C"]

    Q1 --> C1["Consumer A"]
    Q2 --> C2["Consumer B"]
    T --> C3["Consumer C"]
    T --> C4["Consumer D"]
```

A broker is not mandatory in every event-driven system. In-process events and database-backed event dispatching can also implement event-driven communication.

# 🗁 Event Notification

An event notification communicates that something happened, usually with minimal information.

Example:

```json
{
  "eventId": "evt-1001",
  "eventType": "OrderPlaced",
  "occurredAt": "2026-12-02T03:30:00.000Z",
  "orderId": "order-5001"
}
```

Consumers can use the event identifier to retrieve additional information from an API or another data source.

Event notifications reduce message size but may require additional network requests.

# 🗁 Event-Carried State Transfer

Event-Carried State Transfer includes the relevant state required by consumers directly in the event.

Example:

```json
{
  "eventId": "evt-1002",
  "eventType": "ProductUpdated",
  "occurredAt": "2026-12-02T03:35:00.000Z",
  "product": {
    "id": "product-101",
    "name": "Mechanical Keyboard",
    "price": 85,
    "currency": "USD",
    "available": true
  }
}
```

Consumers can update their local representations without requesting the producer's API.

This reduces synchronous dependencies but requires careful event schema design and data governance.

# 🗁 Event Processing Models

# 🗁 Publish-Subscribe

In the publish-subscribe model, producers publish events to a topic, and multiple subscribers independently receive matching events.

```mermaid
flowchart TD
    P["Order Service"] --> T["Order Events Topic"]

    T --> S1["Payment Subscriber"]
    T --> S2["Inventory Subscriber"]
    T --> S3["Email Subscriber"]
    T --> S4["Analytics Subscriber"]
```

Each subscriber processes the event for its own purpose.

Typical use cases include:

* Notifications.
* Analytics.
* Distributed application integration.
* Microservice communication.

# 🗁 Message Queue

In a competing-consumer queue model, multiple consumers can process messages from the same queue.

A message is normally delivered to one consumer in the group for processing.

```mermaid
flowchart TD
    P["Producer"] --> Q["Work Queue"]

    Q --> C1["Consumer 1"]
    Q --> C2["Consumer 2"]
    Q --> C3["Consumer 3"]
```

This model is useful for distributing workloads such as image processing, report generation, and background jobs.

# 🗁 Event Streaming

Event streaming is based on continuous sequences of events.

Events are stored in an ordered log or stream and can be consumed independently.

```mermaid
flowchart LR
    P["Event Producers"] --> S["Event Stream"]
    S --> C1["Consumer Group A"]
    S --> C2["Consumer Group B"]
    S --> C3["Analytics Consumer"]
```

Unlike a conventional queue, a retained event stream can allow consumers to replay historical events.

Apache Kafka is a widely used event streaming platform.

# 🗁 Synchronous vs Asynchronous Event Processing

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| Execution | Immediate | Deferred or independent |
| Response | Usually waits for operation | Can return before processing |
| Coupling | Often stronger temporal coupling | Lower temporal coupling |
| Failure handling | Often immediate | Retry and recovery mechanisms |
| Scalability | Can be constrained by dependencies | Supports independent scaling |
| Example | Direct service call | Message broker event |

Not every event-driven architecture must be asynchronous. An in-process event dispatcher may process events synchronously while still using event-based communication.

# 🗁 Domain Events vs Integration Events

These two event categories serve different architectural purposes.

**Domain Events**

Domain events represent important facts within a domain model.

Examples:

* `OrderConfirmed`
* `InventoryReserved`
* `CustomerAddressChanged`

They communicate domain-level changes and may be used internally by a bounded context.

**Integration Events**

Integration events communicate changes between independently deployed systems or bounded contexts.

Examples:

* `OrderPlacedIntegrationEvent`
* `PaymentCompletedIntegrationEvent`
* `CustomerRegisteredIntegrationEvent`

They are designed for external consumers and require explicit versioning and compatibility considerations.

| Aspect | Domain Event | Integration Event |
|---|---|---|
| Scope | Domain or bounded context | Across system boundaries |
| Purpose | Represent domain facts | Communicate business changes |
| Model | Domain-oriented | Integration contract |
| Delivery | Often internal | Usually distributed |
| Compatibility | Internal model rules | Consumer compatibility matters |

A domain event should not automatically be published as an integration event. An application or integration layer can translate it into an appropriate external contract.

# 🗁 Event Schema Design

An event schema defines the structure and meaning of an event.

A well-designed event generally includes:

* Event identifier.
* Event type.
* Event version.
* Occurrence timestamp.
* Producer or source.
* Correlation identifier.
* Relevant business data.

Example:

```typescript
interface EventEnvelope<T> {
  eventId: string;
  eventType: string;
  eventVersion: number;
  occurredAt: string;
  source: string;
  correlationId?: string;
  payload: T;
}

interface OrderPlacedPayload {
  orderId: string;
  customerId: string;
  totalAmount: number;
  currency: string;
}
```

Example event:

```typescript
const event: EventEnvelope<OrderPlacedPayload> = {
  eventId: "evt-1003",
  eventType: "OrderPlaced",
  eventVersion: 1,
  occurredAt: new Date().toISOString(),
  source: "order-service",
  correlationId: "req-7001",
  payload: {
    orderId: "order-5002",
    customerId: "customer-200",
    totalAmount: 150,
    currency: "USD"
  }
};
```

Event schemas should be treated as public contracts when they cross service boundaries.

# 🗁 Event Versioning

Event schemas evolve as business requirements change.

For example, an initial event may contain:

```json
{
  "orderId": "order-100",
  "total": 100
}
```

A later version may introduce currency:

```json
{
  "orderId": "order-100",
  "total": 100,
  "currency": "USD"
}
```

Common versioning strategies include:

* Additive schema changes.
* Explicit event version fields.
* Versioned event types.
* Schema registry compatibility rules.
* Consumer support for multiple versions.

Prefer backward-compatible changes whenever possible.

Avoid silently changing the meaning or type of existing fields.

# 🗁 Event Ordering

Event ordering determines the sequence in which events are processed.

Consider these events:

1. `OrderPlaced`
2. `PaymentCompleted`
3. `OrderShipped`

Processing them out of order may cause invalid application state.

Ordering strategies include:

* Partitioning events by aggregate identifier.
* Using message sequence numbers.
* Including aggregate versions.
* Serializing processing for specific entities.
* Rejecting stale events.

A global ordering guarantee across all events can be expensive and is often unnecessary. Many systems only require ordering within a particular entity or partition.

# 🗁 Event Delivery Semantics

Message delivery semantics describe how often a consumer may receive a message.

**At-most-once delivery**

A message is delivered zero or one time. Messages may be lost, but duplicates are avoided.

**At-least-once delivery**

A message is delivered one or more times. Consumers must tolerate duplicates.

**Exactly-once processing**

A system provides guarantees that a particular logical event affects the relevant state once within a defined processing boundary.

Exactly-once guarantees require careful coordination of message delivery, state updates, and acknowledgment. They should not be assumed to extend automatically across arbitrary external systems.

# 🗁 Idempotent Event Consumers

An idempotent consumer can process the same event multiple times without producing duplicate business effects.

For example, a payment consumer should not charge a customer twice when it receives the same event again.

A simple deduplication approach uses an inbox table.

```typescript
interface ProcessedEventRepository {
  exists(eventId: string): Promise<boolean>;
  markProcessed(eventId: string): Promise<void>;
}

class PaymentEventHandler {
  constructor(
    private readonly processedEvents: ProcessedEventRepository,
    private readonly paymentService: PaymentService
  ) {}

  async handle(event: OrderPlaced): Promise<void> {
    if (await this.processedEvents.exists(event.eventId)) {
      return;
    }

    await this.paymentService.processPayment(event.orderId);

    await this.processedEvents.markProcessed(event.eventId);
  }
}
```

This simplified example illustrates deduplication but does not make the payment operation and event record atomic. In production, the business operation and inbox record should be coordinated transactionally where possible. External payment providers should also receive stable idempotency keys.

# 🗁 Retry Handling

A consumer may fail because of:

* Temporary database failures.
* Network interruptions.
* External API timeouts.
* Rate limits.
* Service unavailability.

Retry policies can help recover from transient failures.

Common strategies include:

* Fixed-delay retries.
* Exponential backoff.
* Exponential backoff with jitter.
* Limited retry attempts.
* Dead-letter queues.

Example exponential backoff:

```typescript
function calculateRetryDelay(
  attempt: number,
  baseDelay = 1000,
  maximumDelay = 30000
): number {
  const exponentialDelay =
    baseDelay * Math.pow(2, attempt);

  return Math.min(exponentialDelay, maximumDelay);
}
```

Jitter can be added to reduce synchronized retry bursts.

# 🗁 Dead-Letter Queues

A dead-letter queue stores messages that cannot be successfully processed after the configured retry policy.

```mermaid
flowchart TD
    P["Producer"] --> Q["Main Queue"]
    Q --> C["Consumer"]

    C --> D{"Processing Successful?"}

    D -->|Yes| A["Acknowledge"]
    D -->|No| R["Retry"]

    R --> X{"Retry Limit Reached?"}
    X -->|No| Q
    X -->|Yes| DLQ["Dead-Letter Queue"]

    DLQ --> O["Monitoring and Investigation"]
```

Dead-letter queues allow operators to investigate failed messages without blocking normal message processing.

They should have monitoring, retention policies, and a controlled replay process.

# 🗁 Transactional Outbox Pattern

A common reliability problem occurs when an application updates a database and publishes an event as two separate operations.

For example:

1. Save an order to the database.
2. Publish `OrderPlaced` to a broker.

If the database operation succeeds but event publication fails, the order exists without its corresponding event.

The Transactional Outbox pattern addresses this problem.

The application stores both the business change and an event record in the same database transaction. A separate publisher later forwards pending events to the message broker.

```mermaid
flowchart TD
    A["Order Application"] --> T["Database Transaction"]

    T --> O["Orders Table"]
    T --> X["Outbox Table"]

    X --> P["Outbox Publisher"]
    P --> B["Message Broker"]
    B --> C["Event Consumers"]
```

The outbox publisher must handle duplicate publication because a crash can occur after publishing but before marking the outbox record as delivered.

Consumers should therefore remain idempotent.

# 🗁 Event Sourcing

Event Sourcing is a persistence pattern in which state changes are stored as a sequence of events rather than only storing the latest state.

For example, an account balance can be reconstructed from events such as:

* `AccountOpened`
* `MoneyDeposited`
* `MoneyWithdrawn`

```mermaid
flowchart TD
    E1["AccountOpened"] --> S["Event Store"]
    E2["MoneyDeposited"] --> S
    E3["MoneyWithdrawn"] --> S

    S --> P["Replay Events"]
    P --> A["Current Account State"]
```

Event Sourcing is related to Event-Driven Architecture but is not the same thing.

An event-driven system does not need to store every event permanently. An event-sourced system uses the event history as the authoritative source of state.

# 🗁 CQRS and Event-Driven Architecture

Command Query Responsibility Segregation (CQRS) separates operations that change state from operations that read state.

It can be combined with event-driven communication.

```mermaid
flowchart TD
    C["Command"] --> W["Write Model"]
    W --> E["Domain Event"]
    E --> B["Event Broker"]
    B --> P["Projection Handler"]
    P --> R["Read Model"]
    Q["Query"] --> R
    R --> RS["Query Response"]
```

For example, when an order is placed:

* The write model validates and stores the order.
* An event is published.
* A projection handler updates the read model.
* Queries retrieve information from the read model.

This can improve read scalability but introduces eventual consistency and additional operational complexity.

# 🗁 Event-Driven Communication in Microservices

Event-driven communication is especially useful in distributed systems where services need to react to changes without creating direct synchronous dependencies.

For example:

```mermaid
flowchart TD
    O["Order Service"] --> B["Event Broker"]

    B --> P["Payment Service"]
    B --> I["Inventory Service"]

    P --> PB["PaymentCompleted Event"]
    I --> IB["InventoryReserved Event"]

    PB --> B
    IB --> B

    B --> S["Shipping Service"]
    B --> N["Notification Service"]
```

The services communicate through business events instead of requiring the order service to know every downstream operation.

However, event-driven communication does not eliminate dependencies. It changes them from direct service dependencies to event contracts and delivery infrastructure.

# 🗁 Observability

Distributed event-driven systems require visibility into event processing.

Important observability practices include:

* Structured logging.
* Distributed tracing.
* Correlation identifiers.
* Event identifiers.
* Consumer lag monitoring.
* Queue depth monitoring.
* Processing latency metrics.
* Retry and dead-letter metrics.
* Event publication failure tracking.

Useful metrics include:

| Metric | Purpose |
|---|---|
| Event publication rate | Measures producer activity |
| Event consumption rate | Measures consumer throughput |
| Consumer lag | Measures processing delay |
| Queue depth | Measures pending work |
| Processing latency | Measures event handling duration |
| Retry count | Identifies recurring failures |
| Dead-letter count | Identifies permanently failing messages |

Correlation IDs and trace context should be propagated through event metadata to connect related operations across services.

# 🗁 Security

Events may contain sensitive business information, so event infrastructure needs appropriate security controls.

Important considerations include:

* Authentication between producers, brokers, and consumers.
* Authorization for publishing and subscribing.
* Encryption in transit.
* Encryption at rest.
* Sensitive-field minimization.
* Secret management.
* Audit logging.
* Message retention policies.
* Data deletion and privacy requirements.

Avoid publishing credentials, access tokens, or unnecessary personal information in event payloads.

# 🗁 Advantages

* Loose coupling between components.
* Independent consumer scaling.
* Better support for asynchronous workflows.
* Improved integration between services.
* Flexible event routing.
* Potentially better fault isolation.
* Support for event replay when events are retained.
* Easier addition of new consumers without changing producers.

# 🗁 Disadvantages

* Eventual consistency.
* More complex debugging.
* Duplicate message handling.
* Event ordering challenges.
* Schema evolution requirements.
* Additional infrastructure.
* Retry and dead-letter management.
* More difficult end-to-end testing.
* Potentially complicated distributed workflows.

# 🗁 Common Mistakes

* Treating commands and events as interchangeable.
* Publishing events before database transactions are committed.
* Assuming messages are delivered exactly once.
* Ignoring duplicate event delivery.
* Creating tightly coupled event schemas.
* Publishing too much internal implementation data.
* Failing to version integration events.
* Ignoring event ordering requirements.
* Retrying permanent failures indefinitely.
* Building event-driven infrastructure for simple synchronous workflows without a clear need.

# 🗁 When to Use Event-Driven Architecture

EDA is a good fit when:

* Multiple components need to react to the same business event.
* Background processing is important.
* Services need independent scaling.
* Integrations span multiple systems.
* Long-running workflows are required.
* Producers and consumers should remain independently deployable.
* Event history or replay provides business value.

It may be unnecessary when a small application has simple operations, immediate consistency requirements, and very few independent components.

# 🗁 Implementation Checklist

* [ ] Identify meaningful business events.
* [ ] Separate commands from events.
* [ ] Define stable event schemas.
* [ ] Identify event producers and consumers.
* [ ] Select suitable messaging infrastructure.
* [ ] Define delivery and acknowledgment semantics.
* [ ] Implement idempotent consumers.
* [ ] Configure retry policies.
* [ ] Configure dead-letter queues.
* [ ] Consider the transactional outbox pattern.
* [ ] Define event versioning rules.
* [ ] Establish ordering requirements.
* [ ] Add monitoring and distributed tracing.
* [ ] Apply event security controls.
* [ ] Test failure and recovery scenarios.

# 🗁 Knowledge Check

1. What is Event-Driven Architecture?
2. What is the difference between a command and an event?
3. What responsibilities does an event producer have?
4. What is the role of a message broker?
5. How does publish-subscribe differ from a competing-consumer queue?
6. What is the difference between domain events and integration events?
7. What does at-least-once delivery mean?
8. Why should consumers be idempotent?
9. What problem does the transactional outbox pattern solve?
10. How does Event Sourcing differ from Event-Driven Architecture?
11. What is consumer lag?
12. Why is event schema versioning important?

# 🗁 Practical Exercises

**Exercise: Build an Order Event System**

Create a simple order processing system.

Requirements:

* Create an order service.
* Publish an `OrderPlaced` event.
* Create a payment consumer.
* Create an inventory consumer.
* Create an email notification consumer.
* Track event identifiers.
* Implement duplicate event protection.
* Add retry handling.
* Add a dead-letter queue.
* Record processing outcomes.

**Exercise: Implement the Transactional Outbox**

Create an order database table and an outbox table.

Requirements:

* Save the order and outbox event in one transaction.
* Implement a background outbox publisher.
* Publish pending events to a broker.
* Track publication status.
* Handle publisher failures.
* Prevent duplicate business effects through consumer idempotency.

**Exercise: Compare Communication Models**

Implement the same workflow using:

* Direct synchronous service calls.
* Publish-subscribe messaging.
* A competing-consumer queue.

Compare coupling, processing latency, failure handling, and operational complexity.

# 🗁 Summary

Event-Driven Architecture enables software components to communicate through events representing meaningful changes.

Producers publish events, and consumers independently react to them through event channels, queues, topics, or streams.

The architecture supports loose coupling, asynchronous workflows, and independent scaling. However, it also introduces challenges involving eventual consistency, message delivery, ordering, retries, schema evolution, and observability.

Reliable implementations combine stable event contracts with idempotent consumers, appropriate delivery guarantees, and patterns such as the transactional outbox.
