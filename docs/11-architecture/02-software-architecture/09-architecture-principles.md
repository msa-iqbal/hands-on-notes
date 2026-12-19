# Architecture Principles

Software architecture principles are fundamental guidelines used to design systems that are maintainable, scalable, reliable, secure, and adaptable to change.

They help software architects and developers make consistent technical decisions, manage complexity, and establish clear boundaries between system components.

Architecture principles are not rigid rules that must be applied identically to every project. They are decision-making guidelines that should be evaluated against business requirements, technical constraints, operational needs, and system complexity.

A good architecture balances competing concerns such as performance, maintainability, flexibility, security, and development cost.

# 🗁 Why Architecture Principles Matter

Without architectural principles, software systems can gradually become difficult to understand and maintain.

Common problems include:

* Tight coupling between components.
* Duplicate business logic.
* Unclear responsibilities.
* Inconsistent error handling.
* Difficult testing.
* Poor scalability.
* Security vulnerabilities.
* Expensive technology changes.
* Uncontrolled dependencies.
* Accumulating technical debt.

Architecture principles provide a shared foundation for avoiding these problems.

# 🗁 Separation of Concerns

Separation of Concerns (SoC) means dividing a system into distinct parts, each responsible for a specific aspect of functionality.

For example, a web application may separate:

* Presentation logic.
* Business logic.
* Data access.
* Authentication.
* Logging.
* Configuration.
* External integrations.

```mermaid
flowchart TD
    A["Application"] --> P["Presentation"]
    A --> B["Business Logic"]
    A --> D["Data Access"]
    A --> S["Security"]
    A --> O["Observability"]
```

Each component focuses on its own responsibility and communicates through well-defined interfaces.

Benefits include:

* Easier maintenance.
* Improved readability.
* Better testability.
* Reduced complexity.
* Independent component evolution.

# 🗁 Single Responsibility Principle

The Single Responsibility Principle (SRP) states that a module should have one reason to change.

It does not mean that a class must contain only one method. It means that its responsibilities should belong to one cohesive area of functionality.

Poor example:

```typescript
class UserService {
  createUser(data: UserData): void {
    // Create user
  }

  sendWelcomeEmail(email: string): void {
    // Send email
  }

  generateReport(): void {
    // Generate report
  }

  saveToDatabase(): void {
    // Persist user
  }
}
```

This class handles user management, email delivery, reporting, and persistence.

Improved design:

```typescript
class UserService {
  constructor(
    private readonly userRepository: UserRepository
  ) {}

  async createUser(data: UserData): Promise<User> {
    const user = User.create(data);

    await this.userRepository.save(user);

    return user;
  }
}

class EmailService {
  async sendWelcomeEmail(email: string): Promise<void> {
    // Send welcome email
  }
}

class ReportService {
  generateReport(): void {
    // Generate report
  }
}
```

Each class now has a more focused responsibility.

# 🗁 Loose Coupling

Coupling describes how strongly one component depends on another.

Loose coupling minimizes unnecessary dependencies between components.

A tightly coupled design directly depends on concrete implementations.

```typescript
class OrderService {
  private database = new MySQLDatabase();

  saveOrder(order: Order): void {
    this.database.save(order);
  }
}
```

The `OrderService` cannot easily switch to another database implementation.

A loosely coupled design depends on an abstraction:

```typescript
interface OrderRepository {
  save(order: Order): Promise<void>;
}

class OrderService {
  constructor(
    private readonly repository: OrderRepository
  ) {}

  async saveOrder(order: Order): Promise<void> {
    await this.repository.save(order);
  }
}
```

Now different repository implementations can be supplied without changing the service.

Benefits include:

* Easier testing.
* Better flexibility.
* Independent implementation changes.
* Reduced impact of modifications.

# 🗁 High Cohesion

Cohesion describes how closely related the responsibilities within a module are.

A highly cohesive module contains functionality that belongs together.

For example, an authentication module may contain:

* Credential validation.
* Token generation.
* Authentication policies.
* Authentication-related errors.

It should not also contain unrelated inventory or reporting functionality.

A useful architectural objective is:

**High cohesion and low coupling.**

```mermaid
flowchart TD
    subgraph Good["High Cohesion"]
        A["Authentication Module"]
        A --> A1["Validate Credentials"]
        A --> A2["Generate Tokens"]
        A --> A3["Manage Sessions"]
    end

    subgraph Poor["Low Cohesion"]
        B["General Utility Module"]
        B --> B1["Authentication"]
        B --> B2["Inventory"]
        B --> B3["Reporting"]
        B --> B4["Email"]
    end
```

# 🗁 Abstraction

Abstraction hides implementation details and exposes only the functionality required by consumers.

For example, an application may use a payment gateway interface without knowing how a particular payment provider communicates with its API.

```typescript
interface PaymentGateway {
  charge(
    amount: number,
    currency: string
  ): Promise<PaymentResult>;
}
```

Concrete implementations:

```typescript
class StripePaymentGateway implements PaymentGateway {
  async charge(
    amount: number,
    currency: string
  ): Promise<PaymentResult> {
    // Stripe integration
    return { success: true };
  }
}

class LocalPaymentGateway implements PaymentGateway {
  async charge(
    amount: number,
    currency: string
  ): Promise<PaymentResult> {
    // Alternative payment integration
    return { success: true };
  }
}
```

Consumers depend on the interface rather than a specific payment provider.

Abstraction should simplify dependencies, not introduce unnecessary layers for every class.

# 🗁 Encapsulation

Encapsulation restricts direct access to an object's internal state and exposes controlled operations.

Example:

```typescript
class BankAccount {
  private balance = 0;

  deposit(amount: number): void {
    if (amount <= 0) {
      throw new Error("Amount must be positive");
    }

    this.balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0 || amount > this.balance) {
      throw new Error("Invalid withdrawal");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

The internal balance cannot be modified directly.

Encapsulation helps protect invariants and ensures that state changes occur through controlled operations.

# 🗁 Dependency Inversion Principle

The Dependency Inversion Principle (DIP) states:

* High-level modules should not depend directly on low-level modules.
* Both should depend on abstractions.
* Abstractions should not depend on implementation details.
* Implementation details should depend on abstractions.

```mermaid
flowchart TD
    A["Application Service"] --> I["Repository Interface"]
    B["Database Repository"] --> I

    style I stroke-width:3px
```

The application service and database implementation depend on the repository contract.

This allows infrastructure to change without forcing changes to the business logic.

# 🗁 Don't Repeat Yourself

Don't Repeat Yourself (DRY) is a principle that encourages avoiding unnecessary duplication of knowledge and logic.

Poor example:

```typescript
function calculateOrderTax(amount: number): number {
  return amount * 0.15;
}

function calculateInvoiceTax(amount: number): number {
  return amount * 0.15;
}
```

Improved example:

```typescript
function calculateTax(
  amount: number,
  taxRate: number
): number {
  return amount * taxRate;
}
```

Both operations can reuse the same calculation.

However, DRY does not mean that every similar-looking code block must be combined.

Two pieces of code may look similar but represent different business rules. Forcing them into one abstraction can create unnecessary coupling.

# 🗁 Keep It Simple

Keep It Simple, Stupid (KISS) encourages straightforward solutions over unnecessary complexity.

An architecture should solve actual requirements rather than anticipated hypothetical problems.

For example, a small CRUD application may not need:

* Multiple microservices.
* Event sourcing.
* A distributed message broker.
* Complex dependency injection infrastructure.
* Multiple abstraction layers for simple operations.

Choose the simplest architecture that satisfies current and reasonably anticipated requirements.

# 🗁 You Aren't Gonna Need It

You Aren't Gonna Need It (YAGNI) means avoiding functionality and abstractions that are not currently required.

For example, do not build a generic multi-provider payment orchestration platform when the application only supports one payment provider and has no realistic requirement for additional providers.

Implement flexibility where it has clear value.

Premature generalization increases maintenance cost and makes systems harder to understand.

# 🗁 Open-Closed Principle

The Open-Closed Principle (OCP) states that software entities should be open for extension but closed for modification.

A component should support new behavior without requiring changes to stable existing logic.

Example:

```typescript
interface DiscountStrategy {
  calculate(amount: number): number;
}

class RegularDiscount implements DiscountStrategy {
  calculate(amount: number): number {
    return amount * 0.05;
  }
}

class PremiumDiscount implements DiscountStrategy {
  calculate(amount: number): number {
    return amount * 0.15;
  }
}

class DiscountService {
  constructor(
    private readonly strategy: DiscountStrategy
  ) {}

  calculate(amount: number): number {
    return this.strategy.calculate(amount);
  }
}
```

A new discount strategy can be introduced without modifying `DiscountService`.

The principle does not prohibit all modification. It encourages stable abstractions around areas likely to change.

# 🗁 Liskov Substitution Principle

The Liskov Substitution Principle (LSP) states that objects of a subtype should be usable wherever their base type is expected without breaking the correctness of the program.

Consider this contract:

```typescript
interface PaymentProcessor {
  processPayment(amount: number): Promise<void>;
}
```

Every implementation should respect the expected behavior of that contract.

An implementation that silently ignores valid payment requests violates the intended contract even if it technically satisfies the TypeScript interface.

LSP requires behavioral compatibility, not merely matching method signatures.

# 🗁 Interface Segregation Principle

The Interface Segregation Principle (ISP) states that consumers should not be forced to depend on methods they do not use.

Poor example:

```typescript
interface Worker {
  work(): void;
  eat(): void;
  sleep(): void;
}
```

This may be inappropriate for a machine worker that does not eat or sleep.

Improved design:

```typescript
interface Workable {
  work(): void;
}

interface Eatable {
  eat(): void;
}

interface Sleepable {
  sleep(): void;
}
```

Consumers depend only on the capabilities they require.

Smaller interfaces make components easier to implement, test, and maintain.

# 🗁 Composition Over Inheritance

Composition builds complex behavior by combining smaller components rather than relying heavily on inheritance hierarchies.

Inheritance can create strong coupling between parent and child classes.

Example:

```typescript
interface NotificationChannel {
  send(message: string): Promise<void>;
}

class EmailChannel implements NotificationChannel {
  async send(message: string): Promise<void> {
    // Send email
  }
}

class SmsChannel implements NotificationChannel {
  async send(message: string): Promise<void> {
    // Send SMS
  }
}

class NotificationService {
  constructor(
    private readonly channels: NotificationChannel[]
  ) {}

  async notify(message: string): Promise<void> {
    await Promise.all(
      this.channels.map(channel => channel.send(message))
    );
  }
}
```

The notification service composes different channel implementations.

Composition is especially useful when behavior needs to vary independently.

# 🗁 Program to an Interface

Components should depend on stable contracts instead of concrete implementation classes.

Example:

```typescript
interface Cache {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
}

class RedisCache implements Cache {
  async get(key: string): Promise<string | null> {
    // Redis lookup
    return null;
  }

  async set(key: string, value: string): Promise<void> {
    // Redis write
  }
}
```

Application code can use `Cache` without depending directly on Redis.

This principle is closely related to dependency inversion and abstraction.

# 🗁 Modularity

Modularity means dividing a system into components with clear responsibilities and boundaries.

A modular system can be organized by:

* Business domain.
* Technical capability.
* Functional responsibility.
* Deployment boundary.

For example:

```text
src/
├── modules/
│   ├── authentication/
│   ├── users/
│   ├── products/
│   ├── orders/
│   ├── payments/
│   └── notifications/
│
├── shared/
│   ├── errors/
│   ├── logging/
│   └── configuration/
│
└── main.ts
```

A modular monolith can preserve strong module boundaries without introducing the operational complexity of distributed microservices.

# 🗁 Explicit Boundaries

Every module or service should expose a clear contract.

Internal implementation details should not be accessed directly by unrelated components.

For example:

```mermaid
flowchart TD
    A["Order Module"] --> B["Order Public Interface"]
    B --> C["Order Internal Services"]
    B --> D["Order Repository"]
    B --> E["Order Domain Model"]

    F["Payment Module"] --> B
```

The payment module interacts with the order module through its public interface rather than accessing its internal repository or database tables.

Clear boundaries reduce accidental dependencies and make refactoring safer.

# 🗁 Information Hiding

Information hiding means keeping implementation decisions private to the module that owns them.

For example, an order module should not expose whether it uses:

* PostgreSQL.
* MongoDB.
* An ORM.
* Raw SQL.
* A particular caching implementation.

Consumers should interact with its public contracts.

This prevents internal technology choices from spreading throughout the application.

# 🗁 Fail Fast

Fail Fast encourages detecting invalid conditions as early as possible.

For example, validate required input before starting an expensive operation.

```typescript
function createUser(email: string): User {
  if (!email || !email.includes("@")) {
    throw new Error("Invalid email address");
  }

  return new User(email);
}
```

Failing early makes errors easier to diagnose and reduces unnecessary processing.

Validation should occur at appropriate boundaries, while domain invariants should also be enforced by the domain model.

# 🗁 Design for Failure

Distributed systems cannot assume that every dependency will always be available.

Network connections, databases, external APIs, and messaging systems can fail.

Architecture should account for:

* Timeouts.
* Retries.
* Circuit breakers.
* Bulkheads.
* Fallback strategies.
* Health checks.
* Graceful degradation.
* Redundancy.

```mermaid
flowchart TD
    A["Service Request"] --> B["Circuit Breaker"]
    B --> C{"Circuit State"}

    C -->|Closed| D["External Service"]
    C -->|Open| F["Fallback"]

    D --> E{"Request Successful?"}
    E -->|Yes| G["Return Result"]
    E -->|No| H["Record Failure"]
    H --> F
```

Resilience mechanisms should be selected according to the failure modes of each dependency.

# 🗁 Scalability

Scalability is the ability of a system to handle increasing workloads by adding or using resources effectively.

Two common approaches are:

**Vertical scaling**

Increase the resources of an existing machine.

Examples:

* More CPU.
* More RAM.
* Faster storage.

**Horizontal scaling**

Add more machines or application instances.

Examples:

* Multiple application servers.
* Distributed workers.
* Database replicas.
* Load-balanced services.

Architecture should identify potential bottlenecks such as shared state, database contention, and synchronous dependencies.

# 🗁 Reliability and Availability

Reliability concerns the ability of a system to perform correctly over time.

Availability concerns whether a system is accessible when users need it.

Architectural strategies include:

* Redundant infrastructure.
* Automated failover.
* Health monitoring.
* Backup and recovery.
* Fault isolation.
* Controlled deployment.
* Disaster recovery planning.

These qualities should be measurable through service-level indicators and objectives.

# 🗁 Security by Design

Security should be considered throughout architecture design rather than added only after implementation.

Important principles include:

* Least privilege.
* Defense in depth.
* Secure defaults.
* Strong authentication.
* Authorization at trusted boundaries.
* Encryption in transit and at rest.
* Input validation.
* Secure secret management.
* Auditability.
* Threat modeling.

For example, a service account should receive only the database permissions needed for its operations.

# 🗁 Observability

Observability enables engineers to understand the internal behavior of a system through its external outputs.

The three commonly discussed pillars are:

* Logs.
* Metrics.
* Traces.

```mermaid
flowchart TD
    A["Application"] --> L["Logs"]
    A --> M["Metrics"]
    A --> T["Distributed Traces"]

    L --> O["Observability Platform"]
    M --> O
    T --> O

    O --> D["Dashboards and Alerts"]
```

Observability should be designed into application boundaries and operational workflows.

# 🗁 Configuration Management

Configuration should be separated from application logic.

Examples include:

* Database connection strings.
* API endpoints.
* Feature flags.
* Cache settings.
* Logging levels.
* Authentication provider settings.

Use environment-specific configuration and secure secret management.

Avoid hardcoding credentials or deployment-specific values in source code.

# 🗁 Statelessness

A stateless service does not depend on local in-memory session state to process subsequent requests.

This makes horizontal scaling and failover easier.

For example, authentication sessions can be represented by signed tokens or stored in a shared session store.

Statelessness does not mean that an application has no state. It means that the state required across requests is managed outside an individual application instance.

# 🗁 Idempotency

An operation is idempotent when repeating it produces the same intended result as performing it once.

This is important in distributed systems where requests and messages may be retried.

For example, an API can accept an idempotency key for payment creation to prevent duplicate charges when clients retry requests.

```typescript
interface PaymentRequest {
  idempotencyKey: string;
  amount: number;
  currency: string;
}
```

The server stores the result associated with the key and returns the existing result for repeated requests.

# 🗁 Backward Compatibility

A system should evolve without unnecessarily breaking existing consumers.

Common strategies include:

* Additive API changes.
* Optional fields.
* Versioned contracts.
* Database expand-and-contract migrations.
* Compatibility testing.
* Gradual deprecation.

For example, adding an optional response field is generally safer than renaming an existing required field.

Compatibility requirements should be defined for APIs, events, databases, and internal module contracts.

# 🗁 Evolutionary Architecture

Evolutionary Architecture supports continuous change while preserving important architectural characteristics.

Instead of attempting to predict every future requirement, the architecture should allow controlled evolution.

Useful techniques include:

* Modular boundaries.
* Automated architecture tests.
* Continuous integration.
* Incremental refactoring.
* Fitness functions.
* Technology evaluation.
* Architecture decision records.

An architecture fitness function is an automated or repeatable check that verifies an architectural property.

For example, a test can prevent domain modules from importing infrastructure modules.

# 🗁 Architecture Decision Records

Architecture Decision Records (ADRs) document important architectural decisions.

A typical ADR includes:

* Title.
* Status.
* Context.
* Decision.
* Consequences.
* Alternatives considered.

Example:

```markdown
# Use PostgreSQL for Transactional Data

## Status

Accepted

## Context

The application requires relational data,
transaction support, and complex queries.

## Decision

Use PostgreSQL as the primary transactional database.

## Consequences

- Strong relational integrity.
- Mature transaction support.
- SQL-based reporting.
- Database operations require PostgreSQL expertise.
```

ADRs preserve the reasoning behind decisions and help future developers understand why a particular architecture was selected.

# 🗁 Architecture Trade-Offs

Architecture decisions usually involve competing quality attributes.

| Decision | Potential benefit | Potential cost |
|---|---|---|
| Microservices | Independent deployment | Operational complexity |
| Caching | Lower read latency | Invalidation complexity |
| Event-driven processing | Loose temporal coupling | Eventual consistency |
| Strong abstraction | Replaceability | Additional indirection |
| Replication | Read availability | Data consistency complexity |
| Strict modularity | Better boundaries | More coordination |
| Distributed transactions | Cross-service coordination | Operational complexity |

A principle should not be applied blindly. Its value depends on the actual problem being solved.

# 🗁 Architecture Quality Attributes

Architecture principles support several important system qualities.

| Quality attribute | Meaning | Common strategies |
|---|---|---|
| Maintainability | Ease of modification | Modularity, cohesion |
| Scalability | Ability to handle growth | Horizontal scaling, caching |
| Reliability | Correct operation over time | Redundancy, recovery |
| Availability | Accessibility when needed | Failover, health checks |
| Security | Protection against threats | Least privilege, encryption |
| Performance | Efficient resource usage | Optimization, caching |
| Testability | Ease of verifying behavior | Dependency inversion, isolation |
| Flexibility | Ease of adapting to change | Abstraction, modularity |
| Interoperability | Ability to work with other systems | Stable contracts, standards |
| Observability | Ability to understand system behavior | Logs, metrics, traces |

# 🗁 Architecture Principles in Practice

Consider an e-commerce application.

The architecture team needs to support:

* User authentication.
* Product browsing.
* Order creation.
* Payment processing.
* Inventory management.
* Notifications.
* Reporting.

The team can apply principles as follows:

| Requirement | Applied principle |
|---|---|
| Separate order and payment responsibilities | Separation of concerns |
| Replace payment providers | Abstraction and dependency inversion |
| Protect order state transitions | Encapsulation |
| Prevent duplicated payment processing | Idempotency |
| Handle external payment failures | Design for failure |
| Add more product service instances | Horizontal scalability |
| Introduce a new notification channel | Open-closed principle |
| Keep module internals private | Information hiding |
| Track production errors | Observability |
| Document database selection | Architecture decision records |

These principles help guide implementation decisions without prescribing one specific architectural pattern.

# 🗁 Common Architecture Anti-Patterns

**God Object**

One class or module handles too many unrelated responsibilities.

**Big Ball of Mud**

The system has unclear boundaries and uncontrolled dependencies.

**Distributed Monolith**

Services are deployed separately but remain tightly coupled through synchronous dependencies and coordinated changes.

**Premature Optimization**

Complex performance optimizations are introduced before actual bottlenecks are understood.

**Premature Abstraction**

Generic frameworks and abstractions are created before there is a meaningful need.

**Shared Database Coupling**

Independent modules directly manipulate each other's tables, making changes risky and boundaries unclear.

**Golden Hammer**

A familiar technology or architecture is used for every problem, regardless of suitability.

# 🗁 Architecture Review Checklist

* [ ] Are module responsibilities clearly defined?
* [ ] Is coupling minimized?
* [ ] Is cohesion high?
* [ ] Are business rules protected?
* [ ] Are dependencies pointing in the intended direction?
* [ ] Are interfaces appropriately scoped?
* [ ] Are external integrations isolated?
* [ ] Are failure scenarios considered?
* [ ] Are security controls designed into the system?
* [ ] Are performance requirements measurable?
* [ ] Is the system observable?
* [ ] Are deployment and recovery strategies defined?
* [ ] Are architectural decisions documented?
* [ ] Can the system evolve without widespread changes?

# 🗁 Knowledge Check

1. What is Separation of Concerns?
2. What does the Single Responsibility Principle describe?
3. What is the difference between coupling and cohesion?
4. Why is Dependency Inversion important?
5. How does encapsulation protect business invariants?
6. What is the difference between DRY and YAGNI?
7. What does the Open-Closed Principle encourage?
8. Why is composition often preferred over inheritance?
9. What is an architecture fitness function?
10. What information should an Architecture Decision Record contain?
11. Why should distributed systems be designed for failure?
12. What are the three commonly discussed pillars of observability?

# 🗁 Practical Exercises

**Exercise: Refactor a Tightly Coupled Application**

Create a small application where controllers directly access database implementations and contain business logic.

Refactor it by applying:

* Separation of concerns.
* Single responsibility.
* Dependency inversion.
* Encapsulation.
* Repository abstractions.

Compare the original and refactored designs.

**Exercise: Design an Architecture Review**

Design an architecture for an e-commerce application.

Document:

* Functional requirements.
* Non-functional requirements.
* Module boundaries.
* Data ownership.
* Security requirements.
* Failure scenarios.
* Scalability strategy.
* Observability strategy.

Explain which principles influenced each major decision.

**Exercise: Create Architecture Decision Records**

Write ADRs for these decisions:

* Selecting a relational database.
* Choosing a modular monolith over microservices.
* Introducing Redis caching.
* Using asynchronous event processing.
* Selecting an authentication strategy.

For each decision, document alternatives and trade-offs.

**Exercise: Implement Architecture Fitness Tests**

Create automated tests that verify:

* Domain modules cannot import infrastructure modules.
* Modules access other modules through public interfaces.
* Shared dependencies follow agreed conventions.
* Architectural boundaries remain consistent.

# 🗁 Summary

Software architecture principles provide the foundation for designing maintainable, secure, scalable, and reliable systems.

Important principles include separation of concerns, single responsibility, loose coupling, high cohesion, abstraction, encapsulation, dependency inversion, modularity, simplicity, and designing for failure.

Principles such as DRY, KISS, YAGNI, and the SOLID principles help guide implementation decisions.

Effective architecture is not about applying every principle everywhere. It is about understanding the problem, identifying relevant quality attributes, evaluating trade-offs, and selecting an appropriate design.
