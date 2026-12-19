# Architecture Fundamentals

Architecture fundamentals provide the concepts, terminology, and principles needed to understand how software systems are structured and organized.

Software architecture describes the high-level organization of a system, including its components, their responsibilities, interactions, dependencies, and deployment boundaries.

It provides a foundation for making decisions that affect the entire software lifecycle, from initial development to production operation and long-term maintenance.

Understanding architecture fundamentals is essential before studying specific architectural styles such as layered architecture, hexagonal architecture, clean architecture, onion architecture, and event-driven architecture.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What software architecture represents.
* The difference between architecture and detailed design.
* Architectural components, connectors, and interfaces.
* Modules, layers, services, and boundaries.
* Coupling, cohesion, abstraction, and encapsulation.
* Architectural views and viewpoints.
* Architectural drivers and quality attributes.
* Architectural decisions and trade-offs.
* How architecture evolves over time.

# 🗁 What Is Software Architecture?

Software architecture is the fundamental organization of a software system, represented by its components, relationships, environment, and governing design principles.

It describes how a system is divided into parts and how those parts collaborate to deliver business capabilities.

Consider an e-commerce application.

Its major responsibilities might include:

* User authentication.
* Product catalog management.
* Shopping cart management.
* Order processing.
* Payment processing.
* Inventory management.
* Notifications.

Architecture determines how these responsibilities are organized, how they communicate, and how their dependencies are controlled.

### 🖆 Architecture Example

```mermaid
flowchart TD
    A["E-Commerce Application"] --> B["Presentation"]
    A --> C["Application"]
    A --> D["Domain"]
    A --> E["Infrastructure"]

    B --> F["Web Interface"]
    C --> G["Use Cases"]
    D --> H["Business Rules"]
    E --> I["Database and External Services"]
```

The diagram represents one possible logical organization. It does not prescribe a specific programming language, framework, or deployment platform.

### 🖆 Architecture as a Blueprint

A building blueprint defines the structure, responsibilities, and relationships of physical elements.

Software architecture serves a similar purpose by defining:

* System structure.
* Component responsibilities.
* Communication paths.
* Dependency rules.
* Data ownership.
* Deployment boundaries.
* Quality attribute strategies.

Unlike a physical blueprint, software architecture can evolve continuously as requirements and operating conditions change.

# 🗁 Architecture vs Detailed Design

Architecture and detailed design are related activities, but they operate at different levels.

| Aspect | Architecture | Detailed Design |
|---|---|---|
| Abstraction | High-level | Low-level |
| Focus | System structure | Implementation details |
| Scope | Whole system or major subsystems | Classes, methods, functions |
| Decisions | Architectural styles and boundaries | Algorithms and data structures |
| Examples | Layered architecture | Repository implementation |
| Impact | Often system-wide | Usually localized |

### 🖆 Architecture Example

A system uses:

* A React frontend.
* A Node.js backend.
* PostgreSQL for persistent storage.
* Redis for caching.
* A message broker for asynchronous processing.

These decisions describe important aspects of the architecture.

### 🖆 Detailed Design Example

The order module contains:

* `OrderController`.
* `CreateOrderUseCase`.
* `OrderRepository`.
* `OrderValidator`.
* `OrderStatus`.

The implementation of these classes and their methods belongs to detailed design.

### 🖆 Relationship Between Architecture and Design

```mermaid
flowchart TD
    A["Business Requirements"] --> B["Software Architecture"]
    B --> C["Architectural Components"]
    C --> D["Detailed Software Design"]
    D --> E["Implementation"]
    E --> F["Testing"]
    F --> G["Deployment"]
```

Architecture provides structural direction, while detailed design explains how individual parts are implemented.

# 🗁 Architectural Elements

Software architecture can be understood through several fundamental elements.

### 🖆 Components

A component is an identifiable unit of software that performs a specific responsibility.

Examples:

* Authentication service.
* Payment module.
* Product catalog.
* Notification worker.
* Reporting subsystem.

Components may exist at different levels of abstraction.

A component could represent a small module inside a monolith or an independently deployable service in a distributed system.

### 🖆 Connectors

Connectors describe how components communicate or interact.

Examples:

* Function calls.
* HTTP requests.
* REST APIs.
* Message queues.
* Event streams.
* Database connections.
* Remote procedure calls.

### 🖆 Interfaces

An interface defines the contract through which a component exposes functionality.

For example, an order service might expose:

```typescript
interface OrderService {
  createOrder(input: CreateOrderInput): Promise<Order>;
  getOrderById(id: string): Promise<Order | null>;
  cancelOrder(id: string): Promise<void>;
}
```

The interface describes available operations without requiring consumers to understand the internal implementation.

### 🖆 Dependencies

A dependency exists when one component requires another component to provide functionality or data.

For example:

```text
OrderService
    |
    v
PaymentGateway
```

The order service depends on a payment gateway abstraction or implementation.

Uncontrolled dependencies can create tight coupling and make components difficult to modify independently.

### 🖆 Data Stores

Data stores maintain information required by the system.

Examples:

* Relational databases.
* Document databases.
* Key-value stores.
* Object storage.
* Search indexes.
* Distributed caches.

Architecture should define which components own data and how other components access it.

# 🗁 Architectural Structure

Software can be organized using different structural concepts.

### 🖆 Modules

A module groups related functionality behind a defined boundary.

Example:

```text
src/
├── auth/
├── users/
├── products/
├── orders/
├── payments/
└── notifications/
```

Modules are commonly used to organize code within an application.

### 🖆 Layers

A layer groups responsibilities according to their role in the application.

For example:

```text
Presentation Layer
Application Layer
Domain Layer
Infrastructure Layer
```

Layers commonly establish rules about which parts of the system may depend on other parts.

### 🖆 Services

A service is a software unit that provides a capability through an interface.

Services may be:

* Internal application services.
* Domain services.
* Application services.
* Independently deployed network services.

The term *service* does not automatically mean microservice.

### 🖆 Subsystems

A subsystem is a larger logical section of a system that contains related components.

For example, an e-commerce platform may contain:

* Customer management subsystem.
* Catalog subsystem.
* Order management subsystem.
* Payment subsystem.
* Inventory subsystem.

### 🖆 Deployment Units

A deployment unit is a package that can be deployed to an execution environment.

Examples:

* Web application container.
* Backend application container.
* Background worker.
* Serverless function.
* Database instance.

Logical components and deployment units are not necessarily the same thing.

Multiple logical components may run in one deployment unit, while a single logical capability may be distributed across multiple deployment units.

# 🗁 Architectural Boundaries

Boundaries define where responsibilities, dependencies, and access rules change.

Clear boundaries help prevent unrelated parts of a system from becoming tightly coupled.

### 🖆 Module Boundary

Separates one module's implementation from other modules.

Example:

```text
orders/
├── application/
├── domain/
├── infrastructure/
└── index.ts
```

Other modules should interact with the order module through its intended public interface rather than importing arbitrary internal files.

### 🖆 Service Boundary

Separates independently managed services.

A service boundary often establishes:

* API contracts.
* Data ownership.
* Deployment responsibility.
* Failure isolation.
* Security policies.

### 🖆 Trust Boundary

Separates environments with different security assumptions.

Examples:

* Public internet and private network.
* Browser and backend.
* Application and database.
* Internal infrastructure and external provider.

### 🖆 Data Boundary

Defines which component owns particular data and which access methods are permitted.

For example, the order service may own order records, while the inventory service owns stock quantities.

Other components should access these capabilities through defined contracts rather than directly modifying another service's database.

### 🖆 Boundary Example

```mermaid
flowchart TD
    A["Customer Application"] --> B["API Boundary"]

    subgraph Backend["Backend System"]
        B --> C["Order Module"]
        B --> D["Catalog Module"]
        B --> E["Payment Module"]
    end

    C --> F[("Order Data")]
    D --> G[("Product Data")]
    E --> H["External Payment Provider"]
```

# 🗁 Coupling and Cohesion

Coupling and cohesion are fundamental concepts used to evaluate software structure.

### 🖆 Coupling

Coupling measures the degree of dependency between software components.

High coupling means components depend heavily on each other's implementation or internal behavior.

Low coupling means components interact through limited, well-defined contracts.

### 🖆 High Coupling Example

```typescript
class OrderService {
  private payment = new StripePaymentGateway();
  private database = new PostgresDatabase();

  async createOrder(data: OrderInput) {
    await this.database.insert(data);
    await this.payment.charge(data.total);
  }
}
```

The order service directly creates concrete infrastructure dependencies.

This makes testing and replacing those dependencies more difficult.

### 🖆 Lower Coupling Example

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<void>;
}

interface OrderRepository {
  save(order: Order): Promise<void>;
}

class OrderService {
  constructor(
    private readonly payments: PaymentGateway,
    private readonly orders: OrderRepository
  ) {}

  async createOrder(order: Order) {
    await this.orders.save(order);
    await this.payments.charge(order.total);
  }
}
```

The service depends on abstractions rather than specific infrastructure implementations.

This improves flexibility and testability.

### 🖆 Cohesion

Cohesion measures how closely related the responsibilities within a component are.

High cohesion means a component focuses on a well-defined purpose.

Low cohesion means unrelated responsibilities are grouped together.

### 🖆 Low Cohesion Example

```typescript
class ApplicationManager {
  createUser() {}
  processPayment() {}
  generateInvoice() {}
  sendEmail() {}
  generateSalesReport() {}
}
```

The class contains unrelated responsibilities.

### 🖆 Higher Cohesion Example

```text
UserService
PaymentService
InvoiceService
NotificationService
ReportingService
```

Each component focuses on a more specific responsibility.

### 🖆 Coupling and Cohesion Comparison

| Property | Preferred Direction | Benefit |
|---|---|---|
| Coupling | Low | Easier independent changes |
| Cohesion | High | Clearer responsibilities |
| Dependencies | Explicit | Easier to understand |
| Interfaces | Stable | Reduced implementation exposure |
| Modules | Focused | Better maintainability |

# 🗁 Abstraction and Encapsulation

These concepts help manage complexity and protect implementation details.

### 🖆 Abstraction

Abstraction exposes essential behavior while hiding unnecessary implementation details.

Example:

```typescript
interface NotificationSender {
  send(message: string, recipient: string): Promise<void>;
}
```

Consumers can send notifications without knowing whether the implementation uses email, SMS, or another delivery mechanism.

### 🖆 Encapsulation

Encapsulation protects internal state and implementation details behind controlled interfaces.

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

  getBalance(): number {
    return this.balance;
  }
}
```

The internal balance cannot be modified directly by external consumers.

### 🖆 Difference

| Concept | Main Purpose |
|---|---|
| Abstraction | Hide unnecessary complexity |
| Encapsulation | Protect internal state and implementation |
| Interface | Define an interaction contract |
| Implementation | Provide the actual behavior |

# 🗁 Architectural Drivers

Architectural drivers are the requirements and constraints that significantly influence architecture.

They help determine which architectural decisions matter most.

### 🖆 Functional Drivers

Functional requirements describe system capabilities.

Examples:

* Customers can place orders.
* Administrators can manage products.
* Users can reset passwords.
* The system can generate reports.

### 🖆 Quality Attribute Drivers

Quality attributes influence how the system must operate.

Examples:

* Low latency.
* High availability.
* Strong security.
* High throughput.
* Maintainability.
* Fault tolerance.

### 🖆 Constraints

Constraints limit available choices.

Examples:

* Required programming language.
* Existing database platform.
* Infrastructure budget.
* Compliance obligations.
* Team expertise.
* Delivery deadline.

### 🖆 Architectural Driver Relationship

```mermaid
flowchart TD
    A["Business Goals"] --> B["Functional Requirements"]
    A --> C["Quality Attributes"]
    A --> D["Constraints"]

    B --> E["Architectural Drivers"]
    C --> E
    D --> E

    E --> F["Architectural Decisions"]
    F --> G["System Structure"]
```

# 🗁 Quality Attributes

Quality attributes describe the properties that determine how effectively a system performs.

### 🖆 Performance

Performance concerns how quickly and efficiently a system processes operations.

Common measurements:

* Response time.
* Throughput.
* CPU utilization.
* Memory utilization.
* Database query latency.

### 🖆 Scalability

Scalability describes the ability to accommodate increasing workload.

Common approaches:

* Horizontal scaling.
* Vertical scaling.
* Caching.
* Database replication.
* Partitioning.
* Load balancing.

### 🖆 Availability

Availability measures whether a system is accessible when needed.

It is commonly expressed as a percentage over a defined period.

### 🖆 Reliability

Reliability concerns the system's ability to perform correctly over time.

It includes failure detection, recovery, and prevention of incorrect operations.

### 🖆 Security

Security protects systems and data from unauthorized access, modification, disclosure, or disruption.

### 🖆 Maintainability

Maintainability measures how easily software can be understood, modified, tested, and repaired.

### 🖆 Testability

Testability concerns how easily system behavior can be verified.

Well-defined interfaces and controlled dependencies often improve testability.

### 🖆 Interoperability

Interoperability is the ability of systems to exchange information and work together.

### 🖆 Portability

Portability describes how easily software can operate in different environments.

### 🖆 Observability

Observability is the ability to infer internal system behavior from available outputs such as logs, metrics, and traces.

# 🗁 Architectural Views and Viewpoints

A single diagram cannot communicate every architectural concern.

Architecture is therefore represented through multiple views.

A view presents a particular aspect of the system.

A viewpoint defines the conventions and concerns used to create and interpret a view.

### 🖆 Context View

Shows the system, external users, and external dependencies.

```mermaid
flowchart LR
    A["Customer"] --> B["E-Commerce System"]
    C["Administrator"] --> B
    B --> D["Payment Provider"]
    B --> E["Email Provider"]
```

### 🖆 Container View

Shows major executable applications and data stores.

```mermaid
flowchart TD
    A["Web Browser"] --> B["Frontend Application"]
    B --> C["Backend API"]
    C --> D[("PostgreSQL")]
    C --> E[("Redis")]
    C --> F["Message Broker"]
    F --> G["Background Worker"]
```

### 🖆 Component View

Shows the internal organization of a particular application or container.

```mermaid
flowchart TD
    A["Order Application"] --> B["Order Controller"]
    B --> C["Create Order Use Case"]
    C --> D["Order Domain"]
    C --> E["Order Repository"]
    C --> F["Payment Gateway"]
```

### 🖆 Deployment View

Shows where software components execute.

```mermaid
flowchart TD
    A["Internet"] --> B["Load Balancer"]

    B --> C["Application Node 1"]
    B --> D["Application Node 2"]

    C --> E[("Database Cluster")]
    D --> E
```

### 🖆 Data Flow View

Shows how information moves through a system.

```mermaid
flowchart LR
    A["Client Request"] --> B["API"]
    B --> C["Business Logic"]
    C --> D["Database"]
    D --> C
    C --> E["Response"]
    E --> A
```

### 🖆 Selecting Views

Choose views according to the audience and architectural questions.

| Audience | Useful Views |
|---|---|
| Business stakeholders | Context |
| Developers | Component and code |
| System architects | Context, container, component |
| Operations engineers | Deployment and runtime |
| Database engineers | Data model and data flow |
| Security engineers | Trust boundaries and security |

# 🗁 Architectural Decisions

Architectural decisions establish important rules and choices about system structure.

### 🖆 Examples

* Use a modular monolith rather than microservices.
* Use PostgreSQL as the transactional database.
* Use Redis for selected caching workloads.
* Use asynchronous events for notification processing.
* Separate payment processing from order management.
* Use object storage for uploaded files.

### 🖆 Decision Evaluation

Each decision should consider:

* Requirements.
* Alternatives.
* Benefits.
* Drawbacks.
* Risks.
* Implementation cost.
* Operational complexity.
* Long-term consequences.

### 🖆 Decision Trade-Off Example

Consider choosing between a monolithic architecture and microservices.

| Consideration | Monolith | Microservices |
|---|---|---|
| Initial complexity | Lower | Higher |
| Deployment | Usually unified | Independent services |
| Communication | Often in-process | Network-based |
| Scaling | Usually application-level | Can be service-specific |
| Data management | Often centralized | Distributed ownership is common |
| Operations | Simpler initially | More demanding |
| Team organization | Often centralized | Can support independent teams |

The correct choice depends on business needs, team structure, workload, and operational maturity.

# 🗁 Architecture Evolution

Software architecture changes as systems grow and requirements evolve.

Architecture should support change without introducing unnecessary complexity too early.

### 🖆 Evolutionary Architecture

Evolutionary architecture treats architectural change as an expected part of software development.

Examples:

* Extracting a module from a monolith.
* Introducing caching after measuring database pressure.
* Replacing a third-party integration.
* Moving background processing into workers.
* Separating a high-demand capability into an independent service.

### 🖆 Architectural Fitness Functions

An architectural fitness function is an automated or repeatable check that evaluates whether an architecture continues to satisfy an important property.

Examples:

* Detect forbidden module dependencies.
* Ensure domain modules do not import infrastructure implementations.
* Verify API compatibility.
* Enforce code coverage thresholds for critical modules.
* Detect circular dependencies.
* Check deployment security policies.

### 🖆 Architecture Governance

Architecture governance ensures that important design decisions and architectural standards remain consistent.

It may include:

* Architecture reviews.
* ADR reviews.
* Dependency rules.
* Security standards.
* API standards.
* Deployment standards.
* Automated architecture tests.

# 🗁 Common Architectural Anti-Patterns

An architectural anti-pattern is a recurring structural approach that produces undesirable consequences.

### 🖆 Big Ball of Mud

A system without clear boundaries, structure, or consistent design rules.

Consequences:

* High coupling.
* Difficult maintenance.
* Unpredictable changes.
* Poor testability.

### 🖆 God Component

A single component owns too many unrelated responsibilities.

Consequences:

* Low cohesion.
* Difficult testing.
* Increased change risk.

### 🖆 Circular Dependencies

Two or more components depend on each other in a cycle.

```mermaid
flowchart LR
    A["Module A"] --> B["Module B"]
    B --> C["Module C"]
    C --> A
```

Circular dependencies make independent modification and testing difficult.

### 🖆 Distributed Monolith

An application is split into multiple network services but retains strong runtime and deployment dependencies.

Consequences:

* Coordinated releases.
* Fragile integrations.
* Increased network failure exposure.
* Limited independent scalability.

### 🖆 Golden Hammer

A team applies one familiar technology or architectural pattern to every problem, regardless of suitability.

### 🖆 Premature Optimization

The architecture introduces complex optimization mechanisms before actual requirements or measurements justify them.

# 🗁 Practical Example: Architecture Fundamentals in an E-Commerce Application

Consider a small online store.

### 🖆 Business Capabilities

* Customer management.
* Product catalog.
* Cart management.
* Order processing.
* Payment processing.
* Notifications.

### 🖆 Component Organization

```text
src/
├── modules/
│   ├── customers/
│   │   ├── application/
│   │   ├── domain/
│   │   └── infrastructure/
│   ├── products/
│   │   ├── application/
│   │   ├── domain/
│   │   └── infrastructure/
│   ├── orders/
│   │   ├── application/
│   │   ├── domain/
│   │   └── infrastructure/
│   ├── payments/
│   │   ├── application/
│   │   ├── domain/
│   │   └── infrastructure/
│   └── notifications/
│       ├── application/
│       ├── domain/
│       └── infrastructure/
├── shared/
│   ├── contracts/
│   └── utilities/
└── main.ts
```

### 🖆 Architectural Responsibilities

| Module | Responsibility |
|---|---|
| Customers | Customer profiles and account management |
| Products | Product catalog and product information |
| Orders | Order lifecycle and business rules |
| Payments | Payment operations and provider integration |
| Notifications | Email and other notification delivery |

### 🖆 Design Principles Applied

* Each module has a focused responsibility.
* Module internals are hidden behind public interfaces.
* Business logic is separated from infrastructure.
* Dependencies are explicit.
* Modules communicate through defined contracts.
* External integrations are isolated.
* Architecture can evolve as requirements grow.

This structure can be implemented as a modular monolith without introducing independently deployed services prematurely.

# 🗁 Architecture Review Checklist

### 🖆 Structure

* [ ] Are major components clearly identified?
* [ ] Does each component have a defined responsibility?
* [ ] Are module boundaries explicit?
* [ ] Are dependencies understandable?
* [ ] Are circular dependencies avoided?

### 🖆 Quality Attributes

* [ ] Are performance expectations documented?
* [ ] Is scalability considered?
* [ ] Are availability and reliability addressed?
* [ ] Are security boundaries identified?
* [ ] Is maintainability considered?

### 🖆 Interfaces and Data

* [ ] Are interfaces clearly defined?
* [ ] Are dependencies controlled?
* [ ] Is data ownership clear?
* [ ] Are communication patterns appropriate?
* [ ] Are external integrations isolated?

### 🖆 Documentation

* [ ] Are architecture views available?
* [ ] Are important decisions recorded?
* [ ] Are constraints and assumptions documented?
* [ ] Are architectural trade-offs explained?
* [ ] Are diagrams maintained?

# 🗁 Summary

Architecture fundamentals provide the conceptual foundation for organizing software systems.

The most important concepts include:

* Components, connectors, and interfaces.
* Modules, layers, services, and subsystems.
* Architectural and trust boundaries.
* Coupling and cohesion.
* Abstraction and encapsulation.
* Architectural drivers.
* Quality attributes.
* Architectural views and viewpoints.
* Architecture Decision Records.
* Architectural evolution and governance.
* Common architectural anti-patterns.

A good architecture establishes clear responsibilities, controlled dependencies, and explicit boundaries while balancing quality attributes and implementation complexity.

The next document explores how these concepts are applied through layered architecture.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is software architecture?
2. How does architecture differ from detailed software design?
3. What are the main architectural elements?
4. What is the difference between a component and a connector?
5. Why are interfaces important?
6. What is the difference between a module and a deployment unit?
7. What is a trust boundary?
8. What is the relationship between coupling and cohesion?
9. How do abstraction and encapsulation differ?
10. What are architectural drivers?
11. Why are multiple architectural views necessary?
12. What is an Architecture Decision Record?
13. What is an architectural fitness function?
14. What is a distributed monolith?
15. Why should architecture evolve over time?

### 🖆 Practical Exercises

**Exercise: Analyze an Existing Application**

Choose an application you have developed or used.

Identify:

* Major components.
* Module boundaries.
* Interfaces.
* Dependencies.
* Data stores.
* External integrations.
* Quality attributes.

Draw context, component, and deployment diagrams using Mermaid.

**Exercise: Evaluate Coupling and Cohesion**

Create a small application module containing several unrelated responsibilities.

Then reorganize it into focused modules.

Compare:

* Dependency structure.
* Testing complexity.
* Code readability.
* Change impact.

**Exercise: Create Architecture Decision Records**

Write three ADRs for an application of your choice.

Include:

* One architecture style decision.
* One database selection decision.
* One communication pattern decision.

Explain the alternatives and consequences of each choice.

### 🖆 Practical Assignment

Design the fundamental architecture of an online bookstore.

Include:

* System context.
* Major components.
* Module organization.
* Component responsibilities.
* Interfaces and dependencies.
* Data ownership.
* Architectural drivers.
* Quality attribute requirements.
* Architecture views.
* Three Architecture Decision Records.

Use Mermaid for every diagram and justify each major structural decision.
