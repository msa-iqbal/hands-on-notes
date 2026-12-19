# Modular Monolith

A Modular Monolith is a software architectural style in which an application is deployed as a single unit but internally organized into independent, well-defined modules.

Each module owns a specific business capability and exposes a controlled interface for interacting with other modules.

Unlike a traditional monolithic application, where business logic can become tightly coupled across the entire codebase, a Modular Monolith emphasizes clear boundaries, separation of responsibilities, and controlled dependencies.

Unlike microservices, modules do not need to run as separate processes or be deployed independently.

The central idea is:

**Build a modular application with strong internal boundaries while keeping deployment and operational complexity relatively simple.**

A Modular Monolith is particularly useful for growing backend applications that need maintainable architecture without immediately introducing distributed systems.

# 🗁 Understanding the Monolithic Architecture

A traditional monolithic application is developed and deployed as one application.

It may contain:

* User management.
* Authentication.
* Product management.
* Order processing.
* Payments.
* Inventory.
* Notifications.
* Reporting.

A simple monolithic structure might look like this:

```text
backend/
  src/
    controllers/
    services/
    models/
    repositories/
    routes/
    middleware/
    utils/
    config/
    app.ts
    server.ts
```

This structure organizes code by technical responsibility.

However, as the application grows, business features can become tightly coupled.

For example:

* The order service directly accesses inventory database models.
* The payment service modifies order records.
* The user service imports notification internals.
* Controllers contain business rules from multiple features.
* Shared utilities become a place for unrelated business logic.

The problem is not that the application is deployed as one unit.

The problem is that its internal boundaries are weak.

# 🗁 Understanding Modular Monolith Architecture

A Modular Monolith organizes the application around business capabilities.

Instead of placing all controllers, services, and repositories in global directories, each module owns its related functionality.

Example:

```text
backend/
  src/
    modules/
      users/
        users.controller.ts
        users.service.ts
        users.repository.ts
        users.model.ts
        users.routes.ts

      products/
        products.controller.ts
        products.service.ts
        products.repository.ts
        products.model.ts
        products.routes.ts

      orders/
        orders.controller.ts
        orders.service.ts
        orders.repository.ts
        orders.model.ts
        orders.routes.ts

      payments/
        payments.controller.ts
        payments.service.ts
        payments.repository.ts
        payments.model.ts
        payments.routes.ts

      notifications/
        notifications.service.ts
        notifications.provider.ts

    shared/
      database/
      errors/
      logging/

    app.ts
    server.ts
```

Each module owns its implementation and exposes only the functionality other modules need.

For example:

```text
+------------------+
|   Users Module   |
+------------------+

+------------------+
| Products Module  |
+------------------+

+------------------+
|   Orders Module  |
+------------------+

+------------------+
| Payments Module  |
+------------------+

+----------------------+
| Notifications Module |
+----------------------+
```

The modules belong to the same application and may share the same process and deployment unit.

# 🗁 Core Characteristics

A well-designed Modular Monolith has several important characteristics.

**Single Deployment Unit**

The application is generally built and deployed as one unit.

**Business-Oriented Modules**

Code is grouped according to business capabilities rather than only technical layers.

**Explicit Module Boundaries**

Modules expose controlled interfaces instead of allowing unrestricted access to internal implementation details.

**Controlled Dependencies**

A module should depend only on the public capabilities of another module.

**Shared Runtime**

Modules commonly run within the same application process.

**Potential Shared Database**

Modules may use one database while maintaining logical ownership of their data and access patterns.

**Independent Internal Development**

Different developers or teams can work on separate modules when contracts and ownership are clear.

# 🗁 Module Boundaries

Module boundaries define which responsibilities belong to each module.

Consider an e-commerce backend.

| Module | Responsibility |
| --- | --- |
| Users | User profiles and account management |
| Authentication | Login, sessions, tokens, credentials |
| Products | Product catalog and product information |
| Inventory | Stock availability and reservations |
| Orders | Order creation and order lifecycle |
| Payments | Payment processing and transaction records |
| Notifications | Email, SMS, and push notifications |
| Shipping | Delivery and shipment management |

Each module should have a clear business responsibility.

For example, the Orders module should manage order workflows, while the Payments module should manage payment operations.

The Orders module should not directly manipulate the Payments module's internal database tables.

# 🗁 Module Public Interfaces

A module should expose a public API that other modules can use.

Its internal implementation should remain private.

Example project structure:

```text
modules/
  orders/
    application/
      create-order.service.ts
      cancel-order.service.ts

    domain/
      order.entity.ts

    infrastructure/
      order.repository.ts

    orders.module.ts
    index.ts
```

The public entry point might export only selected capabilities:

```typescript
// modules/orders/index.ts

export {
  CreateOrderService,
} from "./application/create-order.service";

export {
  CancelOrderService,
} from "./application/cancel-order.service";

export type {
  CreateOrderInput,
} from "./application/create-order.service";
```

Other modules should import from the public entry point:

```typescript
import {
  CreateOrderService,
} from "../orders";
```

They should avoid importing internal files:

```typescript
// Avoid reaching into another module's internals.

import {
  OrderRepository,
} from "../orders/infrastructure/order.repository";
```

The public interface acts as a boundary between modules.

# 🗁 Module Independence

Modules should own their business logic and internal data access.

For example:

```text
Orders Module
  |
  +-- Order Entity
  |
  +-- Order Service
  |
  +-- Order Repository
  |
  +-- Order Database Access
```

The Payments module has its own implementation:

```text
Payments Module
  |
  +-- Payment Entity
  |
  +-- Payment Service
  |
  +-- Payment Repository
  |
  +-- Payment Database Access
```

The Orders module may request payment processing through a public payment capability.

It should not directly access the payment repository.

This reduces coupling and makes future architectural changes easier.

# 🗁 Inter-Module Communication

Modules need to communicate to complete business workflows.

Common approaches include:

* Direct service calls.
* Public module interfaces.
* Application-level events.
* Domain events.
* Internal message buses.

The communication mechanism should match the requirements of the interaction.

# 🗁 Direct Service Communication

Direct service calls are useful when one module needs an immediate response from another.

Example:

```typescript
// payments/payment.service.ts

export class PaymentService {
  async processPayment(input: {
    orderId: string;
    amount: number;
  }) {
    // Process payment.
    return {
      transactionId: "transaction-123",
      status: "paid",
    };
  }
}
```

The Orders module uses the public payment service:

```typescript
// orders/create-order.service.ts

export class CreateOrderService {
  constructor(
    private readonly paymentService: PaymentService,
    private readonly orderRepository: OrderRepository
  ) {}

  async execute(input: CreateOrderInput) {
    const payment =
      await this.paymentService.processPayment({
        orderId: input.orderId,
        amount: input.total,
      });

    const order = {
      ...input,
      paymentStatus: payment.status,
    };

    await this.orderRepository.save(order);

    return order;
  }
}
```

This is straightforward, but direct dependencies can become problematic if many modules depend on one another.

Use explicit public interfaces and avoid circular dependencies.

# 🗁 Event-Based Communication

Events are useful when a module needs to notify other modules that something has happened without directly controlling their implementation.

For example:

```text
Orders Module
      |
      | OrderCreated
      v
Internal Event Bus
      |
      +-------------------+
      |                   |
      v                   v
Inventory Module    Notifications Module
      |                   |
      v                   v
Reserve Stock       Send Confirmation
```

Example event:

```typescript
export interface OrderCreatedEvent {
  orderId: string;
  customerId: string;
  total: number;
}
```

Publishing the event:

```typescript
await eventBus.publish("order.created", {
  orderId: "order-123",
  customerId: "user-123",
  total: 250,
});
```

Subscribing to the event:

```typescript
eventBus.subscribe(
  "order.created",
  async (event: OrderCreatedEvent) => {
    await notificationService.sendOrderConfirmation(
      event.customerId,
      event.orderId
    );
  }
);
```

An in-process event bus is different from a distributed message broker.

An in-process event normally exists only within the running application. It does not automatically provide durable delivery, cross-process communication, or persistence.

# 🗁 Domain Events vs Integration Events

These concepts are related but serve different purposes.

**Domain Events**

Represent meaningful occurrences inside a business domain.

Examples:

* OrderPlaced.
* PaymentAuthorized.
* InventoryReserved.
* UserRegistered.

They communicate changes in business state.

**Integration Events**

Represent events intended to communicate across independent system boundaries.

Examples:

* OrderCreatedIntegrationEvent.
* PaymentCompletedIntegrationEvent.
* ShipmentDispatchedIntegrationEvent.

A Modular Monolith can use domain events internally and publish integration events when communicating with external systems.

Not every internal domain event needs to become an integration event.

# 🗁 Database Ownership

A Modular Monolith may use a single physical database while maintaining logical data ownership.

For example:

```text
PostgreSQL Database
  |
  +-- users schema
  |
  +-- products schema
  |
  +-- orders schema
  |
  +-- payments schema
  |
  +-- inventory schema
```

Alternatively, modules may use separate tables within one schema with clear naming and ownership conventions.

The important rule is:

**A module should control how its own data is accessed and modified.**

For example:

* Orders owns order records.
* Payments owns payment records.
* Inventory owns stock records.
* Users owns user profile records.

Other modules should interact through public interfaces rather than directly modifying another module's tables.

This reduces hidden coupling.

# 🗁 Transactions Across Modules

A shared database makes it possible to use database transactions across multiple modules, but doing so can create tight coupling.

For example, creating an order might require:

* Creating an order record.
* Reserving inventory.
* Recording payment information.

A single database transaction can provide atomicity when all operations use the same transactional resource.

However, direct cross-module database operations can weaken module boundaries.

A better approach is to let each module own its operations and explicitly coordinate the workflow.

For more complex processes, consider:

* Application-level orchestration.
* Domain events.
* Transactional outbox patterns.
* Sagas.
* Compensation operations.

Do not introduce distributed transaction patterns unnecessarily when a simple local transaction is sufficient.

# 🗁 Example E-Commerce Modular Monolith

Consider a backend with these modules:

```text
E-Commerce Application
  |
  +-- Authentication
  |
  +-- Users
  |
  +-- Products
  |
  +-- Inventory
  |
  +-- Orders
  |
  +-- Payments
  |
  +-- Shipping
  |
  +-- Notifications
```

A typical order workflow:

```text
Customer
   |
   v
Orders Module
   |
   +-------> Products Module
   |              |
   |              v
   |        Validate Products
   |
   +-------> Inventory Module
   |              |
   |              v
   |        Reserve Stock
   |
   +-------> Payments Module
   |              |
   |              v
   |        Process Payment
   |
   +-------> Shipping Module
   |              |
   |              v
   |        Create Shipment
   |
   +-------> Notifications Module
                  |
                  v
            Send Confirmation
```

Each module owns its responsibilities.

The order workflow coordinates the required operations through defined contracts.

If payment fails after inventory reservation, the workflow must release the reservation or use an appropriate compensation strategy.

# 🗁 Practical Node.js and TypeScript Structure

A more complete project structure might look like this:

```text
backend/
  src/
    modules/
      authentication/
        application/
        domain/
        infrastructure/
        presentation/
        authentication.module.ts
        index.ts

      users/
        application/
        domain/
        infrastructure/
        presentation/
        users.module.ts
        index.ts

      products/
        application/
        domain/
        infrastructure/
        presentation/
        products.module.ts
        index.ts

      inventory/
        application/
        domain/
        infrastructure/
        presentation/
        inventory.module.ts
        index.ts

      orders/
        application/
        domain/
        infrastructure/
        presentation/
        orders.module.ts
        index.ts

      payments/
        application/
        domain/
        infrastructure/
        presentation/
        payments.module.ts
        index.ts

      notifications/
        application/
        infrastructure/
        notifications.module.ts
        index.ts

    shared/
      database/
      logger/
      errors/
      event-bus/

    config/
      environment.ts

    app.ts
    server.ts

  tests/
    unit/
    integration/
    e2e/

  package.json
```

Each module may have its own internal layers.

The architecture combines modular boundaries with familiar application patterns such as Layered Architecture or Clean Architecture.

# 🗁 Module Registration

The application entry point can register modules.

Example:

```typescript
// app.ts

import { UsersModule } from "./modules/users/users.module";
import { OrdersModule } from "./modules/orders/orders.module";
import { ProductsModule } from "./modules/products/products.module";
import { PaymentsModule } from "./modules/payments/payments.module";

export function createApplication() {
  const usersModule = new UsersModule();
  const productsModule = new ProductsModule();
  const paymentsModule = new PaymentsModule();

  const ordersModule = new OrdersModule({
    products: productsModule.publicApi,
    payments: paymentsModule.publicApi,
  });

  return {
    users: usersModule,
    products: productsModule,
    payments: paymentsModule,
    orders: ordersModule,
  };
}
```

This is a simplified composition example. A real application would also initialize database connections, configuration, logging, and framework adapters.

The important idea is that module dependencies are assembled explicitly.

# 🗁 Modular Monolith with NestJS

NestJS provides modules as a built-in application organization mechanism.

Example:

```typescript
import { Module } from "@nestjs/common";
import { OrdersModule } from "./orders/orders.module";
import { PaymentsModule } from "./payments/payments.module";
import { ProductsModule } from "./products/products.module";

@Module({
  imports: [
    OrdersModule,
    PaymentsModule,
    ProductsModule,
  ],
})
export class AppModule {}
```

A module can expose selected providers:

```typescript
import { Module } from "@nestjs/common";

@Module({
  providers: [
    PaymentService,
    StripePaymentAdapter,
  ],
  exports: [
    PaymentService,
  ],
})
export class PaymentsModule {}
```

Other modules can inject the exported provider.

NestJS modules help organize dependency visibility, but using NestJS modules alone does not automatically guarantee a well-designed Modular Monolith.

Developers must still enforce business boundaries, data ownership, and controlled dependencies.

# 🗁 Enforcing Module Boundaries

Architectural boundaries should be enforced rather than merely documented.

Useful techniques include:

* Public entry-point files.
* Restricted import paths.
* TypeScript project references.
* Package boundaries.
* ESLint import restrictions.
* Dependency graph analysis.
* Architecture tests.
* Code ownership rules.

For example, a module should import another module through its public API:

```typescript
import {
  PaymentService,
} from "../payments";
```

Avoid importing internal implementation files:

```typescript
import {
  StripePaymentAdapter,
} from "../payments/infrastructure/stripe-payment.adapter";
```

Tools such as dependency-cruiser and Nx can help detect forbidden dependency relationships.

# 🗁 Modular Monolith vs Traditional Monolith

| Aspect | Traditional Monolith | Modular Monolith |
| --- | --- | --- |
| Deployment | Single unit | Single unit |
| Internal organization | Often weakly structured | Business-oriented modules |
| Module boundaries | May be unclear | Explicit |
| Dependencies | Can become tightly coupled | Controlled |
| Data ownership | Often shared freely | Logical module ownership |
| Testing | Can become difficult | Supports module-level testing |
| Maintainability | May decline as complexity grows | Better separation of concerns |
| Operational complexity | Relatively low | Relatively low |

Both are monolithic deployment models.

The difference is primarily internal architecture and dependency management.

# 🗁 Modular Monolith vs Microservices

| Aspect | Modular Monolith | Microservices |
| --- | --- | --- |
| Deployment | Single application | Independently deployable services |
| Runtime | Commonly one process | Separate processes or runtimes |
| Communication | In-process calls and events | Network communication and messaging |
| Database | May share one database | Typically separate service-owned data stores |
| Scaling | Usually scales as one deployment unit | Services can scale independently |
| Fault isolation | More limited | Can be stronger with proper isolation |
| Operational complexity | Lower | Higher |
| Distributed systems concerns | Usually limited | Significant |
| Development complexity | Moderate | Higher |
| Best suited for | Growing applications with clear internal boundaries | Systems needing independent service deployment and scaling |

Microservices are not simply a more advanced version of a Modular Monolith.

They introduce distributed systems concerns such as:

* Network latency.
* Partial failures.
* Service discovery.
* Distributed tracing.
* Eventual consistency.
* Message delivery guarantees.
* Independent deployment coordination.
* Distributed authentication and authorization.

A Modular Monolith avoids many of these concerns while preserving a structured internal design.

# 🗁 Advantages

* Clear business-oriented organization.
* Stronger internal boundaries.
* Easier code navigation.
* Lower operational complexity than microservices.
* Simplified local development.
* Easier debugging within one process.
* Easier transaction management when using a shared database.
* Supports independent module testing.
* Encourages separation of business responsibilities.
* Can evolve toward microservices when genuine requirements justify extraction.

# 🗁 Disadvantages

* Modules share a deployment lifecycle.
* One process failure can affect the whole application.
* Modules cannot generally scale independently.
* Poorly enforced boundaries can lead to a distributed monolith-like codebase without actual distribution.
* Shared database access can create hidden coupling.
* Large modules may become difficult to maintain.
* Independent team ownership can become challenging without clear contracts.
* Extracting a module into a separate service still requires architectural and operational work.

# 🗁 When to Choose a Modular Monolith

A Modular Monolith is a strong choice when:

* Building a new business application.
* Developing an e-commerce backend.
* Building a SaaS platform.
* Creating an internal enterprise system.
* Developing a backend with multiple business domains.
* Working with a small or medium-sized engineering team.
* Avoiding unnecessary distributed systems complexity.
* Expecting the application to grow over time.
* Wanting clear architectural boundaries without independent service deployments.

It is especially useful when the business domains are understood but independent deployment and scaling are not yet necessary.

# 🗁 When to Consider Microservices

Microservices may become appropriate when:

* Specific modules require independent scaling.
* Different modules have significantly different availability requirements.
* Teams need independent deployment schedules.
* Parts of the system require different technology stacks.
* Organizational structure supports independent service ownership.
* A module has a clear business boundary and stable integration contract.
* Operational infrastructure can support distributed services.

A large codebase alone is not sufficient justification for microservices.

# 🗁 Migrating from a Modular Monolith to Microservices

A well-designed Modular Monolith can make future service extraction easier.

A possible migration process:

* Identify a module with a clear business responsibility.
* Review its public interface and dependencies.
* Establish ownership of its data.
* Remove direct access to its internal implementation.
* Define explicit integration contracts.
* Replace in-process communication with network APIs or messaging where appropriate.
* Introduce independent deployment and operational infrastructure.
* Add observability, resilience, and failure-handling mechanisms.
* Validate data consistency and transaction boundaries.
* Deploy and monitor the extracted service.

Do not extract modules simply because they are separate folders.

A module should become a microservice only when independent deployment, scaling, ownership, or other requirements justify the additional complexity.

# 🗁 Common Mistakes

| Mistake | Consequence | Better Approach |
| --- | --- | --- |
| Organizing only by technical layers | Business boundaries remain unclear | Organize around business capabilities |
| Allowing unrestricted cross-module imports | Tight coupling | Expose controlled public interfaces |
| Sharing repositories between modules | Breaks data ownership | Let each module own its persistence logic |
| Creating circular module dependencies | Difficult maintenance and initialization | Redesign module responsibilities |
| Putting unrelated functionality into shared | Shared code becomes a dependency dumping ground | Keep shared components generic and minimal |
| Treating every module as a microservice | Unnecessary complexity | Keep modules in-process unless distribution is needed |
| Sharing database tables without ownership | Hidden coupling | Establish logical data ownership |
| Overusing synchronous service calls | Deep dependency chains | Use events for suitable asynchronous workflows |
| Using events for every interaction | Unnecessary complexity and unclear execution flow | Choose communication based on requirements |
| Extracting microservices too early | Distributed systems overhead | Start with clear modular boundaries |
| Creating oversized modules | Responsibilities become difficult to manage | Split modules by business capability |

# 🗁 Best Practices

* Organize modules around business capabilities.
* Give each module clear ownership and responsibilities.
* Keep internal implementation details private.
* Expose stable public interfaces.
* Control cross-module dependencies.
* Avoid circular dependencies.
* Keep database access inside the owning module.
* Use direct calls for operations requiring immediate results.
* Use events for appropriate decoupled workflows.
* Separate domain events from integration events.
* Keep shared infrastructure minimal.
* Enforce boundaries through tooling and tests.
* Design modules so they can evolve independently.
* Avoid introducing microservices without a real architectural need.

# 🗁 Practical Exercises

* Build a small e-commerce backend as a Modular Monolith.
* Create Users, Products, Inventory, Orders, and Payments modules.
* Give each module its own application and domain logic.
* Define public interfaces for module communication.
* Implement controlled direct service calls.
* Introduce an in-process event bus.
* Publish an `OrderCreated` event.
* Subscribe to the event from Inventory and Notifications modules.
* Give each module ownership of its database tables.
* Prevent modules from accessing another module's repositories.
* Add architecture tests for forbidden imports.
* Write unit tests for each module.
* Write integration tests for cross-module workflows.
* Add a transaction or compensation strategy for failed order workflows.
* Review the module dependency graph.
* Identify which module could eventually be extracted as an independent service and explain why.

# 🗁 Key Takeaways

* A Modular Monolith is deployed as one application but organized into independent business modules.
* It combines the operational simplicity of a monolith with stronger internal architecture.
* Modules should have clear responsibilities and controlled dependencies.
* Each module should expose a public interface.
* Internal implementation details should remain private.
* Modules can communicate through direct calls or events.
* Database ownership is an important part of module boundaries.
* A Modular Monolith can use Clean Architecture or Hexagonal Architecture internally.
* It avoids many distributed systems concerns associated with microservices.
* It can provide a practical foundation for future service extraction.
* Microservices should be introduced when independent deployment, scaling, or ownership provides meaningful value.

# 🗁 Further Reading

* Martin Fowler — Monolith First: <https://martinfowler.com/bliki/MonolithFirst.html>
* Martin Fowler — Microservices: <https://martinfowler.com/articles/microservices.html>
* Sam Newman — Building Microservices.
* Sam Newman — Monolith to Microservices.
* Microsoft — Common Web Application Architectures: <https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures>
* Nx — Enforce Module Boundaries: <https://nx.dev/docs/features/enforce-module-boundaries>
* NestJS — Modules: <https://docs.nestjs.com/modules>
