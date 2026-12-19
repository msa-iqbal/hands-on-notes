# Clean Architecture

Clean Architecture is a software architecture approach that organizes an application into layers with clearly defined responsibilities and dependency boundaries.

Its primary objective is to keep business rules independent of external technologies such as:

* Web frameworks.
* Databases.
* User interfaces.
* Message brokers.
* External APIs.
* Operating systems.
* Infrastructure services.

The central principle is that **source-code dependencies should point inward, toward higher-level business policies**.

The domain and application logic should not depend on implementation details. Instead, outer layers depend on abstractions defined by inner layers.

Clean Architecture is particularly useful for applications with complex business rules, long-term maintenance requirements, multiple infrastructure integrations, and demanding testing needs.

# 🗁 What Is Clean Architecture?

Clean Architecture divides an application into concentric layers.

The commonly used model contains four layers:

* **Entities:** Enterprise-wide business rules.
* **Use Cases:** Application-specific business rules.
* **Interface Adapters:** Convert data between external systems and internal application models.
* **Frameworks and Drivers:** External tools and infrastructure.

```mermaid
flowchart TB
    subgraph OUTER["Frameworks and Drivers"]
        DB["Database"]
        WEB["Web Framework"]
        EXT["External Services"]

        subgraph ADAPTERS["Interface Adapters"]
            CTRL["Controllers"]
            PRES["Presenters"]
            REPO["Repository Implementations"]

            subgraph USECASES["Application Use Cases"]
                UC["Application Business Rules"]

                subgraph ENTITIES["Entities"]
                    DOMAIN["Enterprise Business Rules"]
                end
            end
        end
    end

    WEB --> CTRL
    CTRL --> UC
    UC --> DOMAIN
    UC --> REPO
    REPO --> DB
    EXT --> ADAPTERS
```

The diagram represents conceptual layers rather than mandatory folders or deployment units.

The most important architectural rule is that dependencies point toward the center.

# 🗁 The Dependency Rule

The Dependency Rule states:

**Source-code dependencies must point inward, toward higher-level policies.**

For example:

* The domain should not import application services.
* Application use cases should not depend on Express.
* Application interfaces should not depend on PostgreSQL implementations.
* Infrastructure code can depend on application-defined interfaces.
* Framework-specific code should remain at the outer boundaries.

Consider this dependency direction:

```mermaid
flowchart LR
    F["Frameworks"]
    A["Interface Adapters"]
    U["Use Cases"]
    E["Entities"]

    F --> A
    A --> U
    U --> E
```

The outer layers know about the inner layers.

The inner layers do not know about the outer layers.

This prevents infrastructure decisions from controlling business logic.

# 🗁 Entities

Entities contain enterprise-wide business rules.

They represent important business concepts and enforce rules that remain meaningful regardless of how the application is delivered or which database stores the information.

Examples include:

* Customer.
* Order.
* Product.
* Account.
* Invoice.
* Payment.
* Subscription.

An entity may contain:

* Business attributes.
* Invariants.
* Domain behavior.
* Validation rules.
* State transitions.

Example:

```typescript
export class Order {
  constructor(
    public readonly id: string,
    public readonly customerId: string,
    private items: OrderItem[]
  ) {
    if (!customerId) {
      throw new Error("Customer ID is required.");
    }

    if (items.length === 0) {
      throw new Error("An order must contain at least one item.");
    }
  }

  calculateTotal(): number {
    return this.items.reduce(
      (total, item) => total + item.subtotal(),
      0
    );
  }

  getItems(): OrderItem[] {
    return [...this.items];
  }
}

export class OrderItem {
  constructor(
    public readonly productId: string,
    public readonly quantity: number,
    public readonly unitPrice: number
  ) {
    if (quantity <= 0) {
      throw new Error("Quantity must be positive.");
    }

    if (unitPrice < 0) {
      throw new Error("Unit price cannot be negative.");
    }
  }

  subtotal(): number {
    return this.quantity * this.unitPrice;
  }
}
```

The entity does not need to know whether an order is stored in PostgreSQL, MongoDB, or another persistence system.

# 🗁 Use Cases

Use cases contain application-specific business rules.

They describe the operations the application performs to achieve business goals.

Examples:

* Create an order.
* Register a customer.
* Cancel a subscription.
* Transfer money.
* Process a refund.
* Generate an invoice.

A use case coordinates entities and external capabilities through abstractions.

Example:

```typescript
import { Order, OrderItem } from "../entities/order";
import type { OrderRepository } from "../ports/order-repository.port";

export interface CreateOrderInput {
  customerId: string;
  items: {
    productId: string;
    quantity: number;
    unitPrice: number;
  }[];
}

export interface CreateOrderOutput {
  orderId: string;
  total: number;
}

export class CreateOrderUseCase {
  constructor(
    private readonly orderRepository: OrderRepository
  ) {}

  async execute(
    input: CreateOrderInput
  ): Promise<CreateOrderOutput> {
    const items = input.items.map(
      (item) =>
        new OrderItem(
          item.productId,
          item.quantity,
          item.unitPrice
        )
    );

    const order = new Order(
      crypto.randomUUID(),
      input.customerId,
      items
    );

    await this.orderRepository.save(order);

    return {
      orderId: order.id,
      total: order.calculateTotal()
    };
  }
}
```

The use case defines the application workflow.

It does not know how HTTP requests arrive or how the repository stores the order.

# 🗁 Interface Adapters

Interface Adapters convert data between external formats and the application's internal models.

They prevent external representations from leaking into the core business logic.

Common interface adapters include:

* Controllers.
* Presenters.
* Gateways.
* Repository implementations.
* Data mappers.
* Request and response models.

The main responsibilities are:

* Translate incoming requests.
* Invoke application use cases.
* Convert results into external response formats.
* Map database records into domain objects.
* Translate external service responses.
* Keep framework-specific models outside inner layers.

# 🗁 Controllers

Controllers receive external requests and invoke application use cases.

For example, an HTTP controller can translate an Express request into a use-case input.

```typescript
import { Request, Response, NextFunction } from "express";
import { CreateOrderUseCase } from "../../application/use-cases/create-order.use-case";

export class OrderController {
  constructor(
    private readonly createOrder: CreateOrderUseCase
  ) {}

  async create(
    req: Request,
    res: Response,
    next: NextFunction
  ) {
    try {
      const result = await this.createOrder.execute({
        customerId: req.body.customerId,
        items: req.body.items
      });

      return res.status(201).json(result);
    } catch (error) {
      next(error);
    }
  }
}
```

The controller should not implement the complete order creation workflow.

Its responsibility is to translate the HTTP request into an application operation.

# 🗁 Presenters

Presenters format application results for external consumers.

A use case should ideally return an application-oriented result rather than an Express response object.

A presenter converts that result into the format required by the delivery mechanism.

Example:

```typescript
export interface CreateOrderOutput {
  orderId: string;
  total: number;
}

export class OrderPresenter {
  present(result: CreateOrderOutput) {
    return {
      id: result.orderId,
      orderTotal: result.total,
      status: "created"
    };
  }
}
```

This keeps response formatting separate from application business rules.

# 🗁 Repository Interfaces and Implementations

The application layer defines the persistence capability it needs.

An outer adapter implements that interface.

**Repository interface**

```typescript
import { Order } from "../../entities/order";

export interface OrderRepository {
  save(order: Order): Promise<void>;

  findById(id: string): Promise<Order | null>;
}
```

**PostgreSQL implementation**

```typescript
import { Pool } from "pg";
import { OrderRepository } from "../../application/ports/order-repository.port";
import { Order } from "../../entities/order";

export class PostgresOrderRepository implements OrderRepository {
  constructor(private readonly db: Pool) {}

  async save(order: Order): Promise<void> {
    await this.db.query(
      `
        INSERT INTO orders (id, customer_id, total)
        VALUES ($1, $2, $3)
      `,
      [
        order.id,
        order.customerId,
        order.calculateTotal()
      ]
    );
  }

  async findById(id: string): Promise<Order | null> {
    const result = await this.db.query(
      "SELECT id, customer_id FROM orders WHERE id = $1",
      [id]
    );

    if (result.rowCount === 0) {
      return null;
    }

    // A production mapper must also reconstruct order items.
    return this.mapOrder(result.rows[0]);
  }

  private mapOrder(row: {
    id: string;
    customer_id: string;
  }): Order {
    throw new Error("Implement complete domain mapping.");
  }
}
```

The application depends on `OrderRepository`, not on `PostgresOrderRepository`.

The concrete implementation belongs to the outer infrastructure boundary.

# 🗁 Frameworks and Drivers

The outermost layer contains implementation details and external tools.

Examples include:

* Express.
* NestJS.
* React.
* PostgreSQL.
* MongoDB.
* Redis.
* Kafka.
* SMTP clients.
* Payment gateway SDKs.
* Cloud storage SDKs.

This layer is allowed to depend on the inner layers.

The inner layers should not depend on these technologies.

The outer layer is responsible for connecting the application to its execution environment.

# 🗁 Clean Architecture Request Flow

Consider a customer creating an order through an HTTP API.

```mermaid
sequenceDiagram
    actor User
    participant Framework as Express Framework
    participant Controller
    participant UseCase as Create Order Use Case
    participant Entity as Order Entity
    participant Repository as Repository Interface
    participant Adapter as PostgreSQL Adapter
    participant DB as PostgreSQL

    User->>Framework: POST /orders
    Framework->>Controller: HTTP request
    Controller->>UseCase: execute(input)
    UseCase->>Entity: Create Order
    Entity-->>UseCase: Valid Order
    UseCase->>Repository: save(order)
    Repository->>Adapter: Implementation
    Adapter->>DB: INSERT
    DB-->>Adapter: Success
    Adapter-->>UseCase: Saved
    UseCase-->>Controller: Output
    Controller-->>Framework: HTTP response
    Framework-->>User: 201 Created
```

The use case and entity remain independent of Express and PostgreSQL.

# 🗁 Input and Output Boundaries

Use cases should define their own input and output models.

This prevents HTTP request objects, database models, and framework-specific response objects from becoming part of the application's core.

Example input:

```typescript
export interface RegisterCustomerInput {
  name: string;
  email: string;
}
```

Example output:

```typescript
export interface RegisterCustomerOutput {
  customerId: string;
  email: string;
}
```

The controller maps the HTTP request into the input model.

The presenter maps the output into the external response format.

This makes the use case reusable from REST APIs, GraphQL resolvers, CLI commands, and message consumers.

# 🗁 Dependency Inversion

Dependency Inversion is one of the principles that makes Clean Architecture possible.

High-level policies should not depend directly on low-level implementation details.

Both should depend on abstractions.

For example:

**Incorrect dependency**

```mermaid
flowchart LR
    U["Order Use Case"]
    P["PostgreSQL Repository"]

    U --> P
```

The application use case directly depends on a concrete database implementation.

**Improved dependency**

```mermaid
flowchart LR
    U["Order Use Case"]
    I["Order Repository Interface"]
    P["PostgreSQL Repository"]

    U --> I
    P -.->|"Implements"| I
```

The use case depends on the interface.

The PostgreSQL repository implements the interface.

This allows the infrastructure implementation to change without changing the business policy.

# 🗁 Dependency Injection

Dependency injection provides concrete implementations to classes that depend on abstractions.

For example:

```typescript
import { Pool } from "pg";
import { CreateOrderUseCase } from "../application/use-cases/create-order.use-case";
import { PostgresOrderRepository } from "../infrastructure/database/postgres-order.repository";

const database = new Pool({
  connectionString: process.env.DATABASE_URL
});

const orderRepository = new PostgresOrderRepository(database);

export const createOrderUseCase = new CreateOrderUseCase(
  orderRepository
);
```

This composition code belongs near the application's entry point or dependency container.

The use case does not construct the PostgreSQL repository itself.

Dependency injection can be implemented manually or through a dependency injection container.

# 🗁 Project Structure

A Node.js and TypeScript application can organize Clean Architecture as follows:

```text
src/
│
├── domain/
│   ├── entities/
│   │   ├── order.entity.ts
│   │   └── customer.entity.ts
│   ├── value-objects/
│   ├── domain-services/
│   └── errors/
│
├── application/
│   ├── use-cases/
│   │   ├── create-order.use-case.ts
│   │   ├── cancel-order.use-case.ts
│   │   └── get-order.use-case.ts
│   ├── ports/
│   │   ├── order-repository.port.ts
│   │   └── payment-gateway.port.ts
│   └── dto/
│
├── interfaces/
│   ├── controllers/
│   │   └── order.controller.ts
│   ├── presenters/
│   │   └── order.presenter.ts
│   └── validators/
│
├── infrastructure/
│   ├── database/
│   │   ├── postgres.connection.ts
│   │   └── postgres-order.repository.ts
│   ├── payment/
│   │   └── payment.adapter.ts
│   ├── messaging/
│   └── logging/
│
├── config/
│   └── environment.ts
│
├── bootstrap/
│   └── container.ts
│
└── main.ts
```

Folder names can vary between projects.

The essential requirement is to preserve the dependency direction, not to reproduce one exact directory structure.

# 🗁 Database Independence

Clean Architecture aims to prevent the database from controlling business logic.

The application defines the persistence interface, while the infrastructure layer provides the implementation.

For example, the same use case may use:

* PostgreSQL in production.
* SQLite in integration tests.
* An in-memory repository in unit tests.
* MongoDB in another deployment.

```mermaid
flowchart TB
    UC["Application Use Case"]
    PORT["Repository Interface"]

    PG["PostgreSQL Adapter"]
    MONGO["MongoDB Adapter"]
    MEMORY["In-Memory Adapter"]

    UC --> PORT
    PG -.-> PORT
    MONGO -.-> PORT
    MEMORY -.-> PORT
```

However, changing databases may still require changes to persistence mappings, transaction handling, query behavior, and data migration.

Database independence means business rules are not directly coupled to a particular database implementation.

# 🗁 Framework Independence

Frameworks should be implementation details rather than the foundation of the application's business logic.

For example, an application use case should not require:

* An Express `Request` object.
* A NestJS decorator.
* A React component.
* A database connection object.
* A framework-specific lifecycle hook.

Instead, frameworks should call application operations through well-defined interfaces.

This makes it easier to:

* Replace a web framework.
* Add another delivery mechanism.
* Test use cases without starting a web server.
* Upgrade infrastructure independently.

# 🗁 Use Case Isolation

Each use case should represent a meaningful application operation.

Examples:

```text
CreateOrderUseCase
CancelOrderUseCase
GetOrderUseCase
UpdateCustomerUseCase
RegisterCustomerUseCase
ProcessPaymentUseCase
```

Use cases should coordinate business behavior rather than become generic utility classes.

A useful design guideline is to give each use case a clear purpose and a well-defined input/output contract.

Avoid creating dozens of tiny use cases when they do not represent meaningful application behavior.

# 🗁 Business Rules vs Application Rules

Clean Architecture distinguishes enterprise-wide rules from application-specific workflows.

| Enterprise business rules | Application business rules |
|---|---|
| Order cannot contain zero items | Create an order workflow |
| Account balance cannot be negative | Transfer funds between accounts |
| Product price cannot be negative | Calculate a shopping cart |
| Subscription has valid lifecycle states | Cancel a subscription |
| Invoice total follows pricing rules | Generate an invoice |

Entities commonly enforce enterprise-wide rules.

Use cases coordinate application-specific operations.

The exact boundary depends on the business domain, but the goal is to keep reusable business invariants separate from delivery and infrastructure details.

# 🗁 Testing Clean Architecture

Clean Architecture supports testing at different levels.

**Entity tests**

Test business rules without infrastructure.

```typescript
test("calculates order total", () => {
  const order = new Order("order-1", "customer-1", [
    new OrderItem("product-1", 2, 50),
    new OrderItem("product-2", 1, 25)
  ]);

  expect(order.calculateTotal()).toBe(125);
});
```

**Use case tests**

Use test doubles for repository and service interfaces.

```typescript
class InMemoryOrderRepository {
  readonly orders: Order[] = [];

  async save(order: Order): Promise<void> {
    this.orders.push(order);
  }

  async findById(id: string): Promise<Order | null> {
    return this.orders.find((order) => order.id === id) ?? null;
  }
}
```

**Adapter tests**

Verify that infrastructure implementations correctly communicate with external systems.

Examples:

* PostgreSQL repository integration tests.
* Redis adapter tests.
* Payment gateway contract tests.
* HTTP controller tests.

**End-to-end tests**

Verify complete workflows through the public application interfaces.

A balanced strategy combines fast unit tests with integration and end-to-end tests.

# 🗁 Transaction Management

Use cases sometimes require multiple persistence operations to succeed together.

For example, an order workflow may need to:

1. Create an order.
2. Create order items.
3. Update inventory.
4. Save payment information.

The application should coordinate the workflow without becoming dependent on a particular database transaction API.

One option is to define a transaction abstraction:

```typescript
export interface UnitOfWork {
  execute<T>(operation: () => Promise<T>): Promise<T>;
}
```

The infrastructure layer provides a concrete implementation.

The exact design depends on the database and transaction requirements.

For distributed operations involving external services, consider patterns such as:

* Saga.
* Transactional outbox.
* Idempotency.
* Compensating transactions.

A database transaction alone cannot guarantee atomicity across unrelated external systems.

# 🗁 Security Considerations

Clean Architecture helps isolate security-related implementation details, but security must be enforced explicitly.

**Entities**

* Maintain business invariants.
* Reject invalid domain state.
* Prevent illegal state transitions.

**Use cases**

* Enforce application-level authorization.
* Coordinate secure workflows.
* Avoid trusting client-provided permissions.
* Apply business-specific access rules.

**Interface adapters**

* Validate transport-level input.
* Authenticate incoming requests.
* Convert errors safely.
* Avoid exposing internal models.

**Infrastructure**

* Secure database credentials.
* Configure encrypted communication.
* Restrict network access.
* Manage external service secrets.
* Apply logging and monitoring.

Authentication may be handled by an outer adapter, while authorization decisions that depend on business policies belong in the application core.

# 🗁 Error Handling

Errors should be translated as they cross architectural boundaries.

Common categories include:

| Error type | Example | Typical location |
|---|---|---|
| Domain error | Invalid order state | Entity |
| Application error | Customer not found | Use case |
| Infrastructure error | Database timeout | Adapter |
| Transport error | Invalid HTTP request | Controller |
| External service error | Payment provider unavailable | Gateway adapter |

The infrastructure layer should avoid exposing raw database or SDK exceptions to the application.

The controller or presenter should translate application errors into suitable HTTP responses.

```mermaid
flowchart TD
    DB["Database Exception"]
    ADAPTER["Infrastructure Adapter"]
    APP["Application Error"]
    CTRL["HTTP Controller"]
    HTTP["HTTP Response"]

    DB --> ADAPTER
    ADAPTER --> APP
    APP --> CTRL
    CTRL --> HTTP
```

For example, a database connection timeout may become an application-level persistence failure, which the HTTP adapter translates into an appropriate server error response.

# 🗁 Observability

Monitoring should cover the entire application while respecting architectural boundaries.

Useful capabilities include:

* Structured logging.
* Metrics.
* Distributed tracing.
* Error tracking.
* Health checks.
* Request correlation IDs.
* Performance monitoring.

The application core can expose meaningful operation names and outcomes without depending directly on a specific logging or monitoring vendor.

Infrastructure adapters can provide technical details such as database query duration and external API latency.

# 🗁 Advantages of Clean Architecture

**Separation of concerns**

Each layer has a clear responsibility.

**Business logic independence**

Core business rules remain independent of frameworks and databases.

**Improved testability**

Entities and use cases can be tested without external infrastructure.

**Maintainability**

Architectural boundaries reduce unintended coupling.

**Technology flexibility**

External technologies can be replaced through abstractions.

**Reusability**

Application use cases can be invoked through different delivery mechanisms.

**Long-term adaptability**

Infrastructure changes are less likely to require changes to core business rules.

# 🗁 Disadvantages of Clean Architecture

**Initial complexity**

The architecture requires developers to understand multiple layers and dependency boundaries.

**More files and interfaces**

Simple operations may involve several abstractions and mappings.

**Development overhead**

Small features may require more setup than a simpler architecture.

**Learning curve**

Developers unfamiliar with dependency inversion may find the structure difficult initially.

**Potential overengineering**

Applying strict boundaries to very small applications may create unnecessary complexity.

**Mapping overhead**

Data may need to be translated between transport, application, domain, and persistence representations.

# 🗁 Common Architectural Mistakes

**Allowing frameworks into the domain**

Entities should not depend on framework-specific decorators, request objects, or database libraries.

**Putting business logic in controllers**

Controllers should translate external requests and invoke use cases.

**Making use cases depend on concrete repositories**

Use cases should depend on interfaces defined within the application boundary.

**Creating unnecessary abstractions**

Not every class needs an interface. Create abstractions at meaningful boundaries.

**Using database entities as domain entities**

Persistence models and domain models may have different responsibilities and lifecycles.

**Creating oversized use cases**

A use case should have a clear purpose and manageable responsibilities.

**Leaking external models into the application**

Third-party SDK response objects should be translated into application-owned models.

**Treating folder structure as architecture**

A project can have four directories named after Clean Architecture layers and still violate the Dependency Rule.

The dependency direction matters more than the directory names.

# 🗁 Clean Architecture vs Hexagonal Architecture

Both approaches protect business logic from external infrastructure.

| Aspect | Clean Architecture | Hexagonal Architecture |
|---|---|---|
| Main structure | Concentric layers | Core, ports, adapters |
| Main principle | Dependency Rule | Ports and Adapters |
| Core | Entities and use cases | Domain and application |
| External integration | Interface adapters | Primary and secondary adapters |
| Dependency direction | Inward | Toward application core |
| Primary emphasis | Layer boundaries | Communication boundaries |

The approaches are compatible.

A Clean Architecture application can use ports and adapters to implement its infrastructure boundaries.

# 🗁 Clean Architecture vs Layered Architecture

| Aspect | Clean Architecture | Traditional Layered Architecture |
|---|---|---|
| Dependency direction | Strictly inward | Often top-down |
| Domain independence | Explicit objective | Depends on implementation |
| Infrastructure coupling | Isolated through abstractions | May leak into services |
| Testing | Designed for isolated core testing | May require more infrastructure |
| Main focus | Dependency boundaries | Responsibility separation |

Traditional layered architecture can be implemented with strong dependency inversion, but Clean Architecture makes inward dependency direction a central design rule.

# 🗁 Clean Architecture vs Three-Tier Architecture

These concepts solve different architectural concerns.

| Aspect | Clean Architecture | Three-Tier Architecture |
|---|---|---|
| Main focus | Source-code dependency boundaries | Logical and deployment separation |
| Structure | Entities, use cases, adapters, infrastructure | Presentation, application, data |
| Primary concern | Business logic independence | Separation of runtime responsibilities |
| Deployment | Not prescribed | Tiers may be deployed independently |
| Scope | Internal application design | Application and infrastructure organization |

A three-tier system can implement Clean Architecture inside its application tier.

# 🗁 When to Use Clean Architecture

Clean Architecture is especially useful when:

* The application has complex business rules.
* Business logic must survive framework changes.
* Multiple external integrations exist.
* The application needs several delivery mechanisms.
* Automated testing is important.
* Multiple developers maintain the same codebase.
* The system is expected to evolve for years.
* Infrastructure changes should not rewrite business behavior.

A simpler architecture may be preferable when:

* The application is a small prototype.
* Business logic is minimal.
* The system has very limited integration requirements.
* The cost of additional abstractions exceeds their benefits.

Use the architecture to solve actual dependency and maintenance problems.

# 🗁 Implementation Checklist

**Entities**

* [ ] Identify important domain entities.
* [ ] Implement business invariants.
* [ ] Keep framework dependencies outside the domain.
* [ ] Define domain errors.

**Use cases**

* [ ] Identify application operations.
* [ ] Define input and output models.
* [ ] Coordinate domain behavior.
* [ ] Depend on abstractions.
* [ ] Keep use cases focused.

**Interface adapters**

* [ ] Implement controllers.
* [ ] Implement presenters.
* [ ] Implement repository adapters.
* [ ] Map external models into internal models.
* [ ] Translate errors at boundaries.

**Infrastructure**

* [ ] Configure database connections.
* [ ] Implement external service adapters.
* [ ] Configure dependency injection.
* [ ] Manage secrets.
* [ ] Configure logging and monitoring.

**Testing**

* [ ] Test entities independently.
* [ ] Test use cases with test doubles.
* [ ] Test infrastructure adapters.
* [ ] Test API integration.
* [ ] Test end-to-end workflows.

**Architecture validation**

* [ ] Verify dependencies point inward.
* [ ] Prevent domain-to-framework dependencies.
* [ ] Prevent use-case-to-database implementation dependencies.
* [ ] Review abstractions for unnecessary complexity.
* [ ] Document architectural boundaries.

# 🗁 Summary

Clean Architecture organizes software into layers that protect business logic from infrastructure and framework dependencies.

Its commonly used layers are:

* **Entities:** Contain enterprise-wide business rules.
* **Use Cases:** Coordinate application-specific operations.
* **Interface Adapters:** Translate data between internal and external models.
* **Frameworks and Drivers:** Provide concrete infrastructure and delivery mechanisms.

The central principle is the Dependency Rule: source-code dependencies should point inward toward business policies.

Clean Architecture improves testability, maintainability, and technology flexibility when its boundaries are applied consistently.

# 🗁 Knowledge Check

1. What is Clean Architecture?
2. What are its four commonly used layers?
3. What does the Dependency Rule state?
4. What is the difference between an entity and a use case?
5. What responsibilities belong to interface adapters?
6. Why should the domain not depend on Express or PostgreSQL?
7. What is the purpose of repository interfaces?
8. How does dependency injection connect abstractions to implementations?
9. Why should use cases define their own input and output models?
10. What is the difference between a controller and a presenter?
11. How does Clean Architecture improve unit testing?
12. Where should infrastructure-specific errors be translated?
13. What is the relationship between Clean Architecture and Dependency Inversion?
14. How is Clean Architecture different from three-tier architecture?
15. Can Clean Architecture and Hexagonal Architecture be combined?

# 🗁 Practical Exercises

**Exercise: Design a Banking Application**

Design a banking application with the following use cases:

* Create an account.
* Deposit money.
* Withdraw money.
* Transfer funds.
* View transaction history.

Identify the entities, use cases, interfaces, and infrastructure adapters.

**Exercise: Implement an Order Use Case**

Create:

* An `Order` entity.
* An `OrderRepository` interface.
* A `CreateOrderUseCase`.
* A PostgreSQL repository implementation.
* An HTTP controller.

Keep the dependency direction pointing inward.

**Exercise: Replace the Database**

Implement an in-memory order repository that satisfies the same interface as the PostgreSQL repository.

Run the same use-case tests against both implementations.

**Exercise: Add a Second Delivery Mechanism**

Expose an existing application use case through a CLI command in addition to its REST endpoint.

Avoid duplicating business logic.

**Exercise: Review Dependency Boundaries**

Inspect an existing Node.js or TypeScript project.

Identify:

* Framework dependencies inside business logic.
* Direct database dependencies inside use cases.
* Business rules inside controllers.
* Opportunities to introduce meaningful abstractions.

Refactor one workflow while preserving its behavior.
