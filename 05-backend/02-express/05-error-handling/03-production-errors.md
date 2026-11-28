# Express.js Production Error Handling

Production error handling focuses on managing application failures safely, consistently, and efficiently in real-world environments.

During development, displaying detailed error information is useful for debugging. In production, exposing internal implementation details can create security vulnerabilities and make applications harder to maintain.

A production-ready Express.js application should distinguish expected operational failures from unexpected programming errors, log useful diagnostic information, return safe HTTP responses, and recover gracefully whenever possible.

# 🗁 Development vs Production Error Handling

Development and production environments have different error-handling requirements.

| Area | Development | Production |
| --- | --- | --- |
| Error messages | Detailed | Safe and controlled |
| Stack traces | Visible | Hidden from clients |
| Logging | Console output | Structured logging |
| Debugging | Interactive | Logs and monitoring |
| Error responses | Detailed diagnostics | Consistent API format |
| Recovery | Developer intervention | Controlled recovery |

Example development response:

```json
{
  "success": false,
  "message": "Database connection failed",
  "stack": "Error: Database connection failed..."
}
```

A production response should avoid exposing internal details:

```json
{
  "success": false,
  "message": "Internal Server Error"
}
```

Detailed information should remain in server-side logs.

# 🗁 Operational Errors vs Programming Errors

A production application should distinguish between operational errors and programming errors.

# 🗁 Operational Errors

Operational errors are expected failures that occur during normal application operation.

Examples:

* Invalid user input.
* Authentication failure.
* Resource not found.
* Duplicate email address.
* Database temporarily unavailable.
* External API timeout.
* File not found.
* Rate limit exceeded.

These errors do not necessarily indicate a defect in the application code.

Example:

```javascript
import { AppError } from "./errors/AppError.js";

if (!user) {
  throw new AppError("User not found", 404);
}
```

An operational error can usually be handled by returning an appropriate response while keeping the application running.

# 🗁 Programming Errors

Programming errors occur because of defects or incorrect assumptions in application code.

Examples:

* Accessing a property on `undefined`.
* Calling a nonexistent function.
* Incorrect business logic.
* Unexpected data types.
* Invalid application state.
* Incorrectly implemented asynchronous operations.

Example:

```javascript
const user = undefined;

console.log(user.name);
```

This produces a `TypeError`.

Programming errors should be investigated and fixed rather than treated as normal application conditions.

For an unexpected error that may leave application state uncertain, a process supervisor and controlled restart strategy are preferable to blindly continuing execution.

# 🗁 Designing a Production Error Class

A custom error class can provide consistent information for application errors.

```javascript
export class AppError extends Error {
  constructor(
    message,
    statusCode,
    options = {}
  ) {
    super(message, options);

    this.name = "AppError";
    this.statusCode = statusCode;
    this.status = statusCode >= 500
      ? "error"
      : "fail";

    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

Example:

```javascript
throw new AppError(
  "Email address already exists",
  409
);
```

The optional `options` argument allows the original error to be attached through the standard `cause` property.

Example:

```javascript
try {
  await createUser(userData);
} catch (error) {
  throw new AppError(
    "Unable to create user",
    500,
    { cause: error }
  );
}
```

This preserves the original error for internal diagnostics without requiring the original database message to be exposed to clients.

# 🗁 Centralized Production Error Handler

A production error handler should perform several responsibilities:

* Determine the correct HTTP status.
* Distinguish operational errors from unexpected errors.
* Generate a safe response.
* Log diagnostic information.
* Include a request identifier when available.
* Avoid leaking internal implementation details.
* Delegate errors when response headers have already been sent.

Example:

```javascript
import { randomUUID } from "node:crypto";

export function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode =
    Number.isInteger(err.statusCode) &&
    err.statusCode >= 400 &&
    err.statusCode <= 599
      ? err.statusCode
      : 500;

  const isOperational = err.isOperational === true;

  const message = isOperational
    ? err.message
    : "Internal Server Error";

  const requestId = req.id || randomUUID();

  console.error({
    requestId,
    method: req.method,
    path: req.originalUrl,
    statusCode,
    errorName: err.name,
    message: err.message,
    stack: err.stack,
  });

  res.status(statusCode).json({
    success: false,
    message,
    requestId,
  });
}
```

This example uses a generated request identifier when the request does not already have one.

In a production application, a dedicated request-ID middleware should generally assign the identifier once at the beginning of the request lifecycle.

# 🗁 Avoiding Sensitive Error Information

Never expose sensitive internal information in production API responses.

Information that should generally remain private includes:

* Database connection strings.
* Database query details.
* Filesystem paths.
* Internal server directory structures.
* Stack traces.
* API keys.
* Access tokens.
* Session identifiers.
* Internal service addresses.
* Framework implementation details.

Bad response:

```javascript
res.status(500).json({
  message: error.message,
  stack: error.stack,
});
```

Better response:

```javascript
res.status(500).json({
  success: false,
  message: "Internal Server Error",
});
```

Detailed error information belongs in protected server-side logs.

# 🗁 Using Environment Variables

Application behavior should depend on the environment.

For example, development may allow detailed diagnostic responses, while production should return safe messages.

```javascript
const isProduction = process.env.NODE_ENV === "production";
```

An error handler can use this configuration:

```javascript
export function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  const response = {
    success: false,
    message: err.isOperational
      ? err.message
      : "Internal Server Error",
  };

  if (!isProduction) {
    response.debug = {
      error: err.message,
      stack: err.stack,
    };
  }

  res.status(statusCode).json(response);
}
```

The application should define `NODE_ENV` through its deployment configuration.

Example:

```bash
NODE_ENV=production
```

Even in development, avoid returning secrets or sensitive configuration values.

# 🗁 Structured Error Logging

Production applications need useful logs for troubleshooting and monitoring.

A log entry should ideally contain:

* Timestamp.
* Log level.
* Error message.
* Error name.
* HTTP status code.
* Request method.
* Request path.
* Request identifier.
* Stack trace.
* Relevant application context.

Example structured log:

```javascript
console.error({
  level: "error",
  timestamp: new Date().toISOString(),
  requestId: req.id,
  method: req.method,
  path: req.originalUrl,
  statusCode: 500,
  message: err.message,
  stack: err.stack,
});
```

For production systems, use a structured logging library such as Pino or Winston.

Structured logs are easier to search, filter, aggregate, and analyze than unstructured console messages.

Never log passwords, access tokens, session secrets, or unnecessary personal information.

# 🗁 Request ID and Error Correlation

A request identifier helps connect an HTTP request with its associated logs and errors.

Consider a request that passes through:

```text
Client
  |
  v
Express Application
  |
  v
Authentication Middleware
  |
  v
Controller
  |
  v
Service
  |
  v
Database
```

If the request fails inside the database operation, the request identifier can connect the error log with the original HTTP request.

Example request-ID middleware:

```javascript
import { randomUUID } from "node:crypto";

export function requestId(req, res, next) {
  req.id = randomUUID();

  res.setHeader("X-Request-ID", req.id);

  next();
}
```

Register it early:

```javascript
app.use(requestId);
```

The error handler can then include the same identifier in its response and logs.

For distributed applications, propagate trace and correlation identifiers between services rather than generating unrelated identifiers at every boundary.

# 🗁 Handling Database Failures

Database failures require careful classification.

Examples include:

* Connection refused.
* Connection timeout.
* Authentication failure.
* Constraint violation.
* Query syntax error.
* Transaction failure.
* Connection pool exhaustion.

Expected database errors can be translated into application errors.

```javascript
try {
  const user = await User.create(userData);

  return user;
} catch (error) {
  if (error.code === "DUPLICATE_EMAIL") {
    throw new AppError(
      "Email address already exists",
      409,
      { cause: error }
    );
  }

  throw error;
}
```

The error code shown here is illustrative. Actual codes depend on the database engine and driver.

Do not automatically translate every database error into a client error. Connection failures and unexpected database problems should generally remain server-side errors.

# 🗁 Handling External Service Failures

Applications often depend on third-party services.

For example:

* Payment gateways.
* Email providers.
* Cloud storage.
* Authentication providers.
* External APIs.

These dependencies may become unavailable or return unexpected responses.

A production application should consider:

* Request timeouts.
* Retry policies.
* Exponential backoff.
* Circuit breakers.
* Fallback behavior.
* Dependency health monitoring.

Example:

```javascript
async function getExternalData() {
  try {
    const response = await fetch(
      "https://api.example.com/data",
      {
        signal: AbortSignal.timeout(5000),
      }
    );

    if (!response.ok) {
      throw new Error(
        `External API returned ${response.status}`
      );
    }

    return await response.json();
  } catch (error) {
    throw new AppError(
      "External service is unavailable",
      502,
      { cause: error }
    );
  }
}
```

A timeout or connection failure may require different handling from an upstream service returning an invalid response.

The example uses `502` as a gateway-style response for an upstream failure. The appropriate status depends on the application's role and the actual failure.

Avoid unlimited automatic retries because they can amplify outages and overload failing services.

# 🗁 Handling Uncaught Exceptions

An uncaught exception occurs when JavaScript throws an error that is not handled by the relevant execution flow.

Example:

```javascript
setTimeout(() => {
  throw new Error("Unexpected failure");
}, 1000);
```

This error is not automatically passed to Express error middleware because it occurs outside the route handler's synchronous execution flow.

An Express error handler cannot safely recover from every uncaught exception.

Node.js provides a process-level event:

```javascript
process.on("uncaughtException", (error) => {
  console.error("Uncaught exception:", error);

  process.exit(1);
});
```

This is a last-resort process-level mechanism, not a replacement for normal error handling.

After an uncaught exception, the process may be in an inconsistent state. A controlled shutdown and restart are generally safer than continuing to serve requests.

Use a process supervisor or deployment platform to restart the application.

# 🗁 Handling Unhandled Promise Rejections

An unhandled Promise rejection occurs when a Promise rejects without an appropriate rejection handler.

Example:

```javascript
Promise.reject(
  new Error("Unhandled rejection")
);
```

Node.js provides an `unhandledRejection` process event:

```javascript
process.on("unhandledRejection", (reason) => {
  console.error("Unhandled rejection:", reason);

  process.exit(1);
});
```

This is a process-level diagnostic and shutdown mechanism.

Do not rely on this event to handle ordinary Express route failures. Route handlers and application services should handle or forward their own asynchronous errors.

# 🗁 Graceful Shutdown After Fatal Errors

When an unexpected fatal error occurs, the application should stop accepting new requests and shut down in a controlled manner.

A graceful shutdown may involve:

* Marking the application as unavailable.
* Stopping the HTTP server from accepting new connections.
* Allowing in-flight requests to finish within a deadline.
* Closing database connections.
* Closing message consumers and other resources.
* Exiting the process.
* Allowing the process supervisor to restart it.

A simplified example:

```javascript
const server = app.listen(3000);

let shuttingDown = false;

function shutdown(error) {
  if (shuttingDown) {
    return;
  }

  shuttingDown = true;

  if (error) {
    console.error("Fatal application error:", error);
  }

  server.close(() => {
    process.exit(error ? 1 : 0);
  });

  setTimeout(() => {
    process.exit(1);
  }, 10000).unref();
}

process.on("uncaughtException", (error) => {
  shutdown(error);
});

process.on("unhandledRejection", (reason) => {
  shutdown(reason);
});
```

This is a simplified illustration. A complete implementation should also close database pools, queues, telemetry exporters, and other application resources.

The timeout acts as a final deadline so shutdown does not wait indefinitely.

# 🗁 Error Monitoring and Alerting

Logging records application events, while monitoring and alerting help identify operational problems.

Production systems should monitor:

* HTTP `5xx` error rates.
* Request latency.
* Database connection failures.
* External service failures.
* Unhandled exceptions.
* Unhandled Promise rejections.
* Memory consumption.
* CPU usage.
* Process restarts.
* Queue processing failures.

Common monitoring and error-tracking tools include:

* Sentry.
* OpenTelemetry.
* Prometheus.
* Grafana.
* Datadog.

A monitoring system can notify developers when an error rate exceeds an established threshold.

For example, a sudden increase in `500` responses may indicate a database outage or a faulty deployment.

# 🗁 Error Handling Security

Error handling is part of application security.

Poorly designed error responses can reveal information that attackers may use to understand the application.

Follow these practices:

* Never expose stack traces in production responses.
* Never return database credentials or connection strings.
* Avoid exposing internal file paths.
* Do not return raw SQL errors.
* Do not log passwords or authentication tokens.
* Validate error status codes before using them.
* Avoid trusting arbitrary client-provided error messages.
* Keep logs protected with appropriate access controls.
* Avoid returning sensitive data in validation errors.
* Use consistent response formats.

A useful principle is to expose enough information for the client to understand what happened without exposing how the server is implemented.

# 🗁 Complete Production Error-Handling Architecture

A production-oriented Express application can organize error handling as follows:

```text
src/
├── config/
│   └── environment.js
├── errors/
│   └── AppError.js
├── middleware/
│   ├── requestId.js
│   ├── notFound.js
│   └── errorHandler.js
├── routes/
│   └── userRoutes.js
├── services/
│   └── userService.js
├── utils/
│   └── logger.js
├── app.js
└── server.js
```

Responsibilities:

| Component | Responsibility |
| --- | --- |
| `AppError.js` | Defines application errors |
| `requestId.js` | Assigns request identifiers |
| `notFound.js` | Handles unmatched routes |
| `errorHandler.js` | Produces safe error responses |
| `logger.js` | Records structured logs |
| `userService.js` | Handles business operations |
| `app.js` | Configures Express middleware and routes |
| `server.js` | Starts and manages the HTTP server |

This separation keeps application logic independent from HTTP error-response formatting.

# 🗁 Common Production Mistakes

* Returning detailed stack traces to clients.
* Treating every error as an expected operational failure.
* Continuing execution after an uncaught exception without evaluating process safety.
* Ignoring rejected Promises.
* Retrying failed external operations indefinitely.
* Logging sensitive information.
* Returning incorrect HTTP status codes.
* Restarting the process without closing resources.
* Using `process.on("uncaughtException")` as a substitute for route-level error handling.
* Relying only on console output without centralized log collection.
* Failing to correlate application errors with incoming requests.

# 🗁 Production Error-Handling Checklist

* [ ] Use a centralized error-handling middleware.
* [ ] Create a consistent application error class.
* [ ] Distinguish operational errors from programming errors.
* [ ] Return safe and consistent HTTP responses.
* [ ] Hide stack traces and internal details in production.
* [ ] Log errors with useful request context.
* [ ] Use request identifiers or distributed trace identifiers.
* [ ] Handle database and external service failures.
* [ ] Configure timeouts and appropriate retry policies.
* [ ] Handle uncaught exceptions and unhandled rejections as fatal process events.
* [ ] Implement graceful shutdown.
* [ ] Configure process supervision and restart policies.
* [ ] Monitor application error rates.
* [ ] Protect logs and sensitive information.
* [ ] Test error-handling behavior before deployment.

# 🗁 Key Takeaways

* Production error handling prioritizes reliability, security, and observability.
* Operational errors are expected failures; programming errors indicate defects.
* Custom error classes provide consistent application-level error information.
* Production responses should never expose internal stack traces or sensitive details.
* Structured logging and request identifiers improve troubleshooting.
* External dependencies require timeouts, controlled retries, and appropriate failure handling.
* Uncaught exceptions and unhandled rejections require process-level recovery strategies.
* Graceful shutdown helps prevent resource leaks and interrupted operations.
* Monitoring and alerting help detect failures before they become larger incidents.

A reliable production error-handling strategy combines centralized Express middleware, structured logging, safe API responses, process supervision, and monitoring.
