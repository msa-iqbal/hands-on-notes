# Dependency Inversion

Dependency Inversion is a software design principle that reduces coupling between high-level business logic and low-level implementation details.

It is one of the five SOLID principles, commonly abbreviated as the **D in SOLID**.

The principle was popularized by Robert C. Martin.

Its central idea is:

**High-level modules should not depend on low-level modules. Both should depend on abstractions.**

Additionally:

**Abstractions should not depend on details. Details should depend on abstractions.**

This principle helps developers build applications that are easier to test, maintain, extend, and modify.

# 🗁 Understanding Dependencies

A dependency exists when one component relies on another component to perform its work.

For example:

```typescript
class MySQLDatabase {
  connect() {
    console.log("Connected to MySQL");
  }
}

class UserService {
  private database = new MySQLDatabase();

  createUser() {
    this.database.connect();

    console.log("User created");
  }
}
```

Here, `UserService` directly depends on `MySQLDatabase`.

This creates tight coupling.

If the application changes from MySQL to PostgreSQL, the `UserService` implementation must also change.

The business service knows too much about the infrastructure.

# 🗁 High-Level and Low-Level Modules

Understanding these two concepts is essential.

**High-Level Modules**

High-level modules contain application policies and business workflows.

Examples:

* UserService.
* OrderService.
* PaymentService.
* CreateOrderUseCase.
* ProcessPaymentUseCase.

They describe what the application does.

**Low-Level Modules**

Low-level modules implement technical details.

Examples:

* MySQLDatabase.
* PostgreSQLDatabase.
* RedisCache.
* SMTPEmailService.
* StripePaymentGateway.
* FileStorageClient.

They describe how technical operations are performed.

A well-designed architecture prevents high-level business policies from becoming tightly coupled to these implementation details.

# 🗁 Traditional Dependency Design

Consider a service that directly creates a database implementation.

```typescript
class MySQLDatabase {
  save(data: unknown) {
    console.log("Saving data to MySQL");
  }
}

class UserService {
  private database: MySQLDatabase;

  constructor() {
    this.database = new MySQLDatabase();
  }

  createUser(user: unknown) {
    this.database.save(user);
  }
}
```

The dependency relationship is:

```text
UserService
     |
     v
MySQLDatabase
```

Problems include:

* The service is tightly coupled to MySQL.
* Replacing the database requires changing the service.
* Unit testing requires dealing with the concrete dependency.
* Database implementation details leak into application design.
* Reusing the service with another persistence mechanism becomes difficult.

This design violates the Dependency Inversion Principle.

# 🗁 Applying Dependency Inversion

The solution is to introduce an abstraction.

Instead of depending directly on `MySQLDatabase`, the service depends on a contract describing the required database capability.

```typescript
interface UserRepository {
  save(user: User): Promise<void>;
}
```

The high-level service depends on the interface:

```typescript
class UserService {
  constructor(
    private readonly userRepository: UserRepository
  ) {}

  async createUser(user: User) {
    await this.userRepository.save(user);
  }
}
```

MySQL implements the abstraction:

```typescript
class MySQLUserRepository
  implements UserRepository {

  async save(user: User): Promise<void> {
    console.log("Saving user to MySQL");
  }
}
```

PostgreSQL can implement the same abstraction:

```typescript
class PostgreSQLUserRepository
  implements UserRepository {

  async save(user: User): Promise<void> {
    console.log("Saving user to PostgreSQL");
  }
}
```

The dependency structure becomes:

```text
          UserService
               |
               v
        UserRepository
          ^         ^
          |         |
          |         |
       MySQL    PostgreSQL
       Adapter    Adapter
```

The service no longer depends on a specific database.

Both implementations depend on the abstraction.

# 🗁 Why Is It Called Inversion?

In traditional designs, high-level business logic directly depends on low-level implementation details.

```text
High-Level Module
        |
        v
Low-Level Module
```

With Dependency Inversion:

```text
High-Level Module
        |
        v
    Abstraction
        ^
        |
Low-Level Module
```

The dependency relationship changes direction.

The high-level module owns or uses the abstraction, while the low-level module implements it.

This is why the principle is called Dependency Inversion.

It does not mean that runtime execution must happen in the opposite direction. It concerns source-code dependency relationships.

# 🗁 Dependency Inversion vs Dependency Injection

These concepts are related but not identical.

**Dependency Inversion Principle (DIP)**

A design principle that encourages high-level and low-level modules to depend on abstractions.

**Dependency Injection (DI)**

A technique for supplying a component with its dependencies from outside rather than allowing it to construct them internally.

Example without Dependency Injection:

```typescript
class UserService {
  private repository = new MySQLUserRepository();

  createUser(user: User) {
    return this.repository.save(user);
  }
}
```

Example with Dependency Injection:

```typescript
class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  createUser(user: User) {
    return this.repository.save(user);
  }
}
```

Dependency Injection makes it possible to provide different implementations.

However, Dependency Injection alone does not guarantee Dependency Inversion.

For example, injecting a concrete `MySQLUserRepository` still creates a dependency on a specific implementation.

```typescript
class UserService {
  constructor(
    private readonly repository: MySQLUserRepository
  ) {}
}
```

This uses constructor injection but does not achieve the same abstraction-based dependency structure.

| Aspect | Dependency Inversion | Dependency Injection |
| --- | --- | --- |
| Type | Design principle | Implementation technique |
| Main purpose | Reduce coupling through abstractions | Supply dependencies externally |
| Focus | Dependency relationships | Object construction |
| Requires abstractions | Usually | Not necessarily |
| Example | Service depends on an interface | Constructor receives a repository |

# 🗁 Dependency Inversion and Interfaces

Interfaces are commonly used to implement Dependency Inversion.

They define contracts without specifying concrete implementation details.

Example:

```typescript
interface EmailService {
  send(
    recipient: string,
    message: string
  ): Promise<void>;
}
```

An SMTP implementation:

```typescript
class SMTPEmailService implements EmailService {
  async send(
    recipient: string,
    message: string
  ) {
    console.log("Sending email through SMTP");
  }
}
```

A cloud email implementation:

```typescript
class CloudEmailService implements EmailService {
  async send(
    recipient: string,
    message: string
  ) {
    console.log("Sending email through cloud provider");
  }
}
```

The application service depends on the contract:

```typescript
class NotificationService {
  constructor(
    private readonly emailService: EmailService
  ) {}

  async notifyUser(
    email: string,
    message: string
  ) {
    await this.emailService.send(
      email,
      message
    );
  }
}
```

The application can switch email providers without changing its notification workflow.

# 🗁 Dependency Inversion with Abstract Classes

Dependency Inversion does not require interfaces specifically.

Abstract classes can also define contracts.

```typescript
abstract class PaymentGateway {
  abstract charge(
    amount: number
  ): Promise<void>;
}
```

Implementation:

```typescript
class StripePaymentGateway
  extends PaymentGateway {

  async charge(amount: number) {
    console.log(
      `Charging ${amount} through Stripe`
    );
  }
}
```

High-level service:

```typescript
class PaymentService {
  constructor(
    private readonly gateway: PaymentGateway
  ) {}

  async processPayment(amount: number) {
    await this.gateway.charge(amount);
  }
}
```

Both interfaces and abstract classes can support dependency inversion.

The choice depends on language capabilities, implementation requirements, and design preferences.

# 🗁 Dependency Injection Techniques

There are several common ways to provide dependencies.

**Constructor Injection**

Dependencies are provided through the constructor.

```typescript
class OrderService {
  constructor(
    private readonly repository: OrderRepository
  ) {}
}
```

Advantages:

* Dependencies are explicit.
* Required dependencies can be enforced.
* Objects can be constructed in a valid state.
* Testing becomes straightforward.

Constructor injection is generally the preferred approach for required dependencies.

**Setter Injection**

Dependencies are provided through a setter method.

```typescript
class OrderService {
  private repository?: OrderRepository;

  setRepository(repository: OrderRepository) {
    this.repository = repository;
  }
}
```

This can be useful for optional or replaceable dependencies, but it allows the object to exist before all dependencies are configured.

**Method Injection**

Dependencies are provided directly to a method.

```typescript
class ReportService {
  generate(
    repository: ReportRepository
  ) {
    return repository.getReportData();
  }
}
```

This is useful when a dependency is required only for a specific operation.

| Technique | Injection Point | Typical Usage |
| --- | --- | --- |
| Constructor | Constructor parameters | Required dependencies |
| Setter | Setter method | Optional dependencies |
| Method | Method parameters | Operation-specific dependencies |

# 🗁 Dependency Injection with a Composition Root

A composition root is the place where concrete implementations are assembled and connected.

Example:

```typescript
// container.ts

const userRepository =
  new PostgreSQLUserRepository(database);

const emailService =
  new SMTPEmailService(smtpClient);

export const userService =
  new UserService(userRepository);

export const notificationService =
  new NotificationService(emailService);
```

Application components receive their dependencies through constructors.

The composition root decides which concrete implementations should be used.

This keeps object construction separate from business logic.

# 🗁 Dependency Inversion in Node.js

JavaScript supports dependency inversion through constructor parameters and object contracts.

Example:

```javascript
// user-service.js

export class UserService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  async createUser(user) {
    return this.userRepository.create(user);
  }
}
```

PostgreSQL implementation:

```javascript
// postgres-user.repository.js

export class PostgresUserRepository {
  constructor(database) {
    this.database = database;
  }

  async create(user) {
    const result = await this.database.query(
      `
        INSERT INTO users (name, email)
        VALUES ($1, $2)
        RETURNING *
      `,
      [user.name, user.email]
    );

    return result.rows[0];
  }
}
```

Application composition:

```javascript
// container.js

const userRepository =
  new PostgresUserRepository(database);

export const userService =
  new UserService(userRepository);
```

JavaScript does not enforce interface contracts at runtime, so developers should define and test expected dependency behavior.

# 🗁 Dependency Inversion in TypeScript

TypeScript provides interfaces and compile-time checking.

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

interface UserRepository {
  create(user: User): Promise<User>;

  findById(id: string): Promise<User | null>;
}
```

Application service:

```typescript
class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  createUser(user: User) {
    return this.repository.create(user);
  }

  getUser(id: string) {
    return this.repository.findById(id);
  }
}
```

Infrastructure implementation:

```typescript
class PostgreSQLUserRepository
  implements UserRepository {

  async create(user: User): Promise<User> {
    // PostgreSQL implementation.
    return user;
  }

  async findById(
    id: string
  ): Promise<User | null> {
    // PostgreSQL implementation.
    return null;
  }
}
```

The compiler verifies that the implementation satisfies the declared contract.

Use `import type` for type-only imports when appropriate, helping prevent unnecessary runtime dependencies.

# 🗁 Dependency Inversion in Backend Architecture

Dependency Inversion is especially important in:

**Layered Architecture**

Application services depend on repository abstractions rather than concrete database implementations.

**Clean Architecture**

Inner application and domain layers define contracts that outer infrastructure layers implement.

**Hexagonal Architecture**

The application core defines ports, while external adapters implement outbound ports.

**Microservices**

Business components depend on contracts instead of concrete infrastructure integrations where that separation is useful.

# 🗁 Dependency Inversion and the Repository Pattern

The Repository Pattern is a common application of Dependency Inversion.

Without an abstraction:

```typescript
class ProductService {
  constructor(
    private readonly prisma: PrismaClient
  ) {}

  async getProduct(id: string) {
    return this.prisma.product.findUnique({
      where: { id },
    });
  }
}
```

The service is coupled to Prisma.

With an abstraction:

```typescript
interface ProductRepository {
  findById(id: string): Promise<Product | null>;
}
```

Application service:

```typescript
class ProductService {
  constructor(
    private readonly repository: ProductRepository
  ) {}

  getProduct(id: string) {
    return this.repository.findById(id);
  }
}
```

Infrastructure adapter:

```typescript
class PrismaProductRepository
  implements ProductRepository {

  constructor(
    private readonly prisma: PrismaClient
  ) {}

  async findById(
    id: string
  ): Promise<Product | null> {
    return this.prisma.product.findUnique({
      where: { id },
    });
  }
}
```

Now the application service is independent of Prisma.

However, repository abstractions should be introduced when they provide useful isolation. Wrapping every ORM method in a one-to-one interface can create unnecessary complexity.

# 🗁 Dependency Inversion and Testing

Dependency Inversion makes it easier to replace real dependencies with test doubles.

Consider:

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}
```

A fake implementation:

```typescript
class FakePaymentGateway
  implements PaymentGateway {

  async charge(amount: number) {
    return amount > 0;
  }
}
```

Testing the service:

```typescript
const gateway = new FakePaymentGateway();

const paymentService =
  new PaymentService(gateway);

const result =
  await paymentService.processPayment(100);

expect(result).toBe(true);
```

The test does not require a real payment provider.

This makes tests faster, more predictable, and easier to isolate.

Test doubles should preserve the relevant behavior of the real contract rather than simply returning arbitrary values.

# 🗁 Benefits of Dependency Inversion

* Reduces tight coupling.
* Improves modularity.
* Makes components easier to test.
* Supports multiple implementations.
* Improves infrastructure flexibility.
* Encourages explicit contracts.
* Supports Clean Architecture and Hexagonal Architecture.
* Makes business logic less dependent on frameworks.
* Improves maintainability.
* Supports independent development of components.

# 🗁 Disadvantages and Trade-offs

* Introduces additional interfaces and abstractions.
* Can increase initial development effort.
* May make simple applications unnecessarily complicated.
* Dependency wiring can become harder to understand.
* Poorly designed interfaces can create unnecessary coupling.
* Excessive abstraction can hide straightforward operations.
* Interface changes may affect multiple implementations.

Dependency Inversion is valuable when it protects meaningful boundaries, not when it is applied mechanically to every dependency.

# 🗁 Common Mistakes

| Mistake | Problem | Better Approach |
| --- | --- | --- |
| Injecting concrete implementations everywhere | Maintains tight coupling | Depend on suitable abstractions |
| Confusing DI with DIP | Constructor injection alone does not guarantee inversion | Ensure dependency relationships point toward abstractions |
| Creating interfaces for every class | Unnecessary complexity | Abstract meaningful boundaries |
| Putting infrastructure logic in interfaces | Contracts become implementation-specific | Define capability-oriented contracts |
| Making interfaces excessively broad | Implementations become difficult to maintain | Follow Interface Segregation |
| Using service locators everywhere | Dependencies become hidden | Prefer explicit constructor injection |
| Depending on global objects | Creates hidden dependencies | Inject required dependencies |
| Allowing business logic to construct infrastructure | Couples policy to implementation | Use a composition root |
| Changing interfaces without considering consumers | Breaks implementations and tests | Maintain clear contracts and compatibility |

# 🗁 Best Practices

* Keep high-level business policies independent of low-level implementation details.
* Define abstractions around meaningful capabilities.
* Prefer constructor injection for required dependencies.
* Use dependency injection to provide concrete implementations.
* Keep object construction in a composition root.
* Avoid unnecessary interfaces.
* Keep contracts small and focused.
* Use TypeScript interfaces where compile-time contracts are valuable.
* Keep infrastructure-specific types outside business-facing contracts.
* Use test doubles to isolate application behavior.
* Verify that alternative implementations satisfy the same contract.
* Apply Dependency Inversion at architectural boundaries where it provides real value.

# 🗁 Practical Exercises

* Create a `UserRepository` interface.
* Implement it using PostgreSQL.
* Implement a second version using an in-memory array.
* Refactor a service that directly constructs its repository.
* Apply constructor injection.
* Create a `PaymentGateway` interface.
* Implement Stripe and fake payment gateways.
* Create an `EmailService` abstraction.
* Implement SMTP and a console-based email adapter.
* Build a composition root that selects concrete implementations.
* Write unit tests using fake dependencies.
* Replace one infrastructure implementation without modifying the application service.
* Identify tightly coupled components in an existing backend.
* Draw the dependency graph before and after applying Dependency Inversion.
* Review whether each abstraction provides a meaningful architectural benefit.

# 🗁 Key Takeaways

* Dependency Inversion is one of the SOLID principles.
* High-level modules should not depend directly on low-level modules.
* Both should depend on abstractions.
* Abstractions should not depend on implementation details.
* Concrete implementations should depend on abstractions.
* Dependency Injection is a technique for supplying dependencies.
* Dependency Inversion is a design principle governing dependency relationships.
* Interfaces and abstract classes can define useful contracts.
* The Repository Pattern commonly applies Dependency Inversion.
* The principle supports Clean Architecture and Hexagonal Architecture.
* Dependency Inversion improves testing, flexibility, and maintainability when applied to meaningful boundaries.
* Avoid unnecessary abstraction and overengineering.

# 🗁 Further Reading

* Robert C. Martin — Clean Architecture.
* Robert C. Martin — The Dependency Inversion Principle: <https://blog.cleancoder.com/uncle-bob/2016/01/04/ALittleArchitecture.html>
* Martin Fowler — Dependency Injection: <https://martinfowler.com/articles/injection.html>
* Microsoft — Dependency Injection: <https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection>
* Martin Fowler — Inversion of Control Containers and the Dependency Injection Pattern: <https://martinfowler.com/articles/injection.html>
* Refactoring.Guru — Dependency Inversion Principle: <https://refactoring.guru/design-patterns/dependency-inversion>
