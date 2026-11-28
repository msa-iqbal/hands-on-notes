# Express.js Production Logging

Logging is an essential part of building, operating, and maintaining production Express.js applications.

Logs provide a record of application activity, errors, security events, and system behavior. They help developers understand what happened, identify failures, investigate incidents, and monitor application health.

In production environments, logging becomes especially important because developers cannot continuously inspect application execution or rely on interactive debugging.

A well-designed logging system should produce structured, meaningful, searchable, and secure log records.

# 🗁 What Is Logging?

Logging is the process of recording information about application execution and system events.

An Express.js application may generate logs for:

* Incoming HTTP requests.
* HTTP responses.
* Authentication events.
* Authorization failures.
* Application errors.
* Database operations.
* External API requests.
* Background jobs.
* Application startup and shutdown.
* Performance measurements.

Example:

```javascript
console.log("Server started on port 3000");
```

This records a basic application event.

A more useful production log includes additional context:

```javascript
console.info({
  level: "info",
  message: "Server started",
  port: 3000,
  timestamp: new Date().toISOString(),
});
```

Structured information makes logs easier to analyze.

# 🗁 Why Logging Matters

Logging provides several operational benefits:

* **Debugging:** Identify the cause of application failures.
* **Monitoring:** Observe application behavior.
* **Troubleshooting:** Investigate unexpected conditions.
* **Security:** Record suspicious activities.
* **Performance analysis:** Identify slow operations.
* **Auditing:** Maintain records of important events.
* **Incident response:** Reconstruct application activity.
* **Operational visibility:** Understand what happens in production.

Logging is a fundamental part of observability, alongside metrics and distributed tracing.

# 🗁 Log Levels

Log levels indicate the importance and severity of an event.

Common logging levels include:

| Level | Purpose |
| --- | --- |
| `fatal` | Application cannot continue operating |
| `error` | An operation failed |
| `warn` | Something unexpected requires attention |
| `info` | Important application events |
| `http` | HTTP request and response activity |
| `debug` | Detailed diagnostic information |
| `trace` | Very detailed execution information |

Not every logging library uses exactly the same levels.

For example, Pino uses standard levels such as `fatal`, `error`, `warn`, `info`, `debug`, and `trace`.

Example:

```javascript
console.error("Database connection failed");

console.warn("API rate limit approaching");

console.info("User registered successfully");

console.debug("Processing request parameters");
```

The native console API does not provide a complete production logging system. A dedicated logging library offers more consistent level filtering, structured output, and additional configuration.

# 🗁 Console Logging

Node.js provides a built-in console API.

Common methods:

```javascript
console.log("General message");

console.info("Informational message");

console.warn("Warning message");

console.error("Error message");

console.debug("Debug message");
```

Console logging is useful during development and can also be used in production when output is collected and managed appropriately.

However, large applications benefit from dedicated logging libraries because they provide:

* Structured logging.
* Log levels.
* Formatting.
* Redaction.
* Multiple output destinations.
* Consistent timestamps.
* Better integration with log aggregation systems.

# 🗁 Structured Logging

Structured logging records information in a predictable format, usually JSON.

Unstructured log:

```text
User 42 logged in successfully
```

Structured log:

```json
{
  "level": "info",
  "message": "User logged in",
  "userId": "42",
  "timestamp": "2026-11-21T08:00:00.000Z"
}
```

Structured logs make it easier to:

* Search by individual fields.
* Filter events.
* Group related records.
* Aggregate information.
* Build dashboards.
* Connect logs to monitoring systems.

For production applications, JSON logging is a common choice.

# 🗁 Installing a Logging Library

Two popular Node.js logging libraries are:

* Pino.
* Winston.

Pino is designed for high-performance structured logging.

Winston provides flexible transports and formatting options.

This documentation uses Pino for the primary examples.

Install Pino:

```bash
npm install pino
```

Install Pino's Express HTTP integration:

```bash
npm install pino-http
```

# 🗁 Configuring Pino

Create a logger:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info",
});

export default logger;
```

This configuration:

* Creates a Pino logger.
* Reads the log level from an environment variable.
* Defaults to `info`.
* Produces structured JSON logs.

Example usage:

```javascript
import logger from "./logger.js";

logger.info("Application started");

logger.warn("Cache is unavailable");

logger.error("Database connection failed");
```

You can also attach structured context:

```javascript
logger.info(
  {
    userId: "42",
    action: "login",
  },
  "User logged in"
);
```

The resulting log contains both the message and its associated fields.

# 🗁 Understanding Log Levels in Pino

Pino supports configurable minimum log levels.

Example:

```javascript
const logger = pino({
  level: "info",
});
```

With this configuration:

* `fatal` is recorded.
* `error` is recorded.
* `warn` is recorded.
* `info` is recorded.
* `debug` is filtered out.
* `trace` is filtered out.

Change the level using an environment variable:

```env
LOG_LEVEL=debug
```

This allows developers to adjust logging verbosity without modifying application source code.

Avoid enabling excessively verbose logging in production unless it is necessary and controlled.

# 🗁 Logging HTTP Requests with Pino HTTP

HTTP request logging records information about incoming requests and outgoing responses.

Pino HTTP provides middleware for Express.

Example:

```javascript
import express from "express";
import pinoHttp from "pino-http";
import logger from "./logger.js";

const app = express();

app.use(
  pinoHttp({
    logger,
  })
);

app.get("/", (req, res) => {
  res.json({
    message: "Hello World",
  });
});

app.listen(3000);
```

The middleware automatically records HTTP request and response information.

Depending on configuration, useful fields include:

* HTTP method.
* Request URL.
* Status code.
* Response time.
* Request identifier.
* Remote address.

This provides visibility into HTTP traffic without manually logging every request.

# 🗁 Customizing HTTP Request Logs

Pino HTTP supports custom log behavior.

Example:

```javascript
app.use(
  pinoHttp({
    logger,

    customLogLevel(req, res, error) {
      if (error || res.statusCode >= 500) {
        return "error";
      }

      if (res.statusCode >= 400) {
        return "warn";
      }

      return "info";
    },

    customSuccessMessage(req, res) {
      return `${req.method} ${req.url} completed`;
    },
  })
);
```

This configuration assigns log levels according to the response status.

A possible policy:

| Response | Log level |
| --- | --- |
| `2xx` | `info` |
| `3xx` | `info` |
| `4xx` | `warn` |
| `5xx` | `error` |

The exact policy depends on the application's requirements.

Not every client error needs to be treated as a warning. For example, an expected validation failure may be routine.

# 🗁 Request IDs and Correlation IDs

A request ID identifies an individual HTTP request.

It allows developers to connect the request with related log entries.

Example:

```javascript
app.use(
  pinoHttp({
    logger,
    genReqId(req, res) {
      return crypto.randomUUID();
    },
  })
);
```

Import the required function:

```javascript
import { randomUUID } from "node:crypto";
```

Then use it directly:

```javascript
app.use(
  pinoHttp({
    logger,
    genReqId(req, res) {
      return randomUUID();
    },
  })
);
```

The generated request identifier can be used in application logs and returned through an HTTP response header.

For distributed systems, correlation IDs or trace IDs help connect requests across multiple services.

Do not blindly trust arbitrary client-provided request IDs. Validate them or generate a new identifier at a trusted application boundary.

# 🗁 Logging Errors

Errors should be logged with useful diagnostic information.

Example:

```javascript
try {
  await createUser(userData);
} catch (error) {
  logger.error(
    {
      err: error,
      operation: "createUser",
    },
    "User creation failed"
  );

  throw error;
}
```

Pino recognizes error objects through its structured error serialization when they are supplied using the `err` field.

Useful error log information includes:

* Error name.
* Error message.
* Stack trace.
* Request ID.
* Operation name.
* Relevant application context.
* Timestamp.

Avoid logging passwords, authentication tokens, session secrets, or unnecessary personal information.

# 🗁 Integrating Logging with Error Middleware

Express error-handling middleware is a natural place to record request failures.

Example:

```javascript
function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  req.log.error(
    {
      err,
      statusCode,
      method: req.method,
      path: req.originalUrl,
    },
    "Request failed"
  );

  res.status(statusCode).json({
    success: false,
    message: err.isOperational
      ? err.message
      : "Internal Server Error",
  });
}
```

When using `pino-http`, `req.log` provides a request-scoped logger.

This makes it possible to include request-specific context automatically.

The error handler should log unexpected errors with enough detail for diagnosis while returning only safe information to clients.

# 🗁 Logging Authentication Events

Authentication events are important for security monitoring.

Useful events include:

* Successful login.
* Failed login.
* Logout.
* Password reset.
* Account lockout.
* Multi-factor authentication failure.
* Token validation failure.
* Suspicious authentication activity.

Example:

```javascript
logger.info(
  {
    userId: user.id,
    event: "login_success",
  },
  "User authenticated"
);
```

Failed login example:

```javascript
logger.warn(
  {
    event: "login_failed",
    reason: "invalid_credentials",
  },
  "Authentication failed"
);
```

Avoid logging submitted passwords, raw authentication tokens, or session identifiers.

Security logs should provide enough context to investigate suspicious behavior without collecting unnecessary sensitive data.

# 🗁 Logging Database Operations

Database logging can help identify:

* Slow queries.
* Connection failures.
* Transaction failures.
* Connection pool exhaustion.
* Unexpected database behavior.

Example:

```javascript
const start = performance.now();

try {
  const users = await User.findMany();

  const duration = performance.now() - start;

  logger.info(
    {
      operation: "findUsers",
      durationMs: duration,
      resultCount: users.length,
    },
    "Database operation completed"
  );

  return users;
} catch (error) {
  logger.error(
    {
      err: error,
      operation: "findUsers",
    },
    "Database operation failed"
  );

  throw error;
}
```

Avoid logging complete SQL statements or query parameters when they may contain sensitive information.

# 🗁 Logging External API Requests

External service calls should be observable.

Useful information includes:

* Service name.
* Request duration.
* HTTP status code.
* Success or failure.
* Retry count.
* Timeout information.

Example:

```javascript
const start = performance.now();

try {
  const response = await fetch(
    "https://api.example.com/users"
  );

  logger.info(
    {
      service: "user-provider",
      statusCode: response.status,
      durationMs: performance.now() - start,
    },
    "External API request completed"
  );

  if (!response.ok) {
    throw new Error("External API request failed");
  }

  return await response.json();
} catch (error) {
  logger.error(
    {
      err: error,
      service: "user-provider",
    },
    "External API request failed"
  );

  throw error;
}
```

For high-volume applications, avoid recording excessive details for every successful external request. Sampling and log-level policies can reduce unnecessary log volume.

# 🗁 Logging Performance Information

Performance logging records how long operations take.

Node.js provides the `performance` API through `node:perf_hooks`.

Example:

```javascript
import { performance } from "node:perf_hooks";

const start = performance.now();

await performOperation();

const duration = performance.now() - start;

logger.info(
  {
    operation: "performOperation",
    durationMs: duration,
  },
  "Operation completed"
);
```

This helps identify slow operations.

Common performance measurements include:

* Request duration.
* Database query duration.
* External API latency.
* Background job processing time.
* File-processing duration.

For comprehensive performance analysis, combine logs with metrics and distributed tracing.

# 🗁 Logging Background Jobs

Background jobs execute independently of HTTP requests.

Examples include:

* Sending emails.
* Processing uploaded files.
* Generating reports.
* Sending notifications.
* Processing queue messages.

Example:

```javascript
async function processJob(job) {
  logger.info(
    {
      jobId: job.id,
      jobType: job.type,
    },
    "Job started"
  );

  try {
    await executeJob(job);

    logger.info(
      {
        jobId: job.id,
      },
      "Job completed"
    );
  } catch (error) {
    logger.error(
      {
        err: error,
        jobId: job.id,
      },
      "Job failed"
    );

    throw error;
  }
}
```

A job identifier helps connect logs from multiple attempts.

# 🗁 Logging Security Events

Security-related logs help detect suspicious activities.

Examples:

* Repeated failed login attempts.
* Unauthorized access attempts.
* Permission violations.
* Unexpected administrative actions.
* Suspicious file uploads.
* Unusual API request patterns.

Example:

```javascript
logger.warn(
  {
    event: "authorization_failed",
    userId: req.user?.id,
    resource: req.originalUrl,
    method: req.method,
  },
  "User attempted unauthorized access"
);
```

Security logging should follow a defined retention policy and protect log data from unauthorized access or modification.

# 🗁 Log Redaction

Redaction removes sensitive values from logs.

Sensitive fields may include:

* Passwords.
* Access tokens.
* Refresh tokens.
* API keys.
* Authorization headers.
* Session cookies.
* Personal information.

Pino supports redaction:

```javascript
import pino from "pino";

const logger = pino({
  redact: {
    paths: [
      "password",
      "token",
      "authorization",
      "req.headers.authorization",
      "req.headers.cookie",
    ],
    censor: "[REDACTED]",
  },
});
```

Redaction is an important safeguard, but it should not replace careful decisions about what information the application logs in the first place.

Avoid logging complete request bodies by default.

# 🗁 Log Output Destinations

Production logs may be written to different destinations.

Common options include:

| Destination | Purpose |
| --- | --- |
| Console | Standard output and standard error |
| Local files | Local log storage |
| Centralized logging | Collect logs from multiple services |
| Cloud logging | Managed cloud log storage |
| Log aggregation platform | Search, filter, and analyze logs |

A common production approach is to write structured logs to standard output and let the hosting platform or container runtime collect them.

Examples of centralized logging platforms include:

* Grafana Loki.
* Elasticsearch.
* Datadog.
* Splunk.
* AWS CloudWatch.
* Google Cloud Logging.

For containerized deployments, avoid relying exclusively on files inside ephemeral containers.

# 🗁 Log Rotation and Retention

Logs can grow continuously.

Without proper management, they may consume available disk space.

Log rotation controls how logs are divided, archived, and removed.

Common strategies include:

* Daily rotation.
* Size-based rotation.
* Compression.
* Retention limits.
* Automatic deletion.
* Centralized storage.

Example policy:

```text
Application Logs
    |
    v
Daily Rotation
    |
    v
Compression
    |
    v
Retention Period
    |
    v
Automatic Deletion
```

Retention periods should be based on operational, legal, and organizational requirements.

If logs are written to local files, use a suitable log rotation mechanism rather than implementing ad hoc file deletion inside request handlers.

# 🗁 Logging Configuration by Environment

Logging behavior should adapt to the application environment.

Example:

```javascript
import pino from "pino";

const isProduction =
  process.env.NODE_ENV === "production";

const logger = pino({
  level: process.env.LOG_LEVEL || (
    isProduction ? "info" : "debug"
  ),
});

export default logger;
```

Typical configuration:

| Environment | Log Level |
| --- | --- |
| Development | `debug` |
| Testing | `silent` or controlled test logging |
| Production | `info` or `warn` |

The appropriate production level depends on application traffic, operational requirements, and logging costs.

# 🗁 Logging Architecture

A production Express application can organize logging into a dedicated module.

```text
src/
├── config/
│   └── environment.js
├── logger/
│   ├── logger.js
│   └── httpLogger.js
├── middleware/
│   ├── requestId.js
│   └── errorHandler.js
├── routes/
│   └── userRoutes.js
├── services/
│   └── userService.js
├── app.js
└── server.js
```

Responsibilities:

| File | Responsibility |
| --- | --- |
| `logger.js` | Creates and configures the application logger |
| `httpLogger.js` | Configures HTTP request logging |
| `requestId.js` | Assigns request identifiers when needed |
| `errorHandler.js` | Logs errors and generates safe responses |
| `app.js` | Registers middleware and routes |
| `server.js` | Starts the HTTP server |

A dedicated logger module prevents logging configuration from being duplicated throughout the application.

# 🗁 Example Production Logger

**logger/logger.js**

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info",

  redact: {
    paths: [
      "password",
      "token",
      "authorization",
      "req.headers.authorization",
      "req.headers.cookie",
    ],
    censor: "[REDACTED]",
  },
});

export default logger;
```

**logger/httpLogger.js**

```javascript
import pinoHttp from "pino-http";
import logger from "./logger.js";

const httpLogger = pinoHttp({
  logger,

  customLogLevel(req, res, error) {
    if (error || res.statusCode >= 500) {
      return "error";
    }

    if (res.statusCode >= 400) {
      return "warn";
    }

    return "info";
  },
});

export default httpLogger;
```

**app.js**

```javascript
import express from "express";
import httpLogger from "./logger/httpLogger.js";
import logger from "./logger/logger.js";

const app = express();

app.use(httpLogger);
app.use(express.json());

app.get("/", (req, res) => {
  req.log.info("Root route accessed");

  res.json({
    message: "Application is running",
  });
});

app.listen(3000, () => {
  logger.info("Server started on port 3000");
});
```

This is a simplified production-oriented setup. A complete deployment should also configure error handling, request correlation, monitoring, and log collection.

# 🗁 Logging vs Monitoring vs Tracing

These three observability practices serve different purposes.

| Concept | Main Purpose | Example |
| --- | --- | --- |
| Logging | Record individual events | Database connection failed |
| Monitoring | Measure system health | HTTP error rate increased |
| Tracing | Follow requests across services | Request passed through API, service, and database |

They complement one another.

For example, a monitoring dashboard may detect an increase in request latency. A distributed trace can identify the slow service, and application logs can explain the failure inside that service.

OpenTelemetry provides a standard ecosystem for collecting traces, metrics, and logs.

# 🗁 Common Logging Mistakes

* Logging passwords and authentication tokens.
* Using only unstructured console messages.
* Recording every request body.
* Ignoring log levels.
* Producing excessive logs.
* Logging errors without useful context.
* Storing logs only inside ephemeral containers.
* Failing to configure retention and rotation.
* Using inconsistent field names.
* Recording sensitive personal information unnecessarily.
* Treating logs as a replacement for metrics and tracing.
* Allowing logs to consume unlimited disk space.

# 🗁 Best Practices

* Use a dedicated structured logging library.
* Prefer JSON logs in production.
* Use meaningful and consistent log levels.
* Include request IDs or trace IDs.
* Log important application and security events.
* Include useful context when recording errors.
* Redact sensitive information.
* Avoid excessive logging.
* Configure retention and log rotation.
* Centralize logs from distributed services.
* Separate application logging from HTTP request logging.
* Combine logs with metrics and distributed tracing.
* Protect logs through appropriate access controls.

# 🗁 Production Logging Checklist

* [ ] Configure a structured logging library.
* [ ] Define appropriate log levels.
* [ ] Configure HTTP request logging.
* [ ] Include request or correlation identifiers.
* [ ] Log application errors with diagnostic context.
* [ ] Record important authentication and security events.
* [ ] Avoid logging secrets and sensitive information.
* [ ] Configure log redaction.
* [ ] Send production logs to an appropriate destination.
* [ ] Configure log rotation and retention.
* [ ] Monitor log volume and storage usage.
* [ ] Integrate logs with centralized observability tools.
* [ ] Use consistent log field names.
* [ ] Test logging behavior in production-like environments.

# 🗁 Key Takeaways

* Logging records application events and execution behavior.
* Log levels help classify the importance of events.
* Structured JSON logs improve searching and analysis.
* Pino and Winston are popular Node.js logging libraries.
* Pino HTTP provides automatic Express request logging.
* Request IDs help connect related log records.
* Error logs should contain useful diagnostic information.
* Authentication and security events should be recorded carefully.
* Sensitive information must be redacted or excluded.
* Log rotation and retention prevent uncontrolled storage growth.
* Logs, metrics, and traces provide complementary observability.
* Production logging should be centralized, secure, and manageable.

A reliable logging system gives developers and operations teams the information needed to understand application behavior, investigate incidents, and maintain production services.
