# Distributed Systems Patterns

Distributed systems patterns are reusable architectural approaches for solving common problems in systems where multiple independent machines communicate over a network.

These patterns address challenges such as service communication, data consistency, fault tolerance, scalability, coordination, and failure recovery.

Understanding these patterns helps engineers design distributed applications that remain reliable, maintainable, and scalable as system complexity grows.

# 🗁 What Are Distributed Systems Patterns?

A distributed systems pattern describes a proven approach to handling a recurring problem in a distributed environment.

Unlike a design pattern that operates within a single application, distributed systems patterns must consider:

* Network latency.
* Partial failures.
* Concurrent operations.
* Data replication.
* Service availability.
* Distributed state.
* Message delivery.
* Consistency guarantees.

For example, a circuit breaker prevents an application from continuously calling a service that is experiencing failures.

```mermaid
flowchart TD
    A[Application] --> B[Distributed Systems Patterns]
    B --> C[Communication]
    B --> D[Resilience]
    B --> E[Data Management]
    B --> F[Coordination]
    B --> G[Scalability]
```

# 🗁 Communication Patterns

Communication patterns define how distributed components exchange information.

They determine whether communication is synchronous, asynchronous, request-based, or event-based.

# 🗁 Request-Response Pattern

The request-response pattern allows one component to send a request to another component and wait for a response.

It is commonly implemented using HTTP, REST, gRPC, and RPC.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service

    C->>S: Request
    S->>S: Process Request
    S-->>C: Response
```

**Advantages**

* Simple interaction model.
* Immediate response handling.
* Easy integration with APIs.
* Suitable for synchronous operations.

**Disadvantages**

* Client depends on service availability.
* Network latency affects response time.
* Long-running operations can occupy resources.
* Timeouts and retries require careful handling.

# 🗁 Asynchronous Messaging Pattern

Asynchronous messaging allows services to communicate without requiring the sender to wait for the receiver to finish processing.

A message broker or queue can temporarily store messages.

```mermaid
flowchart TD
    A[Service A] --> B[Message Broker]
    B --> C[Service B]
    B --> D[Service C]
```

**Advantages**

* Loose coupling.
* Better tolerance of temporary service outages.
* Independent processing.
* Support for workload buffering.

**Disadvantages**

* More complex error handling.
* Eventual consistency.
* Duplicate message delivery may occur.
* Message ordering requires additional design.

# 🗁 Publish-Subscribe Pattern

Publish-subscribe allows publishers to send events without knowing the identities of individual subscribers.

Subscribers receive events from topics or channels to which they are subscribed.

```mermaid
flowchart TD
    A[Event Publisher] --> B[Event Broker]

    B --> C[Subscriber A]
    B --> D[Subscriber B]
    B --> E[Subscriber C]
```

For example, an order service may publish an `OrderCreated` event.

Inventory, notification, and analytics services can independently subscribe to that event.

This pattern reduces direct dependencies between services.

# 🗁 Message Queue Pattern

A message queue stores messages until consumers retrieve and process them.

It separates message producers from message consumers.

```mermaid
flowchart LR
    A[Producer] --> B[Message Queue]
    B --> C[Consumer 1]
    B --> D[Consumer 2]
```

Common use cases include:

* Background jobs.
* Email processing.
* Image processing.
* Payment workflows.
* Report generation.
* Task distribution.

# 🗁 Event-Driven Architecture Pattern

Event-driven architecture organizes application behavior around events.

An event represents something that has happened in the system.

Examples:

* UserRegistered.
* OrderCreated.
* PaymentCompleted.
* InventoryUpdated.
* ShipmentDispatched.

```mermaid
flowchart TD
    A[Order Service] --> B[OrderCreated Event]
    B --> C[Event Broker]

    C --> D[Inventory Service]
    C --> E[Payment Service]
    C --> F[Notification Service]
```

Event-driven architecture supports loose coupling and asynchronous processing.

However, it introduces challenges involving event ordering, duplicate delivery, schema evolution, and eventual consistency.

# 🗁 Resilience Patterns

Resilience patterns help distributed systems continue operating or recover gracefully when components fail.

# 🗁 Circuit Breaker Pattern

A circuit breaker prevents repeated calls to a service that is experiencing failures.

It typically has three states:

* Closed: Requests are allowed.
* Open: Requests are rejected or fail fast.
* Half-open: A limited number of requests are allowed to test recovery.

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open: Failure Threshold Reached
    Open --> HalfOpen: Recovery Timeout
    HalfOpen --> Closed: Test Request Succeeds
    HalfOpen --> Open: Test Request Fails
```

The circuit breaker helps prevent cascading failures and unnecessary resource consumption.

# 🗁 Retry Pattern

The retry pattern attempts an operation again when a temporary failure occurs.

For example, a service may retry a request after a network timeout.

```mermaid
flowchart TD
    A[Send Request] --> B{Successful?}

    B -->|Yes| C[Return Result]
    B -->|No| D{Retry Limit Reached?}

    D -->|No| E[Wait Before Retry]
    E --> A

    D -->|Yes| F[Return Failure]
```

Retry strategies commonly include:

* Fixed delay.
* Exponential backoff.
* Exponential backoff with jitter.
* Bounded retries.

Retries should be limited and used carefully with non-idempotent operations.

# 🗁 Timeout Pattern

A timeout defines the maximum duration an operation is allowed to take.

If the operation exceeds that duration, the caller stops waiting and handles the failure.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service

    C->>S: Request
    Note over C: Timeout Starts
    S-->>C: Response Delayed
    Note over C: Timeout Expires
    C->>C: Stop Waiting
```

Timeouts prevent requests from waiting indefinitely.

A complete timeout strategy should consider connection establishment, request processing, and downstream calls.

# 🗁 Bulkhead Pattern

The bulkhead pattern isolates resources so that a failure in one component does not exhaust resources needed by other components.

The name comes from compartments in ships that limit flooding damage.

```mermaid
flowchart TD
    A[Application]

    A --> B[Pool A]
    A --> C[Pool B]
    A --> D[Pool C]

    B --> E[Service A]
    C --> F[Service B]
    D --> G[Service C]
```

For example, separate thread pools or connection pools can be allocated to different downstream services.

If one service becomes slow, it cannot consume every application resource.

# 🗁 Fallback Pattern

The fallback pattern provides an alternative response when the primary operation fails.

Examples include:

* Returning cached data.
* Showing a default response.
* Using a secondary service.
* Returning a simplified result.

```mermaid
flowchart TD
    A[Request] --> B[Primary Service]
    B --> C{Available?}

    C -->|Yes| D[Return Primary Result]
    C -->|No| E[Fallback Strategy]

    E --> F[Return Alternative Result]
```

Fallback responses should be clearly defined so that degraded behavior does not introduce misleading or incorrect results.

# 🗁 Rate Limiting Pattern

Rate limiting controls how many requests a client can make during a defined period.

It protects services from excessive traffic and helps enforce resource limits.

Common algorithms include:

* Fixed window.
* Sliding window.
* Token bucket.
* Leaky bucket.

```mermaid
flowchart TD
    A[Incoming Request] --> B[Rate Limiter]
    B --> C{Within Limit?}

    C -->|Yes| D[Forward Request]
    C -->|No| E[Reject or Delay]
```

Rate limiting is commonly implemented at API gateways, reverse proxies, and application services.

# 🗁 Load Balancing Pattern

Load balancing distributes incoming requests across multiple service instances.

It improves resource utilization and can increase service availability.

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C[Service Instance 1]
    B --> D[Service Instance 2]
    B --> E[Service Instance 3]
```

Common load-balancing algorithms include:

* Round robin.
* Weighted round robin.
* Least connections.
* Random selection.
* Consistent hashing.

Health checks can help prevent traffic from being routed to unhealthy instances.

# 🗁 Data Management Patterns

Data management patterns address challenges involving distributed databases, transactions, replication, and data synchronization.

# 🗁 Database per Service Pattern

The database per service pattern gives each microservice ownership of its own data store.

Other services access that data through service interfaces or published events instead of directly querying the database.

```mermaid
flowchart TD
    A[Order Service] --> B[Order Database]
    C[Inventory Service] --> D[Inventory Database]
    E[Payment Service] --> F[Payment Database]
```

**Advantages**

* Independent data ownership.
* Reduced schema coupling.
* Independent database technology choices.
* Easier service-level evolution.

**Disadvantages**

* Cross-service queries become more complex.
* Distributed transactions require coordination.
* Data duplication may be necessary.
* Eventual consistency may occur.

# 🗁 Saga Pattern

The saga pattern manages a business transaction that spans multiple independent services.

Instead of one global database transaction, each service performs a local transaction.

If a later operation fails, compensating transactions can reverse earlier business effects.

```mermaid
flowchart TD
    A[Create Order] --> B[Reserve Inventory]
    B --> C[Process Payment]
    C --> D[Arrange Delivery]

    C -->|Failure| E[Refund or Release Resources]
    E --> F[Cancel Order]
```

Two common saga coordination approaches are:

**Choreography**

Services react to events and trigger subsequent operations without a central coordinator.

**Orchestration**

A central coordinator determines the sequence of operations and handles failures.

# 🗁 Transactional Outbox Pattern

The transactional outbox pattern solves the dual-write problem.

The dual-write problem occurs when an application must update a database and publish a message.

If the database update succeeds but message publishing fails, other services may never receive the event.

The outbox pattern stores the business update and outgoing event in the same local database transaction.

```mermaid
flowchart TD
    A[Application] --> B[Database Transaction]

    B --> C[Update Business Data]
    B --> D[Insert Outbox Event]

    D --> E[Outbox Publisher]
    E --> F[Message Broker]
    F --> G[Consumers]
```

A separate publisher reads pending outbox records and publishes them.

The publisher may deliver the same event more than once, so consumers should support idempotent processing.

# 🗁 Change Data Capture Pattern

Change Data Capture (CDC) identifies changes made to a database and makes them available to downstream systems.

CDC can use database transaction logs or other change-tracking mechanisms.

```mermaid
flowchart TD
    A[Application] --> B[Database]
    B --> C[Transaction Log]
    C --> D[CDC Connector]
    D --> E[Message Broker]
    E --> F[Downstream Services]
```

CDC is useful for:

* Data synchronization.
* Search indexing.
* Analytics pipelines.
* Event-driven integration.
* Data warehouse ingestion.

# 🗁 CQRS Pattern

Command Query Responsibility Segregation separates write operations from read operations.

Commands modify application state.

Queries retrieve application state without changing it.

```mermaid
flowchart TD
    A[Client] --> B[Command Handler]
    B --> C[Write Model]
    C --> D[Events]
    D --> E[Read Model]
    A --> F[Query Handler]
    F --> E
```

CQRS can support specialized read models and high-volume query workloads.

Its main trade-offs include synchronization complexity, additional infrastructure, and eventual consistency between models.

# 🗁 Event Sourcing Pattern

Event sourcing stores application state as a sequence of events rather than relying exclusively on the latest stored state.

The current state is reconstructed by replaying relevant events.

For example:

```text
AccountOpened
MoneyDeposited
MoneyWithdrawn
MoneyDeposited
```

The account balance can be calculated by applying these events in order.

```mermaid
flowchart TD
    A[Commands] --> B[Event Handler]
    B --> C[Event Store]

    C --> D[Event 1]
    C --> E[Event 2]
    C --> F[Event 3]

    D --> G[State Projection]
    E --> G
    F --> G
```

Event sourcing provides an audit history and supports rebuilding projections.

However, it requires careful event versioning, replay management, and storage design.

# 🗁 Coordination Patterns

Coordination patterns help distributed components agree on ownership, leadership, or shared state.

# 🗁 Leader Election Pattern

Leader election selects one node to coordinate operations within a distributed group.

Other nodes act as followers or participants.

```mermaid
flowchart TD
    A[Distributed Nodes] --> B[Leader Election]

    B --> C[Leader Node]
    B --> D[Follower Node 1]
    B --> E[Follower Node 2]
```

Leader election is useful for:

* Distributed schedulers.
* Cluster coordination.
* Primary database selection.
* Background job ownership.
* Distributed resource management.

A leader-election mechanism must account for network partitions, stale leaders, and split-brain conditions.

# 🗁 Distributed Lock Pattern

A distributed lock coordinates access to a shared resource across multiple processes or machines.

For example, two workers should not simultaneously process the same exclusive job.

```mermaid
flowchart TD
    A[Worker 1] --> B[Distributed Lock Manager]
    C[Worker 2] --> B

    B --> D{Lock Available?}

    D -->|Yes| E[Grant Lock]
    D -->|No| F[Wait or Reject]

    E --> G[Access Shared Resource]
```

Distributed locks require careful handling of expiration, ownership, network delays, and failure recovery.

Fencing tokens can help prevent an old lock holder from modifying a resource after its lease has expired.

# 🗁 Quorum Pattern

A quorum requires a minimum number of nodes to participate in an operation.

It is commonly used in replicated systems to determine when reads or writes can proceed.

Let:

* N = Total replicas.
* W = Required write acknowledgments.
* R = Required read responses.

A common quorum intersection condition is:

\[
R + W > N
\]

For example:

\[
N = 3,\quad R = 2,\quad W = 2
\]

This configuration creates an intersection between read and write replica sets under the assumed replica-selection model.

Quorum intersection alone does not guarantee linearizability; version ordering and concurrency handling are also important.

# 🗁 Gossip Pattern

Gossip protocols distribute information through periodic peer-to-peer communication.

Each node exchanges information with selected peers, allowing information to spread through the cluster.

```mermaid
flowchart TD
    A[Node A] <--> B[Node B]
    B <--> C[Node C]
    C <--> D[Node D]
    D <--> E[Node E]
    E <--> A
```

Gossip protocols are commonly used for cluster membership, failure detection, and metadata propagation.

# 🗁 Scalability Patterns

Scalability patterns distribute workload and data so that systems can handle increasing traffic and storage requirements.

# 🗁 Horizontal Scaling Pattern

Horizontal scaling increases capacity by adding more machines or service instances.

```mermaid
flowchart TD
    A[Application Traffic] --> B[Load Balancer]

    B --> C[Instance 1]
    B --> D[Instance 2]
    B --> E[Instance 3]
```

It is widely used in cloud-native and containerized environments.

# 🗁 Sharding Pattern

Sharding divides a dataset into partitions distributed across multiple database servers.

Each shard stores a subset of the complete dataset.

```mermaid
flowchart TD
    A[Application] --> B[Shard Router]

    B --> C[Shard A]
    B --> D[Shard B]
    B --> E[Shard C]
```

Sharding helps distribute storage and database workloads.

It introduces challenges involving shard-key selection, data rebalancing, and cross-shard transactions.

# 🗁 Caching Pattern

Caching stores frequently accessed data in a faster storage layer.

It reduces repeated database queries and improves response times.

```mermaid
flowchart TD
    A[Client Request] --> B[Application]
    B --> C{Cache Hit?}

    C -->|Yes| D[Return Cached Data]
    C -->|No| E[Database]
    E --> F[Update Cache]
    F --> G[Return Result]
```

Common caching strategies include cache-aside, read-through, write-through, and write-behind.

# 🗁 Fan-Out Pattern

Fan-out distributes one incoming operation across multiple downstream services or workers.

For example, a social media notification may need to reach thousands of followers.

```mermaid
flowchart TD
    A[New Post Event] --> B[Fan-Out Processor]

    B --> C[Worker 1]
    B --> D[Worker 2]
    B --> E[Worker 3]

    C --> F[User Feeds]
    D --> G[User Feeds]
    E --> H[User Feeds]
```

Fan-out can be implemented during write processing or when users retrieve their feeds.

**Fan-Out on Write**

Distributes an update to recipient-specific storage when the event occurs.

**Fan-Out on Read**

Combines relevant data when a user requests it.

The choice depends on write volume, read volume, and distribution patterns.

# 🗁 Scatter-Gather Pattern

Scatter-gather sends a request to multiple services or partitions and combines their responses.

It is useful for distributed searches, dashboards, and aggregate queries.

```mermaid
flowchart TD
    A[Client Request] --> B[Coordinator]

    B --> C[Service A]
    B --> D[Service B]
    B --> E[Service C]

    C --> F[Aggregate Results]
    D --> F
    E --> F

    F --> G[Client Response]
```

The coordinator must handle timeouts, partial failures, and slow responses.

# 🗁 Backpressure Pattern

Backpressure controls the rate at which a producer sends work to a consumer.

It prevents overloaded components from accumulating unlimited queues or consuming excessive resources.

```mermaid
flowchart TD
    A[Producer] --> B[Rate Control]
    B --> C[Queue]
    C --> D[Consumer]

    D -->|Capacity Available| B
    D -->|Overloaded| E[Slow Producer]
```

Backpressure can be implemented using:

* Bounded queues.
* Demand-based consumption.
* Request throttling.
* Flow-control protocols.
* Load shedding.

# 🗁 Anti-Entropy Pattern

Anti-entropy helps replicas detect and repair differences in their stored data.

It is commonly used in distributed databases and replicated storage systems.

```mermaid
flowchart TD
    A[Replica A] --> C[Compare Data]
    B[Replica B] --> C

    C --> D{Differences?}
    D -->|Yes| E[Exchange Missing Updates]
    D -->|No| F[Synchronized]
    E --> F
```

Merkle trees, checksums, version metadata, and replication logs can support anti-entropy synchronization.

# 🗁 Idempotency Pattern

An idempotent operation can be performed multiple times with the same intended effect as performing it once.

For example, setting an order status to `Completed` is naturally idempotent when implemented as an assignment.

Incrementing an account balance is not naturally idempotent.

An idempotency key can identify repeated requests as the same logical operation.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service
    participant D as Database

    C->>S: Request with Idempotency Key
    S->>D: Check Key
    D-->>S: Key Not Found
    S->>D: Execute and Store Result
    S-->>C: Response

    C->>S: Retry with Same Key
    S->>D: Check Key
    D-->>S: Existing Result
    S-->>C: Return Previous Result
```

This pattern is particularly important for payments, order creation, and message processing.

# 🗁 Sidecar Pattern

The sidecar pattern deploys a supporting component alongside an application service.

The sidecar can provide infrastructure capabilities without placing all those responsibilities inside the application.

Common responsibilities include:

* Logging.
* Metrics collection.
* Service proxying.
* Security policy enforcement.
* Network communication.

```mermaid
flowchart TD
    A[Service Pod] --> B[Application Container]
    A --> C[Sidecar Container]

    C --> D[Monitoring]
    C --> E[Proxy]
    C --> F[Security]
```

The sidecar pattern is commonly associated with container orchestration and service mesh architectures.

# 🗁 Strangler Fig Pattern

The strangler fig pattern gradually replaces a legacy application with newer services.

A routing layer directs selected requests to the new implementation while the remaining functionality continues using the legacy system.

```mermaid
flowchart TD
    A[Clients] --> B[Routing Layer]

    B --> C[Legacy Application]
    B --> D[New Services]

    D --> E[New Database]
```

Over time, functionality moves from the legacy application to the new architecture.

This reduces the need for a risky all-at-once migration.

# 🗁 Anti-Corruption Layer Pattern

An anti-corruption layer protects one system's domain model from the data structures and terminology of another system.

It translates between external interfaces and internal domain concepts.

```mermaid
flowchart LR
    A[External System] --> B[Translation Layer]
    B --> C[Internal Domain Model]
```

It is particularly useful when integrating legacy applications, third-party APIs, or independently developed services.

# 🗁 Distributed Systems Pattern Selection

Different problems require different patterns.

| Problem | Useful Pattern |
|---|---|
| Repeated service failures | Circuit Breaker |
| Temporary network failures | Retry |
| Long-running requests | Timeout |
| Resource exhaustion | Bulkhead |
| Excessive traffic | Rate Limiting |
| Service-to-service communication | Request-Response |
| Decoupled event communication | Publish-Subscribe |
| Background processing | Message Queue |
| Distributed business transaction | Saga |
| Database-message dual write | Transactional Outbox |
| Database change propagation | CDC |
| Separate read and write models | CQRS |
| Historical state reconstruction | Event Sourcing |
| Shared leadership | Leader Election |
| Exclusive distributed access | Distributed Lock |
| Replica coordination | Quorum |
| Data distribution | Sharding |
| Temporary replica divergence | Anti-Entropy |
| Legacy modernization | Strangler Fig |
| External model translation | Anti-Corruption Layer |

# 🗁 Combining Distributed Systems Patterns

Real-world architectures usually combine several patterns.

For example, an e-commerce application may use:

* API Gateway for request routing.
* Load Balancing for service distribution.
* Circuit Breaker for failure isolation.
* Message Queues for asynchronous processing.
* Saga for order workflows.
* Transactional Outbox for reliable event publishing.
* CQRS for read scalability.
* Caching for frequently accessed product data.
* Idempotency for payment processing.

```mermaid
flowchart TD
    A[Client] --> B[API Gateway]
    B --> C[Load Balancer]
    C --> D[Order Service]

    D --> E[Order Database]
    D --> F[Outbox]

    F --> G[Message Broker]

    G --> H[Inventory Service]
    G --> I[Payment Service]
    G --> J[Notification Service]

    H --> K[Inventory Database]
    I --> L[Payment Database]
    J --> M[Notification Database]
```

These patterns work together to provide scalability, resilience, and loose coupling.

# 🗁 Common Design Mistakes

Distributed systems patterns can introduce unnecessary complexity when applied without clear requirements.

Common mistakes include:

* Using microservices when a modular monolith is sufficient.
* Applying retries without timeouts or retry limits.
* Retrying non-idempotent operations without protection.
* Treating asynchronous messaging as guaranteed exactly-once delivery.
* Introducing distributed transactions unnecessarily.
* Using eventual consistency without defining acceptable stale-data behavior.
* Deploying circuit breakers with inappropriate thresholds.
* Using distributed locks without fencing or ownership validation.
* Creating too many independently managed services.
* Ignoring observability and operational complexity.
* Choosing patterns based on popularity rather than actual system requirements.

# 🗁 Best Practices

* Identify the distributed systems problem before choosing a pattern.
* Prefer the simplest architecture that meets requirements.
* Define consistency and availability expectations.
* Set appropriate timeouts and retry limits.
* Use exponential backoff and jitter where suitable.
* Make message processing idempotent.
* Design explicit failure and recovery paths.
* Monitor service dependencies and communication.
* Avoid unnecessary synchronous dependencies.
* Test partial failures and network partitions.
* Document the guarantees and limitations of each pattern.
* Review patterns as system requirements evolve.

# 🗁 Summary

Distributed systems patterns provide reusable solutions for communication, resilience, data management, coordination, and scalability challenges.

Important patterns include request-response, asynchronous messaging, publish-subscribe, circuit breaker, retry, timeout, bulkhead, saga, transactional outbox, CDC, CQRS, event sourcing, leader election, quorum, sharding, caching, and anti-entropy.

These patterns are most effective when selected according to actual application requirements rather than applied indiscriminately.

A reliable distributed architecture combines appropriate patterns while keeping consistency, failure handling, observability, and operational complexity under control.
