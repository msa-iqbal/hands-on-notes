# System Design Fundamentals

System design is the process of defining how software components work together to satisfy functional requirements, non-functional requirements, and business objectives. It focuses on the structure of a system, its components, communication mechanisms, data management, scalability, reliability, security, and operational characteristics.

System design helps engineers move from an abstract problem statement to a technical solution that can be implemented, deployed, operated, and evolved.

# 🗁 What Is System Design?

System design describes how a software system is organized and how its parts interact to deliver functionality.

It answers questions such as:

* What components does the system need?
* How do components communicate?
* Where is data stored?
* How does the system handle concurrent requests?
* How will the system scale as traffic increases?
* What happens when a component fails?
* How is data protected?
* How will the system be monitored and maintained?

For example, designing an e-commerce platform requires decisions about:

* User authentication.
* Product catalog management.
* Shopping carts.
* Order processing.
* Payment integration.
* Inventory management.
* Database architecture.
* Caching.
* Background processing.
* Deployment and monitoring.

System design brings these decisions together into a coherent technical solution.

### 🖆 System Design vs Software Development

Software development focuses on implementing application behavior through code. System design focuses on defining the structure and interactions that make the overall solution work.

| Aspect | System Design | Software Development |
|---|---|---|
| Primary focus | System structure | Code implementation |
| Main concern | Components and interactions | Functions and algorithms |
| Scope | Application or distributed system | Modules and features |
| Decisions | Architecture, storage, communication | Data structures, logic, APIs |
| Output | Design specifications and diagrams | Executable software |
| Example | Designing an order-processing system | Implementing an order service |

Both disciplines are closely connected. A good design guides implementation, while implementation experience reveals practical constraints that may require design changes.

### 🖆 System Design vs Software Architecture

These concepts overlap, but they emphasize different levels of technical decisions.

**Software architecture** establishes the fundamental organization of a software system, including architectural styles, major boundaries, and governing principles.

**System design** translates requirements into a more concrete solution by defining components, interfaces, data flows, storage, communication, and operational behavior.

For example:

* Architecture decision: Use a microservices architecture.
* System design decision: Separate the platform into user, catalog, order, payment, and notification services.
* Implementation decision: Use a particular framework and database client inside the order service.

# 🗁 Why System Design Matters

A system can work correctly with a small number of users but fail when traffic, data volume, or operational complexity increases.

System design helps engineers anticipate these challenges before they become expensive production problems.

### 🖆 Scalability

Scalability is the ability of a system to handle increasing workloads by adding or improving resources.

A scalable system can accommodate growth in:

* Users.
* Requests.
* Data volume.
* Transactions.
* Background jobs.
* Geographic distribution.

### 🖆 Reliability

Reliability describes the ability of a system to perform its intended functions consistently.

Reliable systems account for:

* Component failures.
* Network interruptions.
* Database outages.
* Invalid requests.
* Resource exhaustion.
* Recovery procedures.

### 🖆 Performance

Performance concerns how efficiently a system processes work.

Important measurements include:

* Response time.
* Latency.
* Throughput.
* CPU utilization.
* Memory consumption.
* Database query execution time.

### 🖆 Maintainability

Maintainability measures how easily engineers can understand, modify, test, and extend a system.

Good system design encourages:

* Clear component boundaries.
* Well-defined interfaces.
* Low coupling.
* High cohesion.
* Consistent conventions.
* Observable behavior.

### 🖆 Security

Security must be considered throughout the system rather than added as an afterthought.

Important concerns include:

* Authentication.
* Authorization.
* Encryption.
* Secure communication.
* Input validation.
* Secrets management.
* Audit logging.
* Data protection.

# 🗁 Core Elements of System Design

A software system usually contains several interconnected building blocks.

### 🖆 Clients

Clients initiate requests and interact with the system.

Examples:

* Web browsers.
* Mobile applications.
* Desktop applications.
* Third-party services.
* Command-line applications.

### 🖆 API Gateway

An API gateway provides an entry point for client requests and can handle responsibilities such as:

* Request routing.
* Authentication enforcement.
* Rate limiting.
* Request validation.
* Logging.
* Response transformation.

### 🖆 Application Services

Services implement business capabilities and coordinate application operations.

Examples:

* Authentication service.
* User service.
* Product service.
* Order service.
* Payment service.
* Notification service.

### 🖆 Databases

Databases persist application data.

Common categories include:

* Relational databases.
* Document databases.
* Key-value databases.
* Wide-column databases.
* Graph databases.
* Time-series databases.

The database model should match the application's data structure and access patterns.

### 🖆 Caches

Caches store frequently accessed data in faster storage to reduce response time and backend workload.

Examples include:

* Redis.
* Memcached.
* Application-level in-memory caches.
* Browser caches.
* Content delivery network caches.

### 🖆 Message Queues

Message queues enable asynchronous communication between components.

They are useful for:

* Background processing.
* Email delivery.
* Event processing.
* Payment workflows.
* Data synchronization.
* Workload buffering.

### 🖆 Object Storage

Object storage is suitable for large unstructured files such as:

* Images.
* Videos.
* Documents.
* Backups.
* Application attachments.

### 🖆 Observability

Observability provides insight into system behavior through:

* Logs.
* Metrics.
* Distributed traces.
* Alerts.
* Dashboards.

# 🗁 Basic System Architecture

A typical web application may use a layered request-processing structure.

```mermaid
flowchart TD
    A["Client"] --> B["API Gateway"]
    B --> C["Application Service"]
    C --> D["Cache"]
    C --> E["Database"]
    C --> F["Message Queue"]
    F --> G["Background Worker"]
    G --> H["External Service"]
    C --> I["Observability"]
    G --> I
```

The client sends a request to the API gateway. The gateway routes it to an application service. The service may retrieve data from a cache or database, publish messages for background processing, and return a response.

This is a conceptual architecture. Real systems may contain additional services, security layers, load balancers, and infrastructure components.

# 🗁 Functional and Non-Functional Requirements

Requirements establish what a system must accomplish and how well it must operate.

### 🖆 Functional Requirements

Functional requirements describe the capabilities and behavior of a system.

For an e-commerce application, examples include:

* Users can register and log in.
* Users can browse products.
* Users can search for products.
* Users can add products to a shopping cart.
* Users can place orders.
* Users can make payments.
* Administrators can manage inventory.

### 🖆 Non-Functional Requirements

Non-functional requirements describe quality attributes and operational constraints.

Examples include:

* The system should support 100,000 concurrent users.
* API response time should remain below a defined threshold.
* The platform should achieve a specified availability target.
* Sensitive data must be encrypted.
* The system should recover from infrastructure failures.
* The platform should support horizontal scaling.

Functional and non-functional requirements must be considered together. A feature that works correctly but cannot handle its expected workload is not a complete solution.

# 🗁 Workload and Capacity Estimation

Capacity estimation helps engineers understand the resources required to operate a system.

It is particularly important when designing systems expected to process substantial traffic or store large amounts of data.

### 🖆 Requests Per Second

Requests per second (RPS) measures how many requests a system receives or processes every second.

A simple average estimate is:

$$
RPS = \frac{\text{Daily Requests}}{86,400}
$$

For example, if a system receives 8,640,000 requests per day:

$$
RPS = \frac{8,640,000}{86,400} = 100
$$

The average is 100 requests per second.

Peak traffic may be significantly higher than average traffic, so engineers should estimate peak RPS separately.

### 🖆 Storage Estimation

Storage estimation predicts how much data the system will accumulate.

A basic formula is:

$$
Storage = Records \times AverageRecordSize
$$

Suppose an application stores 10 million records, each averaging 2 KB:

$$
Storage = 10,000,000 \times 2KB
$$

The raw storage requirement is approximately 20 GB using decimal units.

Additional storage may be needed for indexes, replicas, backups, logs, and data growth.

### 🖆 Bandwidth Estimation

Bandwidth estimation determines the network capacity required to transfer data.

$$
Bandwidth = RPS \times AverageResponseSize
$$

If a system processes 500 requests per second and the average response is 20 KB:

$$
Bandwidth = 500 \times 20KB = 10MB/s
$$

This represents approximately 80 Mbps before protocol overhead and other traffic.

### 🖆 Throughput

Throughput measures the amount of work completed within a period.

Examples:

* Requests per second.
* Transactions per second.
* Messages processed per second.
* Files transferred per second.

### 🖆 Latency

Latency measures the time required to complete an operation or receive a response.

Latency should be evaluated using percentiles rather than averages alone.

Common measurements include:

* P50: Median latency.
* P90: 90% of requests complete within this time.
* P95: 95% of requests complete within this time.
* P99: 99% of requests complete within this time.

For example, a P99 latency of 500 ms means 99% of measured requests complete within 500 ms.

# 🗁 Data Flow and Communication

Data flow describes how information moves through a system.

### 🖆 Synchronous Communication

In synchronous communication, the caller waits for the receiving component to respond.

Examples:

* HTTP requests.
* REST API calls.
* Synchronous database queries.
* Request-response RPC.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant S as Service
    participant D as Database

    C->>A: HTTP Request
    A->>S: Forward Request
    S->>D: Query Data
    D-->>S: Query Result
    S-->>A: Service Response
    A-->>C: HTTP Response
```

Synchronous communication is appropriate when the caller needs an immediate result.

### 🖆 Asynchronous Communication

In asynchronous communication, the sender does not need to wait for the receiver to finish processing.

A common approach uses a message queue.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as Message Queue
    participant W as Worker
    participant D as Database

    C->>A: Submit Request
    A->>Q: Publish Message
    Q-->>A: Message Accepted
    A-->>C: Accepted Response
    Q->>W: Deliver Message
    W->>D: Process and Store Data
    D-->>W: Processing Complete
```

Asynchronous communication is useful for background jobs, notifications, and operations that do not need to block the original request.

# 🗁 System Design Trade-Offs

There is rarely one universally optimal system design. Every important architectural decision introduces benefits and costs.

| Decision | Benefit | Trade-Off |
|---|---|---|
| SQL database | Strong relational capabilities | Scaling and schema changes may require planning |
| NoSQL database | Flexible data models and access patterns | Consistency and query limitations vary |
| Caching | Lower latency and database load | Invalidation and stale data complexity |
| Microservices | Independent deployment and scaling | Distributed-system complexity |
| Monolith | Simpler deployment and development | Larger codebase and shared deployment lifecycle |
| Synchronous processing | Immediate results | Request latency and runtime dependency |
| Asynchronous processing | Decoupling and workload buffering | Eventual consistency and operational complexity |
| Replication | Improved availability and read capacity | Replication lag and consistency considerations |

Good design decisions are based on actual requirements, expected workload, operational capabilities, and acceptable trade-offs.

# 🗁 A Practical System Design Example

Consider a URL shortener that converts long URLs into short links.

### 🖆 Functional Requirements

* Users can submit long URLs.
* The system generates unique short codes.
* Users can access the original URL through a short link.
* The system tracks link usage.
* Users may manage their links.

### 🖆 Non-Functional Requirements

* Redirect requests should have low latency.
* Short codes must be unique.
* The system should support high read traffic.
* The service should remain available during component failures.
* Analytics processing should not unnecessarily slow down redirects.

### 🖆 High-Level Components

```mermaid
flowchart TD
    A["User"] --> B["Load Balancer"]
    B --> C["URL Service"]
    C --> D["Short Code Generator"]
    C --> E["URL Database"]
    A --> F["Short URL Request"]
    F --> B
    C --> G["Cache"]
    G --> E
    C --> H["Analytics Queue"]
    H --> I["Analytics Worker"]
    I --> J["Analytics Storage"]
```

### 🖆 Request Lifecycle

**URL creation:**

1. A user submits a long URL.
2. The API validates the URL.
3. A unique short code is generated.
4. The mapping is stored in the database.
5. The short URL is returned to the user.

**URL redirection:**

1. A visitor requests a short URL.
2. The service checks the cache.
3. If the mapping is not cached, the service queries the database.
4. The original URL is retrieved.
5. The visitor is redirected.
6. Analytics events can be published asynchronously.

This example demonstrates how requirements, components, data flow, storage, caching, and asynchronous processing combine into a system design.

# 🗁 System Design Workflow

A structured workflow reduces missed requirements and unnecessary complexity.

```mermaid
flowchart TD
    A["Understand the Problem"] --> B["Gather Requirements"]
    B --> C["Define Constraints"]
    C --> D["Estimate Workload"]
    D --> E["Identify Core Components"]
    E --> F["Design APIs and Data Models"]
    F --> G["Define Data Flow"]
    G --> H["Select Architecture"]
    H --> I["Evaluate Trade-Offs"]
    I --> J["Validate Reliability and Scalability"]
    J --> K["Document the Design"]
    K --> L["Review and Iterate"]
```

### 🖆 Understand the Problem

Identify the business objective, users, system boundaries, and expected behavior.

### 🖆 Gather Requirements

Separate functional requirements from non-functional requirements.

### 🖆 Define Constraints

Identify budget, infrastructure, technology, compliance, and operational constraints.

### 🖆 Estimate Workload

Estimate users, traffic, storage, bandwidth, throughput, and peak demand.

### 🖆 Identify Core Components

Determine which services, databases, caches, queues, and external integrations are required.

### 🖆 Design APIs and Data Models

Define communication contracts, resource structures, data ownership, and access patterns.

### 🖆 Define Data Flow

Describe how requests, responses, events, and stored data move through the system.

### 🖆 Select Architecture

Choose a suitable architecture style based on the requirements and constraints.

### 🖆 Evaluate Trade-Offs

Analyze scalability, reliability, security, performance, complexity, and cost.

### 🖆 Validate and Document

Review failure scenarios, operational requirements, and design assumptions. Document the decisions so implementation teams can use them.

# 🗁 Common System Design Mistakes

* Starting with technology selection before understanding requirements.
* Ignoring non-functional requirements.
* Designing for unrealistic traffic assumptions.
* Introducing microservices without a clear need.
* Ignoring database access patterns.
* Treating caching as a universal performance solution.
* Failing to consider network failures and timeouts.
* Ignoring data consistency requirements.
* Overlooking monitoring and operational costs.
* Designing without documenting trade-offs.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a URL Shortener

Create a high-level design that includes:

* Functional and non-functional requirements.
* API endpoints.
* Short-code generation.
* Database schema.
* Cache strategy.
* Redirect request flow.
* Analytics processing.

### 🖆 Exercise: Estimate Workload

Assume an application receives 5 million requests per day.

Calculate:

* Average RPS.
* Estimated peak RPS if peak traffic is five times the average.
* Daily data storage if each request generates a 1 KB record.
* Required bandwidth if the average response size is 15 KB.

### 🖆 Exercise: Design an E-Commerce System

Identify the components required for:

* Authentication.
* Product catalog.
* Shopping cart.
* Orders.
* Payments.
* Inventory.
* Notifications.

Draw a Mermaid architecture diagram and explain the responsibilities of each component.

# 🗁 Knowledge Check

* What is the primary purpose of system design?
* How does system design differ from implementation-level software development?
* What is the difference between functional and non-functional requirements?
* Why should peak traffic be estimated separately from average traffic?
* What is the difference between throughput and latency?
* When should synchronous communication be used?
* Why are message queues useful?
* What are the advantages and disadvantages of caching?
* Why do system design decisions involve trade-offs?
* What should be documented during a system design review?

# 🗁 Key Takeaways

* System design translates requirements into a structured technical solution.
* Good design considers functionality, performance, scalability, reliability, security, and maintainability.
* Components must have clear responsibilities and well-defined communication contracts.
* Workload estimation helps determine infrastructure and capacity requirements.
* Data flow should be understood before selecting implementation details.
* Synchronous and asynchronous communication solve different problems.
* Every architectural decision introduces trade-offs.
* System design is iterative: requirements and assumptions should be reviewed as the system evolves.

# 🗁 Next Steps

Continue through the System Design section in the following order:

| File | Topic |
|---|---|
| `01-system-design-fundamentals.md` | System design fundamentals |
| `02-requirements.md` | Requirements gathering and analysis |
| `03-functional-requirements.md` | Functional requirements |
| `04-non-functional-requirements.md` | Non-functional requirements |
| `05-capacity-estimation.md` | Capacity estimation |
| `06-system-components.md` | Core system components |
| `07-data-flow.md` | Data flow and communication |
| `08-system-architecture.md` | System architecture |
| `09-system-design-process.md` | System design process |
