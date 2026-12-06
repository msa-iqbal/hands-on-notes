# Serverless Patterns

Serverless patterns are reusable architectural approaches for building applications using managed cloud services, serverless functions, APIs, event systems, queues, databases, and workflow engines.

These patterns help developers solve common architectural problems such as coordinating functions, processing events, handling asynchronous workloads, managing failures, and scaling distributed applications.

Choosing the right pattern improves maintainability, reliability, performance, and cost efficiency.

# 🗁 Why Serverless Patterns Matter

Serverless applications consist of distributed components that communicate through APIs, events, and managed services.

Without suitable architectural patterns, applications can become difficult to maintain and troubleshoot.

Serverless patterns help achieve:

* Loose coupling between components.
* Independent service deployment.
* Scalable workload processing.
* Reliable asynchronous communication.
* Better failure isolation.
* Controlled execution costs.
* Reusable application architecture.
* Improved observability.

# 🗁 Serverless Pattern Categories

Serverless patterns can be grouped into several categories:

| Category | Purpose |
|---|---|
| API Patterns | Expose application functionality |
| Integration Patterns | Connect independent services |
| Event-Driven Patterns | React to application events |
| Processing Patterns | Handle asynchronous workloads |
| Orchestration Patterns | Coordinate multi-step operations |
| Data Patterns | Manage application data |
| Reliability Patterns | Handle failures and recovery |
| Security Patterns | Protect service communication |

# 🗁 Function as an API Backend

This pattern uses serverless functions to implement backend operations exposed through an API gateway.

```mermaid
flowchart TD
    A["Client Application"] --> B["API Gateway"]
    B --> C["Authentication"]
    C --> D["Serverless Function"]
    D --> E["Database"]
    D --> F["Response"]
    F --> B
    B --> A
```

**Workflow:**

1. A client sends an HTTP request.
2. The API gateway receives the request.
3. Authentication and authorization are performed.
4. The gateway invokes the appropriate function.
5. The function executes application logic.
6. The function accesses required resources.
7. The API returns a response.

**Use cases:**

* User management APIs.
* Product catalog APIs.
* Order management.
* Authentication endpoints.
* Backend services for web and mobile applications.

# 🗁 Function Composition

Function composition combines multiple functions to complete a larger operation.

Each function performs a specific responsibility.

```mermaid
flowchart TD
    A["Start"] --> B["Validate Request"]
    B --> C["Process Data"]
    C --> D["Store Result"]
    D --> E["Send Notification"]
    E --> F["Complete"]
```

**Example:** An order processing application may use separate functions for validation, inventory management, payment processing, and notification.

Function composition is useful when individual operations can be independently maintained and reused.

For complex or long-running processes, use a workflow orchestration service rather than implementing all coordination through tightly coupled function calls.

# 🗁 Event-Driven Architecture

Event-driven architecture allows services to communicate through events.

A producer publishes an event, and one or more consumers process it.

```mermaid
flowchart TD
    A["Order Service"] --> B["Event Bus"]
    B --> C["Inventory Consumer"]
    B --> D["Payment Consumer"]
    B --> E["Notification Consumer"]
    C --> F["Inventory Database"]
    D --> G["Payment Service"]
    E --> H["Notification Service"]
```

**Example event:**

```json
{
  "eventType": "order.created",
  "orderId": "ORD-1001",
  "customerId": "USR-1001",
  "total": 2500,
  "currency": "BDT"
}
```

**Benefits:**

* Loose coupling.
* Independent consumers.
* Flexible event routing.
* Asynchronous processing.
* Easier integration of additional services.

**Considerations:**

* Duplicate event delivery.
* Event ordering.
* Schema compatibility.
* Retry behavior.
* Dead-letter handling.
* Eventual consistency.

# 🗁 Queue-Based Load Leveling

Queue-based load leveling uses a message queue to buffer incoming work before processing.

It separates request producers from processing consumers.

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Message Producer"]
    B --> C["Message Queue"]
    C --> D["Worker Function 1"]
    C --> E["Worker Function 2"]
    C --> F["Worker Function 3"]
    D --> G["Backend Service"]
    E --> G
    F --> G
```

**Workflow:**

1. The application receives a request.
2. The producer creates a message.
3. The message is placed in a queue.
4. Worker functions retrieve messages.
5. Workers process the messages.
6. Successfully processed messages are acknowledged.

**Benefits:**

* Traffic buffering.
* Reduced pressure on backend systems.
* Independent producer and consumer scaling.
* Improved resilience during temporary processing failures.

**Use cases:**

* Email delivery.
* Image processing.
* Report generation.
* Background jobs.
* Bulk data processing.

# 🗁 Publish-Subscribe Pattern

Publish-subscribe allows one publisher to distribute events to multiple independent subscribers.

```mermaid
flowchart TD
    A["Publisher"] --> B["Topic or Event Bus"]
    B --> C["Subscriber A"]
    B --> D["Subscriber B"]
    B --> E["Subscriber C"]
```

Each subscriber receives events according to the messaging service's delivery and subscription configuration.

**Use cases:**

* Order notifications.
* Inventory updates.
* Application alerts.
* Business event distribution.
* Multi-service integration.

**Important considerations:**

* Subscriber independence.
* Delivery guarantees.
* Duplicate messages.
* Subscription filtering.
* Retry and dead-letter policies.

# 🗁 Fan-Out and Fan-In Pattern

Fan-out distributes work across multiple parallel tasks. Fan-in collects or aggregates their results.

```mermaid
flowchart TD
    A["Incoming Task"] --> B["Fan-Out"]
    B --> C["Worker A"]
    B --> D["Worker B"]
    B --> E["Worker C"]
    C --> F["Fan-In"]
    D --> F
    E --> F
    F --> G["Aggregated Result"]
```

**Example:** A report generation system processes several independent data sources in parallel and combines the results into one report.

**Benefits:**

* Parallel processing.
* Reduced total processing time for suitable workloads.
* Independent task execution.
* Efficient handling of large workloads.

**Challenges:**

* Partial failures.
* Result aggregation.
* Concurrency limits.
* Task coordination.
* Timeout management.

# 🗁 Workflow Orchestration Pattern

Workflow orchestration coordinates multiple operations through a managed workflow engine.

```mermaid
flowchart TD
    A["Start Workflow"] --> B["Validate Order"]
    B --> C["Check Inventory"]
    C --> D{"Available?"}
    D -->|Yes| E["Process Payment"]
    D -->|No| F["Reject Order"]
    E --> G["Update Order"]
    G --> H["Send Notification"]
    F --> I["End"]
    H --> I
```

The workflow engine manages execution state and coordinates the steps according to its supported execution model.

**Use cases:**

* Order processing.
* Payment workflows.
* User onboarding.
* Document approval.
* Multi-step data processing.
* Long-running business operations.

# 🗁 Saga Pattern

The saga pattern manages distributed business transactions through a sequence of local transactions.

If a later step fails, the system may execute compensating actions for earlier successful steps.

```mermaid
flowchart TD
    A["Start Saga"] --> B["Reserve Inventory"]
    B --> C["Process Payment"]
    C --> D{"Payment Successful?"}
    D -->|Yes| E["Confirm Order"]
    D -->|No| F["Release Inventory"]
    E --> G["Complete"]
    F --> H["Compensated"]
```

**Example:**

An order workflow may reserve inventory, process payment, and confirm the order.

If payment fails, a compensating action releases the reserved inventory.

A compensation is a new business operation, not a true rollback of an already committed transaction.

**Important considerations:**

* Idempotent operations.
* Compensation failures.
* Durable workflow state.
* Retry policies.
* Monitoring and reconciliation.

# 🗁 Backend for Frontend Pattern

Backend for Frontend (BFF) provides a dedicated backend for a particular client application or user experience.

For example, a mobile application and a web application may need different API responses.

```mermaid
flowchart TD
    A["Mobile Application"] --> B["Mobile BFF"]
    C["Web Application"] --> D["Web BFF"]
    B --> E["Shared Serverless Services"]
    D --> E
    E --> F["Database"]
```

**Benefits:**

* Client-specific API design.
* Reduced unnecessary data transfer.
* Independent frontend evolution.
* Better control over client-specific authentication and authorization.

**Considerations:**

* Additional service maintenance.
* Possible duplication of business logic.
* More deployment and monitoring requirements.

Business rules should generally remain in shared domain services rather than being duplicated across BFF implementations.

# 🗁 Database per Service Pattern

This pattern gives each service ownership of its own data store or logical data boundary.

```mermaid
flowchart TD
    A["Order Service"] --> B["Order Database"]
    C["Customer Service"] --> D["Customer Database"]
    E["Inventory Service"] --> F["Inventory Database"]
```

**Benefits:**

* Independent data ownership.
* Reduced direct database coupling.
* Service-specific data models.
* Independent scaling and evolution.

**Challenges:**

* Distributed transactions.
* Data duplication.
* Eventual consistency.
* Cross-service queries.
* Data synchronization.

Services should communicate through well-defined APIs or events rather than directly modifying another service's private data.

# 🗁 CQRS Pattern

Command Query Responsibility Segregation (CQRS) separates operations that change data from operations that read data.

```mermaid
flowchart TD
    A["Client"] --> B["Command API"]
    A --> C["Query API"]
    B --> D["Command Function"]
    D --> E["Write Model"]
    E --> F["Events"]
    F --> G["Projection Function"]
    G --> H["Read Model"]
    C --> I["Query Function"]
    I --> H
```

**Command operations:**

* Create records.
* Update records.
* Delete records.
* Execute business operations.

**Query operations:**

* Retrieve records.
* Search data.
* Generate read responses.
* Produce reporting views.

CQRS can improve read scalability and allow specialized data models, but introduces synchronization and consistency complexity.

It should be used when the benefits justify the additional architectural overhead.

# 🗁 Event Sourcing Pattern

Event sourcing stores changes as an ordered sequence of domain events rather than keeping only the latest state.

For example:

```text
AccountCreated
MoneyDeposited
MoneyWithdrawn
MoneyDeposited
```

The current account state can be derived by applying the relevant events in sequence.

```mermaid
flowchart TD
    A["Command"] --> B["Domain Logic"]
    B --> C["Event Store"]
    C --> D["Event 1"]
    C --> E["Event 2"]
    C --> F["Event 3"]
    D --> G["State Projection"]
    E --> G
    F --> G
    G --> H["Current State"]
```

**Benefits:**

* Historical state reconstruction.
* Detailed audit history.
* Event-based integration.
* Multiple read-model projections.

**Challenges:**

* Event schema evolution.
* Event replay.
* Projection maintenance.
* Storage growth.
* Ordering and consistency.

Event sourcing is not necessary for every application. Use it when the business requires an event history as a primary source of truth.

# 🗁 Strangler Fig Pattern

The strangler fig pattern modernizes a legacy application gradually by routing selected functionality to new services.

```mermaid
flowchart TD
    A["Client"] --> B["Routing Layer"]
    B --> C["Legacy Application"]
    B --> D["New Serverless Services"]
    D --> E["Managed Database"]
    C --> F["Legacy Data Store"]
```

Over time, more responsibilities move from the legacy application to the new architecture.

**Benefits:**

* Incremental modernization.
* Reduced migration risk.
* Gradual replacement.
* Controlled service adoption.

**Considerations:**

* Data synchronization.
* Routing complexity.
* Shared authentication.
* Legacy integration.
* Migration monitoring.

# 🗁 Retry and Dead-Letter Pattern

Distributed serverless systems must handle temporary failures and messages that cannot be processed successfully.

A retry mechanism attempts failed operations again according to a configured policy.

A dead-letter queue stores messages that cannot be processed after the configured delivery or retry policy is exhausted.

```mermaid
flowchart TD
    A["Message Queue"] --> B["Worker Function"]
    B --> C{"Processing Successful?"}
    C -->|Yes| D["Acknowledge Message"]
    C -->|No| E["Retry Policy"]
    E --> F{"Retry Available?"}
    F -->|Yes| B
    F -->|No| G["Dead-Letter Queue"]
    G --> H["Investigation and Recovery"]
```

Use:

* Exponential backoff.
* Maximum retry attempts.
* Visibility timeout or equivalent delivery controls.
* Idempotent processing.
* Dead-letter monitoring.
* Controlled message redrive.

Retry and delivery behavior varies by event source and cloud provider.

# 🗁 Circuit Breaker Pattern

A circuit breaker prevents an application from repeatedly calling a service that is failing or unavailable.

It commonly has three states:

* **Closed:** Requests are allowed.
* **Open:** Requests are rejected or redirected without calling the failing service.
* **Half-open:** A limited number of requests test whether the service has recovered.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Recovery interval elapsed
    HalfOpen --> Closed: Test requests succeed
    HalfOpen --> Open: Test requests fail
```

This pattern helps prevent cascading failures and reduces unnecessary load on unhealthy dependencies.

# 🗁 Cache-Aside Pattern

Cache-aside loads data into a cache when the application needs it.

```mermaid
flowchart TD
    A["Application Request"] --> B["Check Cache"]
    B --> C{"Cache Hit?"}
    C -->|Yes| D["Return Cached Data"]
    C -->|No| E["Query Database"]
    E --> F["Store Result in Cache"]
    F --> D
```

**Benefits:**

* Reduced database load.
* Lower latency for repeated reads.
* Better performance for frequently accessed data.

**Considerations:**

* Cache expiration.
* Invalidation.
* Stale data.
* Cache stampedes.
* Memory and service costs.

# 🗁 Scheduled Execution Pattern

Scheduled execution runs functions at defined times or intervals.

Examples include:

* Daily report generation.
* Periodic cleanup.
* Scheduled backups.
* Data synchronization.
* Subscription renewal checks.
* Monitoring tasks.

```mermaid
flowchart TD
    A["Scheduler"] --> B["Scheduled Event"]
    B --> C["Serverless Function"]
    C --> D["Database or Storage"]
    C --> E["Notification Service"]
```

Use an appropriate time zone, consider daylight-saving changes where relevant, and make scheduled operations idempotent to handle duplicate or delayed invocations.

# 🗁 Webhook Integration Pattern

Webhooks allow external systems to notify a serverless application when an event occurs.

```mermaid
sequenceDiagram
    participant E as External Service
    participant A as API Gateway
    participant F as Serverless Function
    participant Q as Message Queue

    E->>A: Webhook Request
    A->>F: Invoke Handler
    F->>F: Verify Signature
    F->>F: Validate Payload
    F->>Q: Publish Event
    F-->>E: Acknowledge Request
```

Important practices include:

* Verify webhook signatures.
* Validate payloads.
* Prevent replay attacks.
* Use idempotency keys or event identifiers.
* Acknowledge requests promptly.
* Process lengthy operations asynchronously.
* Monitor failed deliveries.

# 🗁 Pattern Selection Guidelines

| Requirement | Suitable Pattern |
|---|---|
| HTTP-based application backend | Function as an API Backend |
| Independent business operations | Function Composition |
| Loose event-based integration | Event-Driven Architecture |
| Buffer sudden traffic spikes | Queue-Based Load Leveling |
| Distribute events to multiple consumers | Publish-Subscribe |
| Parallel processing | Fan-Out and Fan-In |
| Coordinate multi-step operations | Workflow Orchestration |
| Distributed business transactions | Saga |
| Client-specific APIs | Backend for Frontend |
| Independent service data ownership | Database per Service |
| Separate reads and writes | CQRS |
| Maintain complete event history | Event Sourcing |
| Gradually replace a legacy system | Strangler Fig |
| Handle repeated processing failures | Retry and Dead-Letter |
| Protect unhealthy dependencies | Circuit Breaker |
| Accelerate frequent reads | Cache-Aside |
| Run recurring operations | Scheduled Execution |
| Receive external system notifications | Webhook Integration |

# 🗁 Practical Example: E-Commerce Architecture

An e-commerce application can combine several serverless patterns.

```mermaid
flowchart TD
    A["Customer"] --> B["API Gateway"]
    B --> C["Order Function"]
    C --> D["Order Database"]
    C --> E["Order Created Event"]
    E --> F["Event Bus"]
    F --> G["Inventory Function"]
    F --> H["Payment Function"]
    F --> I["Notification Function"]
    G --> J["Inventory Database"]
    H --> K["Payment Service"]
    I --> L["Email or SMS Service"]
    G --> M["Workflow Orchestrator"]
    H --> M
    M --> N["Order Completion"]
```

The architecture combines:

* API backend pattern for customer requests.
* Event-driven communication for order processing.
* Publish-subscribe for independent consumers.
* Workflow orchestration for coordination.
* Saga compensation for distributed failures.
* Database per service for data ownership.
* Monitoring for operational visibility.

# 🗁 Hands-On Lab: Design a Serverless Architecture

**Objective:** Design a serverless e-commerce order processing system using appropriate architectural patterns.

**Tasks:**

1. Define the application requirements.
2. Identify the required serverless services.
3. Design an API backend for customer requests.
4. Create an event-driven order processing flow.
5. Add a message queue for background processing.
6. Design parallel inventory and notification operations.
7. Introduce workflow orchestration for payment and order coordination.
8. Define compensation actions for failed operations.
9. Choose database ownership boundaries.
10. Add retry and dead-letter handling.
11. Design authentication and authorization.
12. Add monitoring and distributed tracing.
13. Document expected failure scenarios.

**Expected Result:**

A documented serverless architecture that combines suitable design patterns to support reliable, scalable, and maintainable application behavior.

# 🗁 Common Mistakes

* Applying serverless patterns without understanding their trade-offs.
* Using event-driven architecture for every operation.
* Creating excessive function-to-function dependencies.
* Implementing complex workflows without orchestration.
* Assuming retries guarantee successful processing.
* Ignoring duplicate event delivery.
* Using CQRS without a clear requirement.
* Introducing event sourcing unnecessarily.
* Sharing databases between services without clear ownership.
* Ignoring eventual consistency.
* Treating compensation as a true distributed rollback.
* Overlooking observability and failure recovery.

# 🗁 Knowledge Check

1. What is the function-as-an-API-backend pattern?
2. How does function composition work?
3. What is the difference between event-driven and request-driven communication?
4. How does queue-based load leveling protect backend services?
5. What is the purpose of fan-out and fan-in?
6. How does the saga pattern handle distributed transactions?
7. What is the purpose of the Backend for Frontend pattern?
8. What is the difference between CQRS and event sourcing?
9. How does the circuit breaker pattern prevent cascading failures?
10. Why is idempotency important in retry-based processing?
11. When should the strangler fig pattern be used?
12. What factors should influence architectural pattern selection?

# 🗁 Summary

Serverless patterns provide reusable approaches for designing distributed cloud applications.

Patterns such as event-driven architecture, queue-based processing, fan-out and fan-in, workflow orchestration, saga, CQRS, and circuit breaker address different application requirements.

Effective architecture depends on selecting patterns deliberately, understanding their trade-offs, and designing for reliability, security, scalability, and observability.
