# Domain-Driven Design (DDD)

**Domain-Driven Design (DDD)** is a software design approach that focuses on understanding and modeling the business domain at the center of an application.

Instead of organizing an application primarily around technical concerns such as controllers, databases, and frameworks, DDD organizes its design around the business concepts, rules, and processes the software needs to support.

DDD was introduced by Eric Evans in his book *Domain-Driven Design: Tackling Complexity in the Heart of Software*.

The central idea is simple:

> Software should reflect the business domain it exists to serve.

For example, consider an e-commerce application. Its business domain includes concepts such as:

* Customers
* Products
* Shopping carts
* Orders
* Payments
* Inventory
* Shipping
* Discounts

DDD helps developers model these concepts and their relationships explicitly.

# 🗁 Why Domain-Driven Design Matters

As applications grow, business rules become increasingly complicated.

A simple order-processing system might eventually need to support:

* Multiple payment methods.
* Inventory reservations.
* Discount policies.
* Order cancellation.
* Partial refunds.
* Shipping restrictions.
* Customer membership levels.
* Tax calculations.
* Multiple fulfillment locations.

When these rules are scattered across controllers, database queries, and utility functions, the application becomes difficult to understand and maintain.

DDD addresses this problem by making business concepts and rules explicit in the software design.

**Benefits include:**

* Better alignment between software and business requirements.
* Clearer separation of business logic and infrastructure.
* More understandable domain models.
* Better management of complex business rules.
* Improved communication between developers and domain experts.
* More maintainable and testable business logic.

DDD is particularly useful when the business domain is complex. It is often unnecessary for small applications with straightforward requirements.

# 🗁 Domain and Subdomain

A **domain** represents the business area that an application operates in.

For an e-commerce platform, the overall domain is online commerce.

A large domain can be divided into smaller areas called **subdomains**.

For example:

```text
E-Commerce Domain
│
├── Customer Management
├── Product Catalog
├── Order Management
├── Payment Processing
├── Inventory Management
└── Shipping Management
```

Each subdomain represents a specific part of the business.

DDD commonly classifies subdomains into three categories.

**Core Subdomain**

The primary business capability that differentiates the organization from competitors.

Examples:

* A recommendation engine for a personalized shopping platform.
* A proprietary trading algorithm for a financial company.
* A specialized pricing system for a travel platform.

The core subdomain usually deserves the greatest investment in custom modeling and engineering.

**Supporting Subdomain**

A business capability that supports the core business but does not provide the primary competitive advantage.

Examples:

* Internal order administration.
* Customer support workflows.
* Business-specific reporting.

**Generic Subdomain**

A capability that is common across many businesses and does not usually require a unique implementation.

Examples:

* Authentication.
* Email delivery.
* Standard payment processing.
* General-purpose file storage.

Generic subdomains can often use existing libraries or third-party services.

# 🗁 Ubiquitous Language

**Ubiquitous Language** is a shared vocabulary used by developers, domain experts, product owners, and other stakeholders.

The same terminology should be used consistently in:

* Business discussions.
* Requirements.
* Documentation.
* Domain models.
* Source code.
* Tests.

For example, suppose an e-commerce business distinguishes between an order being placed, confirmed, shipped, and delivered.

The code should reflect those exact business concepts.

```typescript
type OrderStatus =
  | "pending"
  | "confirmed"
  | "shipped"
  | "delivered"
  | "cancelled";
```

Avoid using vague names such as:

```typescript
type Status = "active" | "inactive" | "done";
```

These names may be technically valid but do not communicate the actual business meaning.

Ubiquitous Language reduces misunderstandings between technical and business teams.

# 🗁 Bounded Context

A **Bounded Context** is an explicit boundary within which a particular domain model and its terminology have a consistent meaning.

The same business term can represent different concepts in different contexts.

Consider an e-commerce application.

The word `Product` may mean different things in different parts of the system.

**Catalog Context**

A product represents something customers can browse.

```typescript
interface Product {
  id: string;
  name: string;
  description: string;
  images: string[];
  categoryId: string;
}
```

**Inventory Context**

A product may represent an item whose stock quantity must be managed.

```typescript
interface InventoryItem {
  productId: string;
  availableQuantity: number;
  reservedQuantity: number;
  warehouseId: string;
}
```

**Order Context**

A product may represent a snapshot of the item purchased at a particular price.

```typescript
interface OrderItem {
  productId: string;
  productName: string;
  unitPrice: number;
  quantity: number;
}
```

These models are related, but they serve different business responsibilities.

Trying to force every context to use one enormous `Product` model creates unnecessary coupling.

Bounded contexts help establish clear ownership of domain models and business rules.

# 🗁 Context Mapping

Bounded contexts often need to communicate with one another.

**Context Mapping** describes the relationships and integration patterns between those contexts.

Common patterns include:

**Shared Kernel**

Two contexts share a small, carefully controlled part of their domain model.

```text
Context A ───── Shared Kernel ───── Context B
```

Changes to the shared model require coordination.

**Customer-Supplier**

One context provides functionality or data that another context depends on.

```text
Supplier Context
       │
       ▼
Customer Context
```

The supplier provides an interface or contract consumed by the customer.

**Anti-Corruption Layer**

An Anti-Corruption Layer (ACL) translates an external model into the language of the receiving context.

It prevents an external system's design from spreading throughout the internal domain model.

```text
External Payment API
        │
        ▼
Anti-Corruption Layer
        │
        ▼
Internal Payment Model
```

Example:

```typescript
interface ExternalPaymentResponse {
  transaction_reference: string;
  payment_state: string;
}

interface PaymentResult {
  transactionId: string;
  status: "successful" | "failed";
}

function mapPaymentResponse(
  response: ExternalPaymentResponse
): PaymentResult {
  return {
    transactionId: response.transaction_reference,
    status:
      response.payment_state === "completed"
        ? "successful"
        : "failed",
  };
}
```

The internal application does not need to adopt the external provider's terminology or data structure.

**Open Host Service**

A context exposes a well-defined service or API that other contexts can consume.

**Published Language**

Contexts communicate through an agreed format, such as a documented API contract or event schema.

These patterns help manage dependencies between independently modeled contexts.

# 🗁 Strategic Design

Strategic Design focuses on the overall structure of the domain.

It helps determine:

* Which subdomains exist.
* Which subdomains are strategically important.
* Where bounded contexts should be established.
* How contexts communicate.
* Which parts of the system should be developed internally.
* Which parts can be delegated to external services.

Strategic Design is primarily concerned with boundaries and relationships rather than individual classes or methods.

A simplified example:

```text
E-Commerce Platform
│
├── Catalog Context
│   └── Product browsing and search
│
├── Ordering Context
│   └── Order placement and lifecycle
│
├── Payment Context
│   └── Payment authorization and refunds
│
├── Inventory Context
│   └── Stock and reservations
│
└── Shipping Context
    └── Shipment and delivery
```

These contexts can initially exist as modules within one application. DDD does not require microservices.

# 🗁 Tactical Design

Tactical Design focuses on implementing the domain model inside a bounded context.

It provides building blocks for representing business rules and behavior.

The most important building blocks include:

* Entities.
* Value Objects.
* Aggregates.
* Aggregate Roots.
* Domain Services.
* Domain Events.
* Repositories.
* Factories.

# 🗁 Entities

An **Entity** is an object defined primarily by its identity rather than its attributes.

Two entities can have identical properties but still represent different objects because their identities differ.

Example:

```typescript
class Customer {
  constructor(
    public readonly id: string,
    public name: string,
    public email: string
  ) {}
}
```

Two customers may have the same name and email, but their IDs distinguish them.

Entities usually have a lifecycle and may change their state over time.

Examples:

* Customer.
* Order.
* Product.
* Invoice.
* Shipment.

Entity identity should remain stable throughout the entity's lifecycle.

# 🗁 Value Objects

A **Value Object** is an object defined by its values rather than by a unique identity.

Value Objects are generally immutable.

Examples:

* Money.
* Email address.
* Physical address.
* Date range.
* Product dimensions.

A Money Value Object:

```typescript
class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (!Number.isFinite(amount)) {
      throw new Error("Invalid monetary amount");
    }

    if (!currency) {
      throw new Error("Currency is required");
    }
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error("Currency mismatch");
    }

    return new Money(
      this.amount + other.amount,
      this.currency
    );
  }

  multiply(quantity: number): Money {
    if (!Number.isInteger(quantity) || quantity < 0) {
      throw new Error("Invalid quantity");
    }

    return new Money(
      this.amount * quantity,
      this.currency
    );
  }
}
```

Usage:

```typescript
const price = new Money(100, "USD");
const tax = new Money(10, "USD");

const total = price.add(tax);

console.log(total.amount); // 110
```

Value Objects encapsulate validation and domain-specific operations.

For production financial systems, use an appropriate decimal or integer-based monetary representation rather than relying on unrestricted floating-point arithmetic.

# 🗁 Entities vs Value Objects

| Characteristic | Entity | Value Object |
| --- | --- | --- |
| Identity | Has identity | No independent identity |
| Equality | Based on identity | Based on values |
| Mutability | May change | Usually immutable |
| Lifecycle | Often has a lifecycle | Usually replaced as a whole |
| Examples | Customer, Order | Money, Address |

# 🗁 Aggregates

An **Aggregate** is a cluster of related domain objects treated as one consistency boundary.

An aggregate contains:

* An aggregate root.
* Related entities.
* Related value objects.

The **Aggregate Root** is the primary object through which external code interacts with the aggregate.

Consider an order.

```text
Order Aggregate
│
├── Order (Aggregate Root)
│
├── OrderItem
│
├── OrderItem
│
└── ShippingAddress
```

External code should not directly modify an order item without going through the Order aggregate root.

Example:

```typescript
interface OrderItem {
  productId: string;
  quantity: number;
  unitPrice: number;
}

class Order {
  private readonly items: OrderItem[] = [];

  constructor(
    public readonly id: string,
    public status: "pending" | "confirmed" | "cancelled"
  ) {}

  addItem(item: OrderItem): void {
    if (this.status !== "pending") {
      throw new Error(
        "Items can only be added to pending orders"
      );
    }

    if (item.quantity <= 0) {
      throw new Error("Quantity must be positive");
    }

    this.items.push(item);
  }

  confirm(): void {
    if (this.items.length === 0) {
      throw new Error("Cannot confirm an empty order");
    }

    if (this.status !== "pending") {
      throw new Error("Order cannot be confirmed");
    }

    this.status = "confirmed";
  }

  getItems(): readonly OrderItem[] {
    return [...this.items];
  }
}
```

The aggregate root protects business invariants.

An **invariant** is a business rule that must always remain true within the aggregate's consistency boundary.

Examples:

* An order cannot be confirmed when it has no items.
* An order item must have a positive quantity.
* A cancelled order cannot be shipped.
* A bank account cannot withdraw more than its permitted balance.

# 🗁 Aggregate Design Principles

Good aggregate design is important for maintaining consistency and avoiding unnecessary coupling.

**Keep Aggregates Small**

Aggregates should contain only the objects that must participate in the same consistency boundary.

Large aggregates can create:

* Excessive database locking.
* Performance problems.
* Complicated transactions.
* Concurrency conflicts.

**Reference Other Aggregates by Identity**

Instead of embedding another aggregate's entire object graph, reference it by its identifier.

```typescript
class Order {
  constructor(
    public readonly id: string,
    public readonly customerId: string
  ) {}
}
```

This keeps aggregate boundaries independent.

**Protect Invariants Through the Aggregate Root**

Do not expose unrestricted mutation of internal collections or state.

**Use Eventual Consistency Between Aggregates When Appropriate**

Different aggregates do not always need to be updated within one database transaction.

Domain events and asynchronous processing can coordinate changes between them.

# 🗁 Domain Services

A **Domain Service** represents business logic that does not naturally belong to a single entity or value object.

For example, a pricing calculation might depend on multiple domain objects and business policies.

```typescript
interface DiscountPolicy {
  calculateDiscount(
    orderTotal: number,
    customerType: string
  ): number;
}

class PricingService {
  constructor(
    private readonly discountPolicy: DiscountPolicy
  ) {}

  calculateFinalPrice(
    orderTotal: number,
    customerType: string
  ): number {
    const discount = this.discountPolicy.calculateDiscount(
      orderTotal,
      customerType
    );

    return orderTotal - discount;
  }
}
```

Domain Services should contain domain-specific behavior, not general infrastructure operations.

Examples:

* Transfer money between accounts.
* Calculate insurance premiums.
* Determine shipping eligibility.
* Calculate complex pricing rules.

# 🗁 Domain Events

A **Domain Event** represents something meaningful that has happened in the business domain.

Domain events are usually expressed in the past tense.

Examples:

* `OrderPlaced`
* `PaymentReceived`
* `InventoryReserved`
* `CustomerRegistered`
* `ShipmentDispatched`

Example:

```typescript
interface DomainEvent {
  occurredAt: Date;
}

class OrderPlaced implements DomainEvent {
  readonly occurredAt = new Date();

  constructor(
    public readonly orderId: string,
    public readonly customerId: string
  ) {}
}
```

A domain object can produce events when important business actions occur.

```typescript
class Order {
  private readonly events: DomainEvent[] = [];

  constructor(
    public readonly id: string,
    public readonly customerId: string
  ) {}

  place(): void {
    this.events.push(
      new OrderPlaced(this.id, this.customerId)
    );
  }

  pullEvents(): DomainEvent[] {
    const events = [...this.events];
    this.events.length = 0;

    return events;
  }
}
```

Application code can collect and dispatch these events after successfully persisting the aggregate.

For reliable event publication, especially when a database and message broker are involved, consider the transactional outbox pattern.

# 🗁 Domain Events vs Integration Events

These concepts are related but have different responsibilities.

**Domain Events**

Represent important occurrences inside a bounded context.

They are primarily concerned with internal domain behavior.

**Integration Events**

Represent information that a bounded context publishes for other contexts or external systems.

They form part of an integration contract.

Example:

```text
Ordering Context
       │
       ▼
OrderPlaced (Domain Event)
       │
       ▼
Application Event Handler
       │
       ▼
OrderPlacedIntegrationEvent
       │
       ▼
Message Broker
       │
       ├── Inventory Context
       ├── Payment Context
       └── Notification Context
```

Integration events should be versioned and designed carefully because other systems may depend on their structure.

# 🗁 Repositories

A **Repository** provides an abstraction for retrieving and persisting domain objects.

It allows domain and application code to work with domain objects without depending directly on database implementation details.

Example:

```typescript
interface OrderRepository {
  findById(id: string): Promise<Order | null>;

  save(order: Order): Promise<void>;
}
```

A PostgreSQL implementation might look like this:

```typescript
class PostgresOrderRepository
  implements OrderRepository
{
  constructor(private readonly database: Database) {}

  async findById(id: string): Promise<Order | null> {
    const row = await this.database.query(
      "SELECT * FROM orders WHERE id = $1",
      [id]
    );

    if (!row) {
      return null;
    }

    return mapOrderFromDatabase(row);
  }

  async save(order: Order): Promise<void> {
    await this.database.query(
      `INSERT INTO orders (id, status)
       VALUES ($1, $2)
       ON CONFLICT (id)
       DO UPDATE SET status = EXCLUDED.status`,
      [order.id, order.status]
    );
  }
}
```

The `Database` type and mapping function are illustrative application infrastructure abstractions.

A repository generally operates around aggregate roots rather than providing unrestricted persistence operations for every internal entity.

# 🗁 Factories

A **Factory** encapsulates the creation of complex domain objects.

Factories are useful when creating an object requires multiple validation steps or coordinated initialization.

Example:

```typescript
class OrderFactory {
  create(
    id: string,
    customerId: string,
    initialItems: OrderItem[]
  ): Order {
    const order = new Order(id, "pending");

    for (const item of initialItems) {
      order.addItem(item);
    }

    return order;
  }
}
```

Factories help prevent complex construction logic from spreading throughout the application.

For simple objects, a constructor is usually sufficient.

# 🗁 Application Services and Domain Logic

An important DDD principle is separating application orchestration from domain behavior.

**Domain Layer**

Contains business concepts and rules.

Examples:

* Entities.
* Value Objects.
* Aggregates.
* Domain Services.
* Domain Events.

**Application Layer**

Coordinates use cases and application workflows.

Examples:

* Place an order.
* Cancel an order.
* Register a customer.
* Process a payment request.

The application layer delegates business decisions to the domain model rather than implementing those decisions itself.

Example:

```typescript
class PlaceOrderUseCase {
  constructor(
    private readonly orders: OrderRepository
  ) {}

  async execute(orderId: string): Promise<void> {
    const order = await this.orders.findById(orderId);

    if (!order) {
      throw new Error("Order not found");
    }

    order.place();

    await this.orders.save(order);

    // Domain events can be dispatched here.
    // Reliable external publication requires an
    // appropriate transaction/outbox strategy.
  }
}
```

The use case coordinates the workflow. The `Order` object owns the business behavior associated with placing an order.

# 🗁 DDD Project Structure

A practical Node.js and TypeScript project might use a feature-oriented structure with clear domain and infrastructure boundaries.

```text
src/
│
├── modules/
│   │
│   ├── ordering/
│   │   │
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── order.ts
│   │   │   ├── value-objects/
│   │   │   │   └── money.ts
│   │   │   ├── aggregates/
│   │   │   │   └── order.ts
│   │   │   ├── events/
│   │   │   │   └── order-placed.ts
│   │   │   ├── services/
│   │   │   │   └── pricing.service.ts
│   │   │   └── repositories/
│   │   │       └── order.repository.ts
│   │   │
│   │   ├── application/
│   │   │   ├── use-cases/
│   │   │   │   └── place-order.use-case.ts
│   │   │   └── dto/
│   │   │
│   │   ├── infrastructure/
│   │   │   ├── persistence/
│   │   │   │   └── postgres-order.repository.ts
│   │   │   └── messaging/
│   │   │
│   │   └── presentation/
│   │       ├── controllers/
│   │       └── routes/
│   │
│   ├── inventory/
│   ├── payments/
│   └── customers/
│
├── shared/
│   ├── database/
│   ├── logger/
│   └── utilities/
│
└── main.ts
```

This is one possible structure, not a mandatory DDD directory convention.

The important part is maintaining meaningful boundaries and dependency direction.

# 🗁 DDD and Database Design

DDD does not prescribe a specific database technology.

A domain model can be persisted using:

* Relational databases.
* Document databases.
* Key-value stores.
* Event stores.
* Other persistence technologies.

The persistence model does not need to match the domain model exactly.

For example, an `Order` aggregate may contain several objects, but the relational database may store them across multiple tables.

```text
orders
├── id
├── customer_id
├── status
└── created_at

order_items
├── id
├── order_id
├── product_id
├── quantity
└── unit_price
```

The repository is responsible for translating between the persistence representation and the domain model.

This is commonly called persistence mapping.

Avoid allowing database-specific concerns to dominate the domain model.

# 🗁 DDD and CQRS

**Command Query Responsibility Segregation (CQRS)** separates operations that change application state from operations that read application state.

* Commands request changes.
* Queries retrieve information.

For example:

```text
Commands
├── PlaceOrder
├── CancelOrder
└── ConfirmOrder

Queries
├── GetOrderById
├── GetCustomerOrders
└── GetOrderHistory
```

DDD and CQRS can work together, but they are not the same concept.

DDD focuses on domain modeling.

CQRS focuses on separating read and write responsibilities.

A system can use DDD without CQRS, and CQRS without adopting full DDD.

# 🗁 DDD and Microservices

DDD can help identify service boundaries through bounded contexts.

For example:

```text
E-Commerce Platform
│
├── Catalog Service
├── Ordering Service
├── Inventory Service
├── Payment Service
└── Shipping Service
```

Each service may represent a bounded context or part of one.

However, a bounded context does not automatically need to become a microservice.

It can remain a module inside a modular monolith.

A sensible approach is to establish clear domain boundaries first and consider physical service separation only when there is a genuine operational or organizational reason.

# 🗁 Practical Example: Order Placement

Consider an e-commerce application where a customer places an order.

The workflow might look like this:

```text
Customer
   │
   ▼
Place Order Request
   │
   ▼
Application Use Case
   │
   ▼
Load Customer and Product Information
   │
   ▼
Create Order Aggregate
   │
   ▼
Validate Domain Rules
   │
   ▼
Persist Order
   │
   ▼
Publish OrderPlaced Event
   │
   ├── Inventory Reservation
   ├── Payment Processing
   └── Customer Notification
```

The ordering context owns order creation and order lifecycle rules.

The inventory context owns stock reservations.

The payment context owns payment authorization and transaction rules.

Each context maintains its own model and communicates through explicit contracts.

A real implementation must also address failure handling, duplicate message delivery, transaction boundaries, and compensation workflows.

For example, if payment authorization fails after inventory has been reserved, the application may need to release the reservation.

# 🗁 Common DDD Mistakes

**Using DDD Everywhere**

Not every application needs a complex domain model.

Simple CRUD applications may be better served by straightforward service and repository patterns.

**Creating Too Many Bounded Contexts**

Excessively small contexts introduce unnecessary communication and integration overhead.

Boundaries should reflect meaningful business responsibilities.

**Building Anemic Domain Models**

An anemic domain model contains objects that mostly expose data while business logic is implemented in external services.

This can be appropriate in some architectures, but it does not fully benefit from behavior-rich domain modeling.

**Creating Large Aggregates**

Large aggregates create unnecessary consistency requirements and can reduce concurrency.

Keep aggregates focused on the invariants they must protect.

**Treating Every Event as a Domain Event**

Not every technical operation deserves a domain event.

Events should represent meaningful business occurrences.

**Sharing One Domain Model Across Every Context**

Different bounded contexts may legitimately need different representations of the same business concept.

**Confusing DDD With Microservices**

DDD is a domain modeling approach, not a microservices architecture requirement.

**Putting Infrastructure Logic in the Domain Layer**

Database queries, HTTP requests, framework dependencies, and message broker implementations should generally remain outside the domain model.

# 🗁 DDD Best Practices

* Understand the business domain before designing the data model.
* Collaborate with domain experts.
* Establish a consistent ubiquitous language.
* Identify core, supporting, and generic subdomains.
* Define bounded contexts around meaningful business boundaries.
* Use context maps to document relationships between contexts.
* Prefer behavior-rich entities and aggregates where business complexity justifies them.
* Use Value Objects for concepts defined by their values.
* Keep aggregates small and protect their invariants.
* Reference other aggregates by identity.
* Use domain events to represent meaningful business occurrences.
* Separate domain events from integration events.
* Keep application orchestration separate from domain rules.
* Define repository abstractions around aggregate roots.
* Use anti-corruption layers when integrating with incompatible external models.
* Avoid introducing CQRS, event sourcing, or microservices without a clear reason.
* Test business rules independently of infrastructure.

# 🗁 When Should You Use DDD?

DDD is particularly valuable when:

* Business rules are complex.
* The domain has specialized terminology.
* Multiple teams work on different business capabilities.
* Business requirements change frequently.
* The application has complex workflows and state transitions.
* Different parts of the business require different models of the same concepts.

DDD may be unnecessary when:

* The application performs basic CRUD operations.
* Business rules are simple.
* The project is a small prototype.
* The cost of detailed domain modeling exceeds its benefits.

The goal is not to maximize architectural complexity. The goal is to make complex business software easier to understand and evolve.

# 🗁 Practical Exercises

**Exercise: Identify the Domain**

Choose an application such as an e-commerce platform, learning management system, banking application, or hotel booking platform.

Identify:

* The main domain.
* Its subdomains.
* The core subdomain.
* Supporting subdomains.
* Generic subdomains.

**Exercise: Define Ubiquitous Language**

Create a glossary of important business terms.

For an order management system, define terms such as:

* Order.
* Order Item.
* Order Status.
* Payment Authorization.
* Fulfillment.
* Shipment.

Use these terms consistently in your code and documentation.

**Exercise: Design Bounded Contexts**

Divide the application into bounded contexts.

For example:

```text
E-Commerce
├── Catalog
├── Ordering
├── Inventory
├── Payments
└── Shipping
```

Define the responsibilities and ownership of each context.

**Exercise: Create Domain Models**

Implement:

* A Customer entity.
* A Money value object.
* An Order aggregate.
* An OrderItem entity or value object.
* An OrderPlaced domain event.

Add business validation to the domain model.

**Exercise: Implement a Repository**

Create an `OrderRepository` interface and implement it using PostgreSQL.

Keep database-specific logic inside the infrastructure implementation.

**Exercise: Implement a Domain Service**

Create a pricing service that calculates discounts based on customer membership and order value.

Write unit tests for the business rules.

**Exercise: Implement Context Integration**

Connect the ordering and inventory contexts using an integration event.

Handle duplicate event delivery safely.

# 🗁 Key Takeaways

* Domain-Driven Design focuses software design on business complexity.
* A domain represents the business area an application serves.
* Subdomains divide a large domain into smaller business capabilities.
* Ubiquitous Language creates a shared vocabulary between business and technical teams.
* Bounded Contexts establish boundaries around domain models.
* Strategic Design defines domain boundaries and relationships.
* Tactical Design provides building blocks for implementing domain behavior.
* Entities have identity; Value Objects are defined by their values.
* Aggregates protect consistency boundaries and business invariants.
* Domain Services encapsulate business behavior that does not naturally belong to one entity.
* Domain Events represent meaningful business occurrences.
* Repositories abstract aggregate persistence.
* DDD can be used with layered architecture, clean architecture, modular monoliths, and microservices.
* DDD is most valuable when business complexity justifies the additional modeling effort.

# 🗁 Further Reading

* [Domain-Driven Design by Eric Evans](https://www.domainlanguage.com/ddd/)
* [Implementing Domain-Driven Design by Vaughn Vernon](https://www.implementingddd.com/)
* [Microsoft: Domain Analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)
* [Microsoft: Domain-Driven Design for Microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/tactical-domain-driven-design)
* [Martin Fowler: Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
* [Martin Fowler: Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html)
