# Hexagonal Architecture

Hexagonal Architecture is a software architectural pattern that separates an application's core business logic from external systems through clearly defined interfaces.

It was introduced by Alistair Cockburn and is also known as **Ports and Adapters Architecture**.

The central idea is that an application should not depend directly on the technologies used to communicate with the outside world.

Instead, the application defines interfaces called ports, and external components implement those interfaces through adapters.

For example, a backend application might communicate with:

* HTTP clients.
* PostgreSQL.
* MongoDB.
* Redis.
* Payment gateways.
* Email providers.
* Message brokers.
* Background job systems.
* External APIs.

Hexagonal Architecture isolates the application's core from these technologies.

# 🗁 Understanding the Hexagonal Model

The architecture is commonly illustrated as a hexagon with the application core in the center.

Each side represents a possible interaction boundary.

```text
                  HTTP Client
                      |
                      v
               +-------------+
               | HTTP Adapter|
               +-------------+
                      |
                      v
       +--------------------------------+
       |                                |
       |       Application Core         |
       |                                |
       |   Business Rules               |
       |   Use Cases                    |
       |   Domain Models                |
       |                                |
       +--------------------------------+
          ^          ^          ^
          |          |          |
       Database   Payment     Message
       Adapter    Adapter     Adapter
          |          |          |
          v          v          v
      PostgreSQL   Stripe     RabbitMQ
```

The hexagon is conceptual. It does not mean an application must have exactly six interfaces or six adapters.

The important elements are:

* Application core.
* Ports.
* Adapters.
* Explicit dependency boundaries.

# 🗁 Application Core

The application core contains the application's essential behavior.

It should remain independent of external technologies.

Depending on the system, it may contain:

* Domain entities.
* Value objects.
* Business rules.
* Application services.
* Use cases.
* Domain services.
* Domain events.

Consider an order-processing application.

Its core might support:

* Creating orders.
* Calculating totals.
* Applying discounts.
* Confirming payments.
* Cancelling orders.
* Tracking order status.

The core should not need to know whether an order arrives through Express, a message queue, or a command-line interface.

Likewise, it should not need to know whether orders are stored in PostgreSQL or MongoDB.

# 🗁 Ports

A port is an interface that defines how the application communicates with something outside its core.

Ports describe capabilities rather than specific technologies.

There are two common categories.

**Inbound Ports (Driving Ports)**

Inbound ports define operations that external actors can request from the application.

Examples:

* CreateOrder.
* RegisterUser.
* CancelOrder.
* ProcessPayment.
* GenerateInvoice.

An inbound port exposes application functionality.

**Outbound Ports (Driven Ports)**

Outbound ports define capabilities the application needs from external systems.

Examples:

* OrderRepository.
* PaymentGateway.
* EmailService.
* MessagePublisher.
* FileStorage.

An outbound port allows the application to request external functionality without depending on a concrete implementation.

# 🗁 Inbound Ports

Consider an application that allows clients to create orders.

An inbound port can define the operation:

```typescript
// create-order.port.ts

export interface CreateOrderPort {
  execute(input: {
    customerId: string;
    total: number;
  }): Promise<{
    orderId: string;
    status: string;
  }>;
}
```

An application service implements the port:

```typescript
// create-order.service.ts

export class CreateOrderService
  implements CreateOrderPort {

  constructor(
    private readonly orderRepository: OrderRepository,
    private readonly idGenerator: IdGenerator
  ) {}

  async execute(input: {
    customerId: string;
    total: number;
  }) {
    if (input.total <= 0) {
      throw new Error("Order total must be positive");
    }

    const order = {
      id: this.idGenerator.generate(),
      customerId: input.customerId,
      total: input.total,
      status: "pending",
    };

    await this.orderRepository.save(order);

    return {
      orderId: order.id,
      status: order.status,
    };
  }
}
```

The application service implements the operation exposed through the inbound port.

An HTTP adapter or message consumer can invoke it without needing to know its internal implementation.

# 🗁 Outbound Ports

Suppose the application needs to persist orders.

It defines an outbound port:

```typescript
// order-repository.port.ts

export interface OrderRepository {
  save(order: Order): Promise<void>;

  findById(id: string): Promise<Order | null>;
}
```

The application core depends on this contract.

It does not depend directly on PostgreSQL or an ORM.

A PostgreSQL adapter implements the port:

```typescript
// postgres-order.adapter.ts

export class PostgresOrderAdapter
  implements OrderRepository {

  constructor(
    private readonly database: DatabaseClient
  ) {}

  async save(order: Order): Promise<void> {
    await this.database.query(
      `
        INSERT INTO orders (
          id,
          customer_id,
          total,
          status
        )
        VALUES ($1, $2, $3, $4)
      `,
      [
        order.id,
        order.customerId,
        order.total,
        order.status,
      ]
    );
  }

  async findById(id: string): Promise<Order | null> {
    const result = await this.database.query(
      "SELECT * FROM orders WHERE id = $1",
      [id]
    );

    const record = result.rows[0];

    if (!record) {
      return null;
    }

    return new Order(
      record.id,
      record.customer_id,
      record.total,
      record.status
    );
  }
}
```

The PostgreSQL adapter translates between the database representation and the application's model.

Another adapter could implement the same port using MongoDB.

# 🗁 Adapters

An adapter connects an external technology or actor to an application port.

Adapters translate between external protocols and internal application contracts.

They commonly perform:

* Request and response conversion.
* Database mapping.
* Protocol translation.
* Authentication integration.
* Serialization and deserialization.
* External service communication.

Adapters are generally classified into two categories.

**Primary Adapters (Driving Adapters)**

Primary adapters initiate operations in the application.

Examples:

* REST controllers.
* GraphQL resolvers.
* CLI commands.
* Message consumers.
* Scheduled job handlers.
* WebSocket handlers.

**Secondary Adapters (Driven Adapters)**

Secondary adapters provide capabilities required by the application.

Examples:

* PostgreSQL repositories.
* MongoDB repositories.
* Redis cache implementations.
* SMTP email services.
* Stripe payment integrations.
* RabbitMQ publishers.
* Cloud storage clients.

# 🗁 Primary Adapter Example: Express Controller

An Express controller acts as a primary adapter.

It receives an HTTP request and invokes an inbound port.

```typescript
// create-order.controller.ts

export class CreateOrderController {
  constructor(
    private readonly createOrder: CreateOrderPort
  ) {}

  async handle(req: any, res: any) {
    const result = await this.createOrder.execute({
      customerId: req.body.customerId,
      total: Number(req.body.total),
    });

    return res.status(201).json({
      data: result,
    });
  }
}
```

The controller knows about Express-style request and response objects.

The application service does not.

This means the same application operation can be triggered by other adapters.

# 🗁 Primary Adapter Example: Message Consumer

A message consumer can invoke the same inbound port.

```typescript
// order-message.consumer.ts

export class OrderMessageConsumer {
  constructor(
    private readonly createOrder: CreateOrderPort
  ) {}

  async handle(message: {
    customerId: string;
    total: number;
  }) {
    return this.createOrder.execute({
      customerId: message.customerId,
      total: message.total,
    });
  }
}
```

The application core does not need to know whether the operation originated from an HTTP request or a message broker.

This is one of the main benefits of ports and adapters.

# 🗁 Secondary Adapter Example: Payment Gateway

An application may define a payment port:

```typescript
// payment-gateway.port.ts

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

A Stripe adapter implements it:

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

A different payment provider can implement the same interface.

The application can change payment providers without rewriting the use case, provided the new provider satisfies the same required contract and behavior.

# 🗁 Dependency Direction

The application core owns or defines the contracts it needs.

External adapters implement those contracts.

```text
               Primary Adapter
                Express API
                    |
                    v
             Inbound Port
                    |
                    v
          +-------------------+
          |                   |
          |  Application Core |
          |                   |
          |    Use Cases      |
          |    Domain Rules   |
          |                   |
          +-------------------+
                    |
                    v
             Outbound Port
                    ^
                    |
              Secondary Adapter
              PostgreSQL
```

The source-code dependency points toward the application core.

The runtime interaction may travel in both directions:

* An HTTP adapter calls an application use case.
* An application use case calls a repository adapter through an outbound port.

These are different concepts.

**Dependency direction describes compile-time relationships, while runtime interaction describes the execution flow.**

Keeping these concepts separate helps avoid confusion when designing ports and adapters.

# 🗁 Complete Backend Request Flow

Consider an API request that creates an order and charges a payment.

```text
Client
  |
  v
Express Route
  |
  v
HTTP Controller
  |
  v
CreateOrder Inbound Port
  |
  v
CreateOrder Application Service
  |
  +----------------------+
  |                      |
  v                      v
Order Repository      Payment Gateway
Outbound Port         Outbound Port
  |                      |
  v                      v
PostgreSQL Adapter    Stripe Adapter
  |                      |
  v                      v
PostgreSQL            Stripe API
```

The application core coordinates the workflow.

The adapters handle communication with external technologies.

A production payment workflow also needs to consider transaction boundaries, payment-provider failures, idempotency, and compensation when operations cannot be completed atomically.

# 🗁 Practical Project Structure

A Node.js and TypeScript backend using Hexagonal Architecture might look like this:

```text
backend/
  src/
    core/
      domain/
        entities/
          order.entity.ts

        value-objects/
          money.value-object.ts

        errors/
          domain.error.ts

      application/
        ports/
          inbound/
            create-order.port.ts
            cancel-order.port.ts

          outbound/
            order-repository.port.ts
            payment-gateway.port.ts
            email-service.port.ts

        services/
          create-order.service.ts
          cancel-order.service.ts

    adapters/
      inbound/
        http/
          controllers/
            create-order.controller.ts

          routes/
            order.routes.ts

        messaging/
          order-message.consumer.ts

      outbound/
        persistence/
          postgres-order.adapter.ts

        payments/
          stripe-payment.adapter.ts

        email/
          smtp-email.adapter.ts

    infrastructure/
      database/
        postgres-client.ts

      messaging/
        rabbitmq-client.ts

      config/
        environment.ts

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

The exact folder names are flexible.

The important distinction is between the application core, its ports, and the adapters that connect it to external systems.

# 🗁 Dependency Injection and Composition Root

The composition root connects the application core with concrete adapter implementations.

It is usually located near the application's entry point.

Example:

```typescript
// main/container.ts

const orderRepository =
  new PostgresOrderAdapter(database);

const paymentGateway =
  new StripePaymentAdapter(stripeClient);

const createOrder =
  new CreateOrderService(
    orderRepository,
    idGenerator,
    paymentGateway
  );

export const createOrderController =
  new CreateOrderController(createOrder);
```

The HTTP application uses the configured controller:

```typescript
// main/app.ts

app.post(
  "/orders",
  async (req, res, next) => {
    try {
      await createOrderController.handle(req, res);
    } catch (error) {
      next(error);
    }
  }
);
```

The application core does not instantiate Express, PostgreSQL, or Stripe clients.

Those dependencies are assembled outside the core.

# 🗁 Testing Hexagonal Architecture

Ports and adapters make it possible to test the application core without requiring external infrastructure.

**Domain Unit Testing**

Test business rules independently.

```typescript
test("order cannot have a negative total", () => {
  expect(() => {
    new Order(
      "order-1",
      "customer-1",
      -100,
      "pending"
    );
  }).toThrow();
});
```

**Application Service Testing**

Provide fake outbound adapters.

```typescript
const savedOrders: Order[] = [];

const fakeRepository: OrderRepository = {
  async save(order) {
    savedOrders.push(order);
  },

  async findById() {
    return null;
  },
};

const fakePaymentGateway: PaymentGateway = {
  async charge() {
    return {
      transactionId: "transaction-1",
    };
  },
};
```

These test doubles allow the application workflow to run without a real database or payment provider.

**Adapter Integration Testing**

Test each adapter against the technology it integrates with.

Examples:

* PostgreSQL adapter against a test database.
* Redis adapter against a test Redis instance.
* Payment adapter against a provider's test environment.
* Message adapter against a test broker.

**End-to-End Testing**

Test complete workflows through real application entry points, such as HTTP routes or message consumers.

# 🗁 Contract Testing

Contract testing verifies that an adapter satisfies the behavior expected by its port.

For example, every `OrderRepository` implementation should support the same essential behavior:

* Saving an order.
* Retrieving an existing order.
* Returning `null` when an order does not exist.
* Preserving relevant order properties.

A shared contract test suite can be executed against different repository implementations.

This is especially useful when an application supports multiple adapters or when infrastructure implementations change.

# 🗁 Advantages

* Business logic remains independent of external technologies.
* Supports multiple application entry points.
* Makes infrastructure replacement easier.
* Encourages explicit interfaces and contracts.
* Improves unit testing.
* Supports independent adapter testing.
* Reduces framework coupling.
* Makes external integrations easier to isolate.
* Encourages separation between application behavior and technical implementation.
* Supports long-term application evolution.

# 🗁 Disadvantages

* Introduces additional interfaces and abstractions.
* Requires more initial architectural planning.
* Can create excessive mapping code.
* Dependency wiring may become complicated in large applications.
* Small CRUD applications may not benefit enough to justify the structure.
* Developers must understand the distinction between ports and adapters.
* Poorly designed ports can expose infrastructure-specific concepts to the application core.

The goal is to isolate meaningful boundaries, not to create an adapter for every function.

# 🗁 Hexagonal Architecture vs Clean Architecture

Both architectures protect application logic from external dependencies.

However, they emphasize different ways of explaining architectural boundaries.

| Aspect | Hexagonal Architecture | Clean Architecture |
| --- | --- | --- |
| Main concept | Ports and adapters | Concentric architectural layers |
| Main focus | Isolating application interactions | Protecting business rules through dependency direction |
| Core | Application core | Enterprise and application business rules |
| External communication | Explicit ports | Interfaces and boundary abstractions |
| Adapters | Primary and secondary adapters | Interface adapters |
| Frameworks | External to the core | Outermost layer |
| Main benefit | Multiple replaceable entry and exit mechanisms | Strong separation of business policies |

These architectures are compatible and can be combined.

For example, a Clean Architecture application can use Hexagonal Architecture's ports and adapters to organize external integrations.

# 🗁 Hexagonal Architecture vs Layered Architecture

| Aspect | Layered Architecture | Hexagonal Architecture |
| --- | --- | --- |
| Organization | Logical layers | Core with ports and adapters |
| Main focus | Separation of responsibilities | Isolation of external interactions |
| Dependencies | Often follow layer boundaries | Point toward the application core |
| External integrations | Commonly placed in infrastructure | Connected through explicit adapters |
| Multiple entry points | Possible | A central design consideration |
| Testing | Layer-based testing | Core and adapter testing |

A layered architecture can adopt ports and adapters to improve dependency isolation.

# 🗁 Common Mistakes

| Mistake | Consequence | Better Approach |
| --- | --- | --- |
| Making the core import database clients | Tight infrastructure coupling | Define outbound ports |
| Putting business rules in HTTP controllers | Business logic becomes entry-point dependent | Move rules into the core |
| Treating every class as a port | Excessive abstraction | Define ports around meaningful boundaries |
| Making ports database-specific | Application depends on persistence details | Define domain-oriented contracts |
| Confusing ports with adapters | Unclear architectural responsibilities | Ports define contracts; adapters implement or invoke them |
| Allowing adapters to contain business decisions | Business rules become scattered | Keep policies in the application core |
| Duplicating use cases for different entry points | Unnecessary code duplication | Reuse the same inbound port |
| Testing only through HTTP | Slow and incomplete feedback | Test core logic and adapters independently |
| Creating overly broad interfaces | Difficult implementations and testing | Keep contracts focused |
| Ignoring failure handling | Fragile external integrations | Handle timeouts, retries, idempotency, and partial failures |

# 🗁 Best Practices

* Keep the application core independent of frameworks and infrastructure.
* Define inbound ports for application operations when useful.
* Define outbound ports for required external capabilities.
* Use primary adapters to initiate application operations.
* Use secondary adapters to implement external capabilities.
* Keep ports focused and technology-independent.
* Use dependency injection for adapter selection.
* Assemble dependencies in a composition root.
* Test the core independently of infrastructure.
* Test adapters against their actual external systems.
* Use contract tests for interchangeable implementations.
* Keep business rules out of controllers and infrastructure adapters.
* Introduce architectural complexity according to actual requirements.

# 🗁 Practical Exercises

* Create a backend application using Hexagonal Architecture.
* Implement an order entity with business invariants.
* Define an inbound `CreateOrder` port.
* Implement a `CreateOrderService`.
* Define an outbound `OrderRepository` port.
* Implement the repository using PostgreSQL.
* Create an in-memory repository adapter.
* Define a `PaymentGateway` port.
* Implement Stripe and a fake payment adapter.
* Create an Express controller as a primary adapter.
* Create a message consumer as another primary adapter.
* Invoke the same use case from both entry points.
* Configure dependencies through a composition root.
* Write unit tests for the application core.
* Write integration tests for repository adapters.
* Write contract tests for multiple repository implementations.
* Replace the payment adapter without changing the application use case.
* Draw the architecture and dependency graph of your project.

# 🗁 Key Takeaways

* Hexagonal Architecture is also known as Ports and Adapters Architecture.
* It isolates the application core from external systems.
* Ports define contracts for communication with the core.
* Inbound ports expose application operations.
* Outbound ports define external capabilities required by the application.
* Primary adapters initiate application operations.
* Secondary adapters implement external capabilities.
* The application core should not depend on specific frameworks or infrastructure.
* Dependency injection connects ports to concrete adapters.
* Multiple entry points can reuse the same application functionality.
* The architecture improves testability, flexibility, and infrastructure independence.
* The objective is to protect the application core without introducing unnecessary abstractions.

# 🗁 Further Reading

* Alistair Cockburn — Hexagonal Architecture: <https://alistair.cockburn.us/hexagonal-architecture/>
* Robert C. Martin — Clean Architecture: <https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html>
* Martin Fowler — Dependency Injection: <https://martinfowler.com/articles/injection.html>
* Martin Fowler — Patterns of Enterprise Application Architecture: <https://martinfowler.com/eaaCatalog/>
* Robert C. Martin — Clean Architecture (Book).
* Alistair Cockburn — Hexagonal Architecture and Ports and Adapters.
