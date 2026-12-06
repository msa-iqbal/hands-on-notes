# Error Handling

Error handling is the discipline of detecting, communicating, recovering from, and managing exceptional conditions in software.

Good error handling makes software predictable and maintainable. It prevents unexpected failures from silently corrupting data, exposing sensitive information, or leaving an application in an inconsistent state.

The goal is not to eliminate every possible error. The goal is to handle failures deliberately and make their consequences understandable.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose and principles of error handling.
* Distinguish errors, exceptions, and expected failure conditions.
* Use exceptions and return values appropriately.
* Design meaningful error messages and custom exceptions.
* Handle errors at the correct architectural boundaries.
* Preserve useful diagnostic information.
* Avoid common error-handling anti-patterns.
* Apply error-handling practices in production applications.

# 🗁 What Is Error Handling?

Error handling is the process of responding to conditions that prevent an operation from completing as expected.

Examples include:

* A database connection cannot be established.
* A requested file does not exist.
* An API request exceeds its timeout.
* A user submits invalid data.
* An external service becomes unavailable.
* An application attempts an operation without sufficient permissions.
* A program encounters an unexpected internal state.

A typical error-handling process looks like this:

```mermaid
flowchart TD
    A["Operation begins"] --> B["Execute operation"]
    B --> C{"Did it succeed?"}
    C -->|Yes| D["Return successful result"]
    C -->|No| E["Detect failure"]
    E --> F["Classify failure"]
    F --> G["Handle or propagate error"]
    G --> H["Log diagnostic information"]
    H --> I["Return appropriate response or recover"]
```

# 🗁 Error, Exception, and Failure

These terms are related but represent different concepts.

| Concept | Meaning | Example |
|---|---|---|
| Error | A condition indicating something went wrong | Invalid database configuration |
| Exception | A mechanism used by a language to represent an exceptional condition | `TypeError` |
| Failure | An operation that did not achieve its intended result | Payment authorization rejected |
| Validation error | Input does not satisfy expected constraints | Invalid email address |
| System error | Failure involving infrastructure or system resources | Disk unavailable |

Not every failure should be represented by an exception.

For example, a search returning no results is often a normal outcome rather than an exceptional condition.

# 🗁 Why Error Handling Matters

**Application stability**

Proper error handling prevents one failed operation from unnecessarily terminating an entire application.

**Data integrity**

Transactions and controlled failure recovery help prevent partially completed operations from corrupting data.

**Security**

Internal implementation details, credentials, database queries, and stack traces should not be exposed to unauthorized users.

**Debugging**

Structured errors and meaningful logs help developers identify the source and context of failures.

**User experience**

Users should receive understandable feedback instead of unexplained crashes or generic technical messages.

**Operational reliability**

Production systems need predictable behavior when databases, networks, external APIs, and other dependencies fail.

# 🗁 Principles of Good Error Handling

### 🖆 Handle Errors at the Appropriate Level

Handle an error where the application has enough information to make a meaningful decision.

For example:

* A repository may detect a database failure.
* A service may decide whether an operation can be retried.
* An API controller may convert a domain error into an HTTP response.
* A background worker may record a failed job and schedule another attempt.

Avoid handling an error at a layer that cannot meaningfully respond to it.

### 🖆 Never Ignore Errors Silently

An empty catch block hides failures and makes debugging difficult.

Bad:

```javascript
try {
  await saveUser(user);
} catch (error) {
  // Nothing happens.
}
```

Better:

```javascript
try {
  await saveUser(user);
} catch (error) {
  logger.error("Unable to save user", {
    error,
    userId: user.id
  });

  throw error;
}
```

If an error is intentionally ignored, document why ignoring it is safe.

### 🖆 Preserve the Original Error

When translating an error into another abstraction, retain the original error as its cause.

```javascript
try {
  await database.connect();
} catch (error) {
  throw new Error("Unable to initialize user repository", {
    cause: error
  });
}
```

This allows higher-level code to use a meaningful message while retaining the underlying diagnostic information.

### 🖆 Fail Fast When Appropriate

Detect invalid conditions as early as possible.

```javascript
function calculateDiscount(price, percentage) {
  if (!Number.isFinite(price) || price < 0) {
    throw new RangeError("Price must be a non-negative number");
  }

  if (!Number.isFinite(percentage) ||
      percentage < 0 ||
      percentage > 100) {
    throw new RangeError("Percentage must be between 0 and 100");
  }

  return price * (percentage / 100);
}
```

Fail-fast validation prevents invalid data from moving deeper into the system.

### 🖆 Keep Error Handling Consistent

Use consistent conventions for:

* Error types and names.
* Error response structures.
* Logging levels.
* Error codes.
* Exception propagation.
* Retry behavior.
* User-facing messages.

Consistency reduces the cognitive effort required to understand failures.

# 🗁 Expected Errors vs Unexpected Errors

A major design decision is determining whether a condition is part of normal application behavior or an exceptional situation.

**Expected errors**

These are predictable outcomes that application logic should anticipate.

Examples:

* A user enters an incorrect password.
* A requested record does not exist.
* A payment is declined.
* A form contains invalid fields.
* A resource is already in use.

Depending on the language and architecture, these may be represented using validation results, result objects, status values, or domain-specific exceptions.

**Unexpected errors**

These indicate conditions that the application did not expect or cannot normally recover from.

Examples:

* An unexpected null reference.
* An invalid internal state.
* An unavailable database.
* An unexpected programming error.
* A failed invariant.

Unexpected errors should be recorded with sufficient diagnostic context and handled at an appropriate application boundary.

# 🗁 Exceptions

An exception is a mechanism for interrupting normal execution when an exceptional condition occurs.

JavaScript example:

```javascript
function getUserName(user) {
  if (!user) {
    throw new Error("User is required");
  }

  return user.name;
}

try {
  const name = getUserName(null);
  console.log(name);
} catch (error) {
  console.error("Operation failed:", error.message);
}
```

Exceptions are useful when an operation cannot continue normally and the caller must handle or propagate the failure.

### 🖆 Try, Catch, and Finally

* `try`: Contains code that may throw an exception.
* `catch`: Handles an exception thrown from the associated `try` block.
* `finally`: Executes after the try/catch processing, whether an exception occurred or not.

```javascript
let connection;

try {
  connection = await openConnection();

  await performDatabaseOperation(connection);
} catch (error) {
  logger.error("Database operation failed", { error });
  throw error;
} finally {
  await connection?.close();
}
```

The `finally` block is commonly used for cleanup, such as releasing resources.

Be careful when cleanup operations can also fail. A cleanup failure should not unintentionally hide the original error.

### 🖆 Avoid Overusing Exceptions

Exceptions are not a replacement for ordinary control flow.

Avoid throwing exceptions for routine situations such as:

* Checking whether a user exists.
* Detecting an empty search result.
* Validating a normal form submission.
* Checking whether an optional configuration value exists.

Use ordinary conditions or explicit result types when they communicate the expected outcome more clearly.

# 🗁 Return Values and Result Objects

Not every unsuccessful operation requires an exception.

A function can return an explicit result that represents either success or failure.

JavaScript example:

```javascript
function divide(a, b) {
  if (b === 0) {
    return {
      success: false,
      error: {
        code: "DIVISION_BY_ZERO",
        message: "Cannot divide by zero"
      }
    };
  }

  return {
    success: true,
    data: a / b
  };
}

const result = divide(10, 0);

if (!result.success) {
  console.error(result.error.message);
} else {
  console.log(result.data);
}
```

Result objects make expected failure conditions explicit.

### 🖆 Exceptions vs Result Objects

| Situation | Suitable approach |
|---|---|
| Invalid user input | Validation result |
| Search returns no records | Normal return value |
| Database connection unexpectedly fails | Exception or infrastructure error result |
| File is optional and missing | Explicit absence result |
| Internal invariant is violated | Exception |
| Payment is declined | Domain result |
| Unexpected programming defect | Exception |

The right approach depends on language conventions, application architecture, and whether the failure is expected.

# 🗁 Custom Exceptions

Custom exceptions represent specific failure conditions using meaningful types.

They help callers distinguish between different kinds of errors without relying entirely on message text.

JavaScript example:

```javascript
class ApplicationError extends Error {
  constructor(message, options = {}) {
    super(message, options);

    this.name = this.constructor.name;
    this.code = options.code ?? "APPLICATION_ERROR";
    this.statusCode = options.statusCode ?? 500;
  }
}

class UserNotFoundError extends ApplicationError {
  constructor(userId) {
    super(`User with ID ${userId} was not found`, {
      code: "USER_NOT_FOUND",
      statusCode: 404
    });

    this.userId = userId;
  }
}

function getUser(userId) {
  const user = null;

  if (!user) {
    throw new UserNotFoundError(userId);
  }

  return user;
}

try {
  getUser(42);
} catch (error) {
  if (error instanceof UserNotFoundError) {
    console.error(error.code);
  } else {
    throw error;
  }
}
```

Custom exceptions should represent meaningful categories of failure. Avoid creating a separate exception class for every minor variation without a clear benefit.

# 🗁 Error Messages

An error message should communicate what failed and, when useful, what the caller can do next.

A useful error message should be:

* Clear and specific.
* Accurate.
* Actionable when possible.
* Free of unnecessary implementation details.
* Safe to expose to its intended audience.

Bad:

```text
Something went wrong.
```

Better:

```text
Unable to update the profile because the email address is already registered.
```

For developers, diagnostic information may include:

* Error type.
* Error code.
* Operation name.
* Relevant resource identifier.
* Original error cause.
* Request or correlation ID.

Do not put passwords, authentication tokens, private keys, or other secrets into error messages.

# 🗁 Error Propagation

Error propagation means allowing a failure to move through application layers until a layer can handle it appropriately.

Consider a typical architecture:

```mermaid
flowchart TD
    A["HTTP Controller"] --> B["Application Service"]
    B --> C["Repository"]
    C --> D["Database"]
    D -->|Failure| C
    C -->|Propagate or translate| B
    B -->|Propagate or handle| A
    A --> E["HTTP Error Response"]
```

A repository should not normally decide which HTTP status code to return. That is the responsibility of the API boundary.

Similarly, a controller should not need to understand every low-level database error.

### 🖆 Re-throwing Errors

Sometimes a layer needs to perform local cleanup or logging before allowing the error to continue upward.

```javascript
async function createOrder(order) {
  try {
    return await orderRepository.save(order);
  } catch (error) {
    logger.error("Order persistence failed", {
      orderId: order.id,
      error
    });

    throw error;
  }
}
```

Avoid logging the same exception at every layer. This creates duplicate records and makes incident investigation harder.

Log at the layer that has the most useful context, while allowing higher layers to handle the failure.

# 🗁 Error Handling in Asynchronous Code

Asynchronous operations introduce additional failure-handling requirements.

### 🖆 Promises

Use `.catch()` to handle rejected promises.

```javascript
fetch("/api/users")
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then(users => {
    console.log(users);
  })
  .catch(error => {
    console.error("Unable to retrieve users:", error);
  });
```

### 🖆 Async and Await

With `async` and `await`, use `try/catch` around operations that may reject.

```javascript
async function loadUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    logger.error("User loading failed", { error });
    throw error;
  }
}
```

### 🖆 Avoid Unhandled Promise Rejections

Every asynchronous operation should have a deliberate failure strategy.

Bad:

```javascript
async function processPayment() {
  chargeCustomer();
}
```

Better:

```javascript
async function processPayment() {
  try {
    await chargeCustomer();
  } catch (error) {
    logger.error("Payment processing failed", { error });
    throw error;
  }
}
```

If a background operation is intentionally started without awaiting it, attach an explicit rejection handler and ensure its lifecycle is managed.

# 🗁 Error Handling in API Applications

APIs should translate internal failures into consistent, safe HTTP responses.

Example error response:

```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "The requested user could not be found",
    "requestId": "req-7f3a91"
  }
}
```

Common HTTP status codes include:

| Status | Meaning | Typical use |
|---|---|---|
| 400 | Bad Request | Malformed request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Resource state conflict |
| 422 | Unprocessable Content | Validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected application failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Temporary service unavailability |
| 504 | Gateway Timeout | Upstream request timeout |

The response should expose only information appropriate for the client. Detailed stack traces and internal infrastructure information belong in protected logs.

### 🖆 Express Error Middleware

Express applications can centralize error responses using error-handling middleware.

```javascript
function errorHandler(error, req, res, next) {
  logger.error("Request failed", {
    error,
    requestId: req.id
  });

  if (res.headersSent) {
    return next(error);
  }

  const statusCode = error.statusCode ?? 500;

  res.status(statusCode).json({
    success: false,
    error: {
      code: error.code ?? "INTERNAL_SERVER_ERROR",
      message: statusCode >= 500
        ? "An unexpected error occurred"
        : error.message,
      requestId: req.id
    }
  });
}
```

Register error middleware after application routes:

```javascript
app.use("/api/users", userRoutes);

app.use(errorHandler);
```

In Express 5, rejected promises returned by route handlers are automatically forwarded to error middleware. In Express 4, asynchronous handlers generally need explicit forwarding or an appropriate wrapper.

# 🗁 Error Logging

Logging records information about failures so developers and operators can investigate them.

A useful error log might contain:

```javascript
logger.error("Payment authorization failed", {
  errorCode: "PAYMENT_AUTHORIZATION_FAILED",
  orderId: order.id,
  userId: order.userId,
  provider: "payment-gateway",
  requestId: requestId,
  timestamp: new Date().toISOString()
});
```

### 🖆 Log Levels

| Level | Purpose | Example |
|---|---|---|
| DEBUG | Detailed development diagnostics | Internal processing values |
| INFO | Normal application events | User registration completed |
| WARN | Unexpected but recoverable condition | Retry attempt scheduled |
| ERROR | Operation failed | Database transaction failed |
| FATAL | Critical application failure | Required service cannot initialize |

Use log levels consistently. Do not classify every unsuccessful user request as a system error.

### 🖆 Structured Logging

Prefer structured log data over unstructured text.

Structured logs make it easier to:

* Filter by error code.
* Search by request ID.
* Group failures by service.
* Identify repeated failure patterns.
* Build dashboards and alerts.

### 🖆 Avoid Sensitive Information

Never log:

* Plain-text passwords.
* Access tokens.
* Session identifiers.
* Private keys.
* Payment card security codes.
* Unnecessary personal information.

Apply appropriate access controls, retention policies, and data redaction.

# 🗁 Resource Cleanup and Recovery

Failures can leave resources open or application state partially modified.

Resources that may require cleanup include:

* Database connections.
* File handles.
* Network sockets.
* Locks.
* Temporary files.
* Streams.
* Transactions.

Use `finally`, language-specific resource-management constructs, or well-defined lifecycle management to release resources.

### 🖆 Database Transactions

A transaction ensures that a group of database operations is committed together or rolled back when the operation fails.

```javascript
async function transferFunds(fromAccount, toAccount, amount) {
  const transaction = await database.beginTransaction();

  try {
    await debitAccount(fromAccount, amount, transaction);
    await creditAccount(toAccount, amount, transaction);

    await transaction.commit();
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
}
```

The exact transaction API depends on the database library. Production implementations should also account for rollback failures and connection cleanup.

### 🖆 Compensation and Distributed Operations

A distributed workflow may involve several independent services that cannot participate in one atomic database transaction.

For example:

1. Reserve inventory.
2. Authorize payment.
3. Arrange shipment.

If shipment arrangement fails after payment authorization, the application may need a compensating action such as releasing the payment authorization.

This approach is commonly associated with the Saga pattern.

```mermaid
flowchart TD
    A["Start order workflow"] --> B["Reserve inventory"]
    B --> C["Authorize payment"]
    C --> D["Arrange shipment"]
    D --> E["Complete order"]
    D -->|Failure| F["Release payment authorization"]
    F --> G["Release inventory"]
    G --> H["Mark order as failed"]
```

Compensating actions are business operations, not necessarily exact technical rollbacks. They must be designed with idempotency and failure recovery in mind.

# 🗁 Retry and Timeout Strategies

Some failures are temporary. Retrying may be appropriate when an operation is safe to repeat.

Examples:

* Temporary network interruptions.
* Rate-limited external APIs.
* Short-lived service unavailability.
* Transient database connection failures.

### 🖆 Exponential Backoff

Exponential backoff increases the delay between retry attempts.

A simplified formula is:

$$
delay = min(maxDelay,\ baseDelay \times 2^{attempt})
$$

Random jitter can be added to avoid many clients retrying simultaneously.

```javascript
async function retry(operation, maxAttempts = 4) {
  let lastError;

  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === maxAttempts - 1) {
        break;
      }

      const baseDelay = 500 * 2 ** attempt;
      const jitter = Math.random() * 200;

      await new Promise(resolve =>
        setTimeout(resolve, baseDelay + jitter)
      );
    }
  }

  throw lastError;
}
```

This is a simplified example. A production retry policy should classify retryable errors, enforce an overall deadline, and respect cancellation.

### 🖆 When Not to Retry

Do not automatically retry every failure.

Avoid retrying:

* Invalid input.
* Authentication failures.
* Authorization failures.
* Permanent business-rule violations.
* Operations that may cause duplicate side effects without idempotency protection.

For operations such as payment creation, use idempotency keys or equivalent safeguards before retrying.

### 🖆 Timeouts

Every operation involving an external dependency should have a suitable timeout.

Without timeouts, a request may remain pending indefinitely and consume resources.

Timeouts should be designed together with retry limits and an overall request deadline.

# 🗁 Common Error-Handling Anti-Patterns

### 🖆 Empty Catch Blocks

```javascript
try {
  await performOperation();
} catch (error) {}
```

Problem: Failures disappear without explanation.

Improvement: Handle the failure, record it, or propagate it.

### 🖆 Catching Everything

```javascript
try {
  await performOperation();
} catch (error) {
  return null;
}
```

Problem: Different failures become indistinguishable.

Improvement: Catch only errors that the current layer can handle meaningfully.

### 🖆 Exposing Internal Errors

```javascript
res.status(500).json({
  error: error.stack
});
```

Problem: Stack traces can reveal implementation details and sensitive information.

Improvement: Return a safe public message and retain diagnostics in protected logs.

### 🖆 Using Generic Errors Everywhere

```javascript
throw new Error("Failed");
```

Problem: Callers cannot reliably distinguish failure categories.

Improvement: Use meaningful error types and stable error codes.

### 🖆 Swallowing Errors During Cleanup

```javascript
try {
  await saveData();
} finally {
  await closeConnection();
}
```

Problem: If both saving and cleanup fail, the cleanup error may obscure the original failure.

Improvement: Design cleanup logic to preserve the primary error and record secondary failures.

### 🖆 Logging and Continuing with Invalid State

Problem: Recording an error does not make it safe to continue.

Improvement: Stop the affected operation or restore a valid state before continuing.

### 🖆 Retrying Without Limits

Problem: Infinite retries can exhaust resources and amplify an outage.

Improvement: Use bounded retries, backoff, jitter, and deadlines.

# 🗁 Error Handling Across Languages

Different languages provide different mechanisms for representing and managing failures.

| Language | Common mechanisms |
|---|---|
| JavaScript | `try/catch`, `throw`, Promise rejection |
| TypeScript | JavaScript exceptions, discriminated unions, result types |
| Python | `try/except/finally`, custom exceptions |
| Java | Checked and unchecked exceptions, `try-with-resources` |
| PHP | `try/catch/finally`, `Throwable`, custom exceptions |
| Go | Explicit `error` return values and error wrapping |
| Rust | `Result<T, E>`, `Option<T>`, `?` operator |

The syntax differs, but the underlying principles remain similar: make failure states explicit, preserve diagnostic context, clean up resources, and handle errors at the correct boundary.

# 🗁 Error Handling Best Practices Checklist

* [ ] Distinguish expected failures from unexpected failures.
* [ ] Validate input at appropriate boundaries.
* [ ] Use meaningful error types and stable error codes.
* [ ] Catch exceptions only when the current layer can handle them.
* [ ] Never silently ignore important errors.
* [ ] Preserve original error causes when translating exceptions.
* [ ] Avoid exposing stack traces and internal details to clients.
* [ ] Use consistent API error response structures.
* [ ] Include useful context in structured logs.
* [ ] Redact sensitive information from logs.
* [ ] Release resources reliably.
* [ ] Roll back incomplete database transactions.
* [ ] Use bounded retries for retryable failures.
* [ ] Configure timeouts for external operations.
* [ ] Protect retryable side effects with idempotency mechanisms.
* [ ] Test both successful and unsuccessful execution paths.
* [ ] Monitor recurring failures in production.

# 🗁 Practical Exercise

Build an error-handling layer for a user-management API.

**Requirements**

Create the following operations:

* Register a user.
* Retrieve a user by ID.
* Update a user's email address.
* Delete a user.

Implement these failure conditions:

* Invalid user input.
* Duplicate email address.
* User not found.
* Database connection failure.
* Unexpected internal exception.

**Implementation tasks**

1. Create a base application error class.
2. Create custom errors for validation, duplicate email, and missing users.
3. Implement service functions that throw or return appropriate failures.
4. Add centralized API error middleware.
5. Return consistent JSON error responses.
6. Log errors with request IDs and useful diagnostic context.
7. Ensure internal stack traces are not exposed to API clients.
8. Write tests for each failure condition.
9. Verify that resources and transactions are cleaned up after failures.

**Suggested project structure**

```text
src/
├── errors/
│   ├── application-error.js
│   ├── validation-error.js
│   ├── duplicate-email-error.js
│   └── user-not-found-error.js
├── middleware/
│   └── error-handler.js
├── services/
│   └── user-service.js
├── repositories/
│   └── user-repository.js
└── routes/
    └── user-routes.js

tests/
├── user-service.test.js
└── error-handler.test.js
```

# 🗁 Knowledge Check

1. What is the difference between an expected failure and an unexpected error?
2. When should an application use exceptions instead of result objects?
3. Why should an error handler preserve the original error cause?
4. What is the responsibility of centralized API error middleware?
5. Why should stack traces not be returned to ordinary API clients?
6. What is the purpose of structured error logging?
7. Why is resource cleanup important when an operation fails?
8. What is exponential backoff?
9. Why can retrying a payment operation create problems?
10. What is the difference between handling an error and merely logging it?

# 🗁 Key Takeaways

* Error handling is a fundamental part of reliable software design.
* Expected failures should be represented explicitly and consistently.
* Exceptions are appropriate for exceptional conditions, not every unsuccessful outcome.
* Custom error types make failure handling more precise.
* Errors should be handled at the layer with sufficient context and responsibility.
* Original diagnostic information should be preserved.
* API responses must communicate failures without exposing sensitive internals.
* Logging, cleanup, transactions, timeouts, and retry strategies are essential parts of robust error management.
* Good error handling makes software easier to debug, maintain, secure, and operate.
