# OpenTelemetry

OpenTelemetry (OTel) is an open-source observability framework that provides standardized APIs, SDKs, and tools for generating, collecting, processing, and exporting telemetry data from applications.

It helps developers understand what is happening inside backend systems by collecting three major types of telemetry:

* **Traces:** Show how requests travel through an application and its dependencies.
* **Metrics:** Measure application and infrastructure behavior over time.
* **Logs:** Record application events and diagnostic information.

OpenTelemetry is designed to work across programming languages, frameworks, infrastructure platforms, and observability backends.

For example, a backend application might use OpenTelemetry to collect information about:

* Incoming HTTP requests.
* Database queries.
* Redis operations.
* Message queue processing.
* External API calls.
* Application errors.
* Request latency.
* Resource consumption.

The collected telemetry can be exported to observability platforms such as Jaeger, Grafana, Prometheus, and other compatible systems.

# 🗁 Why OpenTelemetry Matters

Modern backend applications frequently communicate with multiple services.

Consider an e-commerce application:

```text
Frontend
   |
   v
API Gateway
   |
   +---- User Service
   |
   +---- Product Service
   |
   +---- Order Service
             |
             +---- PostgreSQL
             |
             +---- Redis
             |
             +---- Payment Service
```

When a request fails, developers need to identify which component caused the problem.

Without distributed observability, investigating such failures can be difficult.

OpenTelemetry helps by providing standardized telemetry and context propagation across service boundaries.

Its benefits include:

* **Standardization:** Use consistent instrumentation across different applications.
* **Distributed tracing:** Follow requests across multiple services.
* **Vendor neutrality:** Export telemetry to different compatible platforms.
* **Automatic instrumentation:** Collect telemetry from supported libraries with minimal code changes.
* **Custom instrumentation:** Create application-specific spans, metrics, and events.
* **Context propagation:** Maintain trace context across HTTP and messaging boundaries.
* **Correlation:** Connect traces, metrics, and logs.
* **Portability:** Change observability backends without rewriting all application instrumentation.

# 🗁 What Is OpenTelemetry?

OpenTelemetry is commonly abbreviated as OTel.

It is a collection of specifications, APIs, SDKs, instrumentation libraries, and components.

Its major responsibilities include:

* Defining standard telemetry data models.
* Providing APIs for creating telemetry.
* Providing SDKs for processing telemetry.
* Supporting automatic and manual instrumentation.
* Propagating distributed tracing context.
* Exporting telemetry through standardized protocols.
* Supporting collectors for telemetry processing and routing.

OpenTelemetry does not function as a complete observability dashboard by itself.

It provides the instrumentation and telemetry pipeline. A separate observability backend typically stores, queries, visualizes, and analyzes the data.

# 🗁 OpenTelemetry Architecture

A typical OpenTelemetry architecture looks like this:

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
Telemetry Processing
        |
        v
OpenTelemetry Exporter
        |
        v
OpenTelemetry Collector
        |
        +---- Traces
        |
        +---- Metrics
        |
        +---- Logs
        |
        v
Observability Backend
        |
        +---- Jaeger
        |
        +---- Prometheus
        |
        +---- Grafana
        |
        +---- Other Platforms
```

The exact architecture depends on the application and deployment environment.

Some applications export telemetry directly to an observability backend. Others send telemetry to an OpenTelemetry Collector first.

# 🗁 OpenTelemetry Components

OpenTelemetry consists of several important components.

**OpenTelemetry API**

The API defines interfaces that application code and instrumentation libraries use to create telemetry.

It provides interfaces for:

* Tracing.
* Metrics.
* Context propagation.
* Baggage.

The API allows instrumentation to remain independent of a specific telemetry processing implementation.

**OpenTelemetry SDK**

The SDK provides the implementation behind the API.

It handles responsibilities such as:

* Creating and managing telemetry providers.
* Recording spans and measurements.
* Sampling traces.
* Processing telemetry.
* Configuring exporters.
* Managing resource information.

**Instrumentation Libraries**

Instrumentation libraries collect telemetry from application frameworks and third-party dependencies.

Examples include instrumentation for:

* Node.js HTTP.
* Express.
* Fastify.
* PostgreSQL.
* Redis.
* HTTP clients.
* Database drivers.

Instrumentation can be automatic or manual.

**Exporters**

Exporters send telemetry to external destinations.

Common export formats and protocols include:

* OTLP over HTTP.
* OTLP over gRPC.
* Prometheus exposition.
* Other supported backend-specific formats.

**OpenTelemetry Collector**

The Collector receives, processes, and exports telemetry.

It allows applications to send telemetry to a central processing component rather than configuring every application with multiple backend destinations.

# 🗁 Signals in OpenTelemetry

OpenTelemetry supports three primary telemetry signals.

# 🗁 Traces

A trace represents the complete journey of an operation through one or more components.

A trace contains spans.

Each span represents an individual operation.

Example:

```text
HTTP Request
    |
    v
API Gateway
    |
    v
Order Service
    |
    +---- Database Query
    |
    +---- Redis Lookup
    |
    v
Payment Service
    |
    v
HTTP Response
```

A trace can help answer:

* Which service handled the request?
* How long did each operation take?
* Which database query was slow?
* Where did an exception occur?
* Which service caused the overall delay?

Important trace concepts include:

* Trace ID.
* Span ID.
* Parent span ID.
* Span name.
* Start and end timestamps.
* Attributes.
* Events.
* Status.
* Context propagation.

# 🗁 Metrics

Metrics are numerical measurements collected over time.

Common backend metrics include:

* Request count.
* Error count.
* Request duration.
* Active connections.
* Memory usage.
* CPU utilization.
* Queue depth.
* Database connection pool usage.

OpenTelemetry provides a metrics API for creating and recording measurements.

Common instrument types include:

| Instrument | Purpose | Example |
| --- | --- | --- |
| Counter | Records cumulative increases | Total HTTP requests |
| UpDownCounter | Records increases and decreases | Active connections |
| Gauge | Records current values | Current memory usage |
| Histogram | Records value distributions | Request duration |

The exact instrument availability and recommended usage depend on the language SDK and specification version.

# 🗁 Logs

Logs record events that occur during application execution.

Examples:

```json
{
  "timestamp": "2026-11-22T10:30:00Z",
  "severity": "ERROR",
  "service": "order-service",
  "message": "Payment processing failed",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

OpenTelemetry defines a standard log data model and supports integration with logging systems.

Correlating logs with trace and span IDs allows developers to move from a distributed trace to the corresponding application log records.

# 🗁 OpenTelemetry vs Traditional Monitoring Tools

OpenTelemetry and monitoring platforms serve different purposes.

| OpenTelemetry | Observability Backend |
| --- | --- |
| Instruments applications | Stores telemetry |
| Defines telemetry APIs | Provides querying |
| Collects and exports signals | Provides dashboards |
| Supports context propagation | Provides visualization |
| Offers vendor-neutral instrumentation | Provides alerting and analysis |

For example:

* OpenTelemetry instruments a Node.js application.
* The OpenTelemetry Collector receives telemetry.
* Prometheus stores and queries metrics.
* Jaeger stores and visualizes traces.
* Grafana provides dashboards and cross-source analysis.

# 🗁 OpenTelemetry in Node.js

OpenTelemetry provides Node.js packages for instrumentation and telemetry export.

A typical Node.js setup includes:

```bash
npm install \
  @opentelemetry/api \
  @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/exporter-metrics-otlp-http \
  @opentelemetry/resources \
  @opentelemetry/semantic-conventions
```

These packages provide:

* The OpenTelemetry API.
* The Node.js SDK.
* Automatic instrumentation.
* OTLP trace export.
* OTLP metric export.
* Resource configuration.
* Standard semantic conventions.

Use compatible package versions and consult the official OpenTelemetry JavaScript documentation when configuring a project.

# 🗁 Setting Up OpenTelemetry in Node.js

OpenTelemetry initialization should happen before importing the application modules that need automatic instrumentation.

Create:

```text
src/
  instrumentation.ts
  app.ts
  server.ts
```

The instrumentation file initializes the telemetry SDK.

Example:

```typescript
// instrumentation.ts

import { NodeSDK } from "@opentelemetry/sdk-node";

import {
  getNodeAutoInstrumentations,
} from "@opentelemetry/auto-instrumentations-node";

import {
  OTLPTraceExporter,
} from "@opentelemetry/exporter-trace-otlp-http";

import {
  OTLPMetricExporter,
} from "@opentelemetry/exporter-metrics-otlp-http";

import {
  PeriodicExportingMetricReader,
} from "@opentelemetry/sdk-metrics";

import {
  resourceFromAttributes,
} from "@opentelemetry/resources";

import {
  ATTR_SERVICE_NAME,
  ATTR_SERVICE_VERSION,
  ATTR_DEPLOYMENT_ENVIRONMENT_NAME,
} from "@opentelemetry/semantic-conventions";

const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: "backend-api",
    [ATTR_SERVICE_VERSION]: "1.0.0",
    [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]:
      process.env.NODE_ENV ?? "development",
  }),

  traceExporter: new OTLPTraceExporter({
    url:
      process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT ??
      "http://localhost:4318/v1/traces",
  }),

  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter({
      url:
        process.env.OTEL_EXPORTER_OTLP_METRICS_ENDPOINT ??
        "http://localhost:4318/v1/metrics",
    }),

    exportIntervalMillis: 10000,
  }),

  instrumentations: [
    getNodeAutoInstrumentations(),
  ],
});

sdk.start();

async function shutdownTelemetry() {
  await sdk.shutdown();
}

process.once("SIGTERM", () => {
  void shutdownTelemetry();
});

process.once("SIGINT", () => {
  void shutdownTelemetry();
});
```

This example configures trace and metric exporters over OTLP HTTP.

The exporter endpoints should point to a compatible OTLP receiver.

The OpenTelemetry Collector is commonly used as that receiver.

# 🗁 Loading Instrumentation Before the Application

The instrumentation module must load before the application and its instrumented dependencies.

For a compiled Node.js application:

```bash
node --import ./dist/instrumentation.js ./dist/server.js
```

The exact startup command depends on the module system, build output, and Node.js version.

For applications using TypeScript directly during development, configure the runtime so the instrumentation module executes before the application entry point.

# 🗁 Creating an Express Application

Example:

```typescript
// app.ts

import express from "express";

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Backend API",
  });
});

app.get("/users/:id", async (req, res) => {
  res.json({
    userId: req.params.id,
  });
});

export default app;
```

Server:

```typescript
// server.ts

import app from "./app";

const port = Number(process.env.PORT ?? 3000);

app.listen(port, () => {
  console.log(`Server listening on port ${port}`);
});
```

Automatic instrumentation can collect information about supported incoming HTTP requests and supported dependencies.

The exact telemetry generated depends on the installed instrumentation packages and their configuration.

# 🗁 Automatic Instrumentation

Automatic instrumentation collects telemetry from supported libraries without requiring developers to manually create spans for every operation.

For example, Node.js automatic instrumentation can support:

* HTTP requests.
* Express routes.
* PostgreSQL queries.
* Redis commands.
* Supported HTTP clients.
* Other instrumented libraries.

This significantly reduces repetitive instrumentation code.

However, automatic instrumentation does not automatically understand every business operation.

Developers should still add manual instrumentation around important application workflows.

# 🗁 Manual Instrumentation

Manual instrumentation allows developers to create custom spans for important application operations.

Consider an order-processing service.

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
        // Perform order creation.

        span.setAttribute(
          "order.type",
          "standard"
        );

        return {
          status: "created",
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

This creates a custom span named `create-order`.

The span can contain attributes, events, status information, and exception records.

# 🗁 Span Attributes

Attributes provide additional information about a span.

Example:

```typescript
span.setAttribute(
  "order.id",
  "order-123"
);

span.setAttribute(
  "order.payment_method",
  "card"
);

span.setAttribute(
  "order.total",
  149.99
);
```

Attributes help filter and analyze traces.

Prefer standardized semantic conventions when available.

Avoid recording sensitive values such as passwords, access tokens, payment credentials, or personal information that should not be included in telemetry.

# 🗁 Span Events

Span events represent meaningful occurrences during an operation.

Example:

```typescript
span.addEvent(
  "payment-validation-started"
);

span.addEvent(
  "payment-validation-completed",
  {
    "payment.provider": "example-provider",
  }
);
```

Events are useful for recording important moments without creating separate spans for every minor operation.

# 🗁 Span Status

A span can represent successful or unsuccessful execution.

Example:

```typescript
import {
  SpanStatusCode,
} from "@opentelemetry/api";

span.setStatus({
  code: SpanStatusCode.ERROR,
  message: "Payment processing failed",
});
```

Successful operations generally use the default unset status unless an explicit status is needed.

Avoid marking every business-level rejection as a technical error. The status should accurately represent the operation's failure semantics.

# 🗁 Resource Attributes

A resource describes the entity producing telemetry.

Examples include:

* Service name.
* Service version.
* Deployment environment.
* Host name.
* Container information.
* Cloud provider.
* Kubernetes namespace.

Example:

```typescript
{
  "service.name": "order-service",
  "service.version": "1.2.0",
  "deployment.environment.name": "production"
}
```

Resource attributes help identify telemetry sources and filter data across environments.

# 🗁 Semantic Conventions

Semantic conventions define standardized names and structures for telemetry attributes.

For example, HTTP instrumentation should use standardized HTTP-related attributes rather than inventing inconsistent names for every service.

Benefits include:

* Consistent telemetry.
* Easier querying.
* Better compatibility between tools.
* Simplified dashboard development.
* Improved cross-service analysis.

Use the current OpenTelemetry semantic conventions rather than creating custom names for attributes that already have standard definitions.

# 🗁 Context Propagation

Context propagation allows trace information to travel across application boundaries.

Consider:

```text
Service A
   |
   | HTTP Request
   v
Service B
   |
   | HTTP Request
   v
Service C
```

Without context propagation, each service might generate an unrelated trace.

With context propagation, the services can participate in the same distributed trace.

OpenTelemetry commonly uses the W3C Trace Context standard.

The `traceparent` header carries trace and parent-span information.

Example:

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

This allows downstream services to continue the existing trace.

# 🗁 Context Propagation Across HTTP

When compatible HTTP instrumentation is enabled, OpenTelemetry can automatically inject and extract trace context for supported HTTP operations.

For manually instrumented integrations, context propagation can be performed through the OpenTelemetry propagator API.

Example:

```typescript
import {
  propagation,
  context,
} from "@opentelemetry/api";

const headers: Record<string, string> = {};

propagation.inject(
  context.active(),
  headers
);

console.log(headers);
```

The generated headers can be forwarded with an outgoing request.

In normal applications, use supported HTTP instrumentation or the relevant context-propagation integration rather than manually implementing propagation everywhere.

# 🗁 Context Propagation in Message Queues

Distributed tracing also needs to work across asynchronous messaging systems.

Consider:

```text
Order Service
     |
     v
Message Broker
     |
     v
Worker Service
```

The producer should inject trace context into message metadata.

The consumer should extract that context when processing the message.

This connects message production and consumption to the distributed trace.

OpenTelemetry provides messaging instrumentation and propagation mechanisms for supported messaging libraries.

For custom integrations, use the OpenTelemetry propagator API to inject and extract context from message headers.

# 🗁 Baggage

Baggage is a mechanism for propagating additional key-value metadata across distributed services.

Example:

```text
tenant.id = tenant-123
request.region = asia
```

Baggage can carry contextual information that downstream services may need.

However, baggage is not a replacement for span attributes.

Use span attributes for telemetry associated with a specific span.

Use baggage when metadata must be propagated across service boundaries.

Avoid putting secrets, credentials, or sensitive personal information in baggage because it may travel across multiple services.

# 🗁 OpenTelemetry Collector

The OpenTelemetry Collector is a vendor-neutral component for receiving, processing, and exporting telemetry.

Its major responsibilities include:

* Receiving telemetry from applications.
* Processing telemetry.
* Filtering telemetry.
* Batching telemetry.
* Adding or modifying attributes.
* Exporting telemetry to observability backends.

A Collector is especially useful in distributed systems with many application instances.

# 🗁 Collector Architecture

The Collector pipeline consists of three primary components:

**Receivers**

Receivers accept telemetry from applications and other systems.

Examples:

* OTLP receiver.
* Prometheus receiver.
* Jaeger receiver.
* Host metrics receiver.

**Processors**

Processors modify, filter, batch, or enrich telemetry.

Examples:

* Batch processor.
* Memory limiter processor.
* Attributes processor.
* Resource processor.
* Filter processor.

**Exporters**

Exporters send telemetry to external destinations.

Examples:

* OTLP exporter.
* Debug exporter.
* Prometheus exporter.
* Supported backend-specific exporters.

The Collector pipeline looks like this:

```text
Applications
     |
     v
  Receivers
     |
     v
  Processors
     |
     v
  Exporters
     |
     v
Observability Backends
```

# 🗁 Collector Configuration

Example OpenTelemetry Collector configuration:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 400
    spike_limit_mib: 100

  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]

    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]

    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
```

This configuration receives OTLP telemetry over gRPC and HTTP, processes it, and writes diagnostic output.

The debug exporter is useful for development and troubleshooting. Production deployments should configure exporters that send telemetry to the intended storage or observability platform.

# 🗁 Running the Collector with Docker

A Collector can run as a separate container.

Example:

```bash
docker run -d \
  --name otel-collector \
  -p 4317:4317 \
  -p 4318:4318 \
  -v ./otel-collector-config.yaml:/etc/otelcol/config.yaml:ro \
  otel/opentelemetry-collector:latest \
  --config=/etc/otelcol/config.yaml
```

This example uses the core Collector distribution.

Some receivers, processors, and exporters are available only in specific Collector distributions or custom builds. Verify that the selected distribution includes every component used in the configuration.

For production, use a pinned image version rather than relying on the `latest` tag.

# 🗁 OpenTelemetry Protocol (OTLP)

OTLP is the native protocol used to transport OpenTelemetry telemetry data.

It supports:

* Traces.
* Metrics.
* Logs.

OTLP supports two common transport options:

| Transport | Typical Port | Description |
| --- | ---: | --- |
| OTLP/gRPC | 4317 | Uses gRPC |
| OTLP/HTTP | 4318 | Uses HTTP |

Common OTLP HTTP endpoints include:

```text
/v1/traces
/v1/metrics
/v1/logs
```

OTLP makes it possible to send telemetry to compatible collectors and backends using a standardized protocol.

# 🗁 OpenTelemetry and Distributed Systems

Distributed systems benefit significantly from standardized telemetry.

Consider an application with several services:

```text
                  API Gateway
                       |
          +------------+------------+
          |            |            |
          v            v            v
      User Service  Order Service  Product Service
                       |
                       v
                 Payment Service
                       |
                       v
                   PostgreSQL
```

OpenTelemetry can help developers:

* Trace requests across services.
* Identify slow operations.
* Correlate application logs.
* Measure service latency.
* Detect failing dependencies.
* Investigate distributed errors.
* Understand asynchronous processing.

A distributed trace can reveal that a slow API request was actually caused by a database query or an external payment provider.

# 🗁 Correlating Logs and Traces

Logs and traces become more useful when they share correlation information.

A structured log can include:

```json
{
  "level": "error",
  "message": "Order creation failed",
  "service": "order-service",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

This allows developers to locate the corresponding trace using the trace ID.

In Node.js applications, OpenTelemetry context can be used to associate active trace and span identifiers with log records.

For production applications, configure the logging integration to preserve these fields consistently.

# 🗁 Sampling

Sampling controls how much trace data an application records and exports.

Recording every trace in a high-traffic system can increase:

* Storage requirements.
* Network traffic.
* Processing overhead.
* Observability costs.

Sampling helps control telemetry volume.

Common strategies include:

**Always On Sampling**

Records every eligible trace.

Useful for development and low-volume systems.

**Always Off Sampling**

Does not record sampled traces.

Useful only in special circumstances.

**Trace ID Ratio Sampling**

Records a configured proportion of traces.

For example:

```text
Sampling Ratio = 0.10

Approximately 10% of eligible traces are sampled.
```

**Parent-Based Sampling**

Uses the parent span's sampling decision when determining whether a child span should be sampled.

This helps maintain consistent sampling decisions across distributed services.

**Tail Sampling**

Evaluates completed traces and makes sampling decisions using information gathered across the trace.

For example, a Collector can retain traces containing errors or unusually high latency while dropping many ordinary traces.

Tail sampling requires additional Collector processing and appropriate configuration.

# 🗁 OpenTelemetry and Security

Telemetry can contain sensitive operational information.

Security practices include:

* Never record passwords or access tokens.
* Avoid collecting sensitive personal information.
* Protect Collector endpoints.
* Use authentication and TLS where appropriate.
* Restrict access to telemetry backends.
* Avoid exposing internal service metadata publicly.
* Apply data-retention policies.
* Filter sensitive attributes before exporting telemetry.
* Avoid including full request bodies by default.
* Monitor telemetry pipeline access.

Telemetry should be treated as operational data that may contain confidential information.

# 🗁 OpenTelemetry Deployment Patterns

There are several common ways to deploy the Collector.

**Agent Pattern**

A Collector runs close to the application, commonly as a sidecar or host-level agent.

```text
Application
    |
    v
Local Collector
    |
    v
Central Observability Backend
```

Advantages:

* Local telemetry collection.
* Reduced application configuration complexity.
* Centralized processing beyond the application.

**Gateway Pattern**

A centralized Collector receives telemetry from multiple application instances.

```text
Application A ----+
                  |
Application B ----+----> Collector Gateway
                  |             |
Application C ----+             v
                         Observability Backend
```

Advantages:

* Centralized processing.
* Easier routing.
* Shared filtering and batching.
* Centralized export configuration.

**Agent and Gateway Pattern**

Large systems may combine local Collectors with centralized gateway Collectors.

```text
Application A          Application B
     |                      |
     v                      v
Local Collector         Local Collector
     |                      |
     +----------+-----------+
                |
                v
        Gateway Collector
                |
                v
      Observability Backend
```

This architecture provides flexibility for larger distributed environments.

# 🗁 OpenTelemetry Best Practices

* Initialize telemetry before importing instrumented application modules.
* Use standard semantic conventions.
* Prefer automatic instrumentation for supported libraries.
* Add manual spans around important business operations.
* Propagate context across HTTP and messaging boundaries.
* Use resource attributes to identify services and environments.
* Correlate logs with trace and span identifiers.
* Configure sampling based on traffic and observability requirements.
* Use batching to improve export efficiency.
* Protect Collector endpoints.
* Avoid recording secrets and sensitive information.
* Monitor Collector health and export failures.
* Pin compatible package and Collector versions.
* Use a separate Collector for centralized telemetry processing when appropriate.
* Test telemetry delivery before deploying to production.

# 🗁 Common OpenTelemetry Mistakes

**Initializing instrumentation too late**

Automatic instrumentation may miss dependencies imported before the SDK is initialized.

**Assuming OpenTelemetry is a storage backend**

OpenTelemetry provides telemetry instrumentation and collection components. A compatible backend is still needed for storage and analysis.

**Using inconsistent attribute names**

Custom naming without semantic conventions makes telemetry harder to query and correlate.

**Not propagating context**

Distributed requests may appear as unrelated traces when context is not propagated correctly.

**Recording sensitive information**

Telemetry can expose credentials, personal information, and internal infrastructure details.

**Exporting excessive telemetry**

Uncontrolled tracing can increase costs and consume unnecessary resources.

**Ignoring Collector failures**

Telemetry may be lost or delayed if the Collector cannot receive or export data.

**Depending entirely on automatic instrumentation**

Automatic instrumentation does not replace custom instrumentation for important business workflows.

# 🗁 Practical Exercise

Build a complete OpenTelemetry observability pipeline for a backend application.

Your environment should include:

* Node.js or NestJS.
* Express or Fastify.
* PostgreSQL.
* Redis.
* RabbitMQ.
* OpenTelemetry SDK.
* OpenTelemetry Collector.
* Jaeger.
* Prometheus.
* Grafana.

Complete the following tasks:

* Initialize the OpenTelemetry SDK.
* Configure automatic HTTP instrumentation.
* Add database instrumentation.
* Add Redis instrumentation.
* Create a custom span for order processing.
* Add useful span attributes.
* Record exceptions in spans.
* Configure resource attributes.
* Configure OTLP trace export.
* Configure OTLP metric export.
* Run an OpenTelemetry Collector.
* Configure Collector receivers.
* Configure Collector processors.
* Configure Collector exporters.
* Export traces to Jaeger.
* Export metrics to Prometheus through a supported Collector configuration.
* Build a Grafana dashboard.
* Correlate logs with trace IDs.
* Propagate context between HTTP services.
* Propagate context through a message queue.
* Configure trace sampling.
* Simulate a slow database query.
* Simulate a failed payment operation.
* Investigate both problems using distributed traces.

Expected architecture:

```text
                 Backend API
                      |
                      v
                OpenTelemetry
                      |
                      v
              OpenTelemetry Collector
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Jaeger    Prometheus    Log Backend
          |           |           |
          +-----------+-----------+
                      |
                      v
                   Grafana
```

The objective is to build a vendor-neutral observability pipeline that provides distributed tracing, metrics, and logs for a realistic backend system.

# 🗁 Knowledge Check

* What is OpenTelemetry?
* Why is OpenTelemetry important?
* What are the three primary telemetry signals?
* What is the difference between the OpenTelemetry API and SDK?
* What are instrumentation libraries?
* What is an exporter?
* What is an OpenTelemetry Collector?
* What are Collector receivers, processors, and exporters?
* What is OTLP?
* What are the default OTLP/gRPC and OTLP/HTTP ports?
* What is automatic instrumentation?
* What is manual instrumentation?
* What is a span?
* What are span attributes and events?
* What are resource attributes?
* What are semantic conventions?
* What is context propagation?
* What is the W3C Trace Context standard?
* What is the `traceparent` header?
* What is baggage?
* How does tracing work across message queues?
* What is sampling?
* What is tail sampling?
* What is the difference between an agent and gateway Collector deployment?
* How can logs be correlated with traces?
* Why should sensitive information be excluded from telemetry?

# 🗁 Key Takeaways

* OpenTelemetry is an open-source, vendor-neutral observability framework.
* It standardizes instrumentation and telemetry collection.
* Its three primary signals are traces, metrics, and logs.
* The API defines instrumentation interfaces, while the SDK implements telemetry processing.
* Automatic instrumentation collects telemetry from supported libraries.
* Manual instrumentation provides visibility into business-specific operations.
* Context propagation connects distributed operations into coherent traces.
* OTLP provides a standard protocol for transporting telemetry.
* The OpenTelemetry Collector receives, processes, and exports telemetry.
* Sampling controls trace volume and observability costs.
* Resource attributes and semantic conventions improve consistency.
* Proper security and filtering protect sensitive telemetry.
* OpenTelemetry integrates with observability platforms rather than replacing their storage and visualization capabilities.

# 🗁 Further Reading

* [OpenTelemetry Official Documentation](https://opentelemetry.io/docs/)
* [OpenTelemetry Concepts](https://opentelemetry.io/docs/concepts/)
* [OpenTelemetry JavaScript Documentation](https://opentelemetry.io/docs/languages/js/)
* [OpenTelemetry Node.js Getting Started](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/)
* [OpenTelemetry Collector Documentation](https://opentelemetry.io/docs/collector/)
* [OpenTelemetry Protocol Specification](https://opentelemetry.io/docs/specs/otlp/)
* [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
* [W3C Trace Context Specification](https://www.w3.org/TR/trace-context/)
* [Jaeger Documentation](https://www.jaegertracing.io/docs/)
* [Prometheus Documentation](https://prometheus.io/docs/)
