# Dependency Inversion Principle (DIP)

The Dependency Inversion Principle (DIP) is the fifth and final principle of SOLID. It states:

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

> Abstractions should not depend on details. Details should depend on abstractions.

DIP encourages developers to design software around stable abstractions rather than tightly coupling business logic to specific implementation details.

This makes applications easier to extend, test, maintain, and adapt when infrastructure or external services change.

# 🗁 Understanding High-Level and Low-Level Modules

Software applications contain components operating at different levels of abstraction.

**High-level modules**

High-level modules contain business rules and application workflows.

Examples:

* Order processing.
* Payment orchestration.
* User registration.
* Inventory management.
* Report generation.
* Account management.

**Low-level modules**

Low-level modules implement technical details used by high-level modules.

Examples:

* Database connections.
* SQL queries.
* HTTP clients.
* File systems.
* Email providers.
* Payment gateways.
* Message brokers.

A common design problem occurs when high-level business logic directly depends on low-level implementation details.

DIP encourages introducing abstractions between these layers.

# 🗁 Violating the Dependency Inversion Principle

Consider an order service that directly creates a database repository.

```javascript id="y9t4gc"
class MySQLOrderRepository {
  save(order) {
    console.log("Saving order to MySQL");
  }
}

class OrderService {
  constructor() {
    this.repository = new MySQLOrderRepository();
  }

  createOrder(order) {
    this.repository.save(order);
  }
}
```

The `OrderService` is tightly coupled to `MySQLOrderRepository`.

If the application moves to PostgreSQL, MongoDB, or an external order service, the business service may require modification.

This creates several problems:

* Business logic knows infrastructure details.
* Database replacement becomes difficult.
* Unit testing requires additional setup.
* Infrastructure changes can affect application workflows.
* Reuse becomes harder.

# 🗁 Refactoring Toward DIP

Introduce an abstraction that represents the required persistence behavior.

```javascript id="v4ap9z"
class OrderService {
  constructor(orderRepository) {
    this.orderRepository = orderRepository;
  }

  createOrder(order) {
    this.orderRepository.save(order);
  }
}

class MySQLOrderRepository {
  save(order) {
    console.log("Saving order to MySQL");
  }
}

class MongoOrderRepository {
  save(order) {
    console.log("Saving order to MongoDB");
  }
}
```

The application service now receives its dependency instead of constructing a concrete repository.

Usage:

```javascript id="m3b2nv"
const repository = new MySQLOrderRepository();
const orderService = new OrderService(repository);

orderService.createOrder({
  id: 101,
  total: 500
});
```

The repository implementation can be replaced without changing the internal logic of `OrderService`.

This example demonstrates dependency inversion through a shared structural contract and dependency injection.

# 🗁 DIP with TypeScript Interfaces

TypeScript makes abstraction boundaries explicit through interfaces.

```typescript id="w8z5rk"
interface OrderRepository {
  save(order: Order): Promise<void>;
}

interface Order {
  id: number;
  total: number;
}

class MySQLOrderRepository implements OrderRepository {
  async save(order: Order): Promise<void> {
    console.log(`Saving order ${order.id} to MySQL`);
  }
}

class MongoOrderRepository implements OrderRepository {
  async save(order: Order): Promise<void> {
    console.log(`Saving order ${order.id} to MongoDB`);
  }
}

class OrderService {
  constructor(
    private readonly repository: OrderRepository
  ) {}

  async createOrder(order: Order): Promise<void> {
    await this.repository.save(order);
  }
}
```

The high-level `OrderService` depends on `OrderRepository`, not on a specific database implementation.

# 🗁 Understanding Dependency Injection

Dependency Injection (DI) is a technique for providing a component with the dependencies it needs instead of allowing it to construct those dependencies internally.

For example:

```typescript id="v9h5jf"
const repository = new MySQLOrderRepository();

const orderService = new OrderService(repository);
```

The repository is created outside the service and injected through its constructor.

This separates object construction from business behavior.

Common dependency injection approaches include:

**Constructor injection**

Dependencies are supplied through the constructor.

```typescript id="n6q8pc"
class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}
}
```

**Setter injection**

Dependencies are supplied through a setter method.

```javascript id="g8f4sz"
class UserService {
  setRepository(repository) {
    this.repository = repository;
  }
}
```

**Method injection**

A dependency is supplied directly to the method that requires it.

```javascript id="x3m6va"
class ReportService {
  generate(repository) {
    return repository.getReportData();
  }
}
```

Constructor injection is generally preferable for required dependencies because it makes those requirements explicit when the object is created.

# 🗁 Dependency Inversion vs Dependency Injection

These terms are related but not interchangeable.

| Concept | Meaning |
|---|---|
| Dependency Inversion Principle | A design principle that directs dependencies toward abstractions |
| Dependency Injection | A technique for supplying dependencies from outside a component |
| Inversion of Control | A broader design concept in which control is delegated to another component or framework |

DIP describes how dependencies should be structured.

DI is one way to implement that structure.

An application can use dependency injection without properly following DIP if it injects concrete dependencies into high-level modules without meaningful abstractions.

# 🗁 Traditional Dependency Direction vs DIP

In a tightly coupled design, business logic directly depends on infrastructure.

```mermaid id="b3v6tm"
flowchart TD
    A["High-Level Order Service"] --> B["Low-Level MySQL Repository"]
    B --> C["MySQL Database"]
```

In a dependency-inverted design, both the high-level and low-level components depend on an abstraction.

```mermaid id="q7k4mp"
flowchart TD
    A["High-Level Order Service"] --> B["Order Repository Abstraction"]
    C["MySQL Repository"] --> B
    D["Mongo Repository"] --> B
    C --> E["MySQL Database"]
    D --> F["MongoDB Database"]
```

The abstraction defines the required behavior.

Concrete implementations provide the technical details.

# 🗁 Dependency Inversion and Hexagonal Architecture

DIP is an important foundation of Hexagonal Architecture, also known as Ports and Adapters.

In this architecture:

* The application core contains business logic.
* Ports define the contracts required by the core.
* Adapters connect external systems to those contracts.
* Infrastructure details remain outside the central business model.

For example:

```mermaid id="x5d8nr"
flowchart TD
    A["REST API Adapter"] --> B["Application Core"]
    C["CLI Adapter"] --> B
    B --> D["Repository Port"]
    B --> E["Payment Port"]
    F["SQL Repository Adapter"] --> D
    G["Payment Gateway Adapter"] --> E
    F --> H["Database"]
    G --> I["External Payment Provider"]
```

The application core defines what it needs without depending on how external systems provide it.

This makes it possible to replace infrastructure adapters while preserving business logic.

# 🗁 Dependency Inversion and Clean Architecture

Clean Architecture uses dependency boundaries to protect business rules from external technical details.

The Dependency Rule states that source-code dependencies should point inward toward higher-level policy.

A simplified structure might look like this:

```text
src/
  domain/
    entities/
    interfaces/
  application/
    use-cases/
    services/
  infrastructure/
    database/
    repositories/
    external-services/
  presentation/
    controllers/
    routes/
```

For example:

* The domain defines business entities and contracts.
* The application layer implements use cases using those contracts.
* Infrastructure implements database and external-service adapters.
* Presentation handles HTTP requests and responses.

The application should not require knowledge of the database driver's internal API.

# 🗁 DIP with Repository Pattern

The Repository Pattern provides an abstraction over data access.

```typescript id="n5j8q2"
interface UserRepository {
  findById(id: number): Promise<User | null>;
  save(user: User): Promise<void>;
}

interface User {
  id: number;
  name: string;
}

class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  async getUser(id: number): Promise<User | null> {
    return this.repository.findById(id);
  }

  async createUser(user: User): Promise<void> {
    await this.repository.save(user);
  }
}
```

A database-specific repository implements the contract.

```typescript id="a7f3mk"
class PostgreSQLUserRepository implements UserRepository {
  async findById(id: number): Promise<User | null> {
    console.log(`Querying PostgreSQL for user ${id}`);
    return null;
  }

  async save(user: User): Promise<void> {
    console.log(`Saving user ${user.id} to PostgreSQL`);
  }
}
```

The application service remains independent of the PostgreSQL implementation.

# 🗁 Composition Root

The Composition Root is the place where application dependencies are created and assembled.

Instead of allowing every service to construct its own dependencies, the application configures the dependency graph in one location.

```typescript id="j2c8qw"
const userRepository = new PostgreSQLUserRepository();

const userService = new UserService(userRepository);
```

In a larger application, a composition root may be implemented using:

* Application bootstrap files.
* Dependency injection containers.
* Framework modules.
* Service registration functions.
* Factory functions.

Centralizing dependency configuration makes the application's object graph easier to understand and modify.

# 🗁 DIP and Testing

DIP makes unit testing easier because dependencies can be replaced with test doubles.

For example:

```typescript id="g5w9nk"
interface UserRepository {
  findById(id: number): Promise<User | null>;
}

interface User {
  id: number;
  name: string;
}

class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  async getUser(id: number): Promise<User | null> {
    return this.repository.findById(id);
  }
}
```

A fake repository can be used during testing.

```typescript id="v2n7jf"
import { describe, it, expect, vi } from "vitest";

describe("UserService", () => {
  it("retrieves a user through the repository abstraction", async () => {
    const fakeRepository = {
      findById: vi.fn().mockResolvedValue({
        id: 1,
        name: "Alice"
      })
    };

    const service = new UserService(fakeRepository);

    const user = await service.getUser(1);

    expect(user).toEqual({
      id: 1,
      name: "Alice"
    });

    expect(fakeRepository.findById).toHaveBeenCalledWith(1);
  });
});
```

The test does not require a real database connection.

The service is tested independently from its infrastructure implementation.

# 🗁 DIP in Node.js Applications

A Node.js application can use DIP without a dependency injection framework.

For example:

```text
src/
  application/
    services/
      order-service.js
  domain/
    contracts/
      order-repository.js
  infrastructure/
    repositories/
      postgres-order-repository.js
  bootstrap/
    container.js
```

The application service receives its dependencies through its constructor.

```javascript
// application/services/order-service.js

class OrderService {
  constructor(orderRepository) {
    this.orderRepository = orderRepository;
  }

  async create(order) {
    return this.orderRepository.save(order);
  }
}

module.exports = OrderService;
```

The bootstrap layer creates the concrete implementation and assembles the service.

```javascript
// bootstrap/container.js

const OrderService = require("../application/services/order-service");
const PostgresOrderRepository = require(
  "../infrastructure/repositories/postgres-order-repository"
);

const orderRepository = new PostgresOrderRepository();

const orderService = new OrderService(orderRepository);

module.exports = {
  orderService
};
```

The service does not import or construct the PostgreSQL repository.

# 🗁 Common DIP Mistakes

**Depending on concrete classes unnecessarily**

Injecting a concrete class does not automatically create a dependency inversion. The high-level component may still depend on implementation details.

**Creating abstractions for everything**

Not every utility or simple function requires an interface. Abstractions should protect meaningful architectural boundaries.

**Using a dependency injection container without understanding the dependency graph**

A container can automate object construction, but it does not guarantee a good architecture.

**Leaking infrastructure details into business logic**

Business services should not need to understand SQL query syntax, database connection objects, or provider-specific response formats.

**Putting abstractions in the wrong architectural layer**

A business-facing contract should generally be owned by the layer that requires the capability, rather than being dictated entirely by the infrastructure implementation.

**Confusing DIP with dependency injection**

DI is a technique, while DIP is the underlying design principle.

**Creating circular dependencies**

Poorly designed abstraction boundaries can introduce circular module relationships. Dependency direction should remain intentional and understandable.

# 🗁 Practical Refactoring Workflow

Use this workflow when separating business logic from implementation details.

```mermaid id="d6m2qf"
flowchart TD
    A["Identify a High-Level Component"] --> B["Inspect Its Concrete Dependencies"]
    B --> C["Determine Required Capabilities"]
    C --> D["Define Appropriate Abstractions"]
    D --> E["Make the High-Level Component Depend on Abstractions"]
    E --> F["Implement Concrete Adapters"]
    F --> G["Configure Dependencies at the Composition Root"]
    G --> H["Replace Infrastructure with Test Doubles"]
    H --> I["Run Unit and Integration Tests"]
    I --> J["Verify Dependency Direction"]
```

# 🗁 Practical Exercise

Build a user registration system with the following requirements:

* Register new users.
* Save user information.
* Send welcome emails.
* Support different database implementations.
* Support different email providers.
* Test registration without connecting to external services.

Complete these tasks:

1. Create a `UserService` that directly constructs database and email dependencies.
2. Identify the concrete dependencies.
3. Define a `UserRepository` abstraction.
4. Define an `EmailSender` abstraction.
5. Refactor `UserService` to receive both abstractions through constructor injection.
6. Implement a PostgreSQL repository.
7. Implement an alternative in-memory repository.
8. Implement an email provider adapter.
9. Create a composition root to assemble the application.
10. Write unit tests using fake implementations.
11. Verify that changing infrastructure does not require modifying registration business logic.

# 🗁 DIP Review Checklist

* [ ] Do high-level modules avoid direct dependencies on infrastructure details?
* [ ] Are abstractions based on actual application requirements?
* [ ] Are dependencies injected instead of constructed internally?
* [ ] Do concrete implementations depend on appropriate contracts?
* [ ] Are business rules independent of database and provider-specific APIs?
* [ ] Is dependency configuration centralized?
* [ ] Can infrastructure implementations be replaced?
* [ ] Can services be tested using fake dependencies?
* [ ] Are circular dependencies avoided?
* [ ] Is the abstraction layer justified rather than unnecessarily complex?

# 🗁 Knowledge Check

1. What does the Dependency Inversion Principle state?
2. What is the difference between a high-level module and a low-level module?
3. Why should business logic avoid depending directly on database implementations?
4. What is an abstraction in dependency management?
5. How does dependency injection support DIP?
6. What is the difference between DIP, DI, and IoC?
7. What is the purpose of a composition root?
8. How does DIP support Hexagonal Architecture?
9. Why are test doubles useful in a dependency-inverted design?
10. Can dependency injection alone guarantee that an application follows DIP?

# 🗁 Key Takeaways

* DIP directs dependencies toward abstractions rather than concrete implementation details.
* High-level business logic should remain independent of low-level infrastructure.
* Interfaces and contracts establish boundaries between application logic and technical implementations.
* Dependency injection provides a practical way to supply dependencies from outside components.
* The Repository Pattern, Hexagonal Architecture, and Clean Architecture commonly use dependency inversion.
* A composition root centralizes dependency creation and configuration.
* DIP improves testability, flexibility, and maintainability.
* Abstractions should protect meaningful boundaries without introducing unnecessary complexity.
