# Microservices Fundamentals

Microservices fundamentals cover the architectural concepts, design principles, boundaries, communication mechanisms, and operational requirements involved in building applications as independently deployable services.

A microservices architecture divides a larger application into smaller services, each responsible for a specific business capability.

Each service manages its own internal implementation and exposes a defined interface for other services to use.

Understanding these fundamentals is essential before designing service boundaries, selecting communication protocols, implementing distributed transactions, or deploying a microservices-based system.

# 🗁 What Is a Microservice?

A microservice is an independently deployable software component that implements a specific business capability.

It typically contains:

* Business logic.
* Application services.
* Data access logic.
* Service-owned persistence.
* Communication interfaces.
* Configuration.
* Monitoring and health-check capabilities.

For example, an e-commerce platform may contain:

| Microservice | Responsibility |
|---|---|
| User Service | Manages customer accounts |
| Product Service | Manages product information |
| Cart Service | Manages shopping carts |
| Order Service | Manages customer orders |
| Payment Service | Processes payments |
| Inventory Service | Manages stock |
| Shipping Service | Manages deliveries |
| Notification Service | Sends notifications |

Each service owns a specific part of the overall business functionality.

# 🗁 Microservices Architecture

Microservices architecture structures an application as a collection of independent services that collaborate through communication interfaces.

A simplified architecture:

```mermaid
flowchart TD
    C[Client Applications] --> G[API Gateway]

    G --> U[User Service]
    G --> P[Product Service]
    G --> O[Order Service]
    G --> PAY[Payment Service]

    O --> I[Inventory Service]
    O --> S[Shipping Service]

    U --> UDB[(User Database)]
    P --> PDB[(Product Database)]
    O --> ODB[(Order Database)]
    PAY --> PAYDB[(Payment Database)]
    I --> IDB[(Inventory Database)]
    S --> SDB[(Shipping Database)]

    O --> B[Message Broker]
    PAY --> B
    B --> N[Notification Service]
```

The API Gateway provides a common entry point for client requests, while internal services communicate through APIs or messaging infrastructure.

# 🗁 Service as a Business Capability

A microservice should represent a meaningful business capability rather than simply a technical layer.

For example, an e-commerce application might contain:

* Order management.
* Payment processing.
* Inventory management.
* Customer management.
* Shipping management.

These are business capabilities because each represents a distinct area of business responsibility.

A service should encapsulate the business rules and operations associated with its capability.

**Poor service decomposition:**

```text
Controller Service
Repository Service
Validation Service
Database Service
```

These services are separated by technical responsibility rather than business capability. Such decomposition often creates unnecessary network communication and distributed coupling.

**Better service decomposition:**

```text
Order Service
Payment Service
Inventory Service
Shipping Service
```

Each service owns a coherent set of business operations.

# 🗁 Single Responsibility Principle

The Single Responsibility Principle (SRP) states that a software component should have one primary reason to change.

In microservices, this principle encourages each service to focus on a clearly defined business responsibility.

For example:

The Payment Service should handle:

* Payment authorization.
* Payment capture.
* Refund processing.
* Payment status.
* Payment transaction records.

It should not become responsible for managing product catalogs or customer shipping addresses.

A service may contain multiple internal modules, but its overall business responsibility should remain coherent.

# 🗁 Loose Coupling

Loose coupling means services depend as little as reasonably possible on the internal implementation of other services.

A service should interact with another service through an explicit contract rather than accessing its internal classes, tables, or implementation details.

```mermaid
flowchart LR
    A[Order Service] -->|Public API| B[Payment Service]
    B --> C[(Payment Database)]

    A --> D[(Order Database)]
```

The Order Service does not need to understand how the Payment Service stores or processes payment information.

**Benefits:**

* Independent implementation changes.
* Reduced deployment dependencies.
* Better maintainability.
* Easier service replacement.
* Improved team autonomy.

Loose coupling does not eliminate dependencies. It makes them explicit and manageable.

# 🗁 High Cohesion

High cohesion means that the responsibilities inside a service are strongly related to one another.

For example, the Payment Service should contain functionality directly related to payment processing.

```mermaid
flowchart TD
    P[Payment Service]
    P --> A[Payment Authorization]
    P --> C[Payment Capture]
    P --> R[Refund Processing]
    P --> S[Payment Status]
    P --> T[Transaction Records]
```

A highly cohesive service is easier to understand, test, maintain, and evolve.

A service with unrelated responsibilities usually indicates a poor boundary.

# 🗁 Independent Deployability

Independent deployability means that a service can be released without requiring every other service to be deployed simultaneously.

For example, a new version of Notification Service should be deployable without redeploying Order Service, provided their communication contract remains compatible.

```mermaid
flowchart TD
    A[Source Code Change] --> B[Build Notification Service]
    B --> C[Run Tests]
    C --> D[Build Container Image]
    D --> E[Deploy Notification Service]
    E --> F[Health Verification]
```

Independent deployment requires:

* Stable service contracts.
* Backward-compatible changes.
* Automated tests.
* Independent deployment pipelines.
* Database migration strategies.
* Version compatibility management.

A service that always requires coordinated releases with other services is not fully independent.

# 🗁 Service Autonomy

Service autonomy is the ability of a service to control its own implementation, business rules, data, and deployment lifecycle.

A service should not require permission from another service to make ordinary internal implementation changes.

Autonomy includes:

* Internal code ownership.
* Data ownership.
* Deployment control.
* Technology decisions within organizational standards.
* Independent testing.
* Operational responsibility.

Service autonomy reduces coordination overhead and allows teams to evolve different parts of a system at different speeds.

# 🗁 Service Boundaries

A service boundary defines which business responsibilities and data belong to a service.

Good boundaries reduce unnecessary communication and prevent services from sharing ownership of the same business logic.

Consider an online shopping platform:

```mermaid
flowchart TD
    E[E-Commerce Platform]

    E --> C[Customer Domain]
    E --> P[Product Domain]
    E --> O[Order Domain]
    E --> PAY[Payment Domain]
    E --> F[Fulfillment Domain]

    C --> U[User Service]
    P --> PS[Product Service]
    O --> OS[Order Service]
    PAY --> PAS[Payment Service]
    F --> I[Inventory Service]
    F --> S[Shipping Service]
```

A service boundary should be evaluated using:

* Business responsibility.
* Data ownership.
* Change frequency.
* Transaction requirements.
* Team ownership.
* Communication requirements.
* Security boundaries.
* Scalability requirements.

A poor boundary often causes excessive communication between services or requires frequent coordinated changes.

# 🗁 Domain-Driven Design and Microservices

Domain-Driven Design (DDD) helps identify meaningful boundaries in complex business applications.

Important concepts include:

**Domain**

The business area the software is designed to support.

**Subdomain**

A specialized part of the overall business domain.

**Bounded Context**

A boundary within which a domain model and its terminology have a consistent meaning.

**Ubiquitous Language**

A shared vocabulary used by developers and domain experts.

**Aggregate**

A group of related domain objects managed through a consistency boundary.

**Domain Event**

A representation of an important business occurrence.

For example, a retail application may contain these bounded contexts:

| Bounded Context | Main responsibility |
|---|---|
| Customer Management | Customer accounts and profiles |
| Catalog Management | Product information |
| Order Management | Order lifecycle |
| Payment Management | Financial transactions |
| Fulfillment | Inventory and shipping |

A bounded context can provide a strong starting point for a microservice boundary, but the two concepts are not identical. A bounded context may contain multiple services, or a service may implement a cohesive portion of a bounded context.

# 🗁 Database Ownership

Each microservice should own its persistent data and control how that data is accessed.

For example:

```mermaid
flowchart TD
    U[User Service] --> UDB[(User Database)]
    P[Product Service] --> PDB[(Product Database)]
    O[Order Service] --> ODB[(Order Database)]
    PAY[Payment Service] --> PAYDB[(Payment Database)]
```

Other services should not directly modify another service's database tables.

Instead, they should use:

* Public APIs.
* Domain events.
* Integration events.
* Asynchronous messages.
* Explicit data-sharing contracts.

Database ownership provides independent schema evolution and protects business invariants.

It does not require every service to use a different database server or database technology.

# 🗁 Decentralized Data Management

Decentralized data management means that each service is responsible for its own data model and persistence decisions.

For example:

* User Service may use PostgreSQL.
* Product Service may use Elasticsearch alongside a relational database.
* Notification Service may use a document database.
* Analytics Service may use a data warehouse.

Technology selection should reflect actual requirements rather than introducing different database technologies simply to demonstrate flexibility.

Decentralized data management also means that cross-service operations may require eventual consistency, data replication, or distributed workflow coordination.

# 🗁 Service Communication

Microservices communicate through explicit interfaces.

Two major communication approaches are synchronous and asynchronous communication.

**Synchronous communication**

The caller sends a request and waits for a response.

Examples:

* HTTP REST.
* gRPC.
* GraphQL.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service

    O->>P: Authorize Payment
    P-->>O: Authorization Result
    O->>O: Update Order
```

**Asynchronous communication**

The producer sends a message without requiring the consumer to respond immediately.

Examples:

* RabbitMQ.
* Apache Kafka.
* NATS.
* Amazon SQS.

```mermaid
flowchart LR
    O[Order Service] --> B[Message Broker]
    B --> I[Inventory Service]
    B --> N[Notification Service]
    B --> A[Analytics Service]
```

Synchronous communication is appropriate when an immediate response is necessary. Asynchronous communication is useful for background processing, event distribution, and reducing direct dependencies.

# 🗁 Service Contracts

A service contract defines how other services interact with a service.

It specifies:

* Available operations.
* Request structures.
* Response structures.
* Message formats.
* Authentication requirements.
* Error formats.
* Compatibility expectations.
* Versioning policies.

Example REST API contract:

```http
POST /api/v1/orders
Content-Type: application/json
Authorization: Bearer <token>
```

Request:

```json
{
  "customerId": "CUS-101",
  "items": [
    {
      "productId": "PRD-1001",
      "quantity": 2
    }
  ]
}
```

Response:

```json
{
  "orderId": "ORD-1001",
  "status": "PENDING",
  "totalAmount": 2500
}
```

Contracts should be documented and tested to prevent unexpected changes from breaking consumers.

# 🗁 Service Discovery

Service discovery allows one service to locate another service without relying on permanently configured instance addresses.

A service may run multiple instances, and those instances may be created, removed, or replaced dynamically.

Service discovery can be implemented through:

* DNS-based discovery.
* Service registries.
* Platform-native service discovery.
* Orchestrator-managed networking.

```mermaid
flowchart TD
    O[Order Service] --> R[Service Registry]
    R --> P1[Payment Instance 1]
    R --> P2[Payment Instance 2]
    R --> P3[Payment Instance 3]
```

The caller discovers an available instance and sends its request.

# 🗁 API Gateway

An API Gateway provides a common entry point for external clients.

It can handle:

* Request routing.
* Authentication integration.
* Rate limiting.
* TLS termination.
* Request validation.
* Response aggregation.
* API version routing.

```mermaid
flowchart TD
    C[Client Applications] --> G[API Gateway]

    G --> U[User Service]
    G --> P[Product Service]
    G --> O[Order Service]
    G --> PAY[Payment Service]
```

An API Gateway simplifies client access, but it should not become the owner of all business logic.

# 🗁 Distributed System Characteristics

Microservices are distributed systems because their components execute independently and communicate over networks.

This introduces important distributed system characteristics.

**Partial failure**

One service may fail while others remain operational.

**Network latency**

Communication between services takes time and can vary.

**Network partitions**

Services may temporarily become unable to communicate.

**Independent execution**

Services can start, stop, restart, and scale independently.

**Clock differences**

Distributed machines may have different system clocks.

**Data consistency**

Updates across independent databases may not become visible simultaneously.

These characteristics must influence architecture, implementation, and operational design.

# 🗁 Failure Isolation

Failure isolation prevents one service's failure from unnecessarily disrupting other services.

For example, a temporary Notification Service outage should not prevent an order from being created.

```mermaid
flowchart TD
    O[Order Service] --> D[(Order Database)]
    O --> Q[Notification Queue]
    Q --> N[Notification Service]
    N --> F[Temporary Failure]
    Q --> R[Retry Processing]
```

The order service can persist the order and publish a notification request for later processing.

Common failure-isolation techniques include:

* Timeouts.
* Circuit breakers.
* Bulkheads.
* Retry policies.
* Asynchronous queues.
* Graceful degradation.
* Resource isolation.

# 🗁 Eventual Consistency

Eventual consistency means that independently maintained data representations may temporarily differ but are expected to converge when updates are successfully propagated.

For example, when an order is created:

1. Order Service stores the order.
2. Order Service publishes an `OrderCreated` event.
3. Inventory Service receives the event.
4. Inventory Service updates its inventory records.
5. Other subscribers update their own representations.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message Broker
    participant I as Inventory Service
    participant A as Analytics Service

    O->>B: OrderCreated
    B->>I: OrderCreated
    B->>A: OrderCreated
    I->>I: Update Inventory View
    A->>A: Update Analytics View
```

This approach reduces synchronous dependencies but requires careful handling of delayed events, duplicate delivery, and failed processing.

# 🗁 Independent Technology Choices

Microservices allow services to use different programming languages, frameworks, and databases when there is a justified technical or business reason.

Example:

| Service | Possible technology |
|---|---|
| User Service | Node.js and PostgreSQL |
| Product Service | Java and Elasticsearch |
| Payment Service | Go and PostgreSQL |
| Analytics Service | Python and a data warehouse |
| Notification Service | Node.js and Redis |

Technology diversity can be useful, but excessive variation increases maintenance, hiring, monitoring, security, and operational costs.

Organizations should establish common standards for:

* Logging.
* Monitoring.
* Authentication.
* API documentation.
* Deployment.
* Security.
* Testing.
* Configuration.

# 🗁 Independent Scalability

Different services can require different amounts of computing resources.

For example, during a large online sale:

* Product Service may receive many read requests.
* Order Service may experience increased write traffic.
* Payment Service may require controlled concurrency.
* Notification Service may process a growing message backlog.

```mermaid
flowchart TD
    LB[Load Balancer] --> P[Product Service]
    LB --> O[Order Service]
    LB --> PAY[Payment Service]

    P --> P1[Instance 1]
    P --> P2[Instance 2]
    P --> P3[Instance 3]

    O --> O1[Instance 1]
    O --> O2[Instance 2]

    PAY --> PAY1[Instance 1]
```

Independent scaling avoids allocating the same resources to every service when workloads differ.

# 🗁 Microservices Deployment Model

Microservices are commonly deployed as containers or managed workloads.

A deployment may use:

* Docker.
* Kubernetes.
* Container orchestration platforms.
* Virtual machines.
* Cloud application platforms.
* Serverless infrastructure.

A typical deployment pipeline:

```mermaid
flowchart TD
    A[Developer Commit] --> B[CI Pipeline]
    B --> C[Build Service]
    C --> D[Automated Tests]
    D --> E[Security Scanning]
    E --> F[Build Container Image]
    F --> G[Container Registry]
    G --> H[Deployment Platform]
    H --> I[Running Service]
    I --> J[Health Monitoring]
```

Each service should have an independently manageable deployment process.

# 🗁 Observability Fundamentals

Observability helps engineers understand the internal behavior of distributed systems by examining their outputs.

The three foundational observability signals are:

**Logs**

Record discrete events and diagnostic information.

**Metrics**

Provide numerical measurements such as request rate, latency, error rate, and resource utilization.

**Traces**

Show how a request travels across multiple services.

```mermaid
flowchart TD
    C[Client Request] --> G[API Gateway]
    G --> O[Order Service]
    O --> P[Payment Service]
    O --> I[Inventory Service]
    O --> N[Notification Service]

    G --> T[Distributed Trace]
    O --> T
    P --> T
    I --> T
    N --> T
```

A correlation ID or trace ID helps connect related operations across service boundaries.

# 🗁 Security Fundamentals

Security must be applied to both external and internal service communication.

Important security practices include:

* Authentication of users and services.
* Authorization based on permissions.
* TLS for network communication.
* Secure service-to-service identity.
* Secrets management.
* Input validation.
* API rate limiting.
* Audit logging.
* Least-privilege access.
* Secure database credentials.
* Protection of sensitive message payloads.

A service should not automatically trust a request merely because it originates from another internal service.

# 🗁 Microservices Design Principles

A strong microservices architecture follows these principles:

* Organize services around business capabilities.
* Keep each service highly cohesive.
* Minimize unnecessary dependencies.
* Define explicit communication contracts.
* Maintain service-owned data.
* Prefer independent deployment.
* Design for network and partial failures.
* Use asynchronous communication where appropriate.
* Apply idempotency to message consumers.
* Make service operations observable.
* Automate testing and deployment.
* Keep technology choices intentional.
* Avoid excessive service fragmentation.
* Define clear ownership and operational responsibilities.

# 🗁 Common Design Mistakes

**Creating services around technical layers**

This produces distributed technical components instead of cohesive business services.

**Sharing databases between services**

Direct shared-table access creates tight data coupling and weakens independent ownership.

**Excessive synchronous communication**

Long chains of service calls increase latency and create cascading failure risks.

**Creating too many small services**

Over-fragmentation increases deployment, networking, testing, and monitoring complexity.

**Ignoring eventual consistency**

Assuming that data updates become immediately visible everywhere can lead to incorrect business behavior.

**Treating an API Gateway as a business service**

Centralizing business logic in the gateway creates a new bottleneck and undermines service autonomy.

**Skipping observability**

Without logs, metrics, and distributed tracing, investigating production problems becomes difficult.

**Ignoring contract compatibility**

Changing an API or event schema without considering consumers can break independently deployed services.

# 🗁 Practical Example: Order Processing

Consider a customer placing an order.

The Order Service coordinates the initial order operation, while other services handle their respective business responsibilities.

```mermaid
sequenceDiagram
    participant C as Customer
    participant G as API Gateway
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant N as Notification Service

    C->>G: Place Order
    G->>O: Create Order
    O->>I: Reserve Inventory
    I-->>O: Inventory Reserved
    O->>P: Process Payment
    P-->>O: Payment Approved
    O->>N: Send Confirmation
    O-->>G: Order Confirmed
    G-->>C: Order Created
```

In a real system, this workflow needs:

* Authentication and authorization.
* Request validation.
* Idempotency keys.
* Timeout and retry policies.
* Distributed transaction coordination.
* Compensation for failed operations.
* Event publication.
* Observability.
* Failure recovery.

The example illustrates how independently owned services collaborate to complete one business operation.

# 🗁 Microservices Fundamentals Checklist

* [ ] Understand the business domain.
* [ ] Identify business capabilities.
* [ ] Define clear service boundaries.
* [ ] Ensure each service has a cohesive responsibility.
* [ ] Establish service ownership.
* [ ] Define communication contracts.
* [ ] Assign ownership of persistent data.
* [ ] Choose synchronous and asynchronous communication appropriately.
* [ ] Plan for partial failures.
* [ ] Understand eventual consistency.
* [ ] Design independent deployment workflows.
* [ ] Establish observability standards.
* [ ] Define authentication and authorization policies.
* [ ] Automate testing and deployment.
* [ ] Avoid unnecessary service fragmentation.

# 🗁 Summary

Microservices fundamentals provide the foundation for designing distributed applications around independently deployable business capabilities.

The most important concepts are:

* Business-oriented service boundaries.
* High cohesion and loose coupling.
* Independent deployment and scalability.
* Service autonomy and data ownership.
* Explicit API and messaging contracts.
* Synchronous and asynchronous communication.
* Distributed system failure handling.
* Eventual consistency.
* Observability and security.
* Automated deployment and operational ownership.

Microservices are most effective when services have meaningful boundaries and teams can develop and operate them independently without introducing unnecessary distributed complexity.
