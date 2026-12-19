# Backend Development Terms

A practical glossary of backend development concepts, server-side architecture, application logic, data processing, authentication, authorization, caching, messaging, and distributed systems.

This reference is intended for developers, software engineers, and architects working with backend applications, APIs, databases, and production infrastructure.

# 🗁 Backend Fundamentals

### 🖆 Backend

The server-side part of an application responsible for processing requests, executing business logic, managing data, enforcing security, and communicating with external services.

### 🖆 Backend Development

The process of designing, building, testing, deploying, and maintaining server-side applications and services.

### 🖆 Server

A computer or software process that provides resources, data, or functionality to other computers or applications over a network.

### 🖆 Client

An application or device that sends requests to a server and consumes its responses.

### 🖆 Client-Server Architecture

An architectural model in which clients request services and servers process those requests.

### 🖆 Server-Side Processing

Execution of application logic on a server rather than in the user's browser or client device.

### 🖆 Business Logic

The rules and operations that define how an application processes information and implements its business requirements.

### 🖆 Domain Logic

The rules and behaviors that represent the core concepts and requirements of a particular business domain.

### 🖆 Application Logic

The code responsible for coordinating application operations, processing requests, and connecting different components.

### 🖆 Data Layer

The application component responsible for storing, retrieving, updating, and deleting data.

### 🖆 Presentation Layer

The layer responsible for handling how application information is presented or delivered to clients. In backend systems, this commonly includes API responses and serialization.

### 🖆 Service Layer

A layer that coordinates business operations and provides reusable application functionality.

### 🖆 Repository

An abstraction that encapsulates data access operations and separates persistence logic from business logic.

### 🖆 Dependency

A library, package, service, or component that another software component requires to function.

### 🖆 Dependency Injection

A design technique in which dependencies are supplied to a component instead of being created directly inside it.

### 🖆 Inversion of Control

A design principle in which control over object creation, execution, or dependency management is transferred to a framework or external component.

### 🖆 Middleware

A component that processes requests or responses as they pass through an application pipeline.

Common middleware responsibilities include authentication, logging, request parsing, rate limiting, and error handling.

### 🖆 Request Lifecycle

The sequence of operations performed when an application receives and processes a request.

```mermaid
flowchart TD
    A[Incoming Request] --> B[Request Middleware]
    B --> C[Routing]
    C --> D[Controller or Handler]
    D --> E[Service Layer]
    E --> F[Repository or Data Access]
    F --> G[Database or External Service]
    G --> H[Response Construction]
    H --> I[Response Middleware]
    I --> J[Outgoing Response]
```

### 🖆 Controller

A component responsible for receiving incoming requests, validating request-level information, invoking application services, and returning responses.

### 🖆 Handler

A function or component responsible for processing a particular event, request, or operation.

### 🖆 Dispatcher

A component that determines which handler or operation should process a request or event.

### 🖆 Interceptor

A component that can inspect, modify, or control execution before or after another operation.

### 🖆 Hook

A predefined extension point that allows custom functionality to execute during an application's lifecycle.

### 🖆 Plugin

An independently developed component that extends an application's functionality through an extension mechanism.

### 🖆 Framework

A reusable software structure that provides conventions, libraries, and tools for developing applications.

### 🖆 Runtime

The environment responsible for executing application code.

Examples include Node.js, the Java Virtual Machine, and the .NET runtime.

### 🖆 Runtime Environment

The complete execution context required by an application, including its runtime, configuration, dependencies, and supporting resources.

# 🗁 API and Service Architecture

### 🖆 API

An Application Programming Interface is a defined contract through which software components communicate and exchange information.

### 🖆 API Endpoint

A specific address and HTTP method combination through which an API exposes an operation or resource.

Example:

```http
GET /api/v1/users/42
```

### 🖆 API Contract

A formal description of an API's available operations, request formats, response structures, authentication requirements, and error behavior.

### 🖆 API Versioning

A technique for managing changes to an API while maintaining compatibility for existing clients.

Common approaches include:

* URI versioning: `/api/v1/users`
* Header versioning
* Query parameter versioning
* Media type versioning

### 🖆 REST

Representational State Transfer is an architectural style for distributed systems that commonly uses HTTP methods and resource-oriented URLs.

### 🖆 RESTful API

An API designed around REST principles, including resource identification, stateless communication, and a uniform interface.

### 🖆 GraphQL

A query language and execution model for APIs that allows clients to request specific fields from a structured data graph.

### 🖆 gRPC

A high-performance remote procedure call framework that commonly uses Protocol Buffers for interface definitions and serialization.

### 🖆 RPC

Remote Procedure Call is a communication mechanism that allows one application to invoke a procedure or operation in another process or system.

### 🖆 Webhook

An HTTP callback through which one application sends an event notification to another application when a particular event occurs.

### 🖆 API Gateway

A service that acts as an entry point for API requests and can provide routing, authentication, rate limiting, monitoring, and request transformation.

### 🖆 Backend for Frontend (BFF)

An architectural pattern in which separate backend services are designed to serve the specific needs of different frontend applications.

### 🖆 Reverse Proxy

A server that receives client requests and forwards them to one or more backend servers.

### 🖆 Forward Proxy

A proxy that forwards requests on behalf of clients, commonly providing access control, filtering, or network-level privacy.

### 🖆 Load Balancer

A component that distributes incoming requests across multiple backend instances to improve availability, scalability, and resource utilization.

### 🖆 Service Discovery

A mechanism through which services locate other services dynamically in a distributed environment.

### 🖆 Service Registry

A directory that stores information about available service instances and their network locations.

### 🖆 API Aggregation

The process of combining information from multiple services into a single response.

### 🖆 API Composition

An approach in which an application combines operations or data from multiple services to fulfill a higher-level request.

### 🖆 Microservices

An architectural style in which an application is divided into independently deployable services organized around business capabilities.

### 🖆 Monolithic Architecture

An architecture in which an application is developed and deployed as a single cohesive unit.

### 🖆 Modular Monolith

A monolithic application internally organized into well-defined modules with explicit responsibilities and boundaries.

### 🖆 Service-Oriented Architecture (SOA)

An architectural approach that organizes application functionality into reusable services communicating through defined interfaces.

### 🖆 Distributed System

A system composed of multiple independent computers or services that communicate and coordinate to perform shared operations.

### 🖆 Distributed Architecture

An architectural model in which application responsibilities and resources are distributed across multiple processes, machines, or services.

### 🖆 Inter-Service Communication

Communication between independent services through HTTP, RPC, messaging systems, or other protocols.

### 🖆 Synchronous Communication

A communication model in which the caller waits for the requested operation to complete or return a response.

### 🖆 Asynchronous Communication

A communication model in which the caller does not need to wait for the entire operation to complete.

### 🖆 Service Boundary

A defined separation between services or modules that establishes ownership of responsibilities, data, and behavior.

### 🖆 Bounded Context

A concept from Domain-Driven Design that defines the boundary within which a particular domain model and its terminology apply.

### 🖆 Domain-Driven Design (DDD)

An approach to software design that emphasizes modeling complex business domains and aligning software structure with domain concepts.

# 🗁 Database and Data Access

### 🖆 Database

An organized collection of data managed by a database management system.

### 🖆 DBMS

A Database Management System is software responsible for defining, storing, querying, and managing databases.

### 🖆 RDBMS

A Relational Database Management System stores structured data in related tables and commonly uses SQL.

### 🖆 NoSQL Database

A broad category of databases that use data models other than the traditional relational table model.

Examples include document, key-value, wide-column, and graph databases.

### 🖆 ORM

Object-Relational Mapping is a technique that maps relational database structures to programming language objects.

### 🖆 ODM

Object-Document Mapping is a technique that maps document database records to programming language objects.

### 🖆 Query Builder

A library or abstraction that constructs database queries programmatically.

### 🖆 Raw Query

A database query written directly in the database's query language rather than through an ORM or query builder.

### 🖆 CRUD

The four fundamental data operations:

* Create
* Read
* Update
* Delete

### 🖆 Data Access Layer

A component responsible for communicating with a data source and isolating database operations from other application logic.

### 🖆 Connection Pool

A collection of reusable database connections maintained to reduce the overhead of repeatedly establishing connections.

### 🖆 Connection Pooling

The practice of reusing established database connections instead of creating a new connection for every operation.

### 🖆 Database Transaction

A group of database operations treated as a logical unit of work.

### 🖆 ACID

A set of properties that help ensure reliable database transactions:

* Atomicity
* Consistency
* Isolation
* Durability

### 🖆 Atomicity

The transaction property that ensures all operations in a transaction succeed together or are rolled back.

### 🖆 Consistency

The transaction property that ensures committed operations preserve defined database constraints and integrity rules.

### 🖆 Isolation

The transaction property that controls how concurrent transactions interact with each other's intermediate changes.

### 🖆 Durability

The transaction property that ensures committed changes survive failures according to the database's durability guarantees.

### 🖆 Isolation Level

A database configuration that determines how transaction operations observe concurrent changes.

Common SQL isolation levels include:

* Read Uncommitted
* Read Committed
* Repeatable Read
* Serializable

Actual behavior and available levels vary by database engine.

### 🖆 Deadlock

A situation in which two or more transactions wait indefinitely for resources held by one another.

### 🖆 Optimistic Locking

A concurrency-control technique that allows operations to proceed without initially locking records and detects conflicting updates during commit or validation.

### 🖆 Pessimistic Locking

A concurrency-control technique that locks resources before modification to prevent conflicting operations.

### 🖆 Database Index

A data structure that improves the efficiency of retrieving records at the cost of additional storage and write overhead.

### 🖆 Database Migration

A version-controlled change to database structure or data, such as creating tables, adding columns, or modifying constraints.

### 🖆 Schema

The defined structure of a database, including tables, columns, relationships, indexes, and constraints.

### 🖆 Schema Migration

A migration that changes the structure or definition of a database.

### 🖆 Seed Data

Initial or sample data inserted into a database for development, testing, or application initialization.

### 🖆 Database Seeding

The process of inserting predefined records into a database.

### 🖆 Data Integrity

The accuracy, consistency, and validity of stored data throughout its lifecycle.

### 🖆 Referential Integrity

A database property that ensures relationships between records remain valid, commonly enforced through foreign keys.

### 🖆 Foreign Key

A database constraint that establishes a relationship between a column or set of columns and a referenced key.

### 🖆 N+1 Query Problem

A performance problem in which an application executes one query to retrieve a collection and then executes an additional query for each individual record.

### 🖆 Eager Loading

A data retrieval technique that loads related records as part of an initial query or a planned set of queries.

### 🖆 Lazy Loading

A data retrieval technique that loads related records only when they are accessed.

### 🖆 Database Replication

The process of maintaining copies of database data across multiple database instances.

### 🖆 Primary Database

A database instance that accepts authoritative writes in a replication architecture.

### 🖆 Read Replica

A replicated database instance commonly used to serve read operations and reduce load on the primary database.

### 🖆 Database Sharding

A technique that horizontally partitions data across multiple database instances.

### 🖆 Partitioning

Dividing a database table or dataset into smaller logical or physical sections.

### 🖆 Database Backup

A copy of database data and, where applicable, related configuration or transaction information that can be used for recovery.

### 🖆 Point-in-Time Recovery (PITR)

A recovery technique that restores a database to a specific moment using a base backup and transaction logs or equivalent recovery data.

### 🖆 Change Data Capture (CDC)

A technique for identifying and publishing database changes as they occur.

### 🖆 Data Serialization

The process of converting data structures into a format suitable for storage or transmission.

### 🖆 Data Deserialization

The process of reconstructing data structures from a serialized representation.

# 🗁 Authentication and Authorization

### 🖆 Authentication

The process of verifying the identity of a user, service, or system.

### 🖆 Authorization

The process of determining whether an authenticated identity is permitted to perform a particular operation.

### 🖆 Identity

A representation of a user, service, or system within an application or identity management system.

### 🖆 Principal

An entity whose identity is recognized by a security system and to which permissions can be assigned.

### 🖆 Credentials

Information used to establish or verify identity, such as passwords, API keys, certificates, or cryptographic tokens.

### 🖆 Password Hashing

The process of transforming a password into a one-way representation using a password-hashing algorithm.

Password storage should use dedicated password-hashing algorithms such as Argon2id, scrypt, or bcrypt, with appropriate parameters.

### 🖆 Password Salting

Adding a unique random value to a password before hashing to make precomputed attacks less effective.

### 🖆 Multi-Factor Authentication (MFA)

An authentication method requiring evidence from multiple independent factor categories.

Common factor categories include:

* Something the user knows
* Something the user possesses
* Something the user is

### 🖆 Two-Factor Authentication (2FA)

An authentication method requiring two distinct authentication factors.

### 🖆 Single Sign-On (SSO)

An authentication arrangement that allows users to access multiple applications through a shared identity provider.

### 🖆 Identity Provider (IdP)

A service responsible for authenticating identities and providing identity information to connected applications.

### 🖆 Access Token

A credential that grants access to a protected resource within a defined scope and validity period.

### 🖆 Refresh Token

A credential used to obtain a new access token without requiring the user to authenticate again.

### 🖆 JWT

JSON Web Token is a compact token format that represents claims and can be digitally signed or encrypted.

A signed JWT is not automatically encrypted; its payload may be readable by anyone who obtains it.

### 🖆 Claims

Statements about an identity or other subject contained in a security token.

### 🖆 Scope

A defined set of permissions or access boundaries associated with an access token or authorization request.

### 🖆 Role-Based Access Control (RBAC)

An authorization model in which permissions are assigned to roles and users or other principals receive permissions through those roles.

### 🖆 Attribute-Based Access Control (ABAC)

An authorization model that evaluates attributes of the subject, resource, action, and environment when making access decisions.

### 🖆 Access Control List (ACL)

A list of permissions specifying which users or entities can access a particular resource.

### 🖆 Permission

An authorization rule that grants or denies a particular operation on a resource.

### 🖆 Session

A server-managed or client-associated representation of an authenticated interaction over a period of time.

### 🖆 Session Management

The process of creating, validating, maintaining, expiring, and invalidating user sessions.

### 🖆 Session ID

A unique identifier used to associate requests with a particular session.

### 🖆 Session Hijacking

An attack in which an unauthorized party obtains or uses another user's valid session credentials.

### 🖆 CSRF

Cross-Site Request Forgery is an attack that tricks an authenticated user's browser into submitting an unwanted request to an application.

### 🖆 CORS

Cross-Origin Resource Sharing is a browser security mechanism that uses HTTP headers to control which origins may access resources through cross-origin requests.

### 🖆 API Key

A credential used to identify or authorize an application or client when accessing an API.

API keys should be protected and should not be treated as a complete substitute for user authentication or fine-grained authorization.

### 🖆 OAuth 2.0

An authorization framework that allows applications to obtain limited access to protected resources through delegated authorization.

### 🖆 OpenID Connect (OIDC)

An identity layer built on OAuth 2.0 that provides standardized user authentication and identity information.

### 🖆 SAML

Security Assertion Markup Language is an XML-based standard commonly used for exchanging authentication and authorization information between identity providers and service providers.

### 🖆 Service Account

A non-human identity used by an application, process, or service to access other systems.

### 🖆 Secret Management

The secure storage, distribution, rotation, and control of sensitive credentials such as API keys, passwords, and certificates.

### 🖆 Credential Rotation

The process of replacing credentials periodically or after a security incident to reduce the impact of credential exposure.

# 🗁 Caching and Performance

### 🖆 Cache

A temporary or reusable storage layer that keeps frequently accessed data to reduce processing time or resource consumption.

### 🖆 Caching

The practice of storing reusable data or computed results so that future requests can be served more efficiently.

### 🖆 Cache Hit

An event in which a requested item is found in the cache.

### 🖆 Cache Miss

An event in which a requested item is not found in the cache and must be retrieved or computed elsewhere.

### 🖆 Cache Hit Ratio

The proportion of cache requests successfully served from the cache.

A higher hit ratio often indicates effective caching, although the usefulness of the metric depends on the workload and cache behavior.

### 🖆 Cache Invalidation

The process of removing or marking cached data as stale when its underlying source changes.

### 🖆 Cache Eviction

The process of removing cached entries to free capacity or enforce a cache replacement policy.

### 🖆 TTL

Time to Live is the duration for which a cached entry or other resource remains valid before expiring.

### 🖆 Cache Stampede

A situation in which many requests simultaneously attempt to regenerate the same expired or missing cache entry.

### 🖆 Cache Penetration

A condition in which repeated requests for nonexistent data bypass the cache and reach the underlying data source.

### 🖆 Cache Avalanche

A situation in which many cached entries expire around the same time, causing a sudden increase in requests to the underlying system.

### 🖆 Write-Through Cache

A caching strategy in which writes are synchronously propagated to both the cache and the underlying data store.

### 🖆 Write-Back Cache

A caching strategy in which writes are initially stored in the cache and propagated to the underlying data store later.

### 🖆 Cache-Aside

A caching strategy in which the application checks the cache first and loads missing data from the underlying data source.

### 🖆 Read-Through Cache

A caching strategy in which the cache automatically retrieves missing data from the underlying data source.

### 🖆 Distributed Cache

A cache shared across multiple application instances or processes.

### 🖆 In-Memory Cache

A cache that stores data in memory for fast access.

### 🖆 CDN

A Content Delivery Network is a geographically distributed network of servers that delivers content closer to users.

### 🖆 Response Compression

The process of reducing response payload size using compression algorithms such as gzip or Brotli.

### 🖆 Pagination

A technique for dividing a large result set into smaller portions.

### 🖆 Offset Pagination

A pagination technique that retrieves records using an offset and a page size.

### 🖆 Cursor Pagination

A pagination technique that uses a position marker to retrieve the next or previous portion of a result set.

### 🖆 Keyset Pagination

A pagination approach that uses ordered key values to locate the next set of records, often providing more stable performance for large datasets.

### 🖆 Lazy Evaluation

A programming technique in which a value or operation is evaluated only when needed.

### 🖆 Batch Processing

The execution of multiple records or operations together rather than individually.

### 🖆 Bulk Operation

An operation that performs multiple inserts, updates, deletes, or other actions in a single request or processing unit.

### 🖆 Connection Reuse

The practice of reusing established network or database connections to reduce connection setup overhead.

### 🖆 Keep-Alive

A mechanism that allows a network connection to remain available for multiple requests or data exchanges.

### 🖆 Backpressure

A mechanism that prevents a producer from overwhelming a consumer by controlling the rate of data production or transmission.

### 🖆 Throughput

The amount of work or data a system processes within a given period.

### 🖆 Latency

The time required for an operation or request to complete or produce a response.

### 🖆 Tail Latency

The latency experienced by the slowest portion of requests, commonly measured using high percentiles such as p95 and p99.

### 🖆 Concurrency

The ability of a system to manage multiple operations that are in progress during overlapping periods.

### 🖆 Parallelism

The simultaneous execution of multiple operations using multiple processing resources.

### 🖆 Resource Contention

Competition between processes or operations for limited resources such as CPU, memory, database connections, or locks.

# 🗁 Background Processing and Messaging

### 🖆 Background Job

A task executed outside the immediate request-response lifecycle, commonly to avoid blocking user-facing operations.

### 🖆 Job Queue

A data structure or service that stores tasks waiting to be processed by workers.

### 🖆 Message Queue

A communication mechanism that stores messages until consumers retrieve and process them.

### 🖆 Message Broker

A system responsible for receiving, routing, storing, and delivering messages between producers and consumers.

### 🖆 Producer

An application or component that creates and publishes messages or events.

### 🖆 Consumer

An application or component that receives and processes messages or events.

### 🖆 Worker

A process that executes background jobs or consumes messages from a queue.

### 🖆 Worker Pool

A group of worker processes or threads that execute tasks concurrently.

### 🖆 Task Scheduling

The process of determining when and how background tasks should execute.

### 🖆 Scheduler

A component that triggers tasks according to predefined times, intervals, or conditions.

### 🖆 Cron Job

A scheduled task configured through a cron-compatible scheduling system.

### 🖆 Retry

An attempt to execute a failed operation again.

### 🖆 Retry Policy

A set of rules that determines when and how failed operations should be retried.

### 🖆 Exponential Backoff

A retry strategy in which the waiting period increases exponentially between attempts.

### 🖆 Jitter

A random variation added to retry delays or scheduled execution times to prevent many clients from retrying simultaneously.

### 🖆 Dead-Letter Queue (DLQ)

A queue that stores messages that cannot be successfully processed after defined delivery or retry attempts.

### 🖆 Message Acknowledgment

A signal from a consumer indicating that a message has been received or processed according to the broker's acknowledgment model.

### 🖆 Message Delivery Guarantee

A guarantee describing how messages are delivered and processed.

Common delivery models include:

* At-most-once
* At-least-once
* Effectively-once processing through application-level controls

### 🖆 At-Most-Once Delivery

A delivery model in which a message is delivered zero or one time, meaning messages may be lost but are not intentionally redelivered.

### 🖆 At-Least-Once Delivery

A delivery model in which a message is retried until delivery is acknowledged, potentially resulting in duplicate processing.

### 🖆 Exactly-Once Semantics

A processing guarantee that aims to ensure an operation's effects occur exactly once within a defined system boundary.

End-to-end exactly-once behavior generally requires careful coordination of message delivery, state changes, and external side effects.

### 🖆 Idempotency

A property of an operation whereby repeating the same operation produces the same intended result as performing it once.

### 🖆 Idempotency Key

A unique identifier supplied with a request to help a server recognize repeated attempts and avoid duplicate processing.

### 🖆 Event

A record that something significant has happened within a system.

### 🖆 Event-Driven Architecture

An architectural style in which components communicate and coordinate through events.

### 🖆 Event Producer

A component that publishes events when relevant changes or actions occur.

### 🖆 Event Consumer

A component that subscribes to or receives events and performs corresponding actions.

### 🖆 Event Broker

A system that routes or distributes events between producers and consumers.

### 🖆 Event Streaming

The continuous production, storage, and processing of event records.

### 🖆 Event Sourcing

An architectural pattern in which application state is represented by a sequence of events rather than only by the latest stored state.

### 🖆 CQRS

Command Query Responsibility Segregation is an architectural pattern that separates operations that change state from operations that retrieve state.

### 🖆 Command

A request to perform an action or change application state.

### 🖆 Query

A request to retrieve information without intentionally changing application state.

### 🖆 Saga Pattern

A distributed transaction pattern that coordinates a sequence of local transactions and uses compensating actions to handle failures.

### 🖆 Compensating Transaction

An operation that counteracts the business effect of an earlier operation when a distributed workflow cannot complete successfully.

### 🖆 Transactional Outbox Pattern

A pattern that stores an application state change and an event record in the same local database transaction before publishing the event asynchronously.

### 🖆 Consumer Group

A group of consumers that coordinate to process messages or event partitions from a shared messaging system.

### 🖆 Partitioned Queue

A queue divided into multiple partitions to support parallel processing and distribution.

# 🗁 Distributed Systems and Reliability

### 🖆 Fault Tolerance

The ability of a system to continue providing an acceptable level of service despite component failures.

### 🖆 Resilience

The ability of a system to recover from failures and continue operating under changing or adverse conditions.

### 🖆 High Availability (HA)

A system design objective focused on minimizing service downtime through redundancy, failover, and recovery mechanisms.

### 🖆 Failover

The process of switching operations from a failed or unavailable component to a functioning alternative.

### 🖆 Failback

The process of returning operations to the original or preferred component after it becomes available again.

### 🖆 Redundancy

The use of additional components or resources to reduce the impact of individual failures.

### 🖆 Replication

Maintaining copies of data or services across multiple systems for availability, scalability, or recovery.

### 🖆 Eventual Consistency

A consistency model in which replicas may temporarily contain different values but are expected to converge if no new updates occur.

### 🖆 Strong Consistency

A consistency guarantee under which reads observe the latest committed write according to the system's consistency model.

### 🖆 Consistency Model

A set of rules describing how operations on shared data become visible across processes or replicas.

### 🖆 CAP Theorem

A distributed systems principle stating that during a network partition, a distributed data system cannot simultaneously guarantee both consistency and availability in the strict CAP sense.

### 🖆 Network Partition

A failure in which groups of nodes in a distributed system cannot communicate with one another.

### 🖆 Split Brain

A condition in which multiple parts of a distributed system independently believe they are authoritative or active.

### 🖆 Quorum

A minimum number of participating nodes or votes required to make a distributed decision.

### 🖆 Leader Election

A process through which distributed nodes select one node to coordinate certain operations.

### 🖆 Leader-Follower Architecture

An architecture in which one node coordinates or accepts authoritative operations while other nodes follow its state or decisions.

### 🖆 Consensus

A process through which distributed nodes agree on a shared value, decision, or sequence of operations.

### 🖆 Distributed Lock

A coordination mechanism that allows only an authorized participant to hold a lock across multiple processes or machines.

### 🖆 Lease

A time-limited grant of ownership or access to a resource that expires unless renewed.

### 🖆 Heartbeat

A periodic signal sent by a process or node to indicate that it is still operating.

### 🖆 Health Check

An operation used to determine whether an application, service, or dependency is functioning correctly.

### 🖆 Liveness Probe

A check that determines whether an application process is still alive and should continue running.

### 🖆 Readiness Probe

A check that determines whether an application instance is ready to receive traffic.

### 🖆 Circuit Breaker

A resilience pattern that temporarily blocks calls to an unhealthy dependency to prevent repeated failures and allow recovery.

### 🖆 Bulkhead Pattern

A resilience pattern that isolates resources or workloads so that failures in one area do not exhaust the resources of the entire system.

### 🖆 Timeout

A configured maximum duration after which an operation is stopped or treated as failed.

### 🖆 Graceful Degradation

The ability of an application to preserve essential functionality while reducing or disabling nonessential features during failures or overload.

### 🖆 Graceful Shutdown

A controlled termination process that stops accepting new work, completes or safely cancels ongoing operations, and releases resources.

### 🖆 Disaster Recovery (DR)

A set of strategies and procedures for restoring systems and data after major disruptions.

### 🖆 Recovery Point Objective (RPO)

The maximum acceptable amount of data loss measured in time after a disruptive incident.

### 🖆 Recovery Time Objective (RTO)

The target maximum duration for restoring a system or service after a disruption.

### 🖆 Chaos Engineering

The practice of deliberately introducing controlled failures to evaluate and improve system resilience.

### 🖆 Failure Domain

A boundary within which a failure can affect a particular set of resources or services.

### 🖆 Blast Radius

The extent of impact caused by a failure, security incident, or operational mistake.

# 🗁 Backend Security

### 🖆 Input Validation

The process of checking incoming data against expected types, formats, ranges, and business constraints.

### 🖆 Input Sanitization

The process of transforming or removing unsafe input content according to a defined security or data-handling policy.

### 🖆 Output Encoding

The process of representing output data safely for its intended context, such as HTML, JavaScript, or SQL-related handling.

### 🖆 SQL Injection

A vulnerability in which untrusted input changes the structure or behavior of a SQL query.

Parameterized queries and properly implemented database APIs help prevent SQL injection.

### 🖆 NoSQL Injection

A vulnerability in which untrusted input manipulates a NoSQL query or database operation.

### 🖆 Command Injection

A vulnerability in which untrusted input influences operating system commands executed by an application.

### 🖆 Path Traversal

A vulnerability in which an attacker manipulates file paths to access resources outside an intended directory.

### 🖆 SSRF

Server-Side Request Forgery is a vulnerability that causes a server to make unintended requests to internal or external resources.

### 🖆 XXE

XML External Entity is a vulnerability involving unsafe processing of XML external entities, potentially exposing local files or enabling unintended network requests.

### 🖆 Deserialization Vulnerability

A security weakness caused by unsafe processing of serialized data that may allow unexpected object construction or execution.

### 🖆 Rate Limiting

A mechanism that restricts the number of requests or operations allowed within a defined period.

### 🖆 Throttling

A mechanism that controls the rate of incoming requests or outgoing operations to protect system resources.

### 🖆 IP Allowlisting

A security control that permits access only from explicitly approved IP addresses or network ranges.

### 🖆 IP Denylisting

A security control that blocks access from specified IP addresses or network ranges.

### 🖆 Security Header

An HTTP response header that communicates browser security policies or protections.

Examples include:

* Content-Security-Policy
* Strict-Transport-Security
* X-Content-Type-Options
* Referrer-Policy
* Permissions-Policy

### 🖆 TLS

Transport Layer Security is a cryptographic protocol that protects data transmitted between communicating systems.

### 🖆 Encryption at Rest

Encryption applied to stored data, such as database files, backups, or object storage.

### 🖆 Encryption in Transit

Encryption applied to data while it moves between systems over a network.

### 🖆 Key Management

The lifecycle management of cryptographic keys, including generation, storage, access control, rotation, and destruction.

### 🖆 Digital Signature

A cryptographic mechanism that allows a recipient to verify the authenticity and integrity of a digitally signed message or document.

### 🖆 HMAC

Hash-Based Message Authentication Code is a mechanism that uses a cryptographic hash function and a shared secret key to verify message integrity and authenticity.

### 🖆 Threat Modeling

A structured process for identifying potential threats, attack paths, security weaknesses, and appropriate mitigations.

### 🖆 Attack Surface

The collection of entry points through which an attacker might interact with or compromise a system.

### 🖆 Principle of Least Privilege

A security principle that grants users, processes, and services only the permissions required to perform their responsibilities.

### 🖆 Zero Trust

A security approach that continuously evaluates access based on identity, context, device posture, and policy rather than automatically trusting users or systems based on network location.

### 🖆 Vulnerability

A weakness in software, configuration, architecture, or operations that could be exploited to compromise a system.

### 🖆 Security Patch

A software update that addresses one or more security vulnerabilities.

### 🖆 Audit Log

A record of security-relevant or operational actions that supports accountability, investigation, and compliance.

### 🖆 Data Masking

The process of hiding or replacing sensitive data while preserving enough structure for an intended use.

### 🖆 Personally Identifiable Information (PII)

Information that identifies or can reasonably be used to identify an individual.

### 🖆 Data Retention

A policy or practice defining how long information is stored before deletion or archival.

### 🖆 Data Minimization

The practice of collecting and retaining only the data necessary for a defined purpose.

# 🗁 Monitoring, Logging, and Observability

### 🖆 Logging

The practice of recording application events, errors, and operational information for debugging, auditing, and monitoring.

### 🖆 Application Log

A record generated by an application describing its internal activities, operations, or failures.

### 🖆 Access Log

A record of requests received by a server or application, commonly including timestamps, request paths, status codes, and client information.

### 🖆 Error Log

A record containing errors, exceptions, and failure-related information.

### 🖆 Structured Logging

A logging approach that stores log records as structured data, commonly JSON, rather than unstructured text.

### 🖆 Log Level

A classification indicating the severity or importance of a log message.

Common levels include:

* TRACE
* DEBUG
* INFO
* WARN
* ERROR
* FATAL

Available levels and their exact semantics depend on the logging framework.

### 🖆 Log Aggregation

The collection of logs from multiple applications and systems into a centralized platform.

### 🖆 Log Rotation

The process of archiving, compressing, or deleting old log files to control storage usage.

### 🖆 Observability

The ability to understand a system's internal state through its external outputs.

The three commonly recognized observability signals are logs, metrics, and traces.

### 🖆 Metrics

Numerical measurements used to describe system behavior over time.

Examples include request count, error rate, memory usage, and response latency.

### 🖆 Tracing

The process of following an operation as it moves through multiple services or components.

### 🖆 Distributed Tracing

A tracing technique that tracks a request across multiple services in a distributed system.

### 🖆 Trace

A representation of an end-to-end operation, typically composed of multiple spans.

### 🖆 Span

A timed unit of work within a trace, such as a database query or HTTP request.

### 🖆 Correlation ID

An identifier used to associate related log entries or operations across components.

### 🖆 Request ID

A unique identifier assigned to an individual request to support tracking and troubleshooting.

### 🖆 OpenTelemetry

An open-source observability framework and set of standards for generating, collecting, and exporting telemetry data.

### 🖆 APM

Application Performance Monitoring or Application Performance Management refers to tools and practices used to monitor application performance, availability, and operational behavior.

### 🖆 Error Rate

The proportion of operations that fail compared with the total number of operations.

### 🖆 Uptime

The amount or percentage of time a system remains operational.

### 🖆 Downtime

The period during which a system or service is unavailable or unable to provide its intended functionality.

### 🖆 Service-Level Indicator (SLI)

A measurable indicator of service reliability or performance, such as availability or request latency.

### 🖆 Service-Level Objective (SLO)

A target value or range for an SLI over a defined measurement period.

### 🖆 Service-Level Agreement (SLA)

A formal agreement defining service expectations and potentially the consequences of failing to meet them.

### 🖆 Error Budget

The permitted amount of unreliability within a defined period based on an SLO.

### 🖆 Alerting

The process of notifying responsible people or systems when defined operational conditions occur.

### 🖆 Alert Fatigue

A condition in which excessive or low-quality alerts reduce the ability of operators to recognize important incidents.

### 🖆 Incident

An unplanned event that disrupts or threatens the availability, performance, security, or integrity of a service.

### 🖆 Incident Management

The process of detecting, responding to, resolving, and reviewing service incidents.

### 🖆 Root Cause Analysis (RCA)

A structured investigation used to identify the underlying causes of a problem rather than only its visible symptoms.

### 🖆 Postmortem

A documented review of an incident describing its impact, timeline, contributing factors, resolution, and preventive actions.

### 🖆 Runbook

A documented set of procedures for performing operational tasks or responding to common incidents.

### 🖆 On-Call

An operational arrangement in which designated personnel are available to respond to incidents outside normal working hours.

# 🗁 Configuration and Deployment

### 🖆 Configuration

The collection of settings that controls application behavior without requiring changes to its core source code.

### 🖆 Configuration File

A file containing application settings, such as database connection details, feature flags, or runtime options.

### 🖆 Environment Variable

A named value provided by the operating environment to configure application behavior.

### 🖆 Configuration Management

The process of maintaining, controlling, and distributing application and infrastructure configuration.

### 🖆 Configuration Drift

A condition in which an environment's actual configuration differs from its intended or documented configuration.

### 🖆 Environment

A separate execution context used for development, testing, staging, or production.

### 🖆 Development Environment

An environment used by developers to build and modify software.

### 🖆 Testing Environment

An environment used to execute automated or manual tests.

### 🖆 Staging Environment

An environment intended to resemble production and validate software before release.

### 🖆 Production Environment

The live environment serving real users or business operations.

### 🖆 Deployment

The process of making an application or software version available in a target environment.

### 🖆 Release

A specific version of software made available to users or downstream systems.

### 🖆 Build Artifact

A packaged output produced by a build process, such as a binary, container image, or deployable archive.

### 🖆 Artifact Repository

A system used to store and distribute build artifacts and packages.

### 🖆 Containerization

The practice of packaging an application and its required dependencies into a container image.

### 🖆 Container Image

A packaged filesystem and metadata used to create containers.

### 🖆 Container

An isolated execution environment created from a container image.

### 🖆 Orchestration

The automated management of containerized applications or other distributed workloads.

### 🖆 Rolling Deployment

A deployment strategy that gradually replaces existing application instances with new versions.

### 🖆 Blue-Green Deployment

A deployment strategy that maintains two production-like environments and switches traffic from the current version to the new version.

### 🖆 Canary Deployment

A deployment strategy that initially exposes a new version to a small portion of traffic before expanding the rollout.

### 🖆 Rolling Back

The process of reverting a deployment or application release to a previously working version.

### 🖆 Feature Flag

A configuration-controlled mechanism that enables or disables application functionality without requiring a new deployment.

### 🖆 Feature Toggle

Another term for a feature flag.

### 🖆 Infrastructure as Code (IaC)

The practice of defining and managing infrastructure through machine-readable configuration files or code.

### 🖆 Immutable Infrastructure

An infrastructure approach in which deployed resources are replaced with new versions rather than modified in place.

### 🖆 Continuous Integration (CI)

A software development practice in which code changes are frequently integrated and automatically validated through builds and tests.

### 🖆 Continuous Delivery (CD)

A practice in which software changes are automatically prepared for release, while production deployment may require approval.

### 🖆 Continuous Deployment

A practice in which validated changes are automatically deployed to production without a separate manual release approval.

### 🖆 Deployment Pipeline

An automated sequence of steps that builds, tests, packages, and deploys software.

### 🖆 Zero-Downtime Deployment

A deployment approach designed to avoid service unavailability while a new application version is introduced.

### 🖆 Rolling Restart

A restart strategy that replaces or restarts application instances gradually to maintain service availability.

# 🗁 Backend Testing and Quality

### 🖆 Unit Testing

Testing an individual function, method, class, or small component in isolation.

### 🖆 Integration Testing

Testing the interaction between multiple components, such as an application and its database.

### 🖆 End-to-End Testing (E2E)

Testing a complete application workflow from an external user's or system's perspective.

### 🖆 Functional Testing

Testing whether an application feature behaves according to its specified requirements.

### 🖆 Non-Functional Testing

Testing characteristics such as performance, reliability, security, and scalability.

### 🖆 Regression Testing

Testing existing functionality after changes to identify unintended breakage.

### 🖆 Smoke Testing

A preliminary set of tests used to verify that critical application functionality works after a build or deployment.

### 🖆 Sanity Testing

A focused test used to verify that a particular change or area of functionality behaves as expected.

### 🖆 Load Testing

Testing system behavior under an expected workload.

### 🖆 Stress Testing

Testing a system beyond its expected operating capacity to identify failure behavior and limits.

### 🖆 Spike Testing

Testing system behavior under sudden and significant changes in workload.

### 🖆 Soak Testing

Testing a system under sustained workload for an extended period to identify issues such as memory leaks or resource exhaustion.

### 🖆 Benchmarking

Measuring and comparing the performance of software, hardware, or system configurations under defined conditions.

### 🖆 Mock

A simulated dependency used in tests to control behavior and verify interactions.

### 🖆 Stub

A test replacement that provides predefined responses or behavior.

### 🖆 Fake

A simplified working implementation used in tests instead of a production dependency.

### 🖆 Test Double

A generic term for an object or component that replaces a real dependency during testing.

Mocks, stubs, and fakes are types of test doubles.

### 🖆 Test Fixture

A predefined set of data or conditions used to establish a consistent testing environment.

### 🖆 Test Coverage

A measurement of how much source code or specified functionality is exercised by tests.

### 🖆 Code Coverage

A measurement of which portions of source code are executed during automated tests.

### 🖆 Contract Testing

Testing whether communication between services or components conforms to an agreed interface contract.

### 🖆 Consumer-Driven Contract Testing

A contract-testing approach in which consumers define expectations that providers must satisfy.

### 🖆 Test Isolation

The practice of ensuring that tests do not unintentionally depend on one another's state or execution order.

### 🖆 Flaky Test

A test that produces inconsistent results without corresponding changes to the tested code or conditions.

### 🖆 Test Pyramid

A testing strategy that emphasizes a large foundation of fast unit tests, a smaller number of integration tests, and a smaller number of end-to-end tests.

# 🗁 Backend Design Patterns

### 🖆 Design Pattern

A reusable, established approach to solving a recurring software design problem.

### 🖆 Layered Architecture

An architectural pattern that organizes an application into layers with distinct responsibilities.

### 🖆 Clean Architecture

An architectural approach that separates business rules from external frameworks, infrastructure, and delivery mechanisms through dependency boundaries.

### 🖆 Hexagonal Architecture

An architectural pattern that isolates application logic from external systems through ports and adapters.

### 🖆 Ports and Adapters

The central concept of hexagonal architecture in which ports define interaction contracts and adapters connect external technologies to those contracts.

### 🖆 Onion Architecture

An architectural style that places domain logic at the center and organizes dependencies toward the inner layers.

### 🖆 MVC

Model-View-Controller is a design pattern that separates application data, presentation, and request-handling responsibilities.

### 🖆 MVP

Model-View-Presenter is a presentation pattern in which a presenter coordinates interactions between the model and view.

### 🖆 MVVM

Model-View-ViewModel is a presentation pattern that separates the user interface from its presentation state and behavior.

### 🖆 Repository Pattern

A design pattern that provides a collection-like abstraction for accessing and managing domain data.

### 🖆 Unit of Work

A design pattern that coordinates multiple data operations within a single logical transaction.

### 🖆 Factory Pattern

A creational pattern that encapsulates object creation.

### 🖆 Abstract Factory Pattern

A creational pattern that provides an interface for creating related families of objects.

### 🖆 Singleton Pattern

A pattern that restricts a class or component to a single shared instance within a defined scope.

### 🖆 Builder Pattern

A creational pattern that constructs complex objects through a sequence of configuration steps.

### 🖆 Strategy Pattern

A behavioral pattern that allows interchangeable algorithms or behaviors to be selected at runtime.

### 🖆 Observer Pattern

A behavioral pattern in which dependent objects are notified when another object's state changes.

### 🖆 Decorator Pattern

A structural pattern that adds behavior to an object without modifying its original implementation.

### 🖆 Adapter Pattern

A structural pattern that allows incompatible interfaces to work together through a conversion layer.

### 🖆 Facade Pattern

A structural pattern that provides a simplified interface to a complex subsystem.

### 🖆 Command Pattern

A behavioral pattern that represents an operation as an object or independent command.

### 🖆 Template Method Pattern

A behavioral pattern that defines an algorithm's overall structure while allowing specific steps to be customized.

### 🖆 Dependency Inversion Principle (DIP)

A SOLID principle stating that high-level modules should depend on abstractions rather than concrete low-level implementations.

### 🖆 Separation of Concerns (SoC)

A design principle that divides software into components with distinct responsibilities.

### 🖆 Single Responsibility Principle (SRP)

A SOLID principle stating that a module should have one primary reason to change.

### 🖆 Open-Closed Principle (OCP)

A SOLID principle stating that software entities should be open for extension but closed for modification.

### 🖆 Liskov Substitution Principle (LSP)

A SOLID principle stating that subtypes should be usable wherever their base types are expected without breaking correctness.

### 🖆 Interface Segregation Principle (ISP)

A SOLID principle stating that clients should not be forced to depend on interfaces they do not use.

### 🖆 Don't Repeat Yourself (DRY)

A software design principle that encourages reducing unnecessary duplication of knowledge and logic.

### 🖆 Keep It Simple, Stupid (KISS)

A design principle that encourages straightforward solutions over unnecessary complexity.

### 🖆 You Aren't Gonna Need It (YAGNI)

A development principle that discourages implementing functionality until there is a real requirement for it.

### 🖆 Convention Over Configuration

An approach in which a framework provides sensible defaults and established conventions to reduce explicit configuration.

# 🗁 Domain and Business Architecture

### 🖆 Domain Model

A representation of the concepts, rules, relationships, and behavior of a business domain.

### 🖆 Entity

An object defined primarily by its identity and continuity over time, rather than only by its attribute values.

### 🖆 Value Object

An object defined by its attributes and values rather than by a unique identity.

### 🖆 Aggregate

A cluster of domain objects treated as a consistency boundary, with access controlled through an aggregate root.

### 🖆 Aggregate Root

The primary entity through which external code interacts with an aggregate.

### 🖆 Domain Event

An event representing a significant occurrence within a business domain.

### 🖆 Domain Service

A service that contains domain logic that does not naturally belong to a single entity or value object.

### 🖆 Application Service

A component that coordinates application use cases and invokes domain operations or infrastructure services.

### 🖆 Use Case

A description or implementation of a specific application capability or business operation.

### 🖆 Command Handler

A component responsible for processing a command and performing the requested state-changing operation.

### 🖆 Query Handler

A component responsible for processing a query and returning the requested information.

### 🖆 DTO

A Data Transfer Object is an object used to transfer data between application boundaries without exposing internal domain structures.

### 🖆 Data Mapper

A pattern that transfers data between objects and a data store while keeping the object model independent of persistence details.

### 🖆 Anti-Corruption Layer

A design pattern that protects one domain model from external models by translating between their interfaces and concepts.

### 🖆 Context Mapping

The process of defining relationships and integration patterns between bounded contexts in Domain-Driven Design.

### 🖆 Ubiquitous Language

A shared vocabulary used by developers and domain experts to describe a business domain consistently.

### 🖆 Business Rule

A constraint or requirement that defines how a business process or operation must behave.

### 🖆 Business Process

A sequence of related activities that achieves a business objective.

### 🖆 Workflow

An ordered sequence of operations, decisions, and transitions that accomplishes a particular task.

### 🖆 State Machine

A computational model that represents a system through states and transitions triggered by events or conditions.

### 🖆 State Transition

A change from one defined state to another according to specified rules.

### 🖆 Invariant

A condition that must remain true throughout the valid operation of a system or domain object.

# 🗁 Important Backend Concepts at a Glance

| Term | Meaning |
|---|---|
| API | Interface for communication between software components |
| Endpoint | Address and method used to access an API operation |
| Middleware | Component that processes requests or responses |
| Controller | Component that handles incoming requests |
| Service Layer | Layer that coordinates application operations |
| Repository | Abstraction for data access |
| ORM | Object-relational mapping |
| Transaction | Group of database operations treated as one logical unit |
| Connection Pool | Reusable collection of database connections |
| Authentication | Verification of identity |
| Authorization | Determination of access permissions |
| JWT | JSON-based token format for representing claims |
| OAuth 2.0 | Delegated authorization framework |
| OIDC | Identity layer built on OAuth 2.0 |
| Cache | Storage for reusable data |
| TTL | Time to Live |
| Message Broker | System that routes messages |
| Job Queue | Storage for tasks awaiting execution |
| Worker | Process that executes background tasks |
| Event Sourcing | State representation through a sequence of events |
| CQRS | Separation of commands and queries |
| Saga | Coordination pattern for distributed transactions |
| Idempotency | Property of safely repeating an operation |
| Circuit Breaker | Pattern that blocks calls to failing dependencies |
| Load Balancer | Component that distributes incoming traffic |
| Service Discovery | Mechanism for locating services |
| Distributed Tracing | Tracking requests across multiple services |
| Observability | Understanding system state through telemetry |
| SLI | Service-Level Indicator |
| SLO | Service-Level Objective |
| SLA | Service-Level Agreement |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| CI | Continuous Integration |
| CD | Continuous Delivery or Continuous Deployment, depending on context |
| IaC | Infrastructure as Code |
| DDD | Domain-Driven Design |
| DTO | Data Transfer Object |
| BFF | Backend for Frontend |
| DLQ | Dead-Letter Queue |
| CDC | Change Data Capture |
| APM | Application Performance Monitoring or Management |

# 🗁 Backend Request Processing Reference

A typical backend request may pass through several components before a response is returned.

```mermaid
flowchart TD
    A[Client] --> B[Load Balancer or Reverse Proxy]
    B --> C[API Gateway]
    C --> D[Middleware]
    D --> E[Router]
    E --> F[Controller]
    F --> G[Application Service]
    G --> H[Domain Logic]
    H --> I[Repository]
    I --> J[(Database)]
    G --> K[Cache]
    G --> L[External Service]
    G --> M[Message Broker]
    M --> N[Background Worker]
    N --> O[(Database or Other Service)]
    J --> P[Response]
    K --> P
    L --> P
    F --> P
    P --> Q[Client]
```

The actual architecture depends on the framework and application design. Some applications combine several layers, while others introduce additional components such as authorization policies, transaction managers, and response serializers.

# 🗁 Recommended Learning Order

For developers learning backend engineering, the following progression provides a practical foundation:

* Backend fundamentals and request lifecycle
* HTTP APIs, REST, and API contracts
* Database design, SQL, transactions, and ORM
* Authentication, authorization, and security
* Caching and performance optimization
* Background jobs, queues, and event-driven processing
* Distributed systems and reliability patterns
* Logging, monitoring, tracing, and observability
* Testing strategies and software design patterns
* Domain-Driven Design and service architecture

# 🗁 Additional References

* [Microsoft Learn](https://learn.microsoft.com/)
* [MDN Web Docs](https://developer.mozilla.org/)
* [OWASP](https://owasp.org/)
* [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
* [GraphQL Documentation](https://graphql.org/learn/)
* [gRPC Documentation](https://grpc.io/docs/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [Redis Documentation](https://redis.io/docs/)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [Martin Fowler's Software Architecture Articles](https://martinfowler.com/architecture/)
* [Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
