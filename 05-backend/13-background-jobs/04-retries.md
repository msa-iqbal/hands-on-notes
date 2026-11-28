# Retries

Retries are a reliability mechanism that allows an application to attempt an operation again after an unsuccessful execution.

In backend systems, temporary failures are common. Network connections can drop, external APIs can become unavailable, databases can experience temporary overload, and background workers can crash.

Instead of immediately treating every failure as permanent, an application can retry an operation according to a defined policy.

Retries are especially important in:

* Background job processing.
* Distributed systems.
* HTTP API communication.
* Database operations.
* Payment processing.
* Message queues.
* External service integrations.
* Scheduled tasks.

A well-designed retry mechanism improves resilience and helps backend applications recover from temporary failures.

# 🗁 What Are Retries?

A retry is another attempt to execute an operation after a previous attempt fails.

Example:

```text
Attempt 1
    |
    v
Network Timeout
    |
    v
Attempt 2
    |
    v
Success
```

Instead of immediately returning a failure, the application attempts the operation again.

Example:

An application sends an email through an external email provider.

The provider temporarily becomes unavailable.

The worker waits for a configured period and retries the email operation.

If the provider becomes available, the operation succeeds.

# 🗁 Why Retries Are Important

Retries help applications handle temporary failures without requiring manual intervention.

**Recover from Temporary Failures**

Some failures are temporary and disappear after a short period.

Examples:

* Network interruptions.
* Temporary database unavailability.
* External API timeouts.
* Rate limiting.
* Service overload.

**Improve Reliability**

A retry mechanism can increase the likelihood that an operation eventually succeeds.

**Reduce Manual Intervention**

Automatically retrying recoverable failures reduces the need for administrators to manually execute failed operations.

**Improve Distributed System Resilience**

Distributed applications depend on networks and independent services. Failures can occur even when individual components are functioning correctly.

Retries help services recover from transient communication problems.

**Support Background Processing**

Job queues commonly use retries to process jobs that fail because of temporary infrastructure or dependency issues.

# 🗁 Temporary vs Permanent Failures

Not every failure should be retried.

Understanding the failure type is essential.

**Temporary Failures**

Temporary failures may disappear without changing the request.

Examples:

* Network timeout.
* HTTP 503 Service Unavailable.
* Database connection interruption.
* HTTP 429 Too Many Requests.
* Temporary DNS resolution failure.

These failures may be suitable for retrying.

**Permanent Failures**

Permanent failures usually require changing the request, data, configuration, or application logic.

Examples:

* Invalid input.
* Missing required fields.
* Authentication failure.
* Authorization failure.
* Unsupported operation.
* Invalid job payload.
* Programming errors.

Repeatedly retrying permanent failures wastes resources.

| Temporary Failure | Permanent Failure |
| --- | --- |
| Network timeout | Invalid request |
| Temporary service outage | Invalid credentials |
| Temporary database overload | Missing required data |
| Rate limit response | Unsupported operation |
| Connection interruption | Authorization failure |

Some errors require context before classification. For example, an HTTP 401 response might indicate expired credentials that can be refreshed automatically.

# 🗁 Retry Lifecycle

A retry-enabled operation follows a defined execution lifecycle.

```text
             Submit Operation
                    |
                    v
                Attempt 1
                    |
              +-----+-----+
              |           |
              v           v
           Success      Failure
              |           |
              v           v
           Complete   Retry Allowed?
                          |
                    +-----+-----+
                    |           |
                    v           v
                   Yes          No
                    |           |
                    v           v
                Wait Delay   Final Failure
                    |
                    v
                 Attempt 2
                    |
              +-----+-----+
              |           |
              v           v
           Success      Failure
              |           |
              v           v
           Complete   Check Retry Limit
```

A retry mechanism usually needs:

* Maximum attempts.
* Delay between attempts.
* Retryable error classification.
* Backoff strategy.
* Final failure handling.
* Logging and monitoring.

# 🗁 Maximum Retry Attempts

Maximum attempts define how many times an operation can be executed before it is considered permanently failed.

Example:

```text
Maximum Attempts: 4

Attempt 1: Failed
Attempt 2: Failed
Attempt 3: Failed
Attempt 4: Failed

Final Status: Failed
```

Some systems define the maximum as the total number of attempts, while others define it as the number of retries after the initial attempt.

Always verify the semantics of the library being used.

An unlimited retry policy is generally dangerous because permanently failing operations may consume resources indefinitely.

# 🗁 Fixed Delay Retry

A fixed delay retry waits for the same amount of time between attempts.

Example:

```text
Attempt 1: Failed
       |
       v
Wait 5 Seconds
       |
       v
Attempt 2: Failed
       |
       v
Wait 5 Seconds
       |
       v
Attempt 3: Failed
       |
       v
Attempt 4
```

Formula:

\[
D_n = D
\]

Where:

* \(D_n\) = Delay before attempt \(n\).
* \(D\) = Configured fixed delay.

Example:

```typescript
async function retryOperation() {
  const maxAttempts = 4;
  const delay = 5000;

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await performOperation();
    } catch (error) {
      if (attempt === maxAttempts) {
        throw error;
      }

      await new Promise((resolve) => {
        setTimeout(resolve, delay);
      });
    }
  }
}
```

Advantages:

* Simple implementation.
* Predictable execution.
* Easy to understand and configure.

Disadvantages:

* Repeated requests may continue hitting an overloaded service.
* Large numbers of clients may retry simultaneously.

Fixed delays are useful for simple operations where failure recovery times are relatively predictable.

# 🗁 Exponential Backoff

Exponential backoff increases the delay after each failed attempt.

Instead of retrying at the same interval, the application waits progressively longer.

Example:

```text
Attempt 1: Failed
       |
       v
Wait 1 Second
       |
       v
Attempt 2: Failed
       |
       v
Wait 2 Seconds
       |
       v
Attempt 3: Failed
       |
       v
Wait 4 Seconds
       |
       v
Attempt 4: Failed
       |
       v
Wait 8 Seconds
       |
       v
Attempt 5
```

Formula:

\[
D_n = D_0 \times 2^{n-1}
\]

Where:

* \(D_n\) = Delay for retry \(n\).
* \(D_0\) = Initial delay.
* \(n\) = Retry number.

Example:

Initial delay: 1 second.

| Retry | Delay |
| --- | ---: |
| First retry | 1 second |
| Second retry | 2 seconds |
| Third retry | 4 seconds |
| Fourth retry | 8 seconds |
| Fifth retry | 16 seconds |

**Capped Exponential Backoff**

Without a maximum delay, exponential backoff can eventually produce excessively long waiting periods.

A maximum delay limits the growth.

Formula:

\[
D_n = \min(D_{\max}, D_0 \times 2^{n-1})
\]

Example:

```text
Initial Delay: 1 second
Maximum Delay: 10 seconds

Retry 1: 1 second
Retry 2: 2 seconds
Retry 3: 4 seconds
Retry 4: 8 seconds
Retry 5: 10 seconds
Retry 6: 10 seconds
```

Example implementation:

```typescript
function calculateBackoff(
  attempt: number,
  initialDelay: number,
  maxDelay: number
) {
  return Math.min(
    maxDelay,
    initialDelay * 2 ** (attempt - 1)
  );
}
```

Exponential backoff is commonly used for network requests and distributed service communication.

# 🗁 Jitter

Jitter introduces randomness into retry delays.

It prevents many clients from retrying at exactly the same time.

Consider a service that becomes unavailable for a few seconds.

Without jitter:

```text
Client 1: Retry at 10:00:05
Client 2: Retry at 10:00:05
Client 3: Retry at 10:00:05
Client 4: Retry at 10:00:05
```

All clients send requests simultaneously.

This can create another traffic spike.

With jitter:

```text
Client 1: Retry at 10:00:04
Client 2: Retry at 10:00:07
Client 3: Retry at 10:00:06
Client 4: Retry at 10:00:09
```

Requests are distributed over time.

**Full Jitter**

A common full-jitter strategy selects a random delay between zero and the calculated exponential backoff limit.

Formula:

\[
D_n = \operatorname{random}(0, \min(D_{\max}, D_0 \times 2^n))
\]

Example:

```typescript
function calculateJitter(
  attempt: number,
  initialDelay: number,
  maxDelay: number
) {
  const exponentialDelay = Math.min(
    maxDelay,
    initialDelay * 2 ** attempt
  );

  return Math.random() * exponentialDelay;
}
```

Jitter is especially useful when many application instances communicate with the same external service.

# 🗁 Retry Strategies Comparison

| Strategy | Delay Behavior | Common Use |
| --- | --- | --- |
| Immediate Retry | No waiting | Rare, narrowly controlled cases |
| Fixed Delay | Same delay every time | Simple operations |
| Linear Backoff | Delay increases linearly | Predictable recovery intervals |
| Exponential Backoff | Delay grows exponentially | Distributed systems |
| Exponential Backoff with Jitter | Exponential delay with randomness | High-volume distributed systems |

Immediate retries should be used carefully because they can rapidly increase load on an already failing service.

# 🗁 Retryable HTTP Status Codes

HTTP status codes can help determine whether a request should be retried.

Common examples:

| Status Code | Meaning | Typical Retry Decision |
| --- | --- | --- |
| 408 | Request Timeout | Often retry |
| 429 | Too Many Requests | Retry according to rate-limit guidance |
| 500 | Internal Server Error | Sometimes retry |
| 502 | Bad Gateway | Often retry |
| 503 | Service Unavailable | Often retry |
| 504 | Gateway Timeout | Often retry |
| 400 | Bad Request | Usually do not retry |
| 401 | Unauthorized | Usually refresh credentials first |
| 403 | Forbidden | Usually do not retry |
| 404 | Not Found | Usually do not retry |

Retry decisions depend on the operation and the API's documented behavior.

For example, a 404 may be temporary in an eventually consistent system, but permanent for a normal resource lookup.

**Respect Retry-After**

An HTTP response may include the `Retry-After` header.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

This indicates that the client should wait approximately 30 seconds before retrying.

For HTTP-date values, the client should calculate the delay from the supplied date.

When present, this guidance should generally be respected, subject to the client's overall deadline and retry policy.

# 🗁 Retry Patterns in Distributed Systems

Retries are particularly important when services communicate over unreliable networks.

Example:

```text
              Service A
                  |
                  v
              HTTP Request
                  |
                  v
              Service B
                  |
           +------+------+
           |             |
           v             v
        Success        Failure
                         |
                         v
                    Retry Policy
                         |
                         v
                    Service B
```

However, retries introduce additional complexity.

**Retry Amplification**

If several services retry the same operation independently, one original request may generate many downstream requests.

Example:

```text
Service A
   |
   v
Service B
   |
   v
Service C
```

If every service retries three times, downstream traffic can grow significantly.

Retry policies should be coordinated across service boundaries.

**Retry Storm**

A retry storm occurs when many clients repeatedly retry failed requests, creating additional load and making recovery more difficult.

Exponential backoff, jitter, retry budgets, and circuit breakers help reduce this risk.

**Retry Budget**

A retry budget limits how much additional traffic retries can generate.

For example, a service might allow retries to account for no more than a configured percentage of its total request volume.

This prevents retries from consuming unlimited capacity during widespread failures.

# 🗁 Idempotency and Retry Safety

A retry may execute an operation that already succeeded from the perspective of the downstream system.

Consider payment processing:

```text
Client
  |
  v
Send Payment Request
  |
  v
Payment Provider Charges Customer
  |
  v
Network Timeout
  |
  v
Client Does Not Receive Response
  |
  v
Retry Payment Request
```

The first request may have successfully charged the customer even though the client received a timeout.

Retrying without protection could charge the customer twice.

**Idempotency**

An operation is idempotent when repeating the same logical operation produces the same intended final result.

A common technique is an idempotency key.

Example:

```typescript
await paymentProvider.createPayment({
  orderId: "order-123",
  amount: 5000,
  idempotencyKey: "payment-order-123",
});
```

If the request is retried using the same key, a provider that supports idempotency can recognize the duplicate operation.

Other approaches include:

* Unique database constraints.
* Transactional state changes.
* Deduplication records.
* Processed-message tracking.
* Atomic database operations.

Retry safety must be designed into the business operation.

# 🗁 Retry vs Timeout

Timeouts and retries are related but different mechanisms.

**Timeout**

Defines how long an operation is allowed to take before the application stops waiting for it.

**Retry**

Defines whether another attempt should be made after an unsuccessful execution.

Example:

```text
Request
   |
   v
Wait Maximum 5 Seconds
   |
   v
Timeout
   |
   v
Retry After 2 Seconds
```

A timeout does not necessarily mean that the remote operation failed.

The remote service may still be processing the request.

This distinction is especially important for non-idempotent operations.

A well-designed system combines:

* Request timeouts.
* Retry limits.
* Backoff.
* Jitter.
* Idempotency.
* Overall operation deadlines.

# 🗁 Retry vs Circuit Breaker

Retries and circuit breakers address different failure scenarios.

**Retry**

Attempts an operation again after a failure.

**Circuit Breaker**

Temporarily prevents requests from reaching a failing dependency.

A circuit breaker commonly has three states:

* Closed: Requests are allowed.
* Open: Requests are rejected or handled through fallback behavior.
* Half-open: A limited number of test requests are allowed.

Example:

```text
              Request
                 |
                 v
           Circuit Breaker
                 |
          +------+------+ 
          |             |
          v             v
        Closed         Open
          |             |
          v             v
      Call Service   Reject/Fallback
          |
          v
      Repeated Failures
          |
          v
        Open
          |
          v
      Wait Recovery
          |
          v
       Half-Open
          |
          v
      Test Request
          |
      +---+---+
      |       |
      v       v
   Success  Failure
      |       |
      v       v
    Closed   Open
```

Retries are useful for brief failures.

Circuit breakers are useful when a dependency is consistently failing and repeated calls would waste resources.

The two mechanisms can work together, but their policies must be coordinated.

# 🗁 Implementing Retries in Node.js

A reusable retry function can handle temporary failures.

Example:

```typescript
interface RetryOptions {
  maxAttempts: number;
  initialDelay: number;
  maxDelay: number;
}

function sleep(ms: number) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function retry<T>(
  operation: () => Promise<T>,
  options: RetryOptions
): Promise<T> {
  const {
    maxAttempts,
    initialDelay,
    maxDelay,
  } = options;

  let lastError: unknown;

  for (
    let attempt = 1;
    attempt <= maxAttempts;
    attempt++
  ) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === maxAttempts) {
        break;
      }

      const delay = Math.min(
        maxDelay,
        initialDelay * 2 ** (attempt - 1)
      );

      await sleep(delay);
    }
  }

  throw lastError;
}
```

Usage:

```typescript
const result = await retry(
  () => fetchExternalData(),
  {
    maxAttempts: 4,
    initialDelay: 1000,
    maxDelay: 10000,
  }
);
```

This example uses capped exponential backoff.

For production systems, extend the implementation with:

* Retryable error classification.
* Jitter.
* Operation deadlines.
* Cancellation support.
* Structured logging.
* Retry budgets.
* Respect for `Retry-After`.

Do not retry every exception automatically.

# 🗁 Implementing Retries with BullMQ

BullMQ supports retry configuration for background jobs.

Example:

```typescript
await emailQueue.add(
  "send-email",
  {
    userId: "user-123",
  },
  {
    attempts: 5,
    backoff: {
      type: "exponential",
      delay: 1000,
    },
  }
);
```

The configuration allows up to five processing attempts with exponential backoff.

A worker should throw an error when processing fails so that BullMQ can apply its retry policy.

Example:

```typescript
const worker = new Worker(
  "email",
  async (job) => {
    try {
      await sendEmail(job.data.userId);
    } catch (error) {
      console.error("Email delivery failed:", error);

      throw error;
    }
  },
  {
    connection: redisConnection,
  }
);
```

For production applications, consider whether a particular error is retryable before throwing it into the queue's normal retry mechanism.

# 🗁 Retry Configuration with HTTP Clients

HTTP clients can implement retry behavior for temporary failures.

For example, Axios can be combined with a retry library.

Install dependencies:

```bash
npm install axios axios-retry
```

Example:

```typescript
import axios from "axios";
import axiosRetry from "axios-retry";

const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 5000,
});

axiosRetry(api, {
  retries: 3,
  retryDelay: axiosRetry.exponentialDelay,
  retryCondition: (error) => {
    return axiosRetry.isNetworkOrIdempotentRequestError(error);
  },
});
```

The retry condition limits retries to errors considered suitable by the library's default classification.

For non-idempotent operations, configure retry behavior explicitly and use idempotency protection where supported.

# 🗁 Retry Deadlines and Cancellation

Retries should not continue beyond the time an operation is useful.

Consider an HTTP request that must finish within ten seconds.

If each retry waits too long, the operation may become irrelevant.

An overall deadline defines the maximum time available for the entire operation, including attempts and delays.

Example:

```text
Overall Deadline: 10 Seconds

Attempt 1: 2 Seconds
Retry Delay: 1 Second
Attempt 2: 2 Seconds
Retry Delay: 2 Seconds
Attempt 3: Remaining Time

Deadline Reached:
  Stop Retrying
```

Use `AbortController` to cancel supported Node.js operations.

```typescript
const controller = new AbortController();

const timeout = setTimeout(() => {
  controller.abort();
}, 5000);

try {
  const response = await fetch(
    "https://api.example.com/data",
    {
      signal: controller.signal,
    }
  );

  const data = await response.json();

  console.log(data);
} finally {
  clearTimeout(timeout);
}
```

A production retry implementation should propagate cancellation so that waiting delays and active requests can stop when the overall deadline expires.

# 🗁 Retry Observability

Retries should be observable because repeated failures can indicate deeper system problems.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Retry Attempts | Number of retry operations |
| Retry Success Rate | Percentage of successful retries |
| Final Failure Rate | Operations that failed after all attempts |
| Retry Delay | Time spent waiting between attempts |
| Attempts per Job | Number of attempts required |
| Retryable Error Count | Frequency of recoverable errors |
| Retry Budget Usage | How much capacity retries consume |

Example structured log:

```typescript
logger.warn({
  event: "job.retry",
  jobId: job.id,
  attempt: 2,
  maxAttempts: 5,
  error: error.message,
  retryDelayMs: 2000,
});
```

This makes retry behavior easier to investigate.

# 🗁 Common Retry Problems

**Infinite Retries**

An operation continues retrying without a maximum attempt limit.

Solution:

* Configure maximum attempts.
* Use deadlines.
* Define permanent failure handling.

**Retry Storms**

Many clients retry simultaneously.

Solution:

* Use exponential backoff.
* Add jitter.
* Introduce retry budgets.
* Use circuit breakers.

**Duplicate Side Effects**

An operation succeeds remotely but fails to return a response.

Solution:

* Use idempotency keys.
* Apply transactional safeguards.
* Track processed operations.

**Retrying Permanent Errors**

Invalid operations are repeatedly executed.

Solution:

* Classify errors.
* Retry only recoverable failures.
* Move permanent failures to appropriate failure handling.

**Excessive Retry Delays**

Backoff grows beyond the useful lifetime of an operation.

Solution:

* Configure maximum delay.
* Set an overall deadline.
* Apply business-specific expiration rules.

**Retry Amplification**

Multiple layers independently retry the same operation.

Solution:

* Define retry ownership.
* Coordinate policies across services.
* Avoid unnecessary nested retries.

# 🗁 Best Practices

* Retry only failures that may recover.
* Configure a maximum number of attempts.
* Prefer exponential backoff for distributed systems.
* Add jitter to reduce synchronized retries.
* Use a maximum backoff delay.
* Respect `Retry-After` when appropriate.
* Define an overall operation deadline.
* Make non-idempotent operations safe before retrying.
* Avoid retrying the same operation independently at every service layer.
* Use circuit breakers for consistently failing dependencies.
* Apply retry budgets where traffic amplification is a concern.
* Log every retry attempt with useful context.
* Monitor retry rates and final failure rates.
* Route permanently failing jobs to appropriate failure handling.
* Test failure scenarios before deploying retry policies.

# 🗁 Practical Exercise

Build a resilient backend integration system using Node.js, TypeScript, Axios, BullMQ, and Redis.

**Application Requirements**

Create a service that:

* Calls an external payment API.
* Sends confirmation emails.
* Synchronizes customer data.
* Processes background jobs.

**Retry Requirements**

Implement:

* Maximum retry attempts.
* Fixed delay retries.
* Exponential backoff.
* Capped backoff.
* Random jitter.
* Retryable error classification.

**HTTP Requirements**

Handle:

* Network timeouts.
* HTTP 429 responses.
* HTTP 500 responses.
* HTTP 503 responses.
* `Retry-After` headers.

**Reliability Requirements**

Implement:

* Idempotency keys.
* Request deadlines.
* Cancellation support.
* Circuit breaker integration.
* Retry budgets.

**Queue Requirements**

Configure BullMQ jobs with retry attempts and exponential backoff.

**Monitoring Requirements**

Track:

* Total attempts.
* Successful retries.
* Final failures.
* Retry delays.
* Failure categories.

**Failure Testing**

Simulate:

* Temporary network outages.
* External service overload.
* Invalid payloads.
* Duplicate payment requests.
* Repeated service failures.
* Delayed responses.
* Retry storms.

The goal is to build a system that recovers from temporary failures without creating unnecessary load or duplicate business operations.

# 🗁 Knowledge Check

* What is a retry?
* Why are retries important in backend systems?
* What is the difference between temporary and permanent failures?
* Why should not every failure be retried?
* What is a maximum retry attempt?
* How does fixed delay retry work?
* What is exponential backoff?
* Why should exponential backoff have a maximum delay?
* What is jitter?
* How does full jitter work?
* What is a retry storm?
* What is retry amplification?
* What is a retry budget?
* Which HTTP status codes are commonly retryable?
* What is the purpose of the `Retry-After` header?
* Why is idempotency important when retrying payments?
* What is the difference between a timeout and a retry?
* How do retries and circuit breakers work together?
* Why should retry policies have an overall deadline?
* How does `AbortController` support cancellation?
* How does BullMQ configure retries?
* Why should retry attempts be logged?
* How can nested retries increase system load?
* What is the purpose of dead-letter handling?
* How should permanent failures be handled?

# 🗁 Key Takeaways

* Retries allow applications to recover from temporary failures.
* Permanent failures should not be retried blindly.
* Maximum attempts prevent unlimited execution.
* Fixed delay is simple, while exponential backoff progressively increases waiting time.
* Capped backoff limits maximum waiting periods.
* Jitter prevents synchronized retry traffic.
* HTTP clients should respect server guidance such as `Retry-After`.
* Idempotency protects business operations from duplicate side effects.
* Timeouts, deadlines, and cancellation prevent useless work from continuing.
* Circuit breakers complement retries by preventing repeated calls to failing services.
* Retry budgets help control additional traffic.
* Monitoring retry behavior helps identify deeper infrastructure and application problems.

# 🗁 Further Reading

* [BullMQ Documentation](https://docs.bullmq.io/)
* [BullMQ Retrying Failing Jobs](https://docs.bullmq.io/guide/retrying-failing-jobs)
* [AWS: Timeouts, Retries, and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
* [Microsoft: Retry Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
* [Microsoft: Circuit Breaker Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [HTTP Rate Limiting — RFC 6585](https://www.rfc-editor.org/rfc/rfc6585)
* [Node.js AbortController](https://nodejs.org/api/globals.html#class-abortcontroller)
* [Axios Documentation](https://axios-http.com/)
* [axios-retry](https://github.com/softonic/axios-retry)
