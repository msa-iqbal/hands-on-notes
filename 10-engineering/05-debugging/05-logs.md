# Logs

Logging is the practice of recording application events, runtime information, errors, and operational activities in a structured or unstructured format.

Logs provide visibility into how an application behaves during development, testing, and production. They help developers understand execution flow, investigate failures, monitor system health, and diagnose unexpected behavior.

Unlike breakpoints, which pause execution for interactive inspection, logging records information that can be reviewed without stopping the application.

Effective logging is an essential part of software engineering, application observability, and production operations.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain logging and its role in software systems.
* Understand different log levels.
* Distinguish structured and unstructured logs.
* Use JavaScript and Node.js logging APIs.
* Design meaningful application log messages.
* Configure centralized logging.
* Understand log rotation and retention.
* Implement request and correlation IDs.
* Apply logging practices to distributed applications.
* Avoid common logging mistakes.

# 🗁 Understanding Logging

### 🖆 What Is Logging?

Logging is the process of recording events that occur while software executes.

A log entry may contain:

* Timestamp.
* Log level.
* Message.
* Application name.
* Environment.
* Module or component.
* Request identifier.
* User or operation identifier, where appropriate.
* Error details.
* Additional structured metadata.

Example:

```text
2026-12-01T10:15:30.000Z INFO  User authentication successful
2026-12-01T10:15:32.000Z WARN  Login attempt failed
2026-12-01T10:15:35.000Z ERROR Database connection failed
```

These entries provide a historical record of application activity.

### 🖆 Why Logging Matters

Logging helps developers and operators:

* Investigate application errors.
* Understand execution behavior.
* Identify performance problems.
* Monitor business operations.
* Track requests across services.
* Detect suspicious activity.
* Troubleshoot production incidents.
* Verify whether important operations succeeded.
* Analyze trends and recurring failures.

### 🖆 Logging vs Debugging

Logging and debugging are related but serve different purposes.

| Aspect | Logging | Interactive debugging |
|---|---|---|
| Execution | Normally continues | Can pause execution |
| Information | Recorded events and values | Live runtime state |
| Timing | Historical and real-time | Usually interactive |
| Environment | Development and production | Mostly development and controlled environments |
| Investigation | Search and analyze records | Inspect execution directly |
| Main purpose | Operational visibility | Understand program behavior |

Logging can also support debugging when interactive access to the running application is unavailable.

# 🗁 Log Levels

Log levels classify messages according to their severity and purpose.

### 🖆 TRACE

TRACE records highly detailed execution information.

Typical uses:

* Function entry and exit.
* Detailed processing steps.
* Internal state transitions.
* Low-level diagnostic information.

Example:

```javascript
logger.trace("Entering calculateInvoice");
```

TRACE can generate large volumes of data and is generally enabled selectively.

### 🖆 DEBUG

DEBUG records information useful during development and troubleshooting.

Typical uses:

* Variable values.
* Intermediate calculations.
* Function execution details.
* Configuration decisions.
* Data transformation information.

Example:

```javascript
logger.debug("Calculated invoice total", {
  invoiceId: "INV-1001",
  itemCount: 3
});
```

### 🖆 INFO

INFO records normal application events and significant operational activities.

Typical uses:

* Application startup.
* Successful authentication.
* User registration.
* Scheduled job completion.
* Successful database initialization.

Example:

```javascript
logger.info("Application started");
```

### 🖆 WARN

WARN identifies unusual conditions that do not necessarily prevent the application from operating.

Typical uses:

* Retry attempts.
* Deprecated functionality.
* Approaching resource limits.
* Invalid optional input.
* Slow operations.

Example:

```javascript
logger.warn("Database response time exceeded threshold", {
  durationMs: 2500
});
```

### 🖆 ERROR

ERROR records failures that affect an operation or functionality.

Typical uses:

* Failed database operations.
* API request failures.
* Invalid business operations.
* Unexpected exceptions.
* Failed background jobs.

Example:

```javascript
logger.error("Unable to create invoice", {
  invoiceId: "INV-1001"
});
```

### 🖆 FATAL

FATAL represents a critical failure that prevents the application or an essential component from continuing safely.

Typical uses:

* Critical configuration failure.
* Unrecoverable startup failure.
* Essential dependency unavailable.
* Corrupted application state.

Example:

```javascript
logger.fatal("Unable to initialize critical services");
```

Not every logging framework supports FATAL as a separate level. Some use `critical` or other terminology.

### 🖆 Log Level Comparison

| Level | Severity | Typical purpose |
|---|---|---|
| TRACE | Very low | Detailed execution diagnostics |
| DEBUG | Low | Development troubleshooting |
| INFO | Normal | Important operational events |
| WARN | Elevated | Unexpected but recoverable conditions |
| ERROR | High | Operation or functionality failure |
| FATAL | Critical | Unrecoverable system failure |

Log-level names and severity ordering can differ between frameworks. Establish a consistent convention within the application.

# 🗁 Logging in JavaScript

### 🖆 Console Logging

JavaScript provides the `console` API for basic logging.

**console.log()**

```javascript
console.log("Application started");
```

**console.info()**

```javascript
console.info("User registered successfully");
```

**console.warn()**

```javascript
console.warn("API response is slower than expected");
```

**console.error()**

```javascript
console.error("Unable to connect to database");
```

**console.debug()**

```javascript
console.debug("Processing user:", userId);
```

These methods are convenient during development. However, production applications generally benefit from a dedicated logging library with structured output, filtering, and transport configuration.

### 🖆 Logging Objects

You can log objects to inspect application data.

```javascript
const user = {
  id: 101,
  name: "Alice",
  role: "admin"
};

console.log("User details:", user);
```

Be careful when logging objects that contain sensitive information.

### 🖆 console.table()

`console.table()` displays tabular data in supported developer consoles.

```javascript
const users = [
  { id: 1, name: "Alice", active: true },
  { id: 2, name: "Bob", active: false },
  { id: 3, name: "Charlie", active: true }
];

console.table(users);
```

This is particularly useful when inspecting collections during development.

### 🖆 console.time()

The console API provides timing utilities.

```javascript
console.time("database-query");

await database.findUsers();

console.timeEnd("database-query");
```

This reports the elapsed time between the two calls.

For production performance monitoring, prefer a consistent timing and metrics system rather than relying exclusively on console timing.

# 🗁 Structured Logging

### 🖆 What Is Structured Logging?

Structured logging records log entries as machine-readable data, commonly JSON.

Example:

```json
{
  "timestamp": "2026-12-01T10:15:30.000Z",
  "level": "info",
  "message": "User registered successfully",
  "service": "user-service",
  "userId": 101,
  "requestId": "req-8f21"
}
```

Each field has a defined meaning, allowing logging systems to filter, search, aggregate, and analyze records.

### 🖆 Structured vs Unstructured Logs

**Unstructured logging:**

```text
User 101 registered successfully through the registration API.
```

**Structured logging:**

```json
{
  "level": "info",
  "message": "User registered successfully",
  "userId": 101,
  "operation": "registration"
}
```

Structured logging is generally easier to process automatically.

| Feature | Unstructured | Structured |
|---|---|---|
| Format | Free-form text | Defined fields |
| Human readability | Often good | Good with readable messages |
| Machine processing | Requires parsing | Easier |
| Filtering | Text matching | Field-based queries |
| Consistency | Can vary | Can enforce schemas |
| Analytics | More difficult | More convenient |

### 🖆 Designing Log Fields

A consistent log schema might include:

```json
{
  "timestamp": "2026-12-01T10:15:30.000Z",
  "level": "error",
  "message": "Payment processing failed",
  "service": "payment-service",
  "environment": "production",
  "requestId": "req-1001",
  "operation": "process-payment",
  "durationMs": 1200,
  "error": {
    "name": "PaymentError",
    "message": "Payment provider unavailable"
  }
}
```

Recommended fields:

* `timestamp`: Event time.
* `level`: Severity.
* `message`: Human-readable event description.
* `service`: Application or service name.
* `environment`: Deployment environment.
* `requestId`: Request correlation identifier.
* `operation`: Business or technical operation.
* `durationMs`: Operation duration when relevant.
* `error`: Error information when applicable.

Use consistent field names across services.

# 🗁 Logging Libraries

### 🖆 Why Use a Logging Library?

A dedicated logging library provides capabilities beyond basic console output.

Common features include:

* Log-level filtering.
* Structured JSON output.
* Multiple output destinations.
* Error serialization.
* Timestamps.
* Formatting.
* Log rotation integrations.
* Contextual metadata.
* Environment-specific configuration.

Popular JavaScript and Node.js logging libraries include:

* <Entity value="Pino" category="software" disambig="Node.js structured logging library"/>.
* <Entity value="Winston" category="software" disambig="JavaScript logging library"/>.
* <Entity value="Bunyan" category="software" disambig="Node.js structured JSON logging library"/>.
* <Entity value="Log4js" category="software" disambig="JavaScript logging framework"/>.

### 🖆 Pino Example

Pino is designed for efficient structured logging in Node.js.

Installation:

```bash
npm install pino
```

Create a logger:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info"
});

logger.info("Application started");

logger.warn({
  operation: "database-query",
  durationMs: 2500
}, "Database query is slow");

logger.error({
  errorCode: "DB_CONNECTION_FAILED"
}, "Database connection failed");
```

Pino produces structured JSON output by default.

### 🖆 Winston Example

Installation:

```bash
npm install winston
```

Create a logger:

```javascript
import winston from "winston";

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || "info",

  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),

  transports: [
    new winston.transports.Console()
  ]
});

logger.info("Application started");

logger.warn("Cache response is slow", {
  durationMs: 1200
});

logger.error("Database operation failed", {
  operation: "findUser"
});
```

Winston supports configurable transports and formatting.

### 🖆 Choosing a Logging Library

Consider:

* Application performance requirements.
* JSON logging support.
* Framework integration.
* Transport requirements.
* Error serialization.
* Configuration complexity.
* Operational ecosystem.
* Maintenance and community support.

Avoid selecting a library based only on popularity. Evaluate it against the application's actual logging requirements.

# 🗁 Logging in Express Applications

### 🖆 Request Logging Middleware

HTTP request logs provide visibility into incoming traffic and response behavior.

A basic Express middleware:

```javascript
import express from "express";

const app = express();

app.use((request, response, next) => {
  const startedAt = Date.now();

  response.on("finish", () => {
    console.log({
      method: request.method,
      path: request.path,
      statusCode: response.statusCode,
      durationMs: Date.now() - startedAt
    });
  });

  next();
});
```

This records:

* HTTP method.
* Request path.
* Response status.
* Request duration.

A production implementation should use a structured logger, account for request context, and avoid logging sensitive query parameters or request bodies.

### 🖆 Logging Errors in Express

```javascript
app.use((error, request, response, next) => {
  logger.error({
    message: "Request failed",
    method: request.method,
    path: request.path,
    error
  });

  response.status(500).json({
    message: "Internal server error"
  });
});
```

This example assumes `logger` is a configured logging instance.

The error middleware should be registered after application routes and other middleware.

Do not expose internal stack traces directly in production API responses.

### 🖆 Request Lifecycle Logging

```mermaid
flowchart TD
    A["Incoming HTTP request"] --> B["Request middleware"]
    B --> C["Assign request ID"]
    C --> D["Route handler"]
    D --> E{"Operation successful?"}
    E -->|Yes| F["Log response"]
    E -->|No| G["Error middleware"]
    G --> H["Log error with request ID"]
    F --> I["Send response"]
    H --> I
```

A consistent request lifecycle makes it easier to correlate application events.

# 🗁 Correlation IDs and Request IDs

### 🖆 What Is a Request ID?

A request ID is a unique identifier associated with an individual request.

It allows developers to identify all log entries related to the same request.

Example:

```text
requestId=req-1001 Request received
requestId=req-1001 User authenticated
requestId=req-1001 Database query completed
requestId=req-1001 Response sent
```

Without a request ID, logs from concurrent requests can become difficult to distinguish.

### 🖆 Generating Request IDs

Node.js provides the `crypto` module for generating random identifiers.

```javascript
import { randomUUID } from "node:crypto";

const requestId = randomUUID();

console.log({
  requestId,
  message: "Request received"
});
```

### 🖆 Request ID Middleware

```javascript
import { randomUUID } from "node:crypto";

app.use((request, response, next) => {
  const requestId = randomUUID();

  request.id = requestId;
  response.setHeader("X-Request-ID", requestId);

  next();
});
```

This example generates a new ID for each incoming request.

If an application accepts an incoming request ID from a trusted gateway, validate and handle it according to a defined trust policy rather than blindly accepting arbitrary values.

### 🖆 Correlation IDs in Distributed Systems

A correlation ID can connect operations across multiple services.

Example:

```mermaid
flowchart TD
    A["Client request"] --> B["API Gateway"]
    B --> C["User Service"]
    C --> D["Order Service"]
    D --> E["Payment Service"]
    E --> F["External Payment Provider"]
```

Each service records the same trace or correlation context when processing the related operation.

This makes it possible to reconstruct a distributed request across service boundaries.

Request IDs and distributed trace IDs are related but not identical concepts. A distributed tracing system may use trace IDs and span IDs to represent the full operation and its individual service-level activities.

# 🗁 Logging Errors Correctly

### 🖆 Logging Error Objects

A common mistake is logging an error using only string interpolation.

```javascript
try {
  await saveUser(user);
} catch (error) {
  console.error(`Operation failed: ${error}`);
}
```

This may omit useful stack and structured information.

Prefer passing the error object to a logger that supports proper error serialization.

```javascript
try {
  await saveUser(user);
} catch (error) {
  logger.error({
    message: "Unable to save user",
    error
  });
}
```

Check the logging library's error serialization behavior to ensure stack traces and causes are included.

### 🖆 Preserve Error Context

```javascript
async function createOrder(order) {
  try {
    return await orderRepository.create(order);
  } catch (error) {
    logger.error({
      message: "Order creation failed",
      orderId: order.id,
      error
    });

    throw new Error("Unable to create order", {
      cause: error
    });
  }
}
```

This records the failure at the relevant layer and preserves the original error for higher-level handling.

Avoid logging the same error repeatedly at every layer unless each log entry adds meaningful context.

### 🖆 Avoid Duplicate Error Logging

A single error can propagate through several layers.

If every layer logs the same exception, one failure may generate many nearly identical entries.

A better strategy is to:

* Add context where useful.
* Preserve the original cause.
* Log at an appropriate handling boundary.
* Avoid duplicate reporting.
* Maintain the request or correlation ID.

# 🗁 Log Destinations and Transports

### 🖆 Console Output

Logs can be written to standard output and standard error.

Common conventions:

* `stdout`: General application output.
* `stderr`: Errors and diagnostic output.

Containers and hosting platforms commonly collect these streams.

### 🖆 File Logging

Applications can write logs to files.

Example:

```text
logs/
  application.log
  error.log
  access.log
```

File logging can be useful for local deployments and environments with managed file storage.

However, file logging requires appropriate rotation, permissions, storage management, and retention policies.

### 🖆 Database Logging

Some systems store selected operational or audit events in a database.

Possible use cases:

* Business audit records.
* Administrative activities.
* Financial transaction history.
* Compliance-related events.

A general-purpose operational logging pipeline is usually more suitable for high-volume diagnostic logs than a primary application database.

### 🖆 Centralized Logging

Centralized logging collects records from multiple applications and services in one platform.

Examples include:

* <Entity value="Elastic Stack" category="software" disambig="Centralized log search, analytics, and visualization platform"/>.
* <Entity value="Grafana Loki" category="software" disambig="Log aggregation system"/>.
* <Entity value="Datadog" category="software" disambig="Cloud monitoring and observability platform"/>.
* <Entity value="Splunk" category="software" disambig="Enterprise log analytics and security platform"/>.

A centralized logging architecture:

```mermaid
flowchart TD
    A["Application A"] --> D["Log Collector"]
    B["Application B"] --> D
    C["Application C"] --> D
    D --> E["Log Processing"]
    E --> F["Centralized Log Storage"]
    F --> G["Search and Filtering"]
    F --> H["Dashboards and Alerts"]
```

Benefits include:

* Searching logs across services.
* Correlating related events.
* Centralized access management.
* Retention policy management.
* Operational dashboards.
* Automated alerting.

# 🗁 Log Rotation and Retention

### 🖆 What Is Log Rotation?

Log rotation manages log files so they do not grow indefinitely.

Without rotation, log files can consume available disk space and affect application availability.

Rotation may be triggered by:

* File size.
* Time interval.
* Daily schedule.
* Weekly schedule.
* A combination of size and time.

Example:

```text
logs/
  application.log
  application.log.1
  application.log.2
  application.log.3
```

Older files may be compressed or deleted according to retention rules.

### 🖆 Log Retention

Log retention defines how long log records are stored.

Example policy:

| Log category | Example retention |
|---|---|
| Development diagnostics | 7 days |
| General application logs | 30 days |
| Security events | Based on security policy |
| Business audit records | Based on compliance requirements |
| Temporary debug logs | Short and explicitly defined |

These are illustrative periods, not universal requirements. Actual retention should reflect legal, operational, security, and storage requirements.

### 🖆 Log Rotation Best Practices

* Set maximum file sizes.
* Configure rotation schedules.
* Compress older files where appropriate.
* Define retention periods.
* Monitor available storage.
* Protect log files with appropriate permissions.
* Avoid multiple processes rotating the same file incorrectly.
* Prefer platform-managed log collection in containerized environments.

# 🗁 Logging and Observability

### 🖆 What Is Observability?

Observability is the ability to understand a system's internal state from its external outputs.

Three widely used observability signals are:

* Logs.
* Metrics.
* Traces.

### 🖆 Logs

Logs describe individual events.

Example:

```json
{
  "level": "error",
  "message": "Payment failed",
  "requestId": "req-1001"
}
```

They help explain what happened.

### 🖆 Metrics

Metrics represent numerical measurements over time.

Examples:

* HTTP request rate.
* Error rate.
* CPU utilization.
* Memory usage.
* Database query duration.
* Queue length.

Metrics help identify trends and system-wide behavior.

### 🖆 Traces

Distributed traces represent the journey of an operation across services.

They contain spans describing individual operations and their relationships.

Example:

```mermaid
flowchart TD
    A["HTTP Request Span"] --> B["User Service Span"]
    B --> C["Order Service Span"]
    C --> D["Database Span"]
    C --> E["Payment Service Span"]
```

### 🖆 Logs, Metrics, and Traces Comparison

| Signal | Main purpose | Example |
|---|---|---|
| Logs | Record individual events | Database connection failed |
| Metrics | Measure system behavior | Error rate is 5% |
| Traces | Follow requests across services | Request spent 400 ms in payment service |

These signals complement one another.

A metric may reveal that error rates increased. Traces can identify the affected service. Logs can explain the specific failure.

# 🗁 Logging Security and Privacy

### 🖆 Sensitive Data Protection

Logs can unintentionally expose sensitive information.

Avoid recording:

* Passwords.
* Access tokens.
* API secrets.
* Private keys.
* Session cookies.
* Payment card details.
* Full authentication headers.
* Unnecessary personal information.

### 🖆 Data Redaction

Redaction removes or masks sensitive values before recording them.

Example:

```javascript
function sanitizeUser(user) {
  return {
    id: user.id,
    email: user.email
      ? "[REDACTED]"
      : undefined
  };
}

logger.info({
  message: "User processed",
  user: sanitizeUser(user)
});
```

For a real application, implement centralized redaction rules so sensitive fields are consistently protected across all logging paths.

### 🖆 Log Injection

Log injection occurs when untrusted input is included in log messages in a way that can manipulate log formatting or create misleading entries.

For example, attacker-controlled newline characters may make a single input appear as multiple log records in a plain-text logging system.

Mitigations include:

* Prefer structured logging.
* Use safe serialization.
* Sanitize or encode untrusted values when necessary.
* Avoid constructing log messages by concatenating arbitrary input.
* Validate fields used in log queries or downstream processing.

### 🖆 Access Control

Restrict access to logs based on operational responsibilities.

Consider:

* Role-based access.
* Encryption in transit.
* Encryption at rest.
* Audit records for log access.
* Protected log storage.
* Secure retention and deletion.

# 🗁 Logging Performance

### 🖆 Logging Overhead

Logging consumes resources.

Potential costs include:

* CPU usage.
* Memory allocation.
* Serialization.
* Disk I/O.
* Network transmission.
* Log storage.
* Processing and indexing.

Excessive logging can affect application performance.

### 🖆 Avoid Logging Inside Hot Loops

Avoid unnecessary high-frequency logging:

```javascript
for (let index = 0; index < 1000000; index++) {
  logger.debug("Processing item", { index });
}
```

This can generate enormous volumes of output.

Instead, record useful summaries:

```javascript
logger.info("Batch processing completed", {
  processedCount: 1000000
});
```

For detailed diagnostics, use selective logging, sampling, or temporary debug settings.

### 🖆 Asynchronous Logging

Some logging systems support asynchronous or buffered output.

This can reduce the direct impact of logging on application operations, but it introduces considerations around:

* Buffer limits.
* Flush behavior.
* Process termination.
* Log delivery guarantees.
* Backpressure.
* Dropped records.

Ensure important logs are flushed appropriately during controlled shutdown.

### 🖆 Sampling

Sampling records only a subset of eligible events.

For example, a high-volume successful request event may be sampled, while error events are recorded more consistently.

Sampling policies should be deliberate so important incidents are not hidden.

# 🗁 Logging Best Practices

### 🖆 Use Consistent Log Levels

Assign levels according to operational significance.

Do not log every event as ERROR or every event as INFO.

### 🖆 Write Meaningful Messages

Prefer:

```javascript
logger.warn("Payment provider response exceeded timeout", {
  provider: "payment-gateway",
  durationMs: 5000
});
```

Over:

```javascript
logger.warn("Something slow");
```

### 🖆 Include Relevant Context

Add identifiers and operation details that help investigate the event.

Useful context may include:

* Request ID.
* Service name.
* Operation name.
* Job ID.
* Duration.
* Error type.

Include only necessary and safe information.

### 🖆 Use Structured Logging

Prefer machine-readable records for systems that require automated searching and analysis.

### 🖆 Configure Environment-Specific Levels

An example configuration:

```javascript
const logLevels = {
  development: "debug",
  test: "warn",
  production: "info"
};

const level =
  logLevels[process.env.NODE_ENV] || "info";
```

A production incident may justify temporarily enabling additional diagnostic information through a controlled configuration change.

Avoid enabling verbose logs indefinitely.

### 🖆 Establish Logging Standards

Define:

* Log schema.
* Field naming.
* Log levels.
* Timestamp format.
* Error serialization.
* Request ID propagation.
* Sensitive data redaction.
* Retention.
* Access permissions.

Consistency across services makes centralized logging much more effective.

# 🗁 Practical Example: Building a Logger

### 🖆 Project Structure

```text
logging-example/
├── src/
│   ├── config/
│   │   └── logger.js
│   ├── services/
│   │   └── user-service.js
│   └── index.js
├── package.json
└── .env
```

### 🖆 Configure Pino

Install:

```bash
npm install pino
```

Create `src/config/logger.js`:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info",

  base: {
    service: "user-service",
    environment: process.env.NODE_ENV || "development"
  },

  timestamp: pino.stdTimeFunctions.isoTime
});

export default logger;
```

### 🖆 Create a Service

Create `src/services/user-service.js`:

```javascript
import logger from "../config/logger.js";

export async function createUser(user) {
  logger.info({
    operation: "create-user"
  }, "User creation started");

  try {
    if (!user.email) {
      throw new Error("Email is required");
    }

    const createdUser = {
      id: 101,
      name: user.name,
      email: user.email
    };

    logger.info({
      operation: "create-user",
      userId: createdUser.id
    }, "User created successfully");

    return createdUser;
  } catch (error) {
    logger.error({
      operation: "create-user",
      error
    }, "User creation failed");

    throw error;
  }
}
```

### 🖆 Application Entry Point

Create `src/index.js`:

```javascript
import logger from "./config/logger.js";
import { createUser } from "./services/user-service.js";

async function main() {
  try {
    const user = await createUser({
      name: "Alice",
      email: "alice@example.com"
    });

    logger.info({
      userId: user.id
    }, "Application operation completed");
  } catch (error) {
    logger.error({
      error
    }, "Application operation failed");

    process.exitCode = 1;
  }
}

main();
```

### 🖆 Expected Logging Behavior

The application records structured events for:

* User creation started.
* User creation completed.
* User creation failure.
* Overall operation completion or failure.

The same logger can be imported by other modules to maintain consistent logging behavior.

# 🗁 Practical Exercises

### 🖆 Exercise: Implement Log Levels

Create a Node.js application that records:

* Application startup at INFO.
* Invalid input at WARN.
* Failed database operations at ERROR.
* Detailed calculations at DEBUG.

Configure the minimum log level through an environment variable.

### 🖆 Exercise: Add Request Logging

Create Express middleware that records:

* Request ID.
* HTTP method.
* URL path.
* Response status.
* Request duration.
* Timestamp.

Verify that concurrent requests can be distinguished.

### 🖆 Exercise: Implement Structured Error Logging

Create a service that:

* Calls a repository function.
* Handles a database error.
* Logs a meaningful error message.
* Includes the operation name and request ID.
* Preserves the original error cause.
* Returns an appropriate application-level error.

### 🖆 Exercise: Protect Sensitive Information

Create a logging sanitizer that masks:

* Passwords.
* Access tokens.
* Authorization headers.
* Session identifiers.

Test it with nested objects and arrays.

### 🖆 Exercise: Centralized Logging Design

Design a logging architecture for an application containing:

* API Gateway.
* Authentication Service.
* User Service.
* Order Service.
* Payment Service.
* Database.

Describe how logs are collected, correlated, stored, searched, and retained.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is logging?
2. Why is logging important in production applications?
3. What is the difference between DEBUG and INFO?
4. When should WARN be used?
5. What is structured logging?
6. Why is JSON useful for centralized logging?
7. What is a request ID?
8. What is the purpose of a correlation ID?
9. What is log rotation?
10. What is log retention?
11. How do logs differ from metrics and traces?
12. Why should sensitive information be excluded from logs?
13. What is log injection?
14. Why can excessive logging affect performance?
15. Why should errors preserve their original cause?

### 🖆 Answers

1. Logging records application events, errors, and operational information.
2. It provides historical diagnostic information and operational visibility when interactive debugging is unavailable.
3. DEBUG captures detailed troubleshooting information; INFO records significant normal application events.
4. WARN identifies unusual or potentially problematic conditions that do not necessarily stop an operation.
5. Structured logging records events using a defined machine-readable schema.
6. JSON provides consistent fields that logging systems can parse, filter, and aggregate.
7. A request ID uniquely identifies an individual request.
8. A correlation ID connects related operations across components or services.
9. Log rotation manages log files by size, time, or another configured condition.
10. Log retention defines how long logs are stored.
11. Logs record events, metrics measure numerical behavior, and traces follow operations across services.
12. Logs can be widely accessible and retained, creating privacy and security risks if secrets are recorded.
13. Log injection manipulates log records through untrusted input.
14. Logging consumes CPU, memory, storage, and network resources.
15. Preserving the original cause maintains diagnostic context and helps identify the underlying failure.

# 🗁 Logging Implementation Checklist

### 🖆 Design and Configuration

* [ ] Define a consistent log schema.
* [ ] Establish log-level conventions.
* [ ] Choose an appropriate logging library.
* [ ] Configure environment-specific log levels.
* [ ] Define timestamp and field formats.
* [ ] Configure structured output.

### 🖆 Application Integration

* [ ] Add application lifecycle logging.
* [ ] Add request and response logging.
* [ ] Include request or correlation IDs.
* [ ] Log important business operations.
* [ ] Record errors with useful context.
* [ ] Preserve original error causes.
* [ ] Avoid duplicate error records.

### 🖆 Operations and Security

* [ ] Configure log collection.
* [ ] Establish rotation and retention policies.
* [ ] Restrict log access.
* [ ] Redact sensitive fields.
* [ ] Monitor log storage and volume.
* [ ] Configure alerts for important failures.
* [ ] Verify log delivery and shutdown behavior.
* [ ] Review logging overhead.

# 🗁 Key Takeaways

* Logging records application events and provides operational visibility.
* Log levels classify events by severity and purpose.
* Structured logging makes application records easier to search and analyze.
* Dedicated logging libraries provide filtering, formatting, and transport capabilities.
* Request IDs and correlation IDs connect related events.
* Centralized logging helps investigate failures across services.
* Log rotation and retention prevent uncontrolled storage growth.
* Logs should complement metrics and distributed traces.
* Sensitive information must be excluded or redacted.
* Excessive logging can affect performance and increase operational costs.
* Consistent logging standards make applications easier to maintain and troubleshoot.
