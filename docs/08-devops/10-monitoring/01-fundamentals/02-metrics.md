# Monitoring Metrics

Monitoring metrics are numerical measurements used to evaluate the health, performance, availability, and resource utilization of infrastructure and applications.

Metrics provide a time-based view of system behavior. By collecting measurements continuously, engineers can identify performance trends, detect abnormal conditions, investigate bottlenecks, and make informed infrastructure decisions.

In DevOps and observability environments, metrics are one of the three primary telemetry signals, alongside logs and traces.

# 🗁 Learning Objectives

* Understand monitoring metrics and their characteristics.
* Identify infrastructure and application metrics.
* Understand counters, gauges, histograms, and summaries.
* Learn metric labels and dimensions.
* Understand metric collection and storage.
* Explore time-series data.
* Learn how metrics support alerting and capacity planning.

# 🗁 What Are Monitoring Metrics?

A metric is a numerical measurement representing a particular property of a system at a specific point in time.

Examples:

```text
cpu_usage_percent = 72
memory_usage_bytes = 4294967296
http_requests_total = 150000
disk_usage_percent = 81
active_connections = 45
```

Metrics can be collected from:

* Operating systems.
* Servers and virtual machines.
* Applications and APIs.
* Databases.
* Containers.
* Kubernetes clusters.
* Network devices.
* Cloud infrastructure.

# 🗁 Characteristics of Metrics

Monitoring metrics generally have several important characteristics.

**Metric Name**

Identifies what is being measured.

Example:

```text
http_requests_total
```

**Metric Value**

The numerical measurement.

Example:

```text
150000
```

**Timestamp**

Indicates when the measurement was recorded.

Example:

```text
2026-11-29T10:30:00Z
```

**Labels**

Provide additional dimensions that identify the source or category of a measurement.

Example:

```text
http_requests_total{
  method="GET",
  status="200",
  service="api"
}
```

**Unit**

Describes the measurement's meaning.

Examples:

* Seconds.
* Bytes.
* Requests.
* Percentages.
* Connections.

# 🗁 Types of Monitoring Metrics

Metrics can be classified according to the type of measurement they represent.

# 🗁 Infrastructure Metrics

Infrastructure metrics measure the operational condition and resource utilization of infrastructure components.

**CPU Metrics**

* CPU utilization.
* CPU load average.
* CPU time.
* CPU idle time.
* CPU throttling.

Example:

```text
cpu_usage_percent = 78
```

**Memory Metrics**

* Total memory.
* Used memory.
* Available memory.
* Swap utilization.
* Memory pressure.

Example:

```text
memory_used_bytes = 4294967296
```

**Disk Metrics**

* Disk utilization.
* Available storage.
* Disk read operations.
* Disk write operations.
* Disk I/O latency.

Example:

```text
disk_usage_percent = 85
```

**Network Metrics**

* Incoming traffic.
* Outgoing traffic.
* Packet transmission.
* Packet drops.
* Network errors.
* Network throughput.

Example:

```text
network_receive_bytes_per_second = 1048576
```

# 🗁 Application Metrics

Application metrics describe the behavior and performance of software applications.

Common application metrics include:

* HTTP request count.
* Request latency.
* Request error rate.
* Active users.
* Active sessions.
* Queue length.
* Background job failures.
* Application throughput.

Example:

```text
http_requests_total = 250000
http_request_duration_seconds = 0.145
http_errors_total = 125
```

These metrics help developers understand how applications behave under different workloads.

# 🗁 Database Metrics

Database metrics measure database performance, availability, and resource consumption.

Common database metrics include:

* Active connections.
* Idle connections.
* Query execution time.
* Transaction throughput.
* Cache hit ratio.
* Lock waits.
* Deadlocks.
* Replication lag.
* Database storage utilization.

Example:

```text
database_active_connections = 35
database_query_duration_seconds = 0.025
database_replication_lag_seconds = 0.4
```

# 🗁 Network Metrics

Network metrics help engineers monitor connectivity and network performance.

Important measurements include:

| Metric | Description |
|---|---|
| Bandwidth | Available or configured transmission capacity |
| Throughput | Actual amount of data transmitted per unit of time |
| Latency | Time required for data to travel between endpoints |
| Packet Loss | Percentage of packets that fail to reach their destination |
| Jitter | Variation in packet delivery delay |
| Errors | Network transmission or interface errors |
| Connections | Number of active network connections |

These measurements are useful for troubleshooting network congestion and connectivity problems.

# 🗁 Metric Types

Prometheus defines four primary metric types:

* Counter.
* Gauge.
* Histogram.
* Summary.

Understanding these types is important when designing instrumentation and interpreting monitoring data.

# 🗁 Counter

A counter is a cumulative metric that increases over time or resets when the monitored process restarts.

It should not decrease during normal operation.

Common examples:

* Total HTTP requests.
* Total application errors.
* Total database transactions.
* Total processed messages.
* Total network packets.

Example:

```text
http_requests_total = 100
http_requests_total = 150
http_requests_total = 220
```

The counter increases as additional requests are processed.

In Prometheus, the `rate()` function calculates the average per-second increase over a specified time window.

Example:

```promql
rate(http_requests_total[5m])
```

This expression calculates the average request rate over the last five minutes.

To calculate the total increase over a time window, use:

```promql
increase(http_requests_total[1h])
```

Counters are useful for measuring cumulative activity and calculating rates.

# 🗁 Gauge

A gauge represents a value that can increase or decrease.

Common examples:

* Current CPU utilization.
* Available memory.
* Active connections.
* Queue length.
* Temperature.
* Current number of running containers.

Example:

```text
active_connections = 25
active_connections = 40
active_connections = 18
```

Unlike counters, gauges represent the current state of a measurement.

Prometheus query:

```promql
active_connections
```

Average CPU utilization over five minutes:

```promql
avg_over_time(cpu_usage_percent[5m])
```

Gauges are useful for measuring values that change in both directions.

# 🗁 Histogram

A histogram records observations and groups them into configurable buckets.

It is useful for measuring distributions such as:

* HTTP request latency.
* Database query duration.
* Response sizes.
* Processing times.

For example, an application may measure request duration using these bucket boundaries:

```text
0.1 seconds
0.2 seconds
0.5 seconds
1.0 seconds
2.0 seconds
```

A Prometheus histogram exposes multiple related time series:

* `_bucket`: Cumulative observation counts for bucket boundaries.
* `_sum`: Sum of all observed values.
* `_count`: Total number of observations.

Example:

```text
http_request_duration_seconds_bucket{le="0.1"} 120
http_request_duration_seconds_bucket{le="0.2"} 180
http_request_duration_seconds_bucket{le="0.5"} 240
http_request_duration_seconds_bucket{le="1.0"} 260
http_request_duration_seconds_bucket{le="+Inf"} 270

http_request_duration_seconds_sum 42.5
http_request_duration_seconds_count 270
```

The `le` label means less than or equal to the specified bucket boundary.

The `+Inf` bucket includes all observations.

You can calculate the 95th percentile using:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

This estimates the request latency below which 95% of observations fall, based on the histogram data.

Histograms are useful when aggregating observations across multiple application instances.

# 🗁 Summary

A summary also records observations and exposes statistical information about their distribution.

Typical exported time series include:

* Quantile values.
* `_sum`.
* `_count`.

Example:

```text
http_request_duration_seconds{quantile="0.5"} 0.12
http_request_duration_seconds{quantile="0.9"} 0.35
http_request_duration_seconds{quantile="0.99"} 0.80

http_request_duration_seconds_sum 42.5
http_request_duration_seconds_count 270
```

These quantiles represent calculated latency estimates for the observations collected by that summary.

Unlike histograms, summary quantiles are generally calculated inside the instrumented application and cannot be accurately aggregated across independent instances.

# 🗁 Histogram vs Summary

| Feature | Histogram | Summary |
|---|---|---|
| Data representation | Bucket counts | Quantile estimates and counts |
| Quantile calculation | Calculated by the monitoring backend | Calculated by the instrumented application |
| Aggregation across instances | Supported through bucket aggregation | Quantiles cannot generally be aggregated correctly |
| Bucket configuration | Configurable boundaries | Not applicable |
| Common use | Distributed latency analysis | Local statistical summaries |

Choose histograms when you need flexible aggregation across multiple application instances.

# 🗁 Time-Series Metrics

A time series is a sequence of measurements associated with a metric and its identifying labels over time.

Example:

```text
Metric: cpu_usage_percent
Host: server-01

10:00 -> 45%
10:01 -> 52%
10:02 -> 61%
10:03 -> 74%
10:04 -> 82%
```

Each measurement represents a sample.

A time series generally consists of:

* Metric name.
* Label set.
* Timestamp.
* Sample value.

Monitoring systems store time-series data to support historical analysis and querying.

Prometheus is a widely used time-series monitoring system.

# 🗁 Metric Labels

Labels provide dimensions that distinguish measurements belonging to the same metric.

Example:

```text
http_requests_total{
  service="api",
  method="GET",
  status="200"
}
```

This metric identifies HTTP requests for a particular service, HTTP method, and response status.

Another example:

```text
http_requests_total{
  service="api",
  method="POST",
  status="500"
}
```

These are separate time series because their label sets differ.

Labels enable flexible filtering and aggregation.

PromQL example:

```promql
http_requests_total{method="GET"}
```

This selects request metrics where the HTTP method is `GET`.

# 🗁 Metric Cardinality

Cardinality refers to the number of distinct time series generated by a metric's label combinations.

For example:

```text
http_requests_total{
  method="GET",
  status="200",
  service="api"
}
```

If a metric uses labels with many possible values, the number of generated time series can grow rapidly.

High-cardinality labels commonly include:

* User IDs.
* Session IDs.
* Request IDs.
* Email addresses.
* Full URLs containing unique parameters.

Example of a problematic metric:

```text
http_requests_total{
  user_id="123456",
  request_id="abc-987654"
}
```

Every unique combination can create another time series.

This increases:

* Memory consumption.
* Storage requirements.
* Query processing overhead.
* Monitoring infrastructure costs.

Prefer bounded labels such as:

```text
method="GET"
status="200"
service="api"
environment="production"
```

Avoid using unique identifiers as metric labels. Put high-cardinality details in logs or traces instead.

# 🗁 Metric Collection

Metrics can be collected through instrumentation, exporters, and monitoring agents.

**Application Instrumentation**

Applications expose metrics directly using monitoring libraries.

For example, an application can track:

* Total requests.
* Request duration.
* Active connections.
* Business transaction counts.

**Exporters**

Exporters expose metrics from systems that do not natively provide the required monitoring endpoint.

Examples:

* Node Exporter for Linux system metrics.
* PostgreSQL Exporter for PostgreSQL metrics.
* Redis Exporter for Redis metrics.
* Blackbox Exporter for external probing.

**Agents**

Agents collect local telemetry and forward it to monitoring backends.

Examples include:

* OpenTelemetry Collector.
* Telegraf.
* Zabbix Agent.

# 🗁 Prometheus Metrics Endpoint

Prometheus commonly retrieves metrics from HTTP endpoints.

A typical metrics endpoint is:

```text
http://localhost:9100/metrics
```

A Linux server monitored using Node Exporter may expose measurements such as:

```text
node_cpu_seconds_total
node_memory_MemAvailable_bytes
node_filesystem_avail_bytes
node_network_receive_bytes_total
```

These metrics can be scraped by Prometheus.

Example configuration:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "linux-servers"
    static_configs:
      - targets:
          - "localhost:9100"
          - "192.168.1.20:9100"
```

Prometheus collects metrics from both configured targets every 15 seconds.

# 🗁 Useful PromQL Metric Queries

PromQL is the query language used by Prometheus.

**Current CPU time metric**

```promql
node_cpu_seconds_total
```

**Average CPU utilization over five minutes**

```promql
100 * (
  1 - avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

**Available memory**

```promql
node_memory_MemAvailable_bytes
```

**Memory utilization percentage**

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

**Filesystem utilization percentage**

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{
    fstype!~"tmpfs|overlay"
  }
  /
  node_filesystem_size_bytes{
    fstype!~"tmpfs|overlay"
  }
)
```

**HTTP request rate**

```promql
sum by (service) (
  rate(http_requests_total[5m])
)
```

**HTTP error rate**

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
```

**Percentage of HTTP requests returning server errors**

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

These queries assume the corresponding metrics and labels are exposed by the monitored systems.

# 🗁 Metrics and Alerting

Metrics provide the measurements used by alerting systems to detect operational problems.

Example alert conditions:

```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: HighCPUUsage
        expr: |
          100 * (
            1 - avg by (instance) (
              rate(node_cpu_seconds_total{mode="idle"}[5m])
            )
          ) > 90
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU utilization"
          description: "CPU usage has remained above 90% for five minutes."
```

The alert becomes active when the expression remains true for the configured five-minute duration.

Alert evaluation and notification delivery are separate responsibilities. Prometheus evaluates alert rules, while Alertmanager handles alert grouping, routing, and notifications.

# 🗁 Metric Retention

Metric retention defines how long collected measurements are stored.

For example:

```text
Retention Period: 30 days
```

A monitoring system configured with a 30-day retention period keeps historical metric data for approximately one month.

Retention requirements depend on:

* Monitoring objectives.
* Storage capacity.
* Metric collection frequency.
* Number of monitored targets.
* Time-series cardinality.
* Compliance requirements.

Longer retention improves historical analysis but increases storage requirements.

# 🗁 Metric Aggregation

Aggregation combines multiple metric measurements into a summarized result.

Common aggregation operations include:

| Operation | Purpose |
|---|---|
| `sum` | Adds values |
| `avg` | Calculates the average |
| `min` | Finds the minimum |
| `max` | Finds the maximum |
| `count` | Counts elements |
| `topk` | Returns the largest K elements |

PromQL examples:

```promql
sum(http_requests_total)
```

```promql
avg(node_memory_MemAvailable_bytes)
```

```promql
max(node_cpu_seconds_total)
```

Aggregation helps engineers analyze systems at different levels, such as individual instances, services, or entire environments.

# 🗁 Metrics Best Practices

1. Select metrics that represent important operational behavior.
2. Use meaningful metric names and units.
3. Choose the correct metric type.
4. Keep label cardinality under control.
5. Avoid unique identifiers as metric labels.
6. Monitor both infrastructure and application performance.
7. Use counters for cumulative events.
8. Use gauges for values that can increase or decrease.
9. Use histograms for aggregatable observation distributions.
10. Establish appropriate collection intervals.
11. Configure retention according to operational requirements.
12. Build actionable alert rules from meaningful measurements.
13. Document custom application metrics.
14. Monitor the health of the metrics collection pipeline.

# 🗁 Common Mistakes

| Mistake | Better Approach |
|---|---|
| Using counters for values that decrease | Use gauges for current-state measurements |
| Using gauges for cumulative event totals | Use counters |
| Creating high-cardinality labels | Prefer bounded label values |
| Ignoring metric units | Use clear names and consistent units |
| Monitoring only infrastructure | Include application and business metrics |
| Collecting excessive metrics | Prioritize operationally useful measurements |
| Confusing histogram buckets with individual observations | Understand cumulative bucket counts |
| Assuming summary quantiles can be aggregated | Use histograms for distributed aggregation |
| Retaining metrics indefinitely | Define an appropriate retention policy |

# 🗁 Summary

Monitoring metrics provide numerical information about infrastructure and application behavior.

The most important concepts include:

* Infrastructure, application, database, and network metrics.
* Counters, gauges, histograms, and summaries.
* Time-series data and metric labels.
* Metric cardinality and aggregation.
* Metric exporters and collection endpoints.
* PromQL queries.
* Alerting and retention.

Well-designed metrics provide accurate operational visibility while keeping monitoring systems efficient, scalable, and useful.
