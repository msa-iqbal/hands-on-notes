# Structured Logging

Structured logging is a logging approach in which log entries are recorded as organized, machine-readable data rather than unstructured text messages.

Instead of writing only a plain message, structured logging stores information in clearly defined fields such as:

* Timestamp
* Log level
* Message
* Service name
* Request ID
* User ID
* Trace ID
* Error details
* Execution duration

This makes logs easier to search, filter, aggregate, analyze, and visualize.

Structured logging is especially important in modern backend applications, microservices, distributed systems, and cloud-native environments.

# 🗁 Traditional Logging vs Structured Logging

Traditional logging usually produces plain-text messages.

Example:

```text
2026-11-22 10:30:15 INFO User 101 logged in successfully
2026-11-22 10:30:20 ERROR Failed to process order 456
```

These messages are readable, but extracting individual values requires parsing text.

Structured logging represents the same information using defined fields.

```json
{
  "timestamp": "2026-11-22T10:30:15.000Z",
  "level": "info",
  "message": "User logged in successfully",
  "userId": 101
}
```

Another example:

```json
{
  "timestamp": "2026-11-22T10:30:20.000Z",
  "level": "error",
  "message": "Failed to process order",
  "orderId": 456
}
```

A log management system can now filter records using `level`, `userId`, or `orderId` without parsing the message.

| Feature | Traditional logging | Structured logging |
| --- | --- | --- |
| Output | Plain text | Structured data |
| Machine readability | Limited | High |
| Searchability | Often requires text parsing | Field-based queries |
| Filtering | Text matching | Field filtering |
| Aggregation | More difficult | Easier |
| Consistency | Depends on message formatting | Defined schema |
| Distributed tracing | Requires conventions | Easier to integrate |

# 🗁 Why Structured Logging Matters

Structured logging provides several operational advantages.

**Machine-readable data**

Logging systems can automatically interpret JSON fields.

**Efficient searching**

You can search for specific values instead of matching entire messages.

For example:

```text
level = "error"
service = "payment-service"
```

**Better filtering**

You can retrieve logs for a particular user, request, service, or operation.

**Simpler aggregation**

You can count errors, group requests by endpoint, and calculate statistics from log fields.

**Distributed system visibility**

Request IDs and trace IDs help connect related events across multiple services.

**Consistent log formats**

A shared schema makes logs predictable across different application modules.

# 🗁 Anatomy of a Structured Log Entry

A structured log entry usually contains several standard fields.

Example:

```json
{
  "timestamp": "2026-11-22T10:30:15.000Z",
  "level": "info",
  "message": "Order created successfully",
  "service": "order-service",
  "environment": "production",
  "requestId": "req-123",
  "traceId": "trace-abc",
  "userId": "user-101",
  "orderId": "order-456",
  "durationMs": 42
}
```

Understanding each field is important when designing a logging schema.

| Field | Purpose |
| --- | --- |
| `timestamp` | Time when the event occurred |
| `level` | Severity of the event |
| `message` | Human-readable event description |
| `service` | Application or service name |
| `environment` | Deployment environment |
| `requestId` | Identifier for an individual request |
| `traceId` | Identifier for a distributed trace |
| `userId` | Relevant user identifier |
| `durationMs` | Operation execution duration |

Not every log entry needs every field. Define common fields for consistency and include additional context when relevant.

# 🗁 JSON as a Structured Logging Format

JSON is one of the most common formats for structured logs.

Example:

```json
{
  "level": "info",
  "time": "2026-11-22T10:30:15.000Z",
  "service": "user-service",
  "message": "User registered",
  "userId": 101
}
```

JSON is widely supported by:

* Elasticsearch.
* Grafana Loki.
* Datadog.
* Splunk.
* AWS CloudWatch.
* Google Cloud Logging.

Each JSON object represents an individual log event.

Applications commonly write one JSON object per line, known as JSON Lines or NDJSON.

Example:

```text
{"level":"info","message":"Application started"}
{"level":"info","message":"User authenticated","userId":101}
{"level":"error","message":"Database unavailable"}
```

This format is convenient for log collectors because each line can be processed independently.

# 🗁 Choosing a Consistent Log Schema

A logging schema defines the fields and conventions used by application logs.

For example, a backend application might standardize on:

```json
{
  "timestamp": "2026-11-22T10:30:15.000Z",
  "level": "info",
  "message": "Request completed",
  "service": "backend-api",
  "environment": "production",
  "requestId": "req-123"
}
```

A consistent schema should define:

* Field names.
* Field types.
* Timestamp format.
* Log severity conventions.
* Service identification.
* Error representation.
* Correlation identifiers.
* Naming conventions for custom metadata.

Avoid using different names for the same concept.

For example, do not inconsistently use:

```json
{
  "user_id": 101
}
```

```json
{
  "userId": 101
}
```

```json
{
  "uid": 101
}
```

Choose one convention and use it consistently.

Common conventions include camelCase and snake_case.

For larger distributed systems, consider adopting an established schema such as the Elastic Common Schema (ECS) or OpenTelemetry log data model rather than designing every field independently.

# 🗁 Structured Logging with Pino

Pino is a high-performance Node.js logger that produces structured JSON logs.

Install Pino:

```bash
npm install pino
```

Create a logger:

```typescript
import pino from "pino";

export const logger = pino({
  level: process.env.LOG_LEVEL ?? "info",

  timestamp: pino.stdTimeFunctions.isoTime,

  base: {
    service: "backend-api",
    environment: process.env.NODE_ENV ?? "development",
  },
});
```

Log an event:

```typescript
logger.info("Application started");
```

Log an event with additional fields:

```typescript
logger.info(
  {
    userId: 101,
    action: "login",
  },
  "User authenticated"
);
```

Pino produces JSON output similar to:

```json
{
  "level": 30,
  "time": "2026-11-22T10:30:15.000Z",
  "service": "backend-api",
  "environment": "production",
  "userId": 101,
  "action": "login",
  "msg": "User authenticated"
}
```

Pino uses `msg` as its default message field and numeric values for log severity.

You can also create child loggers to attach reusable contextual fields.

```typescript
const userLogger = logger.child({
  module: "users",
  userId: 101,
});

userLogger.info("User profile retrieved");

userLogger.warn("User profile update requested");
```

Every log produced by the child logger automatically includes its inherited context.

This is useful when several operations belong to the same user, request, or job.

# 🗁 Structured Logging with Winston

Winston supports structured logging through its JSON formatter.

Install Winston:

```bash
npm install winston
```

Create a logger:

```typescript
import winston from "winston";

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL ?? "info",

  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),

  defaultMeta: {
    service: "backend-api",
    environment: process.env.NODE_ENV ?? "development",
  },

  transports: [
    new winston.transports.Console(),
  ],
});
```

Log structured information:

```typescript
logger.info("User authenticated", {
  userId: 101,
  action: "login",
});

logger.error("Payment processing failed", {
  orderId: 456,
  paymentProvider: "stripe",
});
```

Winston combines message information, metadata, timestamps, and configured fields into structured log records.

# 🗁 Adding Request Context

Backend applications process many requests simultaneously.

Without request-specific context, it can be difficult to identify which log entries belong to the same request.

A request ID provides a unique identifier for an individual request.

Example:

```json
{
  "level": "info",
  "requestId": "req-a1b2",
  "message": "Request received"
}
```

```json
{
  "level": "info",
  "requestId": "req-a1b2",
  "message": "User authenticated"
}
```

```json
{
  "level": "info",
  "requestId": "req-a1b2",
  "message": "Request completed"
}
```

All three records belong to the same request.

You can generate a request ID using Node.js:

```typescript
import { randomUUID } from "node:crypto";

const requestId = randomUUID();
```

In Express.js, middleware can create request-specific context.

Example using Pino HTTP:

```typescript
import express from "express";
import pino from "pino";
import pinoHttp from "pino-http";

const app = express();

const logger = pino({
  level: "info",
});

app.use(
  pinoHttp({
    logger,

    genReqId(req) {
      return req.headers["x-request-id"]?.toString()
        ?? crypto.randomUUID();
    },
  })
);

app.get("/users", (req, res) => {
  req.log.info("Fetching users");

  res.json({
    message: "Users retrieved",
  });
});

app.listen(3000);
```

When accepting request IDs from external clients, validate their format and length. Do not assume a client-provided identifier is trustworthy.

# 🗁 Async Context Propagation

In asynchronous Node.js applications, passing a logger or request ID manually through every function can become inconvenient.

Node.js provides `AsyncLocalStorage` to maintain context across asynchronous execution.

This allows application code to access request-specific information without explicitly passing it through every function.

Example:

```typescript
import { AsyncLocalStorage } from "node:async_hooks";
import { randomUUID } from "node:crypto";

interface RequestContext {
  requestId: string;
}

export const requestContext =
  new AsyncLocalStorage<RequestContext>();

export function getRequestId(): string | undefined {
  return requestContext.getStore()?.requestId;
}

export function createRequestContext(
  callback: () => void
): void {
  requestContext.run(
    {
      requestId: randomUUID(),
    },
    callback
  );
}
```

In an HTTP middleware:

```typescript
app.use((req, res, next) => {
  requestContext.run(
    {
      requestId: randomUUID(),
    },
    next
  );
});
```

A service can retrieve the current request ID:

```typescript
function findUsers() {
  const requestId = getRequestId();

  logger.info(
    {
      requestId,
    },
    "Finding users"
  );
}
```

For production systems, use a carefully designed request-context integration that also handles incoming correlation headers and logger bindings.

# 🗁 Logging Errors as Structured Data

Errors should be recorded with their meaningful properties.

A basic error log:

```typescript
logger.error("Database connection failed");
```

A more useful structured error log:

```typescript
try {
  await database.connect();
} catch (error) {
  logger.error(
    {
      err: error,
      operation: "database.connect",
    },
    "Database connection failed"
  );

  throw error;
}
```

Pino supports error serialization through its standard error serializer.

You can also configure it explicitly:

```typescript
const logger = pino({
  serializers: {
    err: pino.stdSerializers.err,
  },
});
```

This helps preserve important error details, including the stack trace.

Avoid converting every exception into only a message string because that loses useful diagnostic information.

# 🗁 Logging HTTP Requests with Structured Fields

HTTP request logs are particularly valuable for API applications.

Example:

```json
{
  "level": "info",
  "message": "HTTP request completed",
  "method": "POST",
  "path": "/api/orders",
  "statusCode": 201,
  "durationMs": 45,
  "requestId": "req-123"
}
```

This makes it possible to answer questions such as:

* How many requests returned HTTP 500?
* Which endpoint has the highest response time?
* How many requests were received by a particular service?
* Which request experienced an unexpected failure?

A structured request log should generally include the HTTP method, route, status code, duration, and request identifier.

Prefer route templates such as `/users/:id` over raw URLs when possible. This prevents high-cardinality identifiers from creating excessive unique values in log analysis systems.

# 🗁 Distributed Logging Across Microservices

In a distributed architecture, one user request may pass through several services.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Authentication Service
  |
  v
Order Service
  |
  v
Payment Service
  |
  v
Notification Service
```

Each service generates its own logs.

Without shared correlation information, investigating a single request can become difficult.

A distributed request might produce:

```json
{
  "service": "api-gateway",
  "requestId": "req-123",
  "message": "Request received"
}
```

```json
{
  "service": "order-service",
  "requestId": "req-123",
  "message": "Order created"
}
```

```json
{
  "service": "payment-service",
  "requestId": "req-123",
  "message": "Payment completed"
}
```

A centralized logging platform can search for `requestId = "req-123"` and retrieve related records.

For distributed tracing, use trace context propagation and include the trace ID and span ID in logs where available.

A request ID and a trace ID are related but not identical:

| Identifier | Purpose |
| --- | --- |
| Request ID | Identifies an individual application request |
| Trace ID | Identifies a distributed trace |
| Span ID | Identifies one operation within a trace |

A trace may contain multiple spans across several services.

# 🗁 OpenTelemetry and Structured Logs

OpenTelemetry provides a vendor-neutral approach to collecting telemetry data.

Its signals include:

* Traces.
* Metrics.
* Logs.

Structured logs can be correlated with traces and metrics through shared context.

For example:

```json
{
  "timestamp": "2026-11-22T10:30:15.000Z",
  "severityText": "ERROR",
  "body": "Payment processing failed",
  "service.name": "payment-service",
  "trace_id": "trace-123",
  "span_id": "span-456"
}
```

These identifiers allow observability platforms to connect an error log with the trace that represents the failing operation.

OpenTelemetry defines a log data model and supports collecting logs through its SDKs, APIs, and collectors.

# 🗁 Filtering and Querying Structured Logs

Structured logs allow filtering by individual fields.

For example, a logging platform might support queries such as:

Find all error logs:

```text
level = "error"
```

Find logs from a particular service:

```text
service = "payment-service"
```

Find logs related to a request:

```text
requestId = "req-123"
```

Find slow operations:

```text
durationMs > 1000
```

Find failed HTTP requests:

```text
statusCode >= 500
```

The exact query syntax depends on the logging platform.

Common tools include:

* Grafana Loki.
* Elasticsearch.
* Kibana.
* Splunk.
* Datadog Logs.
* AWS CloudWatch Logs.

# 🗁 Log Correlation and Observability

Log correlation connects related events across different telemetry signals.

Consider a user experiencing a slow checkout operation.

A developer might investigate:

* The application log to identify an error.
* The trace to find which service or operation is slow.
* The metrics to determine whether the issue affects many requests.

For example:

```text
Log:
Payment processing failed

Trace:
Checkout request
  ├── Order service: 25 ms
  ├── Payment service: 3200 ms
  └── Notification service: not executed

Metric:
Payment request latency increased
```

Together, these signals provide a clearer explanation than logs alone.

# 🗁 Structured Logging Best Practices

* Use JSON or another machine-readable format.
* Establish a consistent log schema.
* Use predictable field names and data types.
* Include timestamps in a consistent format.
* Include service and environment identifiers.
* Use appropriate severity levels.
* Attach request IDs and trace IDs when available.
* Include relevant contextual metadata.
* Serialize errors with stack traces.
* Avoid embedding important searchable values only inside message text.
* Avoid unnecessary high-cardinality fields.
* Do not log passwords, tokens, or secrets.
* Sanitize user-controlled values.
* Use centralized log collection.
* Keep log volume and storage costs under control.
* Document the logging conventions for the development team.

# 🗁 Common Structured Logging Mistakes

**Putting all information inside the message**

```json
{
  "message": "User 101 created order 456"
}
```

Prefer separate fields:

```json
{
  "message": "Order created",
  "userId": 101,
  "orderId": 456
}
```

**Using inconsistent field names**

Different services should not use unrelated field names for the same information.

**Creating excessive metadata**

Adding every possible field increases log size and can make analysis more complicated.

**Logging sensitive values**

Structured fields are searchable, which makes accidental exposure especially problematic.

**Using request IDs as trace IDs**

A request ID does not automatically provide distributed trace information. Use proper trace context when distributed tracing is required.

**Ignoring timestamp consistency**

Different timestamp formats and time zones can complicate cross-service investigations. Prefer standardized timestamps, typically UTC.

**Creating high-cardinality fields unnecessarily**

Fields containing unique values for every event, such as arbitrary user input or raw URLs, can increase indexing and query costs.

# 🗁 Practical Exercise

Build a structured logging system for a backend API.

Your application should include:

* Express.js or NestJS.
* Pino or Winston.
* User authentication.
* Order management.
* Database operations.
* Background jobs.

Complete the following tasks:

* Configure JSON logging.
* Define a consistent logging schema.
* Include timestamps, severity, service, and environment.
* Add request IDs to HTTP requests.
* Add contextual fields to application logs.
* Create child loggers for individual modules.
* Record structured errors with stack traces.
* Log HTTP method, route, status code, and duration.
* Propagate trace context where distributed tracing is configured.
* Ensure sensitive fields are redacted.
* Send logs to a centralized logging platform.
* Search logs using request IDs and service names.

Example expected output:

```json
{
  "timestamp": "2026-11-22T10:30:15.000Z",
  "level": "error",
  "service": "order-service",
  "environment": "production",
  "requestId": "req-123",
  "traceId": "trace-456",
  "message": "Order creation failed",
  "orderId": "order-789",
  "durationMs": 125
}
```

The objective is to produce consistent, searchable, and useful log records across the entire backend application.

# 🗁 Knowledge Check

* What is structured logging?
* How does structured logging differ from traditional logging?
* Why is JSON commonly used for structured logs?
* What is a logging schema?
* What is JSON Lines or NDJSON?
* What are contextual logging fields?
* How does Pino support structured logging?
* How does Winston support structured logging?
* What is a child logger?
* What is request context?
* What is `AsyncLocalStorage`?
* Why should logs contain request IDs?
* What is the difference between request IDs and trace IDs?
* How does structured logging help microservices?
* How can logs be correlated with traces?
* What is a high-cardinality field?
* Why is consistent field naming important?

# 🗁 Key Takeaways

* Structured logging stores application events as machine-readable data.
* JSON is a common format for structured logs.
* A logging schema establishes consistent fields and conventions.
* Pino and Winston support structured logging in Node.js.
* Contextual fields provide useful information about individual events.
* Request IDs help group logs belonging to the same HTTP request.
* `AsyncLocalStorage` can maintain context across asynchronous operations.
* Trace IDs and span IDs connect logs with distributed tracing.
* Consistent structured logs simplify searching, filtering, aggregation, and troubleshooting.
* Sensitive information must be excluded or redacted.

# 🗁 Further Reading

* [Pino Documentation](https://getpino.io/)
* [Winston Documentation](https://github.com/winstonjs/winston)
* [Node.js AsyncLocalStorage](https://nodejs.org/api/async_context.html)
* [OpenTelemetry Logs](https://opentelemetry.io/docs/concepts/signals/logs/)
* [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
* [Elastic Common Schema](https://www.elastic.co/guide/en/ecs/current/index.html)
* [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
