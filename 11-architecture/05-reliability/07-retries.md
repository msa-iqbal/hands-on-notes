# Retries

Retries are a reliability technique in which an application repeats an operation after an unsuccessful attempt.

They help systems recover from temporary failures without requiring immediate manual intervention.

For example, if an application sends a request to an external API and receives a temporary network error, it may attempt the request again after a short delay.

Retries are commonly used in:

* HTTP API communication.
* Microservices.
* Database connections.
* Message processing.
* Distributed systems.
* Cloud services.
* Network communication.
* Background jobs.

A well-designed retry strategy improves resilience against transient failures. However, poorly configured retries can increase system load, amplify outages, and cause duplicate operations.

# 🗁 What Is a Retry?

A retry is another attempt to execute an operation after an earlier attempt fails or produces an unsuccessful result.

A basic retry workflow is:

1. Execute an operation.
2. Evaluate the result.
3. Determine whether the failure is retryable.
4. Wait for a configured delay.
5. Attempt the operation again.
6. Stop after success or reaching the retry limit.

```mermaid
flowchart TD
    A["Start Operation"] --> B["Execute Request"]
    B --> C{"Successful?"}
    C -->|Yes| D["Return Result"]
    C -->|No| E{"Retryable Failure?"}
    E -->|No| F["Return Error"]
    E -->|Yes| G{"Retry Limit Reached?"}
    G -->|Yes| F
    G -->|No| H["Wait Before Retry"]
    H --> B
```

The retry mechanism should have clear rules for deciding which failures justify another attempt.

# 🗁 Why Retries Matter

Distributed applications communicate across networks and depend on external components.

Temporary failures can occur because of:

* Network interruptions.
* Connection resets.
* Temporary service unavailability.
* Server overload.
* Database connection exhaustion.
* Cloud infrastructure disruptions.
* Rate limiting.
* Temporary resource contention.

Some failures disappear without any configuration change or manual intervention.

Retries allow an application to recover from these conditions automatically.

Important benefits include:

* Improved success rates for transient failures.
* Reduced need for manual intervention.
* Better tolerance of temporary network problems.
* More reliable background processing.
* Improved communication between distributed services.
* Greater resilience against temporary infrastructure issues.

# 🗁 Transient vs Permanent Failures

Not every failure should trigger a retry.

Understanding the difference between transient and permanent failures is essential.

**Transient Failure**

A temporary problem that may disappear after some time.

Examples:

* Connection timeout.
* Temporary network interruption.
* HTTP 503 Service Unavailable.
* Temporary database unavailability.
* Rate-limit response with a retry instruction.

**Permanent Failure**

A condition that is unlikely to succeed without changing the request or system state.

Examples:

* Invalid request format.
* Authentication failure.
* Authorization failure.
* Missing required resource.
* Invalid database constraint.
* Unsupported operation.

| Failure | Typical Retry Behavior |
|---|---|
| Connection timeout | Retry may be appropriate |
| Network connection reset | Retry may be appropriate |
| HTTP 429 | Respect retry guidance |
| HTTP 503 | Retry may be appropriate |
| HTTP 400 | Usually do not retry |
| HTTP 401 | Correct authentication first |
| HTTP 403 | Correct authorization first |
| Invalid input | Do not retry unchanged |
| Database constraint violation | Usually do not retry unchanged |

The actual policy depends on the operation, error semantics, and service contract.

# 🗁 Basic Retry Strategy

A basic retry strategy repeats an operation a fixed number of times.

Example:

```javascript
async function retryOperation(operation, maxRetries = 3) {
  let lastError;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === maxRetries) {
        break;
      }
    }
  }

  throw lastError;
}
```

Usage:

```javascript
async function fetchUser() {
  const response = await fetch(
    "https://api.example.com/users/1"
  );

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}

const user = await retryOperation(fetchUser, 3);
```

This example retries every thrown error. A production implementation should classify errors and retry only conditions that are appropriate for another attempt.

It should also impose an overall time budget and avoid retrying operations that are not safe to repeat.

# 🗁 Retry Count

Retry count defines how many additional attempts an application can make after the initial operation fails.

For example:

* Initial attempt: 1.
* Maximum retries: 3.
* Maximum total attempts: 4.

Retry count is important because unlimited retries can cause requests to continue indefinitely.

A retry policy should define:

* Maximum retries.
* Maximum total attempts.
* Retryable error conditions.
* Overall operation deadline.
* Delay between attempts.

The distinction between retries and total attempts should be documented to avoid configuration mistakes.

# 🗁 Fixed Delay Retry

Fixed delay retry waits for the same amount of time between attempts.

For example:

* Initial attempt.
* Wait 2 seconds.
* Retry.
* Wait 2 seconds.
* Retry again.

```mermaid
sequenceDiagram
    participant A as Application
    participant S as Service

    A->>S: Request 1
    S-->>A: Temporary Failure
    Note over A: Wait 2 seconds
    A->>S: Request 2
    S-->>A: Temporary Failure
    Note over A: Wait 2 seconds
    A->>S: Request 3
    S-->>A: Success
```

**Advantages**

* Simple implementation.
* Predictable timing.
* Easy to configure.

**Disadvantages**

* Multiple clients may retry simultaneously.
* Repeated requests can overload an already struggling service.
* A fixed delay may be too short for some failures and unnecessarily long for others.

Fixed delays are suitable for simple cases with predictable recovery behavior.

# 🗁 Exponential Backoff

Exponential backoff increases the delay between successive attempts.

A common formula is:

\[
D_n = \min(D_{max}, D_{base} \times 2^{n-1})
\]

Where:

* \(D_n\) is the delay before attempt \(n\).
* \(D_{base}\) is the initial delay.
* \(D_{max}\) is the maximum allowed delay.
* \(n\) represents the retry number.

For example, with an initial delay of one second:

| Retry | Delay |
|---|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | 16 seconds |

The delay eventually reaches the configured maximum.

Exponential backoff reduces the frequency of repeated requests during an extended failure.

```mermaid
flowchart TD
    A["Request Fails"] --> B["Calculate Backoff"]
    B --> C["Wait"]
    C --> D["Retry Request"]
    D --> E{"Successful?"}
    E -->|Yes| F["Complete Operation"]
    E -->|No| G{"Retry Limit Reached?"}
    G -->|No| B
    G -->|Yes| H["Return Failure"]
```

# 🗁 Exponential Backoff with Jitter

When many clients retry at similar times, they can create synchronized traffic spikes.

This is known as a retry synchronization problem.

Jitter introduces randomness into retry delays to spread requests over time.

A full-jitter strategy can use:

\[
D_n = random(0, \min(D_{max}, D_{base} \times 2^{n-1}))
\]

Example:

If the calculated maximum delay is eight seconds, the actual delay could be any value between zero and eight seconds.

**Benefits**

* Reduces synchronized retries.
* Spreads network traffic.
* Reduces pressure on recovering services.
* Improves behavior during large-scale failures.

Jitter is particularly useful in distributed systems where many independent clients may retry the same service.

# 🗁 Retry Policies

A retry policy defines the conditions and limits governing repeated attempts.

A policy generally includes:

| Setting | Purpose |
|---|---|
| Maximum retries | Limits additional attempts |
| Retryable errors | Defines which failures can be retried |
| Initial delay | Defines the first retry delay |
| Backoff strategy | Determines how delays change |
| Maximum delay | Limits waiting time |
| Jitter | Adds randomized delay |
| Overall deadline | Limits total operation duration |
| Retry budget | Limits aggregate retry traffic |

A retry policy should be designed according to the operation's business requirements and the behavior of the dependency.

# 🗁 HTTP Retries

HTTP clients commonly retry requests after temporary communication failures.

However, retry behavior depends on HTTP methods, application semantics, and server guarantees.

Common considerations:

* GET requests are generally safe to repeat.
* HEAD requests are generally safe to repeat.
* PUT and DELETE are defined as idempotent by HTTP semantics, but application implementations must honor those semantics.
* POST requests are not inherently idempotent.
* A request may reach the server even when the client never receives its response.

A timeout does not necessarily mean the server failed to process the request.

For example, a payment request may complete successfully on the server while the client receives a connection timeout.

Blindly retrying that request can result in duplicate payments.

# 🗁 HTTP Status Codes and Retries

Some HTTP responses indicate conditions where retrying may be appropriate.

| Status Code | Meaning | Typical Retry Consideration |
|---|---|---|
| 408 | Request Timeout | May retry if safe |
| 429 | Too Many Requests | Respect `Retry-After` when provided |
| 500 | Internal Server Error | Depends on failure and operation semantics |
| 502 | Bad Gateway | Often transient |
| 503 | Service Unavailable | Often transient |
| 504 | Gateway Timeout | May retry if safe |

A successful HTTP connection does not guarantee a successful business operation.

Retry decisions should consider response content, operation semantics, and server-specific guidance.

# 🗁 Retry-After Header

The HTTP `Retry-After` response header can tell a client when it should try again.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 10
Content-Type: application/json
```

This indicates that the client should wait approximately ten seconds before retrying.

A server can also provide an HTTP date instead of a delay in seconds.

Clients should respect the header where applicable and ensure that the requested delay fits within their overall operation deadline.

# 🗁 Retry with Idempotency Keys

An idempotency key helps prevent duplicate processing when a client retries an operation that may already have succeeded.

Consider a payment API.

The client sends:

```http
POST /payments
Idempotency-Key: payment-2026-001
Content-Type: application/json
```

The server stores the result associated with the key.

If the client retries the same logical operation using the same key, the server can return the previously recorded result instead of creating another payment.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Payment API
    participant D as Payment Database

    C->>A: POST /payments + Key K
    A->>D: Check Key K
    D-->>A: Key Not Found
    A->>D: Create Payment and Store Result
    D-->>A: Payment Created
    A--xC: Response Lost

    C->>A: Retry POST + Same Key K
    A->>D: Check Key K
    D-->>A: Existing Result
    A-->>C: Return Original Payment Result
```

A correct implementation should:

* Scope keys to the appropriate account or operation.
* Store the operation result reliably.
* Handle concurrent requests using the same key.
* Define key expiration and retention.
* Reject reuse of a key with a different request payload.
* Ensure that recording the result and performing the operation are coordinated safely.

Idempotency keys are especially important for payments, orders, bookings, and other operations that must not be duplicated.

# 🗁 Database Retries

Database operations can fail temporarily because of:

* Connection interruptions.
* Deadlocks.
* Temporary resource exhaustion.
* Primary database failover.
* Serialization conflicts.
* Transient infrastructure problems.

Some failures can be safely retried after the appropriate recovery procedure.

For example, a transaction rejected because of a serialization conflict may need to be executed again from the beginning.

A database retry should generally consider the entire transaction rather than repeating only the final failed statement.

Example:

```javascript
async function executeTransactionWithRetry(
  executeTransaction,
  maxRetries = 3
) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await executeTransaction();
    } catch (error) {
      const retryable = [
        "40001",
        "40P01"
      ].includes(error.code);

      if (!retryable || attempt === maxRetries) {
        throw error;
      }
    }
  }
}
```

This example uses PostgreSQL SQLSTATE codes for serialization failure (`40001`) and deadlock detected (`40P01`).

Production code should also implement appropriate backoff, transaction rollback, and an overall deadline.

# 🗁 Message Processing Retries

Message-processing systems often retry failed message handlers.

For example, a consumer may receive an order-processing message but temporarily fail because a required service is unavailable.

The message can be delivered again according to the configured delivery policy.

```mermaid
flowchart TD
    A["Message Received"] --> B["Process Message"]
    B --> C{"Processing Successful?"}
    C -->|Yes| D["Acknowledge Message"]
    C -->|No| E{"Retry Allowed?"}
    E -->|Yes| F["Schedule Redelivery"]
    F --> B
    E -->|No| G["Dead-Letter Queue"]
```

Message retries require careful consideration of:

* Duplicate delivery.
* Idempotent consumers.
* Message ordering.
* Delivery attempts.
* Retry delays.
* Dead-letter handling.
* Poison messages.

A message should not be acknowledged as successfully processed before its required business operation has completed.

# 🗁 Retry Storms

A retry storm occurs when many clients repeatedly retry failed operations and generate additional load on an already unhealthy service.

Example:

1. A service becomes overloaded.
2. Requests begin timing out.
3. Clients retry failed requests.
4. The service receives more requests.
5. Resource pressure increases.
6. More requests fail.
7. Additional retries increase the load further.

```mermaid
flowchart TD
    A["Service Overload"] --> B["Requests Fail"]
    B --> C["Clients Retry"]
    C --> D["Request Volume Increases"]
    D --> E["More Resource Pressure"]
    E --> F["More Requests Fail"]
    F --> C
```

Retry storms can turn a temporary service problem into a prolonged outage.

Prevention techniques include:

* Exponential backoff.
* Jitter.
* Retry budgets.
* Maximum retry counts.
* Overall operation deadlines.
* Load shedding.
* Appropriate concurrency limits.
* Circuit breakers.

# 🗁 Retry Budgets

A retry budget limits how much additional traffic a system can generate through retries.

For example, a service might allow retries to account for no more than a defined percentage of its total request volume over a measurement period.

A retry budget helps prevent retries from overwhelming a dependency.

It can be implemented at different levels:

* Individual client.
* Application instance.
* Service.
* Distributed system.

The budget should account for the importance of the operation and the capacity of the dependency.

# 🗁 Retries and Timeouts

Retries and timeouts work together.

A timeout limits how long an individual operation can wait.

A retry policy determines whether another attempt should be made after that operation fails.

Consider:

* Request timeout: 2 seconds.
* Maximum retries: 3.
* Backoff delays: 1, 2, and 4 seconds.

The total operation may take significantly longer than two seconds.

A system should therefore define an overall deadline that includes:

* Connection establishment.
* Request execution.
* Response handling.
* Retry delays.
* Additional attempts.

Without an overall deadline, retries can cause operations to exceed the application's acceptable response time.

# 🗁 Retries and Circuit Breakers

Retries and circuit breakers solve related but different problems.

**Retries** attempt to recover from temporary failures.

**Circuit breakers** temporarily prevent requests from reaching a dependency that is repeatedly failing.

A retry mechanism without a circuit breaker may continue sending requests to an unavailable service.

A circuit breaker can help stop unnecessary attempts while the dependency recovers.

The two techniques can be combined, but their configuration must avoid excessive repeated requests.

# 🗁 Retries in Distributed Systems

Distributed systems experience partial failures.

A service may be reachable while one of its dependencies is unavailable.

A request may also succeed on one side of a network connection while its response is lost on the other side.

This creates uncertainty about whether an operation completed.

A reliable distributed retry strategy should account for:

* Partial failures.
* Network partitions.
* Duplicate requests.
* Idempotency.
* Operation deadlines.
* Retry limits.
* Service capacity.
* Consistency requirements.

Retries improve resilience but cannot independently guarantee exactly-once execution.

# 🗁 Retry Observability

Retry activity should be monitored because excessive retries can indicate an underlying reliability problem.

Useful metrics include:

| Metric | Description |
|---|---|
| Retry Count | Total number of retry attempts |
| Retry Rate | Percentage of operations involving retries |
| Retry Success Rate | Percentage of retries that succeed |
| Retry Exhaustion | Number of operations that reach the retry limit |
| Retry Delay | Time spent waiting between attempts |
| Retry Amplification | Additional traffic generated by retries |
| Retryable Error Count | Number of failures classified as retryable |
| Operation Duration | Total time spent completing an operation |

Logs should include:

* Operation identifier.
* Attempt number.
* Failure category.
* Retry decision.
* Selected delay.
* Final outcome.

Avoid logging sensitive request data or credentials.

# 🗁 Common Retry Anti-Patterns

| Anti-Pattern | Consequence |
|---|---|
| Unlimited retries | Operations may never terminate |
| Retrying every error | Permanent failures waste resources |
| No backoff | Repeated requests overload dependencies |
| No jitter | Clients retry simultaneously |
| Retrying non-idempotent operations | Duplicate business operations |
| No overall deadline | Excessively long operations |
| Retries at every service layer | Multiplicative request amplification |
| Ignoring `Retry-After` | Clients disregard server guidance |
| Retrying partially completed transactions | Inconsistent data |
| No retry monitoring | Retry storms remain unnoticed |

# 🗁 Retry Best Practices

* Retry only failures that are likely to be transient.
* Set a maximum retry count.
* Use exponential backoff where appropriate.
* Add jitter to reduce synchronized retries.
* Respect server-provided retry guidance.
* Define an overall operation deadline.
* Use idempotency for operations that may be duplicated.
* Retry complete transactions when transaction semantics require it.
* Avoid uncontrolled retries across multiple service layers.
* Apply retry budgets to protect dependencies.
* Monitor retry volume and success rates.
* Coordinate retries with circuit breakers and load management.

# 🗁 Retry Implementation Checklist

**Policy**

* [ ] Retryable errors are defined.
* [ ] Maximum retry attempts are configured.
* [ ] Backoff strategy is selected.
* [ ] Maximum delay is defined.
* [ ] Overall operation deadline is configured.

**Correctness**

* [ ] Operations are safe to repeat or protected by idempotency.
* [ ] Duplicate requests are handled correctly.
* [ ] Transaction boundaries are respected.
* [ ] Partial failures are considered.

**Resilience**

* [ ] Jitter is implemented where appropriate.
* [ ] Retry budgets are considered.
* [ ] Circuit-breaker integration is evaluated.
* [ ] Dependency capacity is considered.

**Observability**

* [ ] Retry attempts are logged.
* [ ] Retry metrics are collected.
* [ ] Retry exhaustion is monitored.
* [ ] Excessive retries trigger investigation.

# 🗁 Summary

Retries allow applications to repeat failed operations when failures are temporary and another attempt may succeed.

Important concepts include:

* Transient and permanent failures.
* Retry count.
* Fixed delay.
* Exponential backoff.
* Jitter.
* HTTP retry behavior.
* Idempotency keys.
* Database and message-processing retries.
* Retry storms.
* Retry budgets.
* Timeouts and circuit breakers.

A reliable retry strategy must balance recovery opportunities with system capacity. It should use bounded attempts, appropriate delays, safe operation semantics, and sufficient observability.
