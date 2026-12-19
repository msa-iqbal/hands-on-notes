# Prometheus Query Language (PromQL)

PromQL (Prometheus Query Language) is the functional query language used to select, filter, aggregate, and analyze time-series data stored in Prometheus.

It allows engineers to investigate application behavior, monitor infrastructure, calculate request rates, analyze error ratios, and build alerting rules.

PromQL is one of the most important components of the Prometheus ecosystem because it transforms collected metrics into meaningful operational information.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What PromQL is and how it works.
* Instant vectors and range vectors.
* Selecting metrics and filtering labels.
* Arithmetic and comparison operators.
* Aggregation operators.
* Functions such as `rate()`, `increase()`, and `histogram_quantile()`.
* Time ranges and offsets.
* Practical monitoring queries.
* Common PromQL mistakes and optimization techniques.

# 🗁 Understanding PromQL

### 🖆 What Is PromQL?

PromQL is a query language designed specifically for Prometheus time-series data.

It supports:

* Metric selection.
* Label filtering.
* Time-range selection.
* Mathematical calculations.
* Aggregation.
* Rate calculations.
* Histogram analysis.
* Alert rule expressions.

Example:

```promql
up
```

This query returns the current scrape health of monitored targets.

Another example:

```promql
rate(http_requests_total[5m])
```

This calculates the average per-second increase in HTTP requests over the previous five minutes.

### 🖆 Where PromQL Is Used

PromQL is commonly used in:

* Prometheus expression browser.
* Grafana dashboards.
* Prometheus alerting rules.
* Recording rules.
* Monitoring automation.
* Operational troubleshooting.

### 🖆 PromQL Execution Flow

```mermaid
flowchart TD
    A[PromQL Expression] --> B[Metric Selection]
    B --> C[Label Filtering]
    C --> D[Range Selection]
    D --> E[Functions and Aggregations]
    E --> F[Query Evaluation]
    F --> G[Result]
    G --> H[Graph or Table]
```

# 🗁 PromQL Data Types

### 🖆 Instant Vector

An instant vector is a set of time series, each containing a single sample at the evaluation timestamp.

Example:

```promql
up
```

Possible result:

```text
up{job="prometheus",instance="localhost:9090"} 1
up{job="node-exporter",instance="server-01:9100"} 1
up{job="node-exporter",instance="server-02:9100"} 0
```

Each result represents the latest available sample for a matching time series at the evaluation time.

Instant vectors are commonly used for current measurements and calculations.

### 🖆 Range Vector

A range vector contains a collection of samples over a specified time interval for each matching time series.

Example:

```promql
http_requests_total[5m]
```

This selects samples from the previous five minutes.

Range vectors are commonly used with functions such as:

* `rate()`
* `increase()`
* `irate()`
* `avg_over_time()`
* `max_over_time()`

A range vector cannot be displayed directly as a normal instant-vector result. It is generally passed to functions that process multiple samples.

### 🖆 Scalar

A scalar is a single numerical floating-point value.

Example:

```promql
100
```

Another example:

```promql
vector(10)
```

The `vector()` function converts a scalar into an instant vector containing one sample without metric labels.

### 🖆 String

A string is a sequence of characters.

Example:

```promql
"production"
```

Strings are primarily used as arguments to functions and are not a general-purpose standalone query result.

### 🖆 Data Type Comparison

| Type | Description | Example |
|---|---|---|
| Instant vector | One sample per matching series | `up` |
| Range vector | Samples over a time interval | `up[5m]` |
| Scalar | Single numerical value | `100` |
| String | Text value | `"production"` |

# 🗁 Metric Selection

### 🖆 Selecting a Metric

A basic PromQL query starts with a metric name.

Example:

```promql
http_requests_total
```

This returns all matching time series for the metric.

Another example:

```promql
node_memory_MemAvailable_bytes
```

This returns available memory measurements from monitored targets exposing that metric.

### 🖆 Selecting Metrics by Labels

Labels allow you to select specific time series.

Example:

```promql
http_requests_total{
    method="GET"
}
```

Select requests with HTTP status 500:

```promql
http_requests_total{
    status="500"
}
```

Select requests from a particular service:

```promql
http_requests_total{
    service="payment"
}
```

### 🖆 Multiple Label Filters

Multiple label matchers can be combined inside the same selector.

Example:

```promql
http_requests_total{
    method="POST",
    status="200",
    environment="production"
}
```

All specified matchers must match.

### 🖆 Label Matching Operators

PromQL supports four label-matching operators.

| Operator | Meaning | Example |
|---|---|---|
| `=` | Exact match | `method="GET"` |
| `!=` | Does not match | `status!="500"` |
| `=~` | Regex match | `status=~"5.."` |
| `!~` | Does not match regex | `status!~"5.."` |

Examples:

Select HTTP 5xx responses:

```promql
http_requests_total{
    status=~"5.."
}
```

Exclude HTTP 404 responses:

```promql
http_requests_total{
    status!="404"
}
```

Select methods other than GET and POST:

```promql
http_requests_total{
    method!~"GET|POST"
}
```

PromQL regular expressions are fully anchored, so a matcher such as `status=~"5.."` matches the entire label value.

### 🖆 Selecting Metrics with Multiple Conditions

Example:

```promql
http_requests_total{
    environment="production",
    method=~"GET|POST",
    status=~"2.."
}
```

This selects successful GET and POST requests in production.

# 🗁 Time Range Selection

### 🖆 Range Selectors

A range selector retrieves samples from a metric over a specified time window.

Syntax:

```promql
metric_name[duration]
```

Examples:

```promql
http_requests_total[1m]
```

```promql
http_requests_total[5m]
```

```promql
http_requests_total[1h]
```

Common duration units:

| Unit | Meaning |
|---|---|
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `w` | Weeks |
| `y` | Years |

Duration values can be combined.

Example:

```promql
http_requests_total[1h30m]
```

### 🖆 Offset Modifier

The `offset` modifier shifts a selector into the past relative to the evaluation time.

Example:

```promql
http_requests_total offset 1h
```

This selects the metric value from one hour earlier.

Compare current and previous values:

```promql
up - (up offset 1h)
```

This calculates the difference between the current sample and the sample one hour earlier.

### 🖆 Comparing Different Periods

A common monitoring requirement is comparing current traffic with the previous day.

Example:

```promql
sum(rate(http_requests_total[5m]))
```

Current request rate.

```promql
sum(rate(http_requests_total[5m] offset 1d))
```

Request rate from the equivalent evaluation window one day earlier.

This can help identify traffic changes and unusual usage patterns.

### 🖆 Subqueries

Subqueries allow a range of expression evaluations to be used as input to another PromQL operation.

Syntax:

```promql
expression[range:resolution]
```

Example:

```promql
max_over_time(
    rate(http_requests_total[5m])[1h:1m]
)
```

This evaluates the five-minute request rate at one-minute resolution across the previous hour, then returns the maximum value.

Subqueries are useful for analyzing the behavior of more complex expressions over time.

# 🗁 PromQL Arithmetic Operators

### 🖆 Arithmetic Operators

PromQL supports arithmetic operations.

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulo |
| `^` | Exponentiation |

Examples:

```promql
cpu_usage_percent / 100
```

Convert a percentage value into a ratio.

```promql
memory_used_bytes / 1024 / 1024
```

Convert bytes into mebibytes.

```promql
http_requests_total * 2
```

Multiply matching metric samples by two.

### 🖆 Vector Matching

Arithmetic operations between instant vectors require matching time series.

Prometheus matches series using their labels, subject to the vector matching rules.

Example:

```promql
node_memory_MemTotal_bytes
-
node_memory_MemAvailable_bytes
```

This calculates used memory for matching instances.

### 🖆 `on()` Matching

The `on()` modifier specifies which labels should be used to match series.

Example:

```promql
request_errors
/
on (service)
request_total
```

The operation matches series using the `service` label.

### 🖆 `ignoring()` Matching

The `ignoring()` modifier excludes selected labels from matching.

Example:

```promql
request_errors
/
ignoring (status)
request_total
```

This performs matching without considering the `status` label.

### 🖆 Many-to-One and One-to-Many Matching

When one side contains multiple series for a matching key, PromQL may require an explicit grouping modifier.

Example:

```promql
rate(container_cpu_usage_seconds_total[5m])
/
on (instance) group_left
machine_cpu_cores
```

This example illustrates a many-to-one relationship where multiple container series are matched against a machine-level series.

Use `group_left` or `group_right` only when the relationship is intentional and the matching labels are understood.

# 🗁 PromQL Comparison and Logical Operators

### 🖆 Comparison Operators

PromQL supports:

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

Example:

```promql
cpu_usage_percent > 80
```

Returns matching series whose CPU usage exceeds 80.

### 🖆 Filtering vs Boolean Results

By default, comparison operators filter matching vector elements.

Example:

```promql
up == 0
```

Returns only series whose value is zero.

Using the `bool` modifier produces numerical boolean results for matched series.

Example:

```promql
up == bool 0
```

Results in:

* `1` when the comparison is true.
* `0` when the comparison is false.

### 🖆 Logical Operators

PromQL supports logical set operators:

* `and`
* `or`
* `unless`

Example:

```promql
up == 0
and
{job="node-exporter"}
```

This selects unavailable targets matching the specified job.

Another example:

```promql
up == 0
unless
maintenance_mode == 1
```

This excludes targets that are marked as being in maintenance mode, provided the series have compatible matching labels.

# 🗁 PromQL Aggregation Operators

### 🖆 Why Aggregation Matters

A metric may contain thousands of time series across multiple services, instances, and environments.

Aggregation combines those series into meaningful results.

For example:

```promql
sum(http_requests_total)
```

Calculates the sum of all matching request counters.

### 🖆 `sum`

Adds values across matching series.

Example:

```promql
sum(rate(http_requests_total[5m]))
```

Calculates the total request rate.

### 🖆 `avg`

Calculates the average.

Example:

```promql
avg(cpu_usage_percent)
```

Calculates average CPU usage across matching series.

### 🖆 `min`

Returns the smallest value.

Example:

```promql
min(node_memory_MemAvailable_bytes)
```

Identifies the lowest available memory value among matching instances.

### 🖆 `max`

Returns the largest value.

Example:

```promql
max(cpu_usage_percent)
```

Identifies the highest CPU usage value.

### 🖆 `count`

Counts matching series.

Example:

```promql
count(up)
```

Counts the number of matching target series, regardless of whether their value is zero or one.

### 🖆 `count_values`

Counts how many series contain each distinct sample value.

Example:

```promql
count_values("value", up)
```

This groups series according to their current sample values.

### 🖆 `topk`

Returns the largest `k` values.

Example:

```promql
topk(5, cpu_usage_percent)
```

Returns the five highest CPU usage series.

### 🖆 `bottomk`

Returns the smallest `k` values.

Example:

```promql
bottomk(5, cpu_usage_percent)
```

Returns the five lowest CPU usage series.

### 🖆 `quantile`

Calculates a quantile across matching series.

Example:

```promql
quantile(0.95, cpu_usage_percent)
```

Returns the 95th percentile of the selected series' current values.

This is different from calculating a request-latency percentile from histogram observations.

### 🖆 `by()` and `without()`

The `by()` clause preserves selected grouping labels.

Example:

```promql
sum by (service) (
    rate(http_requests_total[5m])
)
```

Calculates request rates grouped by service.

The `without()` clause removes specified labels while retaining other grouping dimensions.

Example:

```promql
sum without (instance) (
    rate(http_requests_total[5m])
)
```

Aggregates across instances while preserving other labels.

# 🗁 PromQL Functions

### 🖆 `rate()`

Calculates the per-second average rate of increase for a counter over a specified range.

Example:

```promql
rate(http_requests_total[5m])
```

This is commonly used for request rates and other cumulative counters.

Apply `rate()` before aggregation so Prometheus can correctly account for counter resets on individual series.

### 🖆 `irate()`

Calculates the per-second rate using the last two samples in the selected range.

Example:

```promql
irate(http_requests_total[5m])
```

It is more sensitive to short-term changes than `rate()`.

Use it for exploratory or high-resolution graphs where appropriate. For many alerting and recording rules, `rate()` is more stable.

### 🖆 `increase()`

Calculates the approximate increase in a counter over a specified time range.

Example:

```promql
increase(http_requests_total[1h])
```

This estimates the number of requests received during the previous hour.

### 🖆 `delta()`

Calculates the difference between the first and last samples in a range vector.

Example:

```promql
delta(temperature_celsius[10m])
```

This is useful for gauges when measuring change over time.

It should not be used as a replacement for counter-aware functions.

### 🖆 `avg_over_time()`

Calculates the average of samples in a range vector.

Example:

```promql
avg_over_time(cpu_usage_percent[10m])
```

Returns the average CPU measurement over the selected period.

### 🖆 `min_over_time()`

Returns the minimum sample value in a range.

Example:

```promql
min_over_time(memory_available_bytes[1h])
```

### 🖆 `max_over_time()`

Returns the maximum sample value in a range.

Example:

```promql
max_over_time(cpu_usage_percent[1h])
```

### 🖆 `sum_over_time()`

Calculates the sum of samples in a range vector.

Example:

```promql
sum_over_time(request_queue_length[10m])
```

This sums the observed samples, not the time-weighted area under the curve.

### 🖆 `abs()`

Returns the absolute value of each sample.

Example:

```promql
abs(temperature_difference)
```

### 🖆 `round()`

Rounds sample values to the nearest specified multiple.

Example:

```promql
round(cpu_usage_percent, 5)
```

Rounds values to the nearest multiple of five.

### 🖆 `clamp_min()` and `clamp_max()`

These functions restrict values to a minimum or maximum boundary.

Examples:

```promql
clamp_min(cpu_usage_percent, 0)
```

```promql
clamp_max(cpu_usage_percent, 100)
```

They are useful for controlling unexpected values in calculations.

# 🗁 Histogram Queries

### 🖆 Understanding Histogram Buckets

Classic Prometheus histograms expose cumulative bucket metrics.

Example:

```text
http_request_duration_seconds_bucket{le="0.1"} 100
http_request_duration_seconds_bucket{le="0.5"} 400
http_request_duration_seconds_bucket{le="1"} 480
http_request_duration_seconds_bucket{le="+Inf"} 500
```

The `le` label means less than or equal to.

The bucket values are cumulative.

### 🖆 Calculating Request Latency Percentiles

The `histogram_quantile()` function estimates quantiles from histogram buckets.

Example: 95th percentile request latency.

```promql
histogram_quantile(
    0.95,
    sum by (le) (
        rate(
            http_request_duration_seconds_bucket[5m]
        )
    )
)
```

For multiple services:

```promql
histogram_quantile(
    0.95,
    sum by (service, le) (
        rate(
            http_request_duration_seconds_bucket[5m]
        )
    )
)
```

This calculates an estimated 95th percentile separately for each service.

### 🖆 Average Request Duration

The average observation duration can be calculated using the histogram sum and count.

```promql
sum(rate(http_request_duration_seconds_sum[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))
```

This calculates average request duration across matching series.

### 🖆 Request Count from Histograms

The number of observations over the previous five minutes can be estimated using:

```promql
sum(
    increase(http_request_duration_seconds_count[5m])
)
```

This is useful when the histogram count represents completed requests.

# 🗁 Practical Monitoring Queries

### 🖆 Target Availability

Show all monitored targets:

```promql
up
```

Find unavailable targets:

```promql
up == 0
```

Count available targets:

```promql
sum(up)
```

Count unavailable targets:

```promql
count(up == 0)
```

### 🖆 HTTP Request Rate

Calculate total requests per second:

```promql
sum(
    rate(http_requests_total[5m])
)
```

Calculate request rate by service:

```promql
sum by (service) (
    rate(http_requests_total[5m])
)
```

### 🖆 HTTP Error Rate

Calculate HTTP 5xx request rate:

```promql
sum(
    rate(http_requests_total{status=~"5.."}[5m])
)
```

Calculate HTTP 5xx error percentage:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

This assumes the numerator and denominator use the same request population.

### 🖆 CPU Usage

If a suitable gauge named `cpu_usage_percent` is exposed:

```promql
avg by (instance) (
    cpu_usage_percent
)
```

For Node Exporter, CPU utilization can be calculated from cumulative CPU time counters:

```promql
100 * (
    1 -
    avg by (instance) (
        rate(node_cpu_seconds_total{mode="idle"}[5m])
    )
)
```

This estimates non-idle CPU time across the available CPU cores.

### 🖆 Memory Usage Percentage

For Node Exporter:

```promql
100 * (
    1 -
    node_memory_MemAvailable_bytes
    /
    node_memory_MemTotal_bytes
)
```

This calculates memory usage based on available memory.

### 🖆 Disk Usage Percentage

For Linux filesystem metrics:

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

This estimates filesystem usage for matching mount points.

For production dashboards, consider filtering pseudo-filesystems and excluding read-only or irrelevant mount points as appropriate.

### 🖆 Network Traffic

Calculate received network bytes per second:

```promql
rate(node_network_receive_bytes_total[5m])
```

Calculate transmitted network bytes per second:

```promql
rate(node_network_transmit_bytes_total[5m])
```

Group received traffic by instance:

```promql
sum by (instance) (
    rate(node_network_receive_bytes_total[5m])
)
```

### 🖆 Database Connections

If an exporter exposes a gauge named `database_connections_active`:

```promql
database_connections_active
```

Find instances with more than 100 active connections:

```promql
database_connections_active > 100
```

The actual metric name depends on the database exporter and its version.

# 🗁 PromQL in Alerting Rules

### 🖆 CPU Alert

Example:

```yaml
groups:
  - name: system-alerts
    rules:
      - alert: HighCPUUsage
        expr: cpu_usage_percent > 90
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High CPU utilization
          description: CPU usage has remained above 90% for five minutes.
```

### 🖆 Service Availability Alert

```yaml
groups:
  - name: availability-alerts
    rules:
      - alert: ServiceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: Monitoring target is unavailable
          description: A monitored target has failed scraping for two minutes.
```

### 🖆 High HTTP Error Rate Alert

```yaml
groups:
  - name: application-alerts
    rules:
      - alert: HighHTTPErrorRate
        expr: |
          (
            sum by (service) (
              rate(http_requests_total{status=~"5.."}[5m])
            )
            /
            sum by (service) (
              rate(http_requests_total[5m])
            )
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High HTTP error rate
          description: The HTTP 5xx error ratio is above 5%.
```

This example assumes each service has a consistent request metric population and sufficient traffic for a meaningful ratio.

# 🗁 Query Optimization

### 🖆 Filter Early

Use selective label matchers to reduce the number of time series evaluated.

Less selective:

```promql
rate(http_requests_total[5m])
```

More selective:

```promql
rate(
    http_requests_total{
        environment="production",
        service="payment"
    }[5m]
)
```

### 🖆 Avoid Unnecessary High-Cardinality Queries

Queries involving many unique label combinations can consume significant resources.

Use aggregation to reduce result dimensions when detailed per-instance or per-user analysis is unnecessary.

### 🖆 Use Recording Rules

Frequently used expensive expressions can be precomputed through recording rules.

Example:

```yaml
groups:
  - name: application-rates
    rules:
      - record: service:http_requests:rate5m
        expr: |
          sum by (service) (
            rate(http_requests_total[5m])
          )
```

Dashboards and alerts can then reuse the recorded metric.

### 🖆 Choose Appropriate Range Windows

A very short range may produce unstable rate calculations when samples are sparse.

A very long range may hide short-term changes.

Choose a range suitable for the scrape interval, traffic volume, and monitoring purpose.

### 🖆 Apply Rate Before Aggregation

For counters, prefer:

```promql
sum(
    rate(http_requests_total[5m])
)
```

Rather than:

```promql
rate(
    sum(http_requests_total)[5m]
)
```

The first approach calculates each series' rate independently before aggregation, allowing Prometheus to account for individual counter resets.

# 🗁 Common PromQL Mistakes

### 🖆 Applying `rate()` to a Gauge

Incorrect:

```promql
rate(memory_usage_bytes[5m])
```

This is usually inappropriate because memory usage is a gauge, not a cumulative counter.

Use a gauge-oriented calculation such as:

```promql
avg_over_time(memory_usage_bytes[5m])
```

### 🖆 Incorrect Vector Matching

Arithmetic operations may return fewer series than expected if label sets do not match.

Inspect labels and use appropriate `on()` or `ignoring()` modifiers.

### 🖆 Incorrect Histogram Aggregation

When aggregating classic histogram buckets, preserve the `le` label.

Correct:

```promql
sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
)
```

Removing `le` prevents correct bucket-based quantile calculation.

### 🖆 Confusing Counter Values with Rates

A counter represents a cumulative total.

Example:

```promql
http_requests_total
```

A rate represents how quickly the counter increases.

Example:

```promql
rate(http_requests_total[5m])
```

These answer different questions.

### 🖆 Ignoring Missing Series

A query may return no result when:

* The metric does not exist.
* A label matcher excludes all series.
* The target has not been scraped.
* Instrumentation has not initialized the metric.

An empty result is not necessarily the same as a numerical zero.

### 🖆 Incorrect Division

When calculating ratios, ensure numerator and denominator series match correctly.

Example:

```promql
sum by (service) (
    rate(http_requests_total{status=~"5.."}[5m])
)
/
sum by (service) (
    rate(http_requests_total[5m])
)
```

Grouping both sides by `service` makes the intended matching explicit.

# 🗁 Practical PromQL Checklist

### 🖆 Query Fundamentals

* [ ] Understand instant vectors.
* [ ] Understand range vectors.
* [ ] Select metrics by name.
* [ ] Filter metrics using labels.
* [ ] Use regular-expression matchers correctly.
* [ ] Understand time-range selectors.
* [ ] Understand offset and subqueries.

### 🖆 Query Operations

* [ ] Use arithmetic operators.
* [ ] Use comparison operators.
* [ ] Understand vector matching.
* [ ] Apply aggregation operators.
* [ ] Use `by()` and `without()`.
* [ ] Understand counter and gauge functions.
* [ ] Calculate histogram percentiles.

### 🖆 Operational Queries

* [ ] Monitor target availability.
* [ ] Calculate request rates.
* [ ] Calculate error ratios.
* [ ] Analyze latency.
* [ ] Monitor CPU and memory.
* [ ] Monitor disk and network usage.
* [ ] Build recording rules.
* [ ] Test alert expressions.

# 🗁 Key Takeaways

* PromQL is Prometheus's time-series query language.
* Instant vectors contain one sample per matching time series at an evaluation timestamp.
* Range vectors contain samples over a specified time interval.
* Label matchers filter time series.
* Arithmetic and comparison operators support calculations and filtering.
* Aggregation operators summarize multiple time series.
* `rate()` and `increase()` are commonly used with counters.
* Gauge metrics require functions appropriate to their behavior.
* `histogram_quantile()` estimates latency percentiles from histogram buckets.
* Recording rules simplify repeated and expensive calculations.
* Correct label matching is essential for reliable vector operations.
* Query optimization improves performance and reduces unnecessary processing.

# 🗁 Further Learning

* [Prometheus Querying Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
* [Prometheus Query Functions](https://prometheus.io/docs/prometheus/latest/querying/functions/)
* [Prometheus Query Operators](https://prometheus.io/docs/prometheus/latest/querying/operators/)
* [Prometheus Recording Rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
* [PromQL Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
* [Prometheus Best Practices](https://prometheus.io/docs/practices/)
