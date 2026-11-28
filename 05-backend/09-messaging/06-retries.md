# Retries

Retries are a fundamental reliability mechanism in backend systems. They allow an application to attempt an operation again when it fails temporarily.

In distributed systems, failures are expected. A network request may time out, a database may become temporarily unavailable, a message broker may reject a connection, or an external API may return a temporary error.

Instead of immediately treating every failure as permanent, a system can retry the operation.

For example:

```text
Order Service
     │
     ▼
Payment Service
     │
     ▼
Payment Provider
     │
     ▼
Temporary Failure
     │
     ▼
Wait and Retry
     │
     ▼
Payment Successful
```

Retries improve resilience, but poorly designed retry mechanisms can make outages worse. A production system needs clear retry policies, backoff strategies, failure classification, idempotency, and monitoring.

# 🗁 What Is a Retry?

A retry is another attempt to execute an operation after an earlier attempt fails.

Example:

```typescript
async function fetchUser() {
  try {
    return await userService.getUser("user_123");
  } catch (error) {
    console.error("Request failed");
    throw error;
  }
}
```

A retry mechanism can attempt the operation again:

```typescript
async function fetchUserWithRetry() {
  for (let attempt = 1; attempt <= 3; attempt++) {
    try {
      return await userService.getUser("user_123");
    } catch (error) {
      if (attempt === 3) {
        throw error;
      }
    }
  }
}
```

This example demonstrates the basic concept, but production implementations should also consider delays, error classification, timeouts, and cancellation.

# 🗁 Why Retries Are Necessary

Distributed applications depend on multiple components communicating over networks.

Temporary failures can occur because of:

* Network interruptions.
* DNS resolution failures.
* Temporary database unavailability.
* Message broker disconnections.
* API rate limits.
* Service overload.
* Connection timeouts.
* Temporary infrastructure failures.
* Resource contention.

Consider an application calling an external payment provider.

```text
Application
    │
    ▼
Payment Provider
    │
    ▼
HTTP 503 Service Unavailable
```

The provider may become available a few seconds later.

Retrying the operation can recover from the temporary failure without requiring manual intervention.

# 🗁 Retryable vs Non-Retryable Errors

Not every error should trigger another attempt.

A retry policy should distinguish between temporary failures and permanent failures.

**Retryable Errors**

These failures may resolve without changing the request.

Examples:

* Connection timeout.
* Temporary DNS failure.
* HTTP 429 Too Many Requests.
* HTTP 502 Bad Gateway.
* HTTP 503 Service Unavailable.
* HTTP 504 Gateway Timeout.
* Temporary database connection failure.

**Non-Retryable Errors**

These failures usually require correcting the request or application state.

Examples:

* HTTP 400 Bad Request.
* HTTP 401 Unauthorized.
* HTTP 403 Forbidden.
* HTTP 404 Not Found, when the missing resource is permanent.
* Invalid request payload.
* Unsupported operation.
* Failed business validation.

The classification depends on the application.

For example, a 404 response might be temporary when a resource is being created asynchronously, but permanent when requesting a nonexistent user.

A useful rule is to retry only failures that have a reasonable chance of succeeding later.

# 🗁 Retry Policies

A retry policy defines how and when an operation should be attempted again.

A policy commonly includes:

* Maximum attempts.
* Initial delay.
* Backoff strategy.
* Maximum delay.
* Retryable error conditions.
* Overall operation deadline.
* Jitter.
* Cancellation behavior.

Example policy:

```typescript
interface RetryPolicy {
  maxAttempts: number;
  initialDelayMs: number;
  maxDelayMs: number;
  backoffMultiplier: number;
}
```

Configuration:

```typescript
const retryPolicy: RetryPolicy = {
  maxAttempts: 5,
  initialDelayMs: 500,
  maxDelayMs: 10000,
  backoffMultiplier: 2
};
```

This configuration allows five total attempts, with progressively increasing delays.

# 🗁 Fixed Delay Retry

Fixed delay means waiting for the same amount of time between attempts.

Example:

```text
Attempt 1 → Failed
     │
     ▼
   Wait 2s
     │
     ▼
Attempt 2 → Failed
     │
     ▼
   Wait 2s
     │
     ▼
Attempt 3 → Failed
     │
     ▼
   Wait 2s
     │
     ▼
Attempt 4
```

Implementation:

```typescript
const delay = (ms: number) =>
  new Promise<void>((resolve) => {
    setTimeout(resolve, ms);
  });

async function retryWithFixedDelay<T>(
  operation: () => Promise<T>,
  maxAttempts: number,
  delayMs: number
): Promise<T> {
  let lastError: unknown;

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === maxAttempts) {
        break;
      }

      await delay(delayMs);
    }
  }

  throw lastError;
}
```

Usage:

```typescript
const user = await retryWithFixedDelay(
  () => userService.getUser("user_123"),
  4,
  2000
);
```

Advantages:

* Simple implementation.
* Predictable retry intervals.
* Useful for low-volume operations.

Disadvantages:

* Can repeatedly overload an already struggling service.
* Many clients may retry simultaneously.
* Does not adapt to the duration or severity of a failure.

# 🗁 Exponential Backoff

Exponential backoff increases the delay after each failed attempt.

A common formula is:

\[
D_n = \min(D_{\max}, D_0 \times 2^{n-1})
\]

Where:

* \(D_n\) is the delay before the next attempt.
* \(D_0\) is the initial delay.
* \(D_{\max}\) is the maximum allowed delay.
* \(n\) is the attempt number, starting at one.

Example with an initial delay of 500 milliseconds:

| Failed attempt | Delay before next attempt |
| --- | ---: |
| 1 | 500 ms |
| 2 | 1,000 ms |
| 3 | 2,000 ms |
| 4 | 4,000 ms |
| 5 | 8,000 ms |

The delay eventually reaches the configured maximum.

Implementation:

```typescript
function calculateBackoff(
  attempt: number,
  initialDelayMs: number,
  maxDelayMs: number
): number {
  return Math.min(
    maxDelayMs,
    initialDelayMs * 2 ** (attempt - 1)
  );
}
```

Advantages:

* Reduces pressure on struggling services.
* Gives temporary failures time to recover.
* Useful for network calls and distributed operations.

Exponential backoff is a common default for transient failures, but it should generally be combined with jitter.

# 🗁 Jitter

Jitter introduces randomness into retry delays.

Without jitter, many clients may retry at the same time.

For example, if 10,000 clients fail simultaneously and all retry after exactly two seconds, they may generate another traffic spike.

This behavior is known as a thundering herd problem.

Jitter spreads retries across a time interval.

**Full Jitter**

A common full-jitter formula is:

\[
D_n = \operatorname{random}(0, \min(D_{\max}, D_0 \times 2^{n-1}))
\]

Implementation:

```typescript
function calculateBackoffWithJitter(
  attempt: number,
  initialDelayMs: number,
  maxDelayMs: number
): number {
  const exponentialDelay = Math.min(
    maxDelayMs,
    initialDelayMs * 2 ** (attempt - 1)
  );

  return Math.random() * exponentialDelay;
}
```

Advantages:

* Reduces synchronized retry attempts.
* Helps protect overloaded services.
* Improves retry distribution under high concurrency.

Jitter is particularly important when many application instances retry requests against the same dependency.

# 🗁 Retry with Exponential Backoff and Jitter

A reusable implementation can combine retry limits, error classification, exponential backoff, and full jitter.

```typescript
interface RetryOptions {
  maxAttempts: number;
  initialDelayMs: number;
  maxDelayMs: number;
  shouldRetry: (error: unknown) => boolean;
}

function sleep(ms: number): Promise<void> {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function retry<T>(
  operation: () => Promise<T>,
  options: RetryOptions
): Promise<T> {
  let lastError: unknown;

  for (
    let attempt = 1;
    attempt <= options.maxAttempts;
    attempt++
  ) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (
        attempt === options.maxAttempts ||
        !options.shouldRetry(error)
      ) {
        throw error;
      }

      const exponentialDelay = Math.min(
        options.maxDelayMs,
        options.initialDelayMs * 2 ** (attempt - 1)
      );

      const jitteredDelay =
        Math.random() * exponentialDelay;

      await sleep(jitteredDelay);
    }
  }

  throw lastError;
}
```

Usage:

```typescript
const user = await retry(
  () => userService.getUser("user_123"),
  {
    maxAttempts: 5,
    initialDelayMs: 500,
    maxDelayMs: 10000,

    shouldRetry: (error) => {
      return error instanceof NetworkError;
    }
  }
);
```

`NetworkError` is an application-defined error class in this example. A real implementation should classify errors from its HTTP client, database driver, or messaging library.

# 🗁 Retry-After Header

Some HTTP services tell clients how long to wait before making another request.

They may return a `Retry-After` response header.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 5
```

This tells the client to wait five seconds before retrying.

The header can contain either:

* A delay in seconds.
* An HTTP date indicating when another request may be attempted.

Example:

```typescript
function parseRetryAfter(
  value: string | null
): number | null {
  if (!value) {
    return null;
  }

  const seconds = Number(value);

  if (Number.isFinite(seconds) && seconds >= 0) {
    return seconds * 1000;
  }

  const timestamp = Date.parse(value);

  if (Number.isNaN(timestamp)) {
    return null;
  }

  return Math.max(0, timestamp - Date.now());
}
```

When a server provides a valid `Retry-After` value, clients should generally respect it, subject to their overall deadline and operational policy.

# 🗁 Retry Limits and Timeouts

Retries must be bounded.

An unlimited retry loop can consume resources indefinitely and prevent a system from recovering.

Consider:

```typescript
while (true) {
  await operation();
}
```

If the operation keeps failing, this loop never terminates.

A production retry strategy should define:

* Maximum attempts.
* Per-attempt timeout.
* Maximum backoff delay.
* Overall operation deadline.
* Cancellation behavior.

**Maximum Attempts**

Controls how many times the operation can run.

Remember that `maxAttempts` should clearly specify whether it includes the initial attempt. In the examples here, it includes the initial attempt.

**Per-Attempt Timeout**

Prevents one attempt from hanging indefinitely.

**Overall Deadline**

Limits the total time spent on the operation, including waiting between attempts.

For example:

```text
Total operation deadline: 15 seconds

Attempt 1: 2 seconds
Backoff:   1 second
Attempt 2: 3 seconds
Backoff:   2 seconds
Attempt 3: 7 seconds
```

The operation must stop when its overall deadline expires, even if the configured attempt count has not been exhausted.

A practical implementation should propagate cancellation through an `AbortSignal` or the equivalent mechanism supported by the underlying client.

# 🗁 Idempotency and Retries

Retries can cause duplicate operations.

Consider a payment request:

```text
Client
  │
  ▼
Payment API
  │
  ▼
Payment Successful
  │
  ▼
Response Lost
```

The client does not receive the successful response and assumes the operation failed.

It retries the request.

Without duplicate protection, the customer may be charged twice.

This is why retries and idempotency must be designed together.

**Idempotency Key**

An idempotency key identifies a logical operation across multiple attempts.

Example:

```http
POST /payments
Idempotency-Key: payment-request-123
Content-Type: application/json
```

The payment service stores the result associated with the key.

If the same request arrives again with the same key, the service returns the original result rather than creating another payment.

Example:

```typescript
async function createPayment(
  paymentData: PaymentInput,
  idempotencyKey: string
) {
  const existing = await db.paymentRequest.findUnique({
    where: {
      idempotencyKey
    }
  });

  if (existing) {
    return existing.result;
  }

  return paymentProvider.createPayment(paymentData, {
    idempotencyKey
  });
}
```

This is simplified pseudocode. Production implementations need atomic key reservation, unique constraints, request-payload consistency checks, and safe handling of concurrent requests.

A retry should reuse the same idempotency key for the same logical operation. Generating a new key for every attempt defeats the purpose.

# 🗁 Retries in Message Queues

Message consumers frequently use retries when processing fails.

Example:

```text
Message Broker
      │
      ▼
   Consumer
      │
      ▼
Processing Failed
      │
      ▼
    Retry
      │
      ▼
Processing Successful
```

A consumer may fail because:

* A database is temporarily unavailable.
* An external API is unreachable.
* A dependent service is overloaded.
* A temporary network problem occurs.

A typical consumer workflow is:

```typescript
async function handleMessage(message: Message) {
  try {
    await processMessage(message);

    await message.ack();
  } catch (error) {
    await handleFailure(message, error);
  }
}
```

The actual acknowledgment and retry behavior depends on the broker.

For example:

* RabbitMQ supports acknowledgments, negative acknowledgments, and dead-letter routing.
* Kafka consumers commonly manage offsets and retry through application-level processing or additional topics.
* Redis Streams supports pending entries and claiming messages that need recovery.

# 🗁 Immediate Retries vs Delayed Retries

Not all failures should be retried immediately.

**Immediate Retry**

The consumer attempts the operation again without a significant delay.

Useful when:

* A brief transient error occurs.
* The operation is inexpensive.
* The dependency is expected to recover almost immediately.

**Delayed Retry**

The message is scheduled for another attempt after a delay.

Useful when:

* A dependency is unavailable.
* An API has rate limits.
* The operation requires time to recover.
* Repeated immediate failures would create unnecessary load.

Example:

```text
First Failure
     │
     ▼
  Wait 5s
     │
     ▼
Second Failure
     │
     ▼
  Wait 30s
     │
     ▼
Third Failure
     │
     ▼
  Wait 2m
     │
     ▼
Final Failure
     │
     ▼
Dead-Letter Queue
```

Delayed retry can be implemented using broker-specific features, retry queues, scheduled messages, or separate retry topics.

# 🗁 Retry Storms and Thundering Herd

A retry storm occurs when a large number of clients repeatedly retry failed operations, creating excessive traffic.

For example:

```text
10,000 Clients
      │
      ▼
Service Becomes Unavailable
      │
      ▼
10,000 Retry Requests
      │
      ▼
Service Overloaded
      │
      ▼
More Failures
      │
      ▼
More Retry Requests
```

Retries can amplify an existing outage.

Common prevention techniques include:

* Exponential backoff.
* Randomized jitter.
* Maximum retry limits.
* Circuit breakers.
* Rate limiting.
* Concurrency limits.
* Request timeouts.
* Load shedding.

Retries should help a system recover, not continuously attack a dependency that is already failing.

# 🗁 Retry and Circuit Breaker

A circuit breaker prevents repeated calls to a dependency that is consistently failing.

It commonly has three states:

| State | Behavior |
| --- | --- |
| Closed | Requests are allowed |
| Open | Requests are rejected or failed fast |
| Half-open | A limited number of test requests are allowed |

Example:

```text
       CLOSED
          │
          │ Failure threshold reached
          ▼
        OPEN
          │
          │ Recovery timeout expires
          ▼
      HALF-OPEN
          │
       ┌──┴──┐
       ▼     ▼
   Success  Failure
       │     │
       ▼     ▼
     CLOSED OPEN
```

Retries and circuit breakers solve different problems.

* Retries handle temporary failures by attempting operations again.
* Circuit breakers stop repeated calls when a dependency appears unhealthy.

They work well together when carefully configured.

For example, a client may retry a transient error a small number of times, but a circuit breaker may stop further requests when the dependency continues failing.

# 🗁 Retry Patterns in Node.js

A backend application may need retry logic around HTTP requests.

Using the Fetch API:

```typescript
async function fetchWithRetry(
  url: string,
  maxAttempts = 3
): Promise<Response> {
  let lastError: unknown;

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      const response = await fetch(url);

      if (
        response.status === 429 ||
        response.status >= 500
      ) {
        throw new Error(
          `Retryable HTTP error: ${response.status}`
        );
      }

      if (!response.ok) {
        throw new Error(
          `HTTP request failed: ${response.status}`
        );
      }

      return response;
    } catch (error) {
      lastError = error;

      if (attempt === maxAttempts) {
        break;
      }

      const baseDelay = Math.min(
        500 * 2 ** (attempt - 1),
        5000
      );

      const delay = Math.random() * baseDelay;

      await sleep(delay);
    }
  }

  throw lastError;
}
```

This is a simplified example. A production implementation should distinguish retryable HTTP responses from permanent errors, honor `Retry-After`, apply per-attempt timeouts, and avoid retrying non-idempotent operations without duplicate protection.

# 🗁 Retry Observability

Retry behavior should be observable.

Useful metrics include:

| Metric | Purpose |
| --- | --- |
| Retry count | Number of retry attempts |
| Retry success rate | Percentage of retries that succeed |
| Retry exhaustion count | Operations that used all attempts |
| Retry delay | Time spent waiting between attempts |
| Operation duration | Total time including retries |
| Error classification | Identifies common failure types |
| Queue retry count | Measures message redelivery |

Structured logging example:

```typescript
logger.warn({
  message: "Retrying payment request",
  operation: "createPayment",
  attempt: 2,
  maxAttempts: 5,
  delayMs: 1000,
  correlationId: "req_123"
});
```

Avoid logging sensitive payment data or authentication credentials.

A high retry rate can indicate:

* An unstable dependency.
* Incorrect timeout configuration.
* Resource exhaustion.
* Network problems.
* Rate limiting.
* An application bug.

Monitoring retries helps identify problems before they become major outages.

# 🗁 Testing Retry Mechanisms

Retry logic should be tested under both successful and failure conditions.

Important scenarios include:

* First attempt succeeds.
* First attempt fails, second succeeds.
* Every attempt fails.
* Non-retryable error occurs.
* Maximum attempts are reached.
* Backoff delay is calculated correctly.
* `Retry-After` is respected.
* Operation deadline expires.
* Cancellation interrupts waiting.
* Duplicate requests are handled safely.

Example using Jest:

```typescript
describe("retry", () => {
  it("retries after a temporary failure", async () => {
    const operation = jest
      .fn()
      .mockRejectedValueOnce(new NetworkError())
      .mockResolvedValueOnce("success");

    const result = await retry(operation, {
      maxAttempts: 3,
      initialDelayMs: 10,
      maxDelayMs: 100,

      shouldRetry: (error) =>
        error instanceof NetworkError
    });

    expect(result).toBe("success");
    expect(operation).toHaveBeenCalledTimes(2);
  });
});
```

Use fake timers when testing delay calculations to avoid unnecessary waiting.

# 🗁 Best Practices

* Retry only transient failures.
* Define maximum attempts.
* Use exponential backoff for repeated failures.
* Add jitter to prevent synchronized retries.
* Respect server-provided `Retry-After` values.
* Set per-attempt timeouts.
* Define an overall operation deadline.
* Use idempotency keys for operations that may create side effects.
* Reuse the same idempotency key across attempts.
* Avoid retrying permanent business errors.
* Combine retries with circuit breakers where appropriate.
* Avoid unlimited retry loops.
* Monitor retry rates and exhausted attempts.
* Use delayed retries for message processing when immediate retries are unsuitable.
* Send repeatedly failing messages to a dead-letter queue according to a defined policy.

# 🗁 Practical Exercises

**Exercise: Basic Retry Function**

Create a TypeScript function that:

* Accepts an asynchronous operation.
* Attempts it up to three times.
* Waits one second between failures.
* Returns the result when successful.
* Throws the final error when all attempts fail.

**Exercise: Exponential Backoff**

Modify the retry function to use exponential backoff.

Use:

```text
Initial delay: 500ms
Multiplier: 2
Maximum delay: 10 seconds
Maximum attempts: 5
```

**Exercise: Add Jitter**

Introduce full jitter and compare retry timing with and without randomization.

**Exercise: Retryable Error Classification**

Build an HTTP client that retries:

* HTTP 429.
* HTTP 502.
* HTTP 503.
* HTTP 504.

It should not retry ordinary validation errors.

**Exercise: Idempotent Payment Retry**

Create a payment endpoint that accepts an idempotency key.

Verify that repeated requests with the same key do not create multiple payments.

**Exercise: Message Consumer Retry**

Build a consumer that:

* Processes messages.
* Retries temporary failures.
* Uses delayed retries.
* Sends exhausted messages to a dead-letter queue.
* Prevents duplicate processing.

# 🗁 Key Takeaways

* Retries allow systems to recover from temporary failures.
* Not every error should be retried.
* Fixed delay is simple, while exponential backoff adapts to repeated failures.
* Jitter prevents synchronized retry attempts.
* Retry limits and timeouts prevent endless operations.
* Idempotency protects against duplicate side effects.
* Message consumers need explicit acknowledgment and retry strategies.
* Retry storms can worsen service outages.
* Circuit breakers complement retries by preventing repeated calls to unhealthy dependencies.
* Monitoring retry behavior helps identify reliability problems.

# 🗁 Further Reading

* [AWS — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
* [Microsoft — Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
* [Google Cloud — Retry strategy](https://cloud.google.com/storage/docs/retry-strategy)
* [RabbitMQ — Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
* [Kafka Documentation](https://kafka.apache.org/documentation/)
