# System Design

System design is the process of defining the architecture, components, data flow, interfaces, and infrastructure required to build reliable, scalable, maintainable software systems.

It connects software engineering principles with practical architectural decisions. System design helps developers understand how individual components interact and how an application behaves under real-world workloads.

This guide provides a structured learning path covering foundational architecture, distributed systems, scalability, databases, caching, messaging, reliability, security, and production infrastructure.

By completing this learning path, you should be able to:

* Understand fundamental system design principles.
* Design modular and maintainable software architectures.
* Distinguish between monolithic and distributed architectures.
* Design scalable APIs and backend services.
* Select appropriate databases and storage technologies.
* Understand caching, load balancing, and asynchronous processing.
* Design systems for high availability and fault tolerance.
* Understand distributed systems concepts and trade-offs.
* Estimate system capacity and infrastructure requirements.
* Identify architectural bottlenecks and performance problems.
* Design secure, observable, and resilient applications.
* Document and communicate architectural decisions.

# 🗁 Recommended Learning Progression

Follow the stages in sequence. Each stage builds on concepts introduced in earlier stages.

### 🖆 Stage 1: Software Architecture Fundamentals

Understand how software systems are structured and how architectural decisions influence development and maintenance.

Topics:

* What is software architecture?
* What is system design?
* Functional requirements.
* Non-functional requirements.
* Quality attributes.
* Architecture principles.
* Separation of concerns.
* Modularity.
* Abstraction.
* Encapsulation.
* Coupling and cohesion.
* Dependency management.
* Architectural trade-offs.
* Architecture documentation.
* Technical debt.
* Design constraints.

Important quality attributes:

* Scalability.
* Availability.
* Reliability.
* Maintainability.
* Performance.
* Security.
* Extensibility.
* Testability.
* Interoperability.
* Observability.

Recommended resources:

* [Fundamentals of Software Architecture](https://www.oreilly.com/library/view/fundamentals-of-software/9781492043447/) — Book covering architectural characteristics, styles, and decisions.
* [Microsoft Learn — Architecture](https://learn.microsoft.com/en-us/azure/architecture/) — Architecture guidance and design principles.
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — Cloud architecture best practices.
* [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) — Architecture principles for reliable and secure systems.

**Learning milestone:** Explain the major quality attributes of a software system and identify architectural decisions that influence them.

### 🖆 Stage 2: Requirements Analysis and System Modeling

Learn how to translate business requirements into technical system requirements.

Topics:

* Requirement gathering.
* Functional requirements.
* Non-functional requirements.
* User stories.
* Use cases.
* System boundaries.
* Actors and stakeholders.
* Constraints and assumptions.
* Workload characteristics.
* Capacity requirements.
* Latency requirements.
* Availability targets.
* Data requirements.
* Architecture diagrams.
* Component diagrams.
* Sequence diagrams.
* Deployment diagrams.
* Context diagrams.
* Data flow diagrams.

Learn to distinguish between:

**Functional requirements**

Describe what a system must do.

Examples:

* Users can register and log in.
* Customers can place orders.
* Administrators can manage products.
* Users can search available records.

**Non-functional requirements**

Describe how well the system must operate.

Examples:

* API responses should meet a defined latency target.
* The system should tolerate infrastructure failures.
* Sensitive data must be protected.
* The application should support a specified concurrent workload.

Recommended resources:

* [C4 Model](https://c4model.com/) — A practical approach to software architecture diagrams.
* [Structurizr](https://structurizr.com/) — Tools for creating and maintaining architecture diagrams.
* [PlantUML](https://plantuml.com/) — Diagram generation using text descriptions.
* [Mermaid](https://mermaid.js.org/) — Diagrams and visual documentation using Markdown-compatible syntax.

**Learning milestone:** Convert a business problem into functional requirements, non-functional requirements, and an initial system architecture.

### 🖆 Stage 3: Architectural Styles and Patterns

Understand common architectural styles and when to apply them.

Topics:

* Monolithic architecture.
* Modular monolithic architecture.
* Layered architecture.
* N-tier architecture.
* Client-server architecture.
* Service-oriented architecture (SOA).
* Microservices architecture.
* Event-driven architecture.
* Hexagonal architecture.
* Clean architecture.
* Onion architecture.
* Domain-driven design (DDD).
* Command Query Responsibility Segregation (CQRS).
* Event sourcing.
* Serverless architecture.
* Plugin architecture.

#### 🗎 Monolithic Architecture

A monolithic application is deployed as a single application unit.

Characteristics:

* Centralized application deployment.
* Shared runtime or process boundary.
* Often simpler operational management.
* Straightforward local development.
* Components may become tightly coupled if boundaries are poorly maintained.

#### 🗎 Modular Monolithic Architecture

A modular monolith maintains clear internal boundaries while retaining a unified deployment model.

Characteristics:

* Independent logical modules.
* Explicit module interfaces.
* Controlled dependencies.
* Shared deployment.
* Reduced operational complexity compared with many distributed services.

#### 🗎 Microservices Architecture

Microservices divide an application into independently deployable services organized around business capabilities.

Characteristics:

* Independent deployment.
* Service-level ownership.
* Network-based communication.
* Independent scaling.
* Distributed data management.
* Additional operational and communication complexity.

#### 🗎 Event-Driven Architecture

Components communicate through events representing meaningful changes or occurrences.

Characteristics:

* Asynchronous communication.
* Loose coupling between producers and consumers.
* Event-driven workflows.
* Message brokers or event streaming platforms.
* Eventual consistency in many implementations.

Recommended resources:

* [Martin Fowler — Software Architecture](https://martinfowler.com/architecture/) — Articles on architectural design and patterns.
* [Microservices.io](https://microservices.io/) — Microservices patterns and architecture guidance.
* [Microsoft Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) — Reference architectures and architectural patterns.
* [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/overview/welcome.html) — Architecture patterns and implementation guidance.

**Learning milestone:** Compare architectural styles and justify an architecture based on requirements, team capabilities, deployment constraints, and operational complexity.

### 🖆 Stage 4: API and Service Design

Learn how application components expose functionality and communicate with other systems.

Topics:

* API fundamentals.
* REST architecture.
* HTTP methods.
* HTTP status codes.
* Resource-oriented design.
* Request and response structures.
* JSON and serialization.
* API versioning.
* Pagination.
* Filtering and sorting.
* Authentication.
* Authorization.
* Rate limiting.
* Idempotency.
* API gateways.
* Webhooks.
* GraphQL.
* gRPC.
* WebSockets.
* Server-Sent Events.
* OpenAPI specifications.

Understand the differences between common communication approaches:

| Communication Method | Characteristics | Common Use Cases |
|---|---|---|
| REST | Resource-oriented HTTP APIs | Public and internal application APIs |
| GraphQL | Client-defined data queries | Flexible frontend data access |
| gRPC | RPC using Protocol Buffers | Efficient service-to-service communication |
| WebSockets | Persistent bidirectional connection | Real-time applications |
| Server-Sent Events | Server-to-client event stream | Live notifications and updates |
| Webhooks | HTTP callbacks triggered by events | Third-party integrations |

Recommended resources:

* [MDN Web Docs — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) — HTTP concepts and specifications.
* [REST API Tutorial](https://restfulapi.net/) — REST API concepts and design.
* [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — Standard for describing HTTP APIs.
* [GraphQL Documentation](https://graphql.org/learn/) — GraphQL fundamentals.
* [gRPC Documentation](https://grpc.io/docs/) — gRPC concepts and implementation.
* [Postman Learning Center](https://learning.postman.com/) — API development and testing.

**Learning milestone:** Design a versioned API with authentication, pagination, validation, error handling, and clear documentation.

### 🖆 Stage 5: Database and Data Architecture

Understand how data is stored, queried, distributed, and protected.

Topics:

* Relational databases.
* SQL databases.
* NoSQL databases.
* Document databases.
* Key-value databases.
* Wide-column databases.
* Graph databases.
* Data modeling.
* Entity relationships.
* Normalization.
* Denormalization.
* Primary keys.
* Foreign keys.
* Indexing.
* Query optimization.
* Transactions.
* ACID properties.
* Isolation levels.
* Connection pooling.
* Database replication.
* Read replicas.
* Partitioning.
* Sharding.
* Data consistency.
* Database migrations.
* Backup and recovery.

#### 🗎 Choosing a Database

Database selection should depend on the application's data model, query patterns, consistency requirements, operational capabilities, and scaling needs.

| Database Category | Typical Use Cases |
|---|---|
| Relational | Financial records, orders, inventory, business applications |
| Document | Flexible records, content management, product catalogs |
| Key-value | Caching, sessions, simple lookup operations |
| Wide-column | Large distributed datasets and high-volume workloads |
| Graph | Relationship-heavy queries and connected data |

SQL databases can scale horizontally through replication, partitioning, sharding, and distributed database architectures. NoSQL is not automatically faster or more scalable; the correct choice depends on workload and requirements.

Recommended resources:

* [PostgreSQL Documentation](https://www.postgresql.org/docs/) — Relational database concepts and operations.
* [MySQL Documentation](https://dev.mysql.com/doc/) — MySQL database reference.
* [MongoDB Documentation](https://www.mongodb.com/docs/) — Document database architecture and operations.
* [Redis Documentation](https://redis.io/docs/latest/) — In-memory data structures and caching.
* [Database Internals](https://www.oreilly.com/library/view/database-internals/9781492040330/) — Database architecture and storage internals.

**Learning milestone:** Design a database schema, identify appropriate indexes, explain consistency requirements, and select a suitable storage technology.

### 🖆 Stage 6: Scalability and Performance Engineering

Learn how systems handle increasing traffic, larger datasets, and growing workloads.

Topics:

* Vertical scaling.
* Horizontal scaling.
* Stateless services.
* Stateful services.
* Load balancing.
* Reverse proxies.
* Traffic distribution.
* Caching.
* Content Delivery Networks (CDNs).
* Database optimization.
* Read replicas.
* Database sharding.
* Partitioning.
* Connection pooling.
* Asynchronous processing.
* Queue-based workloads.
* Request batching.
* Compression.
* Rate limiting.
* Backpressure.
* Performance profiling.
* Capacity planning.
* Resource utilization.

#### 🗎 Vertical Scaling

Increase the resources of an existing server.

Examples:

* More CPU.
* More memory.
* Faster storage.
* Greater network capacity.

#### 🗎 Horizontal Scaling

Increase capacity by adding more instances or machines.

Examples:

* Additional application servers.
* Multiple database replicas.
* Distributed workers.
* Multiple service instances.

#### 🗎 Load Balancing

A load balancer distributes incoming requests across multiple backend instances.

Common algorithms:

* Round robin.
* Weighted round robin.
* Least connections.
* IP hash.
* Least response time.

#### 🗎 Caching

Caching stores frequently accessed data in a faster storage layer.

Common caching strategies:

* Cache-aside.
* Read-through.
* Write-through.
* Write-back.
* Write-around.
* Time-to-live (TTL).
* Cache invalidation.
* Negative caching.

Recommended resources:

* [Google Cloud Architecture — Performance Optimization](https://cloud.google.com/architecture/framework/performance-optimization) — Performance design guidance.
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — Performance and operational principles.
* [Redis Documentation](https://redis.io/docs/latest/) — Caching and in-memory data structures.
* [NGINX Documentation](https://nginx.org/en/docs/) — Reverse proxying and load balancing.
* [Cloudflare Learning Center](https://www.cloudflare.com/learning/) — CDN, caching, networking, and performance concepts.

**Learning milestone:** Design a horizontally scalable web application using stateless application instances, load balancing, and caching.

### 🖆 Stage 7: Distributed Systems Fundamentals

Understand how multiple computers coordinate and operate as a single logical system.

Topics:

* Distributed system fundamentals.
* Network communication.
* Remote Procedure Calls (RPC).
* Message passing.
* Partial failures.
* Network partitions.
* Timeouts.
* Retries.
* Retry storms.
* Idempotency.
* Clock synchronization.
* Logical clocks.
* Eventual consistency.
* Strong consistency.
* Causal consistency.
* Replication.
* Leader-follower architecture.
* Consensus algorithms.
* Quorum.
* Distributed locking.
* Service discovery.
* CAP theorem.
* PACELC theorem.
* Distributed transactions.
* Two-phase commit.
* Saga pattern.

#### 🗎 CAP Theorem

The CAP theorem describes trade-offs in distributed data systems when a network partition occurs.

Its three properties are:

* **Consistency:** Reads observe values consistent with the system's consistency guarantee.
* **Availability:** Requests to non-failing nodes receive responses.
* **Partition tolerance:** The system continues operating despite communication failures between nodes.

During a network partition, a distributed system must make trade-offs between consistency and availability. The theorem should not be interpreted as a universal rule that every system can permanently choose only two properties.

#### 🗎 Eventual Consistency

Eventual consistency means that, if no new updates occur and communication continues, replicas are expected to converge to the same state.

It is useful when temporary differences between replicas are acceptable.

#### 🗎 Consensus

Consensus protocols help distributed nodes agree on a shared decision or ordered sequence of operations.

Important algorithms and concepts:

* Paxos.
* Raft.
* Leader election.
* Log replication.
* Quorum-based decisions.

Recommended resources:

* [Designing Data-Intensive Applications](https://dataintensive.net/) — Book covering distributed systems, storage, replication, and data processing.
* [MIT Distributed Systems](https://pdos.csail.mit.edu/6.824/) — Distributed systems lectures, labs, and assignments.
* [Martin Kleppmann — Distributed Systems](https://martin.kleppmann.com/) — Research, educational materials, and distributed systems discussions.
* [Raft Consensus Algorithm](https://raft.github.io/) — Interactive explanation and resources for Raft.

**Learning milestone:** Explain replication, partition tolerance, consistency models, and failure handling in a distributed application.

### 🖆 Stage 8: Messaging and Event-Driven Systems

Learn how to decouple application components using asynchronous communication.

Topics:

* Message queues.
* Message brokers.
* Publish-subscribe architecture.
* Event streaming.
* Producers and consumers.
* Topics and subscriptions.
* Message acknowledgments.
* Delivery guarantees.
* At-most-once delivery.
* At-least-once delivery.
* Exactly-once processing semantics.
* Dead-letter queues.
* Message ordering.
* Retry policies.
* Consumer groups.
* Event replay.
* Event schemas.
* Transactional outbox pattern.
* Change Data Capture (CDC).

Common technologies:

* RabbitMQ.
* Apache Kafka.
* Redis Streams.
* Amazon SQS.
* Google Cloud Pub/Sub.
* NATS.

#### 🗎 Message Queue vs Event Streaming

| Feature | Message Queue | Event Streaming |
|---|---|---|
| Primary purpose | Distribute work | Record and distribute event streams |
| Consumption | Often task-oriented | Often continuous stream processing |
| Retention | Frequently removed after acknowledgment | Can retain events for replay |
| Consumers | Workers or subscribers | Independent consumer groups |
| Common example | RabbitMQ | Apache Kafka |

The actual behavior depends on the technology and configuration. Modern messaging systems may support capabilities from both categories.

Recommended resources:

* [RabbitMQ Documentation](https://www.rabbitmq.com/docs) — Message queues and messaging patterns.
* [Apache Kafka Documentation](https://kafka.apache.org/documentation/) — Distributed event streaming.
* [NATS Documentation](https://docs.nats.io/) — Messaging and distributed communication.
* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/) — Event stream processing with Redis.

**Learning milestone:** Design an asynchronous order-processing workflow using a message broker, retry handling, and dead-letter processing.

### 🖆 Stage 9: Reliability, Availability, and Fault Tolerance

Learn how to keep applications operational despite failures.

Topics:

* Reliability engineering.
* High availability.
* Fault tolerance.
* Redundancy.
* Failover.
* Disaster recovery.
* Health checks.
* Heartbeats.
* Circuit breakers.
* Bulkheads.
* Timeouts.
* Retry policies.
* Exponential backoff.
* Jitter.
* Graceful degradation.
* Load shedding.
* Replication.
* Recovery procedures.
* Backup strategies.
* Recovery Point Objective (RPO).
* Recovery Time Objective (RTO).
* Service Level Indicators (SLIs).
* Service Level Objectives (SLOs).
* Service Level Agreements (SLAs).

#### 🗎 Circuit Breaker Pattern

A circuit breaker prevents repeated calls to a failing dependency.

Common states:

* **Closed:** Requests are allowed.
* **Open:** Requests are rejected or fail fast.
* **Half-open:** A limited number of test requests are allowed to determine whether recovery has occurred.

#### 🗎 High Availability

High availability reduces service interruption through redundancy, health monitoring, and automated recovery.

Common techniques:

* Multiple application instances.
* Database replication.
* Load balancing.
* Multiple availability zones.
* Automated failover.
* Tested disaster recovery procedures.

Recommended resources:

* [Google SRE Book](https://sre.google/sre-book/table-of-contents/) — Site Reliability Engineering principles and practices.
* [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) — Practical reliability engineering exercises.
* [AWS Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) — Reliability design guidance.
* [Microsoft Azure Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/) — Reliability principles and architecture recommendations.

**Learning milestone:** Design a system that handles instance failures, dependency outages, retries, and recovery scenarios.

### 🖆 Stage 10: Security Architecture

Understand how to protect applications, infrastructure, data, and communication channels.

Topics:

* Security by design.
* Threat modeling.
* Authentication.
* Authorization.
* Role-Based Access Control (RBAC).
* Attribute-Based Access Control (ABAC).
* Identity management.
* OAuth 2.0.
* OpenID Connect.
* JSON Web Tokens (JWT).
* Session management.
* TLS and HTTPS.
* Encryption at rest.
* Encryption in transit.
* Secrets management.
* API security.
* Input validation.
* SQL injection.
* Cross-Site Scripting (XSS).
* Cross-Site Request Forgery (CSRF).
* Rate limiting.
* Network segmentation.
* Least privilege.
* Audit logging.
* Security monitoring.

Recommended resources:

* [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Common web application security risks.
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — Practical security implementation guidance.
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — Cybersecurity risk management framework.
* [Microsoft Security Architecture](https://learn.microsoft.com/en-us/security/) — Security design and implementation guidance.
* [AWS Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) — Cloud security architecture principles.

**Learning milestone:** Design an application with secure authentication, authorization, encrypted communication, secrets management, and audit logging.

### 🖆 Stage 11: Observability and Monitoring

Learn how to understand application behavior through telemetry.

Topics:

* Logging.
* Metrics.
* Distributed tracing.
* Application Performance Monitoring (APM).
* Infrastructure monitoring.
* Health checks.
* Alerting.
* Dashboards.
* Error tracking.
* Request correlation.
* Trace context propagation.
* Service dependency mapping.
* Log aggregation.
* Performance profiling.
* SLI and SLO monitoring.

#### 🗎 Three Pillars of Observability

**Logs**

Record discrete events and application activity.

**Metrics**

Measure numerical values over time, such as request rate, error rate, CPU usage, and latency.

**Traces**

Show how requests travel across multiple services and dependencies.

Recommended tools:

* [OpenTelemetry](https://opentelemetry.io/docs/) — Vendor-neutral observability instrumentation.
* [Prometheus](https://prometheus.io/docs/introduction/overview/) — Metrics collection and monitoring.
* [Grafana](https://grafana.com/docs/) — Dashboards and visualization.
* [Elastic Observability](https://www.elastic.co/observability) — Logs, metrics, and application monitoring.
* [Jaeger](https://www.jaegertracing.io/docs/) — Distributed tracing.

**Learning milestone:** Instrument a multi-service application with structured logs, metrics, traces, and useful alerts.

### 🖆 Stage 12: Cloud and Infrastructure Architecture

Understand how modern systems are deployed and operated in production environments.

Topics:

* Cloud computing fundamentals.
* Infrastructure as a Service (IaaS).
* Platform as a Service (PaaS).
* Software as a Service (SaaS).
* Public, private, and hybrid cloud.
* Virtual machines.
* Containers.
* Container orchestration.
* Kubernetes.
* Reverse proxies.
* API gateways.
* DNS.
* Networking.
* Infrastructure as Code (IaC).
* Configuration management.
* CI/CD.
* Deployment strategies.
* Autoscaling.
* Multi-region architecture.
* Cloud storage.
* Cost optimization.

Recommended resources:

* [AWS Architecture Center](https://aws.amazon.com/architecture/) — AWS architecture references and patterns.
* [Google Cloud Architecture Center](https://cloud.google.com/architecture) — Cloud architecture guidance.
* [Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) — Azure reference architectures.
* [Kubernetes Documentation](https://kubernetes.io/docs/home/) — Container orchestration concepts.
* [Terraform Documentation](https://developer.hashicorp.com/terraform/docs) — Infrastructure as Code.
* [Docker Documentation](https://docs.docker.com/) — Containerization fundamentals.

**Learning milestone:** Design and deploy a production-style application using containers, automated deployment, monitoring, and cloud infrastructure.

# 🗁 System Design Concepts and Reference Table

The following concepts frequently appear in system architecture discussions.

| Concept | Purpose | Example |
|---|---|---|
| Load balancing | Distribute incoming requests | NGINX, HAProxy |
| Caching | Reduce repeated computation and data access | Redis |
| CDN | Deliver content closer to users | Cloudflare |
| Database replication | Maintain multiple data copies | PostgreSQL replication |
| Sharding | Distribute data across partitions or nodes | Database sharding |
| Message queue | Decouple asynchronous workloads | RabbitMQ |
| Event streaming | Distribute persistent event streams | Apache Kafka |
| API gateway | Centralize API entry and policies | Kong |
| Service discovery | Locate service instances | Consul |
| Circuit breaker | Limit cascading dependency failures | Resilience4j |
| Object storage | Store files and unstructured objects | Amazon S3 |
| Observability | Monitor system behavior | OpenTelemetry |
| Container orchestration | Manage container workloads | Kubernetes |

# 🗁 Recommended System Design Courses and Platforms

These platforms offer different types of learning material. Some provide structured university courses, while others focus on architecture guidance, practical labs, or interview preparation.

### 🖆 University-Level Courses

**[MIT OpenCourseWare](https://ocw.mit.edu/)**

Provides free university course materials, lectures, and assignments.

Recommended study areas:

* Distributed systems.
* Computer networks.
* Database systems.
* Computer systems.
* Algorithms.
* Software engineering.

**[Stanford Online](https://online.stanford.edu/)**

Provides university-level courses and educational materials in computer science and engineering.

Recommended study areas:

* Distributed systems.
* Computer networking.
* Database systems.
* Software engineering.
* Cloud computing.

**[Coursera](https://www.coursera.org/)**

Provides university and industry courses covering:

* Software architecture.
* Cloud architecture.
* Distributed systems.
* System design.
* Microservices.
* Software engineering.

Some courses offer free access to selected learning materials, while certificates and other features may require payment.

**[edX](https://www.edx.org/)**

Provides academic and professional courses covering:

* Computer science.
* Software architecture.
* Distributed computing.
* Cloud technologies.
* Engineering principles.

Course access, certificates, and assessment options vary.

### 🖆 Architecture and Design Resources

**[Microsoft Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)**

* Reference architectures.
* Architecture patterns.
* Cloud design principles.
* Reliability and performance guidance.
* Security recommendations.

**[AWS Architecture Center](https://aws.amazon.com/architecture/)**

* Architecture diagrams.
* Reference solutions.
* Design patterns.
* Well-Architected guidance.
* Infrastructure examples.

**[Google Cloud Architecture Center](https://cloud.google.com/architecture)**

* System architecture examples.
* Cloud design patterns.
* Data processing architectures.
* Scalability and reliability guidance.

**[Martin Fowler](https://martinfowler.com/)**

* Software architecture.
* Microservices.
* Refactoring.
* Domain-driven design.
* Enterprise application patterns.

### 🖆 System Design Interview Preparation

**[System Design Primer](https://github.com/donnemartin/system-design-primer)**

* Open-source system design learning repository.
* Scalability concepts.
* Architecture examples.
* Distributed systems fundamentals.
* Interview preparation exercises.

**[Hello Interview](https://www.hellointerview.com/)**

* System design interview preparation.
* Architecture walkthroughs.
* Design exercises.
* Interview-focused explanations.

**[ByteByteGo](https://bytebytego.com/)**

* System design explanations.
* Architecture diagrams.
* Distributed systems concepts.
* Interview preparation material.

**[High Scalability](http://highscalability.com/)**

* Large-scale system architecture discussions.
* Architecture case studies.
* Engineering lessons from production systems.

Interview preparation resources are useful for practicing architecture discussions, but they should complement—not replace—deeper study of distributed systems, databases, networking, and reliability engineering.

# 🗁 Practical System Design Exercises

System design is best learned by repeatedly designing systems with different requirements and constraints.

For every exercise:

* Identify functional requirements.
* Identify non-functional requirements.
* Estimate traffic and storage requirements.
* Define API contracts.
* Design the data model.
* Draw the high-level architecture.
* Identify bottlenecks.
* Consider failure scenarios.
* Explain architectural trade-offs.

### 🖆 Exercise 1: URL Shortener

Design a service that converts long URLs into short links.

Functional requirements:

* Create a short URL.
* Redirect users to the original URL.
* Support optional expiration.
* Allow users to manage their links.

Non-functional requirements:

* Low redirect latency.
* High availability.
* Unique short codes.
* Efficient read performance.

Topics to practice:

* REST API design.
* Key-value storage.
* Hash generation.
* Collision handling.
* Caching.
* Database indexing.
* Read-heavy workload optimization.

### 🖆 Exercise 2: Rate Limiting Service

Design a service that restricts the number of requests a client can make within a time window.

Functional requirements:

* Identify clients.
* Apply configurable limits.
* Track request counts.
* Allow different limits for different users or APIs.

Topics to practice:

* Fixed window algorithm.
* Sliding window algorithm.
* Token bucket algorithm.
* Leaky bucket algorithm.
* Redis.
* Distributed counters.
* Atomic operations.
* API gateway integration.

### 🖆 Exercise 3: E-Commerce Platform

Design an online shopping application.

Functional requirements:

* User registration and authentication.
* Product catalog.
* Product search.
* Shopping cart.
* Order placement.
* Payment processing.
* Order tracking.
* Inventory management.

Topics to practice:

* Modular architecture.
* Database schema design.
* REST APIs.
* Caching.
* Search indexing.
* Message queues.
* Payment integration.
* Transaction management.
* Inventory consistency.

### 🖆 Exercise 4: Real-Time Chat Application

Design a messaging platform that supports one-to-one and group conversations.

Functional requirements:

* User authentication.
* One-to-one messaging.
* Group messaging.
* Message history.
* Delivery status.
* Online presence.
* Notifications.

Topics to practice:

* WebSockets.
* Message queues.
* Connection management.
* Message persistence.
* Ordering.
* Delivery guarantees.
* Presence tracking.
* Horizontal scaling.

### 🖆 Exercise 5: Video Streaming Platform

Design a service that allows users to upload and stream videos.

Functional requirements:

* Upload videos.
* Process uploaded files.
* Generate multiple resolutions.
* Stream content.
* Search videos.
* Manage metadata.

Topics to practice:

* Object storage.
* Video transcoding.
* Background processing.
* Message queues.
* CDN.
* Metadata databases.
* Adaptive bitrate streaming.
* Content delivery optimization.

### 🖆 Exercise 6: Social Media Platform

Design a platform where users publish content and interact with other users.

Functional requirements:

* User profiles.
* Follow relationships.
* Create posts.
* Like and comment.
* Generate feeds.
* Notifications.
* Search users and content.

Topics to practice:

* Relational and NoSQL data models.
* Feed generation.
* Fan-out strategies.
* Caching.
* Event-driven architecture.
* Search indexing.
* Graph relationships.
* Distributed processing.

### 🖆 Exercise 7: Notification System

Design a system that sends notifications through multiple channels.

Functional requirements:

* Send email notifications.
* Send SMS notifications.
* Send push notifications.
* Manage user preferences.
* Track delivery status.
* Retry failed notifications.

Topics to practice:

* Message queues.
* Worker services.
* Retry policies.
* Dead-letter queues.
* Idempotency.
* Rate limiting.
* Provider integration.
* Delivery monitoring.

# 🗁 Practical Architecture Design Workflow

Use a consistent workflow for system design exercises and real engineering projects.

### 🖆 Step 1: Clarify Requirements

Identify the users, business goals, features, constraints, and expected workload.

Document:

* Functional requirements.
* Non-functional requirements.
* Assumptions.
* Constraints.
* Out-of-scope features.

### 🖆 Step 2: Estimate Capacity

Estimate the system's expected workload.

Consider:

* Daily active users.
* Requests per second.
* Peak traffic.
* Read-to-write ratio.
* Average request size.
* Data retention period.
* Storage growth.
* Bandwidth requirements.

For example, if a system receives 10 million requests per day:

$$
\text{Average RPS} = \frac{10,000,000}{86,400}
$$

$$
\text{Average RPS} \approx 115.74
$$

Average request rate is not the same as peak request rate. Capacity planning must account for traffic distribution and bursts.

### 🖆 Step 3: Define API Contracts

Identify the operations the system must support.

For each endpoint, document:

* HTTP method.
* URL.
* Request parameters.
* Request body.
* Response structure.
* Authentication requirements.
* Authorization rules.
* Error responses.
* Rate limits.

### 🖆 Step 4: Design the Data Model

Identify entities, relationships, constraints, and access patterns.

Consider:

* Relational schema.
* Primary and foreign keys.
* Indexes.
* Transaction boundaries.
* Data ownership.
* Retention policies.
* Replication requirements.

### 🖆 Step 5: Create the High-Level Architecture

Identify the major components and their communication paths.

Example:

```mermaid
flowchart TD
    Client[Web or Mobile Client]
    CDN[Content Delivery Network]
    LB[Load Balancer]
    API[API Gateway]
    App[Application Services]
    Cache[(Redis Cache)]
    DB[(Primary Database)]
    Queue[Message Broker]
    Worker[Background Workers]
    Storage[(Object Storage)]

    Client --> CDN
    CDN --> LB
    LB --> API
    API --> App
    App --> Cache
    App --> DB
    App --> Queue
    Queue --> Worker
    Worker --> DB
    Worker --> Storage
```

### 🖆 Step 6: Identify Bottlenecks

Analyze possible limitations:

* CPU-intensive operations.
* Memory consumption.
* Database query performance.
* Network latency.
* Connection limits.
* Storage throughput.
* Queue backlog.
* External service dependencies.

### 🖆 Step 7: Design Failure Handling

Determine what happens when components fail.

Consider:

* Application instance failure.
* Database unavailability.
* Cache outage.
* Message broker failure.
* Network partition.
* Third-party API failure.
* Storage outage.
* Traffic spikes.

### 🖆 Step 8: Define Security and Observability

Specify:

* Authentication.
* Authorization.
* Encryption.
* Secrets management.
* Audit logging.
* Metrics.
* Distributed tracing.
* Alerting.
* Health checks.

### 🖆 Step 9: Evaluate Trade-Offs

Explain why a particular solution is appropriate.

Examples:

* SQL versus NoSQL.
* Synchronous versus asynchronous communication.
* Strong versus eventual consistency.
* Monolith versus microservices.
* Read replicas versus sharding.
* Caching versus direct database access.
* Simplicity versus operational flexibility.

### 🖆 Step 10: Document the Architecture

Produce:

* Architecture overview.
* Component responsibilities.
* API contracts.
* Data model.
* Deployment architecture.
* Security considerations.
* Failure-handling strategy.
* Capacity assumptions.
* Architecture Decision Records (ADRs).

# 🗁 Suggested 16-Week Study Plan

This plan provides a structured path from architecture fundamentals to practical system design.

| Week | Topics | Practical Work |
|---|---|---|
| 1 | Software architecture fundamentals | Document quality attributes |
| 2 | Requirements and system modeling | Design a requirements document |
| 3 | Architectural styles and patterns | Compare monolith and microservices |
| 4 | API and service design | Design a REST API |
| 5 | Database architecture | Model an application database |
| 6 | Scalability and performance | Design load balancing and caching |
| 7 | Distributed systems | Study replication and consistency |
| 8 | Messaging and event-driven systems | Build an asynchronous workflow |
| 9 | Reliability and fault tolerance | Design failure recovery |
| 10 | Security architecture | Create a threat model |
| 11 | Observability | Add metrics, logs, and traces |
| 12 | Cloud and infrastructure | Design deployment architecture |
| 13 | URL shortener and rate limiter | Complete two small designs |
| 14 | E-commerce and chat systems | Complete two medium designs |
| 15 | Video streaming or social media | Complete one large design |
| 16 | Final architecture project | Document and review the complete system |

### 🖆 Recommended Weekly Routine

A balanced weekly routine should combine theory, diagramming, implementation, and architectural review.

| Activity | Suggested Time |
|---|---:|
| Concept learning | 3 hours |
| Architecture reading | 2 hours |
| Diagramming and design exercises | 3 hours |
| Practical implementation | 3 hours |
| Review and documentation | 1 hour |
| **Total** | **12 hours** |

The schedule is flexible. Prioritize understanding and practical application rather than completing topics as quickly as possible.

# 🗁 Architecture Documentation and Tools

System design requires clear communication. Use diagrams, specifications, and written decisions to make architecture understandable.

### 🖆 Diagramming Tools

* [Mermaid](https://mermaid.js.org/) — Text-based diagrams for Markdown documentation.
* [PlantUML](https://plantuml.com/) — UML and architecture diagrams.
* [diagrams.net](https://www.diagrams.net/) — Visual diagram editor.
* [Structurizr](https://structurizr.com/) — C4 architecture modeling.
* [Excalidraw](https://excalidraw.com/) — Collaborative sketching and architecture diagrams.

### 🖆 API Design Tools

* [Swagger Editor](https://editor.swagger.io/) — OpenAPI specification editor.
* [Postman](https://www.postman.com/) — API development and testing.
* [Insomnia](https://insomnia.rest/) — API client and development environment.

### 🖆 Architecture Documentation Standards

Learn to create:

* System context diagrams.
* Container diagrams.
* Component diagrams.
* Deployment diagrams.
* Sequence diagrams.
* Data flow diagrams.
* Entity relationship diagrams.
* Network diagrams.
* Architecture Decision Records.

The [C4 Model](https://c4model.com/) is particularly useful for communicating architecture at different levels of detail.

# 🗁 Common System Design Mistakes

Avoid these mistakes when designing software systems:

* Starting implementation before understanding requirements.
* Designing for hypothetical traffic without workload estimates.
* Choosing microservices without a clear business or technical need.
* Treating scalability as the only quality attribute.
* Ignoring operational complexity.
* Using caching without an invalidation strategy.
* Ignoring database access patterns.
* Assuming retries always improve reliability.
* Retrying non-idempotent operations without protection.
* Ignoring network failures.
* Assuming distributed transactions are simple.
* Neglecting observability.
* Treating security as a final development step.
* Ignoring infrastructure and operational costs.
* Overengineering a system before understanding its actual needs.
* Failing to document architectural decisions.

A good architecture is not necessarily the most complex architecture. It is the architecture that satisfies the requirements with appropriate complexity, cost, and operational effort.

# 🗁 Skills Completion Checklist

Use this checklist to track your progress.

### 🖆 Architecture Fundamentals

* [ ] Understand software architecture and system design.
* [ ] Identify functional and non-functional requirements.
* [ ] Understand coupling and cohesion.
* [ ] Evaluate architecture quality attributes.
* [ ] Compare monolithic and distributed architectures.
* [ ] Understand modular and layered architecture.

### 🖆 Requirements and Modeling

* [ ] Gather and document requirements.
* [ ] Define system boundaries.
* [ ] Estimate workload and capacity.
* [ ] Create context diagrams.
* [ ] Create component and deployment diagrams.
* [ ] Document architectural decisions.

### 🖆 APIs and Services

* [ ] Design REST APIs.
* [ ] Understand API versioning.
* [ ] Implement pagination and filtering.
* [ ] Understand authentication and authorization.
* [ ] Understand rate limiting and idempotency.
* [ ] Understand asynchronous communication.

### 🖆 Data Architecture

* [ ] Design relational database schemas.
* [ ] Understand NoSQL database categories.
* [ ] Understand indexing and query optimization.
* [ ] Understand transactions and ACID.
* [ ] Understand replication and sharding.
* [ ] Understand data consistency models.

### 🖆 Scalability and Distributed Systems

* [ ] Understand vertical and horizontal scaling.
* [ ] Design load-balanced applications.
* [ ] Understand caching strategies.
* [ ] Understand message queues.
* [ ] Understand event-driven architecture.
* [ ] Understand CAP theorem and its trade-offs.
* [ ] Understand retries, timeouts, and circuit breakers.
* [ ] Understand distributed failure scenarios.

### 🖆 Reliability and Security

* [ ] Understand high availability.
* [ ] Understand fault tolerance.
* [ ] Define RPO and RTO.
* [ ] Understand disaster recovery.
* [ ] Apply secure authentication and authorization.
* [ ] Understand encryption and secrets management.
* [ ] Apply security principles to API design.

### 🖆 Operations and Observability

* [ ] Understand structured logging.
* [ ] Understand metrics and distributed tracing.
* [ ] Define useful SLIs and SLOs.
* [ ] Design monitoring and alerting.
* [ ] Understand containerized deployment.
* [ ] Understand CI/CD and infrastructure as code.
* [ ] Evaluate operational costs.

### 🖆 Practical Projects

* [ ] Design a URL shortener.
* [ ] Design a rate limiting service.
* [ ] Design an e-commerce platform.
* [ ] Design a real-time chat application.
* [ ] Design a notification system.
* [ ] Complete a documented architecture project.

# 🗁 Course Completion Criteria

Consider this learning path complete when you can:

1. Translate business requirements into technical architecture requirements.
2. Design clear system boundaries and component responsibilities.
3. Select suitable architectural styles and patterns.
4. Design APIs and data models for application services.
5. Estimate traffic, storage, and infrastructure requirements.
6. Explain scalability, caching, and load balancing strategies.
7. Understand distributed systems and consistency trade-offs.
8. Design asynchronous workflows using messaging systems.
9. Account for reliability, security, and observability.
10. Identify architectural bottlenecks and failure scenarios.
11. Document architecture decisions and explain their trade-offs.
12. Complete an end-to-end system design with clear technical documentation.

The ultimate objective is to develop the ability to design systems that solve real business problems while balancing performance, scalability, reliability, security, maintainability, and cost.
