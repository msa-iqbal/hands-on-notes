# Structured Logging

Structured logging is a logging approach in which log events are recorded as organized data fields rather than unstructured text messages.

Instead of generating only human-readable sentences, an application produces log records containing predefined fields such as timestamps, severity levels, service names, request identifiers, and event messages.

Structured logging makes logs easier to search, filter, aggregate, correlate, and process automatically.

It is especially important in distributed systems, microservices, containerized applications, and cloud-native environments.

# 🗁 What Is Structured Logging?

Traditional logging commonly produces plain-text messages:

```text
2026-11-29 10:15:32 ERROR Database connection failed
2026-11-29 10:15:35 INFO User authentication successful
```

These messages are readable, but extracting specific information requires text parsing.

Structured logging represents the same events using fields:

```json
{
  "timestamp": "2026-11-29T10:15:32Z",
  "level": "ERROR",
  "service": "payment-api",
  "message": "Database connection failed",
  "database": "orders"
}
```

Each property has a defined meaning and can be queried independently.

For example, a logging platform can retrieve all records where:

```text
level = "ERROR"
service = "payment-api"
database = "orders"
```

This is significantly more reliable than searching arbitrary text messages.

# 🗁 Structured Logging vs. Unstructured Logging

| Feature | Unstructured Logging | Structured Logging |
|---|---|---|
| Format | Free-form text | Organized fields |
| Readability | Human-readable | Human-readable and machine-readable |
| Searching | Often text-based | Field-based queries |
| Filtering | Pattern matching | Field filtering |
| Parsing | Requires text parsing | Usually straightforward |
| Consistency | Depends on developers | Enforced through schemas and conventions |
| Correlation | More difficult | Easier with shared identifiers |
| Automation | Limited | Better suited for automated processing |

Unstructured logging remains useful for simple applications and human-oriented diagnostic messages. Structured logging becomes more valuable as application complexity and log volume increase.

# 🗁 Common Structured Log Fields

A structured log record typically contains several standard fields.

| Field | Description | Example |
|---|---|---|
| `timestamp` | Event occurrence time | `2026-11-29T10:15:32Z` |
| `level` | Severity level | `ERROR` |
| `message` | Human-readable description | `Database connection failed` |
| `service` | Application or service name | `payment-api` |
| `environment` | Deployment environment | `production` |
| `hostname` | Machine generating the event | `server-01` |
| `requestId` | Identifier for an individual request | `req-12345` |
| `traceId` | Distributed trace identifier | `trace-98765` |
| `userId` | Relevant user identifier, when appropriate | `1024` |
| `error` | Error details | `DATABASE_TIMEOUT` |

These fields are conventions rather than universal requirements. Organizations should define a consistent schema across their services.

# 🗁 JSON Logging

JSON is one of the most widely used formats for structured logging.

Example:

```json
{
  "timestamp": "2026-11-29T10:15:32.000Z",
  "level": "INFO",
  "service": "user-api",
  "environment": "production",
  "message": "User authenticated successfully",
  "userId": 1024,
  "requestId": "req-12345"
}
```

JSON provides several advantages:

* Standardized key-value representation.
* Easy integration with log processing systems.
* Support for nested objects and arrays.
* Simple parsing in most programming languages.
* Flexible querying and filtering.
* Compatibility with centralized logging platforms.

For centralized logging pipelines, newline-delimited JSON is particularly common. Each log event occupies one line.

Example:

```text
{"level":"INFO","message":"Application started"}
{"level":"WARN","message":"Cache miss"}
{"level":"ERROR","message":"Database unavailable"}
```

This format is often called NDJSON or JSON Lines.

# 🗁 Key-Value Logging

Another structured logging approach uses key-value pairs.

Example:

```text
timestamp=2026-11-29T10:15:32Z level=ERROR service=payment-api error=DATABASE_TIMEOUT
```

Key-value logs are relatively easy to read and can be parsed by many logging systems.

However, JSON is generally more flexible when records contain nested objects, arrays, or complex contextual information.

# 🗁 Structured Logging in Node.js

Node.js applications can implement structured logging using libraries such as Pino and Winston.

**Using Pino**

Pino is a high-performance JSON logger designed for Node.js applications.

Install it:

```bash
npm install pino
```

Create a logger:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info",
  base: {
    service: "user-api",
    environment: process.env.NODE_ENV || "development"
  },
  timestamp: pino.stdTimeFunctions.isoTime
});

logger.info("Application started");

logger.warn({
  cache: "redis",
  operation: "read"
}, "Cache operation was unsuccessful");

logger.error({
  errorCode: "DATABASE_TIMEOUT",
  database: "users"
}, "Database connection failed");
```

Example output:

```json
{
  "level": 30,
  "time": "2026-11-29T10:15:32.000Z",
  "service": "user-api",
  "environment": "production",
  "msg": "Application started"
}
```

Pino uses numeric severity values internally. Its JSON output remains structured and can be processed by centralized logging platforms.

**Using Winston**

Winston is another popular Node.js logging library.

Install it:

```bash
npm install winston
```

Example:

```javascript
import winston from "winston";

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || "info",

  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),

  transports: [
    new winston.transports.Console()
  ]
});

logger.info("Application started", {
  service: "user-api"
});

logger.error("Database connection failed", {
  errorCode: "DATABASE_TIMEOUT"
});
```

Winston supports multiple transports, allowing logs to be sent to destinations such as the console, files, and remote services.

# 🗁 Structured Logging in Python

Python's built-in `logging` module supports structured information through the `extra` argument, but JSON serialization requires an appropriate formatter or logging library.

Example using a custom formatter:

```python
import json
import logging
from datetime import datetime, timezone

class JsonFormatter(logging.Formatter):
    def format(self, record):
        log_entry = {
            "timestamp": datetime.fromtimestamp(
                record.created,
                tz=timezone.utc
            ).isoformat(),
            "level": record.levelname,
            "message": record.getMessage(),
            "service": "user-api"
        }

        if hasattr(record, "request_id"):
            log_entry["request_id"] = record.request_id

        return json.dumps(log_entry)

logger = logging.getLogger("application")
logger.setLevel(logging.INFO)

handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())

logger.addHandler(handler)

logger.info(
    "User authenticated",
    extra={"request_id": "req-12345"}
)
```

Example output:

```json
{
  "timestamp": "2026-11-29T10:15:32+00:00",
  "level": "INFO",
  "message": "User authenticated",
  "service": "user-api",
  "request_id": "req-12345"
}
```

# 🗁 Request Context and Correlation IDs

In distributed applications, a single user request may travel through multiple services.

For example:

```text
Client
  |
  v
API Gateway
  |
  v
User Service
  |
  v
Payment Service
  |
  v
Database
```

If each service generates unrelated logs, investigating a failed request becomes difficult.

Correlation identifiers help connect related events.

Common identifiers include:

* **Request ID:** Identifies a particular application request.
* **Trace ID:** Identifies a distributed trace.
* **Span ID:** Identifies an individual operation within a trace.

Example records:

```json
{
  "level": "INFO",
  "service": "api-gateway",
  "requestId": "req-12345",
  "traceId": "trace-98765",
  "message": "Request received"
}
```

```json
{
  "level": "INFO",
  "service": "payment-service",
  "requestId": "req-12345",
  "traceId": "trace-98765",
  "message": "Payment processing started"
}
```

```json
{
  "level": "ERROR",
  "service": "database-service",
  "requestId": "req-12345",
  "traceId": "trace-98765",
  "message": "Database transaction failed"
}
```

A centralized logging platform can use these identifiers to retrieve all related events.

For distributed tracing, trace and span identifiers should follow the tracing system's context propagation conventions, such as W3C Trace Context.

# 🗁 Logging Context

Logging context is additional information automatically attached to log events generated within a particular execution scope.

Useful context may include:

* Service name.
* Environment.
* Request ID.
* Trace ID.
* User or tenant identifier where appropriate.
* Application version.
* Hostname or container identity.

Instead of manually attaching these fields to every logging statement, applications can use child loggers, middleware, request-scoped context, or asynchronous context propagation.

Example using Pino child loggers:

```javascript
import pino from "pino";

const logger = pino({
  level: "info"
});

function handleRequest(request) {
  const requestLogger = logger.child({
    requestId: request.id,
    service: "user-api"
  });

  requestLogger.info("Request received");

  requestLogger.info("Request completed");
}
```

Every log generated through `requestLogger` automatically includes its contextual fields.

# 🗁 Structured Logging in Docker

Docker applications commonly emit structured logs through standard output.

Example:

```javascript
console.log(JSON.stringify({
  timestamp: new Date().toISOString(),
  level: "INFO",
  service: "web-api",
  message: "Container application started"
}));
```

Retrieve the logs:

```bash
docker logs web-api
```

A logging agent can collect these JSON records and forward them to a centralized platform.

The logging pipeline must be configured to parse JSON correctly rather than treating the entire record as an ordinary text message.

# 🗁 Structured Logging in Kubernetes

Kubernetes applications commonly emit JSON logs to standard output and standard error.

Example:

```json
{
  "timestamp": "2026-11-29T10:15:32Z",
  "level": "ERROR",
  "service": "inventory-api",
  "message": "Inventory database unavailable",
  "requestId": "req-12345"
}
```

Retrieve logs:

```bash
kubectl logs inventory-pod
```

A node-level log collector can gather these records from container log files, parse their JSON fields, enrich them with Kubernetes metadata, and forward them to centralized storage.

Useful Kubernetes metadata includes:

* Namespace.
* Pod name.
* Container name.
* Node name.
* Labels.
* Deployment or workload identity.

# 🗁 Schema Consistency

Structured logging becomes significantly more useful when all services follow consistent field naming and data conventions.

Consider these inconsistent fields:

```json
{
  "service": "payment-api",
  "request_id": "req-12345",
  "severity": "ERROR"
}
```

```json
{
  "application": "user-api",
  "requestId": "req-12345",
  "level": "ERROR"
}
```

Both records describe similar concepts, but their field names differ.

A standardized schema might define:

```json
{
  "service": "payment-api",
  "request_id": "req-12345",
  "level": "ERROR"
}
```

The same conventions should be applied across services.

For larger environments, consider adopting established conventions such as the Elastic Common Schema (ECS) or OpenTelemetry log data model.

# 🗁 Structured Logging Best Practices

**Use Consistent Field Names**

Choose one naming convention and apply it across all applications.

**Include Timestamps**

Use precise timestamps with explicit timezone information. UTC is a practical default for distributed environments.

**Use Appropriate Data Types**

Represent numbers as numbers, booleans as booleans, and nested objects as structured objects rather than encoding everything as strings.

**Include Correlation Identifiers**

Attach request and trace identifiers to related events.

**Keep Messages Meaningful**

Structured fields provide machine-readable context, while the message should explain the event clearly.

**Avoid Sensitive Data**

Never include passwords, access tokens, private keys, or unnecessary personal information in logs.

**Use Stable Schemas**

Avoid frequently changing field names and data structures because they complicate queries and dashboards.

**Avoid Excessive Cardinality**

Do not use highly variable values such as unique request IDs as metric labels. They are appropriate as log fields, but can create serious problems when used as metric dimensions.

**Handle Errors Properly**

Include useful error codes and stack traces where appropriate, while avoiding unnecessary exposure of sensitive internal details.

# 🗁 Common Mistakes

| Mistake | Consequence |
|---|---|
| Mixing JSON and plain-text formats | Complicated parsing |
| Inconsistent field names | Difficult cross-service queries |
| Missing correlation identifiers | Difficult request tracing |
| Encoding all values as strings | Reduced query precision |
| Logging sensitive information | Security and privacy exposure |
| Including excessive context | Larger logs and higher storage costs |
| Using unstable schemas | Broken dashboards and queries |
| Logging entire request bodies | Unnecessary data exposure and storage overhead |

# 🗁 Key Takeaways

* Structured logging represents events using organized fields rather than only free-form text.
* JSON and NDJSON are common structured logging formats.
* Pino and Winston are popular structured logging libraries for Node.js.
* Python can produce structured logs through custom formatters and logging libraries.
* Request IDs and trace IDs help correlate events across distributed services.
* Consistent schemas improve searching, filtering, and automated processing.
* Structured logs are a foundation for centralized logging and modern observability systems.
