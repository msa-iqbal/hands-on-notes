# Layered Architecture

Layered Architecture is a software architectural pattern that organizes an application into logical layers, with each layer responsible for a specific set of concerns.

Each layer provides services to other layers through defined interfaces. This separation makes software easier to understand, develop, test, maintain, and evolve.

Layered Architecture is commonly used in enterprise applications, web applications, desktop software, and traditional monolithic systems.

# 🗁 What Is Layered Architecture?

Layered Architecture divides an application into horizontal layers based on responsibilities.

A typical implementation contains four logical layers:

* **Presentation Layer:** Handles user interaction and external requests.
* **Application Layer:** Coordinates application workflows and use cases.
* **Domain Layer:** Contains business rules and core domain models.
* **Infrastructure Layer:** Implements technical operations such as database access, external APIs, messaging, and file storage.

Each layer has a defined responsibility and should avoid taking on responsibilities that belong to another layer.

# 🗁 Basic Layered Architecture

```mermaid
flowchart TB
    P["Presentation Layer"]
    A["Application Layer"]
    D["Domain Layer"]
    I["Infrastructure Layer"]

    P --> A
    A --> D
    A --> I
    I --> D

    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style A fill:#dcfce7,stroke:#16a34a,color:#052e16
    style D fill:#fef3c7,stroke:#d97706,color:#451a03
    style I fill:#f3e8ff,stroke:#9333ea,color:#3b0764
```

The diagram represents logical responsibilities and dependencies. It does not mean that every layer must run on a separate server.

# 🗁 Why Use Layered Architecture?

Without architectural separation, an application can become tightly coupled.

For example, a single controller might:

* Receive HTTP requests.
* Validate input.
* Apply business rules.
* Calculate prices.
* Execute SQL queries.
* Send emails.
* Format HTTP responses.

When all these responsibilities exist in one place, changing one concern can affect several unrelated parts of the application.

Layered Architecture addresses these problems through separation of concerns.

Its main objectives include:

* Organizing code by responsibility.
* Reducing coupling.
* Improving cohesion.
* Separating business logic from infrastructure.
* Supporting independent testing.
* Encouraging reusable application operations.
* Making maintenance easier.
* Establishing clear dependency boundaries.

# 🗁 Layer vs Tier

Layer and tier are related concepts, but they describe different architectural dimensions.

**Layer** describes the logical organization of software responsibilities.

**Tier** describes the physical or deployment organization of an application.

| Aspect | Layer | Tier |
|---|---|---|
| Meaning | Logical separation | Physical deployment separation |
| Focus | Responsibility | Infrastructure and deployment |
| Location | Can exist in one process | Usually separate processes or infrastructure |
| Communication | Method calls or interfaces | Network or process communication |
| Example | Presentation and domain layers | Web server and database server |

For example, a Node.js application may contain presentation, application, domain, and infrastructure layers while running in one process. Its PostgreSQL database may run on another server.

The application has four logical layers and two deployment tiers.

# 🗁 Presentation Layer

The Presentation Layer is responsible for interaction between the application and external users or systems.

In a web application, it commonly contains:

* HTTP controllers.
* Route handlers.
* Request validation.
* Response serialization.
* Authentication integration.
* Authorization integration.
* View rendering.
* Presentation-specific DTOs.

Its primary responsibility is to translate external requests into application operations and translate application results into external responses.

Example:

```typescript
interface CreateOrderRequest {
  customerId: string;
  productId: string;
  quantity: number;
}

class OrderController {
  constructor(
    private readonly createOrder: CreateOrderUseCase
  ) {}

  async create(request: CreateOrderRequest) {
    const result = await this.createOrder.execute({
      customerId: request.customerId,
      productId: request.productId,
      quantity: request.quantity,
    });

    return {
      status: "created",
      orderId: result.orderId,
    };
  }
}
```

The controller delegates the actual order operation to the application layer.

It should not directly implement core business rules or contain database queries.

# 🗁 Application Layer

The Application Layer coordinates use cases and application workflows.

It defines the operations that the application provides to users and other systems.

Typical responsibilities include:

* Coordinating domain operations.
* Executing application use cases.
* Calling repositories through interfaces.
* Coordinating multiple domain objects.
* Managing transaction boundaries.
* Applying application-level authorization policies.
* Publishing application events.
* Returning application results.

Example:

```typescript
interface CreateOrderInput {
  customerId: string;
  productId: string;
  quantity: number;
}

interface CreateOrderOutput {
  orderId: string;
}

class CreateOrderUseCase {
  constructor(
    private readonly orders: OrderRepository,
    private readonly products: ProductRepository
  ) {}

  async execute(
    input: CreateOrderInput
  ): Promise<CreateOrderOutput> {
    const product = await this.products.findById(
      input.productId
    );

    if (!product) {
      throw new Error("Product not found");
    }

    const order = Order.create({
      customerId: input.customerId,
      product,
      quantity: input.quantity,
    });

    await this.orders.save(order);

    return {
      orderId: order.id,
    };
  }
}
```

The application layer coordinates the operation, while the domain model enforces business invariants.

# 🗁 Domain Layer

The Domain Layer contains the core business concepts, rules, and behaviors of the application.

It should express the business domain without depending on HTTP frameworks, database libraries, or infrastructure implementations.

Typical components include:

* Entities.
* Value objects.
* Domain services.
* Domain events.
* Business policies.
* Repository interfaces.
* Domain exceptions.

Example entity:

```typescript
class Order {
  private constructor(
    public readonly id: string,
    public readonly customerId: string,
    public readonly productId: string,
    public readonly quantity: number,
    public readonly unitPrice: number
  ) {}

  static create(input: {
    customerId: string;
    product: Product;
    quantity: number;
  }): Order {
    if (input.quantity <= 0) {
      throw new Error("Quantity must be positive");
    }

    if (!input.product.isAvailable()) {
      throw new Error("Product is unavailable");
    }

    return new Order(
      crypto.randomUUID(),
      input.customerId,
      input.product.id,
      input.quantity,
      input.product.price
    );
  }

  get totalPrice(): number {
    return this.quantity * this.unitPrice;
  }
}
```

The domain layer protects business invariants regardless of whether an operation originates from an HTTP request, a background worker, or another application.

# 🗁 Infrastructure Layer

The Infrastructure Layer implements technical operations required by the application.

Typical responsibilities include:

* Database connections.
* Repository implementations.
* ORM configuration.
* External API clients.
* Message broker integration.
* File storage.
* Email delivery.
* Cache implementations.
* Logging and telemetry adapters.

Example repository implementation:

```typescript
class PostgresOrderRepository
  implements OrderRepository
{
  constructor(
    private readonly database: Database
  ) {}

  async save(order: Order): Promise<void> {
    await this.database.query(
      `
        INSERT INTO orders (
          id,
          customer_id,
          product_id,
          quantity,
          unit_price
        )
        VALUES ($1, $2, $3, $4, $5)
      `,
      [
        order.id,
        order.customerId,
        order.productId,
        order.quantity,
        order.unitPrice,
      ]
    );
  }

  async findById(id: string): Promise<Order | null> {
    const result = await this.database.query(
      "SELECT * FROM orders WHERE id = $1",
      [id]
    );

    if (result.rows.length === 0) {
      return null;
    }

    const row = result.rows[0];

    // Reconstruct the domain object using the
    // application's chosen mapping strategy.
    return OrderMapper.toDomain(row);
  }
}
```

Infrastructure provides implementations behind interfaces owned by the application or domain.

This allows the application to use a repository without knowing whether its data comes from PostgreSQL, MongoDB, or another storage system.

# 🗁 Dependency Direction

Dependency direction determines which layers are allowed to know about other layers.

A dependency-inverted design generally follows these rules:

* Presentation depends on application contracts.
* Application depends on domain logic and required abstractions.
* Domain depends on its own concepts and language-level facilities.
* Infrastructure implements abstractions defined by inner layers.

```mermaid
flowchart TB
    P["Presentation Layer"]
    A["Application Layer"]
    D["Domain Layer"]
    I["Infrastructure Layer"]

    P --> A
    A --> D
    A --> I
    I --> D

    style D fill:#dcfce7,stroke:#16a34a,color:#052e16
```

The application layer may define a repository interface, and the infrastructure layer implements it.

For example:

```typescript
// application/interfaces/order.repository.ts

interface OrderRepository {
  save(order: Order): Promise<void>;

  findById(id: string): Promise<Order | null>;
}
```

The infrastructure implementation satisfies that contract:

```typescript
class PostgresOrderRepository
  implements OrderRepository {
  // PostgreSQL implementation
}
```

The application layer depends on the repository abstraction rather than the PostgreSQL implementation.

# 🗁 Strict Layering

Strict Layered Architecture requires a layer to access only the layer immediately below it.

For example, the presentation layer accesses application services, and the application layer accesses domain operations.

```mermaid
flowchart TB
    P["Presentation"]
    A["Application"]
    D["Domain"]
    C["Domain and Application Contracts"]
    I["Infrastructure Implementations"]

    P --> A
    A --> D
    A --> C
    I -. "Implements contracts" .-> C
```

Strict layering limits direct access to lower-level components.

Advantages:

* Predictable request flow.
* Strong separation of responsibilities.
* Reduced direct coupling.
* Easier architectural enforcement.
* Clearer testing boundaries.

Disadvantages:

* More delegation between layers.
* Additional classes and interfaces.
* Potentially unnecessary overhead for simple operations.
* Some operations require extra coordination.

Strict access rules should not be confused with dependency inversion. The domain should not directly depend on infrastructure merely because infrastructure is shown at the bottom of a diagram.

# 🗁 Relaxed Layering

Relaxed Layered Architecture permits a layer to communicate with lower layers without passing through every intermediate layer.

For example, a read-only query might use a dedicated query service or read repository rather than passing through every domain abstraction.

```mermaid
flowchart TB
    P["Presentation"]
    A["Application"]
    D["Domain"]
    I["Infrastructure"]

    P --> A
    A --> D
    A --> I
    P -. "Optional optimized read path" .-> I
```

This approach can reduce unnecessary delegation for simple read operations.

However, bypassing layers should be deliberate and documented.

Otherwise, business rules may become scattered across controllers, repositories, and infrastructure components.

# 🗁 Request Flow Through Layers

Consider a customer placing an order.

The request enters through the presentation layer and is delegated to an application use case.

The use case retrieves product information, asks the domain model to create a valid order, and saves the result through a repository abstraction.

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant UseCase
    participant ProductRepository
    participant Domain
    participant OrderRepository
    participant Database

    Client->>Controller: POST /orders
    Controller->>UseCase: execute(input)
    UseCase->>ProductRepository: findById(productId)
    ProductRepository->>Database: SELECT product
    Database-->>ProductRepository: Product record
    ProductRepository-->>UseCase: Product
    UseCase->>Domain: Create Order
    Domain-->>UseCase: Valid Order
    UseCase->>OrderRepository: save(order)
    OrderRepository->>Database: INSERT order
    Database-->>OrderRepository: Success
    OrderRepository-->>UseCase: Saved
    UseCase-->>Controller: Order result
    Controller-->>Client: HTTP 201
```

The controller does not need to know how the database stores orders.

The domain does not need to know that the operation originated from an HTTP request.

# 🗁 Example Node.js and TypeScript Project Structure

A practical layered application can use the following structure:

```text
src/
├── presentation/
│   ├── controllers/
│   │   └── order.controller.ts
│   ├── routes/
│   │   └── order.routes.ts
│   ├── middleware/
│   │   └── error.middleware.ts
│   └── validators/
│       └── create-order.validator.ts
│
├── application/
│   ├── use-cases/
│   │   └── create-order.use-case.ts
│   ├── dto/
│   │   └── create-order.dto.ts
│   └── interfaces/
│       ├── order.repository.ts
│       └── product.repository.ts
│
├── domain/
│   ├── entities/
│   │   ├── order.ts
│   │   └── product.ts
│   ├── value-objects/
│   ├── services/
│   ├── events/
│   └── exceptions/
│
├── infrastructure/
│   ├── database/
│   │   ├── postgres.database.ts
│   │   └── migrations/
│   ├── repositories/
│   │   ├── postgres-order.repository.ts
│   │   └── postgres-product.repository.ts
│   ├── messaging/
│   ├── external-services/
│   └── logging/
│
├── config/
│   └── environment.ts
│
└── main.ts
```

This structure is illustrative. Smaller applications may combine folders, while larger applications may organize features into separate modules.

# 🗁 DTOs and Data Transfer

A Data Transfer Object (DTO) carries data between architectural boundaries.

DTOs help prevent internal domain models from becoming directly coupled to external request and response formats.

For example, an incoming request might use:

```typescript
interface CreateOrderRequestDto {
  productId: string;
  quantity: number;
}
```

The application layer may receive:

```typescript
interface CreateOrderCommand {
  customerId: string;
  productId: string;
  quantity: number;
}
```

The response may contain:

```typescript
interface CreateOrderResponseDto {
  orderId: string;
  status: string;
}
```

DTOs should represent the needs of the boundary they serve.

Avoid exposing database entities directly as public API responses.

# 🗁 Entities and Value Objects

Entities represent objects with identity and lifecycle.

Examples:

* User.
* Order.
* Product.
* Payment.

Value objects represent concepts defined by their values rather than identity.

Examples:

* Money.
* Email Address.
* Shipping Address.
* Date Range.
* Product Quantity.

For example:

```typescript
class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (amount < 0) {
      throw new Error("Amount cannot be negative");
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

Domain objects should encapsulate relevant invariants rather than relying entirely on external validation.

# 🗁 Repository Abstraction

A repository provides an abstraction for retrieving and persisting domain objects.

The application layer uses the repository contract without depending on its storage implementation.

Example:

```typescript
interface ProductRepository {
  findById(id: string): Promise<Product | null>;

  findAvailable(): Promise<Product[]>;
}
```

Possible implementations include:

* PostgreSQL repository.
* MongoDB repository.
* In-memory repository.
* Remote API repository.

The abstraction should express the application's required operations, not expose unnecessary database-specific functionality.

# 🗁 Dependency Injection

Dependency Injection (DI) provides an object with its required dependencies from an external composition point.

It reduces direct coupling between consumers and implementations.

Example:

```typescript
const database = new PostgresDatabase();

const orderRepository =
  new PostgresOrderRepository(database);

const productRepository =
  new PostgresProductRepository(database);

const createOrder = new CreateOrderUseCase(
  orderRepository,
  productRepository
);

const orderController = new OrderController(
  createOrder
);
```

This example uses manual dependency injection.

A DI container can automate object construction in larger applications.

The composition root should be responsible for choosing concrete implementations.

# 🗁 Testing by Layer

Layered Architecture supports focused testing because responsibilities are separated.

| Layer | Testing approach | Example |
|---|---|---|
| Presentation | Unit and integration tests | Validate HTTP response |
| Application | Unit tests | Verify use-case workflow |
| Domain | Unit tests | Verify business invariants |
| Infrastructure | Integration tests | Verify SQL persistence |

Domain tests should generally avoid databases and web frameworks.

Application tests can use mock or in-memory repository implementations.

Infrastructure tests should verify actual integration behavior against the relevant technical dependency.

Example application test:

```typescript
describe("CreateOrderUseCase", () => {
  it("creates an order for an available product", async () => {
    const product = Product.create({
      id: "product-1",
      name: "Keyboard",
      price: 100,
      available: true,
    });

    const products = {
      findById: async () => product,
    };

    const orders = {
      save: async () => undefined,
    };

    const useCase = new CreateOrderUseCase(
      orders as ProductRepository,
      products as ProductRepository
    );

    const result = await useCase.execute({
      customerId: "customer-1",
      productId: "product-1",
      quantity: 2,
    });

    expect(result.orderId).toBeDefined();
  });
});
```

In production code, use correctly typed test doubles or a mocking library rather than relying on unsafe casts.

# 🗁 Transaction Management

Transactions ensure that a group of related database operations is executed according to the database's transaction guarantees.

A transaction might include:

* Creating an order.
* Creating order items.
* Reserving inventory.
* Recording a payment attempt.

The application layer commonly coordinates transaction boundaries, while infrastructure provides the transaction implementation.

Example:

```typescript
interface TransactionManager {
  run<T>(operation: () => Promise<T>): Promise<T>;
}

class CreateOrderUseCase {
  constructor(
    private readonly transactions: TransactionManager,
    private readonly orders: OrderRepository
  ) {}

  async execute(order: Order): Promise<void> {
    await this.transactions.run(async () => {
      await this.orders.save(order);
    });
  }
}
```

This abstraction allows transaction handling to remain independent of a particular database library.

For distributed workflows involving multiple services, a single local database transaction is insufficient. Patterns such as Saga and transactional outbox may be required.

# 🗁 Cross-Layer Concerns

Some concerns affect multiple layers.

Examples include:

* Logging.
* Authentication.
* Authorization.
* Validation.
* Error handling.
* Transaction management.
* Caching.
* Observability.

These concerns should be implemented at appropriate boundaries.

For example:

* HTTP request validation belongs at the presentation boundary.
* Business invariants belong in the domain.
* Application authorization policies may belong in the application layer.
* Database connection management belongs in infrastructure.
* Request correlation and distributed tracing may span several layers.

Avoid placing every cross-cutting concern in a single global utility or allowing it to bypass architectural boundaries.

# 🗁 Advantages of Layered Architecture

**Separation of concerns**

Each layer has a specific responsibility.

**Maintainability**

Changes can be localized to the layer responsible for the affected behavior.

**Testability**

Layers can be tested independently using interfaces and test doubles.

**Reusability**

Application operations and domain logic can be reused by different presentation mechanisms.

**Replaceable infrastructure**

Database and external service implementations can be changed behind stable contracts.

**Team organization**

Teams can work on different responsibilities with clearer boundaries.

**Understandability**

Developers can identify where a particular concern should be implemented.

# 🗁 Disadvantages of Layered Architecture

**Additional abstraction**

Small operations may require multiple interfaces, classes, and method calls.

**Performance overhead**

Excessive delegation and unnecessary object mapping can introduce overhead.

**Pass-through layers**

Some layers may simply forward calls without adding meaningful responsibility.

**Rigid boundaries**

Strict layering may make some straightforward read operations unnecessarily complicated.

**Poorly enforced separation**

A project can have separate folders while still allowing business logic and infrastructure concerns to leak across boundaries.

**Potential domain weakness**

If business rules are implemented primarily in application services or controllers, the domain model may become anemic.

# 🗁 Common Layered Architecture Mistakes

**Business logic in controllers**

Controllers should coordinate external requests, not own core business rules.

**Direct database access from presentation**

This creates coupling between HTTP handling and persistence.

**Domain dependence on frameworks**

Core business rules should not require a web framework or ORM to operate.

**Leaking database entities**

Returning ORM models directly from public APIs exposes persistence details.

**Circular dependencies**

A dependency cycle between layers makes the architecture difficult to understand and test.

**Unnecessary pass-through layers**

Do not introduce abstractions that have no meaningful responsibility or architectural benefit.

**Anemic domain models**

Domain entities should encapsulate business behavior and invariants where appropriate.

**Overusing repositories**

Not every database query needs an elaborate repository abstraction. Use abstractions where they protect meaningful boundaries.

**Mixing transaction ownership**

Transaction boundaries should be explicit and consistently managed.

# 🗁 Layered Architecture vs Three-Tier Architecture

Layered Architecture and Three-Tier Architecture are often used together, but they are not identical.

| Aspect | Layered Architecture | Three-Tier Architecture |
|---|---|---|
| Primary concern | Logical organization | Deployment organization |
| Structure | Multiple logical layers | Presentation, application, and data tiers |
| Deployment | Can run in one process | Commonly separated physically |
| Communication | Internal interfaces and calls | Often network communication |
| Example | Presentation, application, domain, infrastructure | Web server, application server, database server |

A three-tier deployment can host a layered application.

The logical layers do not have to map one-to-one to physical tiers.

# 🗁 Layered Architecture vs Hexagonal Architecture

Hexagonal Architecture, also known as Ports and Adapters, focuses on isolating application and domain logic from external systems through ports and adapters.

| Aspect | Layered Architecture | Hexagonal Architecture |
|---|---|---|
| Main organization | Horizontal layers | Core and surrounding adapters |
| Dependency focus | Separation between layers | Dependencies point toward the application core |
| External systems | Usually handled in infrastructure | Connected through ports and adapters |
| Testing | Layer-specific testing | Core testing with replaceable adapters |
| Main objective | Organize responsibilities | Isolate business logic from external technology |

These architectures are not mutually exclusive. A layered application can use hexagonal principles to strengthen its boundaries.

# 🗁 Layered Architecture vs Clean Architecture

Clean Architecture organizes software around an application core and requires source-code dependencies to point inward.

Its commonly described areas include:

* Entities.
* Use cases.
* Interface adapters.
* Frameworks and drivers.

Layered Architecture can be simpler and more conventional, while Clean Architecture places stronger emphasis on dependency direction and framework independence.

A system may combine both approaches.

# 🗁 Deployment Considerations

Logical layers do not require separate deployment units.

A layered application can be deployed as:

* A single monolithic process.
* Multiple application instances behind a load balancer.
* Separate frontend and backend deployments.
* Independently deployed services when justified.

Example deployment:

```mermaid
flowchart TB
    Client["Browser or Mobile Client"]
    LB["Load Balancer"]

    subgraph AppInstances["Application Deployment"]
        API1["Application Instance 1"]
        API2["Application Instance 2"]
    end

    DB[("PostgreSQL")]
    Cache[("Redis")]
    Storage["Object Storage"]

    Client --> LB
    LB --> API1
    LB --> API2

    API1 --> DB
    API2 --> DB

    API1 --> Cache
    API2 --> Cache

    API1 --> Storage
    API2 --> Storage
```

Both application instances can contain the same logical layers.

Scaling deployment instances does not require splitting every logical layer into a separate service.

# 🗁 Practical E-Commerce Example

Consider an e-commerce application where customers can browse products and place orders.

A layered implementation separates the responsibilities as follows:

| Layer | Example responsibility |
|---|---|
| Presentation | Accept `POST /orders` |
| Application | Execute `CreateOrderUseCase` |
| Domain | Validate order quantity and business rules |
| Infrastructure | Persist the order in PostgreSQL |

The complete request flow is:

1. A customer submits an order request.
2. The controller validates and maps the request.
3. The application use case retrieves the required product.
4. The domain model verifies business invariants.
5. The repository persists the order.
6. The application returns the operation result.
7. The controller generates the HTTP response.

This separation allows the same order operation to be initiated through an HTTP endpoint, an administrative interface, or a background process without duplicating core business logic.

# 🗁 Implementation Checklist

Use this checklist when implementing or reviewing a layered application.

* [ ] Each layer has a clearly defined responsibility.
* [ ] Presentation handles external communication.
* [ ] Application coordinates use cases.
* [ ] Domain contains core business rules.
* [ ] Infrastructure implements technical operations.
* [ ] Dependencies follow the intended direction.
* [ ] Repository abstractions are owned by appropriate inner layers.
* [ ] Controllers do not contain core business logic.
* [ ] Domain objects do not depend on database frameworks.
* [ ] DTOs separate external contracts from internal models.
* [ ] Dependency injection is used at the composition boundary.
* [ ] Transaction boundaries are explicit.
* [ ] Each layer has appropriate tests.
* [ ] Cross-cutting concerns have clear ownership.
* [ ] No unnecessary circular dependencies exist.
* [ ] Architectural exceptions are documented.

# 🗁 Summary

Layered Architecture organizes software into logical layers with clearly defined responsibilities.

Its common layers are:

* Presentation Layer.
* Application Layer.
* Domain Layer.
* Infrastructure Layer.

The presentation layer handles external communication, the application layer coordinates use cases, the domain layer contains business rules, and the infrastructure layer implements technical details.

A well-designed layered application uses clear interfaces, controlled dependencies, appropriate transaction boundaries, and meaningful separation of concerns.

Layered Architecture is a practical foundation for maintainable applications and can be combined with Clean Architecture, Hexagonal Architecture, and Domain-Driven Design principles.

# 🗁 Knowledge Check

1. What is Layered Architecture?
2. What is the difference between a layer and a tier?
3. What responsibilities belong to the Presentation Layer?
4. How does the Application Layer differ from the Domain Layer?
5. Why should the Domain Layer avoid depending on infrastructure implementations?
6. What is the difference between strict and relaxed layering?
7. Why are repository interfaces useful?
8. What is the purpose of Dependency Injection?
9. How should transaction boundaries be managed?
10. Can a layered application be deployed as a single process?
11. How does Layered Architecture differ from Hexagonal Architecture?
12. What problems can arise from pass-through layers?

# 🗁 Practical Exercises

**Exercise: Build a Layered User Management Application**

Create a TypeScript application with:

* User registration.
* User authentication.
* User profile retrieval.
* User profile updates.
* User deletion.

Organize the project into presentation, application, domain, and infrastructure layers.

**Exercise: Implement Repository Abstraction**

Create a `UserRepository` interface and implement:

* `PostgresUserRepository`.
* `InMemoryUserRepository`.

Use the same application service with both implementations.

**Exercise: Test Business Rules**

Create a domain entity that enforces:

* Valid email addresses.
* Required user names.
* Password length requirements.
* Valid account status transitions.

Write unit tests without connecting to a database.

**Exercise: Review Architectural Boundaries**

Review an existing application and identify:

* Business logic inside controllers.
* Direct database access from presentation.
* Infrastructure dependencies inside domain objects.
* Circular dependencies.
* Unnecessary pass-through classes.

Propose improvements without introducing unnecessary abstractions.
