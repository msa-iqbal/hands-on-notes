# Events

Events are a fundamental concept in modern backend architecture. They allow services and components to communicate by announcing that something has happened without requiring every interested component to communicate directly with the component that performed the action.

In an event-driven system, a service publishes an event, and one or more consumers react to it asynchronously.

For example, when a customer places an order:

* The order service creates the order.
* The order service publishes an `order.created` event.
* The inventory service reserves stock.
* The notification service sends an order confirmation.
* The analytics service records the order.

The order service does not need to know which services are interested in the event.

Understanding events is essential when building scalable, loosely coupled, distributed backend systems.

# 🗁 What Is an Event?

An event is an immutable record that describes something that has already happened.

Examples:

* `user.registered`
* `order.created`
* `payment.completed`
* `payment.failed`
* `product.updated`
* `shipment.dispatched`
* `subscription.cancelled`

Events represent facts rather than instructions.

For example:

```json
{
  "eventType": "order.created",
  "occurredAt": "2026-11-22T10:30:00.000Z",
  "payload": {
    "orderId": "order_123",
    "customerId": "user_456",
    "total": 149.99
  }
}
```

This event communicates that an order was created. It does not ask another service to create an order.

# 🗁 Event vs Command vs Query

These concepts have different responsibilities.

| Concept | Meaning | Example |
| --- | --- | --- |
| Event | Something happened | `order.created` |
| Command | Request to perform an action | `CreateOrder` |
| Query | Request to retrieve information | `GetOrderById` |

**Command:**

```json
{
  "type": "CreateOrder",
  "payload": {
    "customerId": "user_456",
    "productId": "product_789"
  }
}
```

A command expresses intent. It may succeed or fail.

**Event:**

```json
{
  "type": "order.created",
  "payload": {
    "orderId": "order_123",
    "customerId": "user_456"
  }
}
```

An event records a fact. It should not be interpreted as a request to perform the original action again.

**Query:**

```json
{
  "type": "GetOrderById",
  "payload": {
    "orderId": "order_123"
  }
}
```

A query requests information and should not change application state.

# 🗁 Types of Events

Events can be categorized according to their purpose and architectural boundaries.

**Domain Events**

Domain events represent meaningful business occurrences inside a domain.

Examples:

* `OrderPlaced`
* `PaymentAuthorized`
* `InventoryReserved`
* `CustomerRegistered`

They communicate changes that matter to the business domain.

A domain event might be represented as:

```typescript
interface OrderPlaced {
  orderId: string;
  customerId: string;
  totalAmount: number;
  occurredAt: Date;
}
```

Domain events are particularly useful in domain-driven design (DDD).

**Integration Events**

Integration events communicate business facts between separate services or bounded contexts.

For example:

```json
{
  "eventType": "order.created",
  "payload": {
    "orderId": "order_123",
    "customerId": "user_456",
    "totalAmount": 149.99
  }
}
```

An order service might publish this event so that payment, inventory, and notification services can react independently.

Integration events are generally designed around stable service contracts rather than internal domain models.

**System or Technical Events**

System events communicate technical or infrastructure-related occurrences.

Examples:

* `worker.started`
* `worker.failed`
* `cache.invalidated`
* `connection.established`
* `deployment.completed`

These events are useful for monitoring, automation, infrastructure management, and operational workflows.

# 🗁 Event Naming Conventions

Event names should describe facts that have already happened.

Common conventions include:

**Dot-separated names:**

```text
user.registered
order.created
payment.completed
inventory.reserved
```

**PascalCase names:**

```text
UserRegistered
OrderCreated
PaymentCompleted
InventoryReserved
```

For integration events, dot-separated names are common because they provide a consistent event-type namespace.

Good event names:

```text
order.created
payment.authorized
shipment.dispatched
subscription.cancelled
```

Avoid ambiguous names:

```text
order.process
payment.action
user.change
```

An event name should communicate what happened without requiring consumers to inspect the payload to understand its basic meaning.

# 🗁 Event Structure and Envelope

An event envelope is a standardized structure that wraps event-specific data.

It separates common metadata from the actual event payload.

A typical event envelope contains:

| Field | Purpose |
| --- | --- |
| `eventId` | Unique event identifier |
| `eventType` | Event name or type |
| `schemaVersion` | Payload schema version |
| `occurredAt` | Time the event occurred |
| `aggregateId` | Identifier of the affected aggregate |
| `correlationId` | Identifier connecting related operations |
| `causationId` | Identifier of the event or command that caused this event |
| `traceId` | Distributed tracing identifier |
| `source` | Producing service or application |
| `payload` | Event-specific business data |
| `metadata` | Additional contextual information |

Example:

```json
{
  "eventId": "evt_01JABC123",
  "eventType": "order.created",
  "schemaVersion": 1,
  "occurredAt": "2026-11-22T10:30:00.000Z",
  "aggregateId": "order_123",
  "correlationId": "req_789",
  "causationId": "cmd_456",
  "traceId": "trace_abc",
  "source": "order-service",
  "payload": {
    "orderId": "order_123",
    "customerId": "user_456",
    "totalAmount": 149.99,
    "currency": "USD"
  },
  "metadata": {
    "environment": "production"
  }
}
```

The exact envelope depends on the application and messaging infrastructure. A consistent envelope makes events easier to process, trace, validate, and evolve.

# 🗁 Designing Event Payloads

An event payload contains the business information consumers need.

There are two common payload approaches.

**Full-State Events**

A full-state event includes a representation of the entity after a change.

Example:

```json
{
  "eventType": "product.updated",
  "payload": {
    "productId": "product_123",
    "name": "Mechanical Keyboard",
    "price": 89.99,
    "stock": 45,
    "status": "active"
  }
}
```

Advantages:

* Consumers can reconstruct the represented state from the event.
* Consumers may need fewer additional API requests.
* Useful for synchronizing read models.

Disadvantages:

* Payloads can become large.
* They may expose unnecessary information.
* Different consumers may not need every field.

**Delta Events**

A delta event describes only what changed.

Example:

```json
{
  "eventType": "product.price_changed",
  "payload": {
    "productId": "product_123",
    "previousPrice": 79.99,
    "newPrice": 89.99
  }
}
```

Advantages:

* Smaller payloads.
* Clear representation of a specific business change.
* Consumers receive focused information.

Disadvantages:

* Consumers may need previous state.
* Applying events in the wrong order can produce incorrect results.
* Reconstructing current state requires processing changes correctly.

Choose the payload style according to consumer requirements, data sensitivity, and consistency needs.

**Payload Design Guidelines**

* Include enough information for consumers to process the event.
* Avoid exposing internal database structures unnecessarily.
* Use stable identifiers instead of relying on mutable names.
* Keep field names and data types consistent.
* Avoid unnecessary personally identifiable information (PII).
* Document required and optional fields.
* Prefer explicit units and currency codes.
* Do not include secrets, access tokens, or credentials.

# 🗁 Event Immutability

Events should be immutable facts.

Once an event has been published, its meaning and original contents should not be changed.

For example:

```text
order.created
payment.authorized
payment.completed
```

If an order is later cancelled, publish another event:

```text
order.cancelled
```

Do not modify the original `order.created` event to make it appear that the order was never created.

Immutability provides several benefits:

* Reliable historical records.
* Easier debugging and auditing.
* Predictable event replay.
* Better traceability.
* Consistent behavior across consumers.

If a previously published event contains incorrect information, publish a correction or compensating event with a clear relationship to the original event.

# 🗁 Event Schema and Versioning

An event schema defines the structure, field names, data types, and constraints of an event.

For example:

```typescript
interface OrderCreatedV1 {
  orderId: string;
  customerId: string;
  totalAmount: number;
}
```

Over time, requirements change.

A new version might introduce a currency field:

```typescript
interface OrderCreatedV2 {
  orderId: string;
  customerId: string;
  totalAmount: number;
  currency: string;
}
```

Consumers must remain compatible with the events they receive.

**Common Schema Evolution Strategies**

* Add optional fields when possible.
* Avoid removing fields that existing consumers depend on.
* Avoid changing the meaning of existing fields.
* Avoid changing a field's data type without a compatibility plan.
* Document deprecated fields before removing them.
* Use explicit schema versions when necessary.

**Schema Compatibility**

| Compatibility | Meaning |
| --- | --- |
| Backward | New consumers can read older events |
| Forward | Older consumers can read newer events |
| Full | Both backward and forward compatible |
| Breaking | Existing consumers may fail without changes |

Compatibility depends on the serialization format and schema rules.

Common schema formats include:

* JSON Schema
* Apache Avro
* Protocol Buffers (Protobuf)

A schema registry can store and validate event schemas, enforce compatibility policies, and help producers and consumers coordinate schema evolution.

Consumers should generally tolerate unknown optional fields rather than assuming every event contains exactly the fields they currently know.

# 🗁 Event-Driven Architecture

Event-driven architecture (EDA) is an architectural style in which components communicate by producing and consuming events.

A typical architecture looks like this:

```text
                 ┌─────────────────┐
                 │   API Gateway   │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │  Order Service  │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Message Broker │
                 └────────┬────────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
              ▼           ▼           ▼
         ┌─────────┐ ┌─────────┐ ┌──────────┐
         │Inventory│ │Payment  │ │Notification│
         │ Service │ │ Service │ │  Service   │
         └─────────┘ └─────────┘ └──────────┘
```

The producer publishes an event to a broker. The broker delivers it to interested consumers.

This architecture provides:

* Loose coupling between services.
* Independent service deployment.
* Asynchronous processing.
* Event fan-out to multiple consumers.
* Better scalability for independent workloads.
* Opportunities for event-driven automation.

However, event-driven systems also introduce complexity:

* Eventual consistency.
* Duplicate delivery.
* Out-of-order processing.
* Distributed debugging.
* Retry and failure handling.
* Schema compatibility.
* More complicated testing.

Events are useful when multiple components need to react independently to business changes.

# 🗁 Publishing Events Reliably

One of the most important problems in event-driven systems is ensuring that database changes and event publishing remain consistent.

Consider this workflow:

```typescript
await db.order.create({
  data: orderData
});

await messageBroker.publish("order.created", event);
```

There are two independent operations:

* Saving the order to the database.
* Publishing the event to the broker.

What happens if the database operation succeeds but the broker is unavailable?

The order exists, but consumers never receive the event.

What happens if the broker publishes the event but the application fails before completing its database operation?

Consumers may receive an event describing an order that does not exist.

This problem is known as the dual-write problem.

**Transactional Outbox Pattern**

The transactional outbox pattern solves this problem by storing the business change and the event record in the same database transaction.

Instead of publishing directly to the broker, the application writes the event into an outbox table.

Example database tables:

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    total_amount DECIMAL(12, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    event_type VARCHAR(255) NOT NULL,
    aggregate_id UUID NOT NULL,
    payload JSONB NOT NULL,
    occurred_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMP NULL
);
```

The application performs both database writes in one transaction:

```sql
BEGIN;

INSERT INTO orders (
    id,
    customer_id,
    total_amount
)
VALUES (
    '11111111-1111-1111-1111-111111111111',
    '22222222-2222-2222-2222-222222222222',
    149.99
);

INSERT INTO outbox_events (
    id,
    event_type,
    aggregate_id,
    payload
)
VALUES (
    '33333333-3333-3333-3333-333333333333',
    'order.created',
    '11111111-1111-1111-1111-111111111111',
    '{"orderId":"11111111-1111-1111-1111-111111111111","totalAmount":149.99}'
);

COMMIT;
```

If the transaction fails, neither record is committed.

If it succeeds, the order and its corresponding outbox event are both persisted.

**Outbox Relay**

A separate worker reads unpublished outbox records and publishes them to the message broker.

```typescript
async function publishOutboxEvents() {
  const events = await db.outboxEvent.findMany({
    where: {
      publishedAt: null
    },
    orderBy: {
      occurredAt: "asc"
    },
    take: 100
  });

  for (const event of events) {
    await messageBroker.publish(
      event.eventType,
      event.payload
    );

    await db.outboxEvent.update({
      where: {
        id: event.id
      },
      data: {
        publishedAt: new Date()
      }
    });
  }
}
```

This is simplified pseudocode. A production relay must account for concurrent workers, locking, broker acknowledgments, retries, and duplicate publication.

For example, if the broker accepts an event but the relay crashes before updating `publishedAt`, the same event may be published again.

Therefore, the transactional outbox provides reliable persistence of publication intent, but it does not automatically guarantee exactly-once delivery.

Consumers must be idempotent.

**Change Data Capture (CDC)**

Change Data Capture is another approach to processing outbox records.

A CDC tool observes database transaction logs and forwards committed changes to downstream systems.

Examples include:

* Debezium
* PostgreSQL logical decoding
* Database-native change streams

CDC can reduce the need for polling and provide efficient outbox event delivery.

# 🗁 Consuming Events Reliably

A consumer receives events and performs application-specific work.

Example:

```typescript
interface OrderCreatedEvent {
  eventId: string;
  eventType: "order.created";
  payload: {
    orderId: string;
    customerId: string;
    totalAmount: number;
  };
}

async function handleOrderCreated(
  event: OrderCreatedEvent
) {
  console.log("Processing order:", event.payload.orderId);
}
```

A consumer should acknowledge a message only after its required processing has completed successfully.

The exact acknowledgment mechanism depends on the broker.

**Delivery Semantics**

| Delivery model | Behavior |
| --- | --- |
| At-most-once | An event may be lost, but is not intentionally redelivered |
| At-least-once | An event is delivered one or more times |
| Exactly-once | Processing is guaranteed once within a defined system boundary |

At-least-once delivery is common in distributed messaging systems.

It is reliable, but consumers must handle duplicate messages.

Also, exactly-once guarantees provided by a broker do not automatically extend to external databases, payment providers, emails, or other side effects.

**Idempotent Consumers**

An idempotent operation can be executed multiple times without changing the final result beyond its first successful execution.

For example, if an order confirmation event is delivered three times, the system should not create three separate fulfillment records.

A common solution is to maintain a table of processed event identifiers.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A consumer can process an event and record its identifier in the same database transaction:

```typescript
async function consumeOrderCreated(
  event: OrderCreatedEvent
) {
  await db.$transaction(async (tx) => {
    const existing = await tx.processedEvent.findUnique({
      where: {
        eventId: event.eventId
      }
    });

    if (existing) {
      return;
    }

    await tx.fulfillment.create({
      data: {
        orderId: event.payload.orderId,
        status: "pending"
      }
    });

    await tx.processedEvent.create({
      data: {
        eventId: event.eventId
      }
    });
  });
}
```

The unique constraint on `eventId` protects against concurrent duplicate processing. In production, handle unique-constraint conflicts as duplicate deliveries and acknowledge them appropriately.

For external side effects, such as charging a payment provider or sending an email, a local database transaction alone cannot guarantee exactly-once execution. Use provider-supported idempotency keys or another reliable coordination strategy.

# 🗁 Event Ordering

Events may be delivered in an order different from the order in which they were created.

Consider:

```text
order.created
order.paid
order.shipped
```

A consumer might receive:

```text
order.created
order.shipped
order.paid
```

This can happen because of concurrent processing, multiple partitions, retries, or network delays.

**Ordering Strategies**

* Partition events by aggregate identifier.
* Use sequence numbers for events belonging to the same aggregate.
* Process events sequentially when order matters.
* Detect and handle stale events.
* Design consumers to tolerate out-of-order delivery where possible.

For example:

```json
{
  "eventType": "order.status_changed",
  "aggregateId": "order_123",
  "sequenceNumber": 5,
  "payload": {
    "status": "shipped"
  }
}
```

A consumer can track the latest sequence number it has processed.

If it receives sequence number `4` after processing `5`, it can recognize that the event is stale or out of order.

Ordering guarantees are usually limited to a specific scope, such as a Kafka partition or a broker queue. Global ordering across an entire distributed system is expensive and generally unnecessary.

# 🗁 Eventual Consistency

Event-driven systems commonly use eventual consistency.

This means different services may temporarily hold different views of the same business information, but those views should converge after successful event processing.

Example:

```text
Order Service:
Order created
     │
     ▼
Publishes order.created
     │
     ▼
Message Broker
     │
     ├───────────────┐
     ▼               ▼
Inventory Service  Analytics Service
Stock reserved     Order recorded
```

Immediately after order creation:

* The order service knows the order exists.
* The inventory service may not have reserved the stock yet.
* The analytics service may not have recorded the order yet.

After processing completes, the services reach their expected states.

This is different from synchronous consistency, where a request may wait for all required operations to finish before returning.

Applications should communicate asynchronous processing states clearly when immediate consistency is not guaranteed.

# 🗁 Events and Event Sourcing

Event-driven architecture and event sourcing are related, but they are not the same thing.

**Event-Driven Architecture**

Events are used to communicate changes between application components.

The primary database may still store the current state of each entity.

Example:

```text
orders table
  order_id
  status
  total_amount
```

An event is published whenever the order changes.

**Event Sourcing**

Event sourcing stores an entity's state as a sequence of events.

Instead of treating the latest database row as the only source of truth, the application reconstructs the current state by applying historical events.

Example:

```text
OrderCreated
PaymentCompleted
OrderShipped
OrderDelivered
```

The current order state can be derived by replaying these events.

| Event-driven architecture | Event sourcing |
| --- | --- |
| Uses events for communication | Uses events as the source of truth |
| May store current state in regular tables | Stores an event history |
| Events can be integration messages | Events represent persisted state transitions |
| Does not require replay to reconstruct state | Replay is a core capability |

A system can use event-driven architecture without implementing event sourcing.

# 🗁 Event Replay

Event replay means processing previously stored events again.

Replay is useful for:

* Rebuilding read models.
* Recovering a consumer after failure.
* Recalculating derived data.
* Migrating data into a new service.
* Debugging historical processing behavior.

For example, an analytics service might rebuild its reporting database by consuming retained order events again.

However, replay introduces important considerations:

* Consumers must be safe to replay.
* External side effects must not be repeated accidentally.
* Event schemas must remain understandable.
* Historical events must be retained for the required period.
* Consumers may need a separate replay mode or destination.

Replaying an event to rebuild a database should not accidentally charge a customer or send an old confirmation email again.

# 🗁 Observability and Event Monitoring

Distributed event processing requires good observability.

Useful event metadata includes:

* `eventId` for identifying individual events.
* `correlationId` for grouping related operations.
* `causationId` for understanding what caused an event.
* `traceId` for distributed tracing.
* `source` for identifying the producer.

Important monitoring metrics include:

| Metric | Purpose |
| --- | --- |
| Published event count | Measures producer activity |
| Consumed event count | Measures consumer activity |
| Consumer lag | Shows how far consumers are behind |
| Processing duration | Measures consumer performance |
| Retry count | Identifies recurring failures |
| Dead-letter count | Tracks permanently failed messages |
| Duplicate count | Helps detect repeated delivery |
| Publish failure count | Tracks broker publishing problems |

Use structured logs so events can be traced across multiple services.

Example:

```typescript
logger.info({
  message: "Order event processed",
  eventId: event.eventId,
  eventType: event.eventType,
  correlationId: event.correlationId,
  orderId: event.payload.orderId
});
```

Avoid logging sensitive payload data unnecessarily.

# 🗁 Testing Event-Driven Systems

Testing should cover event production, event consumption, compatibility, and failure handling.

**Unit Tests**

Test individual event handlers and business logic.

```typescript
describe("handleOrderCreated", () => {
  it("creates a fulfillment record", async () => {
    const event = {
      eventId: "evt_123",
      eventType: "order.created" as const,
      payload: {
        orderId: "order_123",
        customerId: "user_456",
        totalAmount: 149.99
      }
    };

    await handleOrderCreated(event);

    expect(
      await db.fulfillment.findUnique({
        where: {
          orderId: "order_123"
        }
      })
    ).not.toBeNull();
  });
});
```

**Contract Tests**

Verify that producers publish events matching the agreed schema and that consumers can process those schemas.

**Integration Tests**

Test interactions among:

* Application services.
* Database transactions.
* Outbox relays.
* Message brokers.
* Consumer handlers.

**Replay Tests**

Replay a collection of historical events and verify that the resulting state is correct.

Also test:

* Duplicate events.
* Invalid payloads.
* Out-of-order events.
* Broker unavailability.
* Consumer crashes.
* Schema evolution.

# 🗁 Security and Privacy

Events often travel across service boundaries, so they must be treated as data-sharing contracts.

Important practices:

* Publish only the information consumers need.
* Avoid credentials, tokens, and unnecessary PII.
* Authenticate producers and consumers.
* Apply broker-level authorization.
* Encrypt network traffic.
* Validate event schemas and payloads.
* Restrict access to sensitive topics.
* Define retention and deletion policies.
* Audit access to sensitive event streams.

Do not assume that a message broker is a private or automatically trusted environment.

# 🗁 Practical Example: Creating and Publishing an Event with TypeScript

A reusable event structure can be defined with TypeScript generics.

```typescript
interface EventEnvelope<TPayload> {
  eventId: string;
  eventType: string;
  schemaVersion: number;
  occurredAt: string;
  aggregateId: string;
  correlationId: string;
  source: string;
  payload: TPayload;
}

interface OrderCreatedPayload {
  orderId: string;
  customerId: string;
  totalAmount: number;
  currency: string;
}

function createOrderCreatedEvent(
  payload: OrderCreatedPayload,
  correlationId: string
): EventEnvelope<OrderCreatedPayload> {
  return {
    eventId: crypto.randomUUID(),
    eventType: "order.created",
    schemaVersion: 1,
    occurredAt: new Date().toISOString(),
    aggregateId: payload.orderId,
    correlationId,
    source: "order-service",
    payload
  };
}
```

Usage:

```typescript
const event = createOrderCreatedEvent(
  {
    orderId: "order_123",
    customerId: "user_456",
    totalAmount: 149.99,
    currency: "USD"
  },
  "request_789"
);

console.log(event);
```

The event can then be stored in an outbox table as part of the same transaction that creates the order.

A relay publishes it to the broker, and consumers process it independently.

# 🗁 Best Practices

* Treat events as immutable facts.
* Use consistent event naming conventions.
* Define a standard event envelope.
* Include unique event identifiers.
* Include correlation and causation metadata.
* Design stable, versioned schemas.
* Avoid exposing internal database models.
* Use transactional outbox for reliable publication.
* Expect duplicate message delivery.
* Make consumers idempotent.
* Define ordering requirements explicitly.
* Monitor consumer lag and processing failures.
* Make replay behavior safe.
* Protect sensitive information.
* Test failure scenarios, not just successful processing.

# 🗁 Practical Exercises

**Exercise: Basic Event Design**

Design events for an e-commerce application:

* `user.registered`
* `product.created`
* `order.created`
* `payment.completed`
* `order.cancelled`

Define an envelope and payload for each event.

**Exercise: Event Producer**

Build a Node.js and TypeScript service that:

* Creates an order.
* Generates an `order.created` event.
* Stores the order and event in one database transaction.
* Publishes the event through an outbox relay.

**Exercise: Event Consumer**

Create an inventory consumer that:

* Receives `order.created`.
* Validates the event.
* Reserves stock.
* Records the event identifier.
* Prevents duplicate processing.

**Exercise: Event Ordering**

Simulate receiving events with sequence numbers:

```text
1: order.created
3: order.shipped
2: order.paid
```

Implement a strategy to detect and handle out-of-order events.

**Exercise: Event Replay**

Build a small consumer that reads stored events and rebuilds an order summary.

Verify that replaying events does not duplicate external side effects.

# 🗁 Key Takeaways

* An event describes something that has already happened.
* Commands request actions, while queries request information.
* Domain events represent business occurrences; integration events communicate across services.
* Event envelopes provide consistent metadata and payload structure.
* Events should be immutable and versioned carefully.
* Event-driven architecture enables asynchronous communication and loose coupling.
* The transactional outbox pattern addresses the database/message dual-write problem.
* At-least-once delivery requires idempotent consumers.
* Event ordering and eventual consistency must be considered explicitly.
* Event-driven architecture does not automatically mean event sourcing.
* Observability, security, and replay-safe processing are essential for production systems.

# 🗁 Further Reading

* [Martin Fowler — What do you mean by “Event-Driven”?](https://martinfowler.com/articles/201701-event-driven.html)
* [Martin Fowler — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
* [Microsoft — Event-driven architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)
* [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
* [Debezium Documentation](https://debezium.io/documentation/)
* [CloudEvents Specification](https://cloudevents.io/)
