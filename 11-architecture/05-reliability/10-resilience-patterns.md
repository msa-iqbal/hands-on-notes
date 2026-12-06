# Resilience Patterns

Resilience patterns are architectural and engineering techniques used to help software systems continue operating when components fail, dependencies become unavailable, or unexpected conditions occur.

Modern applications depend on databases, APIs, message brokers, network services, storage systems, and other infrastructure components. Any of these dependencies can experience failures.

Resilience engineering focuses on designing systems that can:

* Detect failures.
* Contain failures.
* Recover from failures.
* Maintain essential functionality.
* Prevent failures from spreading.
* Restore normal operation.

Resilience is not achieved through a single technique. It requires combining multiple patterns that address different failure scenarios.

# 🗁 What Is System Resilience?

System resilience is the ability of a system to withstand disruptions, adapt to unexpected conditions, and recover while maintaining acceptable functionality.

A resilient system does not necessarily prevent every failure.

Instead, it is designed to handle failures without allowing them to cause widespread service disruption.

For example, an e-commerce application may continue allowing customers to browse products even when its recommendation service becomes unavailable.

The recommendation feature may temporarily stop working, but the essential shopping experience remains available.

# 🗁 Why Resilience Patterns Matter

Distributed applications operate across multiple independent components.

Failures can occur because of:

* Network interruptions.
* Database outages.
* Service crashes.
* Infrastructure failures.
* Resource exhaustion.
* Traffic spikes.
* Configuration errors.
* Software defects.
* External provider outages.

Without appropriate resilience mechanisms, a localized failure can affect the entire application.

Resilience patterns help reduce this risk.

# 🗁 Resilience Engineering Principles

Important resilience principles include:

**Fault Isolation**

Prevent failures in one component from unnecessarily affecting other components.

**Graceful Degradation**

Maintain essential functionality when optional capabilities become unavailable.

**Controlled Recovery**

Restore failed components without overwhelming them with requests.

**Failure Detection**

Identify unhealthy dependencies and infrastructure components quickly.

**Resource Protection**

Prevent excessive requests, long-running operations, and resource exhaustion.

**Redundancy**

Maintain alternative resources or service instances when required.

**Observability**

Collect metrics, logs, and traces to understand failures and recovery behavior.

# 🗁 Overview of Resilience Patterns

The following patterns address different aspects of system resilience.

| Pattern | Primary Purpose |
|---|---|
| Timeout | Limit how long an operation can wait |
| Retry | Repeat operations after transient failures |
| Exponential Backoff | Increase delays between retry attempts |
| Jitter | Randomize retry delays |
| Circuit Breaker | Stop repeated calls to unhealthy dependencies |
| Bulkhead | Isolate resources between components |
| Rate Limiting | Restrict request volume |
| Load Shedding | Reject excess workload |
| Health Check | Determine component health |
| Failover | Switch to an alternative component |
| Redundancy | Maintain additional resources |
| Graceful Degradation | Preserve essential functionality |
| Queue-Based Buffering | Absorb temporary workload spikes |
| Idempotency | Prevent duplicate effects from repeated operations |

These patterns are complementary rather than interchangeable.

# 🗁 Timeout Pattern

A timeout defines the maximum duration an operation is allowed to take.

Without timeouts, requests may wait indefinitely for unavailable dependencies.

Example:

```javascript
async function fetchUser(userId) {
  const controller = new AbortController();

  const timeout = setTimeout(() => {
    controller.abort();
  }, 5000);

  try {
    const response = await fetch(
      `https://api.example.com/users/${userId}`,
      { signal: controller.signal }
    );

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    return await response.json();
  } finally {
    clearTimeout(timeout);
  }
}
```

Timeouts protect application resources and establish predictable operation deadlines.

Important considerations:

* Set realistic timeout values.
* Consider downstream service latency.
* Propagate deadlines across service calls.
* Avoid setting every dependency timeout independently without considering the total request budget.
* Handle timeout errors appropriately.

# 🗁 Retry Pattern

The retry pattern repeats an operation when a failure is considered temporary.

Examples include:

* Temporary network errors.
* Connection resets.
* Rate-limit responses with an appropriate retry instruction.
* Temporary service unavailability.

Example:

```javascript
async function retry(operation, attempts = 3) {
  let lastError;

  for (let attempt = 1; attempt <= attempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === attempts) {
        break;
      }
    }
  }

  throw lastError;
}
```

Retries should be limited and applied only to operations that are safe to repeat.

For non-idempotent operations, use an idempotency mechanism or another strategy that prevents duplicate side effects.

# 🗁 Exponential Backoff

Exponential backoff increases the waiting period between retry attempts.

A common formula is:

\[
D_n = \min(D_{\max}, D_0 \times 2^n)
\]

Where:

* \(D_n\) is the delay for an attempt.
* \(D_0\) is the initial delay.
* \(D_{\max}\) is the maximum delay.
* \(n\) is the retry index.

For example, an application may use:

* First retry: 1 second.
* Second retry: 2 seconds.
* Third retry: 4 seconds.
* Fourth retry: 8 seconds.

This reduces pressure on a dependency that may be temporarily unavailable.

# 🗁 Jitter Pattern

Jitter introduces randomness into retry delays.

Without jitter, multiple clients may retry simultaneously after experiencing the same outage.

This can create a synchronized traffic spike known as a thundering herd.

Example:

```javascript
function calculateRetryDelay(attempt) {
  const baseDelay = 1000;
  const maximumDelay = 30000;

  const exponentialDelay = Math.min(
    maximumDelay,
    baseDelay * 2 ** attempt
  );

  return Math.random() * exponentialDelay;
}
```

Jitter helps distribute retry traffic over time.

# 🗁 Circuit Breaker Pattern

A circuit breaker prevents repeated calls to an unhealthy dependency.

It typically uses three states:

* Closed.
* Open.
* Half-open.

When failures exceed a configured threshold, the circuit opens and rejects requests.

After a recovery interval, it allows limited test requests.

```mermaid id="e5f3kg"
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Recovery interval expires
    HalfOpen --> Closed: Dependency recovered
    HalfOpen --> Open: Dependency still failing
```

Circuit breakers help isolate failures and reduce unnecessary traffic.

# 🗁 Bulkhead Pattern

The bulkhead pattern isolates resources so that a failure in one component does not consume resources needed by other components.

The concept comes from ship compartments. If one compartment floods, the remaining compartments can help keep the ship operational.

In software systems, bulkheads can isolate:

* Thread pools.
* Connection pools.
* Worker pools.
* Concurrent request limits.
* Service-specific resource allocations.

Example architecture:

```mermaid id="a8j2rm"
flowchart TD
    A["Application"] --> B["Resource Isolation"]
    B --> C["Payment Worker Pool"]
    B --> D["Inventory Worker Pool"]
    B --> E["Notification Worker Pool"]
    C --> F["Payment Service"]
    D --> G["Inventory Service"]
    E --> H["Notification Service"]
```

If the notification service becomes slow, its worker pool can become saturated without consuming all resources assigned to payment processing.

# 🗁 Rate Limiting Pattern

Rate limiting controls how many requests a client or service can make within a defined period.

For example:

* 100 requests per minute per user.
* 1,000 requests per minute per API key.
* 500 concurrent operations per service.

Rate limiting protects services from excessive traffic and helps maintain predictable resource consumption.

Common algorithms include:

* Fixed Window Counter.
* Sliding Window Log.
* Sliding Window Counter.
* Token Bucket.
* Leaky Bucket.

Rate limiting controls incoming traffic, while a circuit breaker responds to dependency health.

# 🗁 Load Shedding Pattern

Load shedding intentionally rejects or discards some incoming workload when a system approaches its capacity limits.

Its purpose is to protect critical operations from resource exhaustion.

For example, an online store may temporarily reject nonessential recommendation requests while preserving checkout and payment operations.

Load shedding can prioritize requests based on:

* Business importance.
* Request priority.
* Available resources.
* User classification.
* Service health.

```mermaid id="p9r5wd"
flowchart TD
    A["Incoming Requests"] --> B["Load Evaluation"]
    B --> C{"Capacity Available?"}
    C -->|Yes| D["Process Request"]
    C -->|No| E["Apply Load Shedding"]
    E --> F["Reject or Defer Low-Priority Work"]
    E --> G["Preserve Critical Work"]
```

# 🗁 Health Check Pattern

Health checks determine whether a component is functioning correctly.

Two common health-check categories are:

**Liveness Check**

Determines whether an application process is running and should continue operating.

**Readiness Check**

Determines whether an application instance is ready to receive traffic.

Some systems also expose startup checks to distinguish slow initialization from an unhealthy process.

Health checks are commonly used by:

* Load balancers.
* Container orchestration platforms.
* Service discovery systems.
* Monitoring platforms.
* Deployment systems.

Health checks should be designed carefully. A dependency outage should not necessarily cause every application instance to fail its liveness check and restart continuously.

# 🗁 Failover Pattern

Failover switches operations from a failed component to an alternative component.

Common failover scenarios include:

* Primary database to standby database.
* Primary server to secondary server.
* Active network path to backup network path.
* Primary service region to secondary region.

```mermaid id="m3k8vx"
flowchart TD
    A["Application"] --> B["Primary Service"]
    B --> C{"Primary Healthy?"}
    C -->|Yes| D["Continue Processing"]
    C -->|No| E["Activate Failover"]
    E --> F["Secondary Service"]
    F --> G["Continue Processing"]
```

Failover can be automatic or manual.

Important considerations include:

* Health detection accuracy.
* Recovery time.
* Data consistency.
* Replication lag.
* Split-brain prevention.
* Failback procedures.

# 🗁 Redundancy Pattern

Redundancy means maintaining additional resources that can provide service when primary resources fail.

Examples include:

* Multiple application instances.
* Replicated databases.
* Redundant network connections.
* Multiple availability zones.
* Backup storage systems.

Redundancy improves availability, but additional resources must be configured and tested correctly.

A redundant component that shares the same failure domain as the primary component may not provide meaningful protection.

# 🗁 Graceful Degradation Pattern

Graceful degradation allows a system to continue providing essential functionality when optional services become unavailable.

For example, an e-commerce application may continue allowing users to:

* Browse products.
* View cached product information.
* Manage shopping carts.
* Access account information.

Meanwhile, recommendation services or product reviews may be temporarily unavailable.

```mermaid id="q2n6fc"
flowchart TD
    A["E-Commerce Application"] --> B["Core Features"]
    A --> C["Optional Features"]
    B --> D["Continue Operating"]
    C --> E{"Optional Service Available?"}
    E -->|Yes| F["Full Experience"]
    E -->|No| G["Reduced Experience"]
```

Graceful degradation should preserve business correctness and clearly communicate unavailable functionality.

# 🗁 Queue-Based Buffering

Queue-based buffering temporarily stores messages or tasks when consumers cannot process them immediately.

A queue helps absorb temporary traffic spikes and decouple producers from consumers.

Example:

```mermaid id="c7w4nk"
flowchart LR
    A["Producer"] --> B["Message Queue"]
    B --> C["Consumer"]
    C --> D["Processing Service"]
```

If consumers become temporarily slower, messages can remain queued until processing capacity becomes available.

Important considerations include:

* Queue capacity.
* Message retention.
* Delivery guarantees.
* Retry policies.
* Dead-letter queues.
* Message ordering.
* Backpressure.

A queue does not create unlimited processing capacity. If incoming traffic continuously exceeds consumer throughput, backlog growth must be controlled.

# 🗁 Idempotency Pattern

Idempotency ensures that repeating an operation does not produce additional unintended effects.

This is especially important when network failures make operation outcomes uncertain.

For example, a payment request may reach the payment provider successfully, but the response may be lost.

The client may retry because it cannot determine whether the payment succeeded.

An idempotency key allows the service to recognize the repeated request and avoid charging the customer twice.

```mermaid id="v4h9ds"
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    C->>A: Payment + Idempotency Key
    A->>D: Check Key
    D-->>A: No Previous Result
    A->>D: Store Operation Result
    A-->>C: Payment Result
    C->>A: Retry with Same Key
    A->>D: Check Key
    D-->>A: Existing Result
    A-->>C: Return Existing Result
```

Idempotency is particularly useful for payment processing, order creation, and other operations with important side effects.

# 🗁 Combining Resilience Patterns

A production system usually combines multiple patterns.

Consider an application communicating with an external payment provider.

A suitable design may include:

* Timeout to limit request duration.
* Retry for selected transient failures.
* Exponential backoff and jitter to distribute retries.
* Circuit breaker to stop repeated calls during sustained failures.
* Bulkhead to isolate payment-processing resources.
* Rate limiting to control traffic.
* Idempotency to prevent duplicate payments.
* Monitoring to detect and investigate failures.

```mermaid id="k6w3pz"
flowchart TD
    A["Payment Request"] --> B["Rate Limiter"]
    B --> C["Bulkhead"]
    C --> D["Circuit Breaker"]
    D --> E["Timeout"]
    E --> F["Payment Provider"]
    F --> G{"Operation Result"}
    G -->|Success| H["Return Result"]
    G -->|Transient Failure| I["Retry with Backoff and Jitter"]
    I --> D
    G -->|Persistent Failure| J["Controlled Failure or Safe Fallback"]
    H --> K["Idempotency Result"]
    J --> K
```

The exact order and responsibilities depend on the application architecture.

For example, retry attempts should respect the original request deadline and should not continue when the circuit is open.

# 🗁 Retry and Circuit Breaker Coordination

Retries and circuit breakers must be coordinated.

A poorly configured retry mechanism can overwhelm a failing dependency.

A poorly configured circuit breaker can interrupt operations unnecessarily.

Recommended practices:

* Retry only appropriate transient failures.
* Limit retry attempts.
* Use exponential backoff and jitter.
* Respect the overall request deadline.
* Avoid retrying when the circuit is open.
* Ensure retries do not multiply across several service layers.
* Use idempotency for operations with side effects.

The circuit breaker should observe the outcomes of actual dependency attempts, not treat every locally rejected retry as a new dependency failure.

# 🗁 Resilience Patterns in Microservices

Microservices introduce network communication between independently deployed services.

Each service may experience failures independently.

A resilient microservices architecture may combine:

* API gateway rate limiting.
* Service-to-service timeouts.
* Circuit breakers for remote dependencies.
* Bulkheads for resource isolation.
* Message queues for asynchronous processing.
* Health checks for traffic management.
* Redundant service instances.
* Distributed tracing for failure investigation.

```mermaid id="x5m2qr"
flowchart TD
    A["Client"] --> B["API Gateway"]
    B --> C["Order Service"]
    C --> D["Payment Service"]
    C --> E["Inventory Service"]
    C --> F["Notification Service"]
    D --> G["Payment Provider"]
    E --> H["Inventory Database"]
    F --> I["Message Broker"]
    C -.-> J["Timeouts and Circuit Breakers"]
    D -.-> J
    E -.-> J
    F -.-> J
```

Each service should define how it behaves when its own dependencies become unavailable.

# 🗁 Resilience Patterns in Database Communication

Databases are critical dependencies for many applications.

Resilience mechanisms can help protect database operations from temporary failures and excessive workloads.

Useful techniques include:

* Connection pooling.
* Connection timeouts.
* Query timeouts.
* Bounded retries for transient failures.
* Read replicas.
* Database failover.
* Bulkheads for database connections.
* Circuit breakers where appropriate.
* Backpressure for database-bound workloads.

Database failover must account for data consistency and transaction outcomes.

A connection failure does not always mean that a transaction was rolled back. The application may need to determine whether an operation committed before retrying it.

# 🗁 Resilience Testing

Resilience should be verified through testing rather than assumed from architecture diagrams.

Important testing approaches include:

**Unit Testing**

Verify individual patterns and their expected behavior.

**Integration Testing**

Test interactions between application components and dependencies.

**Fault Injection**

Intentionally introduce failures such as:

* Network latency.
* Connection failures.
* Service unavailability.
* HTTP errors.
* Database timeouts.
* Resource exhaustion.

**Load Testing**

Evaluate system behavior under expected and excessive traffic.

**Chaos Engineering**

Introduce controlled failures into a system to discover weaknesses that may not appear during normal operation.

Testing should verify both failure handling and recovery behavior.

# 🗁 Common Resilience Anti-Patterns

| Anti-Pattern | Consequence |
|---|---|
| Unlimited retries | Excessive workload and retry storms |
| Missing timeouts | Requests may wait indefinitely |
| No circuit breakers | Repeated calls to failing dependencies |
| Shared resource pools | One component can exhaust resources for others |
| Unlimited queue growth | Memory or storage exhaustion |
| Unsafe fallback responses | Incorrect business outcomes |
| No health checks | Unhealthy components may continue receiving traffic |
| Uncoordinated failover | Split-brain or inconsistent data |
| No recovery testing | Failures may remain undiscovered until production incidents |
| Excessive resilience complexity | Difficult maintenance and unexpected behavior |

# 🗁 Resilience Design Best Practices

* Identify critical dependencies and their failure modes.
* Define service-level objectives.
* Set appropriate timeouts and request deadlines.
* Apply bounded retries only where appropriate.
* Use exponential backoff and jitter.
* Protect dependencies with circuit breakers.
* Isolate critical resources using bulkheads.
* Apply rate limiting and backpressure.
* Design safe fallback behavior.
* Use redundancy across independent failure domains.
* Monitor system health and dependency behavior.
* Test failure scenarios regularly.
* Document recovery procedures.
* Ensure that resilience mechanisms do not compromise business correctness.

# 🗁 Resilience Implementation Checklist

**Architecture**

* [ ] Critical dependencies are identified.
* [ ] Failure boundaries are documented.
* [ ] Essential and optional features are distinguished.
* [ ] Redundancy and failover strategies are defined.

**Request Handling**

* [ ] Timeouts and deadlines are configured.
* [ ] Retries are bounded.
* [ ] Backoff and jitter are implemented where appropriate.
* [ ] Circuit breakers protect important dependencies.
* [ ] Idempotency is implemented for relevant operations.

**Resource Protection**

* [ ] Bulkheads isolate critical resources.
* [ ] Rate limits are configured.
* [ ] Queue capacity is controlled.
* [ ] Backpressure is supported.
* [ ] Load shedding protects essential workloads.

**Recovery**

* [ ] Health checks are available.
* [ ] Failover procedures are tested.
* [ ] Fallback behavior is safe.
* [ ] Recovery procedures are documented.

**Observability and Testing**

* [ ] Metrics and logs are collected.
* [ ] Distributed traces are available where appropriate.
* [ ] Failure scenarios are tested.
* [ ] Recovery behavior is verified.
* [ ] Operational alerts are configured.

# 🗁 Summary

Resilience patterns help software systems tolerate failures, isolate unhealthy components, and recover without causing unnecessary service disruption.

Important patterns include:

* Timeout.
* Retry.
* Exponential backoff.
* Jitter.
* Circuit breaker.
* Bulkhead.
* Rate limiting.
* Load shedding.
* Health checks.
* Failover.
* Redundancy.
* Graceful degradation.
* Queue-based buffering.
* Idempotency.

The most effective resilience strategy combines patterns according to the system's architecture, workload, dependencies, and business requirements.

A resilient application does not depend on every component being healthy at all times. It is designed to handle failures in a controlled and predictable way.
