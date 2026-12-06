# Circuit Breaker Pattern

The Circuit Breaker pattern is a resilience pattern used to prevent an application from repeatedly calling a service or resource that is experiencing failures.

It protects distributed systems from cascading failures by temporarily stopping requests to an unhealthy dependency.

Instead of continuously sending requests to an unavailable service, the circuit breaker detects failures and changes its state. While the circuit is open, requests are rejected immediately or handled through a fallback mechanism.

After a configured waiting period, the circuit breaker allows a limited attempt to determine whether the dependency has recovered.

The pattern is especially useful in microservices architectures where services communicate over networks and depend on independently operated systems.

# 🗁 Why Circuit Breaker Is Needed

In a distributed system, one service may depend on several other services.

For example:

```mermaid
flowchart TD
    A[API Gateway] --> B[Order Service]
    B --> C[Inventory Service]
    B --> D[Payment Service]
    B --> E[Shipping Service]

    C --> F[(Inventory Database)]
    D --> G[(Payment Provider)]
    E --> H[(Shipping Provider)]
```

Suppose the Payment Service becomes unavailable.

Without proper failure handling, the Order Service may continue sending requests and waiting for responses.

This can cause:

* Increasing response latency.
* Exhausted application threads.
* Connection pool exhaustion.
* Repeated network traffic.
* Growing request queues.
* Resource exhaustion.
* Cascading failures across dependent services.

A Circuit Breaker prevents repeated calls to a failing dependency and gives it time to recover.

# 🗁 What Is the Circuit Breaker Pattern?

A circuit breaker acts as an intermediary between a caller and a remote dependency.

It monitors call outcomes and controls whether new requests are allowed.

```mermaid
flowchart TD
    A[Application Request] --> B[Circuit Breaker]
    B --> C{Circuit State}

    C -->|Closed| D[Call Remote Service]
    C -->|Open| E[Reject or Fallback]
    C -->|Half-Open| F[Limited Test Request]

    D --> G{Call Successful?}
    G -->|Yes| H[Return Response]
    G -->|No| I[Record Failure]

    F --> J{Test Successful?}
    J -->|Yes| K[Close Circuit]
    J -->|No| L[Open Circuit]
```

The circuit breaker usually evaluates:

* Failed request count.
* Failure rate.
* Slow request rate.
* Request volume.
* Failure window.
* Open-state duration.
* Recovery test results.

# 🗁 Circuit Breaker States

A traditional circuit breaker has three primary states:

* Closed.
* Open.
* Half-Open.

Each state controls how requests are processed.

# 🗁 Closed State

In the Closed state, requests are allowed to reach the remote service.

The circuit breaker monitors the outcomes of these requests.

If the dependency works normally, the circuit remains closed.

If failures exceed the configured threshold, the circuit transitions to Open.

```mermaid
flowchart TD
    A[Incoming Request] --> B[Circuit Closed]
    B --> C[Call Dependency]
    C --> D{Call Result}

    D -->|Success| E[Return Response]
    D -->|Failure| F[Record Failure]

    F --> G{Failure Threshold Reached?}
    G -->|No| B
    G -->|Yes| H[Open Circuit]
```

Example configuration:

```javascript
{
  failureThreshold: 5,
  monitoringWindow: 10000
}
```

This represents a simplified policy that opens the circuit after five qualifying failures within a ten-second monitoring window.

Actual implementations may use failure rates and minimum request volumes rather than a simple count.

# 🗁 Open State

In the Open state, the circuit breaker stops sending normal requests to the dependency.

Requests may be:

* Rejected immediately.
* Returned with a controlled error.
* Handled using cached data.
* Served through a fallback response.
* Redirected to an alternative dependency.

The circuit remains open for a configured period.

This prevents unnecessary requests from reaching an unhealthy service.

```mermaid
flowchart TD
    A[Incoming Request] --> B[Circuit Open]
    B --> C[Reject Remote Call]
    C --> D[Fallback or Error Response]
    B --> E[Wait for Recovery Timeout]
    E --> F[Half-Open State]
```

# 🗁 Half-Open State

After the open-state waiting period expires, the circuit enters Half-Open.

A limited number of test requests are allowed through.

If the dependency responds successfully, the circuit returns to Closed.

If the test requests fail, the circuit returns to Open.

```mermaid
flowchart TD
    A[Half-Open State] --> B[Send Limited Test Request]
    B --> C{Request Successful?}

    C -->|Yes| D[Close Circuit]
    C -->|No| E[Open Circuit Again]
```

Half-Open prevents an unhealthy service from receiving a sudden flood of requests when its recovery period ends.

# 🗁 Complete State Transition

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Recovery timeout expires

    HalfOpen --> Closed: Test requests succeed
    HalfOpen --> Open: Test requests fail

    Closed --> [*]
```

# 🗁 Failure Threshold

The failure threshold determines when the circuit should open.

A simple implementation might use a failure count.

```javascript
const failureThreshold = 5;
```

However, counting failures alone can be misleading.

For example, five failures among five requests represent a very different situation from five failures among ten thousand requests.

Production implementations often evaluate a failure rate.

$$
\text{Failure Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
$$

For example:

* Total requests: 100
* Failed requests: 40
* Failure rate: 40%

If the configured threshold is 50%, the circuit would not open based on this failure-rate condition alone.

# 🗁 Sliding Window

A sliding window determines which recent requests contribute to circuit-breaker metrics.

Two common approaches are:

**Count-based window**

Tracks the most recent fixed number of requests.

Example: the last 100 calls.

**Time-based window**

Tracks requests within a recent time interval.

Example: calls made during the previous 10 seconds.

```mermaid
flowchart LR
    A[Oldest Request] --> B[Request 2]
    B --> C[Request 3]
    C --> D[Recent Request]
    D --> E[Current Window]
```

Sliding windows help the circuit breaker respond to recent service behavior rather than relying indefinitely on old failures.

# 🗁 Minimum Request Volume

A circuit breaker should avoid making decisions from an insufficient number of requests.

For example, one failed request out of one request produces a 100% failure rate.

That may not be enough evidence that the dependency is unhealthy.

A minimum request volume ensures that the circuit breaker evaluates enough observations before applying a failure-rate threshold.

Example:

```javascript
{
  minimumRequestVolume: 20,
  failureRateThreshold: 50
}
```

The circuit evaluates the failure rate only after at least 20 requests have been recorded within the configured window.

# 🗁 Slow Call Detection

A dependency may respond successfully but take an unusually long time.

Slow requests can exhaust application resources even when they do not fail.

Circuit breakers may therefore monitor slow-call rates.

For example:

```javascript
{
  slowCallDurationThreshold: 3000,
  slowCallRateThreshold: 50
}
```

This simplified configuration represents a slow-call threshold of three seconds and a rate threshold of 50%.

Slow-call detection helps protect systems from dependencies that are technically available but operationally unhealthy.

# 🗁 Circuit Breaker vs Retry

Retry and Circuit Breaker solve different problems.

| Characteristic | Retry | Circuit Breaker |
|---|---|---|
| Main purpose | Repeat a failed operation | Stop calls to an unhealthy dependency |
| Behavior | Attempts the operation again | Temporarily blocks requests |
| Best suited for | Transient failures | Repeated or sustained failures |
| Network traffic | Can increase traffic | Reduces traffic during failures |
| Recovery | Attempts another call | Allows controlled test requests |
| Failure handling | Retry policy | State transition policy |

Retry can help recover from temporary failures, while Circuit Breaker prevents excessive calls during sustained failures.

They are often used together.

# 🗁 Combining Retry and Circuit Breaker

A typical request may use a bounded retry policy within a circuit breaker.

However, the order and scope of these components matter.

If the circuit breaker is outside the retry mechanism, it may observe the final result of the complete retry operation.

If the circuit breaker is inside the retry mechanism, each attempt may be evaluated independently.

```mermaid
flowchart TD
    A[Application Request] --> B[Circuit Breaker]
    B --> C[Retry Policy]
    C --> D[Remote Service]

    D -->|Success| E[Return Response]
    D -->|Transient Failure| F{Retry Available?}

    F -->|Yes| C
    F -->|No| G[Return Failure]

    G --> H[Circuit Breaker Records Failure]
```

This arrangement allows the circuit breaker to evaluate the final outcome of the retry operation.

Use bounded retries, backoff, and jitter to avoid generating additional load during an outage.

# 🗁 Circuit Breaker vs Timeout

A timeout limits how long an application waits for a remote operation.

A circuit breaker determines whether a remote operation should be attempted at all.

| Characteristic | Timeout | Circuit Breaker |
|---|---|---|
| Main purpose | Limit waiting duration | Prevent repeated calls to unhealthy dependencies |
| Scope | Individual operation | Sequence of operations |
| Behavior | Stops waiting after a deadline | Rejects calls based on health state |
| Detects | Excessive response time | Repeated failures or slow calls |
| Relationship | Complements circuit breaker | Complements timeout |

A circuit breaker should generally be combined with reasonable timeouts.

# 🗁 Circuit Breaker vs Bulkhead

Bulkhead isolates resources so that failures in one dependency do not consume resources needed by unrelated operations.

For example, an application may maintain separate connection pools or concurrency limits for different downstream services.

| Characteristic | Circuit Breaker | Bulkhead |
|---|---|---|
| Main purpose | Stop calls to failing dependencies | Isolate resource consumption |
| Protection | Prevents repeated unsuccessful calls | Prevents resource exhaustion |
| Mechanism | Open, Closed, Half-Open states | Resource pools and concurrency limits |
| Primary concern | Dependency health | Resource isolation |

Both patterns are useful in resilient distributed systems.

# 🗁 Fallback Mechanisms

A fallback is an alternative response used when a dependency cannot provide the normal result.

Examples include:

* Returning cached data.
* Displaying a service temporarily unavailable message.
* Using an alternative provider.
* Returning a default non-critical value.
* Queuing an operation for later processing.

Example:

```javascript
async function getProductPrice(productId) {
  try {
    return await pricingService.getPrice(productId);
  } catch (error) {
    return cache.get(`price:${productId}`);
  }
}
```

A fallback must preserve business correctness.

For example, returning a stale product description may be acceptable, but using an outdated account balance to authorize a financial transaction may not be.

# 🗁 Fallback vs Compensation

Fallback and compensation have different purposes.

| Characteristic | Fallback | Compensation |
|---|---|---|
| Purpose | Provide an alternative result | Reverse or mitigate a completed business operation |
| Typical timing | When a dependency cannot provide a response | After a workflow step has completed and later failure requires recovery |
| Example | Return cached product information | Refund a completed payment |
| Pattern | Resilience handling | Saga transaction management |

A fallback does not automatically undo previously completed transactions.

# 🗁 Circuit Breaker Failure Classification

Not every error should count as a dependency failure.

For example:

| Error | Usually counts as dependency failure? |
|---|---|
| Connection refused | Yes |
| Network timeout | Yes |
| HTTP 503 | Usually |
| HTTP 502 | Usually |
| HTTP 500 | Often |
| HTTP 400 | Usually no |
| HTTP 401 | Usually no |
| HTTP 403 | Usually no |
| Business validation failure | No |
| Duplicate request | No |

The exact classification depends on the dependency contract.

Incorrect classification can cause unnecessary circuit opening or prevent the circuit from detecting real failures.

# 🗁 Circuit Breaker in Microservices

Consider an Order Service that depends on a Payment Service.

```mermaid
flowchart TD
    A[Client] --> B[Order Service]
    B --> C[Circuit Breaker]
    C --> D[Payment Service]
    D --> E[(Payment Database)]

    C --> F[Fallback Handler]
```

When the Payment Service becomes unhealthy:

1. The circuit breaker records qualifying failures.
2. The failure threshold is reached.
3. The circuit opens.
4. New payment calls are rejected.
5. The Order Service applies an appropriate business response.
6. After the recovery timeout, limited test calls are allowed.
7. The circuit closes if the Payment Service recovers.

The Order Service should not assume that a rejected call means a payment was declined.

The business operation may need to remain pending until the payment outcome is known.

# 🗁 Circuit Breaker with Node.js

A simplified circuit breaker can be implemented using a state machine.

The following example demonstrates the core behavior.

```javascript
class CircuitBreaker {
  constructor(options = {}) {
    this.failureThreshold =
      options.failureThreshold ?? 5;

    this.resetTimeout =
      options.resetTimeout ?? 10000;

    this.state = "CLOSED";
    this.failureCount = 0;
    this.nextAttempt = 0;
  }

  async execute(operation, fallback) {
    if (this.state === "OPEN") {
      if (Date.now() < this.nextAttempt) {
        return fallback();
      }

      this.state = "HALF_OPEN";
    }

    try {
      const result = await operation();

      this.onSuccess();

      return result;
    } catch (error) {
      this.onFailure();

      return fallback(error);
    }
  }

  onSuccess() {
    this.failureCount = 0;
    this.state = "CLOSED";
  }

  onFailure() {
    this.failureCount++;

    if (
      this.state === "HALF_OPEN" ||
      this.failureCount >= this.failureThreshold
    ) {
      this.state = "OPEN";

      this.nextAttempt =
        Date.now() + this.resetTimeout;
    }
  }
}
```

Usage:

```javascript
const paymentBreaker = new CircuitBreaker({
  failureThreshold: 3,
  resetTimeout: 5000,
});

async function processPayment(order) {
  return paymentBreaker.execute(
    () => paymentService.charge(order),
    () => ({
      status: "PENDING",
      message: "Payment service temporarily unavailable",
    })
  );
}
```

This is an educational implementation, not a complete production circuit breaker.

It has important limitations:

* No sliding-window metrics.
* No minimum request volume.
* No slow-call detection.
* No request timeout.
* No concurrency control for Half-Open requests.
* No distributed state coordination.
* No failure classification.
* No metrics or monitoring.
* No protection against an operation with an ambiguous outcome.

A production implementation should use a well-tested resilience library or a carefully designed state machine.

# 🗁 Circuit Breaker in Express.js

A circuit breaker can be integrated into an Express route.

```javascript
import express from "express";

const app = express();

app.get("/orders/:id/payment", async (req, res) => {
  try {
    const result = await paymentBreaker.execute(
      () => paymentService.getPayment(req.params.id),
      () => ({
        status: "PENDING",
        message: "Payment information temporarily unavailable",
      })
    );

    res.json(result);
  } catch (error) {
    res.status(503).json({
      error: "Payment service unavailable",
    });
  }
});
```

The response contract should clearly distinguish actual payment status from a fallback status.

Do not return a successful payment result simply because a fallback response was generated.

# 🗁 Circuit Breaker Libraries

Several libraries provide circuit-breaker functionality.

| Library | Ecosystem | Purpose |
|---|---|---|
| Opossum | Node.js | Circuit breaker for asynchronous operations |
| Resilience4j | Java | Fault tolerance and resilience patterns |
| Polly | .NET | Resilience and transient-fault handling |
| Hystrix | Java | Historical circuit-breaker implementation |
| Cockatiel | Node.js / TypeScript | Resilience policies |

Hystrix is a legacy project and is in maintenance mode. For new Java applications, Resilience4j is generally a more appropriate choice.

# 🗁 Opossum with Node.js

Opossum provides circuit-breaker functionality for Node.js applications.

Installation:

```bash
npm install opossum
```

Example:

```javascript
import CircuitBreaker from "opossum";

async function callPaymentService(order) {
  return paymentService.charge(order);
}

const options = {
  timeout: 3000,
  errorThresholdPercentage: 50,
  resetTimeout: 10000,
  volumeThreshold: 10,
};

const paymentBreaker = new CircuitBreaker(
  callPaymentService,
  options
);

paymentBreaker.fallback(() => ({
  status: "PENDING",
  message: "Payment service temporarily unavailable",
}));

paymentBreaker.on("open", () => {
  console.log("Payment circuit opened");
});

paymentBreaker.on("halfOpen", () => {
  console.log("Payment circuit half-open");
});

paymentBreaker.on("close", () => {
  console.log("Payment circuit closed");
});
```

The example uses a fallback response for demonstration. Production payment workflows should persist pending operations and reconcile uncertain payment outcomes.

# 🗁 Circuit Breaker in Java with Resilience4j

Resilience4j provides a circuit-breaker implementation for Java applications.

A simplified example:

```java
CircuitBreakerConfig config =
    CircuitBreakerConfig.custom()
        .failureRateThreshold(50)
        .slidingWindowSize(10)
        .minimumNumberOfCalls(5)
        .waitDurationInOpenState(
            Duration.ofSeconds(10)
        )
        .permittedNumberOfCallsInHalfOpenState(3)
        .build();

CircuitBreaker circuitBreaker =
    CircuitBreaker.of("paymentService", config);
```

The circuit breaker can decorate an operation:

```java
Supplier<PaymentResponse> decoratedSupplier =
    CircuitBreaker.decorateSupplier(
        circuitBreaker,
        () -> paymentService.processPayment(order)
    );

PaymentResponse response = decoratedSupplier.get();
```

A production implementation should also configure exception recording, ignored exceptions, timeouts, metrics, and appropriate fallback behavior.

# 🗁 Circuit Breaker Configuration

Important configuration options include:

| Configuration | Purpose |
|---|---|
| Failure threshold | Determines when the circuit opens |
| Failure rate threshold | Percentage of failed requests required |
| Sliding window size | Number of observations evaluated |
| Minimum request volume | Minimum calls required before evaluation |
| Slow-call threshold | Duration considered too slow |
| Slow-call rate threshold | Percentage of slow requests required |
| Open-state duration | Time before recovery testing |
| Half-Open permitted calls | Number of test requests |
| Request timeout | Maximum allowed operation duration |
| Ignored exceptions | Errors that should not affect circuit state |
| Recorded exceptions | Errors counted as failures |

Configuration should reflect actual service behavior and business requirements.

# 🗁 Distributed Circuit Breakers

A circuit breaker usually maintains its state inside an application instance.

If a service runs multiple instances, each instance may have its own circuit-breaker state.

```mermaid
flowchart TD
    A[Load Balancer] --> B[Order Instance 1]
    A --> C[Order Instance 2]
    A --> D[Order Instance 3]

    B --> E[Circuit Breaker 1]
    C --> F[Circuit Breaker 2]
    D --> G[Circuit Breaker 3]

    E --> H[Payment Service]
    F --> H
    G --> H
```

This means one instance may consider the dependency unhealthy while another still considers it healthy.

Local circuit-breaker state is often sufficient and avoids adding coordination overhead.

A shared circuit-breaker state may be useful in specific architectures, but it introduces additional distributed coordination and failure considerations.

# 🗁 Circuit Breaker and Service Discovery

Service discovery provides information about available service instances.

Circuit breakers monitor the behavior of calls to dependencies.

They solve different problems.

| Characteristic | Service Discovery | Circuit Breaker |
|---|---|---|
| Purpose | Find service instances | Detect unhealthy dependencies |
| Main concern | Service location | Service responsiveness |
| Example | Resolve Payment Service endpoints | Stop repeated calls to failing endpoints |
| Failure handling | Remove or avoid unavailable instances | Open circuit and limit calls |

They can work together in a resilient microservices architecture.

# 🗁 Circuit Breaker and Load Balancing

Load balancing distributes requests across multiple service instances.

Circuit breakers protect callers from repeated unsuccessful calls.

For example, if one instance fails while others remain healthy, a load balancer may direct requests toward healthy instances.

A circuit breaker can prevent repeated calls when the entire dependency or a particular endpoint is unhealthy.

A circuit breaker does not replace health checks or load balancing.

# 🗁 Monitoring Circuit Breakers

Circuit breakers should expose operational metrics.

Important metrics include:

| Metric | Purpose |
|---|---|
| Current state | Shows Closed, Open, or Half-Open |
| Total calls | Measures dependency traffic |
| Failed calls | Tracks qualifying failures |
| Failure rate | Measures dependency reliability |
| Slow calls | Identifies latency problems |
| Rejected calls | Measures calls blocked by an open circuit |
| State transitions | Tracks circuit behavior |
| Fallback executions | Measures alternative response usage |
| Half-Open test results | Measures recovery success |

Useful monitoring and tracing tools include:

* Prometheus.
* Grafana.
* OpenTelemetry.
* Jaeger.
* Zipkin.
* Application Performance Monitoring platforms.

Alerts should identify prolonged Open states, repeated transitions, and abnormal failure rates.

# 🗁 Common Circuit Breaker Anti-Patterns

**Incorrect failure classification**

Business errors are counted as dependency failures.

**No request timeout**

A request hangs indefinitely and consumes application resources.

**Unlimited retries**

The retry mechanism creates additional load during an outage.

**Aggressive recovery probes**

Too many requests reach a service before it has recovered.

**Unsafe fallback**

The application returns incorrect business data to hide a dependency failure.

**No monitoring**

The circuit remains open without an operational alert.

**Unnecessary global circuit state**

The application introduces coordination complexity without a clear benefit.

**Ignoring ambiguous outcomes**

The application assumes a timed-out operation did not execute.

**Incorrect threshold configuration**

The circuit opens too easily or fails to detect a real outage.

# 🗁 Circuit Breaker Best Practices

* Configure timeouts for remote calls.
* Classify failures correctly.
* Use meaningful failure thresholds.
* Apply minimum request volume.
* Monitor slow calls.
* Use Half-Open recovery probes.
* Limit retries.
* Add exponential backoff and jitter.
* Design safe fallback responses.
* Keep fallback behavior consistent with business rules.
* Monitor state transitions.
* Record rejected calls.
* Test dependency failures.
* Test recovery behavior.
* Handle uncertain transaction outcomes.
* Combine Circuit Breaker with Bulkhead where appropriate.

# 🗁 Practical Implementation Checklist

* [ ] Critical remote dependencies are identified.
* [ ] Circuit breakers are configured for appropriate operations.
* [ ] Request timeouts are defined.
* [ ] Failure classification is implemented.
* [ ] Failure thresholds are configured.
* [ ] Minimum request volume is defined.
* [ ] Sliding-window settings are reviewed.
* [ ] Slow-call detection is configured where useful.
* [ ] Half-Open requests are limited.
* [ ] Retry policies are bounded.
* [ ] Fallback behavior is defined.
* [ ] Business correctness is preserved during fallback.
* [ ] Circuit state transitions are monitored.
* [ ] Rejected requests are measured.
* [ ] Failure and recovery scenarios are tested.

# 🗁 Summary

The Circuit Breaker pattern prevents applications from repeatedly calling unhealthy dependencies.

Its three primary states are:

* **Closed:** Requests are allowed and outcomes are monitored.
* **Open:** Requests are temporarily rejected or handled through fallback behavior.
* **Half-Open:** Limited requests test whether the dependency has recovered.

Circuit Breaker is commonly combined with:

* Timeout.
* Retry.
* Exponential backoff.
* Bulkhead.
* Fallback.
* Health checks.
* Distributed tracing.

It is an important resilience pattern for protecting microservices from cascading failures and maintaining controlled behavior when downstream services become unhealthy.
