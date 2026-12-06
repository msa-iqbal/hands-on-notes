# Domain-Driven Design Patterns

Domain-Driven Design (DDD) provides a collection of patterns and principles for designing software around complex business domains.

These patterns help developers model business concepts, organize domain logic, establish boundaries, and manage interactions between different parts of a system.

DDD patterns are commonly divided into two categories:

* **Strategic Design:** Organizes the overall domain, Bounded Contexts, and relationships between teams and models.
* **Tactical Design:** Defines the building blocks used to implement domain models.

Understanding these patterns helps developers create software that reflects business requirements while remaining maintainable and adaptable.

# 🗁 Strategic Design Patterns

Strategic Design focuses on the high-level structure of a business domain.

It helps identify the boundaries, relationships, and responsibilities of different domain models.

Important strategic patterns include:

* Domain and Subdomain.
* Core, Supporting, and Generic Subdomains.
* Bounded Context.
* Ubiquitous Language.
* Context Mapping.
* Shared Kernel.
* Customer-Supplier.
* Conformist.
* Anti-Corruption Layer.
* Open Host Service.
* Published Language.
* Separate Ways.

# 🗁 Domain and Subdomain

A Domain represents the business area that a software system supports.

A Subdomain is a smaller, more focused problem area within that business domain.

For example, an e-commerce business domain may contain:

* Sales.
* Inventory.
* Payment.
* Shipping.
* Customer Support.

Each subdomain represents a distinct business capability.

# 🗁 Core Subdomain

A Core Subdomain contains the business capabilities that provide the organization's primary competitive advantage.

Examples include:

* A custom recommendation engine.
* A specialized financial risk calculation system.
* A proprietary pricing algorithm.
* A unique logistics optimization process.

Core Subdomains usually deserve the greatest investment in domain modeling and specialized development.

# 🗁 Supporting Subdomain

A Supporting Subdomain provides capabilities necessary for the business but does not represent its primary competitive advantage.

Examples include:

* Internal order administration.
* Warehouse management.
* Employee scheduling.

Supporting Subdomains may require custom software because their workflows are specific to the organization.

# 🗁 Generic Subdomain

A Generic Subdomain provides common functionality that is not unique to the business.

Examples include:

* Authentication.
* Standard email delivery.
* Document generation.
* Common identity management.

Organizations may use existing libraries, commercial products, or external services for these capabilities.

# 🗁 Bounded Context

A Bounded Context defines the boundary within which a domain model and its terminology have consistent meanings.

Different contexts may represent the same real-world concept differently.

For example:

* Sales has a Customer model for purchasing activities.
* Accounting has a Customer model for financial records.
* Support has a Customer model for service interactions.

Each model serves its own business responsibilities.

# 🗁 Ubiquitous Language

Ubiquitous Language is a shared vocabulary used by developers and domain experts within a Bounded Context.

It ensures that business terminology is consistently reflected in:

* Conversations.
* Requirements.
* Domain models.
* Class names.
* Method names.
* Documentation.
* Tests.

For example, an e-commerce domain may consistently use terms such as `Order`, `Checkout`, `Shipment`, and `Refund`.

# 🗁 Context Mapping

Context Mapping describes relationships between Bounded Contexts.

It identifies dependencies, integration boundaries, and communication patterns.

Common relationship patterns include:

* Shared Kernel.
* Customer-Supplier.
* Conformist.
* Anti-Corruption Layer.
* Open Host Service.
* Published Language.
* Separate Ways.

Context Maps help teams understand how independent domain models collaborate.

# 🗁 Tactical Design Patterns

Tactical Design focuses on the internal structure of a domain model.

It provides implementation-level building blocks for expressing business behavior and maintaining consistency.

Important tactical patterns include:

* Entity.
* Value Object.
* Aggregate.
* Aggregate Root.
* Repository.
* Domain Service.
* Domain Event.
* Factory.
* Specification.
* Domain Policy.

# 🗁 Entity

An Entity is a domain object with a distinct identity that remains stable throughout its lifecycle.

Two entities may have identical attributes but still represent different objects because their identities differ.

Example:

```typescript
class Customer {
  constructor(
    public readonly id: string,
    public name: string,
    public email: string
  ) {}

  changeEmail(email: string): void {
    this.email = email;
  }
}
```

The customer's identity remains unchanged even when its email address changes.

# 🗁 Value Object

A Value Object represents a concept defined by its attributes rather than a unique identity.

Value Objects are commonly immutable.

Example:

```typescript
class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (amount < 0) {
      throw new Error("Amount cannot be negative.");
    }
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error("Currency mismatch.");
    }

    return new Money(
      this.amount + other.amount,
      this.currency
    );
  }
}
```

Two Money objects with the same amount and currency represent equivalent values.

# 🗁 Aggregate

An Aggregate is a group of related domain objects treated as a consistency boundary.

An Aggregate has an Aggregate Root that controls access to its internal objects.

For example, an Order aggregate may contain:

* Order.
* Order Items.
* Shipping Address.

```mermaid
classDiagram
    class Order {
        +OrderId id
        +addItem()
        +removeItem()
        +confirm()
    }

    class OrderItem {
        +ProductId productId
        +Quantity quantity
        +Money price
    }

    class ShippingAddress {
        +string street
        +string city
        +string country
    }

    Order *-- OrderItem
    Order *-- ShippingAddress
```

External components should interact with the aggregate through its root.

# 🗁 Aggregate Root

An Aggregate Root is the main entity through which an Aggregate is accessed and modified.

It protects the consistency rules of the Aggregate.

For example:

```typescript
class Order {
  private items: OrderItem[] = [];

  addItem(item: OrderItem): void {
    if (item.quantity <= 0) {
      throw new Error("Quantity must be positive.");
    }

    this.items.push(item);
  }

  getItems(): readonly OrderItem[] {
    return [...this.items];
  }
}
```

The Order controls changes to its internal collection rather than allowing external components to modify it directly.

# 🗁 Repository

A Repository provides an abstraction for retrieving and persisting Aggregates.

It separates domain and application logic from database implementation details.

Example:

```typescript
interface OrderRepository {
  findById(id: string): Promise<Order | null>;

  save(order: Order): Promise<void>;
}
```

The interface expresses domain-oriented persistence operations without exposing SQL or ORM-specific implementation details.

# 🗁 Domain Service

A Domain Service represents business behavior that does not naturally belong to one Entity or Value Object.

It is useful when an operation involves multiple domain objects.

Example:

```typescript
class TransferService {
  transfer(
    source: Account,
    destination: Account,
    amount: Money
  ): void {
    source.withdraw(amount);
    destination.deposit(amount);
  }
}
```

The service coordinates the domain operation while each Account maintains its own business rules.

# 🗁 Domain Event

A Domain Event represents an important business occurrence that has already happened.

Examples include:

* `OrderPlaced`.
* `PaymentReceived`.
* `CustomerRegistered`.
* `InventoryReserved`.

Example:

```typescript
class OrderPlaced {
  constructor(
    public readonly orderId: string,
    public readonly occurredAt: Date
  ) {}
}
```

Domain Events allow other parts of the application to react to meaningful business changes without requiring direct coupling to the component that generated the event.

# 🗁 Factory

A Factory encapsulates the creation of complex domain objects.

It is useful when constructing an object requires validation, multiple dependencies, or complicated initialization logic.

Example:

```typescript
class OrderFactory {
  create(
    customerId: string,
    items: OrderItem[]
  ): Order {
    if (items.length === 0) {
      throw new Error("An order requires at least one item.");
    }

    return Order.create(customerId, items);
  }
}
```

Factories keep complicated creation logic separate from unrelated business operations.

Simple objects do not necessarily require dedicated factories.

# 🗁 Specification

A Specification encapsulates a business condition that an object must satisfy.

It can be reused to express domain rules and eligibility criteria.

Example:

```typescript
interface Specification<T> {
  isSatisfiedBy(candidate: T): boolean;
}

class PremiumCustomerSpecification
  implements Specification<Customer> {

  isSatisfiedBy(customer: Customer): boolean {
    return customer.isPremium();
  }
}
```

Specifications are useful when business conditions need to be composed, reused, or evaluated independently.

# 🗁 Domain Policy

A Domain Policy represents a business rule or decision criterion.

It can express decisions that may change according to business requirements.

Example:

```typescript
interface DiscountPolicy {
  calculateDiscount(
    customer: Customer,
    order: Order
  ): Money;
}
```

A policy can be implemented differently for different business rules without changing the domain objects that use it.

# 🗁 Application Service

An Application Service coordinates an application use case.

It retrieves domain objects, invokes domain behavior, and manages the application workflow.

Example:

```typescript
class PlaceOrderService {
  constructor(
    private readonly orders: OrderRepository
  ) {}

  async execute(order: Order): Promise<void> {
    order.place();

    await this.orders.save(order);
  }
}
```

Application Services should coordinate domain operations rather than become the primary location for business rules.

# 🗁 Domain Events and Event Handlers

A Domain Event may be processed by one or more event handlers.

For example, placing an order may trigger:

* Inventory reservation.
* Customer notification.
* Shipping preparation.
* Sales analytics updates.

```mermaid
flowchart TD
    A[Order Aggregate] --> B[OrderPlaced Event]

    B --> C[Inventory Handler]
    B --> D[Notification Handler]
    B --> E[Shipping Handler]

    C --> F[Reserve Inventory]
    D --> G[Notify Customer]
    E --> H[Prepare Shipment]
```

Handlers are commonly implemented in the application layer, while the event itself represents a domain occurrence.

# 🗁 Domain Model Patterns Working Together

DDD patterns are most effective when used together according to the business requirements.

Consider a simplified order-processing workflow:

1. An application service receives a request.
2. A Repository retrieves the Order aggregate.
3. The Aggregate Root validates and performs the operation.
4. A Domain Service handles any additional cross-object business operation.
5. The aggregate records a Domain Event.
6. The Repository persists the aggregate.
7. The application dispatches the event through the appropriate mechanism.

```mermaid
flowchart TD
    A[Application Request] --> B[Application Service]
    B --> C[Order Repository]
    C --> D[Order Aggregate]
    D --> E[Domain Rules]
    E --> F[Domain Service]
    F --> G[Domain Event]
    G --> H[Persist Aggregate]
    H --> I[Event Processing]
```

This separation allows each component to maintain a focused responsibility.

# 🗁 Strategic vs Tactical DDD Patterns

| Aspect | Strategic Design | Tactical Design |
|---|---|---|
| Main focus | Domain boundaries and relationships | Domain model implementation |
| Scope | Large business areas | Individual models and operations |
| Key concepts | Bounded Context, Context Map | Entity, Aggregate, Repository |
| Primary goal | Manage complexity across domains | Express business rules correctly |
| Typical participants | Architects, domain experts, teams | Developers and domain modelers |

Strategic and tactical design complement each other.

A well-designed Aggregate cannot compensate for poorly defined Bounded Context boundaries, and clear context boundaries alone do not guarantee a well-designed domain model.

# 🗁 Common DDD Implementation Mistakes

* Applying every DDD pattern without considering actual requirements.
* Creating an anemic domain model with behaviorless entities.
* Treating database tables as domain entities automatically.
* Creating repositories for every table.
* Making Aggregates excessively large.
* Allowing external components to modify Aggregate internals.
* Placing all business rules in Application Services.
* Creating unnecessary Domain Services.
* Sharing internal domain entities between Bounded Contexts.
* Confusing Domain Events with Integration Events.
* Introducing microservices before domain boundaries are understood.
* Using abstractions that add complexity without meaningful domain value.

# 🗁 Best Practices

* Start by understanding the business domain.
* Identify Core, Supporting, and Generic Subdomains.
* Establish Bounded Context boundaries.
* Develop a consistent Ubiquitous Language.
* Use Entities for identity-based concepts.
* Use Value Objects for attribute-based concepts.
* Keep Aggregates focused on consistency boundaries.
* Access Aggregates through their roots.
* Design Repositories around Aggregate Roots.
* Keep business behavior inside the domain model.
* Use Domain Services only when behavior has no natural object owner.
* Record Domain Events for significant business occurrences.
* Use Factories for complex object creation.
* Apply Specifications to reusable business conditions.
* Define explicit integration contracts between contexts.
* Introduce only the patterns that provide real value.

# 🗁 When to Use Domain-Driven Design

DDD is particularly useful when:

* The business domain is complex.
* Business rules change frequently.
* Multiple teams work on different business capabilities.
* Domain terminology requires careful modeling.
* The software represents important business processes.
* Long-term maintainability is a priority.

DDD may be unnecessary for simple CRUD applications with limited business rules.

The goal is not to maximize the number of patterns but to build a domain model that accurately represents the business.

# 🗁 Summary

Domain-Driven Design provides strategic and tactical patterns for managing complex software domains.

Strategic patterns establish domain boundaries, relationships, and shared terminology.

Tactical patterns provide the building blocks for implementing business behavior and maintaining consistency.

The most important DDD patterns include Bounded Context, Ubiquitous Language, Entity, Value Object, Aggregate, Repository, Domain Service, Domain Event, Factory, and Specification.

Effective DDD is not about using every available pattern. It is about selecting appropriate patterns to express business concepts clearly and maintain a maintainable architecture.
