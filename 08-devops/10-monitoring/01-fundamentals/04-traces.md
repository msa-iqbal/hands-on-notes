# Distributed Tracing

Distributed tracing is an observability technique used to follow a request as it travels through multiple services, processes, and infrastructure components.

In a distributed system, a single user request may pass through an API gateway, authentication service, application server, database, message broker, and several downstream services. Each component produces its own telemetry, making it difficult to understand the complete execution path from logs or metrics alone.

Distributed tracing connects these operations into a trace, allowing engineers to understand request flow, identify latency bottlenecks, and diagnose failures across service boundaries.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What distributed tracing is and why it matters.
* The relationship between traces, spans, and trace context.
* How distributed tracing works across services.
* How trace propagation connects independent components.
* Common tracing concepts and OpenTelemetry.
* How to interpret traces during troubleshooting.
* Sampling strategies and tracing best practices.

# 🗁 Understanding Distributed Tracing

### 🖆 What Is Distributed Tracing?

Distributed tracing records the execution path of a request across multiple components in a distributed application.

A trace represents the complete journey of one request. It contains individual operations called spans.

For example, consider an e-commerce application:

1. A customer requests product details.
2. The API gateway receives the request.
3. The product service retrieves product information.
4. The inventory service checks stock availability.
5. The database executes queries.
6. The application returns a response.

A distributed trace connects these operations and shows how much time each component takes.

### 🖆 Why Distributed Tracing Matters

Distributed systems introduce several troubleshooting challenges:

* A request can cross many services.
* Services may run on different machines or containers.
* A failure in one service can affect multiple downstream services.
* Network delays can contribute significantly to response time.
* Logs from different services may not provide a unified execution timeline.
* A slow request may result from several smaller delays.

Distributed tracing provides visibility into these relationships.

### 🖆 Distributed Tracing vs Logs and Metrics

These three observability signals provide different perspectives.

| Signal | Primary purpose | Example |
|---|---|---|
| Metrics | Measure system behavior | Request latency is 450 ms |
| Logs | Record individual events | Database query timed out |
| Traces | Show request execution paths | API → Product Service → Database |

They complement one another.

For example:

1. A latency metric indicates that an endpoint is slow.
2. A trace identifies the service responsible for the delay.
3. Logs provide the detailed error or event associated with that operation.

# 🗁 Trace Architecture

### 🖆 Trace

A trace represents the complete execution of a request across a distributed system.

A trace has a unique trace ID that identifies the request across participating services.

Example:

```text
Trace ID:
4bf92f3577b34da6a3ce929d0e0e4736
```

Every span belonging to the same distributed request shares this trace ID.

### 🖆 Span

A span represents one operation within a trace.

A span typically contains:

* Trace ID
* Span ID
* Parent span ID
* Operation name
* Start timestamp
* End timestamp or duration
* Attributes
* Events
* Status
* Resource information

Example:

```text
Trace: Get Product

├── API Gateway
│   ├── Authentication
│   └── Product Service
│       ├── Inventory Service
│       └── Database Query
```

Each operation is represented by a span.

### 🖆 Parent and Child Spans

Spans can have hierarchical relationships.

* A root span has no parent.
* A child span represents an operation initiated by another span.
* A parent span provides the context for its child operations.

Example:

```text
Root Span: HTTP GET /products/42
│
├── Span: Authentication
│
└── Span: Product Service
    │
    ├── Span: Inventory Lookup
    │
    └── Span: Database Query
```

The hierarchy helps reconstruct the execution flow.

### 🖆 Trace Timeline

A trace timeline shows when each operation started, how long it ran, and how operations overlapped.

Example:

```text
Total Request: 500 ms

API Gateway       |-------------------------|
Authentication    |----|
Product Service       |---------------------|
Inventory Service    |------|
Database Query               |----------|
```

A timeline helps identify:

* Slow operations.
* Sequential dependencies.
* Parallel operations.
* Network delays.
* Long-running database queries.

# 🗁 How Distributed Tracing Works

### 🖆 Request Flow

A typical distributed tracing workflow looks like this:

```mermaid
flowchart TD
    A[Client Request] --> B[API Gateway]
    B --> C[Authentication Service]
    C --> D[Product Service]
    D --> E[Inventory Service]
    D --> F[Database]
    E --> G[Telemetry Collection]
    F --> G
    B --> G
    C --> G
    D --> G
    G --> H[Trace Backend]
    H --> I[Trace Visualization]
```

Each instrumented component creates spans and propagates trace context to downstream components.

The collected spans are eventually exported to a tracing backend.

### 🖆 Trace Context Propagation

Trace context propagation allows services to continue an existing trace instead of creating unrelated traces.

When a service calls another service, it sends tracing information through request metadata, commonly HTTP headers.

The W3C Trace Context standard defines commonly used headers:

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The header contains:

* Version: `00`
* Trace ID: `4bf92f3577b34da6a3ce929d0e0e4736`
* Parent span ID: `00f067aa0ba902b7`
* Trace flags: `01`

The receiving service extracts this context and creates a child span associated with the same trace.

### 🖆 Cross-Service Tracing

Consider two services:

```text
Service A
    |
    | HTTP Request
    | traceparent header
    v
Service B
```

Service A creates a span and injects its trace context into the outgoing request.

Service B extracts the context and creates a new span.

Both spans belong to the same trace, allowing the tracing backend to reconstruct the complete request path.

### 🖆 Asynchronous Trace Propagation

Distributed tracing is not limited to synchronous HTTP requests.

It can also propagate context through:

* Message queues.
* Event streams.
* Background jobs.
* Scheduled tasks.
* Asynchronous workers.

For example:

```text
Order Service
    |
    | Publish Order Event
    v
Message Broker
    |
    | Consume Order Event
    v
Payment Worker
    |
    v
Payment Service
```

The producer should inject trace context into message metadata, and the consumer should extract it.

Depending on the messaging model, the relationship may be represented through parent-child spans or span links.

# 🗁 OpenTelemetry

### 🖆 What Is OpenTelemetry?

OpenTelemetry, commonly abbreviated as OTel, is an open-source observability framework for generating, collecting, processing, and exporting telemetry data.

It supports three primary telemetry signals:

* Traces
* Metrics
* Logs

OpenTelemetry provides APIs, SDKs, instrumentation libraries, semantic conventions, and the OpenTelemetry Collector.

It is vendor-neutral, allowing telemetry to be exported to different compatible backends.

### 🖆 OpenTelemetry Components

| Component | Responsibility |
|---|---|
| API | Defines interfaces for telemetry instrumentation |
| SDK | Implements telemetry generation and processing |
| Instrumentation | Automatically or manually captures operations |
| Propagators | Inject and extract context |
| Exporters | Send telemetry to external systems |
| Collector | Receives, processes, and exports telemetry |

### 🖆 Automatic Instrumentation

Automatic instrumentation captures telemetry for supported libraries and frameworks with minimal application code changes.

Depending on the language and supported libraries, it can capture:

* HTTP requests.
* Database operations.
* Framework activity.
* Outgoing HTTP calls.
* Messaging operations.

Automatic instrumentation is useful for quickly obtaining application visibility.

### 🖆 Manual Instrumentation

Manual instrumentation allows developers to create custom spans around important business operations.

Example using JavaScript and OpenTelemetry:

```javascript
const { trace } = require("@opentelemetry/api");

const tracer = trace.getTracer("product-service");

async function getProduct(productId) {
  return tracer.startActiveSpan(
    "get-product",
    async (span) => {
      try {
        span.setAttribute("product.id", productId);

        const product = await database.findProduct(productId);

        return product;
      } catch (error) {
        span.recordException(error);
        span.setStatus({
          code: 2,
          message: error.message
        });

        throw error;
      } finally {
        span.end();
      }
    }
  );
}
```

This example creates a custom span around a business operation.

It records an attribute, captures exceptions, sets the span status, and ends the span.

The example assumes that OpenTelemetry and the database dependency have already been configured.

### 🖆 OpenTelemetry Collector

The OpenTelemetry Collector is a vendor-neutral service that receives, processes, and exports telemetry.

Its architecture contains three primary pipeline components:

* Receivers: Accept telemetry from applications and other sources.
* Processors: Transform, filter, enrich, or batch telemetry.
* Exporters: Send telemetry to observability backends.

Example configuration:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

processors:
  batch:

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

This configuration:

1. Receives traces through OTLP over gRPC or HTTP.
2. Processes telemetry using the batch processor.
3. Exports trace data through the debug exporter.

The debug exporter is useful for testing and troubleshooting. Production deployments typically configure an exporter for their selected tracing backend.

# 🗁 Trace Data and Attributes

### 🖆 Span Attributes

Attributes are key-value pairs that describe a span.

Example:

```text
http.request.method = GET
http.route = /products/{id}
http.response.status_code = 200
service.name = product-service
deployment.environment.name = production
```

Attributes help filter and analyze traces.

Prefer standardized semantic conventions when available so different services describe similar operations consistently.

### 🖆 Span Events

Span events represent meaningful occurrences during a span's execution.

Examples include:

* Cache miss.
* Retry initiated.
* Authentication completed.
* Message published.
* Exception recorded.

Example:

```text
Span: Process Order

Events:
    10:00:00.100 - Order validation started
    10:00:00.150 - Inventory check completed
    10:00:00.200 - Payment processing started
    10:00:00.450 - Payment processing completed
```

Events provide additional context without necessarily creating separate spans.

### 🖆 Span Status

Span status describes the outcome of an operation.

OpenTelemetry defines three status codes:

| Status | Meaning |
|---|---|
| Unset | No explicit status has been assigned |
| Ok | Operation completed successfully |
| Error | Operation encountered an error |

A span's status should accurately reflect the operation's outcome.

### 🖆 Resource Attributes

Resource attributes describe the entity producing telemetry rather than an individual operation.

Examples:

```text
service.name = payment-service
service.version = 2.4.0
service.namespace = ecommerce
deployment.environment.name = production
host.name = app-server-01
```

Resource attributes help identify which service, version, environment, or host produced a trace.

# 🗁 Sampling Strategies

### 🖆 What Is Trace Sampling?

Trace sampling determines which traces should be recorded and retained.

Collecting every trace can generate significant telemetry volume, especially in high-traffic systems.

Sampling reduces storage, processing, and network costs while preserving useful diagnostic information.

### 🖆 Head-Based Sampling

Head-based sampling makes the sampling decision when a trace begins.

For example:

```text
Sampling Rate: 10%

1000 incoming requests
        |
        v
Sampling Decision
        |
        v
100 traces retained
```

Advantages:

* Simple implementation.
* Predictable telemetry volume.
* Low processing overhead.

Limitations:

* The decision happens before the complete trace is available.
* An interesting error occurring later may not be retained if its trace was not sampled.

### 🖆 Tail-Based Sampling

Tail-based sampling makes the sampling decision after collecting enough information about the trace.

It can retain traces based on conditions such as:

* Errors.
* High latency.
* Specific services.
* Important business operations.
* Specific trace attributes.

For example:

```text
Incoming Traces
      |
      v
Collect Trace Spans
      |
      v
Evaluate Trace
      |
      +---- Error Trace ------> Retain
      |
      +---- Slow Trace -------> Retain
      |
      +---- Normal Trace -----> Sample or Discard
```

Tail-based sampling can preserve valuable diagnostic traces, but requires buffering, memory, and careful collector capacity planning.

### 🖆 Sampling Considerations

A practical sampling strategy should consider:

* Request volume.
* Error rates.
* Latency requirements.
* Storage capacity.
* Business-critical operations.
* Collector resource limits.
* Consistent sampling decisions across services.

When trace context is propagated across services, sampling decisions and trace flags should be handled consistently.

# 🗁 Trace Analysis and Troubleshooting

### 🖆 Finding Slow Services

Suppose an API endpoint takes 1,200 milliseconds to respond.

A trace might show:

| Operation | Duration |
|---|---:|
| API Gateway | 1,200 ms |
| Authentication | 40 ms |
| Product Service | 1,100 ms |
| Inventory Service | 80 ms |
| Database Query | 900 ms |

The database operation is a significant contributor to the overall latency.

This directs investigation toward query execution, indexing, database load, and connection management.

### 🖆 Finding Failed Operations

A trace can reveal where a request failed.

Example:

```text
HTTP Request
    |
    v
API Gateway              OK
    |
    v
Authentication           OK
    |
    v
Order Service            OK
    |
    v
Payment Service          ERROR
    |
    v
Payment Gateway          Timeout
```

The trace helps distinguish the service reporting the failure from the downstream component responsible for it.

### 🖆 Identifying Retry Problems

Retries can create repeated spans within a single trace.

Example:

```text
Payment Request
    |
    +-- Attempt 1: Timeout
    |
    +-- Attempt 2: Timeout
    |
    +-- Attempt 3: Success
```

This helps identify:

* Excessive retries.
* Slow downstream dependencies.
* Missing timeout configuration.
* Retry storms.
* Incorrect backoff strategies.

### 🖆 Detecting N+1 Query Problems

An N+1 query problem occurs when an application performs one initial query followed by an additional query for every returned record.

A trace may show:

```text
Get Products
    |
    +-- Query Products
    +-- Query Category 1
    +-- Query Category 2
    +-- Query Category 3
    +-- Query Category 4
    +-- Query Category 5
```

The repeated database spans reveal unnecessary query execution.

Possible solutions include:

* Eager loading.
* Query batching.
* Database joins.
* Caching.
* Data-loader patterns.

# 🗁 Distributed Tracing Best Practices

### 🖆 Instrument Important Operations

Prioritize operations that have meaningful performance or business impact:

* Incoming HTTP requests.
* Outgoing HTTP requests.
* Database queries.
* Message publishing and consumption.
* Background jobs.
* External API calls.
* Important business workflows.

Avoid creating unnecessary spans for every trivial function.

### 🖆 Propagate Trace Context

Ensure trace context is preserved across service boundaries.

Use supported propagation standards, such as W3C Trace Context, instead of inventing custom headers.

Verify propagation across:

* HTTP services.
* Message brokers.
* Background workers.
* Gateway and proxy layers.

### 🖆 Use Consistent Service Identification

Set stable resource attributes such as:

```text
service.name
service.version
service.namespace
deployment.environment.name
```

Consistent identification improves filtering and cross-service analysis.

### 🖆 Avoid Sensitive Data

Do not capture sensitive information unnecessarily in span attributes or events.

Avoid recording:

* Passwords.
* Access tokens.
* Session secrets.
* Personal identification data.
* Payment credentials.
* Sensitive request or response bodies.

Apply appropriate data minimization and access controls.

### 🖆 Monitor the Tracing Infrastructure

Tracing systems have their own operational requirements.

Monitor:

* Collector CPU and memory.
* Export failures.
* Dropped spans.
* Queue utilization.
* Backend ingestion latency.
* Storage consumption.
* Sampling rates.

A tracing system that silently drops telemetry can create misleading diagnostic results.

### 🖆 Correlate Traces with Logs and Metrics

Use trace IDs and span IDs in application logs where appropriate.

This allows engineers to move between:

* A metric showing an increase in latency.
* A trace showing the slow operation.
* A log containing the relevant exception.

The result is a more complete troubleshooting workflow.

# 🗁 Common Distributed Tracing Challenges

### 🖆 Missing Spans

Possible causes:

* A service is not instrumented.
* Trace context is not propagated.
* An exporter is incorrectly configured.
* Sampling discarded the trace.
* Telemetry was dropped during collection.

### 🖆 Broken Trace Relationships

Possible causes:

* Incorrect context extraction.
* Missing propagation headers.
* Incompatible propagation formats.
* Incorrect asynchronous context handling.

### 🖆 High Telemetry Volume

Possible causes:

* Excessive instrumentation.
* High request traffic.
* Large numbers of span events.
* Inappropriate sampling configuration.

Solutions include sampling, reducing unnecessary instrumentation, batching, and applying retention policies.

### 🖆 Misleading Latency Interpretation

A parent span may include the execution time of its child spans.

Therefore, adding every span duration together can overestimate total request time.

When analyzing a trace, distinguish between:

* Wall-clock request duration.
* Individual span duration.
* Overlapping operations.
* Time spent waiting between operations.
* Exclusive time spent within a span itself.

# 🗁 Practical Distributed Tracing Workflow

### 🖆 Investigation Procedure

When investigating a slow or failed request:

1. Identify the affected endpoint or business operation.
2. Find a representative trace using trace ID, service, or request attributes.
3. Inspect the root span and overall duration.
4. Examine child spans and their relationships.
5. Identify slow, failed, or repeated operations.
6. Inspect associated span attributes and events.
7. Correlate the trace with application logs and metrics.
8. Identify the responsible dependency or service.
9. Implement a targeted fix.
10. Compare traces before and after the change.

### 🖆 Operational Checklist

* [ ] Incoming requests generate trace spans.
* [ ] Outgoing requests propagate trace context.
* [ ] Database operations are instrumented.
* [ ] Message-based workflows propagate context.
* [ ] Service names and resource attributes are consistent.
* [ ] Errors and exceptions are recorded appropriately.
* [ ] Sampling is configured for expected traffic.
* [ ] Sensitive information is excluded.
* [ ] Telemetry exporters are operational.
* [ ] Traces can be correlated with logs and metrics.

# 🗁 Key Takeaways

* Distributed tracing follows requests across multiple services.
* A trace represents an end-to-end execution path.
* Spans represent individual operations within a trace.
* Parent-child relationships describe execution hierarchy.
* Trace context propagation connects operations across service boundaries.
* OpenTelemetry provides vendor-neutral instrumentation and collection.
* Sampling controls telemetry volume.
* Trace timelines help identify latency bottlenecks and failures.
* Correlating traces, logs, and metrics improves troubleshooting.
* Consistent instrumentation and context propagation are essential for reliable traces.

# 🗁 Further Learning

* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [OpenTelemetry Tracing Concepts](https://opentelemetry.io/docs/concepts/signals/traces/)
* [W3C Trace Context Specification](https://www.w3.org/TR/trace-context/)
* [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
* [OpenTelemetry JavaScript](https://opentelemetry.io/docs/languages/js/)
