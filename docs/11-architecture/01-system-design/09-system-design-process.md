# System Design Process

The System Design Process is a structured approach to designing software systems that satisfy functional requirements, non-functional requirements, and business objectives.

It transforms a problem statement into a technical architecture by identifying requirements, estimating workloads, defining components, selecting technologies, designing data models, and evaluating architectural trade-offs.

System design is not simply choosing databases, frameworks, or servers. It is the process of making informed decisions about how a complete system should behave, scale, and evolve.

# 🗁 Objectives of System Design

The primary objectives are:

* Translate business requirements into technical solutions.
* Identify system components and their responsibilities.
* Define communication between components.
* Design data storage and retrieval strategies.
* Estimate infrastructure requirements.
* Address scalability and performance.
* Ensure reliability and availability.
* Establish security boundaries.
* Minimize unnecessary complexity.
* Document architectural decisions and trade-offs.

# 🗁 Overview of the System Design Process

A typical system design process follows these stages:

```mermaid
flowchart TD
    A["Understand the Problem"] --> B["Gather Requirements"]
    B --> C["Estimate Capacity"]
    C --> D["Define System Boundaries"]
    D --> E["Design High-Level Architecture"]
    E --> F["Design APIs"]
    F --> G["Design Data Models"]
    G --> H["Design Core Components"]
    H --> I["Address Scalability and Reliability"]
    I --> J["Address Security and Observability"]
    J --> K["Evaluate Trade-offs"]
    K --> L["Validate and Document"]
```

These stages are iterative. New requirements, constraints, or performance findings may require revisiting earlier decisions.

# 🗁 Understand the Problem

The first step is understanding what needs to be built and why.

A system design problem may describe a product without specifying its implementation.

For example:

"Design an e-commerce platform that allows customers to browse products, place orders, and make payments."

Before designing the architecture, identify:

* The system's primary purpose.
* Its intended users.
* The main business workflows.
* The expected scale.
* External systems it must integrate with.
* Business and technical constraints.
* The boundaries of the requested solution.

Avoid immediately choosing technologies. First establish what the system must accomplish.

# 🗁 Gather Requirements

Requirements describe the expected behavior and characteristics of a system.

They are commonly divided into functional and non-functional requirements.

# 🗁 Functional Requirements

Functional requirements define what the system must do.

For an e-commerce platform:

* Customers can register and authenticate.
* Customers can browse products.
* Customers can search and filter products.
* Customers can add products to a cart.
* Customers can place orders.
* Customers can complete payments.
* Customers can track order status.
* Administrators can manage products and inventory.

Functional requirements should describe observable system behavior.

# 🗁 Non-Functional Requirements

Non-functional requirements define how well the system must operate.

Examples include:

* Performance.
* Scalability.
* Availability.
* Reliability.
* Security.
* Maintainability.
* Consistency.
* Durability.
* Accessibility.

Whenever possible, express these requirements quantitatively.

For example:

| Requirement | Target |
|---|---|
| API response time | 95% of requests below 300 ms |
| Availability | 99.9% monthly |
| Concurrent users | 50,000 |
| Data durability | No acknowledged order loss |
| Recovery time | Within 30 minutes |

These are illustrative targets, not universal standards.

# 🗁 Identify Constraints and Assumptions

Constraints restrict the available design choices.

Common constraints include:

* Budget limitations.
* Development deadlines.
* Existing infrastructure.
* Regulatory requirements.
* Required programming languages.
* Third-party service dependencies.
* Team expertise.
* Data residency requirements.

Assumptions are conditions temporarily accepted because exact information is unavailable.

Document assumptions explicitly and validate them when possible.

For example:

* The platform initially serves one country.
* Payments are processed through an external provider.
* Product images are stored in object storage.
* The application starts with a single deployment region.

Unverified assumptions can become expensive architectural mistakes.

# 🗁 Estimate System Capacity

Capacity estimation predicts the resources required to operate the system.

It helps determine:

* Expected request volume.
* Concurrent users.
* Database workload.
* Storage requirements.
* Network bandwidth.
* Cache capacity.
* Processing requirements.

# 🗁 Estimate Daily Active Users

Suppose an application has 1,000,000 daily active users.

Assume each user performs 20 requests per day.

Total daily requests:

$$
1,000,000 \times 20 = 20,000,000
$$

The system receives approximately 20 million requests daily.

# 🗁 Calculate Average Requests Per Second

The average requests per second can be estimated as:

$$
RPS = \frac{\text{Daily Requests}}{86,400}
$$

For 20 million requests:

$$
RPS = \frac{20,000,000}{86,400}
$$

$$
RPS \approx 231.48
$$

The average workload is approximately 231 requests per second.

# 🗁 Estimate Peak Traffic

Real systems rarely receive uniform traffic throughout the day.

Assume peak traffic is five times the average traffic:

$$
Peak\ RPS = Average\ RPS \times Peak\ Factor
$$

$$
Peak\ RPS = 231.48 \times 5
$$

$$
Peak\ RPS \approx 1,157
$$

The system should be designed to handle approximately 1,157 requests per second under this assumption.

# 🗁 Estimate Storage Requirements

Suppose the system creates 100,000 orders per day.

Assume each stored order requires approximately 2 KB.

Daily storage:

$$
100,000 \times 2 KB = 200,000 KB
$$

Approximately 200 MB of logical order data is generated daily using decimal units.

Annual storage:

$$
200 MB \times 365 = 73,000 MB
$$

Approximately 73 GB of logical order data is generated annually.

Actual storage requirements will be higher after accounting for indexes, metadata, replicas, backups, and database overhead.

# 🗁 Estimate Bandwidth

Bandwidth estimation helps determine network capacity.

Assume the system receives 1,000 requests per second and the average response size is 50 KB.

Required response bandwidth:

$$
1,000 \times 50 KB = 50,000 KB/s
$$

Approximately 50 MB/s is required for response traffic before protocol overhead and additional traffic are considered.

Perform separate estimates for inbound requests, outbound responses, media delivery, and internal service communication.

# 🗁 Define System Boundaries

System boundaries identify which responsibilities belong inside the system and which belong to external services.

For an e-commerce platform:

```mermaid
flowchart TB
    Customer["Customer"]
    Admin["Administrator"]

    subgraph Platform["E-commerce Platform"]
        API["API Application"]
        Catalog["Product Catalog"]
        Orders["Order Management"]
        Inventory["Inventory Management"]
    end

    Payment["External Payment Provider"]
    Email["External Email Provider"]
    Storage["Object Storage"]

    Customer --> API
    Admin --> API
    API --> Catalog
    API --> Orders
    Orders --> Inventory
    Orders --> Payment
    Orders --> Email
    Catalog --> Storage
```

Identify:

* Internal components.
* External dependencies.
* Ownership of data.
* Trust boundaries.
* Integration contracts.
* Failure boundaries.

Clear boundaries reduce accidental coupling and help establish security controls.

# 🗁 Identify Core System Components

Break the system into components with clear responsibilities.

An e-commerce platform may contain:

| Component | Responsibility |
|---|---|
| API Gateway | Entry point for client requests |
| Authentication | Identity verification |
| User Management | Customer accounts |
| Product Catalog | Product information |
| Search | Product discovery |
| Cart | Shopping cart management |
| Order Management | Order lifecycle |
| Inventory | Stock management |
| Payment | Payment processing |
| Notification | Email and SMS delivery |
| Database | Persistent data storage |
| Cache | Frequently accessed data |
| Message Broker | Asynchronous communication |

A component does not automatically require a separate microservice. Components can initially exist as modules within a modular monolith.

# 🗁 Design High-Level Architecture

High-level architecture defines the major components and how they communicate.

Common architectural approaches include:

* Monolithic architecture.
* Modular monolithic architecture.
* Layered architecture.
* Microservices architecture.
* Event-driven architecture.
* Client-server architecture.
* Serverless architecture.

Choose an architecture based on requirements, team capabilities, operational constraints, and expected growth.

Example:

```mermaid
flowchart TB
    Client["Web and Mobile Clients"]
    CDN["CDN"]
    LB["Load Balancer"]
    API["Application Backend"]

    Cache["Redis Cache"]
    DB[("Primary Database")]
    Queue["Message Queue"]
    Worker["Background Workers"]
    Payment["Payment Provider"]

    Client --> CDN
    CDN --> LB
    LB --> API

    API --> Cache
    API --> DB
    API --> Queue
    API --> Payment

    Queue --> Worker
    Worker --> DB
```

This is a conceptual architecture. Actual component placement and communication patterns depend on implementation requirements.

# 🗁 Design API Contracts

APIs define how clients and components interact.

For every important operation, identify:

* HTTP method or messaging operation.
* Endpoint or message type.
* Input parameters.
* Request body.
* Response structure.
* Validation rules.
* Authentication requirements.
* Authorization rules.
* Error responses.
* Idempotency requirements.

Example REST API:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/products` | List products |
| GET | `/api/products/:id` | Retrieve product |
| POST | `/api/orders` | Create order |
| GET | `/api/orders/:id` | Retrieve order |
| POST | `/api/payments` | Initiate payment |
| GET | `/api/users/:id/orders` | Retrieve customer orders |

Example request:

```json
{
  "customerId": "customer-101",
  "items": [
    {
      "productId": "product-501",
      "quantity": 2
    }
  ],
  "shippingAddressId": "address-301"
}
```

Example response:

```json
{
  "orderId": "order-9001",
  "status": "pending",
  "total": 1500,
  "currency": "BDT"
}
```

API design should consider versioning, pagination, filtering, validation, error consistency, and backward compatibility.

# 🗁 Design Data Models

Data modeling identifies the entities, relationships, and storage structures required by the application.

For an e-commerce platform, common entities include:

* User.
* Product.
* Category.
* Inventory.
* Cart.
* Cart Item.
* Order.
* Order Item.
* Payment.
* Address.

Example relational model:

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ ADDRESS : owns
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_by
    PRODUCT ||--o{ INVENTORY : tracked_by
    ORDER ||--o{ PAYMENT : has
    CATEGORY ||--o{ PRODUCT : categorizes

    USER {
        uuid id PK
        string email
        string name
    }

    PRODUCT {
        uuid id PK
        string name
        decimal price
    }

    ORDER {
        uuid id PK
        uuid user_id FK
        string status
        decimal total
    }

    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        integer quantity
        decimal unit_price
    }

    PAYMENT {
        uuid id PK
        uuid order_id FK
        string status
        decimal amount
    }
```

Choose storage technologies according to access patterns and consistency requirements.

Possible storage systems include:

* Relational databases.
* Document databases.
* Key-value stores.
* Search engines.
* Object storage.
* Time-series databases.
* Graph databases.

Do not introduce multiple database technologies without a concrete requirement.

# 🗁 Select Data Storage Strategies

Database selection should consider:

* Data structure.
* Query complexity.
* Transaction requirements.
* Consistency guarantees.
* Read and write patterns.
* Scaling requirements.
* Operational complexity.
* Backup and recovery.
* Team experience.

For example:

| Requirement | Potential technology |
|---|---|
| Transactional orders | PostgreSQL |
| Product catalog with flexible documents | PostgreSQL or MongoDB |
| Frequently accessed temporary data | Redis |
| Product search | Elasticsearch or OpenSearch |
| Product images | Object storage |
| Event streaming | Kafka |

These are possible choices, not mandatory combinations.

# 🗁 Design Core Components

After defining the high-level architecture, refine the internal responsibilities of important components.

For an order management component, consider:

* Order creation.
* Order validation.
* Price calculation.
* Inventory reservation.
* Payment coordination.
* Order status transitions.
* Cancellation.
* Refund processing.

Define the interfaces between components and avoid unnecessary direct dependencies.

A useful component design identifies:

1. Responsibility.
2. Inputs and outputs.
3. Owned data.
4. Dependencies.
5. Failure behavior.
6. Security requirements.
7. Performance expectations.

# 🗁 Design Communication Patterns

Components communicate through synchronous or asynchronous interactions.

**Synchronous communication** waits for a response.

Examples:

* HTTP REST.
* GraphQL.
* gRPC.
* Direct method calls.

**Asynchronous communication** allows a sender to continue without waiting for the final processing result.

Examples:

* Message queues.
* Event streaming.
* Publish-subscribe messaging.
* Background jobs.

Choose communication patterns based on latency, reliability, coupling, and consistency requirements.

# 🗁 Design Scalability

Scalability describes a system's ability to handle increasing workloads.

Common approaches include:

* Vertical scaling.
* Horizontal scaling.
* Load balancing.
* Caching.
* Database replication.
* Database partitioning.
* Asynchronous processing.
* CDN distribution.
* Stateless application instances.

Example:

```mermaid
flowchart TB
    Client["Clients"]
    LB["Load Balancer"]

    Client --> LB

    LB --> API1["Application Instance 1"]
    LB --> API2["Application Instance 2"]
    LB --> API3["Application Instance 3"]

    API1 --> Cache[("Shared Cache")]
    API2 --> Cache
    API3 --> Cache

    API1 --> DB[("Database")]
    API2 --> DB
    API3 --> DB
```

Scale according to measured bottlenecks rather than assuming every component needs horizontal scaling.

# 🗁 Design Reliability and Availability

Reliability concerns the ability of a system to perform correctly over time.

Availability concerns whether the system is accessible when needed.

Important techniques include:

* Redundancy.
* Health checks.
* Failover.
* Timeouts.
* Bounded retries.
* Circuit breakers.
* Replication.
* Backups.
* Disaster recovery.
* Graceful degradation.

For example, if an email provider becomes unavailable, an order should not necessarily fail. The application can record a notification event and retry delivery asynchronously.

# 🗁 Design Consistency and Transactions

Consistency requirements determine how data changes are coordinated.

Consider an order involving:

* Inventory reservation.
* Payment authorization.
* Order creation.
* Customer notification.

These operations may span multiple components or services.

A traditional database transaction can provide atomicity when the operations share a transaction boundary.

Distributed workflows may require patterns such as:

* Saga.
* Transactional outbox.
* Idempotent consumers.
* Compensating transactions.
* Eventual consistency.

For example, if payment succeeds but order fulfillment fails, the system may need a compensating refund operation.

# 🗁 Design Security

Security must be considered throughout the design process.

Important areas include:

* Authentication.
* Authorization.
* Encryption in transit.
* Encryption at rest.
* Input validation.
* Secure session management.
* Secret management.
* Rate limiting.
* Audit logging.
* Network segmentation.
* Least-privilege access.
* Secure third-party integration.

For payment processing, avoid storing sensitive card details unless the system is specifically designed and authorized to handle them. Prefer a compliant payment provider's tokenization mechanisms.

# 🗁 Design Observability

Observability helps engineers understand system behavior and investigate failures.

Its main pillars are:

**Logs**

Provide records of application and infrastructure events.

**Metrics**

Provide numerical measurements such as:

* Request rate.
* Error rate.
* Response latency.
* CPU usage.
* Memory usage.
* Queue depth.
* Database connection utilization.

**Distributed Tracing**

Tracks requests across multiple services and components.

Example request trace:

```mermaid
flowchart LR
    A["API Request"] --> B["Order Service"]
    B --> C["Inventory Service"]
    B --> D["Payment Service"]
    D --> E["Payment Provider"]
    B --> F["Database"]
```

A trace should help identify which operation consumed time or failed.

# 🗁 Evaluate Architectural Trade-offs

Every architectural decision involves trade-offs.

For example:

| Decision | Benefit | Cost |
|---|---|---|
| Microservices | Independent deployment and scaling | Distributed-system complexity |
| Caching | Lower latency and database load | Cache invalidation complexity |
| Replication | Better read availability | Replication lag |
| Event-driven processing | Loose coupling and asynchronous workflows | Eventual consistency |
| Strong consistency | Predictable data correctness | Potential latency and availability costs |
| Database partitioning | Better distribution of large datasets | More complex queries and operations |

Evaluate trade-offs against actual requirements rather than choosing technologies because they are popular.

# 🗁 Validate the Design

A design should be validated before implementation and continuously after deployment.

Validation techniques include:

* Architecture reviews.
* Prototype implementations.
* Load testing.
* Stress testing.
* Failure injection.
* Security testing.
* Query performance analysis.
* Capacity testing.
* Cost estimation.
* Operational readiness reviews.

Useful questions include:

* Can the system handle expected peak traffic?
* What happens when a database becomes unavailable?
* Can duplicate requests create duplicate orders?
* Can the system recover from a failed deployment?
* Are sensitive operations protected?
* Can engineers identify failures quickly?
* Can the system be maintained by the available team?

# 🗁 Document Architectural Decisions

Important design decisions should be recorded so future engineers understand why the architecture was chosen.

Architecture Decision Records (ADRs) are useful for this purpose.

A simple ADR structure:

```markdown
# ADR: Select PostgreSQL for Order Storage

# 🗁 Status

Accepted

# 🗁 Context

The order management system requires relational
relationships, transactional updates, and consistency.

# 🗁 Decision

Use PostgreSQL as the primary order database.

# 🗁 Consequences

- Strong transactional support.
- Relational query capabilities.
- Familiar operational tooling.
- Requires database capacity planning and maintenance.
```

Document alternatives and consequences, not just the final decision.

# 🗁 Practical Example: Designing an E-commerce Platform

Consider a platform with these requirements:

* 100,000 registered customers.
* 10,000 daily active customers.
* Product browsing and search.
* Shopping cart management.
* Order creation.
* Online payments.
* Inventory tracking.
* Email notifications.

A reasonable initial design could use:

| Concern | Initial approach |
|---|---|
| Client | React web application |
| Backend | Node.js with TypeScript |
| Architecture | Modular monolith |
| API | REST |
| Primary database | PostgreSQL |
| Cache | Redis |
| Image storage | Object storage |
| Background processing | Message queue |
| Authentication | Secure session or token-based approach |
| Deployment | Containerized application |
| Observability | Structured logs, metrics, and traces |

A modular monolith can provide clear internal boundaries without introducing distributed deployment complexity prematurely.

# 🗁 End-to-End Architecture

```mermaid
flowchart TB
    Customer["Customer"]
    Admin["Administrator"]

    CDN["CDN"]
    LB["Load Balancer"]

    subgraph Application["E-commerce Application"]
        API["API Layer"]
        Auth["Authentication Module"]
        Catalog["Catalog Module"]
        Cart["Cart Module"]
        Order["Order Module"]
        Inventory["Inventory Module"]
        Payment["Payment Module"]
    end

    DB[("PostgreSQL")]
    Cache[("Redis")]
    Queue["Message Queue"]
    Worker["Background Worker"]

    PaymentProvider["External Payment Provider"]
    EmailProvider["Email Provider"]
    ObjectStorage["Object Storage"]

    Customer --> CDN
    Admin --> CDN
    CDN --> LB
    LB --> API

    API --> Auth
    API --> Catalog
    API --> Cart
    API --> Order

    Order --> Inventory
    Order --> Payment

    Catalog --> DB
    Catalog --> Cache
    Catalog --> ObjectStorage

    Cart --> Cache
    Order --> DB
    Inventory --> DB

    Payment --> PaymentProvider
    Order --> Queue
    Queue --> Worker
    Worker --> EmailProvider
```

This design provides an initial foundation. Further decomposition should be driven by actual scaling, ownership, deployment, and reliability requirements.

# 🗁 Common System Design Mistakes

**Starting with technology selection**

Choosing frameworks and databases before understanding the requirements often leads to unnecessary complexity.

**Ignoring non-functional requirements**

A functionally correct system may still fail under real-world workloads.

**Overengineering**

Introducing microservices, distributed databases, or complex infrastructure before they are needed increases cost and operational burden.

**Underestimating traffic**

Designing around average traffic without considering peak workloads can cause outages.

**Ignoring failure scenarios**

External APIs, databases, queues, and network connections can fail. Their failure behavior must be designed explicitly.

**Poor data ownership**

Allowing multiple components to modify the same data without clear ownership creates consistency problems.

**Ignoring security**

Security should not be postponed until deployment.

**Skipping documentation**

Undocumented architectural decisions make maintenance and future changes more difficult.

# 🗁 System Design Checklist

Use this checklist during a design exercise or architecture review.

* [ ] Problem statement is clearly defined.
* [ ] Functional requirements are documented.
* [ ] Non-functional requirements are measurable.
* [ ] Constraints and assumptions are identified.
* [ ] Capacity and traffic estimates are calculated.
* [ ] System boundaries are established.
* [ ] Core components are identified.
* [ ] High-level architecture is documented.
* [ ] API contracts are defined.
* [ ] Data models are designed.
* [ ] Storage technologies are justified.
* [ ] Communication patterns are selected.
* [ ] Scalability requirements are addressed.
* [ ] Reliability and recovery strategies are defined.
* [ ] Consistency and transaction requirements are considered.
* [ ] Security boundaries are established.
* [ ] Observability requirements are defined.
* [ ] Architectural trade-offs are documented.
* [ ] Design validation is planned.

# 🗁 Summary

The System Design Process converts requirements into a structured technical architecture.

Its major stages include:

* Understanding the problem.
* Gathering functional and non-functional requirements.
* Estimating capacity.
* Defining system boundaries.
* Identifying components.
* Designing high-level architecture.
* Defining API contracts.
* Designing data models.
* Planning scalability and reliability.
* Addressing security and observability.
* Evaluating trade-offs.
* Validating and documenting decisions.

Good system design balances functionality, performance, reliability, security, maintainability, and operational complexity.

# 🗁 Knowledge Check

1. What is the primary purpose of the system design process?
2. What is the difference between functional and non-functional requirements?
3. Why should capacity estimation happen before infrastructure selection?
4. What is the difference between average RPS and peak RPS?
5. Why are system boundaries important?
6. What is the difference between synchronous and asynchronous communication?
7. When should a system use horizontal scaling?
8. What is the purpose of a circuit breaker?
9. Why might a distributed transaction require a Saga pattern?
10. What information should an Architecture Decision Record contain?

# 🗁 Practical Exercises

**Exercise: Design a URL Shortener**

Design a service that converts long URLs into short URLs.

Include:

* Functional requirements.
* Non-functional requirements.
* Expected daily requests.
* Peak requests per second.
* URL generation strategy.
* Database schema.
* API endpoints.
* Caching strategy.
* Redirection workflow.
* Security considerations.

**Exercise: Design an Online Learning Platform**

Design a platform where students can:

* Register and authenticate.
* Browse courses.
* Enroll in courses.
* Watch video lessons.
* Track learning progress.
* Complete assessments.

Identify the major components, data entities, APIs, and storage requirements.

**Exercise: Design for Failure**

Take your e-commerce design and evaluate these scenarios:

* Primary database becomes unavailable.
* Payment provider times out.
* A customer submits the same order request twice.
* Background queue accumulates messages.
* One application instance crashes.
* A notification provider rejects requests.

For each scenario, describe the detection, mitigation, and recovery strategy.
