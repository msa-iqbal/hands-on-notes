# Domain Model

A domain model is a structured representation of the business concepts, rules, relationships, and behaviors within a specific business domain.

In Domain-Driven Design (DDD), the domain model is the central abstraction used to express how a business operates and how its software should behave.

It translates business knowledge into a model that developers can implement, test, and evolve.

# 🗁 What Is a Domain Model?

A domain model describes the important concepts and rules of a business problem.

It identifies:

* Business objects and concepts.
* Relationships between business objects.
* Business operations and behaviors.
* Business rules and constraints.
* Valid and invalid state transitions.
* Conditions that must always remain true.

For example, an e-commerce domain model may contain:

* Customer.
* Product.
* Shopping Cart.
* Order.
* Order Item.
* Payment.
* Shipment.

These concepts are not simply data containers. They represent business responsibilities and behavior.

# 🗁 Purpose of a Domain Model

The primary purpose of a domain model is to represent business knowledge accurately within software.

It provides several benefits:

**Business Representation**

Models real business concepts rather than arbitrary technical structures.

**Business Rule Enforcement**

Keeps important business rules within the appropriate domain objects.

**Communication**

Provides a shared understanding between developers and domain experts.

**Maintainability**

Makes business behavior easier to locate, understand, and modify.

**Consistency**

Helps ensure that different application components follow the same business rules.

# 🗁 Domain Model vs Data Model

A domain model and a data model are related but serve different purposes.

A domain model represents business concepts and behavior.

A data model represents how information is organized and stored.

| Aspect | Domain Model | Data Model |
|---|---|---|
| Primary purpose | Represent business concepts | Represent stored information |
| Main focus | Behavior and business rules | Data structure and relationships |
| Contains | Entities, value objects, domain behavior | Tables, columns, documents, relationships |
| Designed around | Business requirements | Persistence requirements |
| Main concern | Business correctness | Data storage and retrieval |

For example, a `BankAccount` domain object may provide a `withdraw()` operation that validates business rules.

A database table may simply store the account number and balance.

The domain model determines whether a withdrawal is valid. The data model determines how account information is persisted.

# 🗁 Domain Model Components

A domain model may contain several types of elements.

**Entities**

Objects identified by a persistent identity.

Examples: Customer, Order, Bank Account.

**Value Objects**

Objects defined by their values rather than identity.

Examples: Money, Address, Date Range.

**Aggregates**

Groups of related domain objects governed by consistency rules.

Examples: Order with its Order Items.

**Domain Services**

Represent domain operations that do not naturally belong to one entity or value object.

Examples: Currency Conversion, Pricing Calculation.

**Domain Events**

Represent meaningful occurrences in the business domain.

Examples: Order Placed, Payment Completed.

These components work together to express business behavior.

# 🗁 Example: E-Commerce Domain Model

Consider an online shopping application.

A customer can create an order containing multiple products.

Each order item references a product and records the quantity and purchase price.

An order calculates its total from its items.

```mermaid
classDiagram
    class Customer {
        +customerId
        +name
        +email
    }

    class Order {
        +orderId
        +status
        +addItem()
        +removeItem()
        +calculateTotal()
        +confirm()
    }

    class OrderItem {
        +quantity
        +unitPrice
        +calculateSubtotal()
    }

    class Product {
        +productId
        +name
        +currentPrice
    }

    Customer "1" --> "*" Order
    Order "1" *-- "1..*" OrderItem
    OrderItem "*" --> "1" Product
```

This model illustrates relationships and responsibilities.

A real implementation would also define identity, invariants, lifecycle rules, and persistence behavior.

# 🗁 Domain Model and Business Rules

Business rules define what the system must allow or prevent.

A domain model should enforce important rules instead of relying entirely on controllers or user interfaces.

Consider these order rules:

* An order must contain at least one item before confirmation.
* An order cannot be confirmed after cancellation.
* An order item must have a positive quantity.
* The purchase price must not be negative.
* A confirmed order must follow the defined payment and fulfillment process.

These rules should be represented by domain operations and constraints.

# 🗁 Domain Invariants

An invariant is a condition that must remain true throughout the lifecycle of a domain object or aggregate.

Examples:

* An order must contain valid items.
* A bank account balance cannot become negative when overdrafts are prohibited.
* A product quantity cannot be negative.
* A completed payment cannot be completed again.
* A shipment cannot be delivered before it has been dispatched.

Invariants protect the domain from entering invalid states.

Consider a bank account:

```typescript
class BankAccount {
  constructor(
    private balance: number
  ) {
    if (balance < 0) {
      throw new Error("Initial balance cannot be negative.");
    }
  }

  withdraw(amount: number): void {
    if (amount <= 0) {
      throw new Error("Withdrawal amount must be positive.");
    }

    if (amount > this.balance) {
      throw new Error("Insufficient balance.");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

The withdrawal operation protects the account's balance invariant.

The example uses a numeric balance for simplicity. Financial applications should generally use a precise monetary representation rather than floating-point arithmetic.

# 🗁 Rich Domain Model

A rich domain model contains meaningful business behavior within domain objects.

Objects are responsible for maintaining their own rules and controlling valid state changes.

For example:

```typescript
class Order {
  private status: "draft" | "confirmed" | "cancelled" = "draft";

  constructor(
    private readonly items: OrderItem[]
  ) {}

  confirm(): void {
    if (this.status !== "draft") {
      throw new Error("Only draft orders can be confirmed.");
    }

    if (this.items.length === 0) {
      throw new Error("An order must contain at least one item.");
    }

    this.status = "confirmed";
  }

  cancel(): void {
    if (this.status === "cancelled") {
      throw new Error("Order is already cancelled.");
    }

    if (this.status === "confirmed") {
      throw new Error("Confirmed orders require a cancellation workflow.");
    }

    this.status = "cancelled";
  }
}
```

The `Order` object controls its lifecycle rather than exposing unrestricted state changes.

# 🗁 Anemic Domain Model

An anemic domain model consists mainly of data objects with little or no business behavior.

Business rules are often placed in separate service classes.

Example:

```typescript
class Order {
  constructor(
    public status: string,
    public total: number
  ) {}
}

class OrderService {
  confirm(order: Order): void {
    if (order.total <= 0) {
      throw new Error("Invalid order total.");
    }

    order.status = "confirmed";
  }
}
```

This approach may be suitable for simple data-oriented applications.

However, when business logic becomes complex, an anemic model can cause rules to become scattered across multiple services.

A rich domain model is often more appropriate for complex business domains.

# 🗁 Domain Model and Ubiquitous Language

A domain model should use the terminology understood by domain experts.

Suppose a logistics business uses the following concepts:

* Shipment.
* Dispatch.
* Delivery Attempt.
* Delivery Confirmation.
* Return.

The domain model should preserve these distinctions.

Avoid generic names such as `Data`, `Record`, or `Manager` when more meaningful business terminology is available.

Good naming makes the model easier to understand and helps maintain consistency between business discussions and implementation.

# 🗁 Domain Model Boundaries

A domain model should represent a specific business context.

The same concept may have different meanings in different bounded contexts.

For example, a product in an e-commerce application may have different representations.

**Sales Context**

A product may contain:

* Product name.
* Description.
* Selling price.
* Promotional information.

**Inventory Context**

An inventory item may contain:

* Stock quantity.
* Warehouse location.
* Reorder threshold.
* Reservation status.

These models serve different business responsibilities.

```mermaid
flowchart TD
    A[E-Commerce System] --> B[Sales Context]
    A --> C[Inventory Context]

    B --> D[Sales Product Model]
    D --> E[Price and Description]

    C --> F[Inventory Item Model]
    F --> G[Stock and Warehouse Location]
```

A single universal product model may introduce unnecessary coupling between these contexts.

# 🗁 Domain Model and Application Layer

The domain model is usually part of the domain layer in a layered or Clean Architecture implementation.

The application layer coordinates use cases and invokes domain behavior.

The domain layer contains business concepts and rules.

The infrastructure layer handles external technical concerns such as databases, messaging, and third-party integrations.

```mermaid
flowchart TD
    A[Presentation Layer] --> B[Application Layer]
    B --> C[Domain Layer]
    B --> D[Infrastructure Layer]
    D --> E[Database and External Services]
    D --> C
```

The domain layer should not depend directly on infrastructure implementations.

Infrastructure can provide implementations for interfaces defined by the domain or application layers, depending on the architecture.

# 🗁 Domain Model and Persistence

A domain model does not need to mirror the database schema.

For example, an order may be represented as an aggregate in the domain model but stored across multiple relational tables.

Similarly, a document database may store an order and its items together in one document.

The persistence mechanism should support the domain's requirements without dictating its business concepts.

Common persistence approaches include:

* Object-relational mapping.
* Data mapping.
* Repository abstractions.
* Document persistence.
* Event sourcing.

The appropriate approach depends on business complexity, consistency requirements, and application architecture.

# 🗁 Domain Modeling Techniques

Several techniques help discover and refine a domain model.

**Domain Expert Interviews**

Ask domain experts about business processes, rules, exceptions, and terminology.

**Use Case Analysis**

Study how users interact with the business and identify the operations the system must support.

**Event Storming**

Explore business events, commands, policies, and relationships collaboratively.

**Example Mapping**

Use concrete examples to clarify business rules and acceptance criteria.

**Domain Storytelling**

Describe business workflows using actors, activities, and domain objects.

**Model Workshops**

Collaboratively develop and refine domain concepts with developers and domain experts.

# 🗁 Example Mapping

Example Mapping is a collaborative technique for discovering business rules through concrete scenarios.

A typical session identifies:

* Rules.
* Examples.
* Questions.
* Acceptance criteria.

For an order confirmation process:

**Rule:** An order can only be confirmed if it contains at least one item.

**Example:** A draft order with two valid items can be confirmed.

**Example:** An empty draft order cannot be confirmed.

**Question:** Can an order be confirmed when one item is unavailable?

The answers help clarify the domain model and prevent assumptions from becoming implementation rules.

# 🗁 Common Domain Modeling Mistakes

* Designing models directly from database tables.
* Creating objects that only contain getters and setters.
* Scattering business rules across controllers and services.
* Using inconsistent business terminology.
* Ignoring domain invariants.
* Creating overly large domain objects.
* Modeling every business concept as an entity.
* Combining unrelated bounded contexts.
* Allowing infrastructure concerns to dominate the domain model.
* Modeling imagined requirements instead of actual business behavior.

# 🗁 Best Practices

* Start with business concepts and workflows.
* Collaborate with domain experts.
* Use ubiquitous language consistently.
* Model behavior as well as data.
* Keep business invariants explicit.
* Assign responsibilities to appropriate domain objects.
* Separate domain concerns from infrastructure concerns.
* Avoid unnecessary abstractions.
* Use concrete business scenarios to validate the model.
* Refine the domain model continuously.

# 🗁 Summary

A domain model represents the concepts, relationships, rules, and behaviors of a business domain.

In DDD, it is the foundation of business-oriented software design.

A good domain model uses meaningful business terminology, protects domain invariants, and places behavior within appropriate domain objects.

It should reflect actual business knowledge rather than simply reproduce database structures.

Domain models evolve through collaboration, practical examples, and continuous refinement.
