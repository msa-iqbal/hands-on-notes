# Circuit Breaker

The Circuit Breaker pattern is a reliability design pattern that prevents an application from repeatedly calling a service or dependency that is experiencing failures.

It temporarily blocks requests to an unhealthy dependency and allows the system to recover without continuously increasing its workload.

The pattern is inspired by electrical circuit breakers. An electrical circuit breaker interrupts the flow of electricity when it detects a dangerous condition. Similarly, a software circuit breaker interrupts requests when repeated failures indicate that a dependency may be unavailable.

Circuit breakers are commonly used in:

* Microservices.
* Distributed systems.
* HTTP API communication.
* Database integrations.
* External service integrations.
* Message-processing systems.
* Cloud applications.

# 🗁 What Is the Circuit Breaker Pattern?

A circuit breaker monitors the results of operations performed against a dependency.

When failures exceed a configured threshold, the circuit breaker opens and prevents additional requests from reaching that dependency.

After a configured waiting period, it allows a limited number of test requests to determine whether the dependency has recovered.

A circuit breaker typically has three states:

* Closed.
* Open.
* Half-open.

Each state controls how requests are handled.

# 🗁 Why Circuit Breakers Matter

Consider an application that depends on an external payment service.

If the payment service becomes unavailable, every request sent to it may fail or time out.

Without a circuit breaker:

* The application continues sending requests.
* Requests consume connections and worker resources.
* Response times increase.
* Retries generate additional traffic.
* Other application operations may become affected.

A circuit breaker prevents repeated requests from overwhelming an already unhealthy dependency.

Important benefits include:

* Preventing repeated calls to failing services.
* Reducing unnecessary network traffic.
* Limiting resource consumption.
* Improving fault isolation.
* Supporting graceful degradation.
* Allowing dependencies time to recover.
* Reducing cascading failures.

# 🗁 Circuit Breaker Architecture

A circuit breaker sits between an application and an external dependency.

```mermaid id="h2v6kp"
flowchart LR
    A["Application"] --> B["Circuit Breaker"]
    B --> C{"Circuit State"}
    C -->|Closed| D["External Service"]
    C -->|Open| E["Fallback or Error"]
    C -->|Half-Open| F["Limited Test Requests"]
    F --> D
    D --> G["Operation Result"]
    G --> B
    B --> A
```

The application sends requests through the circuit breaker instead of calling the dependency directly.

The circuit breaker evaluates the operation results and controls future requests.

# 🗁 Circuit Breaker States

The circuit breaker uses three primary states.

# 🗁 Closed State

In the closed state, requests are allowed to reach the dependency.

The circuit breaker monitors operation outcomes, including:

* Successful responses.
* Failed responses.
* Connection errors.
* Timeouts.
* Slow operations, when configured.

If the failure rate or another configured condition exceeds the threshold, the circuit breaker transitions to the open state.

```mermaid id="w7n4fa"
flowchart TD
    A["Closed State"] --> B["Allow Requests"]
    B --> C["Monitor Results"]
    C --> D{"Failure Threshold Reached?"}
    D -->|No| B
    D -->|Yes| E["Transition to Open"]
```

# 🗁 Open State

In the open state, requests are rejected immediately without calling the dependency.

This prevents additional workload from reaching an unhealthy service.

The application may:

* Return a controlled error.
* Use a fallback response.
* Serve cached data.
* Queue work for later processing, if appropriate.
* Display a temporary service-unavailable message.

After a configured waiting period, the circuit breaker may transition to the half-open state.

```mermaid id="w0q8ja"
flowchart TD
    A["Open State"] --> B["Reject Requests"]
    B --> C["Return Fallback or Error"]
    C --> D["Wait for Recovery Interval"]
    D --> E["Transition to Half-Open"]
```

# 🗁 Half-Open State

The half-open state allows a limited number of test requests to reach the dependency.

Its purpose is to determine whether the dependency has recovered.

Possible outcomes:

* Successful test requests indicate recovery.
* Failed test requests indicate that the dependency remains unhealthy.

If the dependency recovers, the circuit breaker returns to the closed state.

If failures continue, it returns to the open state.

```mermaid id="m8x6wb"
flowchart TD
    A["Half-Open State"] --> B["Allow Limited Requests"]
    B --> C{"Test Results"}
    C -->|Successful| D["Transition to Closed"]
    C -->|Failed| E["Transition to Open"]
```

# 🗁 Circuit Breaker State Transitions

The complete state transition model is:

```mermaid id="z7r2pu"
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure Threshold Reached
    Open --> HalfOpen: Recovery Interval Expires
    HalfOpen --> Closed: Test Requests Succeed
    HalfOpen --> Open: Test Requests Fail
```

The transition rules are configurable.

Some implementations also support additional states, manual controls, or more advanced recovery strategies.

# 🗁 Circuit Breaker Workflow

A typical circuit breaker workflow operates as follows:

1. The application sends a request through the circuit breaker.
2. The circuit breaker checks its current state.
3. If closed, the request is forwarded.
4. The dependency returns a result or fails.
5. The circuit breaker records the outcome.
6. If failures exceed the configured threshold, it opens.
7. Requests are rejected while open.
8. After a recovery interval, it becomes half-open.
9. Limited test requests are allowed.
10. The circuit closes after successful recovery or opens again after further failures.

```mermaid id="v6q1mh"
flowchart TD
    A["Application Request"] --> B["Check Circuit State"]
    B --> C{"State"}
    C -->|Closed| D["Call Dependency"]
    C -->|Open| E["Reject Request"]
    C -->|Half-Open| F["Allow Limited Test Request"]
    D --> G["Evaluate Result"]
    F --> G
    G --> H{"Failure Threshold or Recovery Result"}
    H -->|Healthy| I["Keep or Return to Closed"]
    H -->|Unhealthy| J["Open Circuit"]
    E --> K["Fallback or Error"]
```

# 🗁 Circuit Breaker Configuration

A circuit breaker needs a set of parameters that determine how it behaves.

Common configuration options include:

| Configuration | Purpose |
|---|---|
| Failure Threshold | Number or rate of failures required to open the circuit |
| Failure Window | Period over which failures are evaluated |
| Minimum Request Volume | Minimum number of requests before evaluating failure rate |
| Open Duration | Time the circuit remains open |
| Half-Open Limit | Number of test requests allowed |
| Success Threshold | Successful tests required to close the circuit |
| Slow Call Threshold | Duration after which an operation is considered slow |
| Slow Call Rate | Percentage of slow operations that can trigger opening |

Exact settings depend on the library and application requirements.

# 🗁 Failure Threshold

The failure threshold determines when the circuit breaker opens.

A simple implementation may open after five consecutive failures.

Another implementation may use a failure-rate threshold.

For example:

* Total requests: 100.
* Failed requests: 60.
* Failure rate: 60%.
* Configured threshold: 50%.

The circuit breaker may open if the evaluation window and minimum request requirements are satisfied.

A failure-rate approach can be more representative than a fixed number of failures when request volumes vary.

# 🗁 Sliding Window

A sliding window tracks operation outcomes over a recent period or a defined number of requests.

Two common approaches are:

**Count-Based Window**

Evaluates a fixed number of recent requests.

Example: The most recent 100 requests.

**Time-Based Window**

Evaluates requests received during a configured time interval.

Example: The last 30 seconds.

Sliding windows help determine whether failures represent a sustained problem rather than isolated incidents.

# 🗁 Slow Call Detection

A dependency can become unhealthy without returning explicit errors.

For example, a payment service may continue responding successfully but take 20 seconds to process each request.

Slow-call detection allows a circuit breaker to consider response duration as part of its health evaluation.

Common indicators include:

* Average response time.
* Slow request percentage.
* Request timeout count.
* Latency distribution.
* Percentage of operations exceeding a threshold.

Slow-call detection can help protect applications from dependencies that are technically available but operationally unhealthy.

# 🗁 Fallback Mechanisms

A fallback is an alternative behavior used when the normal dependency operation cannot be completed.

Examples include:

* Returning cached information.
* Providing a simplified response.
* Displaying a temporary error message.
* Using an alternative service.
* Queueing an operation for later processing.
* Returning a predefined default value when safe.

Example:

```javascript
async function getProduct(productId) {
  try {
    return await productService.getProduct(productId);
  } catch (error) {
    return cachedProductService.getProduct(productId);
  }
}
```

This example illustrates a fallback approach. In a production system, the fallback should distinguish circuit-open errors from other errors and handle missing or stale cached data appropriately.

Fallbacks must preserve business correctness.

For example, returning cached product information may be acceptable, but returning a fabricated payment-success response is not.

# 🗁 Circuit Breaker in Microservices

Microservices communicate through network requests and depend on independently operating services.

A failure in one service can affect its callers.

Consider an e-commerce application:

```mermaid id="g3k2xd"
flowchart TD
    A["API Gateway"] --> B["Order Service"]
    B --> C["Payment Service"]
    B --> D["Inventory Service"]
    B --> E["Notification Service"]
    C --> F["Circuit Breaker"]
    F --> G["Payment Provider"]
```

If the payment provider becomes unavailable, the circuit breaker can prevent repeated payment requests from reaching it.

The order service may continue handling other operations, depending on the application's business rules.

# 🗁 Circuit Breaker in Node.js

A simplified circuit breaker can be implemented using JavaScript.

```javascript
class CircuitBreaker {
  constructor(options = {}) {
    this.failureThreshold = options.failureThreshold ?? 3;
    this.resetTimeout = options.resetTimeout ?? 5000;

    this.state = "CLOSED";
    this.failureCount = 0;
    this.nextAttempt = 0;
  }

  async execute(operation) {
    if (this.state === "OPEN") {
      if (Date.now() < this.nextAttempt) {
        throw new Error("Circuit is open");
      }

      this.state = "HALF_OPEN";
    }

    try {
      const result = await operation();

      this.state = "CLOSED";
      this.failureCount = 0;

      return result;
    } catch (error) {
      this.failureCount++;

      if (
        this.failureCount >= this.failureThreshold ||
        this.state === "HALF_OPEN"
      ) {
        this.state = "OPEN";
        this.nextAttempt = Date.now() + this.resetTimeout;
      }

      throw error;
    }
  }
}
```

Usage:

```javascript
const paymentBreaker = new CircuitBreaker({
  failureThreshold: 3,
  resetTimeout: 10000,
});

async function processPayment(payment) {
  return paymentBreaker.execute(() =>
    paymentService.charge(payment)
  );
}
```

This is an educational implementation rather than a complete production circuit breaker.

A production implementation should consider:

* Concurrent half-open requests.
* Rolling failure windows.
* Slow-call detection.
* Error classification.
* Request cancellation.
* Metrics and event reporting.
* Thread-safe or concurrency-safe state transitions.
* Distributed deployment behavior.

# 🗁 Circuit Breaker vs Retry

Retries and circuit breakers are complementary resilience techniques.

| Aspect | Retry | Circuit Breaker |
|---|---|---|
| Purpose | Repeat a failed operation | Stop requests to an unhealthy dependency |
| Behavior | Makes another attempt | Blocks or limits calls |
| Primary use | Transient failures | Sustained dependency failures |
| Main risk | Retry storms | Requests rejected while open |
| Recovery mechanism | Another attempt | Half-open testing |

Retries can help with short-lived failures.

Circuit breakers help when failures continue and repeated requests are unlikely to succeed.

Combining both requires careful configuration to prevent unnecessary request amplification.

# 🗁 Circuit Breaker vs Load Balancer

A load balancer distributes requests across multiple service instances.

A circuit breaker protects a caller from repeatedly invoking an unhealthy dependency.

| Aspect | Load Balancer | Circuit Breaker |
|---|---|---|
| Primary purpose | Distribute traffic | Prevent repeated failing calls |
| Scope | Multiple service instances | A dependency or operation |
| Health awareness | Uses backend health information | Tracks operation outcomes |
| Failure response | Removes or avoids unhealthy targets | Opens the circuit |
| Example | Select a healthy API server | Stop calling a failing payment provider |

They can be used together in the same architecture.

# 🗁 Circuit Breaker Scope

Circuit breakers can be implemented at different scopes.

**Per Request Path**

A separate circuit breaker protects a particular operation.

**Per Dependency**

A circuit breaker protects communication with a specific external service.

**Per Service Instance**

Each application instance maintains its own circuit state.

**Shared or Distributed State**

Multiple instances coordinate circuit state through a shared mechanism.

Most application-level circuit breakers are local to a process or instance.

A distributed circuit breaker requires additional coordination and introduces its own complexity.

# 🗁 Circuit Breaker and Graceful Degradation

Graceful degradation allows an application to continue providing useful functionality when some dependencies become unavailable.

For example, an online store may:

* Continue displaying cached product information.
* Allow users to browse products.
* Temporarily disable payment processing.
* Preserve shopping carts.
* Inform users that checkout is temporarily unavailable.

A circuit breaker can help trigger these alternative behaviors when a dependency is unhealthy.

The application should clearly distinguish unavailable functionality from successfully completed operations.

# 🗁 Circuit Breaker and Cascading Failures

A cascading failure occurs when the failure of one component causes additional components to fail.

For example:

1. A payment service becomes unavailable.
2. The order service continues waiting for payment responses.
3. Application workers become occupied.
4. Requests begin timing out.
5. The API gateway experiences increased failures.
6. Other application operations become unavailable.

A circuit breaker can interrupt repeated calls to the failing payment service and help isolate the failure.

```mermaid id="w2j5km"
flowchart TD
    A["Payment Service Failure"] --> B["Order Service Requests Fail"]
    B --> C["Circuit Breaker Opens"]
    C --> D["Requests Rejected Locally"]
    D --> E["Fallback or Controlled Error"]
    E --> F["Other Operations Continue"]
```

Circuit breakers are most effective when combined with appropriate resource limits, deadlines, and recovery procedures.

# 🗁 Common Circuit Breaker Anti-Patterns

| Anti-Pattern | Consequence |
|---|---|
| Opening after one isolated failure | Unnecessary service interruption |
| Very high failure threshold | Dependency continues receiving excessive traffic |
| No recovery interval | Circuit may remain open indefinitely |
| Too many half-open requests | Recovering dependency becomes overloaded |
| No error classification | Business errors may trigger the circuit |
| Unsafe fallback responses | Incorrect business results |
| No circuit-state monitoring | Operational problems remain hidden |
| Shared circuit for unrelated dependencies | One failure affects unrelated operations |
| Unbounded requests before opening | Resource exhaustion |
| Treating the circuit breaker as a replacement for timeouts | Requests may still wait indefinitely |

# 🗁 Circuit Breaker Best Practices

* Apply circuit breakers to important remote dependencies.
* Use appropriate failure and slow-call thresholds.
* Configure a suitable evaluation window.
* Define a recovery interval.
* Limit half-open test requests.
* Classify errors carefully.
* Implement business-safe fallbacks.
* Combine circuit breakers with timeouts and retry policies.
* Monitor state transitions.
* Test dependency failures and recovery.
* Avoid unnecessary distributed circuit-state coordination.
* Document how applications behave when circuits open.

# 🗁 Circuit Breaker Metrics

Useful metrics include:

| Metric | Description |
|---|---|
| Circuit State | Current closed, open, or half-open state |
| Failure Rate | Percentage of failed operations |
| Slow Call Rate | Percentage of operations exceeding the latency threshold |
| Rejected Calls | Number of calls blocked while the circuit is open |
| State Transitions | Number of changes between circuit states |
| Recovery Attempts | Number of half-open evaluation attempts |
| Fallback Count | Number of fallback executions |
| Dependency Latency | Response time of the protected dependency |

These metrics help identify failing dependencies and evaluate whether circuit-breaker settings are appropriate.

# 🗁 Circuit Breaker Implementation Checklist

**Design**

* [ ] Critical dependencies are identified.
* [ ] Circuit-breaker scope is defined.
* [ ] Closed, open, and half-open behavior is documented.
* [ ] Failure classification is established.

**Configuration**

* [ ] Failure thresholds are configured.
* [ ] Evaluation windows are defined.
* [ ] Recovery intervals are configured.
* [ ] Half-open request limits are defined.
* [ ] Slow-call conditions are considered.

**Application Behavior**

* [ ] Fallback behavior is implemented where appropriate.
* [ ] Business operations remain correct.
* [ ] Timeouts are configured.
* [ ] Retry behavior is coordinated.
* [ ] Unhealthy dependencies are isolated.

**Monitoring**

* [ ] Circuit-state metrics are collected.
* [ ] State transitions are logged.
* [ ] Rejected requests are monitored.
* [ ] Fallback activity is measured.
* [ ] Recovery behavior is tested.

# 🗁 Summary

The Circuit Breaker pattern prevents applications from repeatedly calling dependencies that are experiencing sustained failures.

It uses three primary states:

* Closed: Requests are allowed.
* Open: Requests are rejected.
* Half-open: Limited test requests are allowed to evaluate recovery.

Important concepts include:

* Failure thresholds.
* Sliding windows.
* Slow-call detection.
* Recovery intervals.
* Fallback mechanisms.
* Graceful degradation.
* Cascading failure prevention.
* Retry and timeout integration.

A well-designed circuit breaker protects application resources, isolates dependency failures, and gives unhealthy services time to recover without generating unnecessary traffic.
