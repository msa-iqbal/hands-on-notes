# Domain Events

Domain Events are objects that represent significant occurrences within a business domain.

They describe something meaningful that has already happened and may be important to other parts of the system.

In Domain-Driven Design (DDD), Domain Events help communicate changes in the domain model without tightly coupling the components that respond to those changes.

For example, an e-commerce application may produce events such as:

* `OrderPlaced`
* `PaymentReceived`
* `OrderShipped`
* `CustomerRegistered`
* `InventoryReserved`

These events represent business facts rather than technical operations.

# 🗁 What Is a Domain Event?

A Domain Event represents a meaningful business occurrence.

It is generally expressed in the past tense because it describes something that has already happened.

For example:

```typescript
class OrderPlaced {
  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly occurredAt: Date
  ) {}
}
```

This event communicates that an order has been placed.

Other components can react to this event without needing to know the internal implementation of the component that created it.

# 🗁 Purpose of Domain Events

Domain Events provide a mechanism for representing and communicating business changes.

Their purposes include:

* Expressing important business occurrences.
* Decoupling domain components.
* Supporting reactions to domain state changes.
* Enabling asynchronous business workflows.
* Maintaining a clear history of significant business activities.
* Supporting integration between bounded contexts.
* Making domain behavior easier to understand.

# 🗁 Characteristics of Domain Events

A well-designed Domain Event generally has the following characteristics.

**Past-Tense Naming**

Events describe something that has already happened.

Examples:

* `OrderPlaced`
* `PaymentCompleted`
* `CustomerRegistered`

**Immutable Data**

Once created, an event should not be modified.

**Business Meaning**

Events should represent domain concepts rather than low-level technical activities.

**Unique Identity**

Events may have unique identifiers to support tracking and deduplication.

**Occurrence Time**

Events commonly include a timestamp indicating when the business occurrence happened.

**Relevant Information**

An event should contain enough information for its intended consumers without exposing unnecessary internal data.

# 🗁 Domain Event Structure

A Domain Event commonly contains:

| Property | Purpose |
|---|---|
| Event ID | Uniquely identifies the event |
| Event type | Identifies the business occurrence |
| Aggregate ID | Identifies the related aggregate |
| Occurred at | Records when the event happened |
| Event data | Contains relevant business information |

Example:

```typescript
interface DomainEvent {
  readonly eventId: string;
  readonly occurredAt: Date;
}

class OrderPlaced implements DomainEvent {
  readonly eventId: string;
  readonly occurredAt: Date;

  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly totalAmount: number
  ) {
    this.eventId = crypto.randomUUID();
    this.occurredAt = new Date();
  }
}
```

This is a simplified TypeScript representation. Production systems may use stronger domain types for identifiers, monetary values, and timestamps.

# 🗁 Domain Events and Aggregates

Aggregates can generate Domain Events when important business operations occur.

For example, an Order aggregate may generate an `OrderPlaced` event after successfully placing an order.

```typescript
class Order {
  private domainEvents: DomainEvent[] = [];

  constructor(
    public readonly id: string,
    private status: string
  ) {}

  place(): void {
    if (this.status !== "DRAFT") {
      throw new Error("Only draft orders can be placed.");
    }

    this.status = "PLACED";

    this.domainEvents.push(
      new OrderPlaced(this.id)
    );
  }

  pullDomainEvents(): DomainEvent[] {
    const events = [...this.domainEvents];

    this.domainEvents = [];

    return events;
  }
}
```

The aggregate enforces its business rules and records the event describing the successful operation.

The event is not created when the operation fails.

# 🗁 Domain Event Flow

A typical Domain Event flow begins when an aggregate performs a business operation.

```mermaid
flowchart TD
    A[Application Service] --> B[Load Aggregate]
    B --> C[Execute Domain Operation]
    C --> D[Aggregate Changes State]
    D --> E[Record Domain Event]
    E --> F[Persist Aggregate]
    F --> G[Dispatch Domain Event]
    G --> H[Event Handler]
    H --> I[Related Business Action]
```

The exact dispatch mechanism depends on the application's architecture.

Some systems dispatch events immediately within the process. Others coordinate event persistence and publication through transaction-aware mechanisms.

# 🗁 Domain Events vs Commands

Commands and events are different concepts.

A Command requests that something happen.

An Event describes something that has already happened.

| Aspect | Command | Domain Event |
|---|---|---|
| Meaning | Request for an action | Fact about an occurrence |
| Naming | Usually imperative | Usually past tense |
| Intent | Asks the system to perform work | Communicates completed work |
| Outcome | May succeed or fail | Represents an accepted occurrence |
| Example | `PlaceOrder` | `OrderPlaced` |

Example:

```typescript
class PlaceOrder {
  constructor(
    public readonly orderId: string
  ) {}
}

class OrderPlaced {
  constructor(
    public readonly orderId: string
  ) {}
}
```

A command may result in an event, but receiving a command does not guarantee that the requested operation will succeed.

# 🗁 Domain Events vs Integration Events

Domain Events and Integration Events are related but serve different purposes.

**Domain Events**

Represent important occurrences inside a domain or bounded context.

They are primarily intended for internal domain communication.

**Integration Events**

Communicate business occurrences across independent systems or bounded contexts.

They are designed for external consumers and usually require a stable, versioned contract.

| Aspect | Domain Event | Integration Event |
|---|---|---|
| Scope | Internal domain | Across system boundaries |
| Audience | Domain components | Other services or systems |
| Contract | Domain-oriented | Integration-oriented |
| Coupling | Internal model conventions | Explicit external contract |
| Example | `OrderPlaced` | `OrderPlacedIntegrationEvent` |

An application may translate a Domain Event into an Integration Event before publishing it externally.

# 🗁 Domain Event Handlers

A Domain Event Handler reacts to a particular event.

For example, when an order is placed, another component may reserve inventory.

```typescript
class OrderPlacedHandler {
  constructor(
    private readonly inventory: InventoryService
  ) {}

  async handle(event: OrderPlaced): Promise<void> {
    await this.inventory.reserveItems(
      event.orderId
    );
  }
}
```

A handler should focus on the reaction associated with the event.

Depending on the architecture, handlers may belong to the application layer rather than the domain layer.

This distinction helps prevent domain logic from becoming dependent on messaging infrastructure.

# 🗁 Multiple Event Handlers

One event may trigger multiple independent reactions.

For example, `OrderPlaced` may cause:

* Inventory reservation.
* Customer notification.
* Sales analytics updates.
* Shipping preparation.

```mermaid
flowchart TD
    A[OrderPlaced Event] --> B[Inventory Handler]
    A --> C[Notification Handler]
    A --> D[Analytics Handler]
    A --> E[Shipping Handler]

    B --> F[Reserve Inventory]
    C --> G[Notify Customer]
    D --> H[Update Analytics]
    E --> I[Prepare Shipment]
```

This allows components to react independently without requiring the order-processing component to know every consumer.

# 🗁 Synchronous Domain Events

Synchronous Domain Events are dispatched and handled within the same process execution.

The event publisher invokes registered handlers directly or through an in-process dispatcher.

Example:

```typescript
interface DomainEventHandler<T> {
  handle(event: T): void;
}

class DomainEventDispatcher {
  private handlers = new Map<
    string,
    Array<(event: unknown) => void>
  >();

  register<T>(
    eventType: string,
    handler: DomainEventHandler<T>
  ): void {
    const existing = this.handlers.get(eventType) ?? [];

    existing.push(
      (event) => handler.handle(event as T)
    );

    this.handlers.set(eventType, existing);
  }

  dispatch(
    eventType: string,
    event: unknown
  ): void {
    const handlers = this.handlers.get(eventType) ?? [];

    for (const handler of handlers) {
      handler(event);
    }
  }
}
```

Synchronous dispatch is useful when event reactions must happen immediately within the application process.

However, handler failures can affect the original operation if they are not handled appropriately.

# 🗁 Asynchronous Domain Event Processing

Asynchronous event processing allows handlers to execute independently from the operation that generated the event.

A typical flow is:

1. A business operation generates an event.
2. The application records or publishes the event.
3. A background worker receives the event.
4. A handler processes the event.
5. The handler records the result or performs another action.

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Domain Model
    participant Q as Message Queue
    participant W as Worker
    participant S as External Service

    A->>D: Execute Business Operation
    D-->>A: Domain Event
    A->>Q: Publish Event
    Q-->>W: Deliver Event
    W->>S: Perform Reaction
    S-->>W: Result
```

Asynchronous processing improves decoupling and allows independent scaling.

It also introduces concerns such as message delivery guarantees, retries, duplicate processing, and eventual consistency.

# 🗁 Domain Events and Transaction Boundaries

A critical design concern is ensuring that persisted domain changes and published events remain consistent.

Consider this situation:

1. An order is successfully saved to the database.
2. Publishing its event fails.
3. Other components never learn that the order was placed.

The reverse situation is also dangerous: an event may be published even though the database transaction later rolls back.

A common solution is the Transactional Outbox pattern.

The application stores the business changes and an outgoing event record within the same database transaction.

A separate publisher later delivers the stored event.

```mermaid
flowchart TD
    A[Application Operation] --> B[Database Transaction]
    B --> C[Save Aggregate]
    B --> D[Save Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[Message Broker]
    G --> H[Consumers]
```

The outbox pattern helps prevent the database update and event publication intent from becoming inconsistent.

It does not automatically guarantee exactly-once delivery. Consumers should be designed to tolerate duplicate messages.

# 🗁 Domain Event Ordering

Some business processes depend on the order in which events are processed.

For example:

* `OrderPlaced`
* `PaymentReceived`
* `OrderShipped`

Processing these events in the wrong order may produce incorrect business state.

Ordering requirements should be defined explicitly.

Possible approaches include:

* Partitioning messages by aggregate identifier.
* Using sequence numbers.
* Processing events serially for a given aggregate.
* Detecting stale or out-of-order events.
* Designing handlers to tolerate reordering where possible.

Not every event requires global ordering.

Ordering should generally be scoped to the business entity or workflow that requires it.

# 🗁 Event Versioning

Domain and integration event structures may evolve as business requirements change.

For example, an earlier event might contain:

```typescript
interface OrderPlacedV1 {
  orderId: string;
  customerId: string;
}
```

A later version may include additional information:

```typescript
interface OrderPlacedV2 {
  orderId: string;
  customerId: string;
  currency: string;
  totalAmount: number;
}
```

When events cross system boundaries, versioning requires careful compatibility management.

Common strategies include:

* Adding optional fields.
* Maintaining backward-compatible schemas.
* Introducing new event versions.
* Translating older event formats.
* Versioning integration contracts independently from internal domain models.

# 🗁 Domain Events and Event Sourcing

Domain Events are frequently used with Event Sourcing, but they are not the same pattern.

**Domain Events**

Represent significant business occurrences.

They may be stored, published, or processed without being the application's primary persistence mechanism.

**Event Sourcing**

Stores the sequence of events as the authoritative source of application state.

Current state is reconstructed by replaying the event history or using snapshots.

| Aspect | Domain Events | Event Sourcing |
|---|---|---|
| Primary purpose | Represent business occurrences | Persist state changes as events |
| Storage | Optional | Fundamental |
| State reconstruction | Not required | Central concept |
| Complexity | Can be relatively low | Requires additional infrastructure |
| Relationship | Can be used independently | Commonly relies on domain events |

An application can use Domain Events without adopting Event Sourcing.

# 🗁 Domain Event Testing

Domain Events should be tested to ensure they accurately represent business occurrences.

Useful test scenarios include:

* An event is generated after a successful operation.
* Invalid operations do not generate success events.
* Event data contains the correct identifiers and values.
* Events are immutable.
* Multiple handlers receive the intended event.
* Duplicate delivery does not produce unintended business effects.
* Transaction failures do not result in inconsistent event publication.

Example:

```typescript
describe("Order", () => {
  it("should record OrderPlaced after placing an order", () => {
    const order = Order.createDraft("ORDER-1001");

    order.place();

    const events = order.pullDomainEvents();

    expect(events).toHaveLength(1);
    expect(events[0]).toBeInstanceOf(OrderPlaced);
  });
});
```

Infrastructure-level integration tests should separately verify event persistence, publication, and consumer behavior.

# 🗁 Common Domain Event Mistakes

**Using Technical Events Instead of Business Events**

Events should communicate business meaning rather than internal implementation details.

**Naming Events in the Future Tense**

An event should describe something that happened, not something being requested.

**Modifying Published Events**

Events should be treated as immutable facts.

**Publishing Before Transaction Commit**

This can expose events for changes that are eventually rolled back.

**Assuming Exactly-Once Delivery**

Many messaging systems provide at-least-once delivery. Consumers must account for duplicates.

**Creating Excessively Large Events**

Events should contain relevant information without exposing unnecessary data.

**Using Domain Events for Every Internal Method Call**

Not every operation represents a significant business occurrence.

**Confusing Domain Events with Integration Events**

Internal domain communication and external integration contracts have different requirements.

# 🗁 Best Practices

* Name events using meaningful past-tense business language.
* Generate events when significant domain operations succeed.
* Keep event data immutable.
* Include stable identifiers and relevant occurrence metadata.
* Preserve aggregate consistency boundaries.
* Separate internal Domain Events from external Integration Events.
* Use asynchronous processing when independent execution is beneficial.
* Consider the Transactional Outbox pattern for reliable publication.
* Make consumers idempotent where duplicate delivery is possible.
* Define event ordering requirements explicitly.
* Version external event contracts carefully.
* Test domain behavior and event delivery independently.

# 🗁 Summary

Domain Events represent significant occurrences within a business domain.

They allow components to communicate meaningful business changes without requiring direct knowledge of one another.

Aggregates commonly generate Domain Events when successful business operations change domain state.

Domain Events can be handled synchronously or asynchronously and can support modular architectures, event-driven systems, and integration workflows.

They are independent of Event Sourcing and should be designed around meaningful business occurrences rather than technical implementation details.
