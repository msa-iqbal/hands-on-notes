# Hexagonal Architecture

Hexagonal Architecture is a software architecture pattern that organizes an application around its core business logic while isolating it from external technologies and infrastructure.

It is also known as **Ports and Adapters Architecture**.

The central idea is that application business logic should not depend directly on external systems such as:

* Databases.
* Web frameworks.
* User interfaces.
* Message brokers.
* External APIs.
* File systems.
* Third-party services.

Instead, the application defines interfaces called **ports**, and external components implement those interfaces through **adapters**.

This approach makes applications easier to test, maintain, extend, and adapt to changing infrastructure.

Hexagonal Architecture is particularly useful for applications with complex business rules, multiple external integrations, or long-term maintenance requirements.

# 🗁 What Is Hexagonal Architecture?

Hexagonal Architecture divides an application into two major areas:

* **Inside:** The application core, containing business rules and application behavior.
* **Outside:** External systems and infrastructure that interact with the application through ports and adapters.

The hexagonal shape is a conceptual representation. It does not mean that an application must literally contain six components or six sides.

```mermaid
flowchart TB
    subgraph EXT["External Systems"]
        WEB["Web Interface"]
        CLI["CLI"]
        DB["Database"]
        API["External API"]
        MQ["Message Broker"]
    end

    subgraph HEX["Hexagonal Application"]
        subgraph CORE["Application Core"]
            DOMAIN["Domain Model"]
            SERVICE["Application Services"]
        end

        PORTS["Ports"]
        ADAPTERS["Adapters"]

        ADAPTERS --> PORTS
        PORTS --> SERVICE
        SERVICE --> DOMAIN
    end

    WEB --> ADAPTERS
    CLI --> ADAPTERS
    ADAPTERS --> DB
    ADAPTERS --> API
    ADAPTERS --> MQ
```

The diagram illustrates the architectural idea. In an actual implementation, incoming adapters invoke application ports, while outgoing adapters implement ports defined by the application.

# 🗁 Why Hexagonal Architecture Exists

Traditional applications often become tightly coupled to their infrastructure.

For example, a business service might directly use:

* An Express request object.
* A PostgreSQL connection.
* A Redis client.
* A payment gateway SDK.

This makes the business logic dependent on specific technologies.

Consider the following example:

```typescript
import { Pool } from "pg";

export class OrderService {
  constructor(private readonly db: Pool) {}

  async createOrder(customerId: number) {
    const result = await this.db.query(
      "INSERT INTO orders (customer_id) VALUES ($1) RETURNING *",
      [customerId]
    );

    return result.rows[0];
  }
}
```

The service directly depends on PostgreSQL.

If the application changes its database technology, the service may require modifications.

It is also harder to test because the business operation is coupled to database infrastructure.

Hexagonal Architecture addresses this by introducing an abstraction between business logic and external systems.

# 🗁 Core Concepts

The main concepts are:

* Domain.
* Application.
* Ports.
* Adapters.
* Dependency direction.
* Infrastructure isolation.

# 🗁 Domain

The domain represents the business concepts and rules of the application.

It contains the behavior and constraints that define how the business operates.

Examples in an e-commerce application include:

* Order.
* Product.
* Customer.
* Payment.
* Inventory.
* Discount.
* Shipping.

Domain logic should not depend on web frameworks, databases, or infrastructure libraries.

Example:

```typescript
export class Order {
  constructor(
    public readonly id: string,
    public readonly customerId: string,
    private items: OrderItem[]
  ) {
    if (items.length === 0) {
      throw new Error("An order must contain at least one item.");
    }
  }

  getItems(): OrderItem[] {
    return [...this.items];
  }

  calculateTotal(): number {
    return this.items.reduce(
      (total, item) => total + item.quantity * item.unitPrice,
      0
    );
  }
}

export class OrderItem {
  constructor(
    public readonly productId: string,
    public readonly quantity: number,
    public readonly unitPrice: number
  ) {
    if (quantity <= 0) {
      throw new Error("Quantity must be greater than zero.");
    }

    if (unitPrice < 0) {
      throw new Error("Unit price cannot be negative.");
    }
  }
}
```

The domain model enforces business rules without knowing how orders are stored or accessed.

# 🗁 Application

The application layer coordinates use cases.

A use case describes an operation that the application supports.

Examples include:

* Create an order.
* Register a customer.
* Cancel an order.
* Process a payment.
* Update inventory.
* Generate an invoice.

Application services coordinate domain objects and use ports to communicate with external systems.

Example:

```typescript
import { Order } from "../domain/order";
import type { OrderRepository } from "../ports/order-repository.port";

export class CreateOrderUseCase {
  constructor(
    private readonly orderRepository: OrderRepository
  ) {}

  async execute(input: {
    customerId: string;
    items: {
      productId: string;
      quantity: number;
      unitPrice: number;
    }[];
  }) {
    const orderItems = input.items.map(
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
      orderItems
    );

    await this.orderRepository.save(order);

    return {
      id: order.id,
      total: order.calculateTotal()
    };
  }
}
```

The use case depends on an abstraction rather than a concrete database implementation.

# 🗁 Ports

A port is an interface that defines how the application communicates with something outside its core.

Ports describe required capabilities rather than specific technologies.

There are two main categories:

* Primary ports, also called driving ports.
* Secondary ports, also called driven ports.

# 🗁 Primary Ports

Primary ports define operations that external actors can request from the application.

They represent the application's exposed capabilities.

Examples:

* Create an order.
* Register a user.
* Search products.
* Cancel a booking.
* Generate a report.

Example:

```typescript
export interface CreateOrderPort {
  execute(input: CreateOrderInput): Promise<CreateOrderResult>;
}

export interface CreateOrderInput {
  customerId: string;
  items: {
    productId: string;
    quantity: number;
    unitPrice: number;
  }[];
}

export interface CreateOrderResult {
  id: string;
  total: number;
}
```

A web controller, CLI command, or message consumer can invoke the same primary port.

# 🗁 Secondary Ports

Secondary ports define capabilities that the application requires from external systems.

They are implemented by infrastructure adapters.

Examples:

* Save an order.
* Find a customer.
* Send an email.
* Process a payment.
* Publish an event.
* Read a file.

Example:

```typescript
import { Order } from "../domain/order";

export interface OrderRepository {
  save(order: Order): Promise<void>;

  findById(id: string): Promise<Order | null>;
}
```

The application defines this interface because it needs order persistence.

The database adapter implements it.

# 🗁 Primary Adapters

A primary adapter translates an external request into a call to an application use case.

Primary adapters are also called driving or inbound adapters.

Examples:

* REST controllers.
* GraphQL resolvers.
* CLI commands.
* WebSocket handlers.
* Message consumers.
* Scheduled job handlers.

Example:

```typescript
import { Request, Response } from "express";
import { CreateOrderUseCase } from "../../application/create-order.use-case";

export class OrderController {
  constructor(
    private readonly createOrder: CreateOrderUseCase
  ) {}

  async create(req: Request, res: Response) {
    const result = await this.createOrder.execute({
      customerId: req.body.customerId,
      items: req.body.items
    });

    return res.status(201).json(result);
  }
}
```

The controller translates HTTP input into application input.

It should not contain the core business rules or direct database operations.

# 🗁 Secondary Adapters

A secondary adapter implements a port required by the application.

Secondary adapters are also called driven or outbound adapters.

Examples:

* PostgreSQL repository.
* MongoDB repository.
* Redis cache adapter.
* SMTP email adapter.
* Payment gateway adapter.
* File storage adapter.

Example:

```typescript
import { Pool } from "pg";
import { Order } from "../../domain/order";
import { OrderRepository } from "../../application/ports/order-repository.port";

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

    return this.mapToDomain(result.rows[0]);
  }

  private mapToDomain(row: {
    id: string;
    customer_id: string;
  }): Order {
    // A complete implementation would also load order items.
    return new Order(row.id, row.customer_id, [
      new OrderItem("example-product", 1, 0)
    ]);
  }
}
```

The repository adapter translates between the application's domain model and the database representation.

The example mapping is illustrative; a production implementation must reconstruct all required order items and preserve the complete domain state.

# 🗁 Ports and Adapters Relationship

The following diagram shows how primary and secondary adapters interact with the application core.

```mermaid
flowchart TB
    subgraph IN["Primary Adapters"]
        REST["REST Controller"]
        CLI["CLI Adapter"]
        EVENT["Message Consumer"]
    end

    subgraph APP["Application Core"]
        PP["Primary Ports"]
        UC["Use Cases"]
        SP["Secondary Ports"]
        DOMAIN["Domain Model"]

        PP --> UC
        UC --> DOMAIN
        UC --> SP
    end

    subgraph OUT["Secondary Adapters"]
        PG["PostgreSQL Adapter"]
        REDIS["Redis Adapter"]
        EMAIL["Email Adapter"]
        PAYMENT["Payment Adapter"]
    end

    REST --> PP
    CLI --> PP
    EVENT --> PP

    SP --> PG
    SP --> REDIS
    SP --> EMAIL
    SP --> PAYMENT
```

Primary adapters invoke application capabilities.

Secondary adapters provide the infrastructure capabilities that application use cases need.

# 🗁 Dependency Direction

One of the most important rules of Hexagonal Architecture is dependency direction.

The application core should not depend on concrete infrastructure implementations.

Instead:

* The application defines ports.
* Infrastructure adapters implement those ports.
* Dependency injection connects the implementations to the application.

```mermaid
flowchart LR
    subgraph CORE["Application Core"]
        PORT["Repository Interface"]
        USECASE["Application Use Case"]
        USECASE --> PORT
    end

    subgraph INFRA["Infrastructure"]
        ADAPTER["PostgreSQL Adapter"]
    end

    ADAPTER -.->|"Implements interface"| PORT
```

The source-code dependency points toward the abstraction owned by the application.

This is closely related to the Dependency Inversion Principle.

# 🗁 Hexagonal Architecture Request Flow

Consider an HTTP request to create an order.

```mermaid
sequenceDiagram
    actor User
    participant Controller as REST Adapter
    participant Port as Primary Port
    participant UseCase as Application Use Case
    participant RepoPort as Repository Port
    participant Repo as PostgreSQL Adapter
    participant DB as Database

    User->>Controller: POST /orders
    Controller->>Port: execute(input)
    Port->>UseCase: Invoke use case
    UseCase->>UseCase: Validate and create order
    UseCase->>RepoPort: save(order)
    RepoPort->>Repo: Adapter implementation
    Repo->>DB: INSERT order
    DB-->>Repo: Success
    Repo-->>UseCase: Completed
    UseCase-->>Controller: Order result
    Controller-->>User: HTTP 201
```

The application use case does not know that the request originated from an HTTP endpoint or that PostgreSQL stores the order.

It only knows the ports it needs.

# 🗁 Multiple Adapters for One Port

A major advantage of ports and adapters is that one port can have multiple implementations.

For example, an application may use different order repositories in different environments:

* PostgreSQL in production.
* SQLite in integration tests.
* In-memory repository in unit tests.
* MongoDB in an alternative deployment.

```mermaid
flowchart TB
    PORT["Order Repository Port"]

    PG["PostgreSQL Adapter"]
    SQLITE["SQLite Adapter"]
    MEMORY["In-Memory Adapter"]
    MONGO["MongoDB Adapter"]

    PG --> PORT
    SQLITE --> PORT
    MEMORY --> PORT
    MONGO --> PORT
```

The application use case can work with any compatible implementation.

The choice of adapter is made during application composition or dependency injection.

# 🗁 Example Project Structure

A practical Node.js and TypeScript project can organize code as follows:

```text
src/
│
├── domain/
│   ├── entities/
│   │   ├── order.entity.ts
│   │   └── order-item.entity.ts
│   ├── value-objects/
│   └── errors/
│
├── application/
│   ├── use-cases/
│   │   └── create-order.use-case.ts
│   ├── ports/
│   │   ├── inbound/
│   │   │   └── create-order.port.ts
│   │   └── outbound/
│   │       ├── order-repository.port.ts
│   │       └── payment-gateway.port.ts
│   └── services/
│
├── adapters/
│   ├── inbound/
│   │   ├── http/
│   │   │   └── order.controller.ts
│   │   └── messaging/
│   │       └── order.consumer.ts
│   │
│   └── outbound/
│       ├── persistence/
│       │   └── postgres-order.repository.ts
│       ├── payment/
│       │   └── stripe-payment.adapter.ts
│       └── messaging/
│           └── event-publisher.adapter.ts
│
├── infrastructure/
│   ├── database/
│   │   └── postgres.connection.ts
│   ├── config/
│   └── logging/
│
├── bootstrap/
│   └── container.ts
│
└── main.ts
```

The directory names are conventions rather than mandatory rules.

The essential requirement is that business logic remains independent of infrastructure implementations.

# 🗁 Dependency Injection

Dependency injection connects ports to their concrete adapters.

For example:

```typescript
import { Pool } from "pg";
import { CreateOrderUseCase } from "../application/use-cases/create-order.use-case";
import { PostgresOrderRepository } from "../adapters/outbound/persistence/postgres-order.repository";

const database = new Pool({
  connectionString: process.env.DATABASE_URL
});

const orderRepository = new PostgresOrderRepository(database);

export const createOrderUseCase = new CreateOrderUseCase(
  orderRepository
);
```

This composition code belongs to the application's startup or bootstrap layer.

It decides which infrastructure implementations the application will use.

The core use case does not need to import or construct PostgreSQL dependencies.

# 🗁 Testing Hexagonal Applications

Hexagonal Architecture makes testing easier because external dependencies can be replaced with test adapters.

**Domain tests**

Test business rules without databases, HTTP servers, or external services.

```typescript
import { Order, OrderItem } from "./order";

test("calculates order total", () => {
  const order = new Order("order-1", "customer-1", [
    new OrderItem("product-1", 2, 50),
    new OrderItem("product-2", 1, 25)
  ]);

  expect(order.calculateTotal()).toBe(125);
});
```

**Application tests**

Use an in-memory repository or mock adapter.

```typescript
import { Order } from "../../domain/order";
import { CreateOrderUseCase } from "./create-order.use-case";

class InMemoryOrderRepository {
  readonly orders: Order[] = [];

  async save(order: Order): Promise<void> {
    this.orders.push(order);
  }

  async findById(id: string): Promise<Order | null> {
    return this.orders.find((order) => order.id === id) ?? null;
  }
}

test("creates and saves an order", async () => {
  const repository = new InMemoryOrderRepository();
  const useCase = new CreateOrderUseCase(repository);

  const result = await useCase.execute({
    customerId: "customer-1",
    items: [
      {
        productId: "product-1",
        quantity: 2,
        unitPrice: 50
      }
    ]
  });

  expect(result.total).toBe(100);
  expect(repository.orders).toHaveLength(1);
});
```

**Adapter integration tests**

Test concrete adapters against representative external infrastructure.

Examples:

* PostgreSQL repository tests.
* Redis adapter tests.
* Payment gateway contract tests.
* HTTP controller integration tests.

**End-to-end tests**

Test complete workflows through the public interfaces.

A good testing strategy combines isolated unit tests with integration tests that verify actual adapter behavior.

# 🗁 Replacing Infrastructure

One of the strongest advantages of this architecture is the ability to replace infrastructure without rewriting core business logic.

For example, an application can migrate from PostgreSQL to MongoDB by introducing a new adapter that implements the same repository port.

```mermaid
flowchart TB
    APP["Application Core"]
    PORT["Order Repository Port"]

    PG["PostgreSQL Adapter"]
    MONGO["MongoDB Adapter"]

    APP --> PORT
    PG -.->|"Implementation A"| PORT
    MONGO -.->|"Implementation B"| PORT
```

The application may still need changes if the new database has different transaction, consistency, or data-model capabilities.

Hexagonal Architecture reduces coupling; it does not eliminate the engineering work required for a technology migration.

# 🗁 External Service Integration

The same approach applies to third-party services.

For example, a payment port can hide the details of a payment provider.

```typescript
export interface PaymentGateway {
  charge(input: {
    customerId: string;
    amount: number;
    currency: string;
  }): Promise<{
    transactionId: string;
    status: "success" | "failed";
  }>;
}
```

A concrete adapter can implement this interface using a payment provider SDK.

```typescript
export class ExamplePaymentAdapter implements PaymentGateway {
  async charge(input: {
    customerId: string;
    amount: number;
    currency: string;
  }) {
    // Call the external provider here.
    return {
      transactionId: crypto.randomUUID(),
      status: "success" as const
    };
  }
}
```

The application service depends on `PaymentGateway`, not on a specific provider SDK.

This makes it possible to switch providers or use a test implementation without changing the application use case.

# 🗁 Error Handling

Errors should be handled at appropriate architectural boundaries.

**Domain errors**

Represent violations of business rules.

Examples:

* Empty order.
* Invalid quantity.
* Unsupported order transition.

**Application errors**

Represent failures while executing a use case.

Examples:

* Customer not found.
* Payment declined.
* Order already processed.

**Adapter errors**

Represent infrastructure failures.

Examples:

* Database unavailable.
* External API timeout.
* Message broker connection failure.

Adapters should translate infrastructure-specific errors into application-understandable errors where appropriate.

The HTTP adapter can then translate application errors into HTTP responses.

```mermaid
flowchart TD
    D["Domain Error"]
    A["Application Error"]
    X["Adapter Error"]
    H["HTTP Error Response"]

    D --> A
    X --> A
    A --> H
```

Avoid leaking database exceptions, internal SDK errors, or stack traces into public API responses.

# 🗁 Transactions and Unit of Work

An application use case may need multiple repository operations to succeed as a single logical operation.

For example, creating an order may involve:

* Saving an order.
* Saving order items.
* Updating inventory.

A transaction port or unit-of-work abstraction can allow the application to coordinate transactional work without depending directly on a specific database library.

The concrete database adapter implements the required transaction behavior.

Not every application needs a dedicated unit-of-work abstraction. Introduce one when multiple operations genuinely require coordinated transactional boundaries.

# 🗁 Security Considerations

Hexagonal Architecture improves separation of concerns but does not automatically provide security.

Security must be enforced across the system.

**Application core**

* Enforce business authorization.
* Validate domain invariants.
* Protect sensitive workflows.
* Avoid trusting unvalidated input.

**Primary adapters**

* Authenticate requests.
* Validate transport-level input.
* Apply rate limiting.
* Enforce secure communication.
* Avoid exposing internal errors.

**Secondary adapters**

* Restrict database permissions.
* Protect external service credentials.
* Configure network access.
* Apply timeouts.
* Validate external responses.

**Dependency management**

* Keep infrastructure packages outside the domain.
* Avoid unnecessary dependencies.
* Pin and update packages.
* Protect configuration secrets.

# 🗁 Observability

The application core should expose enough information for external adapters and infrastructure to support reliable monitoring.

Useful practices include:

* Structured logging.
* Correlation identifiers.
* Distributed tracing.
* Application metrics.
* Adapter-level error metrics.
* Health checks.
* Performance monitoring.

For example, a request may enter through an HTTP adapter, invoke a use case, access PostgreSQL, and call a payment provider.

A shared trace identifier helps connect all these operations.

# 🗁 Advantages of Hexagonal Architecture

**Infrastructure independence**

Business logic is isolated from specific technologies.

**Improved testability**

Ports allow external systems to be replaced with mocks, fakes, or in-memory implementations.

**Maintainability**

Business rules remain separate from infrastructure details.

**Technology flexibility**

Databases, APIs, and other external services can be replaced through new adapters.

**Multiple interfaces**

The same application core can support REST, GraphQL, CLI, and messaging interfaces.

**Reduced coupling**

Changes in external frameworks are less likely to affect core business behavior.

**Clear boundaries**

Ports define the capabilities required by and exposed from the application.

# 🗁 Disadvantages of Hexagonal Architecture

**More abstractions**

Ports and adapters introduce additional interfaces and classes.

**Initial complexity**

Developers must understand dependency direction and architectural boundaries.

**More code**

Simple operations may require multiple files and mappings.

**Potential overengineering**

Small applications with limited business logic may not benefit from this level of separation.

**Mapping overhead**

Adapters may need to translate between transport, domain, and persistence models.

**Boundary management**

Poorly designed interfaces can still create tight coupling.

# 🗁 Common Mistakes

**Making the domain depend on infrastructure**

Domain entities should not import database drivers or web framework packages.

**Creating unnecessary ports**

Not every internal class needs an interface. Introduce ports at meaningful boundaries where the application interacts with external capabilities.

**Putting business logic inside adapters**

Adapters should translate external communication into application operations. They should not become the primary location for business rules.

**Treating repositories as the entire architecture**

Repositories are only one possible type of outbound adapter. Applications may also need payment, notification, messaging, and storage ports.

**Using generic interfaces without a clear purpose**

Interfaces should represent meaningful application capabilities rather than merely duplicate every infrastructure method.

**Leaking transport models into the domain**

HTTP request objects and response DTOs should not become domain entities.

**Confusing ports with adapters**

A port defines an interface. An adapter implements or invokes that interface.

**Overusing dependency injection**

Dependency injection should clarify composition and dependencies, not introduce unnecessary complexity.

# 🗁 Hexagonal vs Layered Architecture

| Aspect | Layered Architecture | Hexagonal Architecture |
|---|---|---|
| Primary organization | Layers | Core, ports, adapters |
| Dependency management | Often layer-oriented | Directed toward the core |
| Infrastructure isolation | Depends on implementation | Explicit architectural objective |
| External integrations | Often handled by infrastructure layers | Handled through adapters |
| Testing | Can require infrastructure setup | Ports make substitution easier |
| Main focus | Separation of responsibilities | Isolation of application behavior |

Layered Architecture organizes the application into logical levels.

Hexagonal Architecture emphasizes isolating the application core from external technologies.

They can be combined. A hexagonal application may use layers internally within its domain, application, and adapter components.

# 🗁 Hexagonal vs Clean Architecture

Both architectures aim to protect business logic from infrastructure dependencies.

| Aspect | Hexagonal Architecture | Clean Architecture |
|---|---|---|
| Main concept | Ports and adapters | Concentric architectural layers |
| Main boundary | Application ports | Dependency boundaries between layers |
| Core | Domain and application logic | Entities and use cases |
| Infrastructure | Adapters | Frameworks and drivers |
| Dependency direction | Toward application core | Toward inner layers |

The two approaches are closely related and can be combined in practical systems.

Hexagonal Architecture provides a clear model for external communication, while Clean Architecture provides a broader model for organizing application responsibilities.

# 🗁 Hexagonal vs Microservices

These architectures address different concerns.

| Aspect | Hexagonal Architecture | Microservices |
|---|---|---|
| Primary concern | Internal application boundaries | Service decomposition |
| Deployment | Can be a single application | Multiple independently deployable services |
| Communication | Ports and adapters | APIs, messaging, RPC |
| Data ownership | Application-defined | Usually owned by individual services |
| Scope | Application-level architecture | Distributed system architecture |

A microservice can use Hexagonal Architecture internally.

For example, an order service may have REST adapters, message adapters, domain logic, and PostgreSQL adapters.

# 🗁 When to Use Hexagonal Architecture

Use Hexagonal Architecture when:

* Business rules are complex.
* Infrastructure may change.
* Multiple external services are integrated.
* The application needs multiple interfaces.
* Automated testing is important.
* The application has a long expected lifespan.
* Business logic must remain independent of frameworks.
* Different teams maintain application and infrastructure integrations.

It may be unnecessary when:

* The application is a small static website.
* Business logic is minimal.
* There are very few external integrations.
* A simple implementation is more valuable than extensive abstraction.

The architecture should solve real coupling and maintainability problems rather than introduce interfaces without meaningful boundaries.

# 🗁 Implementation Checklist

**Domain**

* [ ] Define domain entities and value objects.
* [ ] Implement business invariants.
* [ ] Keep framework dependencies outside the domain.
* [ ] Define domain-specific errors.

**Application**

* [ ] Identify application use cases.
* [ ] Define primary ports.
* [ ] Define required secondary ports.
* [ ] Coordinate domain operations.
* [ ] Avoid direct infrastructure dependencies.

**Adapters**

* [ ] Implement primary adapters.
* [ ] Implement secondary adapters.
* [ ] Translate external data into application models.
* [ ] Handle infrastructure errors.
* [ ] Keep adapters focused on communication.

**Infrastructure**

* [ ] Configure dependency injection.
* [ ] Configure database connections.
* [ ] Manage external service credentials.
* [ ] Configure logging and monitoring.
* [ ] Configure startup and shutdown behavior.

**Testing**

* [ ] Test domain rules independently.
* [ ] Test application use cases with test adapters.
* [ ] Test database adapters.
* [ ] Test external service integrations.
* [ ] Test complete application workflows.

# 🗁 Summary

Hexagonal Architecture, also known as Ports and Adapters Architecture, isolates business logic from external systems.

Its major concepts are:

* **Domain:** Contains business concepts and rules.
* **Application:** Coordinates use cases.
* **Ports:** Define interfaces for communication.
* **Adapters:** Connect external systems to the application.

Primary adapters invoke application capabilities, while secondary adapters implement the capabilities required by the application.

The architecture encourages dependency inversion, infrastructure independence, testability, and maintainability.

Its central principle is simple: business logic should not be controlled by the technologies used to deliver, store, or integrate the application.

# 🗁 Knowledge Check

1. What is Hexagonal Architecture?
2. Why is it also called Ports and Adapters Architecture?
3. What is the difference between a port and an adapter?
4. What is a primary port?
5. What is a secondary port?
6. What is the difference between a primary adapter and a secondary adapter?
7. Why should the application core avoid depending on PostgreSQL?
8. How does dependency inversion support Hexagonal Architecture?
9. Why can one port have multiple adapters?
10. How can an in-memory repository improve unit testing?
11. What responsibilities belong in the domain?
12. What responsibilities belong in application use cases?
13. How should infrastructure errors be translated?
14. How is Hexagonal Architecture different from Layered Architecture?
15. Can a microservice use Hexagonal Architecture internally?

# 🗁 Practical Exercises

**Exercise: Design a Library Application**

Design a library management application using Hexagonal Architecture.

Identify:

* Domain entities.
* Application use cases.
* Primary ports.
* Secondary ports.
* Primary adapters.
* Secondary adapters.

**Exercise: Implement an Order Repository Port**

Create an `OrderRepository` interface and implement:

* A PostgreSQL adapter.
* An in-memory adapter.

Use both implementations with the same application use case.

**Exercise: Add Multiple Primary Adapters**

Expose the same order creation use case through:

* A REST endpoint.
* A CLI command.

Ensure both interfaces invoke the same application capability.

**Exercise: Integrate a Payment Provider**

Create a `PaymentGateway` port and implement a test adapter.

Then implement a concrete adapter for an external payment provider without changing the order use case.

**Exercise: Test Infrastructure Independence**

Write unit tests for the domain and application layers without starting a database or HTTP server.

Document which dependencies were replaced with test adapters and why.
