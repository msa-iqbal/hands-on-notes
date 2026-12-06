# Onion Architecture

Onion Architecture is a software architectural pattern that organizes an application into concentric layers around a central domain model. Its primary objective is to protect business logic from infrastructure concerns, frameworks, databases, and external systems.

The architecture enforces a strict dependency rule: **dependencies must point inward, toward the domain model.**

This means the domain should not depend on application services, databases, web frameworks, or infrastructure implementations. Instead, outer layers depend on abstractions defined by inner layers.

Onion Architecture is particularly useful for applications with complex business rules that need to remain maintainable, testable, and independent of infrastructure decisions.

# 🗁 What Is Onion Architecture?

Onion Architecture was introduced by Jeffrey Palermo as an approach to building maintainable enterprise applications.

It addresses a common problem in traditional application architectures: business logic becomes tightly coupled to frameworks, databases, and infrastructure.

In a conventional architecture, business rules may depend directly on database implementations or framework-specific classes. Changing those technologies can consequently require changes throughout the application.

Onion Architecture reverses this dependency relationship.

The domain model sits at the center, surrounded by progressively broader layers responsible for domain services, application services, and infrastructure.

# 🗁 Core Principles

The architecture follows several fundamental principles:

* **Domain independence:** Business rules should not depend on infrastructure.
* **Dependency inversion:** Outer layers implement abstractions defined by inner layers.
* **Separation of concerns:** Each layer has a clearly defined responsibility.
* **Persistence ignorance:** Domain objects should not need to know how they are stored.
* **Testability:** Core business rules should be testable without databases or external services.
* **Technology independence:** Frameworks and infrastructure can be replaced without rewriting the domain.

# 🗁 Onion Architecture Diagram

```mermaid
flowchart TB
    subgraph Infrastructure["Infrastructure Layer"]
        DB["Database"]
        API["External APIs"]
        MQ["Message Broker"]
        FS["File Storage"]
    end

    subgraph Application["Application Services Layer"]
        UC["Use Cases"]
        OR["Application Orchestration"]
        TX["Transaction Management"]
    end

    subgraph DomainServices["Domain Services Layer"]
        DS["Domain Services"]
        DE["Domain Events"]
        RP["Repository Contracts"]
    end

    subgraph DomainModel["Domain Model Layer"]
        E["Entities"]
        VO["Value Objects"]
        BR["Business Rules"]
    end

    Infrastructure --> Application
    Application --> DomainServices
    DomainServices --> DomainModel
```

The diagram illustrates the conceptual layers. The dependency direction is inward: infrastructure depends on application and domain abstractions, while the domain remains independent.

# 🗁 The Layers of Onion Architecture

# 🗁 Domain Model Layer

The Domain Model is the innermost layer.

It represents the application's business concepts, rules, and invariants.

It typically contains:

* Entities
* Value objects
* Domain events
* Business rules
* Domain-specific exceptions
* Domain enumerations

For example, an e-commerce domain might contain:

* `Order`
* `OrderItem`
* `Product`
* `Money`
* `OrderStatus`
* `OrderPlaced`

A domain entity should protect its own business invariants rather than relying on controllers or database operations to enforce them.

Example:

```typescript
type OrderStatus = "pending" | "confirmed" | "cancelled";

class Order {
  private status: OrderStatus = "pending";

  constructor(
    public readonly id: string,
    private readonly totalAmount: number
  ) {
    if (totalAmount <= 0) {
      throw new Error("Order amount must be positive");
    }
  }

  confirm(): void {
    if (this.status !== "pending") {
      throw new Error("Only pending orders can be confirmed");
    }

    this.status = "confirmed";
  }

  cancel(): void {
    if (this.status === "confirmed") {
      throw new Error("Confirmed orders cannot be cancelled");
    }

    this.status = "cancelled";
  }

  getStatus(): OrderStatus {
    return this.status;
  }
}
```

The `Order` entity enforces its own business rules. It does not know whether its data is stored in PostgreSQL, MongoDB, or another persistence system.

# 🗁 Domain Services Layer

Domain Services contain business operations that do not naturally belong to a single entity or value object.

A domain service is appropriate when a business rule involves multiple domain objects or represents a domain operation that cannot be modeled cleanly within one entity.

Examples include:

* Calculating complex pricing.
* Determining customer eligibility.
* Applying discount policies.
* Validating transfers between accounts.
* Calculating shipping costs.

Example:

```typescript
class PricingService {
  calculateDiscount(
    total: number,
    discountPercentage: number
  ): number {
    if (discountPercentage < 0 || discountPercentage > 100) {
      throw new Error("Invalid discount percentage");
    }

    return total * (discountPercentage / 100);
  }

  calculateFinalPrice(
    total: number,
    discountPercentage: number
  ): number {
    return total - this.calculateDiscount(
      total,
      discountPercentage
    );
  }
}
```

A domain service should remain independent of infrastructure and application frameworks.

# 🗁 Application Services Layer

Application Services coordinate application use cases.

They define how domain objects and domain services work together to accomplish a particular application operation.

Typical responsibilities include:

* Coordinating use cases.
* Loading domain entities through repositories.
* Invoking domain operations.
* Managing transaction boundaries.
* Calling application ports.
* Publishing or dispatching application-level events.
* Returning application results.

Application services should coordinate business operations rather than becoming the primary location for complex domain rules.

Example:

```typescript
interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  save(order: Order): Promise<void>;
}

class ConfirmOrderService {
  constructor(
    private readonly orderRepository: OrderRepository
  ) {}

  async execute(orderId: string): Promise<void> {
    const order = await this.orderRepository.findById(orderId);

    if (!order) {
      throw new Error("Order not found");
    }

    order.confirm();

    await this.orderRepository.save(order);
  }
}
```

The application service depends on the repository contract, not on a concrete database implementation.

# 🗁 Infrastructure Layer

Infrastructure is the outermost layer.

It contains technical implementations that connect the application to external systems.

Examples include:

* Database repositories.
* ORM configurations.
* Database connections.
* Message broker clients.
* External API clients.
* Email providers.
* File storage.
* Framework-specific integrations.
* Logging implementations.

Infrastructure implements interfaces and abstractions defined by inner layers.

Example:

```typescript
class PostgresOrderRepository implements OrderRepository {
  constructor(
    private readonly database: DatabaseClient
  ) {}

  async findById(id: string): Promise<Order | null> {
    const row = await this.database.queryOne(
      "SELECT id, total_amount, status FROM orders WHERE id = $1",
      [id]
    );

    if (!row) {
      return null;
    }

    const order = new Order(
      row.id,
      Number(row.total_amount)
    );

    return order;
  }

  async save(order: Order): Promise<void> {
    await this.database.execute(
      "UPDATE orders SET status = $1 WHERE id = $2",
      [order.getStatus(), order.id]
    );
  }
}
```

This example illustrates the repository implementation boundary. A production implementation must also reconstruct and persist all relevant domain state, including the entity's status and other invariants.

# 🗁 Dependency Rule

The most important architectural rule is that dependencies point toward the center.

For example:

* Infrastructure can depend on application and domain abstractions.
* Application services can depend on domain models and domain contracts.
* Domain services can depend on domain entities and value objects.
* Domain models cannot depend on application or infrastructure implementations.

```mermaid
flowchart TD
    I["Infrastructure"] --> A["Application Services"]
    A --> D["Domain Services"]
    D --> M["Domain Model"]

    M -. "Must not depend outward" .-> A
    M -. "Must not depend outward" .-> I
```

The dotted lines represent forbidden dependencies.

This rule prevents business logic from becoming coupled to technical implementation details.

# 🗁 Repository Abstractions

Repositories provide an abstraction for accessing domain objects.

Their contracts should be defined in an inner layer, while their concrete implementations belong in infrastructure.

Example contract:

```typescript
interface ProductRepository {
  findById(id: string): Promise<Product | null>;
  save(product: Product): Promise<void>;
  delete(id: string): Promise<void>;
}
```

Infrastructure implementation:

```typescript
class MongoProductRepository implements ProductRepository {
  constructor(
    private readonly collection: MongoCollection
  ) {}

  async findById(id: string): Promise<Product | null> {
    const document = await this.collection.findOne({ id });

    if (!document) {
      return null;
    }

    return Product.restore(document);
  }

  async save(product: Product): Promise<void> {
    await this.collection.updateOne(
      { id: product.id },
      { $set: product.toPersistence() },
      { upsert: true }
    );
  }

  async delete(id: string): Promise<void> {
    await this.collection.deleteOne({ id });
  }
}
```

The application can use `ProductRepository` without knowing whether MongoDB, PostgreSQL, or another storage technology implements it.

# 🗁 Dependency Injection

Dependency Injection provides concrete implementations of abstractions at runtime.

The application service declares what it needs, while the composition root supplies the implementation.

Example:

```typescript
const database = new DatabaseClient();

const orderRepository = new PostgresOrderRepository(
  database
);

const confirmOrderService = new ConfirmOrderService(
  orderRepository
);
```

In a web application, this wiring typically belongs in the application's composition root or dependency injection container.

This keeps infrastructure construction outside the domain model and application use cases.

# 🗁 Composition Root

The composition root is the place where the application assembles its dependencies.

It connects:

* Application services.
* Repository implementations.
* External service adapters.
* Configuration.
* Database connections.
* Dependency injection containers.

```mermaid
flowchart TD
    C["Composition Root"] --> U["Application Service"]
    C --> R["Repository Implementation"]
    C --> D["Database Client"]

    U --> P["Repository Contract"]
    R --> P
    R --> D
```

The application service depends on the contract. The infrastructure repository implements it. The composition root connects both.

# 🗁 Request Execution Flow

A typical request passes through the presentation boundary, application services, domain model, and infrastructure.

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Application as Application Service
    participant Repository as Repository Contract
    participant Domain as Domain Model
    participant Database as Infrastructure Database

    Client->>Controller: Confirm order request
    Controller->>Application: execute(orderId)
    Application->>Repository: findById(orderId)
    Repository->>Database: Query order
    Database-->>Repository: Order data
    Repository-->>Application: Order entity
    Application->>Domain: confirm()
    Domain-->>Application: Updated domain state
    Application->>Repository: save(order)
    Repository->>Database: Persist changes
    Database-->>Repository: Success
    Repository-->>Application: Success
    Application-->>Controller: Use case result
    Controller-->>Client: HTTP response
```

The controller is a presentation adapter. It translates HTTP input into an application request and translates the result into an HTTP response.

# 🗁 Example Project Structure

A TypeScript application using Onion Architecture might use the following structure:

```text
src/
├── domain/
│   ├── entities/
│   │   └── order.ts
│   ├── value-objects/
│   │   └── money.ts
│   ├── services/
│   │   └── pricing.service.ts
│   ├── events/
│   │   └── order-placed.event.ts
│   ├── repositories/
│   │   └── order.repository.ts
│   └── errors/
│       └── domain.error.ts
│
├── application/
│   ├── use-cases/
│   │   └── confirm-order.service.ts
│   ├── ports/
│   │   └── payment-gateway.port.ts
│   └── dto/
│       └── confirm-order.dto.ts
│
├── infrastructure/
│   ├── persistence/
│   │   └── postgres-order.repository.ts
│   ├── payment/
│   │   └── stripe-payment.adapter.ts
│   ├── messaging/
│   │   └── message-publisher.ts
│   └── database/
│       └── database-client.ts
│
├── presentation/
│   └── http/
│       ├── controllers/
│       │   └── order.controller.ts
│       └── routes/
│           └── order.routes.ts
│
├── config/
│   └── dependencies.ts
│
└── main.ts
```

The presentation directory is an additional outer boundary. It can be treated as part of the application's delivery infrastructure.

The exact folder names are implementation choices. What matters is preserving the dependency direction.

# 🗁 Domain Model Versus Anemic Domain Model

An important Onion Architecture consideration is where business behavior belongs.

A rich domain model keeps important business rules inside domain objects.

An anemic domain model stores mostly data while placing business rules in external services.

For example, a weak design might expose mutable state:

```typescript
class Order {
  status: string;
}
```

Then application services directly manipulate the property:

```typescript
order.status = "confirmed";
```

A stronger design encapsulates the transition:

```typescript
class Order {
  private status = "pending";

  confirm(): void {
    if (this.status !== "pending") {
      throw new Error("Invalid order transition");
    }

    this.status = "confirmed";
  }
}
```

The second approach protects the domain invariant regardless of which application service invokes it.

An anemic model is not automatically incorrect. Simple CRUD applications may benefit from simpler data-oriented models. The important consideration is whether the design adequately protects actual business rules.

# 🗁 Value Objects

Value objects represent domain concepts defined by their attributes rather than identity.

Examples include:

* Money.
* Email address.
* Postal address.
* Date range.
* Percentage.
* Product quantity.

Example:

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
}
```

Value objects should generally be immutable. This makes domain behavior more predictable and reduces accidental state changes.

# 🗁 Domain Events

Domain events represent significant business occurrences.

Examples:

* OrderPlaced.
* PaymentReceived.
* AccountSuspended.
* InventoryReserved.

A domain event is different from a technical message. It represents something meaningful that happened in the business domain.

Example:

```typescript
class OrderPlaced {
  constructor(
    public readonly orderId: string,
    public readonly occurredAt: Date
  ) {}
}
```

The domain can record that an event occurred without knowing which message broker or external service will distribute it.

# 🗁 Application Services and Domain Services

These services have different responsibilities.

| Aspect | Domain Service | Application Service |
|---|---|---|
| Purpose | Domain business operation | Application use case |
| Responsibility | Business rules | Orchestration |
| Depends on | Domain model | Domain abstractions and ports |
| Database access | No direct infrastructure access | Through repository contracts |
| Example | Pricing calculation | Confirm order |
| Framework dependency | None | Preferably none |

A useful rule is to put business decisions in the domain and use-case coordination in application services.

# 🗁 Transaction Management

Transactions protect consistency when a use case modifies multiple records.

Application services commonly define transaction boundaries through an abstraction.

Example:

```typescript
interface UnitOfWork {
  execute<T>(operation: () => Promise<T>): Promise<T>;
}
```

An application service can depend on this contract:

```typescript
class PlaceOrderService {
  constructor(
    private readonly orderRepository: OrderRepository,
    private readonly unitOfWork: UnitOfWork
  ) {}

  async execute(order: Order): Promise<void> {
    await this.unitOfWork.execute(async () => {
      await this.orderRepository.save(order);
    });
  }
}
```

Infrastructure supplies the database-specific implementation.

For multiple independent services or databases, a local database transaction is not sufficient to guarantee global atomicity. Distributed transaction strategies such as the Saga pattern may be needed.

# 🗁 Error Handling

Errors should be represented at the appropriate architectural boundary.

Examples:

* Domain errors: invalid business state or violated invariant.
* Application errors: missing resources or failed use-case conditions.
* Infrastructure errors: database connection failures or external API errors.
* Presentation errors: HTTP status codes and response formats.

Avoid leaking database-specific exceptions into domain logic.

A presentation adapter should translate application failures into suitable protocol responses.

# 🗁 Security

Security responsibilities can be distributed across architectural boundaries:

* Domain: enforce business authorization invariants when required.
* Application: coordinate authorization checks for use cases.
* Infrastructure: implement authentication providers and security integrations.
* Presentation: validate requests, authenticate callers, and apply transport-level policies.

Authorization should not rely exclusively on frontend checks or controller-level filtering. Sensitive business operations must enforce their required permissions within trusted application boundaries.

# 🗁 Testing Strategy

Onion Architecture supports testing each layer independently.

| Layer | Testing approach | Example |
|---|---|---|
| Domain Model | Unit tests | Order state transitions |
| Domain Services | Unit tests | Pricing calculations |
| Application Services | Unit tests with fakes | Confirm order |
| Infrastructure | Integration tests | PostgreSQL repository |
| Presentation | API tests | HTTP request handling |

Domain test:

```typescript
describe("Order", () => {
  it("should confirm a pending order", () => {
    const order = new Order("order-1", 100);

    order.confirm();

    expect(order.getStatus()).toBe("confirmed");
  });

  it("should reject confirmation twice", () => {
    const order = new Order("order-1", 100);

    order.confirm();

    expect(() => order.confirm()).toThrow();
  });
});
```

Application service test:

```typescript
class InMemoryOrderRepository implements OrderRepository {
  private orders = new Map<string, Order>();

  async findById(id: string): Promise<Order | null> {
    return this.orders.get(id) ?? null;
  }

  async save(order: Order): Promise<void> {
    this.orders.set(order.id, order);
  }
}
```

Using an in-memory implementation makes it possible to test application behavior without connecting to a real database.

# 🗁 Common Mistakes

* Putting business rules inside controllers.
* Making domain entities depend on ORM-specific classes.
* Allowing application services to contain all business logic.
* Defining repository contracts in infrastructure instead of inner layers.
* Returning database models directly from domain entities.
* Creating unnecessary abstractions for simple operations.
* Allowing infrastructure exceptions to leak into the domain.
* Treating every technical service as a domain service.
* Making the architecture excessively complicated for simple CRUD applications.

# 🗁 Advantages

* Strong separation between business logic and infrastructure.
* Improved testability.
* Better maintainability for complex domains.
* Easier infrastructure replacement.
* Clear dependency direction.
* Support for domain-driven design.
* Reduced framework coupling.
* Better protection of business invariants.

# 🗁 Disadvantages

* More abstractions and interfaces.
* Additional project structure and implementation effort.
* More complex dependency injection.
* Mapping between persistence models and domain objects can require extra code.
* May be excessive for small applications.
* Requires discipline to maintain dependency boundaries.

# 🗁 Onion Architecture vs Other Architectures

| Architecture | Primary focus | Dependency direction |
|---|---|---|
| Layered Architecture | Separation by technical responsibility | Often top-down |
| Three-Tier Architecture | Presentation, application, and data tiers | Usually downward |
| Hexagonal Architecture | Ports and adapters | Toward the application core |
| Clean Architecture | Independent concentric layers and dependency rule | Inward |
| Onion Architecture | Domain-centered design | Inward |

Onion, Clean, and Hexagonal Architecture share the goal of protecting core business logic from infrastructure.

Their conceptual emphasis differs:

* Onion Architecture emphasizes the domain model at the center.
* Clean Architecture emphasizes entities, use cases, interface adapters, and frameworks.
* Hexagonal Architecture emphasizes ports and adapters around an application core.

They are related architectural approaches, not mutually exclusive implementation technologies.

# 🗁 When to Use Onion Architecture

Onion Architecture is a good fit when:

* Business rules are complex.
* The application has a substantial domain model.
* Infrastructure may change over time.
* Multiple persistence or external integration technologies are involved.
* Automated testing is important.
* Long-term maintainability is a priority.
* Domain-driven design practices are being adopted.

It may be unnecessary for a small application consisting mostly of straightforward CRUD operations with little domain behavior.

# 🗁 Implementation Checklist

* [ ] Identify the core domain entities and value objects.
* [ ] Define domain invariants and business rules.
* [ ] Create domain services where appropriate.
* [ ] Define repository and external-service contracts in inner layers.
* [ ] Implement application services for use cases.
* [ ] Implement infrastructure adapters.
* [ ] Configure dependencies in the composition root.
* [ ] Keep framework-specific code outside the domain.
* [ ] Test domain logic independently.
* [ ] Test infrastructure integrations separately.
* [ ] Verify that dependencies point inward.
* [ ] Avoid unnecessary abstractions.

# 🗁 Knowledge Check

1. What is the central layer of Onion Architecture?
2. Who introduced Onion Architecture?
3. What is the dependency rule?
4. Why should domain models avoid database dependencies?
5. What is the difference between domain services and application services?
6. Where should repository interfaces be defined?
7. Where should repository implementations be placed?
8. What is the purpose of dependency injection?
9. What is the composition root?
10. How does Onion Architecture improve testability?

# 🗁 Practical Exercises

**Exercise: Build an Order Management Domain**

Create a small order management application using Onion Architecture.

Requirements:

* Create an `Order` entity.
* Create an `OrderItem` value object or entity as appropriate.
* Implement order confirmation and cancellation rules.
* Create an `OrderRepository` contract.
* Implement an in-memory repository.
* Create an application service for placing orders.
* Create a PostgreSQL repository implementation.
* Configure dependencies through a composition root.
* Write unit tests for domain rules.
* Write integration tests for persistence.

**Exercise: Replace Infrastructure**

Start with an in-memory repository and later replace it with PostgreSQL.

The application service should not require changes when the repository implementation changes.

**Exercise: Verify Dependency Direction**

Inspect imports and dependencies throughout the project.

Ensure that:

* Domain code imports no infrastructure modules.
* Application code depends on inner abstractions.
* Infrastructure implements inner-layer contracts.
* The composition root wires concrete dependencies together.

# 🗁 Summary

Onion Architecture organizes software around a central domain model, with domain services, application services, and infrastructure surrounding it.

Its defining principle is inward dependency direction: business logic remains independent of external technical implementations.

By using abstractions, dependency inversion, repositories, and dependency injection, applications can isolate business rules from databases, frameworks, and external services.

The result is a maintainable architecture that supports testing, infrastructure replacement, and complex domain behavior.
