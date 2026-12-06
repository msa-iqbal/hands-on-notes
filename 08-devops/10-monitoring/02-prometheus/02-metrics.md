# Prometheus Metrics

Metrics are the foundation of Prometheus monitoring. They provide numerical measurements that describe the behavior, performance, availability, and resource consumption of applications and infrastructure.

Prometheus collects metrics from monitored targets, stores them as time-series data, and makes them available for analysis through PromQL.

Understanding metric types, naming conventions, labels, instrumentation, and collection behavior is essential for building reliable monitoring systems.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How Prometheus metrics are structured.
* The four fundamental metric types.
* Metric naming conventions.
* Labels and time-series cardinality.
* Metric exposition formats.
* Application metric instrumentation.
* Exporter metrics.
* Metric collection and storage.
* Common metric design practices.

# 🗁 Understanding Prometheus Metrics

### 🖆 What Is a Metric?

A metric is a numerical measurement that describes a particular aspect of a system.

Examples:

```text
http_requests_total 12500
process_cpu_seconds_total 152.42
process_resident_memory_bytes 52428800
active_connections 25
```

Metrics help engineers understand how systems behave over time.

They can answer questions such as:

* How many requests does an application receive?
* How much CPU does a server consume?
* How many connections are currently active?
* How frequently do application errors occur?
* How long do requests take to complete?

### 🖆 Metric Structure

A Prometheus metric sample consists of:

* Metric name.
* Optional labels.
* Timestamp.
* Numerical value.

Example:

```text
http_requests_total{
    method="GET",
    status="200",
    service="api"
} 12500
```

This sample represents 12,500 HTTP requests matching the specified label combination.

The timestamp is normally assigned when Prometheus scrapes the metric, unless an explicit timestamp is provided.

### 🖆 Time Series

A time series is identified by its metric name and complete set of labels.

For example:

```text
http_requests_total{method="GET",status="200"} 100
http_requests_total{method="POST",status="200"} 50
http_requests_total{method="GET",status="500"} 5
```

These are three distinct time series.

As Prometheus collects new samples, each series develops a historical sequence of measurements.

# 🗁 Prometheus Metric Types

### 🖆 Counter

A counter is a cumulative metric that can only increase or reset to zero when the process restarts.

It is commonly used to measure events that accumulate over time.

Examples:

* Total HTTP requests.
* Total failed requests.
* Total database queries.
* Total processed messages.
* Total application exceptions.

Example:

```text
http_requests_total 15000
```

After another 100 requests:

```text
http_requests_total 15100
```

Counters are particularly useful with PromQL functions such as `rate()` and `increase()`.

Example:

```promql
rate(http_requests_total[5m])
```

This calculates the per-second average increase over the last five minutes.

A counter should not be used to represent a value that naturally increases and decreases.

### 🖆 Gauge

A gauge represents a value that can increase or decrease.

It is commonly used to measure current system state.

Examples:

* CPU utilization.
* Memory usage.
* Active connections.
* Queue length.
* Temperature.
* Number of running processes.

Example:

```text
active_connections 42
```

If five connections close:

```text
active_connections 37
```

Gauges are useful for observing current values.

Example:

```promql
memory_usage_bytes
```

For a gauge, use functions appropriate to its meaning rather than automatically applying counter-oriented functions such as `rate()`.

### 🖆 Histogram

A histogram samples observations and groups them into configurable buckets.

It is commonly used to measure:

* HTTP request duration.
* Database query duration.
* Response sizes.
* Job execution time.
* Message processing duration.

Example metric family:

```text
http_request_duration_seconds_bucket{le="0.1"} 120
http_request_duration_seconds_bucket{le="0.5"} 450
http_request_duration_seconds_bucket{le="1"} 490
http_request_duration_seconds_bucket{le="+Inf"} 500

http_request_duration_seconds_sum 85.5
http_request_duration_seconds_count 500
```

Important components:

* `_bucket`: Number of observations less than or equal to a bucket boundary.
* `_sum`: Sum of all observed values.
* `_count`: Total number of observations.

Buckets are cumulative.

For example, the bucket with `le="0.5"` includes observations also counted in the `le="0.1"` bucket.

Histograms support aggregation across multiple application instances.

Example percentile calculation:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

This estimates the 95th percentile from classic histogram buckets.

### 🖆 Summary

A summary also samples observations and exposes a count and sum.

It may additionally calculate quantiles inside the instrumented application.

Example:

```text
http_request_duration_seconds{quantile="0.5"} 0.12
http_request_duration_seconds{quantile="0.9"} 0.45
http_request_duration_seconds_sum 85.5
http_request_duration_seconds_count 500
```

Summary quantiles are calculated over a configured observation window in the client implementation.

Unlike histogram buckets, summary quantiles generally cannot be aggregated meaningfully across multiple instances.

### 🖆 Metric Type Comparison

| Metric type | Behavior | Typical purpose |
|---|---|---|
| Counter | Increases or resets | Total requests |
| Gauge | Increases and decreases | Current memory usage |
| Histogram | Groups observations into buckets | Latency distributions |
| Summary | Calculates observation statistics | Application-level quantiles |

# 🗁 Metric Naming Conventions

### 🖆 Naming Principles

Good metric names should communicate what is being measured.

Recommended conventions:

* Use lowercase letters.
* Separate words with underscores.
* Include the measurement unit.
* Use `_total` for cumulative counters.
* Use descriptive names.
* Avoid ambiguous abbreviations.
* Use consistent naming across services.

Examples:

```text
http_requests_total
http_request_duration_seconds
process_cpu_seconds_total
node_memory_available_bytes
database_connections_active
```

### 🖆 Include Units

Metric names should include the relevant unit when applicable.

Examples:

```text
request_duration_seconds
memory_usage_bytes
network_transmit_bytes_total
temperature_celsius
```

Using consistent units makes queries and comparisons easier.

Prefer seconds for durations and bytes for storage-related measurements.

### 🖆 Counter Naming

Counter names commonly end with `_total`.

Examples:

```text
http_requests_total
database_queries_total
messages_processed_total
application_errors_total
```

The suffix communicates that the metric represents a cumulative count.

### 🖆 Avoid Ambiguous Names

Poor examples:

```text
requests
usage
time
size
```

Better examples:

```text
http_requests_total
cpu_usage_ratio
request_duration_seconds
file_size_bytes
```

# 🗁 Labels and Dimensions

### 🖆 What Are Labels?

Labels are key-value pairs attached to a metric.

They allow the same metric name to represent measurements from different dimensions.

Example:

```text
http_requests_total{
    method="GET",
    status="200",
    service="api"
} 12500
```

This metric can be filtered by HTTP method, status code, or service.

### 🖆 Multiple Label Combinations

Consider:

```text
http_requests_total{method="GET",status="200"} 1200
http_requests_total{method="GET",status="500"} 20
http_requests_total{method="POST",status="200"} 800
http_requests_total{method="POST",status="500"} 10
```

Each unique label combination represents a separate time series.

This makes metrics flexible and supports detailed analysis.

### 🖆 Common Label Dimensions

Useful dimensions include:

| Label | Example values |
|---|---|
| `service` | `api`, `payment` |
| `method` | `GET`, `POST` |
| `status` | `200`, `404`, `500` |
| `environment` | `production`, `staging` |
| `region` | `asia`, `europe` |
| `instance` | `server-01`, `server-02` |

Choose dimensions that help answer meaningful operational questions.

### 🖆 Label Cardinality

Cardinality refers to the number of unique time series generated by metric names and their label combinations.

Consider:

```text
http_requests_total{
    method="GET",
    status="200",
    user_id="12345"
}
```

If an application serves millions of users, using `user_id` as a label can create an enormous number of time series.

This may cause:

* Increased memory usage.
* Higher storage consumption.
* More expensive queries.
* Increased ingestion overhead.
* Performance degradation.

Avoid high-cardinality labels such as:

* User IDs.
* Email addresses.
* Session IDs.
* Request IDs.
* Trace IDs.
* Unbounded URL paths.
* Arbitrary error messages.

Use bounded labels such as HTTP methods, status codes, service names, and deployment environments.

### 🖆 Label Values and Missing Labels

Labels should be applied consistently.

For example, these are separate time series:

```text
http_requests_total{method="GET"}
http_requests_total{method="GET",status="200"}
```

A missing label is not equivalent to a label with an empty value.

Define consistent label schemas to avoid confusing query behavior and unnecessary series variations.

# 🗁 Prometheus Metric Exposition

### 🖆 Metrics Endpoint

Prometheus commonly collects metrics from HTTP endpoints.

A typical endpoint is:

```text
http://localhost:9100/metrics
```

The endpoint returns metric data in a supported exposition format.

Example:

```text
# HELP process_cpu_seconds_total Total CPU time consumed by the process.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 152.42

# HELP active_connections Number of active connections.
# TYPE active_connections gauge
active_connections 25
```

### 🖆 HELP Metadata

The `HELP` line provides a human-readable description of a metric.

Example:

```text
# HELP http_requests_total Total number of HTTP requests.
```

It helps engineers understand the purpose of the metric.

### 🖆 TYPE Metadata

The `TYPE` line declares the metric type.

Example:

```text
# TYPE http_requests_total counter
```

Common types include:

* `counter`
* `gauge`
* `histogram`
* `summary`
* `untyped`

### 🖆 Inspecting Metrics

Use `curl` to inspect an endpoint:

```bash
curl http://localhost:9100/metrics
```

To filter specific metrics:

```bash
curl -s http://localhost:9100/metrics | grep node_memory
```

To inspect the endpoint's HTTP response headers:

```bash
curl -I http://localhost:9100/metrics
```

These commands are useful when troubleshooting exporter and instrumentation problems.

# 🗁 Application Metrics Instrumentation

### 🖆 What Is Instrumentation?

Instrumentation is the process of adding metric collection capabilities to an application.

It allows applications to expose measurements about their internal behavior.

Common application metrics include:

* Request count.
* Error count.
* Request duration.
* Active requests.
* Database query duration.
* Queue size.
* Background job status.

### 🖆 Instrumentation with Python

The Prometheus Python client provides metric types and an HTTP metrics server.

Install the package:

```bash
pip install prometheus-client
```

Example:

```python
from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    start_http_server
)

REQUESTS = Counter(
    "app_requests_total",
    "Total number of application requests",
    ["method", "status"]
)

ACTIVE_REQUESTS = Gauge(
    "app_active_requests",
    "Number of currently active requests"
)

REQUEST_DURATION = Histogram(
    "app_request_duration_seconds",
    "Application request duration"
)

start_http_server(8000)

def process_request():
    ACTIVE_REQUESTS.inc()

    try:
        with REQUEST_DURATION.time():
            REQUESTS.labels(
                method="GET",
                status="200"
            ).inc()

            # Application processing goes here.
    finally:
        ACTIVE_REQUESTS.dec()
```

The example demonstrates:

* A counter for request totals.
* A gauge for active requests.
* A histogram for request duration.
* An HTTP metrics endpoint on port `8000`.

In a production application, the counter should be incremented after the actual request outcome is known, and instrumentation should cover the complete request lifecycle.

### 🖆 Instrumentation with Node.js

Install the Prometheus client:

```bash
npm install prom-client express
```

Example:

```javascript
const express = require("express");
const client = require("prom-client");

const app = express();

const register = new client.Registry();

client.collectDefaultMetrics({
  register
});

const requestCounter = new client.Counter({
  name: "app_requests_total",
  help: "Total number of application requests",
  labelNames: ["method", "status"]
});

const activeRequests = new client.Gauge({
  name: "app_active_requests",
  help: "Number of active requests"
});

const requestDuration = new client.Histogram({
  name: "app_request_duration_seconds",
  help: "Application request duration",
  buckets: [0.1, 0.3, 0.5, 1, 2, 5]
});

register.registerMetric(requestCounter);
register.registerMetric(activeRequests);
register.registerMetric(requestDuration);

app.use((req, res, next) => {
  const end = requestDuration.startTimer();

  activeRequests.inc();

  res.on("finish", () => {
    requestCounter.inc({
      method: req.method,
      status: String(res.statusCode)
    });

    activeRequests.dec();
    end();
  });

  next();
});

app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);
  res.end(await register.metrics());
});

app.get("/", (req, res) => {
  res.send("Hello from monitored application");
});

app.listen(3000);
```

This example:

* Collects default Node.js process metrics.
* Counts completed HTTP requests.
* Tracks active requests.
* Measures request duration.
* Exposes metrics through `/metrics`.

The application can expose its metrics at:

```text
http://localhost:3000/metrics
```

### 🖆 Instrumentation Best Practices

Application instrumentation should:

* Use meaningful metric names.
* Select the correct metric type.
* Use bounded label values.
* Avoid expensive metric collection operations.
* Measure important business and technical operations.
* Keep units consistent.
* Avoid exposing sensitive information.
* Include meaningful metric descriptions.

# 🗁 Exporter Metrics

### 🖆 Node Exporter Metrics

Node Exporter exposes Linux and Unix-like system metrics.

Examples:

```text
node_cpu_seconds_total
node_memory_MemAvailable_bytes
node_memory_MemTotal_bytes
node_filesystem_avail_bytes
node_network_receive_bytes_total
node_network_transmit_bytes_total
```

These metrics help monitor host resource utilization and operating-system behavior.

### 🖆 Process Metrics

Prometheus client libraries commonly expose process-related metrics.

Examples:

```text
process_cpu_seconds_total
process_resident_memory_bytes
process_virtual_memory_bytes
process_open_fds
process_max_fds
```

These metrics describe the resource consumption and operating characteristics of the monitored process.

### 🖆 Application Runtime Metrics

Depending on the language and instrumentation library, runtime metrics may include:

* Garbage collection activity.
* Heap allocation.
* Memory usage.
* Thread count.
* Event-loop behavior.
* Runtime execution statistics.

These measurements help identify application-level resource bottlenecks.

### 🖆 Custom Business Metrics

Prometheus can also collect metrics representing business operations.

Examples:

```text
orders_created_total
payments_completed_total
payments_failed_total
inventory_items_available
checkout_duration_seconds
```

Business metrics connect infrastructure monitoring with actual application outcomes.

Avoid using unique customer or transaction identifiers as metric labels.

# 🗁 Metric Collection Configuration

### 🖆 Scraping Application Metrics

Prometheus can collect application metrics through a scrape job.

Example:

```yaml
scrape_configs:
  - job_name: application
    scrape_interval: 15s
    static_configs:
      - targets:
          - app-server-01:3000
          - app-server-02:3000
```

Prometheus requests the `/metrics` endpoint from each target.

### 🖆 Scraping Node Exporter

Example configuration:

```yaml
scrape_configs:
  - job_name: node-exporter
    scrape_interval: 15s
    static_configs:
      - targets:
          - server-01:9100
          - server-02:9100
```

This collects system metrics from both servers.

### 🖆 Job and Instance Labels

Prometheus automatically adds useful labels to scraped metrics.

Common target labels include:

* `job`: The configured scrape job name.
* `instance`: The scraped target address.

Example:

```text
up{
    job="node-exporter",
    instance="server-01:9100"
} 1
```

Additional labels can be assigned through scrape configuration and relabeling.

# 🗁 Recording and Analyzing Metrics

### 🖆 Recording Rules

Recording rules allow frequently used or expensive PromQL expressions to be calculated periodically and stored as new time series.

Example:

```yaml
groups:
  - name: application-recording-rules
    interval: 30s
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (
          rate(http_requests_total[5m])
        )
```

The recording rule creates a new metric:

```text
job:http_requests:rate5m
```

Recording rules are useful for:

* Reusing common expressions.
* Reducing repeated query computation.
* Simplifying dashboards.
* Supporting complex monitoring calculations.

### 🖆 Metric Aggregation

PromQL provides aggregation operators for combining measurements.

Example:

```promql
sum(http_requests_total)
```

Calculates the total across matching series.

Group requests by HTTP method:

```promql
sum by (method) (
  http_requests_total
)
```

Calculate the average of a gauge:

```promql
avg by (instance) (
  cpu_usage_percent
)
```

Aggregation should be selected according to the meaning of the underlying metric.

### 🖆 Rate and Increase

Counters are commonly analyzed using `rate()` and `increase()`.

Calculate the per-second request rate:

```promql
rate(http_requests_total[5m])
```

Calculate the total increase over five minutes:

```promql
increase(http_requests_total[5m])
```

These functions account for counter resets when estimating changes over the selected range.

### 🖆 Calculating Error Rate

Suppose an application exposes:

```text
http_requests_total{
    status="200"
}

http_requests_total{
    status="500"
}
```

A useful error-rate query is:

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

This calculates the proportion of requests returning HTTP 5xx responses.

Multiply by 100 to express the result as a percentage:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

The query assumes the application exposes consistent request counters and status labels.

# 🗁 Metric Design Best Practices

### 🖆 Choose the Correct Metric Type

Use:

* Counter for cumulative events.
* Gauge for current values.
* Histogram for observation distributions.
* Summary when application-calculated quantiles are specifically required.

Choosing the wrong metric type can produce misleading analysis.

### 🖆 Control Cardinality

Keep label values bounded.

Prefer:

```text
http_requests_total{
    method="GET",
    status="200"
}
```

Avoid:

```text
http_requests_total{
    user_id="123456789",
    request_id="unique-value"
}
```

High-cardinality data is better handled through suitable logging or tracing systems.

### 🖆 Use Consistent Units

Use standard units across services.

Examples:

* Seconds for duration.
* Bytes for storage and memory.
* Ratio or percentage for utilization.
* Requests per second for request rates.

Document whether a metric uses a ratio or percentage to avoid confusion.

### 🖆 Avoid Duplicate Metrics

Do not expose multiple metrics with different names when they represent exactly the same measurement without a clear reason.

Consistent instrumentation makes dashboards and alerts easier to maintain.

### 🖆 Monitor Important Service Indicators

Prioritize metrics that represent service reliability and performance.

Common indicators include:

* Request rate.
* Error rate.
* Request latency.
* Resource saturation.

These indicators help identify problems that directly affect application behavior.

# 🗁 Common Metric Troubleshooting

### 🖆 Missing Metrics

Possible causes:

* Application instrumentation is missing.
* Metrics endpoint is unavailable.
* Prometheus cannot reach the target.
* Scrape configuration is incorrect.
* Metric name has changed.
* The metric has not been initialized or observed.

Useful checks:

```bash
curl http://localhost:3000/metrics
```

```bash
curl http://localhost:9090/api/v1/targets
```

### 🖆 High Cardinality

Possible causes:

* Unique IDs used as labels.
* Dynamic URL paths used as dimensions.
* Unbounded error messages.
* Excessive label combinations.

Solutions:

* Remove unnecessary labels.
* Replace unique values with bounded categories.
* Normalize URL paths.
* Review instrumentation design.

### 🖆 Incorrect Metric Values

Possible causes:

* Incorrect metric type.
* Duplicate instrumentation.
* Counter reset behavior misunderstood.
* Incorrect aggregation.
* Unit conversion mistakes.
* Application instrumentation errors.

Inspect raw metrics before modifying PromQL expressions.

### 🖆 Incorrect Rate Calculations

Common mistakes include:

* Applying `rate()` to gauges.
* Using an unsuitable range window.
* Aggregating counters before applying `rate()`.
* Ignoring counter resets.
* Comparing measurements with inconsistent units.

For counters, apply `rate()` to individual time series before aggregating them.

# 🗁 Practical Metrics Checklist

### 🖆 Metric Design

* [ ] Metric names are descriptive.
* [ ] Units are included where appropriate.
* [ ] Counters use cumulative semantics.
* [ ] Gauges represent current values.
* [ ] Histograms use suitable bucket boundaries.
* [ ] Labels represent bounded dimensions.
* [ ] High-cardinality values are avoided.
* [ ] Metric descriptions are provided.

### 🖆 Instrumentation

* [ ] Application metrics are exposed.
* [ ] Request counts are collected.
* [ ] Error counts are collected.
* [ ] Request duration is measured.
* [ ] Important business operations are measured.
* [ ] Runtime and process metrics are available.
* [ ] Metrics endpoints are reachable.

### 🖆 Monitoring

* [ ] Prometheus successfully scrapes targets.
* [ ] Metric values are verified.
* [ ] Recording rules are tested.
* [ ] PromQL queries return expected results.
* [ ] Resource consumption is monitored.
* [ ] Metric retention is configured.

# 🗁 Key Takeaways

* Prometheus metrics are numerical measurements stored as time-series data.
* Every time series is identified by a metric name and its complete label set.
* Counters represent cumulative events.
* Gauges represent values that can increase or decrease.
* Histograms capture observation distributions through buckets.
* Summaries provide application-calculated quantiles and observation statistics.
* Labels support flexible metric filtering and aggregation.
* High-cardinality labels can significantly increase storage and memory consumption.
* Exporters expose metrics from external systems.
* Application instrumentation provides visibility into internal behavior.
* Recording rules simplify repeated and expensive queries.
* Correct metric design is essential for reliable monitoring.

# 🗁 Further Learning

* [Prometheus Metric Types](https://prometheus.io/docs/concepts/metric_types/)
* [Prometheus Metric Naming](https://prometheus.io/docs/practices/naming/)
* [Prometheus Instrumentation Practices](https://prometheus.io/docs/practices/instrumentation/)
* [Prometheus Client Libraries](https://prometheus.io/docs/instrumenting/clientlibs/)
* [Prometheus Python Client](https://github.com/prometheus/client_python)
* [Prometheus Node.js Client](https://github.com/siimon/prom-client)
* [Prometheus Exposition Formats](https://prometheus.io/docs/instrumenting/exposition_formats/)
