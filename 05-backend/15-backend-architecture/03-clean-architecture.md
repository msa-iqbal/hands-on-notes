# Clean Architecture

Clean Architecture is a software architectural approach that organizes an application around its business rules while keeping those rules independent of external technologies and frameworks.

It was popularized by Robert C. Martin (Uncle Bob).

The central idea is simple:

**Business logic should not depend on databases, web frameworks, user interfaces, or external services.**

Instead, external components should depend on abstractions defined by the inner parts of the application.

Clean Architecture builds on ideas from:

* Layered Architecture.
* Hexagonal Architecture.
* Onion Architecture.
* Dependency Inversion Principle.
* Separation of Concerns.
* Domain-Driven Design.

It is particularly useful for backend systems with complex business rules, multiple integrations, and long-term maintenance requirements.

# 🗁 Core Philosophy

Traditional applications often become tightly coupled to their frameworks and infrastructure.

For example:

```javascript
// Tightly coupled application logic

export async function createOrder(req, res) {
  const order = await database.orders.create({
    userId: req.body.userId,
    total: req.body.total,
  });

  await emailProvider.send({
    to: req.body.email,
    subject: "Order created",
  });

  res.json(order);
}
```

This function combines:

* HTTP request handling.
* Database operations.
* Application workflow.
* External email integration.
* HTTP response generation.

The business operation is difficult to test independently because it directly depends on infrastructure.

Clean Architecture separates these responsibilities.

```text
HTTP Request
     |
     v
Controller
     |
     v
Use Case
     |
     v
Business Rules
     |
     v
Repository Interface
     ^
     |
Database Implementation
```

The use case defines the required behavior, while external components provide the technical implementations.

# 🗁 The Dependency Rule

The most important rule in Clean Architecture is the Dependency Rule.

**Source code dependencies must point inward, toward higher-level policies.**

Inner layers must not know about outer layers.

For example:

```text
+----------------------------------------+
|           Frameworks & Drivers         |
|                                        |
|   Express, PostgreSQL, Redis, SMTP     |
|                                        |
|   +--------------------------------+   |
|   |       Interface Adapters       |   |
|   |                                |   |
|   | Controllers, Presenters,       |   |
|   | Repository Implementations     |   |
|   |                                |   |
|   |   +------------------------+   |   |
|   |   |   Application Business |   |   |
|   |   |                        |   |   |
|   |   |      Use Cases         |   |   |
|   |   |                        |   |   |
|   |   |   +----------------+   |   |   |
|   |   |   | Enterprise     |   |   |   |
|   |   |   | Business Rules |   |   |   |
|   |   |   |                |   |   |   |
|   |   |   | Entities       |   |   |   |
|   |   |   +----------------+   |   |   |
|   |   +------------------------+   |   |
|   +--------------------------------+   |
+----------------------------------------+
```

The diagram represents conceptual boundaries, not necessarily separate packages or processes.

Dependencies point inward:

* Frameworks depend on interface adapters.
* Interface adapters depend on application use cases.
* Use cases depend on enterprise business rules.
* Enterprise business rules remain independent of external infrastructure.

An inner layer should not import an outer-layer implementation.

For example, a domain entity should not import Express, Prisma, Sequelize, or a database client.

# 🗁 The Four Main Layers

Clean Architecture commonly describes four conceptual layers.

# 🗁 Enterprise Business Rules

The innermost layer contains enterprise-wide business rules.

It commonly includes:

* Entities.
* Value objects.
* Domain policies.
* Business invariants.
* Domain services.

An entity represents an important business concept with identity and behavior.

Example:

```typescript
// order.entity.ts

export class Order {
  constructor(
    public readonly id: string,
    private currentStatus: "pending" | "paid" | "cancelled",
    public readonly total: number
  ) {
    if (total <= 0) {
      throw new Error("Order total must be positive");
    }
  }

  get status() {
    return this.currentStatus;
  }

  markAsPaid() {
    if (this.currentStatus !== "pending") {
      throw new Error(
        "Only pending orders can be paid"
      );
    }

    this.currentStatus = "paid";
  }

  cancel() {
    if (this.currentStatus === "paid") {
      throw new Error(
        "Paid orders cannot be cancelled directly"
      );
    }

    this.currentStatus = "cancelled";
  }
}
```

The entity enforces business rules without depending on any database or web framework.

# 🗁 Application Business Rules

The application business rules layer contains use cases.

A use case describes a specific operation the application supports.

Examples:

* RegisterUser.
* CreateOrder.
* CancelOrder.
* ProcessPayment.
* TransferFunds.
* GenerateInvoice.

A use case coordinates entities and external dependencies to complete an application operation.

Example:

```typescript
// create-order.use-case.ts

export interface OrderRepository {
  save(order: Order): Promise<void>;
}

export interface OrderIdGenerator {
  generate(): string;
}

export interface CreateOrderInput {
  total: number;
}

export interface CreateOrderOutput {
  id: string;
  status: string;
  total: number;
}

export class CreateOrderUseCase {
  constructor(
    private readonly orderRepository: OrderRepository,
    private readonly idGenerator: OrderIdGenerator
  ) {}

  async execute(
    input: CreateOrderInput
  ): Promise<CreateOrderOutput> {
    const order = new Order(
      this.idGenerator.generate(),
      "pending",
      input.total
    );

    await this.orderRepository.save(order);

    return {
      id: order.id,
      status: order.status,
      total: order.total,
    };
  }
}
```

Notice that `OrderRepository` is an interface defined near the application logic.

The use case does not know whether the order is stored in PostgreSQL, MongoDB, or another system.

# 🗁 Interface Adapters

Interface Adapters convert data between external systems and internal application structures.

They commonly include:

* Controllers.
* Presenters.
* Request and response DTOs.
* Repository implementations.
* Database mappers.
* Gateway implementations.

For example, an HTTP controller converts an incoming request into a use case input.

```typescript
// create-order.controller.ts

export class CreateOrderController {
  constructor(
    private readonly createOrder: CreateOrderUseCase
  ) {}

  async handle(req: any, res: any) {
    const result = await this.createOrder.execute({
      total: Number(req.body.total),
    });

    return res.status(201).json({
      data: result,
    });
  }
}
```

The controller knows about HTTP, but the use case does not.

A repository adapter implements the application's repository contract.

```typescript
// postgres-order.repository.ts

export class PostgresOrderRepository
  implements OrderRepository {

  constructor(
    private readonly database: DatabaseClient
  ) {}

  async save(order: Order): Promise<void> {
    await this.database.query(
      `
        INSERT INTO orders (id, status, total)
        VALUES ($1, $2, $3)
      `,
      [
        order.id,
        order.status,
        order.total,
      ]
    );
  }
}
```

The adapter translates between the domain model and the database representation.

# 🗁 Frameworks and Drivers

The outermost layer contains external technologies and tools.

Examples include:

* Express.
* Fastify.
* NestJS.
* PostgreSQL.
* MongoDB.
* Redis.
* RabbitMQ.
* Kafka.
* SMTP providers.
* Cloud storage services.
* External payment gateways.

These technologies are implementation details.

The application should be able to replace an external technology without rewriting its core business rules.

# 🗁 Ports and Adapters

Clean Architecture frequently uses the concept of ports and adapters, closely associated with Hexagonal Architecture.

A **port** defines a contract through which the application communicates with an external capability.

An **adapter** implements that contract for a specific technology.

Example:

```text
            Application
                 |
                 v
       PaymentGateway Port
                 |
          +------+------+
          |             |
          v             v
      Stripe         PayPal
      Adapter        Adapter
```

The application depends on the `PaymentGateway` contract rather than directly depending on a payment provider.

Example:

```typescript
// payment-gateway.ts

export interface PaymentGateway {
  charge(input: {
    amount: number;
    currency: string;
    paymentToken: string;
  }): Promise<{
    transactionId: string;
  }>;
}
```

A Stripe adapter can implement the contract:

```typescript
// stripe-payment.adapter.ts

export class StripePaymentAdapter
  implements PaymentGateway {

  constructor(
    private readonly stripe: StripeClient
  ) {}

  async charge(input: {
    amount: number;
    currency: string;
    paymentToken: string;
  }) {
    const payment = await this.stripe.payments.create({
      amount: input.amount,
      currency: input.currency,
      payment_method: input.paymentToken,
    });

    return {
      transactionId: payment.id,
    };
  }
}
```

The use case can use any implementation that satisfies the port.

# 🗁 Data Transfer Objects (DTOs)

DTOs define the data exchanged between architectural boundaries.

They prevent internal entities from becoming directly coupled to external request and response formats.

For example, an incoming request may contain:

```json
{
  "total": 150,
  "couponCode": "SAVE10"
}
```

The application use case might receive:

```typescript
export interface CreateOrderInput {
  total: number;
  couponCode?: string;
}
```

The API response might expose:

```typescript
export interface CreateOrderResponse {
  id: string;
  status: string;
  total: number;
}
```

DTOs help:

* Control which fields cross boundaries.
* Avoid exposing internal properties.
* Validate external data.
* Decouple API contracts from domain models.
* Support different representations for different clients.

DTOs should be introduced where they provide a meaningful boundary. Creating a separate DTO for every internal function can produce unnecessary boilerplate.

# 🗁 Data Mapping

Different layers may represent the same business information differently.

For example:

**Database representation**

```typescript
interface OrderRecord {
  id: string;
  status: string;
  total_amount: number;
  created_at: Date;
}
```

**Domain representation**

```typescript
class Order {
  constructor(
    public readonly id: string,
    private currentStatus: OrderStatus,
    public readonly total: Money
  ) {}
}
```

**API representation**

```typescript
interface OrderResponse {
  id: string;
  status: string;
  total: number;
}
```

A mapper converts between these representations.

```typescript
export function toOrderResponse(
  order: Order
): OrderResponse {
  return {
    id: order.id,
    status: order.status,
    total: order.total.amount,
  };
}
```

Mapping is especially valuable when domain models, persistence schemas, and API contracts have different requirements.

# 🗁 Complete Request Flow

Consider a client creating an order.

```text
Client
  |
  v
Express Route
  |
  v
Controller
  |
  | Converts HTTP request to input DTO
  v
CreateOrderUseCase
  |
  | Applies application rules
  v
Order Entity
  |
  | Enforces business invariants
  v
OrderRepository Port
  |
  | Implemented by infrastructure adapter
  v
PostgreSQL Repository
  |
  v
PostgreSQL Database
```

After persistence:

```text
Database Result
      |
      v
Repository Adapter
      |
      v
Use Case Output
      |
      v
Presenter / Controller
      |
      v
HTTP Response
```

Each boundary has a clear responsibility.

# 🗁 Practical Project Structure

A Node.js and TypeScript backend using Clean Architecture might look like this:

```text
backend/
  src/
    domain/
      entities/
        order.entity.ts
        user.entity.ts

      value-objects/
        money.value-object.ts
        email.value-object.ts

      errors/
        domain.error.ts

    application/
      use-cases/
        create-order/
          create-order.use-case.ts
          create-order.dto.ts

        cancel-order/
          cancel-order.use-case.ts

      ports/
        order.repository.ts
        payment.gateway.ts
        email.service.ts

    infrastructure/
      database/
        postgres/
          database.client.ts
          postgres-order.repository.ts

      payment/
        stripe-payment.adapter.ts

      email/
        smtp-email.adapter.ts

    presentation/
      http/
        controllers/
          create-order.controller.ts

        routes/
          order.routes.ts

        middleware/
          error-handler.ts

        presenters/
          order.presenter.ts

    main/
      container.ts
      app.ts
      server.ts

  tests/
    unit/
    integration/
    e2e/

  package.json
```

The `main` or composition-root directory is responsible for connecting concrete implementations to application contracts.

# 🗁 Composition Root

A composition root is the place where application dependencies are assembled.

It connects:

* Use cases.
* Repository implementations.
* External service adapters.
* Controllers.
* Framework configuration.

Example:

```typescript
// main/container.ts

const orderRepository =
  new PostgresOrderRepository(database);

const idGenerator =
  new UuidGenerator();

const createOrder =
  new CreateOrderUseCase(
    orderRepository,
    idGenerator
  );

export const createOrderController =
  new CreateOrderController(createOrder);
```

This keeps infrastructure construction outside the business logic.

The application core receives dependencies through constructors or other explicit injection mechanisms.

# 🗁 Testing Clean Architecture

One of the strongest benefits of Clean Architecture is independent testing.

**Domain Unit Tests**

Test business rules without a database or web server.

```typescript
test("order cannot be paid twice", () => {
  const order = new Order(
    "order-1",
    "pending",
    100
  );

  order.markAsPaid();

  expect(() => {
    order.markAsPaid();
  }).toThrow(
    "Only pending orders can be paid"
  );
});
```

**Use Case Tests**

Use fake implementations of application ports.

```typescript
const savedOrders: Order[] = [];

const fakeRepository: OrderRepository = {
  async save(order) {
    savedOrders.push(order);
  },
};

const fakeIdGenerator: OrderIdGenerator = {
  generate() {
    return "order-test-1";
  },
};

const useCase = new CreateOrderUseCase(
  fakeRepository,
  fakeIdGenerator
);

const result = await useCase.execute({
  total: 150,
});

expect(result.id).toBe("order-test-1");
expect(savedOrders).toHaveLength(1);
```

**Adapter Integration Tests**

Test PostgreSQL repositories against a real or isolated test database.

Test payment adapters against provider test environments or controlled substitutes.

**End-to-End Tests**

Test complete HTTP workflows to verify that routing, validation, dependency wiring, business logic, and persistence work together.

# 🗁 Clean Architecture vs Layered Architecture

Both approaches separate responsibilities, but they emphasize different architectural constraints.

| Aspect | Layered Architecture | Clean Architecture |
| --- | --- | --- |
| Main focus | Responsibility-based layers | Independence of business rules |
| Dependency direction | Often follows layer structure | Explicitly points inward |
| Business logic | Usually application/domain layers | Protected in inner layers |
| Infrastructure | May be directly used by services | Implements inward-facing contracts |
| Framework dependency | Depends on implementation quality | Kept outside the application core |
| Complexity | Often simpler | More architectural structure |
| Best suited for | Small and medium applications | Systems requiring strong independence |

A layered application can follow Clean Architecture principles. Clean Architecture provides stricter guidance about dependency direction and boundaries.

# 🗁 Clean Architecture vs Onion Architecture

Both architectures emphasize dependency inversion and keeping the domain independent of infrastructure.

**Onion Architecture**

* Places the domain model at the center.
* Surrounds it with application services and interfaces.
* Keeps infrastructure on the outside.
* Emphasizes domain independence.

**Clean Architecture**

* Uses concentric conceptual layers.
* Explicitly distinguishes enterprise business rules and application business rules.
* Defines interface adapters and frameworks/drivers.
* Emphasizes the Dependency Rule.

They are closely related approaches rather than completely unrelated architectural styles.

# 🗁 Advantages

* Business rules remain independent of frameworks.
* Infrastructure can be replaced more easily.
* Use cases can be tested independently.
* Clear dependency direction.
* Improved maintainability for complex systems.
* Better separation between API contracts and domain models.
* External integrations are easier to isolate.
* Supports multiple delivery mechanisms, such as HTTP APIs and background workers.
* Encourages explicit dependencies and contracts.

# 🗁 Disadvantages

* More files, interfaces, and abstractions.
* Additional mapping between data representations.
* Higher initial development effort.
* Can be excessive for simple CRUD applications.
* Requires architectural discipline.
* Poorly designed abstractions can make code harder to understand.
* Developers may introduce unnecessary interfaces and indirection.
* Strict boundaries can become cumbersome when applied mechanically.

Clean Architecture is not automatically better for every application. Its value depends on the complexity and expected evolution of the system.

# 🗁 Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
| --- | --- | --- |
| Importing framework code into domain entities | Couples business rules to infrastructure | Keep domain code framework-independent |
| Use cases directly querying databases | Violates dependency boundaries | Depend on repository ports |
| Returning database records from domain operations | Couples persistence to application contracts | Map persistence models to domain models |
| Putting all logic in use cases | Domain behavior becomes procedural and scattered | Keep business invariants in domain models |
| Creating interfaces for every class | Adds unnecessary abstraction | Introduce interfaces at meaningful boundaries |
| Treating DTOs as domain entities | Mixes external data with business behavior | Keep DTOs and domain models distinct |
| Putting everything into one service | Creates oversized components | Organize by use case and responsibility |
| Overengineering simple CRUD operations | Slows development without sufficient benefit | Apply architecture proportionally |
| Making the domain depend on infrastructure | Reverses dependency direction | Make adapters implement inner-layer contracts |

# 🗁 Best Practices

* Keep enterprise business rules independent of external frameworks.
* Make dependencies point inward.
* Define ports around capabilities the application needs.
* Implement ports in infrastructure adapters.
* Keep use cases focused on one application operation.
* Use dependency injection for explicit dependency management.
* Keep the composition root outside the application core.
* Separate domain entities from database records.
* Use DTOs for meaningful external boundaries.
* Test domain rules and use cases independently.
* Avoid unnecessary abstractions and excessive mapping.
* Apply architectural boundaries consistently.
* Choose the level of structure according to application complexity.

# 🗁 Practical Exercises

* Create a TypeScript backend using Clean Architecture.
* Implement an order entity with business invariants.
* Create a `CreateOrder` use case.
* Define an `OrderRepository` port.
* Implement the repository using PostgreSQL.
* Create a fake repository for unit testing.
* Implement a payment gateway port.
* Create two payment adapters with the same contract.
* Build an Express controller that invokes the use case.
* Create DTOs for request and response data.
* Implement a mapper between domain objects and API responses.
* Configure dependencies in a composition root.
* Write domain unit tests.
* Write application use case tests.
* Write repository integration tests.
* Add end-to-end tests for order creation.
* Replace the database adapter without modifying the use case.
* Review the dependency graph and identify violations.

# 🗁 Key Takeaways

* Clean Architecture organizes software around business rules.
* The Dependency Rule requires source-code dependencies to point inward.
* Enterprise business rules belong in the innermost layer.
* Application use cases coordinate specific business workflows.
* Interface adapters translate between external formats and internal models.
* Frameworks, databases, and external services belong on the outside.
* Ports define the contracts required by the application.
* Adapters provide concrete implementations of those contracts.
* Dependency injection connects the application core to infrastructure.
* Clean Architecture improves testability and maintainability when applied proportionally.
* The objective is not to maximize the number of layers; it is to protect important business logic from unnecessary external dependencies.

# 🗁 Further Reading

* Robert C. Martin — Clean Architecture.
* Robert C. Martin — The Clean Architecture: <https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html>
* Martin Fowler — Dependency Injection: <https://martinfowler.com/articles/injection.html>
* Martin Fowler — Patterns of Enterprise Application Architecture: <https://martinfowler.com/eaaCatalog/>
* Microsoft — Common Web Application Architectures: <https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures>
* Alistair Cockburn — Hexagonal Architecture: <https://alistair.cockburn.us/hexagonal-architecture/>
