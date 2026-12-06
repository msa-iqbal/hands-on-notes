# Software Reliability

Software reliability is the ability of a software system to perform its required functions correctly and consistently under specified conditions for a defined period.

Reliable software does more than work under normal conditions. It must also handle failures, recover from unexpected events, protect data, and maintain acceptable service when components become unavailable.

Reliability is a fundamental quality attribute of production systems, particularly distributed applications, APIs, databases, infrastructure platforms, and business-critical services.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain software reliability and distinguish it from availability and resilience.
* Identify common failure modes and single points of failure.
* Understand reliability metrics and service objectives.
* Design fault-tolerant application architectures.
* Implement timeouts, retries, circuit breakers, and graceful degradation.
* Improve data reliability through backups and recovery strategies.
* Apply observability and incident-management practices.
* Evaluate reliability through testing and controlled failure experiments.

# 🗁 Understanding Software Reliability

### 🖆 Reliability Definition

Reliability describes the probability that a system performs its required functions without failure during a specified period and under specified operating conditions.

For example, an order-processing service is reliable when it consistently:

* Accepts valid orders.
* Calculates prices correctly.
* Persists order information.
* Prevents duplicate transactions.
* Handles temporary dependency failures.
* Recovers from infrastructure interruptions.

Reliability is not simply whether an application is running. A service can respond successfully while returning incorrect data, losing transactions, or producing inconsistent results.

### 🖆 Reliability Versus Related Concepts

These concepts are related but represent different engineering properties.

| Concept | Meaning |
|---|---|
| Reliability | Probability of performing correctly without failure over time |
| Availability | Proportion of time a service is operational and usable |
| Durability | Ability to preserve data over time |
| Resilience | Ability to withstand failures and recover while maintaining acceptable behavior |
| Fault tolerance | Ability to continue providing specified functionality despite component failures |
| Recoverability | Ability to restore service and data after disruption |

For example:

* A service can have high availability but low reliability if it frequently returns incorrect results.
* A database can be available but lack durability if acknowledged writes can disappear.
* A resilient application can temporarily lose a dependency while continuing to serve essential functionality.
* A fault-tolerant system can continue operating after an individual server fails.

### 🖆 Reliability Engineering

Reliability engineering is the discipline of designing, operating, and improving systems to reduce failures and their impact.

Its activities include:

* Identifying potential failure modes.
* Evaluating failure probability and impact.
* Removing single points of failure.
* Introducing redundancy and recovery mechanisms.
* Monitoring reliability indicators.
* Testing failure scenarios.
* Learning from production incidents.

Reliability should be designed into a system rather than added only after production failures occur.

# 🗁 Failure Modes and Failure Analysis

### 🖆 Common Software Failure Modes

A failure mode describes how a component or system can stop behaving as expected.

| Failure Mode | Example | Possible Impact |
|---|---|---|
| Hardware failure | Disk or server failure | Service interruption |
| Network failure | Connection loss | Unavailable dependencies |
| Software defect | Unhandled exception | Application crash |
| Resource exhaustion | Memory or connection pool exhaustion | Degraded performance |
| Dependency failure | Payment provider unavailable | Failed transactions |
| Data corruption | Invalid database records | Incorrect application behavior |
| Configuration error | Incorrect environment variable | Startup or runtime failure |
| Traffic overload | Sudden request spike | Increased latency or outages |
| Human error | Accidental production configuration change | Service disruption |

### 🖆 Failure Mode and Effects Analysis

Failure Mode and Effects Analysis (FMEA) is a structured technique for identifying possible failures and evaluating their consequences.

A basic FMEA considers:

* Failure mode: What can go wrong?
* Effect: What happens when it occurs?
* Severity: How serious is the impact?
* Occurrence: How likely is it to happen?
* Detection: How easily can it be detected?
* Mitigation: How can the risk be reduced?

Example:

| Component | Failure Mode | Effect | Mitigation |
|---|---|---|---|
| Database | Primary database unavailable | Requests fail | Failover and recovery |
| Payment API | Provider timeout | Payment status unknown | Idempotency and reconciliation |
| Cache | Cache unavailable | Increased database load | Cache bypass and load controls |
| Queue | Consumer stops | Processing backlog | Monitoring and worker recovery |

A traditional FMEA may calculate a Risk Priority Number:

\[
RPN = Severity \times Occurrence \times Detection
\]

The score helps prioritize investigation, but it should not replace engineering judgment or quantitative risk analysis.

### 🖆 Fault Domains

A fault domain is a boundary within which a failure can affect related components.

Examples include:

* A process.
* A virtual machine.
* A physical server.
* A rack.
* An availability zone.
* A geographic region.
* An external service provider.

Redundancy is most useful when redundant components do not share the same critical failure domain.

For example, two application servers running on the same physical host may both fail when that host fails.

### 🖆 Single Points of Failure

A Single Point of Failure (SPOF) is a component whose failure can cause an entire system or critical capability to become unavailable.

Examples:

* One database server without a recovery strategy.
* A single network gateway.
* One authentication provider with no fallback.
* One message broker without redundancy.
* A single deployment region.

Identify SPOFs through architecture reviews, dependency analysis, and failure testing.

# 🗁 Reliability Metrics

### 🖆 Mean Time to Failure

Mean Time to Failure (MTTF) measures the average operating time before a component experiences a failure.

\[
MTTF = \frac{\text{Total Operating Time}}{\text{Number of Failures}}
\]

MTTF is commonly used for components treated as non-repairable during the measurement period.

Example:

If a device operates for 10,000 hours before five failures are observed:

\[
MTTF = \frac{10000}{5} = 2000 \text{ hours}
\]

### 🖆 Mean Time to Repair

Mean Time to Repair (MTTR) measures the average time required to repair a failed component and restore it to service.

\[
MTTR = \frac{\text{Total Repair Time}}{\text{Number of Repairs}}
\]

A lower MTTR generally indicates faster recovery.

In operational reporting, MTTR is sometimes used to mean Mean Time to Recovery or Mean Time to Restore. Define the exact measurement consistently within your organization.

### 🖆 Mean Time Between Failures

Mean Time Between Failures (MTBF) measures the average time between failures for a repairable system.

\[
MTBF = MTTF + MTTR
\]

This relationship is commonly used in simplified repairable-system models.

Example:

* MTTF: 500 hours.
* MTTR: 5 hours.
* MTBF: 505 hours.

Be careful when interpreting MTBF: it is an average, not a guarantee that a system will operate for that duration without failure.

### 🖆 Failure Rate

Failure rate measures how frequently failures occur relative to operating time.

\[
\lambda = \frac{\text{Number of Failures}}{\text{Total Operating Time}}
\]

For a constant failure-rate model:

\[
MTTF \approx \frac{1}{\lambda}
\]

The constant-rate assumption does not apply to every system or lifecycle phase.

### 🖆 Availability

Availability measures the proportion of time a service is operational and usable.

A commonly used steady-state approximation is:

\[
A = \frac{MTBF}{MTBF + MTTR}
\]

Example:

If a system has an MTBF of 1,000 hours and an MTTR of 2 hours:

\[
A = \frac{1000}{1000 + 2}
\]

\[
A \approx 99.80\%
\]

Availability is often expressed using the number of nines.

| Availability | Approximate Downtime Per 30-Day Month |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 26 seconds |

These are mathematical estimates assuming a 30-day month and continuous measurement.

### 🖆 Error Rate

Error rate measures the proportion of operations that fail.

\[
Error\ Rate = \frac{\text{Failed Operations}}{\text{Total Operations}} \times 100
\]

For example, if 250 requests fail out of 10,000 requests:

\[
Error\ Rate = \frac{250}{10000} \times 100 = 2.5\%
\]

An error-rate metric should define which failures count. For example, expected validation errors may not represent service reliability failures.

# 🗁 Service Reliability Objectives

### 🖆 Service Level Indicator

A Service Level Indicator (SLI) is a quantitative measurement of a service's behavior.

Common SLIs include:

* Request success rate.
* Request latency.
* Availability.
* Data freshness.
* Queue processing delay.
* Successful transaction rate.

Example:

\[
Availability\ SLI =
\frac{\text{Successful Valid Requests}}{\text{Total Valid Requests}}
\]

An SLI must have a clearly defined measurement source, scope, and evaluation window.

### 🖆 Service Level Objective

A Service Level Objective (SLO) is a target value for an SLI over a specified period.

Example:

* Availability SLO: 99.9% over 30 days.
* API latency SLO: 95% of requests complete within 300 ms.
* Processing SLO: 99% of queued jobs complete within five minutes.

SLOs should represent meaningful user expectations rather than arbitrary infrastructure targets.

### 🖆 Service Level Agreement

A Service Level Agreement (SLA) is a formal agreement between a service provider and a customer.

It may define:

* Availability commitments.
* Support response times.
* Service measurement methods.
* Exclusions.
* Compensation or service credits.
* Responsibilities of both parties.

An SLO is an engineering target. An SLA is a contractual or formal service commitment.

### 🖆 Error Budgets

An error budget represents the amount of unreliability permitted by an SLO.

For a 99.9% availability SLO:

\[
Error\ Budget = 100\% - 99.9\% = 0.1\%
\]

During a 30-day period:

\[
Error\ Budget = 43200 \times 0.001 = 43.2 \text{ minutes}
\]

Error budgets help engineering teams balance feature delivery with reliability improvements.

If the error budget is being consumed too quickly, teams may reduce risky deployments, improve testing, or prioritize reliability work.

# 🗁 Designing Reliable Architectures

### 🖆 Redundancy

Redundancy means providing additional components or resources so that the system can continue operating when one component fails.

Common examples include:

* Multiple application instances.
* Database replicas.
* Redundant network connections.
* Multiple availability zones.
* Replicated message brokers.
* Backup infrastructure.

Redundancy introduces additional complexity. Components must be coordinated, monitored, and tested.

### 🖆 Failover

Failover is the process of transferring operations from a failed component to a healthy alternative.

A simplified architecture:

```mermaid
flowchart TD
    Client[Client] --> LB[Load Balancer]
    LB --> A[Application Server A]
    LB --> B[Application Server B]
    A --> DB[(Primary Database)]
    B --> DB
    DB --> R[(Standby Replica)]
    DB -. Failure .-> R
    R --> LB
```

Failover can be:

* Automatic: The system detects a failure and switches to another component.
* Manual: An operator initiates the recovery process.
* Active-passive: One component serves traffic while another waits.
* Active-active: Multiple components serve traffic simultaneously.

Automatic failover requires careful health detection, consistency handling, and split-brain prevention.

### 🖆 Health Checks

Health checks help determine whether an application or dependency is functioning.

Two important health-check types are:

**Liveness check**

Determines whether the application process is alive and should continue running.

A failed liveness check may cause an orchestrator to restart the process.

**Readiness check**

Determines whether the application is ready to receive traffic.

An application may be alive but not ready because it is still initializing or cannot access a required dependency.

Example:

```typescript
import express from "express";

const app = express();

let databaseReady = false;

app.get("/health/live", (_req, res) => {
  res.status(200).json({
    status: "alive",
  });
});

app.get("/health/ready", (_req, res) => {
  if (!databaseReady) {
    return res.status(503).json({
      status: "not-ready",
    });
  }

  return res.status(200).json({
    status: "ready",
  });
});
```

In a real application, `databaseReady` should be maintained by a bounded and reliable dependency-health mechanism rather than an arbitrary permanent boolean.

Health checks should avoid expensive operations and should not expose sensitive internal information publicly.

### 🖆 Load Balancing

Load balancing distributes incoming requests across multiple service instances.

Benefits include:

* Better resource utilization.
* Increased request-processing capacity.
* Reduced dependence on one application instance.
* Support for rolling deployments.
* Improved fault isolation.

Load balancing alone does not guarantee reliability. Shared dependencies, incorrect health checks, and overloaded downstream services can still cause outages.

# 🗁 Fault-Tolerance Patterns

### 🖆 Timeouts

A timeout defines the maximum duration an operation is allowed to take.

Without timeouts, requests may wait indefinitely for unavailable dependencies.

Example:

```typescript
async function fetchWithTimeout(
  url: string,
  timeoutMs: number,
): Promise<Response> {
  const controller = new AbortController();

  const timeout = setTimeout(() => {
    controller.abort();
  }, timeoutMs);

  try {
    return await fetch(url, {
      signal: controller.signal,
    });
  } finally {
    clearTimeout(timeout);
  }
}
```

Timeouts should be based on expected latency, user experience, and the total request deadline.

Use separate timeout budgets for connection establishment, response headers, and total operations when the HTTP client supports them.

### 🖆 Retry Mechanism

A retry mechanism attempts an operation again after a temporary failure.

Suitable retry candidates may include:

* Temporary network interruptions.
* Connection resets.
* Rate-limit responses when a valid retry delay is provided.
* Temporary service-unavailable responses.
* Transient database connection errors.

Do not retry every failure. Invalid input, authorization errors, and permanent business-rule failures generally require different handling.

### 🖆 Exponential Backoff

Exponential backoff increases the delay between retry attempts.

\[
Delay = \min(MaxDelay, BaseDelay \times 2^{Attempt})
\]

Random jitter prevents many clients from retrying simultaneously.

Example:

```typescript
function calculateRetryDelay(
  attempt: number,
  baseDelayMs = 500,
  maxDelayMs = 10_000,
): number {
  const exponentialDelay = Math.min(
    maxDelayMs,
    baseDelayMs * 2 ** attempt,
  );

  return Math.random() * exponentialDelay;
}
```

### 🖆 Bounded Retry Implementation

```typescript
type RetryOptions = {
  maxAttempts: number;
  baseDelayMs: number;
  maxDelayMs: number;
  shouldRetry: (error: unknown) => boolean;
};

function sleep(ms: number): Promise<void> {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function retry<T>(
  operation: () => Promise<T>,
  options: RetryOptions,
): Promise<T> {
  const {
    maxAttempts,
    baseDelayMs,
    maxDelayMs,
    shouldRetry,
  } = options;

  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      const finalAttempt = attempt === maxAttempts - 1;

      if (finalAttempt || !shouldRetry(error)) {
        throw error;
      }

      const exponentialDelay = Math.min(
        maxDelayMs,
        baseDelayMs * 2 ** attempt,
      );

      const jitter = Math.random() * exponentialDelay;

      await sleep(jitter);
    }
  }

  throw new Error("Retry attempts exhausted");
}
```

Usage:

```typescript
const result = await retry(
  () => fetch("https://api.example.com/orders"),
  {
    maxAttempts: 4,
    baseDelayMs: 500,
    maxDelayMs: 5000,
    shouldRetry: (error) => {
      return error instanceof TypeError;
    },
  },
);
```

This example illustrates a bounded retry policy. Production implementations should classify HTTP responses and network errors explicitly, honor applicable `Retry-After` headers, propagate cancellation, and enforce an overall deadline.

Retries can amplify an outage by increasing traffic to an already overloaded dependency. Use bounded retries, backoff, jitter, and concurrency limits.

### 🖆 Idempotency

An operation is idempotent when repeating it produces the same intended effect as performing it once.

For example:

```http
PUT /users/123
```

Setting a user's status to `active` is naturally idempotent when the same resource state is assigned repeatedly.

A payment operation is not automatically idempotent. Retrying it without protection may charge a customer multiple times.

An idempotency key helps identify duplicate requests.

```http
POST /payments
Idempotency-Key: order-784-payment
```

The server should persist the key and its associated operation result using an appropriate uniqueness and transaction strategy.

A repeated request with the same key should return the original outcome instead of executing the business operation again.

### 🖆 Circuit Breaker

A circuit breaker prevents repeated requests to a dependency that is currently failing.

It has three primary states:

| State | Behavior |
|---|---|
| Closed | Requests are allowed; failures are monitored |
| Open | Requests are rejected or handled through fallback |
| Half-open | A limited number of test requests determine whether recovery occurred |

State transitions:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Recovery timeout expires
    HalfOpen --> Closed: Test requests succeed
    HalfOpen --> Open: Test requests fail
```

A simplified implementation:

```typescript
type CircuitState =
  | "closed"
  | "open"
  | "half-open";

class CircuitBreaker {
  private state: CircuitState = "closed";
  private failures = 0;
  private openedAt = 0;

  constructor(
    private readonly threshold = 3,
    private readonly resetTimeoutMs = 5000,
  ) {}

  async execute<T>(
    operation: () => Promise<T>,
  ): Promise<T> {
    if (this.state === "open") {
      const elapsed = Date.now() - this.openedAt;

      if (elapsed < this.resetTimeoutMs) {
        throw new Error("Circuit breaker is open");
      }

      this.state = "half-open";
    }

    try {
      const result = await operation();

      this.failures = 0;
      this.state = "closed";

      return result;
    } catch (error) {
      this.failures++;

      if (
        this.state === "half-open" ||
        this.failures >= this.threshold
      ) {
        this.state = "open";
        this.openedAt = Date.now();
      }

      throw error;
    }
  }
}
```

This is an educational implementation. A production circuit breaker should coordinate concurrent half-open requests, classify failures, support observability, and avoid allowing one successful request to close a circuit while other test requests are still failing.

### 🖆 Bulkhead Pattern

The bulkhead pattern isolates resources so that failure in one part of the system does not exhaust resources needed by another part.

For example:

* Separate connection pools for critical and non-critical services.
* Independent worker pools for different job types.
* Concurrency limits for external API calls.
* Separate resource budgets for background processing.

```mermaid
flowchart TD
    Request[Incoming Requests] --> Router[Service Router]
    Router --> A[Payment Worker Pool]
    Router --> B[Notification Worker Pool]
    Router --> C[Reporting Worker Pool]
    A --> Payment[Payment Provider]
    B --> Email[Email Provider]
    C --> Reports[Reporting Database]
```

If notification processing becomes overloaded, isolated payment workers can continue processing payments.

### 🖆 Rate Limiting

Rate limiting controls how many operations a client or system can perform within a defined period.

Common algorithms include:

* Fixed window.
* Sliding window.
* Token bucket.
* Leaky bucket.

Rate limiting protects services from excessive traffic, abusive clients, and accidental request spikes.

### 🖆 Load Shedding

Load shedding deliberately rejects lower-priority work when the system is overloaded.

Examples:

* Rejecting excess requests with HTTP 429 or 503.
* Delaying non-critical background tasks.
* Disabling expensive reports temporarily.
* Prioritizing authentication and payment operations.

The objective is to preserve critical functionality instead of allowing the entire system to collapse.

### 🖆 Graceful Degradation

Graceful degradation allows an application to provide reduced functionality when a dependency becomes unavailable.

Example:

An e-commerce application may:

* Continue showing product details when recommendations are unavailable.
* Display cached inventory information with an appropriate freshness indication.
* Disable non-essential analytics.
* Preserve the checkout process if the recommendation service fails.

A fallback must not silently present incorrect or unsafe information as current truth.

# 🗁 Data Reliability

### 🖆 Backup Strategy

Backups protect data against accidental deletion, corruption, infrastructure failure, and other destructive events.

Common backup types include:

| Type | Description |
|---|---|
| Full backup | Copies the complete selected dataset |
| Incremental backup | Copies changes since the previous backup |
| Differential backup | Copies changes since the last full backup |
| Snapshot | Captures a point-in-time storage or database state |
| Transaction log backup | Preserves transaction-log changes for recovery |

A backup strategy should define:

* Backup frequency.
* Retention period.
* Storage location.
* Encryption.
* Access permissions.
* Recovery procedure.
* Restore-testing schedule.

A backup that has never been restored successfully should not be assumed reliable.

### 🖆 Replication

Replication maintains copies of data across multiple database instances or locations.

Common models include:

**Synchronous replication**

The primary operation waits for acknowledgment from one or more replicas according to the replication protocol.

It can provide stronger durability guarantees but may increase write latency and reduce availability during network problems.

**Asynchronous replication**

The primary acknowledges a write before replicas necessarily receive it.

It can reduce write latency but may result in replication lag and data loss during certain failover scenarios.

Replication is not a replacement for backups. A destructive deletion or corrupted update may also be replicated.

### 🖆 Data Consistency

Consistency describes the guarantees governing how data changes become visible to readers and other system components.

Important considerations include:

* Transaction isolation.
* Read-after-write behavior.
* Replication lag.
* Concurrent updates.
* Conflict resolution.
* Event ordering.
* Duplicate message delivery.

A reliable application should make its consistency requirements explicit instead of assuming all replicas immediately contain identical data.

### 🖆 Recovery Point Objective

Recovery Point Objective (RPO) defines the maximum acceptable amount of data loss measured in time.

Example:

An RPO of 15 minutes means the recovery strategy should limit data loss to no more than approximately 15 minutes of changes under the defined disaster scenario.

### 🖆 Recovery Time Objective

Recovery Time Objective (RTO) defines the maximum acceptable duration for restoring a service after disruption.

Example:

An RTO of two hours means the recovery strategy should restore the required service within two hours of the incident, according to the defined measurement boundaries.

| Objective | Main Concern |
|---|---|
| RPO | How much data can be lost? |
| RTO | How long can recovery take? |

### 🖆 Disaster Recovery

Disaster recovery is the process of restoring services and data after a major disruption.

A disaster recovery plan should include:

* Critical system inventory.
* Dependency and recovery order.
* Backup locations.
* Recovery credentials.
* Infrastructure provisioning procedures.
* Database restoration steps.
* DNS and traffic-routing procedures.
* Communication responsibilities.
* Recovery validation.
* Regular recovery exercises.

A recovery architecture must be tested under realistic conditions, including failures affecting the primary environment.

# 🗁 Observability and Monitoring

### 🖆 Logs

Logs record discrete events that occur inside an application.

Useful reliability logs include:

* Request failures.
* Dependency timeouts.
* Retry attempts.
* Circuit-breaker state changes.
* Database connection failures.
* Authentication problems.
* Recovery operations.

Structured logging makes events easier to search and correlate.

Example:

```typescript
console.error({
  level: "error",
  service: "order-service",
  event: "payment-provider-timeout",
  orderId: "order-784",
  durationMs: 3000,
  timestamp: new Date().toISOString(),
});
```

Avoid logging passwords, access tokens, payment credentials, or other sensitive data.

### 🖆 Metrics

Metrics provide numerical measurements of system behavior.

Important reliability metrics include:

* Request rate.
* Error rate.
* Request latency.
* CPU utilization.
* Memory usage.
* Database connection utilization.
* Queue depth.
* Retry count.
* Circuit-breaker state.
* Recovery duration.

The RED method focuses on:

* Rate: Requests per second.
* Errors: Failed requests.
* Duration: Request latency.

The USE method focuses on:

* Utilization: How busy a resource is.
* Saturation: How much work is waiting.
* Errors: Resource-related failures.

### 🖆 Distributed Tracing

Distributed tracing follows a request as it travels through multiple services.

A trace contains spans representing individual operations.

```mermaid
flowchart TD
    Client[Client Request] --> API[API Gateway]
    API --> Order[Order Service]
    Order --> Inventory[Inventory Service]
    Order --> Payment[Payment Service]
    Payment --> Database[(Payment Database)]
```

Tracing helps identify:

* Which dependency caused a delay.
* Where an error originated.
* How long each service operation took.
* Whether retries occurred.
* Which downstream services were involved.

### 🖆 Alerting

Alerts notify engineers when reliability conditions require attention.

Useful alerts include:

* SLO error-budget burn rate.
* Sustained request failure rate.
* High latency.
* Database connection exhaustion.
* Queue backlog growth.
* Failed backup jobs.
* Replication lag.
* Unhealthy application instances.

Alerts should be actionable and tied to user impact whenever possible.

Avoid alerting on every minor event. Excessive notifications create alert fatigue and reduce incident response effectiveness.

# 🗁 Incident Management

### 🖆 Incident Response Workflow

An incident is an event that negatively affects service reliability, security, data integrity, or expected functionality.

A structured incident-management workflow:

```mermaid
flowchart TD
    A[Incident Detection] --> B[Incident Assessment]
    B --> C[Declare and Assign Ownership]
    C --> D[Contain Impact]
    D --> E[Investigate Root Causes]
    E --> F[Restore Service]
    F --> G[Validate Recovery]
    G --> H[Post-Incident Review]
    H --> I[Track Corrective Actions]
```

Important activities include:

* Detection and classification.
* Impact assessment.
* Incident ownership.
* Stakeholder communication.
* Mitigation.
* Root-cause investigation.
* Service restoration.
* Recovery validation.
* Follow-up actions.

During an incident, restoring service safely is often more important than immediately identifying the complete root cause.

### 🖆 Postmortem

A postmortem documents an incident and identifies improvements that can prevent recurrence or reduce future impact.

A useful postmortem includes:

* Incident summary.
* Start and end times.
* Customer impact.
* Detection method.
* Timeline of events.
* Technical contributing factors.
* Root causes.
* What worked well.
* What did not work well.
* Corrective and preventive actions.
* Assigned owners and deadlines.

A blameless postmortem focuses on system conditions, decisions, processes, and safeguards rather than personal blame.

### 🖆 Chaos Engineering

Chaos engineering introduces controlled failures to evaluate system behavior under realistic adverse conditions.

Examples:

* Terminating an application instance.
* Introducing network latency.
* Simulating a dependency outage.
* Restricting CPU or memory.
* Interrupting database connectivity.
* Delaying message processing.

A chaos experiment should define:

* Hypothesis.
* Expected system behavior.
* Scope and blast radius.
* Safety limits.
* Monitoring requirements.
* Abort conditions.
* Recovery procedure.
* Results and follow-up actions.

Chaos engineering is not random production disruption. Experiments should be controlled and designed to validate specific reliability assumptions.

# 🗁 Practical Reliability Architecture

### 🖆 Example: Reliable Order Processing

Consider an e-commerce system that processes customer orders.

Its reliability requirements may include:

* Orders must not be duplicated.
* Payment requests must be idempotent.
* Temporary provider failures must not corrupt order state.
* Critical operations must be observable.
* Failed background jobs must be recoverable.
* Database backups must be restorable.

A simplified architecture:

```mermaid
flowchart TD
    Client[Customer] --> Gateway[API Gateway]
    Gateway --> RateLimit[Rate Limiter]
    RateLimit --> Order[Order Service]
    Order --> DB[(Order Database)]
    Order --> Queue[Message Queue]
    Queue --> Worker[Payment Worker]
    Worker --> CB[Circuit Breaker]
    CB --> Payment[Payment Provider]
    Worker --> Result[Payment Result Handler]
    Result --> DB
    DB --> Replica[(Read Replica)]
    DB --> Backup[Backup Storage]
    Order --> Logs[Observability Platform]
    Worker --> Logs
    Gateway --> Logs
```

### 🖆 Order Processing Failure Recovery

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order Service
    participant D as Database
    participant Q as Message Queue
    participant W as Payment Worker
    participant P as Payment Provider

    C->>O: Submit order with idempotency key
    O->>D: Create pending order
    D-->>O: Order saved
    O->>Q: Publish payment job
    O-->>C: Return accepted response

    Q->>W: Deliver payment job
    W->>P: Request payment

    alt Payment succeeds
        P-->>W: Payment confirmed
        W->>D: Mark order paid
    else Temporary failure
        P-->>W: Timeout or transient error
        W->>Q: Schedule bounded retry
    else Permanent failure
        P-->>W: Payment rejected
        W->>D: Mark payment failed
    end
```

A production implementation also needs durable message delivery, duplicate-message handling, reconciliation of uncertain payment outcomes, and transaction-safe state transitions.

### 🖆 Handling Unknown Payment Outcomes

A network timeout does not necessarily mean that a payment failed.

The payment provider may have processed the request but failed to return its response.

A safe recovery strategy is:

1. Generate and persist an idempotency key.
2. Submit the payment request.
3. If the response is lost, retain an uncertain payment state.
4. Query the provider using the same operation identifier or idempotency key.
5. Reconcile the result.
6. Update the order only after the outcome is confirmed.

Never assume that retrying a timed-out payment request is safe unless the provider supports the required idempotency semantics.

# 🗁 Reliability Testing

### 🖆 Unit Testing

Unit tests verify individual reliability-related components.

Examples:

* Retry delay calculation.
* Failure classification.
* Circuit-breaker state transitions.
* Idempotency-key validation.
* Timeout behavior.

### 🖆 Integration Testing

Integration tests verify how components behave together.

Examples:

* Database connection recovery.
* Queue redelivery.
* Dependency timeout handling.
* Transaction rollback.
* Duplicate message processing.

### 🖆 Failure Injection Testing

Failure injection tests verify how a system responds when dependencies or infrastructure fail.

Examples:

* Stop a database connection.
* Return HTTP 503 from a dependency.
* Introduce artificial latency.
* Reject a message-processing operation.
* Terminate a worker.

### 🖆 Recovery Testing

Recovery tests verify that a system can return to a healthy state.

Test scenarios should include:

* Restarting failed application instances.
* Restoring database backups.
* Rebuilding infrastructure.
* Replaying queued messages.
* Re-establishing replica synchronization.
* Validating recovered application data.

# 🗁 Practical Implementation Checklist

### 🖆 Application Reliability

* [ ] Define critical user-facing operations.
* [ ] Set appropriate request timeouts.
* [ ] Implement bounded retries for transient failures.
* [ ] Use exponential backoff and jitter.
* [ ] Apply circuit breakers where appropriate.
* [ ] Protect operations with idempotency.
* [ ] Isolate critical resources.
* [ ] Introduce rate limiting and load shedding.
* [ ] Implement graceful degradation.
* [ ] Validate health-check behavior.

### 🖆 Infrastructure Reliability

* [ ] Identify single points of failure.
* [ ] Define fault domains.
* [ ] Deploy appropriate redundancy.
* [ ] Configure and test failover.
* [ ] Monitor resource utilization and saturation.
* [ ] Define disaster recovery procedures.
* [ ] Test infrastructure recovery.

### 🖆 Data Reliability

* [ ] Establish backup frequency.
* [ ] Configure backup retention.
* [ ] Encrypt backup data.
* [ ] Store backups independently of the primary environment.
* [ ] Test restoration regularly.
* [ ] Monitor replication lag.
* [ ] Define RPO and RTO.
* [ ] Test data consistency and recovery procedures.

### 🖆 Operational Reliability

* [ ] Define SLIs and SLOs.
* [ ] Configure actionable alerts.
* [ ] Monitor error rates and latency.
* [ ] Collect structured logs.
* [ ] Implement distributed tracing.
* [ ] Maintain incident-response procedures.
* [ ] Conduct blameless postmortems.
* [ ] Track corrective actions.
* [ ] Perform controlled failure experiments.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a Reliable API

Design an API that depends on an external payment service.

Your design should include:

* Request timeout configuration.
* Retry classification.
* Exponential backoff with jitter.
* Circuit-breaker behavior.
* Idempotency keys.
* Payment outcome reconciliation.
* Structured logging.
* Failure alerts.

### 🖆 Exercise: Calculate Availability

A service operates for 720 hours in a month and experiences three outages lasting:

* 10 minutes.
* 20 minutes.
* 30 minutes.

Calculate:

1. Total downtime.
2. Total uptime.
3. Monthly availability percentage.
4. Whether the service meets a 99.9% availability objective.

### 🖆 Exercise: Define Disaster Recovery Objectives

For an order-processing platform, define:

* Maximum acceptable data loss.
* Maximum acceptable recovery duration.
* Backup frequency.
* Backup retention.
* Recovery infrastructure.
* Database restoration procedure.
* Recovery validation process.

Explain how the proposed architecture satisfies the RPO and RTO.

### 🖆 Exercise: Simulate Dependency Failure

Create a test environment where the payment service:

1. Returns successful responses.
2. Returns temporary HTTP 503 responses.
3. Delays responses beyond the configured timeout.
4. Stops responding completely.
5. Recovers after a period of failure.

Observe how the retry policy and circuit breaker behave.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is software reliability?
2. How does reliability differ from availability?
3. What is the difference between durability and recoverability?
4. What does MTTF measure?
5. How is MTBF related to MTTF and MTTR in a simplified model?
6. What is a single point of failure?
7. Why is redundancy across independent fault domains important?
8. What is the difference between liveness and readiness checks?
9. Why should retries use exponential backoff and jitter?
10. How can uncontrolled retries make an outage worse?
11. What are the three states of a circuit breaker?
12. Why is idempotency important in payment processing?
13. What is the difference between synchronous and asynchronous replication?
14. How do RPO and RTO differ?
15. Why must backups be restore-tested?
16. What is the purpose of a blameless postmortem?
17. How does chaos engineering improve reliability?

### 🖆 Answer Guide

1. The ability of software to perform its required functions correctly over a specified period under specified conditions.
2. Reliability concerns failure-free operation over time; availability concerns the proportion of time a service is usable.
3. Durability preserves data; recoverability restores service and data after disruption.
4. Average operating time before failure.
5. In a simplified repairable-system model, MTBF = MTTF + MTTR.
6. A component whose failure can interrupt a critical system capability.
7. Independent fault domains reduce the chance that one failure affects every redundant component.
8. Liveness checks whether a process is alive; readiness checks whether it should receive traffic.
9. They reduce synchronized retries and distribute retry load over time.
10. Retries increase traffic to an already failing or overloaded dependency.
11. Closed, open, and half-open.
12. It prevents repeated requests from creating duplicate business effects.
13. Synchronous replication waits for defined replica acknowledgments; asynchronous replication does not necessarily wait.
14. RPO defines acceptable data loss; RTO defines acceptable recovery duration.
15. Restore testing verifies that backups are usable and recovery procedures work.
16. It identifies contributing system conditions and improvements without assigning personal blame.
17. It validates failure-handling and recovery assumptions through controlled experiments.

# 🗁 Key Takeaways

* Reliability is a core property of production software and must be designed into the architecture.
* Availability, durability, resilience, fault tolerance, and recoverability describe different system properties.
* Reliability metrics provide quantitative ways to evaluate failure frequency and recovery performance.
* SLIs measure behavior, SLOs define engineering targets, and SLAs establish formal service commitments.
* Redundancy and failover reduce the impact of component failures when designed across appropriate fault domains.
* Timeouts, bounded retries, circuit breakers, bulkheads, and graceful degradation help contain failures.
* Idempotency is essential when retrying operations with business consequences.
* Replication and backups solve different data-protection problems.
* RPO and RTO establish measurable disaster-recovery requirements.
* Observability, incident management, recovery testing, and chaos engineering continuously improve system reliability.
