# Cloud Metrics

Cloud metrics are numerical measurements that describe the performance, health, availability, and behavior of cloud infrastructure, applications, and services over time.

Metrics provide a measurable view of what is happening inside a cloud environment. They help engineers identify performance problems, understand resource consumption, detect abnormal behavior, and make informed operational decisions.

Examples include:

* CPU utilization.
* Memory utilization.
* Disk usage.
* Network throughput.
* HTTP request count.
* Application response time.
* Database connections.
* Error rate.
* Storage capacity.
* Service availability.

Cloud monitoring platforms collect metrics from cloud resources, process them, and present them through dashboards, queries, and alerts.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What cloud metrics are.
* How metrics are structured and collected.
* Metric types and aggregation methods.
* Metric namespaces, names, dimensions, and labels.
* Infrastructure and application metrics.
* Time-series data.
* Metric aggregation and statistical calculations.
* Metric thresholds and alert conditions.
* AWS, Azure, and Google Cloud metric services.
* Practical metric queries and troubleshooting.

# 🗁 Metric Fundamentals

### 🖆 What Is a Metric?

A metric is a numerical measurement associated with a particular system behavior or resource property.

For example:

```text
Metric: CPU Utilization
Resource: web-server-01
Value: 75%
Timestamp: 2026-12-01T13:00:00Z
```

This measurement indicates that the CPU utilization of `web-server-01` was 75% at the recorded time.

A metric normally contains:

* Metric name.
* Metric value.
* Timestamp.
* Unit.
* Resource identity.
* Dimensions or labels.
* Namespace or metric category.

### 🖆 Why Metrics Matter

Metrics help engineering teams:

* Measure infrastructure performance.
* Detect resource saturation.
* Monitor application health.
* Identify performance degradation.
* Track service availability.
* Understand workload behavior.
* Plan infrastructure capacity.
* Validate scaling decisions.
* Support incident investigation.
* Measure reliability objectives.
* Optimize cloud resource consumption.

### 🖆 Metrics vs. Logs vs. Traces

Metrics, logs, and traces are complementary telemetry signals.

| Characteristic | Metrics | Logs | Traces |
|---|---|---|---|
| Data structure | Numerical measurements | Individual event records | Request execution paths |
| Primary purpose | Measure behavior | Record events | Follow distributed requests |
| Example | CPU = 75% | Database timeout | API-to-database request path |
| Storage model | Time series | Event records | Trace and span records |
| Typical use | Trends and alerting | Investigation and auditing | Latency and dependency analysis |

Example incident investigation:

1. A latency metric shows that API response time increased.
2. Application logs reveal repeated database timeout errors.
3. Distributed traces show that database queries consume most of the request duration.

Using all three signals provides a more complete understanding of the problem.

# 🗁 Metric Data Structure

### 🖆 Metric Name

The metric name identifies what is being measured.

Examples:

```text
CPUUtilization
MemoryUtilization
NetworkIn
NetworkOut
RequestCount
ResponseTime
DatabaseConnections
ErrorRate
```

Use descriptive and consistent names when defining custom metrics.

### 🖆 Metric Value

The value represents the measurement recorded at a particular time.

Examples:

```text
CPUUtilization = 72
MemoryUtilization = 64
RequestCount = 1500
ResponseTime = 230
DatabaseConnections = 45
```

The unit determines how the value should be interpreted.

### 🖆 Timestamp

A timestamp identifies when a metric measurement occurred.

Example:

```text
2026-12-01T13:00:00Z
```

Timestamps are essential for ordering measurements, calculating trends, and correlating telemetry.

Cloud monitoring systems may store timestamps in UTC even when users view dashboards in local time.

### 🖆 Metric Unit

A unit defines the meaning of a numerical value.

Common units include:

| Unit | Example |
|---|---|
| Percent | CPU utilization: 75% |
| Bytes | Memory consumption: 4 GB |
| Bytes per second | Network throughput |
| Milliseconds | Response time |
| Seconds | Function execution duration |
| Count | Active connections |
| Requests per second | Request throughput |
| Count per second | Event processing rate |

Always verify the unit before comparing or aggregating metrics.

### 🖆 Namespace

A namespace logically groups related metrics.

For example, AWS CloudWatch uses namespaces such as:

```text
AWS/EC2
AWS/RDS
AWS/Lambda
AWS/S3
```

A custom application may use:

```text
Company/CustomerAPI
Company/PaymentService
Company/Infrastructure
```

Namespaces help organize metrics by service, application, or operational domain.

### 🖆 Dimensions and Labels

Dimensions and labels add context to metric measurements.

Example:

```text
Metric: CPUUtilization

Dimensions:
  Environment: production
  InstanceId: i-0123456789abcdef0
  Region: ap-southeast-1

Value: 75
Unit: Percent
```

Dimensions allow engineers to filter and group metric data.

Common dimensions include:

* Environment.
* Region.
* Availability zone.
* Instance identifier.
* Application name.
* Service name.
* Container name.
* Cluster name.
* Database identifier.

# 🗁 Time-Series Metrics

### 🖆 What Is Time-Series Data?

Time-series data consists of measurements recorded at different points in time.

For example:

| Timestamp | CPU Utilization |
|---|---:|
| 13:00 | 35% |
| 13:01 | 42% |
| 13:02 | 51% |
| 13:03 | 68% |
| 13:04 | 82% |
| 13:05 | 91% |

These measurements reveal how CPU utilization changes over time.

### 🖆 Time-Series Structure

```mermaid
flowchart TD
    A["Metric Definition"] --> B["Timestamped Measurement"]
    B --> C["Time-Series Storage"]
    C --> D["Time Range Selection"]
    D --> E["Aggregation"]
    E --> F["Dashboard or Query"]
    E --> G["Alert Evaluation"]
```

### 🖆 Metric Sampling Interval

A sampling interval defines how frequently a metric is collected or recorded.

Examples:

* Every 5 seconds.
* Every 10 seconds.
* Every 30 seconds.
* Every 1 minute.
* Every 5 minutes.
* Every 15 minutes.

A shorter interval provides more detailed visibility but can increase data volume and monitoring costs.

Choose sampling intervals according to:

* Resource criticality.
* Required detection speed.
* Workload behavior.
* Provider metric resolution.
* Retention requirements.
* Monitoring budget.

### 🖆 Metric Resolution

Metric resolution describes the granularity of metric measurements.

High-resolution metrics provide more frequent measurements, while lower-resolution metrics provide less frequent measurements or aggregated values.

For example:

```text
High Resolution:
13:00:00 = 40%
13:00:10 = 45%
13:00:20 = 52%
13:00:30 = 48%

Lower Resolution:
13:00 = 46%
```

High resolution is useful for investigating short-lived performance spikes. Lower resolution is often sufficient for long-term capacity trends.

### 🖆 Missing Data Points

A missing data point means that a measurement was not recorded or received for an expected interval.

Possible causes include:

* Collector failure.
* Agent disconnection.
* Network interruption.
* Resource termination.
* Telemetry ingestion delay.
* Incorrect metric configuration.

Missing data should not automatically be interpreted as zero.

A monitoring system must distinguish between:

* A measured value of zero.
* No measurement received.
* A resource that no longer exists.
* A measurement that has not arrived yet.

# 🗁 Types of Metrics

### 🖆 Infrastructure Metrics

Infrastructure metrics describe the condition and utilization of computing resources.

Common examples:

| Metric | Description |
|---|---|
| CPU utilization | Percentage of CPU capacity being used |
| Memory utilization | Memory consumption |
| Disk utilization | Storage space consumption |
| Disk IOPS | Disk input/output operations per second |
| Disk latency | Time required for disk operations |
| Network input | Incoming network traffic |
| Network output | Outgoing network traffic |
| Instance availability | Whether an instance is operational |

### 🖆 Application Metrics

Application metrics describe application behavior and performance.

Examples:

* HTTP requests.
* Request duration.
* Error count.
* Request throughput.
* Active sessions.
* Failed transactions.
* Queue depth.
* Background job duration.
* Cache hit ratio.
* Database query duration.

Example:

```text
Application: customer-api

Requests Per Second: 1250
Average Response Time: 180 ms
Error Rate: 0.7%
Active Requests: 85
Cache Hit Ratio: 92%
```

### 🖆 Network Metrics

Network metrics measure communication performance and traffic.

Examples:

| Metric | Description |
|---|---|
| Network throughput | Data transferred per unit of time |
| Packet loss | Percentage of packets not delivered |
| Latency | Communication delay |
| Connection count | Number of active connections |
| Bandwidth utilization | Percentage of available bandwidth used |
| Network errors | Failed or invalid network operations |
| Bytes received | Incoming data volume |
| Bytes transmitted | Outgoing data volume |

### 🖆 Database Metrics

Database metrics provide visibility into database health and workload behavior.

Examples:

* Active connections.
* Maximum connections.
* Query execution time.
* Transactions per second.
* Lock waits.
* Deadlocks.
* Cache hit ratio.
* Replication lag.
* CPU utilization.
* Storage utilization.

### 🖆 Storage Metrics

Storage metrics measure capacity, activity, and performance.

Examples:

* Storage capacity.
* Available storage.
* Read operations.
* Write operations.
* Read latency.
* Write latency.
* Request errors.
* Throughput.
* Object count.
* Storage growth rate.

### 🖆 Serverless Metrics

Serverless metrics help monitor managed function execution and event processing.

Examples:

* Invocation count.
* Execution duration.
* Error count.
* Throttled requests.
* Concurrent executions.
* Cold-start duration.
* Event processing failures.
* Queue age.
* Retry count.

### 🖆 Business Metrics

Business metrics connect application activity to business outcomes.

Examples:

* Orders per minute.
* Successful payments.
* Failed payments.
* Active customers.
* Registration conversion rate.
* Checkout completion rate.
* Revenue per transaction.

Business metrics are especially useful when technical performance needs to be evaluated against customer or business impact.

# 🗁 Metric Aggregation

### 🖆 What Is Aggregation?

Aggregation combines multiple metric measurements into a summarized value over a defined period or group.

For example, CPU measurements collected every minute can be summarized into a five-minute average.

Aggregation helps reduce data volume and makes dashboards easier to interpret.

### 🖆 Sum

Sum adds all measurements in a selected period.

Example:

```text
Measurements:
10, 20, 30, 40

Sum:
10 + 20 + 30 + 40 = 100
```

Useful for:

* Total requests.
* Total transactions.
* Total bytes transferred.
* Total failed operations.

### 🖆 Average

Average calculates the arithmetic mean.

$$
\text{Average} = \frac{\sum x_i}{n}
$$

Example:

```text
Measurements:
40, 50, 60, 70

Average:
(40 + 50 + 60 + 70) / 4 = 55
```

Useful for:

* Average CPU utilization.
* Average response time.
* Average memory usage.

### 🖆 Minimum

Minimum returns the smallest measurement in a selected period.

Example:

```text
Measurements:
40, 50, 60, 70

Minimum:
40
```

Useful for:

* Lowest available storage.
* Minimum queue depth.
* Lowest observed utilization.

### 🖆 Maximum

Maximum returns the largest measurement in a selected period.

Example:

```text
Measurements:
40, 50, 60, 70

Maximum:
70
```

Useful for:

* Peak CPU utilization.
* Maximum response time.
* Peak memory consumption.
* Maximum queue depth.

### 🖆 Count

Count represents the number of measurements or events.

Example:

```text
Measurements:
10, 20, 30, 40

Count:
4
```

Count must be interpreted according to the metric's semantics. Counting metric samples is different from summing application request counts.

### 🖆 Percentiles

A percentile indicates the value below which a specified percentage of observations falls.

Examples:

* p50: Median value.
* p90: 90% of observations are at or below this value.
* p95: 95% of observations are at or below this value.
* p99: 99% of observations are at or below this value.

Example:

```text
API Response Time

p50 = 100 ms
p90 = 220 ms
p95 = 350 ms
p99 = 800 ms
```

Percentiles are particularly useful for understanding latency distributions and identifying slow requests.

### 🖆 Choosing the Correct Aggregation

| Metric | Useful Aggregation |
|---|---|
| CPU utilization | Average, Maximum |
| Memory utilization | Average, Maximum |
| HTTP request count | Sum |
| Failed request count | Sum |
| Response time | Average, p95, p99 |
| Available storage | Minimum |
| Queue depth | Average, Maximum |
| Active connections | Average, Maximum |
| Network bytes transferred | Sum |
| Error rate | Ratio or percentage |

Aggregation must reflect the meaning of the metric. For example, summing CPU percentages across instances does not produce a meaningful overall CPU utilization percentage.

# 🗁 Metric Rates and Ratios

### 🖆 Rate

A rate describes how quickly a value changes or how frequently events occur over time.

For a counter:

$$
\text{Rate} = \frac{\text{Current Value} - \text{Previous Value}}{\text{Elapsed Time}}
$$

Example:

```text
Previous Request Count: 10,000
Current Request Count: 10,600
Elapsed Time: 60 seconds

Request Rate:
600 / 60 = 10 requests per second
```

Rates are useful for:

* Requests per second.
* Transactions per second.
* Bytes per second.
* Events processed per second.

### 🖆 Error Rate

Error rate represents the proportion of requests or operations that fail.

$$
\text{Error Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
$$

Example:

```text
Total Requests: 10,000
Failed Requests: 250

Error Rate:
(250 / 10,000) × 100 = 2.5%
```

### 🖆 Availability Percentage

Availability measures the percentage of time a service remains available during a defined measurement period.

$$
\text{Availability} =
\frac{\text{Available Time}}{\text{Total Time}}
\times 100
$$

Example:

```text
Total Measurement Period: 30 days
Unavailable Time: 30 minutes

Availability:
(43,170 / 43,200) × 100
= 99.9306%
```

The calculation assumes a 30-day period and excludes no additional maintenance or contractual exceptions.

### 🖆 Cache Hit Ratio

Cache hit ratio measures how frequently requested data is found in a cache.

$$
\text{Cache Hit Ratio} =
\frac{\text{Cache Hits}}{\text{Total Cache Requests}}
\times 100
$$

Example:

```text
Cache Hits: 9,200
Cache Misses: 800

Total Requests: 10,000

Cache Hit Ratio: 92%
```

### 🖆 Resource Utilization

Resource utilization measures the proportion of a resource's available capacity currently being consumed.

$$
\text{Utilization} =
\frac{\text{Used Capacity}}{\text{Total Capacity}}
\times 100
$$

Example:

```text
Total Memory: 16 GB
Used Memory: 12 GB

Memory Utilization:
(12 / 16) × 100 = 75%
```

# 🗁 Metric Thresholds and Alerting

### 🖆 What Is a Metric Threshold?

A metric threshold is a defined value used to evaluate whether a metric requires attention.

Example:

```text
Metric: CPU Utilization

Warning Threshold: 75%
Critical Threshold: 90%
```

Thresholds should be based on workload behavior, capacity, and operational requirements.

### 🖆 Static Thresholds

Static thresholds use fixed values.

Example:

```text
IF CPU Utilization > 85%
FOR 5 Minutes
THEN Generate Warning Alert
```

Static thresholds are simple and useful for predictable workloads.

### 🖆 Dynamic Thresholds

Dynamic thresholds adapt to historical behavior, seasonal patterns, or statistical baselines.

For example, a service normally receives 500 requests per second during the night and 5,000 during business hours.

A fixed request-volume threshold may produce unnecessary alerts. A dynamic baseline can better account for normal traffic variations.

### 🖆 Threshold Evaluation

```mermaid
flowchart TD
    A["Collect Metric"] --> B["Evaluate Measurement"]
    B --> C{"Threshold Exceeded?"}
    C -->|No| D["Continue Monitoring"]
    C -->|Yes| E["Check Evaluation Window"]
    E --> F{"Condition Persists?"}
    F -->|No| D
    F -->|Yes| G["Generate Alert"]
    G --> H["Notify Responsible Team"]
```

### 🖆 Avoiding False Alerts

Use:

* Appropriate evaluation windows.
* Consecutive data-point requirements.
* Hysteresis between warning and recovery thresholds.
* Dynamic baselines when appropriate.
* Resource-specific thresholds.
* Missing-data policies.
* Alert grouping and deduplication.

# 🗁 AWS CloudWatch Metrics

### 🖆 CloudWatch Metric Fundamentals

Amazon CloudWatch collects and stores metrics for AWS resources and custom applications.

CloudWatch metrics are organized using:

* Namespace.
* Metric name.
* Dimensions.
* Timestamp.
* Value.
* Unit.

Examples of AWS namespaces:

```text
AWS/EC2
AWS/RDS
AWS/Lambda
AWS/S3
AWS/EBS
AWS/ELB
```

### 🖆 List Available Metrics

```bash
aws cloudwatch list-metrics
```

List metrics from a specific namespace:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/EC2
```

### 🖆 Retrieve CPU Utilization

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --start-time 2026-12-01T00:00:00Z \
  --end-time 2026-12-01T01:00:00Z \
  --period 300 \
  --statistics Average Maximum
```

This command retrieves average and maximum CPU utilization for the specified EC2 instance over five-minute periods.

### 🖆 Publish a Custom Metric

```bash
aws cloudwatch put-metric-data \
  --namespace Company/CustomerAPI \
  --metric-name ActiveUsers \
  --value 1250 \
  --unit Count
```

Publish a custom metric with dimensions:

```bash
aws cloudwatch put-metric-data \
  --namespace Company/CustomerAPI \
  --metric-name ActiveUsers \
  --value 1250 \
  --unit Count \
  --dimensions Environment=Production,Region=Asia
```

### 🖆 CloudWatch Metric Statistics

CloudWatch supports statistical operations such as:

* Average.
* Sum.
* Minimum.
* Maximum.
* Sample count.
* Percentiles for supported metric data.

Select statistics according to the meaning of the metric and the required analysis.

# 🗁 Azure Monitor Metrics

### 🖆 Azure Metrics Fundamentals

Azure Monitor collects platform metrics and supports custom metrics for monitoring Azure resources and applications.

Azure metrics commonly include:

* Resource ID.
* Metric namespace.
* Metric name.
* Time interval.
* Dimension.
* Aggregation.
* Timestamp.

Examples include:

* Percentage CPU.
* Available memory.
* Network In Total.
* Network Out Total.
* Disk read operations.
* Disk write operations.
* Application request duration.

### 🖆 Explore Metrics in Azure

Use Azure Portal:

1. Open the required Azure resource.
2. Select **Monitoring**.
3. Open **Metrics**.
4. Select a metric namespace.
5. Choose a metric.
6. Select an aggregation.
7. Configure the time range.
8. Apply dimensions or filters.

### 🖆 Retrieve Metrics Using Azure CLI

```bash
az monitor metrics list \
  --resource "/subscriptions/SUBSCRIPTION_ID/resourceGroups/RG/providers/Microsoft.Compute/virtualMachines/VM_NAME" \
  --metric "Percentage CPU" \
  --interval PT5M
```

The command retrieves the selected metric at a five-minute interval.

### 🖆 Azure Metric Aggregations

Azure Monitor supports aggregation methods such as:

* Average.
* Minimum.
* Maximum.
* Total.
* Count.

Available aggregations depend on the metric definition.

# 🗁 Google Cloud Monitoring Metrics

### 🖆 Cloud Monitoring Fundamentals

Google Cloud Monitoring collects metrics from Google Cloud services, workloads, and custom applications.

Metrics are identified through metric types and monitored resource types.

Examples include:

```text
compute.googleapis.com/instance/cpu/utilization
compute.googleapis.com/instance/network/received_bytes_count
compute.googleapis.com/instance/network/sent_bytes_count
```

### 🖆 Explore Metrics

Using Google Cloud Console:

1. Open **Monitoring**.
2. Select **Metrics Explorer**.
3. Select a resource type.
4. Choose a metric.
5. Configure aggregation.
6. Apply filters.
7. Select the time range.
8. Review the chart.

### 🖆 List Monitoring Dashboards

```bash
gcloud monitoring dashboards list
```

### 🖆 Google Cloud Metric Types

Google Cloud metrics include:

* System metrics.
* Agent metrics.
* Application metrics.
* Custom metrics.
* Service-specific metrics.

Metric types describe what is measured, while monitored resource types identify the resource associated with the measurement.

# 🗁 Metric Querying and Analysis

### 🖆 Why Query Metrics?

Metric queries help engineers extract specific measurements for troubleshooting, reporting, capacity planning, and alerting.

A query may filter by:

* Metric name.
* Resource type.
* Instance identifier.
* Environment.
* Region.
* Time range.
* Service name.

### 🖆 Prometheus Query Language

Prometheus uses PromQL to query time-series metrics.

Example metric:

```text
http_requests_total
```

Select a metric:

```promql
http_requests_total
```

Calculate the request rate over five minutes:

```promql
rate(http_requests_total[5m])
```

Calculate the total request rate grouped by service:

```promql
sum by (service) (
  rate(http_requests_total[5m])
)
```

Calculate the percentage of HTTP 5xx responses:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

Calculate CPU utilization from an illustrative node exporter metric:

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

### 🖆 Metric Query Design

Good metric queries should:

* Select the correct metric.
* Use an appropriate time range.
* Apply meaningful filters.
* Use correct aggregation.
* Avoid unnecessary high-cardinality grouping.
* Handle missing measurements.
* Return values with meaningful units.

# 🗁 Metric Retention and Cost Optimization

### 🖆 Metric Retention

Metric retention determines how long metric measurements remain available for queries and historical analysis.

A retention strategy may include:

* High-resolution recent metrics.
* Lower-resolution historical metrics.
* Aggregated long-term statistics.
* Separate retention policies for critical and non-critical telemetry.

Actual retention capabilities and limits depend on the monitoring provider and service configuration.

### 🖆 Metric Cost Factors

Monitoring costs may depend on:

* Number of custom metrics.
* Number of time series.
* Metric ingestion volume.
* Metric resolution.
* Retention duration.
* Query volume.
* Dashboard usage.
* Monitoring platform pricing model.

### 🖆 Optimization Techniques

* Remove unused custom metrics.
* Avoid unnecessary dimensions.
* Reduce excessive collection frequency.
* Use appropriate aggregation.
* Apply resource tagging consistently.
* Monitor high-cardinality metrics.
* Avoid duplicate collection.
* Review metric usage periodically.
* Retain only the resolution required for each use case.

Do not reduce monitoring coverage for critical services simply to minimize telemetry costs.

# 🗁 Practical Lab: Analyze Cloud Metrics

### 🖆 Lab Objective

Analyze infrastructure and application metrics for a sample production environment.

### 🖆 Sample Dataset

| Time | CPU | Memory | API Latency | Requests |
|---|---:|---:|---:|---:|
| 13:00 | 35% | 55% | 120 ms | 800 |
| 13:01 | 42% | 57% | 130 ms | 900 |
| 13:02 | 58% | 62% | 180 ms | 1,100 |
| 13:03 | 75% | 70% | 350 ms | 1,400 |
| 13:04 | 88% | 82% | 750 ms | 1,700 |
| 13:05 | 94% | 91% | 1,200 ms | 2,000 |

### 🖆 Step 1: Identify Performance Changes

Observe the dataset.

Questions:

* At what time did CPU utilization exceed 80%?
* At what time did memory utilization exceed 80%?
* When did API latency exceed 500 ms?
* How did request volume change?

### 🖆 Step 2: Calculate Average CPU Utilization

Use:

$$
\text{Average CPU} =
\frac{35+42+58+75+88+94}{6}
$$

Expected result:

```text
Average CPU Utilization = 65.33%
```

### 🖆 Step 3: Calculate Request Growth

Initial request count:

```text
800 requests
```

Final request count:

```text
2,000 requests
```

Percentage increase:

$$
\frac{2000-800}{800}\times100=150\%
$$

Request volume increased by 150% across the recorded observations.

### 🖆 Step 4: Identify Possible Saturation

At 13:05:

```text
CPU Utilization: 94%
Memory Utilization: 91%
API Latency: 1,200 ms
Requests: 2,000
```

These measurements suggest increasing resource pressure and degraded application performance.

Further investigation should examine:

* Application traces.
* CPU-intensive processes.
* Memory allocation.
* Database latency.
* Request distribution.
* Autoscaling activity.

### 🖆 Step 5: Create Monitoring Rules

Create illustrative conditions:

```text
CPU Warning:
CPU > 80% for 5 minutes

Memory Critical:
Memory > 90% for 5 minutes

API Latency Warning:
p95 latency > 500 ms for 5 minutes

Traffic Monitoring:
Request rate increases by more than 100%
relative to the established baseline
```

Test the rules in a non-production environment.

# 🗁 Troubleshooting Metrics

### 🖆 Metric Is Not Available

Possible causes:

* Metric collection is disabled.
* Resource does not support the metric.
* Monitoring permissions are missing.
* Incorrect namespace or metric name.
* Incorrect resource identifier.
* Data has not yet been published.
* Metric retention period has expired.

Investigation:

1. Verify the resource exists.
2. Confirm the metric is supported.
3. Check the metric namespace.
4. Verify permissions.
5. Inspect collector or agent status.
6. Confirm the selected time range.
7. Check whether telemetry ingestion is delayed.

### 🖆 Metric Values Are Unexpected

Possible causes:

* Incorrect unit.
* Wrong aggregation.
* Incorrect dimensions.
* Duplicate metric publication.
* Counter reset.
* Incorrect sampling interval.
* Incorrect query calculation.

Verify the metric definition, source, units, and aggregation method.

### 🖆 Metric Data Is Delayed

Possible causes:

* Collection interval is too long.
* Collector queue is overloaded.
* Network connectivity is unstable.
* Provider ingestion is delayed.
* API throttling occurs.
* Metric processing is backlogged.

Check collection timestamps and ingestion timestamps separately when the platform exposes both.

### 🖆 High Metric Cardinality

Possible causes:

* Unique request IDs used as labels.
* User IDs included as dimensions.
* Unbounded URL paths.
* Dynamic values used as labels.
* Excessive custom dimensions.

Improvements:

* Remove unnecessary high-cardinality labels.
* Use bounded categories.
* Aggregate measurements before publishing.
* Move individual event details into logs or traces.
* Review custom metric definitions.

### 🖆 Incorrect Aggregated Values

Possible causes:

* Summing values that should be averaged.
* Averaging counters instead of calculating rates.
* Using an incorrect time interval.
* Combining incompatible units.
* Grouping unrelated resources.

Choose an aggregation method that matches the metric's semantics.

# 🗁 Best Practices

* Define clear metric naming conventions.
* Use consistent namespaces and labels.
* Monitor critical infrastructure and applications.
* Select meaningful units.
* Establish realistic metric baselines.
* Use appropriate sampling intervals.
* Choose aggregation methods carefully.
* Use percentiles for latency analysis.
* Calculate rates from counters correctly.
* Distinguish missing data from zero values.
* Avoid unnecessary high-cardinality dimensions.
* Monitor custom metric ingestion costs.
* Use thresholds based on actual workload behavior.
* Combine metrics with logs and distributed traces.
* Protect metric access using least privilege.
* Review metric definitions and dashboards regularly.
* Validate monitoring queries before using them in alerts.
* Document important metrics and their operational meaning.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is a cloud metric?
2. What information is commonly associated with a metric?
3. What is a metric namespace?
4. What are metric dimensions and labels?
5. What is time-series data?
6. What is metric resolution?
7. What is the difference between a metric and a log?
8. What is the difference between average and maximum aggregation?
9. What does the p95 percentile represent?
10. What is metric cardinality?
11. What is a metric threshold?
12. What is the difference between static and dynamic thresholds?

### 🖆 Practical Questions

1. Calculate average CPU utilization from six measurements.
2. Calculate the error rate when 300 of 15,000 requests fail.
3. Calculate the request rate when 900 additional requests arrive in three minutes.
4. Identify suitable aggregation methods for CPU utilization, request count, and API latency.
5. Write a PromQL query to calculate HTTP request rate over five minutes.
6. Explain how to troubleshoot a missing CloudWatch metric.
7. Describe how excessive metric dimensions can increase monitoring costs.
8. Design metric thresholds for a production API.

### 🖆 Answers

1. A metric is a numerical measurement describing system behavior or resource properties.
2. Metric name, value, timestamp, unit, resource identity, and dimensions or labels.
3. A namespace logically groups related metrics.
4. They provide context for filtering and grouping measurements.
5. Time-series data consists of timestamped measurements recorded over time.
6. Resolution describes the granularity or frequency of metric measurements.
7. Metrics measure numerical behavior; logs record individual events.
8. Average calculates the mean, while maximum returns the largest measurement.
9. At least 95% of observations are at or below the p95 value.
10. Cardinality is the number of unique metric time series.
11. A threshold is a defined value used to evaluate whether a metric requires attention.
12. Static thresholds use fixed values; dynamic thresholds adapt to historical or expected behavior.

Practical calculations:

**Error rate:**

$$
\frac{300}{15000}\times100=2\%
$$

**Request rate:**

$$
\frac{900}{180}=5\text{ requests/second}
$$

**PromQL request rate:**

```promql
rate(http_requests_total[5m])
```

# 🗁 Summary

Cloud metrics provide numerical visibility into infrastructure, applications, networks, databases, storage, and business operations.

Understanding metric structure, time-series data, aggregation, rates, percentiles, thresholds, and cardinality is essential for effective monitoring.

Cloud providers offer native metric platforms, while tools such as Prometheus and Grafana support flexible metric collection, querying, and visualization.

The next step is learning how to create and publish custom metrics when built-in cloud metrics do not provide the application-specific visibility required.
