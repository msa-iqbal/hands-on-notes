# System Design Fundamentals

System design is the discipline of defining the architecture, components, interfaces, data structures, and communication mechanisms required to build a software system that satisfies specific requirements.

It transforms a problem statement into a technical blueprint that developers and architects can use to implement, deploy, operate, and maintain a system.

System design is not limited to choosing technologies. It involves understanding requirements, identifying constraints, evaluating alternatives, and making engineering decisions that balance performance, scalability, reliability, security, maintainability, and cost.

# 🗁 Understanding System Design

A software system consists of multiple elements that cooperate to provide functionality.

These elements may include:

* Clients and user interfaces.
* APIs and application services.
* Databases and storage systems.
* Caches.
* Message queues and event brokers.
* Background workers.
* External services.
* Infrastructure and networking.
* Monitoring and logging systems.

System design defines how these elements are organized and how they interact.

### 🖆 A Simple Example

Consider an online shopping application.

A customer wants to browse products, add items to a cart, place an order, and complete a payment.

The system needs to coordinate several responsibilities:

1. Authenticate the customer.
2. Retrieve product information.
3. Manage shopping cart data.
4. Validate product availability.
5. Create an order.
6. Process payment.
7. Update inventory.
8. Send an order confirmation.

Each responsibility may belong to a separate component or module.

The system design determines how these responsibilities are divided, how data moves between them, and what happens when an operation fails.

### 🖆 System Design as a Technical Blueprint

A system design document commonly describes:

* Problem definition.
* Functional requirements.
* Non-functional requirements.
* System constraints.
* Capacity estimates.
* Architecture diagrams.
* Component responsibilities.
* API contracts.
* Database schemas.
* Data flow.
* Security controls.
* Failure handling.
* Deployment considerations.
* Architectural trade-offs.

The document does not necessarily specify every implementation detail. Its purpose is to establish a clear technical direction.

# 🗁 Levels of System Design

System design can be approached at different levels of abstraction.

### 🖆 High-Level Design

High-Level Design (HLD) describes the overall architecture and major components of a system.

It focuses on:

* Architectural style.
* Major services and modules.
* System boundaries.
* Communication mechanisms.
* Database selection.
* Infrastructure.
* External integrations.
* Data flow between components.

Example:

```mermaid
flowchart TD
    A["Web Application"] --> B["Load Balancer"]
    B --> C["API Gateway"]
    C --> D["User Service"]
    C --> E["Product Service"]
    C --> F["Order Service"]
    D --> G[("User Database")]
    E --> H[("Product Database")]
    F --> I[("Order Database")]
    F --> J["Message Queue"]
    J --> K["Notification Worker"]
```

This diagram communicates the major building blocks without describing their internal implementation.

### 🖆 Low-Level Design

Low-Level Design (LLD) describes the internal structure and behavior of individual components.

It focuses on:

* Classes and objects.
* Interfaces.
* Methods and functions.
* Database tables and relationships.
* Design patterns.
* Validation rules.
* Internal algorithms.
* Error handling.
* Module dependencies.

For example, an order service may contain:

```mermaid
classDiagram
    class OrderController {
        +createOrder(request)
        +getOrder(orderId)
    }

    class OrderService {
        +createOrder(data)
        +calculateTotal(items)
        +cancelOrder(orderId)
    }

    class OrderRepository {
        +save(order)
        +findById(orderId)
        +update(order)
    }

    class Order {
        +id
        +customerId
        +status
        +totalAmount
    }

    OrderController --> OrderService
    OrderService --> OrderRepository
    OrderRepository --> Order
```

HLD establishes the overall structure, while LLD explains how individual components are internally organized.

### 🖆 HLD vs LLD

| Aspect | HLD | LLD |
|---|---|---|
| Abstraction | High | Low |
| Focus | Overall architecture | Internal implementation |
| Components | Services and subsystems | Classes, methods, modules |
| Database | Database selection and ownership | Tables, indexes, relationships |
| Communication | Service interactions | Interfaces and method calls |
| Audience | Architects and technical leads | Developers and implementation teams |
| Output | Architecture diagrams | Class diagrams and detailed specifications |

# 🗁 Core Principles of System Design

Good system design follows principles that help control complexity and improve system quality.

### 🖆 Separation of Concerns

Each component should have a clearly defined responsibility.

For example:

* Authentication handles identity verification.
* Payment handles payment operations.
* Inventory manages stock quantities.
* Notification handles message delivery.

Separating responsibilities makes components easier to understand, test, and maintain.

### 🖆 High Cohesion

A component should contain functionality that belongs together.

An order service should manage order-related operations rather than becoming responsible for unrelated user authentication and email delivery logic.

### 🖆 Low Coupling

Components should minimize unnecessary dependencies on one another.

Low coupling allows one component to change without forcing extensive changes throughout the system.

### 🖆 Abstraction

Expose necessary functionality while hiding unnecessary internal implementation details.

For example, a payment interface can expose a `charge()` operation without requiring the order service to understand the payment provider's internal implementation.

### 🖆 Modularity

Divide a complex system into smaller, understandable, and independently manageable modules.

Modularity improves development organization, testing, reuse, and maintenance.

### 🖆 Simplicity

Choose the simplest design that satisfies the actual requirements.

Unnecessary abstractions, distributed components, and infrastructure increase operational complexity.

### 🖆 Extensibility

Design components so that new capabilities can be introduced without requiring extensive modifications to existing functionality.

Extensibility should be balanced against the cost of speculative generalization.

# 🗁 Important System Design Quality Attributes

Quality attributes describe how well a system performs its responsibilities.

### 🖆 Scalability

Scalability is the ability to handle increasing workload by adding or improving resources.

Two common approaches are:

**Vertical scaling:** Increase the resources of an existing machine.

**Horizontal scaling:** Add more machines or instances to distribute workload.

```mermaid
flowchart TD
    A["Application Workload"] --> B["Scaling Strategy"]
    B --> C["Vertical Scaling"]
    B --> D["Horizontal Scaling"]
    C --> E["Increase CPU and RAM"]
    D --> F["Add More Instances"]
```

### 🖆 Availability

Availability measures the proportion of time a system is operational and accessible.

A commonly used formula is:

$$
Availability = \frac{Uptime}{Uptime + Downtime} \times 100
$$

For example, a service with 99.9% availability has approximately 8 hours and 46 minutes of allowable downtime in a 365-day year.

### 🖆 Reliability

Reliability is the ability of a system to perform correctly over time.

It involves:

* Fault detection.
* Error handling.
* Recovery mechanisms.
* Data integrity.
* Redundant components.
* Failure isolation.

### 🖆 Performance

Performance describes how efficiently a system processes requests and operations.

Important metrics include:

* Latency.
* Throughput.
* Response time.
* CPU utilization.
* Memory consumption.
* Database execution time.

### 🖆 Maintainability

Maintainability measures how easily a system can be understood, modified, tested, and operated.

Clear module boundaries, documentation, automated tests, and consistent conventions improve maintainability.

### 🖆 Security

Security protects system resources and information against unauthorized access, modification, disclosure, and disruption.

Important mechanisms include:

* Authentication.
* Authorization.
* Encryption.
* Input validation.
* Secure communication.
* Audit logging.
* Secrets management.

### 🖆 Fault Tolerance

Fault tolerance is the ability of a system to continue providing acceptable functionality when one or more components fail.

It can involve:

* Replication.
* Redundancy.
* Failover.
* Retries.
* Circuit breakers.
* Graceful degradation.

# 🗁 System Design Constraints

A system cannot be designed independently of its operating environment.

Constraints influence which solutions are practical.

### 🖆 Technical Constraints

Examples:

* Existing technology stack.
* Database compatibility.
* Infrastructure limitations.
* Network architecture.
* Integration requirements.
* Legacy system dependencies.

### 🖆 Business Constraints

Examples:

* Budget.
* Delivery deadlines.
* Expected business growth.
* Product requirements.
* Regulatory obligations.
* Availability commitments.

### 🖆 Operational Constraints

Examples:

* Team expertise.
* Deployment capabilities.
* Monitoring infrastructure.
* Incident response procedures.
* Maintenance capacity.
* Infrastructure ownership.

### 🖆 Data Constraints

Examples:

* Data volume.
* Data sensitivity.
* Data retention.
* Consistency requirements.
* Geographic data residency.
* Backup and recovery requirements.

A technically sophisticated architecture may still be a poor solution if the organization cannot operate it effectively.

# 🗁 System Design Components and Responsibilities

A system design identifies the major components required to deliver functionality.

| Component | Primary Responsibility |
|---|---|
| Client | Initiates requests and presents results |
| Load balancer | Distributes incoming traffic |
| API gateway | Routes and governs API requests |
| Application service | Implements business operations |
| Database | Persists structured or semi-structured data |
| Cache | Stores frequently accessed data |
| Message broker | Transfers messages between components |
| Background worker | Processes asynchronous tasks |
| Object storage | Stores files and large binary objects |
| Monitoring system | Collects operational information |

### 🖆 Component Interaction

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["API Gateway"]
    C --> D["Application Service"]
    D --> E[("Database")]
    D --> F["Cache"]
    D --> G["Message Broker"]
    G --> H["Background Worker"]
    H --> I["External Service"]
    D --> J["Monitoring"]
    H --> J
```

The exact components depend on the application's requirements. A small application may not need a dedicated API gateway, message broker, or distributed cache.

# 🗁 Communication Models

Components communicate through different interaction models.

### 🖆 Request-Response

One component sends a request and waits for a response.

Common technologies include:

* HTTP.
* REST.
* GraphQL.
* gRPC.
* RPC.

This model is suitable when the caller needs an immediate result.

### 🖆 Message-Based Communication

One component publishes a message that another component processes.

Common technologies include:

* RabbitMQ.
* Apache Kafka.
* Amazon SQS.
* Redis Streams.

This model supports asynchronous workflows and reduces direct runtime dependencies between components.

### 🖆 Event-Driven Communication

Components publish and subscribe to events representing changes in system state.

For example:

* `OrderCreated`
* `PaymentCompleted`
* `InventoryReserved`
* `ShipmentDispatched`

Event-driven communication is useful when multiple components need to react to the same business event.

# 🗁 System Design Decision-Making

System design involves selecting an appropriate solution among several alternatives.

A good decision considers both the expected benefits and the associated costs.

### 🖆 Example: Database Selection

Suppose an application stores customer orders.

Possible choices include:

| Database | Potential Advantages | Considerations |
|---|---|---|
| PostgreSQL | Relational integrity and SQL | Schema and relational modeling |
| MySQL | Mature relational database | Workload-specific query and scaling design |
| MongoDB | Flexible document model | Data modeling and consistency requirements |
| Redis | Very fast in-memory access | Persistence and data size limitations |

The correct choice depends on data relationships, query patterns, transaction requirements, operational experience, and expected workload.

### 🖆 Example: Monolith vs Microservices

A monolithic architecture can be appropriate when:

* The application is relatively small.
* The team is small.
* Deployment simplicity is important.
* Domain boundaries are still evolving.

Microservices may be appropriate when:

* Independent deployment is valuable.
* Different capabilities need independent scaling.
* Teams can own separate services.
* The organization can manage distributed-system complexity.

The number of services is not a measure of architectural quality.

# 🗁 A Practical System Design Process

A repeatable process helps engineers make complete and defensible decisions.

```mermaid
flowchart TD
    A["Define the Problem"] --> B["Gather Requirements"]
    B --> C["Identify Constraints"]
    C --> D["Estimate Capacity"]
    D --> E["Define System Boundaries"]
    E --> F["Identify Components"]
    F --> G["Design APIs and Data Models"]
    G --> H["Define Communication and Data Flow"]
    H --> I["Evaluate Architecture"]
    I --> J["Analyze Trade-Offs"]
    J --> K["Validate Quality Attributes"]
    K --> L["Document and Review"]
    L --> M["Iterate"]
```

### 🖆 Define the Problem

Understand the business objective and the problem the system must solve.

### 🖆 Gather Requirements

Identify functional behavior and quality expectations.

### 🖆 Identify Constraints

Document technical, business, operational, and data-related limitations.

### 🖆 Estimate Capacity

Calculate expected traffic, storage, bandwidth, and processing requirements.

### 🖆 Define System Boundaries

Determine what belongs inside the system and what is provided by external services.

### 🖆 Identify Components

Break the system into responsibilities and define component ownership.

### 🖆 Design APIs and Data Models

Specify interfaces, request formats, response structures, entities, and relationships.

### 🖆 Define Communication and Data Flow

Describe request-response interactions, events, queues, and data movement.

### 🖆 Evaluate Architecture

Choose an architecture that matches the problem and organizational capabilities.

### 🖆 Analyze Trade-Offs

Evaluate complexity, performance, scalability, reliability, security, and cost.

### 🖆 Validate and Document

Review failure scenarios, assumptions, and operational requirements. Document the decisions and revise the design when necessary.

# 🗁 Common Mistakes in System Design

### 🖆 Premature Technology Selection

Choosing a database, framework, or cloud platform before understanding requirements can create unnecessary constraints.

### 🖆 Overengineering

Introducing complex infrastructure before the workload requires it increases cost and maintenance effort.

### 🖆 Ignoring Failure Scenarios

Every dependency can fail. Designs should account for timeouts, unavailable services, network interruptions, and data recovery.

### 🖆 Ignoring Data Consistency

Different components may observe different versions of data. Consistency requirements must be understood before choosing replication and asynchronous processing strategies.

### 🖆 Designing Without Metrics

Statements such as "the application should be fast" are not measurable. Define concrete latency, throughput, and availability targets.

### 🖆 Ignoring Operational Complexity

A system must be deployable, observable, maintainable, and recoverable by the team responsible for it.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a URL Shortener

Create a high-level system design for a service that converts long URLs into short links.

Include:

* Functional requirements.
* Non-functional requirements.
* API endpoints.
* Short-code generation.
* Database selection.
* Caching strategy.
* Redirect flow.
* Analytics processing.

### 🖆 Exercise: Compare Architectural Approaches

Design a small inventory management application using:

* A modular monolith.
* A microservices architecture.

Compare their deployment complexity, scalability, maintainability, and operational requirements.

### 🖆 Exercise: Identify Quality Attributes

For a banking application, identify at least five important quality attributes and explain how each influences the architecture.

# 🗁 Knowledge Check

1. What is system design?
2. What is the difference between HLD and LLD?
3. Why are separation of concerns and low coupling important?
4. What is the difference between scalability and availability?
5. How does fault tolerance improve system reliability?
6. What are technical, business, and operational constraints?
7. When should asynchronous communication be considered?
8. Why should system design decisions be documented?
9. What are the risks of overengineering?
10. Why should quality attributes have measurable targets?

# 🗁 Key Takeaways

* System design converts requirements into a technical blueprint.
* HLD describes the overall system structure, while LLD describes internal component details.
* Good design emphasizes separation of concerns, cohesion, low coupling, modularity, and simplicity.
* Quality attributes influence architecture and technology decisions.
* Technical, business, operational, and data constraints shape feasible solutions.
* Communication models determine how system components coordinate.
* Every design decision involves trade-offs.
* System design is iterative and should evolve as requirements and assumptions change.
