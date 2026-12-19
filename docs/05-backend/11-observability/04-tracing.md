# Distributed Tracing

Distributed tracing is an observability technique used to follow a request as it travels through multiple services, components, and infrastructure layers.

In modern backend applications, a single user request may involve several operations:

* API gateway receives the request.
* Authentication service validates the user.
* Order service creates an order.
* Payment service processes the payment.
* Notification service sends a confirmation.
* Database stores the resulting information.

Each component may generate its own logs and metrics. Understanding the complete execution path can become difficult without a way to connect these operations.

Distributed tracing solves this problem by recording the journey of a request across the system.

It helps developers understand:

* Which services handled a request?
* How long did each operation take?
* Where did a request fail?
* Which database query caused a delay?
* Which downstream service is responsible for increased latency?
* How do multiple services contribute to one user-facing operation?

Distributed tracing is especially useful for microservices, distributed applications, asynchronous workflows, and complex backend architectures.

# 🗁 Why Distributed Tracing Matters

Consider an e-commerce checkout operation.

A customer clicks the checkout button, and the backend performs several operations:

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
  |
  v
Response
```

Suppose checkout takes five seconds.

Without distributed tracing, developers may need to inspect logs from every service and manually correlate events.

With distributed tracing, they can visualize the complete request execution path and identify which operation consumed the most time.

For example:

```text
Checkout Request: 5000 ms

API Gateway:           20 ms
Authentication:        50 ms
Order Service:        100 ms
Payment Service:     4700 ms
Notification:         130 ms
```

The payment service is responsible for most of the request duration.

This makes troubleshooting faster and more precise.

# 🗁 What Is a Trace?

A trace represents the complete journey of an operation through a system.

A trace contains one or more spans.

For example, a checkout trace might contain:

```text
Trace: checkout-request

  ├── API Gateway
  │
  ├── Authentication
  │
  ├── Order Service
  │     ├── Validate Order
  │     └── Database Query
  │
  ├── Payment Service
  │     └── Payment Provider API
  │
  └── Notification Service
        └── Send Email
```

All these operations belong to the same logical request.

A trace provides an overall view of the execution, while spans describe individual operations.

# 🗁 What Is a Span?

A span represents a single operation within a trace.

Examples:

* An HTTP request.
* A database query.
* An internal function call.
* An external API request.
* A message processing operation.
* A cache lookup.

A span typically contains:

| Field | Description |
| --- | --- |
| Trace ID | Identifier of the complete trace |
| Span ID | Unique identifier of the operation |
| Parent Span ID | Identifier of the parent operation, when applicable |
| Operation name | Name of the operation |
| Start time | When the operation began |
| End time | When the operation completed |
| Duration | Total execution time |
| Attributes | Additional contextual information |
| Events | Timestamped events during execution |
| Status | Operation result or failure status |

Example span:

```json
{
  "traceId": "trace-123",
  "spanId": "span-456",
  "parentSpanId": "span-100",
  "name": "POST /api/orders",
  "startTime": "2026-11-22T10:30:15.000Z",
  "durationMs": 145,
  "status": "OK"
}
```

The trace ID connects the span to the complete request, while the span ID identifies the individual operation.

# 🗁 Trace ID

A trace ID uniquely identifies a distributed trace.

All spans belonging to the same trace share the same trace ID.

Example:

```text
Trace ID:
4bf92f3577b34da6a3ce929d0e0e4736
```

When a request travels through multiple services, its trace context is propagated so that each service can create spans belonging to the same trace.

# 🗁 Span ID

A span ID uniquely identifies one operation within a trace.

Example:

```text
Trace ID: 4bf92f3577b34da6a3ce929d0e0e4736

Span ID: 00f067aa0ba902b7
Span ID: b7ad6b7169203331
Span ID: 3c191e4f1a5b2c8d
```

Each span has its own identifier.

A child span references its parent span, allowing the tracing backend to reconstruct the operation hierarchy.

# 🗁 Parent and Child Spans

Distributed traces commonly represent operations using parent-child relationships.

Example:

```text
Trace: Checkout
│
└── API Gateway
    │
    ├── Authentication Service
    │
    └── Order Service
        │
        ├── Validate Order
        │
        ├── Database Query
        │
        └── Payment Service
            │
            └── Payment Provider API
```

The API Gateway span is the parent of the authentication and order operations.

The order operation contains child operations for validation, database access, and payment processing.

This hierarchy helps developers understand execution order and dependencies.

# 🗁 Trace Timeline

A trace timeline displays operations according to their start times and durations.

Example:

```text
Time (ms)     0      100     200     300     400

API Gateway   [---------------------------]
Authentication  [------]
Order Service          [------------------]
Database                 [------]
Payment                         [----------]
Notification                              [--]
```

A timeline helps identify:

* Slow operations.
* Overlapping operations.
* Sequential dependencies.
* Long-running external requests.
* Unexpected delays.
* Failed downstream calls.

Some tracing systems display these timelines as waterfall diagrams.

# 🗁 Distributed Tracing vs Request Logging

Request logging and distributed tracing are related but different.

| Feature | Request Logging | Distributed Tracing |
| --- | --- | --- |
| Primary purpose | Record request events | Follow execution across services |
| Data structure | Log records | Traces and spans |
| Timing information | Can record total duration | Records individual operation durations |
| Service relationships | Requires correlation | Represents parent-child relationships |
| Error investigation | Searches log entries | Identifies failing spans |
| Visualization | Log search and filtering | Trace timelines and service maps |

Both techniques work well together.

A trace identifies where an operation failed, while related logs provide additional details about the failure.

# 🗁 Distributed Tracing vs Metrics

Metrics provide aggregate numerical measurements, while traces describe individual request execution paths.

Example:

**Metric:**

```text
payment_request_duration_seconds_p95 = 2.5
```

This indicates that payment request latency is high.

**Trace:**

```text
Checkout Request
  |
  ├── Order Service: 100 ms
  |
  └── Payment Service: 2400 ms
        |
        └── External Payment API: 2300 ms
```

The metric identifies a performance problem, while the trace helps explain its source.

# 🗁 Trace Context Propagation

Trace context propagation allows different services to participate in the same distributed trace.

When one service calls another, it forwards tracing information through request headers or message metadata.

The receiving service extracts that information and creates a child span.

The W3C Trace Context standard defines commonly used HTTP headers:

* `traceparent`
* `tracestate`

Example:

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The `traceparent` header contains:

```text
version-trace-id-parent-id-trace-flags
```

In this example:

```text
Version:     00
Trace ID:    4bf92f3577b34da6a3ce929d0e0e4736
Parent ID:   00f067aa0ba902b7
Trace Flags: 01
```

The trace flags indicate tracing options, including whether the trace is sampled.

Services should use compatible propagation standards to maintain trace continuity.

# 🗁 What Is OpenTelemetry?

OpenTelemetry is an open-source, vendor-neutral observability framework for generating, collecting, and exporting telemetry data.

It supports three primary signals:

* Traces.
* Metrics.
* Logs.

OpenTelemetry provides:

* APIs for instrumentation.
* SDKs for telemetry collection.
* Automatic instrumentation libraries.
* Context propagation.
* Exporters.
* Collectors.

It allows applications to generate telemetry without becoming tightly coupled to a specific observability vendor.

For example, a Node.js application can instrument requests using OpenTelemetry and export traces to Jaeger, Grafana Tempo, or another compatible backend.

# 🗁 OpenTelemetry Architecture

A typical OpenTelemetry tracing architecture looks like this:

```text
Backend Application
        |
        v
OpenTelemetry API
        |
        v
OpenTelemetry SDK
        |
        v
Instrumentation
        |
        v
OTLP Exporter
        |
        v
OpenTelemetry Collector
        |
        v
Tracing Backend
        |
        v
Trace Visualization
```

Each component has a specific responsibility:

* **API:** Provides interfaces for creating telemetry.
* **SDK:** Implements telemetry collection and processing.
* **Instrumentation:** Captures operations automatically or manually.
* **Exporter:** Sends telemetry to an external destination.
* **Collector:** Receives, processes, and forwards telemetry.
* **Tracing backend:** Stores and displays traces.

The OpenTelemetry Collector is optional in some architectures. Applications can export telemetry directly to compatible backends.

# 🗁 Popular Distributed Tracing Tools

Several tools support distributed tracing.

| Tool | Description |
| --- | --- |
| Jaeger | Open-source distributed tracing platform |
| Grafana Tempo | Distributed tracing backend |
| Zipkin | Distributed tracing system |
| Datadog APM | Commercial application performance monitoring |
| New Relic | Application observability platform |
| Elastic APM | Application performance monitoring |
| AWS X-Ray | Distributed tracing for AWS applications |
| OpenTelemetry | Vendor-neutral instrumentation framework |

OpenTelemetry is an instrumentation standard and framework, while Jaeger, Tempo, and Zipkin are tracing backends.

# 🗁 Setting Up OpenTelemetry in Node.js

OpenTelemetry provides Node.js packages for tracing applications.

A basic setup generally includes:

* Node.js SDK.
* HTTP instrumentation.
* Express instrumentation.
* An OTLP exporter.

Install the packages:

```bash
npm install \
  @opentelemetry/api \
  @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-http
```

Create a tracing initialization file named `tracing.ts`:

```typescript
import { NodeSDK } from "@opentelemetry/sdk-node";

import {
  getNodeAutoInstrumentations,
} from "@opentelemetry/auto-instrumentations-node";

import {
  OTLPTraceExporter,
} from "@opentelemetry/exporter-trace-otlp-http";

const traceExporter = new OTLPTraceExporter({
  url: "http://localhost:4318/v1/traces",
});

const sdk = new NodeSDK({
  traceExporter,

  instrumentations: [
    getNodeAutoInstrumentations(),
  ],
});

sdk.start();

process.on("SIGTERM", () => {
  void sdk.shutdown().finally(() => {
    process.exit(0);
  });
});
```

The OTLP exporter sends traces using HTTP to the configured OpenTelemetry Collector endpoint.

The Collector must be running and configured to receive OTLP traces at that address.

Automatic instrumentation can capture supported operations such as:

* HTTP requests.
* Express middleware.
* Database operations.
* Supported outbound HTTP calls.

The exact instrumentation depends on the installed packages and supported libraries.

# 🗁 Initialize Instrumentation Before the Application

Instrumentation must be initialized before the libraries it needs to instrument are loaded.

A common mistake is importing the application first and starting OpenTelemetry afterward.

Use a separate startup entry point.

For example:

```typescript
// server.ts

import "./tracing";

import { bootstrap } from "./app";

bootstrap();
```

The tracing module should initialize the SDK before the application imports its HTTP and database libraries.

Depending on the TypeScript runtime and module system, you may also use a dedicated preload or instrumentation entry point.

# 🗁 Manual Instrumentation

Automatic instrumentation captures many common operations, but developers may need to create spans around important business operations.

OpenTelemetry provides the `trace` API for manual instrumentation.

Example:

```typescript
import {
  trace,
  SpanStatusCode,
} from "@opentelemetry/api";

const tracer = trace.getTracer("order-service");

export async function createOrder() {
  return tracer.startActiveSpan(
    "create-order",
    async (span) => {
      try {
        span.setAttribute(
          "order.type",
          "online"
        );

        // Business logic

        return {
          id: "order-123",
        };
      } catch (error) {
        span.recordException(
          error instanceof Error
            ? error
            : new Error(String(error))
        );

        span.setStatus({
          code: SpanStatusCode.ERROR,
        });

        throw error;
      } finally {
        span.end();
      }
    }
  );
}
```

Manual instrumentation is useful for business operations that automatic instrumentation cannot understand.

Examples include:

* Order creation.
* Payment authorization.
* Inventory reservation.
* Report generation.
* Background job execution.

Avoid creating spans around every small function. Instrument meaningful operations that provide diagnostic value.

# 🗁 Recording Span Attributes

Span attributes add useful metadata to tracing operations.

Example:

```typescript
span.setAttribute(
  "order.id",
  "order-123"
);

span.setAttribute(
  "payment.provider",
  "stripe"
);

span.setAttribute(
  "order.total",
  250
);
```

Attributes help developers filter and analyze traces.

Use predictable attribute names and types.

Where possible, follow OpenTelemetry semantic conventions for common operations.

Avoid attaching passwords, authentication tokens, payment credentials, or unnecessary personal information.

# 🗁 Recording Span Events

Span events represent timestamped occurrences within a span.

For example:

```typescript
span.addEvent("Payment authorization started");

span.addEvent("Payment authorization completed");
```

Events are useful for recording significant milestones inside an operation.

Unlike separate spans, events do not create additional parent-child operations.

Use events for meaningful occurrences rather than excessively detailed execution logs.

# 🗁 Handling Errors in Traces

When an operation fails, the corresponding span should record the failure.

Example:

```typescript
import {
  SpanStatusCode,
} from "@opentelemetry/api";

try {
  await paymentService.process();
} catch (error) {
  span.recordException(
    error instanceof Error
      ? error
      : new Error(String(error))
  );

  span.setStatus({
    code: SpanStatusCode.ERROR,
    message: "Payment processing failed",
  });

  throw error;
}
```

This allows tracing backends to identify failed operations.

An exception event and an error status provide complementary information. Record both when appropriate.

# 🗁 Distributed Tracing in Microservices

Consider a system with several independent backend services:

```text
                Client
                  |
                  v
              API Gateway
                  |
          +-------+-------+
          |               |
          v               v
    User Service     Order Service
                          |
                   +------+------+
                   |             |
                   v             v
             Payment Service  Inventory
                   |
                   v
             Notification
```

A single checkout request may generate spans in several services.

Trace context is propagated through HTTP headers and messaging metadata.

The resulting trace can be visualized as:

```text
Trace: checkout

API Gateway
  |
  ├── User Service
  |
  └── Order Service
        |
        ├── Inventory Service
        |
        └── Payment Service
              |
              └── Notification Service
```

Developers can use the trace to identify service dependencies and performance bottlenecks.

# 🗁 Distributed Tracing for Message Queues

Tracing is also important for asynchronous messaging systems.

Consider an order-processing workflow:

```text
Order Service
     |
     v
Message Queue
     |
     v
Worker Service
     |
     v
Payment Service
```

The original HTTP request may finish before the background worker starts processing the message.

To preserve tracing relationships, inject trace context into message metadata when publishing the message.

The consumer extracts that context and creates the appropriate processing span.

Example using OpenTelemetry propagation:

```typescript
import {
  context,
  propagation,
} from "@opentelemetry/api";

const headers: Record<string, string> = {};

propagation.inject(
  context.active(),
  headers
);

await queue.publish({
  orderId: "order-123",
  headers,
});
```

The consumer can extract the context:

```typescript
import {
  context,
  propagation,
} from "@opentelemetry/api";

async function processMessage(message: {
  orderId: string;
  headers: Record<string, string>;
}) {
  const parentContext = propagation.extract(
    context.active(),
    message.headers
  );

  await context.with(
    parentContext,
    async () => {
      await processOrder(message.orderId);
    }
  );
}
```

Production implementations should use the messaging library's appropriate context propagation hooks and instrumentation.

For asynchronous workflows, span relationships may be represented using parent-child relationships or span links, depending on the processing model.

# 🗁 Sampling

Distributed systems can generate enormous numbers of traces.

Recording every trace may increase storage, network traffic, and processing costs.

Sampling controls which traces are collected and retained.

Common sampling strategies include:

**Always-on Sampling**

Records every trace.

Useful for development or low-volume applications.

**Probability Sampling**

Records a percentage of traces.

Example:

```text
Sampling rate: 10%

Approximately 10% of eligible traces are recorded.
```

**Parent-based Sampling**

Uses the sampling decision of the parent span to maintain consistency across services.

**Tail-based Sampling**

Makes sampling decisions after collecting trace information.

It can retain traces based on conditions such as:

* Errors.
* High latency.
* Specific services.
* Important business operations.

Tail sampling generally requires a collector or tracing backend capable of making decisions using complete trace information.

Sampling decisions should be coordinated across services so that distributed traces remain useful.

# 🗁 Trace Context and Security

Trace context often travels between services and may include externally supplied headers.

Treat incoming trace metadata as untrusted input.

Important practices include:

* Validate or limit metadata sizes.
* Avoid putting sensitive information in span attributes.
* Avoid recording credentials and tokens.
* Control access to tracing systems.
* Apply retention policies.
* Protect telemetry endpoints.
* Prevent external clients from manipulating trusted internal metadata.
* Avoid allowing arbitrary attributes to create excessive storage usage.

Trace IDs should be used for correlation, not authentication or authorization.

# 🗁 Trace Visualization with Jaeger

Jaeger is an open-source distributed tracing platform.

It provides a user interface for:

* Searching traces.
* Inspecting spans.
* Viewing trace timelines.
* Identifying slow operations.
* Investigating errors.
* Understanding service dependencies.

A typical architecture looks like this:

```text
Node.js Services
       |
       v
OpenTelemetry SDK
       |
       v
OTLP Exporter
       |
       v
OpenTelemetry Collector
       |
       v
Jaeger
       |
       v
Trace UI
```

Jaeger can receive OpenTelemetry data through supported ingestion protocols.

# 🗁 Trace Visualization with Grafana Tempo

Grafana Tempo is a distributed tracing backend designed to store and query traces.

It integrates with:

* OpenTelemetry.
* Grafana.
* Prometheus.
* Grafana Loki.

This integration makes it possible to navigate between metrics, logs, and traces.

For example:

```text
Grafana Dashboard
       |
       v
High API Latency
       |
       v
Related Trace
       |
       v
Slow Database Span
       |
       v
Correlated Application Logs
```

This workflow is useful for production troubleshooting.

# 🗁 Distributed Tracing Best Practices

* Instrument important service boundaries.
* Use OpenTelemetry where possible.
* Propagate trace context across services.
* Use consistent trace context propagation standards.
* Record useful span attributes.
* Record meaningful exceptions.
* Create spans around important operations.
* Avoid creating excessive spans.
* Configure sampling based on operational requirements.
* Correlate traces with logs and metrics.
* Monitor tracing infrastructure.
* Protect telemetry data.
* Avoid recording sensitive information.
* Use consistent service naming.
* Keep instrumentation overhead under control.
* Test tracing across synchronous and asynchronous workflows.

# 🗁 Common Distributed Tracing Mistakes

**Initializing instrumentation too late**

Automatic instrumentation may fail to capture operations if the relevant libraries are imported before the SDK initializes.

**Not propagating trace context**

Services may generate unrelated traces if trace context is not forwarded.

**Creating too many spans**

Excessive instrumentation increases telemetry volume and makes traces harder to understand.

**Recording sensitive attributes**

Trace metadata can expose confidential information.

**Using inconsistent service names**

Inconsistent naming makes service dependency analysis more difficult.

**Ignoring asynchronous workflows**

Queue consumers and background workers need trace context propagation too.

**Sampling too aggressively**

Important failures may be lost if sampling decisions are not designed carefully.

**Treating tracing as logging**

Traces represent operation relationships and timing, while logs record individual events.

# 🗁 Practical Exercise

Build a distributed tracing system for a small microservices application.

Your architecture should include:

* API Gateway.
* Authentication Service.
* Order Service.
* Payment Service.
* Notification Worker.
* Database.
* Message Queue.

Complete the following tasks:

* Install OpenTelemetry packages in each service.
* Initialize the SDK before application dependencies load.
* Configure automatic HTTP instrumentation.
* Create manual spans for important business operations.
* Add useful span attributes.
* Record exceptions and failed operations.
* Propagate trace context between HTTP services.
* Inject trace context into queue messages.
* Extract trace context in background workers.
* Configure an OTLP exporter.
* Set up an OpenTelemetry Collector.
* Connect a tracing backend such as Jaeger or Grafana Tempo.
* Search for a checkout trace.
* Identify the slowest operation.
* Correlate trace IDs with structured logs.
* Configure an appropriate sampling strategy.

Example expected trace:

```text
Trace: checkout-request

API Gateway                  30 ms
  |
  ├── Authentication         45 ms
  |
  └── Order Service         120 ms
        |
        ├── Database         35 ms
        |
        └── Payment Service 850 ms
              |
              └── Payment API 780 ms
```

The objective is to follow a request across multiple services and identify performance bottlenecks without manually correlating unrelated log files.

# 🗁 Knowledge Check

* What is distributed tracing?
* Why is distributed tracing important in microservices?
* What is a trace?
* What is a span?
* What is a trace ID?
* What is a span ID?
* What is a parent span?
* What is a trace timeline?
* How does trace context propagation work?
* What are the W3C `traceparent` and `tracestate` headers?
* How does distributed tracing differ from request logging?
* How does distributed tracing complement metrics?
* What is OpenTelemetry?
* What is the role of an OpenTelemetry SDK?
* What is an exporter?
* What is an OpenTelemetry Collector?
* What is manual instrumentation?
* What are span attributes and events?
* How should errors be recorded in spans?
* How is trace context propagated through message queues?
* What is trace sampling?
* What is the difference between head-based and tail-based sampling?
* What are Jaeger and Grafana Tempo?

# 🗁 Key Takeaways

* Distributed tracing follows requests across multiple services and components.
* A trace represents an entire operation, while spans represent individual operations.
* Trace IDs connect related spans, and span IDs identify individual operations.
* Parent-child relationships represent execution dependencies.
* Trace context propagation maintains trace continuity across services.
* OpenTelemetry provides vendor-neutral tracing instrumentation and telemetry collection.
* Manual instrumentation adds visibility into important business operations.
* Sampling controls trace collection volume.
* Jaeger and Grafana Tempo provide trace storage and visualization.
* Distributed tracing works best alongside structured logs and metrics.
* Effective tracing helps identify latency bottlenecks, failures, and service dependencies.

# 🗁 Further Reading

* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [OpenTelemetry Node.js Documentation](https://opentelemetry.io/docs/languages/js/)
* [OpenTelemetry Tracing Concepts](https://opentelemetry.io/docs/concepts/signals/traces/)
* [W3C Trace Context Specification](https://www.w3.org/TR/trace-context/)
* [Jaeger Documentation](https://www.jaegertracing.io/docs/)
* [Grafana Tempo Documentation](https://grafana.com/docs/tempo/latest/)
* [Zipkin Documentation](https://zipkin.io/)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
