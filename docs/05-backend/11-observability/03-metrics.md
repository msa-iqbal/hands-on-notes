# Metrics

Metrics are numerical measurements collected from an application, infrastructure, or system over time.

In backend development, metrics help developers understand application performance, resource utilization, traffic patterns, and system health.

Unlike logs, which record individual events, metrics represent measurable values that can be aggregated and analyzed over time.

For example, a backend application might collect:

```text
http_requests_total = 15000
http_request_duration_seconds = 0.245
active_connections = 120
memory_usage_bytes = 524288000
cpu_usage_percent = 65
```

These measurements help answer important operational questions:

* How many requests does the application receive?
* How many requests fail?
* How long do API requests take?
* How much memory does the application consume?
* How many database connections are active?
* Is the application becoming slower?
* Is the system approaching resource limits?

Metrics are one of the three fundamental pillars of observability, alongside logs and traces.

# 🗁 Why Metrics Matter

Metrics provide quantitative information about application behavior.

They are useful for:

* **Performance monitoring:** Measure latency, throughput, and resource usage.
* **Reliability monitoring:** Track errors, failures, and availability.
* **Capacity planning:** Understand resource consumption and growth.
* **Incident detection:** Identify abnormal system behavior.
* **Alerting:** Trigger notifications when predefined conditions occur.
* **Optimization:** Find performance bottlenecks.
* **Business monitoring:** Track orders, registrations, payments, and other business activities.

For example, if an API normally responds in 100 milliseconds but suddenly takes 2 seconds, latency metrics can reveal the performance degradation.

# 🗁 What Is a Metric?

A metric is a measurement associated with a particular characteristic of a system.

A metric generally includes:

* Metric name.
* Numeric value.
* Timestamp.
* Metric type.
* Labels or attributes.
* Optional metadata and units.

Example:

```text
http_requests_total{
  method="GET",
  route="/users",
  status="200"
} 1250
```

This measurement indicates that the application has recorded 1,250 successful GET requests to the `/users` route.

The labels provide additional dimensions for filtering and aggregation.

# 🗁 Metrics vs Logs vs Traces

Metrics, logs, and traces provide different perspectives on application behavior.

| Feature | Metrics | Logs | Traces |
| --- | --- | --- | --- |
| Data type | Numerical measurements | Individual event records | Request execution paths |
| Primary purpose | Measure system behavior | Explain events | Follow operations |
| Data volume | Usually relatively compact | Can be large | Depends on sampling and traffic |
| Aggregation | Excellent | Possible | Possible |
| Troubleshooting | Detect abnormal behavior | Investigate specific events | Identify slow operations |
| Example | Request latency | Payment failed | Checkout request across services |

Consider a slow API request:

* Metrics show that API latency increased.
* Logs show that a database operation failed.
* Traces show that the database operation consumed most of the request duration.

Together, they provide a more complete understanding of the problem.

# 🗁 Types of Metrics

Backend applications commonly collect several categories of metrics.

**Application Metrics**

Measure application-level behavior.

Examples:

```text
http_requests_total
http_errors_total
http_request_duration_seconds
active_users
orders_created_total
```

**Infrastructure Metrics**

Measure server and infrastructure resources.

Examples:

```text
cpu_usage_percent
memory_usage_bytes
disk_usage_bytes
network_receive_bytes
network_transmit_bytes
```

**Database Metrics**

Measure database performance and resource usage.

Examples:

```text
database_connections_active
database_query_duration_seconds
database_query_errors_total
database_connection_pool_waiting
```

**Business Metrics**

Measure important business activities.

Examples:

```text
orders_created_total
payments_completed_total
user_registrations_total
revenue_total
```

**Queue and Worker Metrics**

Measure asynchronous processing.

Examples:

```text
queue_messages_pending
queue_messages_processed_total
queue_processing_duration_seconds
worker_active_jobs
```

# 🗁 Metric Types

Metric types describe how measurements are represented and interpreted.

The most common metric types are:

* Counter.
* Gauge.
* Histogram.
* Summary.

Different monitoring systems use slightly different metric models. The following concepts are especially common in Prometheus-style monitoring.

# 🗁 Counter

A counter is a cumulative metric that can only increase or reset when the application restarts or the metric is recreated.

It is useful for measuring events that occur over time.

Examples:

* Total HTTP requests.
* Total failed requests.
* Total completed payments.
* Total processed messages.
* Total database errors.

Example:

```text
http_requests_total = 1000
```

After another request:

```text
http_requests_total = 1001
```

A counter should not be used to represent a value that naturally increases and decreases, such as active connections.

Prometheus provides functions such as `rate()` to calculate the per-second increase of counters.

Example PromQL:

```promql
rate(http_requests_total[5m])
```

This calculates the average per-second increase over the previous five minutes.

# 🗁 Gauge

A gauge represents a value that can increase or decrease.

It is useful for measuring current system conditions.

Examples:

* Active connections.
* Memory usage.
* CPU utilization.
* Queue size.
* Number of active workers.
* Current number of logged-in users.

Example:

```text
active_connections = 120
```

Later:

```text
active_connections = 95
```

A gauge represents the current measured state rather than a cumulative total.

# 🗁 Histogram

A histogram records observations and groups them into configurable buckets.

It is particularly useful for measuring distributions such as:

* HTTP request duration.
* Database query duration.
* Response sizes.
* Queue processing time.

For example, request durations might be distributed into these buckets:

| Duration | Number of requests |
| --- | ---: |
| Less than or equal to 0.1 seconds | 120 |
| Less than or equal to 0.25 seconds | 250 |
| Less than or equal to 0.5 seconds | 400 |
| Less than or equal to 1 second | 480 |
| Less than or equal to 2 seconds | 500 |

Prometheus histograms expose bucket counts, a total observation count, and a sum.

Example metric names:

```text
http_request_duration_seconds_bucket
http_request_duration_seconds_sum
http_request_duration_seconds_count
```

Histogram buckets are cumulative. A bucket with an upper bound of 0.5 seconds includes observations also counted in smaller buckets.

Histograms can be used to calculate quantiles with Prometheus queries.

Example:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

This estimates the 95th percentile request duration over the selected time window.

# 🗁 Summary

A summary records observations and calculates statistical quantiles over a configured observation window, depending on the implementation.

It commonly exposes:

* Quantile values.
* Sum of observations.
* Total observation count.

Example:

```text
http_request_duration_seconds{quantile="0.5"} 0.12
http_request_duration_seconds{quantile="0.9"} 0.45
http_request_duration_seconds{quantile="0.99"} 0.90
```

A summary can help understand latency distributions.

Unlike histogram buckets, summary quantiles are generally calculated inside the instrumented application. They cannot usually be accurately aggregated across multiple instances to calculate a global quantile.

Histograms are often preferable when quantiles must be calculated across distributed application instances.

# 🗁 Counter vs Gauge vs Histogram vs Summary

| Type | Behavior | Common use |
| --- | --- | --- |
| Counter | Only increases or resets | Total requests |
| Gauge | Increases and decreases | Active connections |
| Histogram | Records observations in buckets | Request latency |
| Summary | Records observations and quantiles | Latency statistics |

Choosing the correct metric type is essential for accurate monitoring.

# 🗁 Key Performance Indicators

A Key Performance Indicator (KPI) is a measurement used to evaluate how effectively a system or business achieves an objective.

Backend engineering commonly tracks technical KPIs such as:

* Request rate.
* Error rate.
* Average response time.
* P95 latency.
* P99 latency.
* CPU utilization.
* Memory consumption.
* Database query duration.
* Queue processing delay.

Business KPIs may include:

* Orders per minute.
* Successful payments.
* User registrations.
* Checkout completion rate.
* Revenue per hour.

A useful KPI should have a clear definition, measurement method, and operational purpose.

# 🗁 The Four Golden Signals

The Four Golden Signals are a practical framework for monitoring services.

They are:

**Latency**

Measures how long a request takes to complete.

Example:

```text
http_request_duration_seconds = 0.25
```

**Traffic**

Measures the amount of demand placed on a system.

Example:

```text
requests_per_second = 250
```

**Errors**

Measures the rate of failed requests.

Example:

```text
http_errors_per_second = 5
```

**Saturation**

Measures how close a system is to its resource limits.

Examples:

* CPU utilization.
* Memory pressure.
* Connection pool exhaustion.
* Queue backlog.

Monitoring these four signals provides a useful starting point for service health monitoring.

# 🗁 RED Method

The RED method is commonly used to monitor request-driven services.

It focuses on:

* **Rate:** Number of requests per second.
* **Errors:** Number or proportion of failed requests.
* **Duration:** Time required to process requests.

Example:

```text
Request rate: 250 requests/second
Error rate: 2%
Request duration P95: 350 ms
```

RED is particularly useful for APIs and microservices.

# 🗁 USE Method

The USE method focuses on resource utilization and bottlenecks.

It includes:

* **Utilization:** Percentage of a resource being used.
* **Saturation:** Amount of queued work or demand exceeding immediate capacity.
* **Errors:** Number of resource-related errors.

For example, when monitoring a database connection pool:

```text
Utilization: 90%
Saturation: 15 waiting requests
Errors: 3 connection acquisition failures
```

USE is useful for analyzing infrastructure and resource bottlenecks.

# 🗁 Prometheus

Prometheus is an open-source monitoring and alerting toolkit widely used for collecting and querying metrics.

It is commonly used with:

* Node.js.
* Express.js.
* NestJS.
* Kubernetes.
* Docker.
* Microservices.
* Infrastructure monitoring.

Prometheus collects metrics by periodically scraping HTTP endpoints exposed by monitored applications.

For example:

```text
http://localhost:3000/metrics
```

An application exposes its current metrics, and Prometheus collects them according to its scrape configuration.

Important Prometheus concepts include:

* Time-series data.
* Metric names.
* Labels.
* Scraping.
* Exporters.
* PromQL.
* Alert rules.
* Service discovery.

# 🗁 Installing Prometheus Client for Node.js

The `prom-client` library allows Node.js applications to expose Prometheus-compatible metrics.

Install it:

```bash
npm install prom-client
```

Create a metrics module:

```typescript
import {
  Registry,
  Counter,
  Gauge,
  Histogram,
  collectDefaultMetrics,
} from "prom-client";

export const register = new Registry();

register.setDefaultLabels({
  service: "backend-api",
});

collectDefaultMetrics({
  register,
});

export const httpRequestsTotal = new Counter({
  name: "http_requests_total",
  help: "Total number of HTTP requests",
  labelNames: ["method", "route", "status"],
  registers: [register],
});

export const activeRequests = new Gauge({
  name: "http_active_requests",
  help: "Number of currently active HTTP requests",
  registers: [register],
});

export const httpRequestDuration = new Histogram({
  name: "http_request_duration_seconds",
  help: "HTTP request duration in seconds",
  labelNames: ["method", "route", "status"],
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2, 5],
  registers: [register],
});
```

This module creates:

* A registry for metrics.
* Default process metrics.
* A counter for HTTP requests.
* A gauge for active requests.
* A histogram for HTTP request durations.

# 🗁 Exposing Metrics in Express.js

Create an Express application:

```typescript
import express from "express";

import {
  register,
  httpRequestsTotal,
  activeRequests,
  httpRequestDuration,
} from "./metrics";

const app = express();

app.use((req, res, next) => {
  const start = process.hrtime.bigint();

  activeRequests.inc();

  res.on("finish", () => {
    const duration =
      Number(process.hrtime.bigint() - start) / 1e9;

    const route = req.route?.path ?? "unmatched";

    const labels = {
      method: req.method,
      route,
      status: String(res.statusCode),
    };

    httpRequestsTotal.inc(labels);

    httpRequestDuration.observe(
      labels,
      duration
    );

    activeRequests.dec();
  });

  next();
});

app.get("/users", (req, res) => {
  res.json({
    users: [],
  });
});

app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);

  res.end(await register.metrics());
});

app.listen(3000);
```

The metrics endpoint exposes Prometheus-compatible data.

Example:

```text
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",route="/users",status="200",service="backend-api"} 25
```

This example demonstrates the basic instrumentation flow. In production, use route templates, ensure unmatched and error routes are handled appropriately, and avoid high-cardinality labels.

# 🗁 Collecting Default Node.js Metrics

The Prometheus client can collect process-level metrics automatically.

Example:

```typescript
import {
  collectDefaultMetrics,
  Registry,
} from "prom-client";

const register = new Registry();

collectDefaultMetrics({
  register,
});
```

Depending on the runtime and library version, default metrics can include:

* Process memory usage.
* CPU usage.
* Event loop behavior.
* Garbage collection statistics.
* Active resources.
* Node.js runtime information.

These metrics help identify resource-related problems.

# 🗁 Prometheus Scrape Configuration

Prometheus needs a configuration describing which targets should be monitored.

Example `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: backend-api
    static_configs:
      - targets:
          - localhost:3000
```

This configuration tells Prometheus to scrape the application's metrics endpoint every 15 seconds.

The default metrics path is `/metrics`.

Prometheus can monitor multiple applications by defining additional scrape jobs or using service discovery.

# 🗁 PromQL

PromQL is the Prometheus Query Language.

It allows developers to query and analyze collected time-series metrics.

**Retrieve a metric**

```promql
http_requests_total
```

**Calculate request rate**

```promql
rate(http_requests_total[5m])
```

**Calculate error rate**

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
```

**Calculate total requests by HTTP method**

```promql
sum by (method) (
  rate(http_requests_total[5m])
)
```

**Calculate P95 request latency**

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

**Check active requests**

```promql
http_active_requests
```

These queries are examples of common Prometheus monitoring operations.

# 🗁 Metrics in NestJS

NestJS applications can expose Prometheus metrics using `prom-client` and a dedicated controller.

Example service:

```typescript
import {
  Injectable,
} from "@nestjs/common";

import {
  Registry,
  Counter,
} from "prom-client";

@Injectable()
export class MetricsService {
  readonly register = new Registry();

  readonly requests = new Counter({
    name: "http_requests_total",
    help: "Total HTTP requests",
    labelNames: ["method", "status"],
    registers: [this.register],
  });

  async getMetrics(): Promise<string> {
    return this.register.metrics();
  }
}
```

Example controller:

```typescript
import {
  Controller,
  Get,
  Res,
} from "@nestjs/common";

import type { Response } from "express";

import {
  MetricsService,
} from "./metrics.service";

@Controller("metrics")
export class MetricsController {
  constructor(
    private readonly metricsService: MetricsService
  ) {}

  @Get()
  async getMetrics(
    @Res() response: Response
  ) {
    response.set(
      "Content-Type",
      this.metricsService.register.contentType
    );

    response.end(
      await this.metricsService.getMetrics()
    );
  }
}
```

Register the service and controller in the appropriate NestJS module.

For a production NestJS application, use middleware or an interceptor to instrument HTTP requests consistently. Also consider using a dedicated metrics integration package when it fits the application architecture.

# 🗁 Database Metrics

Database metrics help developers identify database performance problems.

Important measurements include:

| Metric | Description |
| --- | --- |
| Active connections | Currently active database connections |
| Idle connections | Available unused connections |
| Waiting connections | Requests waiting for a connection |
| Query duration | Time required to execute queries |
| Query errors | Failed database operations |
| Transaction count | Number of transactions |
| Connection pool usage | Resource consumption of the connection pool |

Example:

```text
database_connections_active = 35
database_connections_idle = 15
database_connections_waiting = 4
database_query_duration_seconds = 0.08
```

Database monitoring should combine application-level metrics with database-native monitoring.

# 🗁 Queue and Worker Metrics

Background processing systems should expose metrics that reveal queue health.

Important measurements include:

* Messages waiting in queues.
* Messages processed per second.
* Failed job count.
* Retry count.
* Job execution duration.
* Active workers.
* Oldest pending message age.

Example:

```text
queue_messages_pending = 150
queue_messages_processed_total = 25000
queue_messages_failed_total = 12
worker_active_jobs = 8
```

A growing queue backlog may indicate that producers are generating work faster than workers can process it.

# 🗁 Metric Labels and Cardinality

Labels add dimensions to metrics.

Example:

```text
http_requests_total{
  method="GET",
  status="200",
  route="/users"
}
```

The metric can now be filtered or grouped by method, status, or route.

However, every unique combination of label values creates a separate time series.

This is known as metric cardinality.

For example, using a user ID as a label can create a very large number of time series:

```text
http_requests_total{
  userId="user-100001"
}
```

This can increase memory usage, storage costs, and query complexity.

Avoid using highly variable values as metric labels, including:

* User IDs.
* Request IDs.
* Trace IDs.
* Email addresses.
* Session IDs.
* Raw URLs containing unique identifiers.

Prefer bounded values such as:

* HTTP method.
* HTTP status class.
* Service name.
* Route template.
* Environment.
* Operation type.

Use logs and traces for high-cardinality contextual information.

# 🗁 Service Level Indicators and Objectives

Service Level Indicators (SLIs) and Service Level Objectives (SLOs) provide a framework for measuring service reliability.

**SLI**

A Service Level Indicator is a quantitative measurement of a service characteristic.

Examples:

* Availability.
* Request latency.
* Successful request ratio.
* Processing delay.

**SLO**

A Service Level Objective is a target value for an SLI over a defined period.

Example:

```text
SLI:
Percentage of successful API requests.

SLO:
99.9% successful requests over 30 days.
```

If a service processes 1,000,000 requests during a measurement window, a 99.9% success target allows up to 1,000 failed requests, assuming all requests are included in the SLI definition.

SLOs help engineering teams make informed reliability decisions.

# 🗁 Error Budgets

An error budget represents the amount of unreliability permitted by an SLO.

For example:

```text
Availability SLO: 99.9%

Allowed failure rate: 0.1%
```

If the service exceeds its permitted failure budget, the team may need to prioritize reliability improvements over new feature development.

Error budgets connect monitoring measurements with engineering decisions.

# 🗁 Metrics Visualization with Grafana

Grafana is an open-source analytics and visualization platform.

It can connect to metric sources such as:

* Prometheus.
* Graphite.
* InfluxDB.
* OpenTelemetry-compatible backends.
* Cloud monitoring platforms.

Grafana dashboards display metrics through visual panels.

Examples include:

* Request rate over time.
* API latency.
* Error percentage.
* CPU usage.
* Memory consumption.
* Database connections.
* Queue backlog.

A dashboard provides a shared operational view of application health.

# 🗁 Metrics Collection Architecture

A typical metrics monitoring architecture looks like this:

```text
Backend Application
        |
        | Exposes /metrics
        v
   Prometheus
        |
        | Stores time-series data
        v
     Grafana
        |
        | Visualizes metrics
        v
    Dashboards

Prometheus
    |
    | Evaluates alert rules
    v
Alertmanager
    |
    v
Email / Slack / PagerDuty
```

Each component has a specific responsibility:

* Application instrumentation produces metrics.
* Prometheus collects and stores time-series measurements.
* Grafana visualizes metrics.
* Alertmanager handles alert notifications.

# 🗁 Metrics and Alerting

Metrics can be used to detect abnormal application conditions.

Example Prometheus alert rule:

```yaml
groups:
  - name: backend-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          clamp_min(sum(rate(http_requests_total[5m])), 1)
          > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High HTTP error rate detected
          description: More than 5% of requests are failing.
```

This rule detects an error ratio above 5% for five minutes.

In real deployments, define alert thresholds according to service objectives and traffic characteristics. Also ensure the metric labels and denominator correctly represent the intended request population.

# 🗁 Metrics Best Practices

* Monitor the Four Golden Signals.
* Use RED metrics for request-driven services.
* Use USE metrics for infrastructure resources.
* Choose appropriate metric types.
* Use consistent metric naming conventions.
* Include meaningful units in metric names where appropriate.
* Avoid high-cardinality labels.
* Monitor database and queue performance.
* Define meaningful SLIs and SLOs.
* Build dashboards around operational questions.
* Create actionable alerts.
* Avoid alerting on every minor fluctuation.
* Monitor the monitoring infrastructure itself.
* Combine metrics with logs and traces.
* Document metric definitions and ownership.

# 🗁 Common Metrics Mistakes

**Using counters for values that decrease**

Active connections should be represented by a gauge, not a counter.

**Ignoring metric cardinality**

Unbounded labels can create excessive time-series data.

**Monitoring too many irrelevant measurements**

Collecting metrics without a clear purpose can create noise and increase operational costs.

**Using averages alone for latency**

An average can hide slow requests affecting a small percentage of users. Track percentiles such as P95 and P99.

**Creating alerts without actionable thresholds**

Alerts should indicate conditions that require investigation or action.

**Ignoring business metrics**

Technical health does not necessarily represent business success. Important business operations should also be measured.

**Monitoring only infrastructure**

A server can have healthy CPU and memory usage while the application is failing. Monitor application behavior too.

# 🗁 Practical Exercise

Build a metrics monitoring system for a Node.js backend.

Your application should include:

* Express.js or NestJS.
* Prometheus client.
* Prometheus server.
* Grafana.
* Database integration.
* Background job processing.

Complete the following tasks:

* Install `prom-client`.
* Create a dedicated metrics module.
* Expose a `/metrics` endpoint.
* Collect default Node.js process metrics.
* Create an HTTP request counter.
* Create an active request gauge.
* Create a request duration histogram.
* Track failed HTTP requests.
* Track database connection usage.
* Track queue backlog.
* Configure Prometheus scraping.
* Connect Prometheus to Grafana.
* Build a request-rate dashboard.
* Build an error-rate dashboard.
* Build a latency dashboard.
* Configure a high-error-rate alert.
* Monitor metric cardinality.
* Document important metric definitions.

Example monitoring targets:

```text
HTTP request rate: Requests per second
HTTP error rate: Failed requests / Total requests
P95 latency: 95th percentile response duration
Active requests: Current in-flight requests
Database connections: Active database connections
Queue backlog: Pending messages
```

The objective is to build an observable backend that exposes measurable operational information and makes performance problems easier to detect.

# 🗁 Knowledge Check

* What are metrics in backend development?
* Why are metrics important for observability?
* How do metrics differ from logs and traces?
* What are application metrics?
* What are infrastructure metrics?
* What is a counter?
* What is a gauge?
* What is a histogram?
* What is a summary?
* What are the Four Golden Signals?
* What is the RED method?
* What is the USE method?
* What is Prometheus?
* What is `prom-client`?
* What is a metrics endpoint?
* What is PromQL?
* What are metric labels?
* What is metric cardinality?
* Why should user IDs and request IDs generally not be metric labels?
* What are SLIs and SLOs?
* What is an error budget?
* What is Grafana?
* How can metrics support alerting?

# 🗁 Key Takeaways

* Metrics are numerical measurements used to understand application and infrastructure behavior.
* Metrics complement logs and traces.
* Counters measure cumulative events, while gauges represent values that can increase or decrease.
* Histograms and summaries help describe measurement distributions.
* The Four Golden Signals are latency, traffic, errors, and saturation.
* RED and USE provide practical monitoring frameworks.
* Prometheus collects and queries time-series metrics.
* `prom-client` allows Node.js applications to expose Prometheus-compatible metrics.
* Grafana visualizes metrics through dashboards.
* Metric cardinality must be controlled.
* SLIs, SLOs, and error budgets connect operational measurements with reliability goals.
* Effective metrics improve performance monitoring, capacity planning, and incident detection.

# 🗁 Further Reading

* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
* [Prometheus Metric Types](https://prometheus.io/docs/concepts/metric_types/)
* [PromQL Documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/)
* [Prometheus Client for Node.js](https://github.com/siimon/prom-client)
* [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
* [OpenTelemetry Metrics](https://opentelemetry.io/docs/concepts/signals/metrics/)
