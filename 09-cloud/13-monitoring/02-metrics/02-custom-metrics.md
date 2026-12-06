# Custom Cloud Metrics

Cloud platforms provide built-in metrics for monitoring infrastructure and managed services. However, these metrics cannot always describe the internal behavior of an application or business process.

Custom metrics solve this problem by allowing developers and operations teams to define, collect, publish, and monitor application-specific measurements.

For example, a cloud provider may expose CPU utilization and network traffic for a virtual machine, but it may not automatically know:

* How many users are currently logged in.
* How many payments are successful.
* How many orders are waiting for processing.
* How many messages are being consumed.
* How many authentication attempts have failed.
* How many background jobs are pending.
* How frequently a business transaction fails.

Custom metrics provide this additional visibility.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What custom metrics are and why they are needed.
* How custom metric collection works.
* Metric design and naming conventions.
* Counters, gauges, histograms, and summaries.
* Application instrumentation.
* Metric publishing and ingestion.
* Prometheus and OpenTelemetry approaches.
* AWS, Azure, and Google Cloud custom metrics.
* Metric validation, querying, and alerting.
* Security, cardinality, and cost considerations.

# 🗁 Custom Metrics Fundamentals

### 🖆 What Are Custom Metrics?

A custom metric is a measurement defined by an organization or application to monitor behavior that is not sufficiently covered by built-in platform metrics.

Example:

```text
Metric: payment_success_total
Value: 1250
Application: payment-service
Environment: production
Timestamp: 2026-12-01T13:00:00Z
```

This metric represents the total number of successful payments recorded by the application.

Other examples:

```text
active_users
orders_created_total
payment_failures_total
queue_messages_pending
application_cache_hit_ratio
background_job_duration_seconds
```

### 🖆 Built-In Metrics vs. Custom Metrics

| Characteristic | Built-In Metrics | Custom Metrics |
|---|---|---|
| Definition | Provided by cloud platform or service | Defined by application or organization |
| Collection | Often automatic or provider-managed | Requires instrumentation or publication |
| Scope | Infrastructure and managed service behavior | Application-specific and business behavior |
| Examples | CPU, disk, network | Orders, payments, active users |
| Configuration | Often available by default | Requires metric design and configuration |
| Flexibility | Depends on provider | Can represent custom application behavior |

Both types are important. Built-in metrics describe the platform, while custom metrics explain application-specific activity.

### 🖆 Why Custom Metrics Are Needed

Custom metrics help answer questions that infrastructure monitoring cannot answer alone.

Consider an online shopping application.

Infrastructure monitoring may show:

```text
CPU Utilization: 45%
Memory Utilization: 60%
Network Throughput: Normal
```

However, the application may still have a serious business problem:

```text
Orders Created: 1,000
Payments Successful: 300
Payment Failures: 700
```

Infrastructure appears healthy, but payment processing is failing.

Custom metrics expose this business-level failure.

# 🗁 Custom Metric Architecture

### 🖆 Architecture Components

A custom metric pipeline typically contains:

| Component | Responsibility |
|---|---|
| Application | Generates application-specific measurements |
| Instrumentation | Defines and records metrics |
| Collector or exporter | Collects and prepares measurements |
| Transport | Sends telemetry to the monitoring platform |
| Ingestion service | Receives and processes metrics |
| Time-series storage | Stores metric measurements |
| Query engine | Retrieves and aggregates metrics |
| Dashboard | Visualizes measurements |
| Alert engine | Evaluates metric conditions |

### 🖆 Custom Metric Data Flow

```mermaid
flowchart TD
    A["Application Event"] --> B["Metric Instrumentation"]
    B --> C["Metric Recording"]
    C --> D["Collector or Exporter"]
    D --> E["Telemetry Transport"]
    E --> F["Monitoring Platform"]
    F --> G["Time-Series Storage"]
    G --> H["Query and Aggregation"]
    H --> I["Dashboard"]
    H --> J["Alert Evaluation"]
    J --> K["Notification"]
```

### 🖆 Example: Payment Monitoring

Suppose a payment service processes transactions.

The application records:

* Total payment attempts.
* Successful payments.
* Failed payments.
* Payment processing duration.
* Active payment requests.

The monitoring platform receives these measurements and makes them available for dashboards and alerting.

```mermaid
sequenceDiagram
    participant U as Customer
    participant A as Payment API
    participant M as Metric Instrumentation
    participant C as Collector
    participant P as Monitoring Platform
    participant D as Dashboard

    U->>A: Submit payment
    A->>A: Process transaction
    A->>M: Record result and duration
    M->>C: Expose telemetry
    C->>P: Publish metrics
    P->>D: Update dashboard
```

# 🗁 Metric Types for Custom Instrumentation

### 🖆 Counter

A counter is a cumulative measurement that increases as events occur.

Examples:

* Total HTTP requests.
* Successful payments.
* Failed login attempts.
* Messages processed.
* Application exceptions.

Example:

```text
http_requests_total = 1000
http_requests_total = 1001
http_requests_total = 1002
```

Counters generally increase monotonically during a process lifetime. They may reset when the process restarts.

A counter is useful when the objective is to measure how many times something happened.

For example:

```promql
rate(http_requests_total[5m])
```

This query calculates the average per-second increase over a five-minute window.

### 🖆 Gauge

A gauge represents a value that can increase or decrease.

Examples:

* Active users.
* Queue depth.
* Current memory usage.
* Active connections.
* Pending jobs.
* Current temperature.

Example:

```text
active_users = 120
active_users = 135
active_users = 110
```

A gauge is useful for measuring current state rather than cumulative event totals.

### 🖆 Histogram

A histogram records observations and groups them into configured buckets.

It is particularly useful for measuring:

* Request duration.
* Database query latency.
* File processing time.
* Payload size.
* Job execution duration.

Example:

```text
http_request_duration_seconds

Bucket <= 0.1 seconds: 120 observations
Bucket <= 0.5 seconds: 850 observations
Bucket <= 1.0 seconds: 980 observations
Bucket <= 5.0 seconds: 1000 observations
```

Prometheus histograms commonly expose:

* Bucket counters.
* Total observation count.
* Sum of observed values.

Example metric names:

```text
http_request_duration_seconds_bucket
http_request_duration_seconds_sum
http_request_duration_seconds_count
```

### 🖆 Summary

A summary records observations and may calculate configured quantiles within the instrumented application.

Example:

```text
request_duration_seconds

Count: 1000
Sum: 250 seconds
p50: 0.12 seconds
p90: 0.40 seconds
p99: 0.95 seconds
```

Summaries are useful for understanding latency distributions.

However, quantiles calculated independently by different application instances generally cannot be accurately combined into a global quantile by simply averaging them.

### 🖆 Metric Type Comparison

| Type | Behavior | Typical Use |
|---|---|---|
| Counter | Increases cumulatively | Total requests |
| Gauge | Increases or decreases | Active users |
| Histogram | Records bucketed observations | Request duration |
| Summary | Records observations and quantiles | Application latency |

# 🗁 Custom Metric Design

### 🖆 Identify the Measurement

Before implementing a custom metric, define the question it should answer.

Examples:

| Monitoring Question | Metric |
|---|---|
| How many orders were created? | `orders_created_total` |
| How many payments failed? | `payment_failures_total` |
| How many users are active? | `active_users` |
| How long does an API request take? | `http_request_duration_seconds` |
| How many messages are waiting? | `queue_messages_pending` |

A metric should have a clear operational purpose.

### 🖆 Metric Naming Conventions

Use descriptive names that identify the measured quantity.

Recommended examples:

```text
http_requests_total
payment_failures_total
active_users
database_connections_active
queue_messages_pending
http_request_duration_seconds
```

Recommended naming practices:

* Use lowercase characters.
* Separate words with underscores.
* Use a consistent application prefix where useful.
* Include units in metric names when appropriate.
* Use `_total` for cumulative counters.
* Avoid ambiguous names.
* Avoid embedding frequently changing values in metric names.

### 🖆 Metric Units

Use consistent units to avoid incorrect calculations.

| Measurement | Recommended Unit |
|---|---|
| Request duration | Seconds |
| Memory usage | Bytes |
| Network traffic | Bytes |
| Temperature | Celsius or another documented unit |
| Request count | Count |
| Processing rate | Operations per second |
| Percentage | Ratio or documented percentage |

For example, use seconds consistently for request duration rather than mixing milliseconds and seconds across services.

### 🖆 Labels and Dimensions

Labels provide context for a measurement.

Example:

```text
http_requests_total{
  service="customer-api",
  environment="production",
  method="GET",
  status="200"
}
```

Useful labels include:

* Service.
* Environment.
* Region.
* HTTP method.
* Response status.
* Operation type.
* Deployment version.

Avoid unbounded labels such as:

* Request ID.
* Session ID.
* User ID.
* Email address.
* Full URL containing arbitrary parameters.

These values can create excessive metric cardinality and expose sensitive information.

### 🖆 Metric Cardinality

Cardinality refers to the number of unique time series generated by metric names and their label combinations.

For example:

```text
http_requests_total{
  method="GET",
  status="200"
}
```

If there are:

* 4 HTTP methods.
* 6 status categories.
* 3 environments.
* 2 regions.

The potential number of combinations is:

\[
4 \times 6 \times 3 \times 2 = 144
\]

Adding a unique request ID to every series could increase cardinality dramatically.

High cardinality can increase:

* Memory consumption.
* Storage requirements.
* Query execution time.
* Ingestion costs.
* Monitoring platform load.

Keep labels bounded and predictable.

# 🗁 Application Instrumentation

### 🖆 What Is Instrumentation?

Instrumentation is the process of adding code or integrating libraries that record application measurements.

Instrumentation can be implemented using:

* Native application libraries.
* Prometheus client libraries.
* OpenTelemetry APIs.
* Framework integrations.
* Middleware.
* Database instrumentation.
* Cloud provider SDKs.

Instrumentation should measure meaningful application events without introducing unnecessary performance overhead.

### 🖆 Instrumentation Example

Consider an API endpoint that processes orders.

The application should record:

1. Total order requests.
2. Successful order requests.
3. Failed order requests.
4. Request processing duration.

A simplified measurement model:

```text
orders_created_total
orders_failed_total
order_processing_duration_seconds
```

### 🖆 Instrumentation Placement

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B["Request Middleware"]
    B --> C["Application Handler"]
    C --> D["Business Logic"]
    D --> E["Database Operation"]
    E --> F["Return Response"]
    B --> G["Request Counter"]
    B --> H["Request Duration"]
    D --> I["Business Event Counter"]
    E --> J["Database Operation Duration"]
```

Instrumentation can be placed at the application boundary, business logic layer, and dependency layer.

# 🗁 Custom Metrics with Prometheus

### 🖆 Prometheus Overview

Prometheus is an open-source monitoring and time-series database system commonly used for infrastructure and application metrics.

It typically collects metrics by scraping HTTP endpoints exposed by monitored applications or exporters.

A Prometheus-based architecture may contain:

* Instrumented applications.
* Exporters.
* Prometheus server.
* PromQL query engine.
* Alertmanager.
* Grafana dashboards.

### 🖆 Prometheus Architecture

```mermaid
flowchart TD
    A["Instrumented Application"] --> B["Metrics Endpoint"]
    C["Node Exporter"] --> D["Metrics Endpoint"]
    E["Other Exporters"] --> F["Metrics Endpoint"]
    B --> G["Prometheus Server"]
    D --> G
    F --> G
    G --> H["Time-Series Database"]
    G --> I["PromQL"]
    I --> J["Grafana"]
    I --> K["Alert Rules"]
    K --> L["Alertmanager"]
```

### 🖆 Expose a Metrics Endpoint

An instrumented application commonly exposes metrics through an HTTP endpoint:

```text
http://localhost:8000/metrics
```

A Prometheus-compatible endpoint may return:

```text
# HELP orders_created_total Total number of orders created
# TYPE orders_created_total counter
orders_created_total 1250

# HELP active_users Current number of active users
# TYPE active_users gauge
active_users 85
```

Prometheus can scrape this endpoint at configured intervals.

### 🖆 Prometheus Configuration

Example `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "customer-api"
    metrics_path: /metrics
    static_configs:
      - targets:
          - "localhost:8000"
```

This configuration tells Prometheus to scrape the application metrics endpoint every 15 seconds.

### 🖆 Query Custom Metrics with PromQL

Select the order counter:

```promql
orders_created_total
```

Calculate the order creation rate:

```promql
rate(orders_created_total[5m])
```

Calculate total orders created over one hour:

```promql
increase(orders_created_total[1h])
```

Select active users:

```promql
active_users
```

Calculate the average request duration from histogram data:

```promql
rate(order_processing_duration_seconds_sum[5m])
/
rate(order_processing_duration_seconds_count[5m])
```

### 🖆 Prometheus Alert Rule

Example `alerts.yml`:

```yaml
groups:
  - name: application-alerts
    rules:
      - alert: HighOrderFailureRate
        expr: |
          (
            rate(orders_failed_total[5m])
            /
            rate(orders_created_total[5m])
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High order failure rate"
          description: "Order failures exceed the configured threshold."
```

The expression is illustrative. In a real application, the numerator and denominator must represent compatible event populations and handle zero or missing request rates.

# 🗁 Custom Metrics with OpenTelemetry

### 🖆 OpenTelemetry Overview

OpenTelemetry is an open-source observability framework that provides APIs, SDKs, and collectors for generating, collecting, and exporting telemetry.

It supports:

* Metrics.
* Logs.
* Distributed traces.

OpenTelemetry helps standardize instrumentation across programming languages and monitoring platforms.

### 🖆 OpenTelemetry Metrics Architecture

```mermaid
flowchart TD
    A["Application Code"] --> B["OpenTelemetry API"]
    B --> C["OpenTelemetry SDK"]
    C --> D["Metric Reader or Exporter"]
    D --> E["OpenTelemetry Collector"]
    E --> F["Cloud Monitoring Platform"]
    E --> G["Prometheus-Compatible Backend"]
    E --> H["Other Observability Backend"]
```

### 🖆 OpenTelemetry Metric Instruments

Common metric instruments include:

| Instrument | Purpose |
|---|---|
| Counter | Records cumulative events |
| UpDownCounter | Records values that increase or decrease |
| Histogram | Records distributions of measurements |
| Gauge | Records current values through observable measurement callbacks |
| Observable Counter | Reports cumulative measurements through callbacks |
| Observable Gauge | Reports current measurements through callbacks |

The exact API names and available instruments depend on the language SDK and version.

### 🖆 Example: Python OpenTelemetry Counter

Install the packages:

```bash
pip install opentelemetry-api opentelemetry-sdk
```

Create a meter and counter:

```python
from opentelemetry import metrics
from opentelemetry.sdk.metrics import MeterProvider

provider = MeterProvider()
metrics.set_meter_provider(provider)

meter = metrics.get_meter("customer-api")

request_counter = meter.create_counter(
    name="http_requests_total",
    description="Total number of HTTP requests",
    unit="{request}"
)

request_counter.add(
    1,
    {
        "method": "GET",
        "status": "200",
        "environment": "production"
    }
)
```

This example creates a counter and records one successful GET request.

An exporter and reader must also be configured to send measurements to a monitoring backend.

### 🖆 Example: Python Histogram

```python
from opentelemetry import metrics

meter = metrics.get_meter("customer-api")

request_duration = meter.create_histogram(
    name="http_request_duration",
    description="HTTP request processing duration",
    unit="s"
)

request_duration.record(
    0.245,
    {
        "method": "POST",
        "route": "/orders",
        "status": "201"
    }
)
```

The histogram records an HTTP request duration of 245 milliseconds.

Use route templates instead of arbitrary full URLs to avoid high-cardinality labels.

# 🗁 Custom Metrics with AWS CloudWatch

### 🖆 CloudWatch Custom Metrics

Amazon CloudWatch supports custom metrics that applications and services can publish.

Custom metrics are useful when built-in AWS metrics do not cover application-specific measurements.

Examples:

```text
Company/Orders
Company/Payments
Company/CustomerAPI
Company/BackgroundJobs
```

### 🖆 Publish a Custom Metric Using AWS CLI

Publish a custom metric:

```bash
aws cloudwatch put-metric-data \
  --namespace Company/Orders \
  --metric-name OrdersCreated \
  --value 1250 \
  --unit Count
```

### 🖆 Publish a Metric with Dimensions

```bash
aws cloudwatch put-metric-data \
  --namespace Company/Orders \
  --metric-name OrdersCreated \
  --value 1250 \
  --unit Count \
  --dimensions Environment=Production,Region=Asia
```

Dimensions allow the metric to be filtered by environment and region.

### 🖆 Publish Multiple Metric Values

```bash
aws cloudwatch put-metric-data \
  --namespace Company/Payments \
  --metric-data '[
    {
      "MetricName": "PaymentSuccess",
      "Value": 950,
      "Unit": "Count"
    },
    {
      "MetricName": "PaymentFailure",
      "Value": 50,
      "Unit": "Count"
    }
  ]'
```

### 🖆 Retrieve Custom Metrics

```bash
aws cloudwatch get-metric-statistics \
  --namespace Company/Orders \
  --metric-name OrdersCreated \
  --dimensions Name=Environment,Value=Production Name=Region,Value=Asia \
  --start-time 2026-12-01T00:00:00Z \
  --end-time 2026-12-01T23:59:59Z \
  --period 300 \
  --statistics Sum
```

The command retrieves the sum of the matching metric measurements in five-minute periods.

### 🖆 Publish Metrics from an Application

Applications can use AWS SDKs to publish custom metrics.

Python example using Boto3:

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

cloudwatch.put_metric_data(
    Namespace="Company/Orders",
    MetricData=[
        {
            "MetricName": "OrdersCreated",
            "Dimensions": [
                {
                    "Name": "Environment",
                    "Value": "Production"
                }
            ],
            "Value": 1,
            "Unit": "Count"
        }
    ]
)
```

In production applications, consider batching measurements and handling retries rather than making a separate network request for every event.

# 🗁 Custom Metrics with Azure Monitor

### 🖆 Azure Custom Metrics

Azure Monitor supports custom metrics for application and resource monitoring.

Custom metrics can be used to measure:

* Business transactions.
* Application-specific performance.
* Background processing.
* Custom resource utilization.
* Application health indicators.

The appropriate publication method depends on the Azure service and telemetry integration being used.

### 🖆 Application Metrics with Azure Monitor

Azure Application Insights supports application telemetry and custom measurements.

Examples include:

* Custom events.
* Custom measurements.
* Request telemetry.
* Dependency telemetry.
* Exception telemetry.

An application can send custom measurements through supported Application Insights SDK integrations or OpenTelemetry-compatible instrumentation.

### 🖆 Example Custom Event

Conceptual event structure:

```json
{
  "name": "OrderCompleted",
  "measurements": {
    "orderValue": 125.50,
    "processingDuration": 0.42
  },
  "properties": {
    "environment": "production",
    "paymentMethod": "card"
  }
}
```

This event records an order completion and associated measurements.

Avoid including personal information or sensitive payment data in telemetry properties.

### 🖆 Query Custom Measurements

Application Insights uses Kusto Query Language (KQL) for querying supported telemetry tables.

Example query for custom events:

```kusto
customEvents
| where name == "OrderCompleted"
| summarize TotalOrders = count() by bin(timestamp, 5m)
| order by timestamp desc
```

Example query for request duration:

```kusto
requests
| summarize
    AverageDuration = avg(duration),
    MaximumDuration = max(duration)
    by bin(timestamp, 5m)
```

The exact table and field names depend on the telemetry schema and Application Insights configuration.

# 🗁 Custom Metrics with Google Cloud Monitoring

### 🖆 Google Cloud Custom Metrics

Google Cloud Monitoring supports user-defined metrics for monitoring application and infrastructure behavior.

Custom metrics allow applications to publish measurements that are not available through built-in service metrics.

Examples:

```text
custom.googleapis.com/orders/created
custom.googleapis.com/payments/failed
custom.googleapis.com/application/active_users
```

### 🖆 Custom Metric Descriptor

A custom metric descriptor defines information about a metric, such as:

* Metric type.
* Metric kind.
* Value type.
* Unit.
* Description.
* Labels.

A well-defined descriptor helps ensure measurements are interpreted consistently.

### 🖆 Example Custom Metric Concept

```text
Metric Type:
custom.googleapis.com/orders/created

Metric Kind:
CUMULATIVE

Value Type:
INT64

Unit:
1

Labels:
environment
region
```

The metric represents cumulative order creation measurements.

### 🖆 Publish Custom Metrics

Applications can use the Google Cloud Monitoring API or supported client libraries to write custom time-series data.

The application generally needs:

1. A valid Google Cloud project.
2. A defined custom metric descriptor.
3. Appropriate IAM permissions.
4. A correctly formatted time-series payload.
5. A valid timestamp and metric value.

A service account or workload identity should provide the application's authentication.

### 🖆 Query Custom Metrics

Custom metrics can be explored through:

* Google Cloud Console Metrics Explorer.
* Cloud Monitoring API.
* Cloud Monitoring dashboards.
* Alerting policies.

Example metric type:

```text
custom.googleapis.com/orders/created
```

Use resource and metric labels to filter measurements by environment, service, or region.

# 🗁 Custom Metrics for Microservices

### 🖆 Why Microservices Need Custom Metrics

A microservices architecture may contain many independently deployed services.

Each service has its own:

* Request volume.
* Processing duration.
* Error rate.
* Dependency calls.
* Queue activity.
* Resource consumption.

Custom metrics help provide service-level visibility.

### 🖆 Example Microservices Metrics

| Service | Custom Metrics |
|---|---|
| Authentication | Login attempts, login failures |
| Customer | Registration count, profile update count |
| Orders | Orders created, orders cancelled |
| Payments | Payment success, payment failure |
| Inventory | Available stock, reservation failures |
| Notifications | Messages sent, delivery failures |

### 🖆 Service-Level Metric Architecture

```mermaid
flowchart TD
    A["API Gateway"] --> B["Authentication Service"]
    A --> C["Order Service"]
    C --> D["Payment Service"]
    C --> E["Inventory Service"]
    D --> F["Notification Service"]
    B --> G["Metrics Pipeline"]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H["Central Monitoring Platform"]
    H --> I["Service Dashboards"]
    H --> J["Alerting"]
```

### 🖆 Correlating Metrics Across Services

Use consistent attributes such as:

* Service name.
* Environment.
* Region.
* Deployment version.
* Operation type.

Metrics provide aggregated service behavior. Distributed traces provide request-level relationships across service boundaries.

Do not use trace IDs as metric labels. Trace IDs belong in traces and, where supported, can be linked from logs.

# 🗁 Custom Metrics for Background Jobs and Queues

### 🖆 Background Job Metrics

Background processing systems need metrics that describe job execution and backlog.

Useful metrics include:

```text
jobs_submitted_total
jobs_completed_total
jobs_failed_total
jobs_pending
job_processing_duration_seconds
job_retries_total
```

### 🖆 Queue Metrics

Queue monitoring helps identify processing delays and capacity problems.

Important measurements include:

* Queue depth.
* Oldest message age.
* Messages published.
* Messages consumed.
* Messages rejected.
* Dead-letter messages.
* Processing duration.
* Consumer concurrency.

### 🖆 Queue Monitoring Example

```mermaid
flowchart TD
    A["Producer"] --> B["Message Queue"]
    B --> C["Consumer"]
    C --> D["Processing Result"]
    B --> E["Queue Depth Metric"]
    C --> F["Processing Duration Metric"]
    C --> G["Failure Counter"]
    E --> H["Monitoring Platform"]
    F --> H
    G --> H
```

A growing queue depth combined with increasing oldest-message age may indicate that consumers cannot keep up with incoming traffic.

# 🗁 Custom Metrics for Business Monitoring

### 🖆 Business Metrics

Business metrics measure activities and outcomes that matter to an organization.

Examples:

* New registrations.
* Orders created.
* Payments completed.
* Refunds processed.
* Subscriptions renewed.
* Checkout conversion rate.
* Revenue generated.

### 🖆 Business Metric Design

Consider an online store.

Possible metrics:

```text
orders_created_total
orders_completed_total
orders_cancelled_total
payments_successful_total
payments_failed_total
refunds_processed_total
```

These metrics help connect technical operations with business performance.

### 🖆 Conversion Rate

Conversion rate measures the percentage of users who complete a desired action.

\[
\text{Conversion Rate} =
\frac{\text{Successful Conversions}}{\text{Eligible Visitors}}
\times 100
\]

Example:

```text
Visitors: 10,000
Completed Purchases: 650

Conversion Rate:
(650 / 10,000) × 100 = 6.5%
```

### 🖆 Payment Success Rate

\[
\text{Payment Success Rate} =
\frac{\text{Successful Payments}}{\text{Payment Attempts}}
\times 100
\]

Example:

```text
Payment Attempts: 2,000
Successful Payments: 1,900

Payment Success Rate: 95%
```

Define the population carefully. For example, decide whether retried transactions count as separate attempts.

# 🗁 Custom Metric Collection Strategies

### 🖆 Push-Based Collection

In a push-based model, an application sends metrics directly to a monitoring platform or collector.

```mermaid
flowchart LR
    A["Application"] --> B["Metric Exporter"]
    B --> C["Monitoring Backend"]
```

Advantages:

* Suitable for short-lived workloads.
* Application controls publication timing.
* Useful for managed metric ingestion APIs.

Limitations:

* Requires outbound connectivity.
* Applications must handle publication failures.
* High-frequency individual requests can create unnecessary overhead.

### 🖆 Pull-Based Collection

In a pull-based model, the monitoring system periodically retrieves metrics from an application endpoint.

```mermaid
flowchart LR
    A["Application Metrics Endpoint"] --> B["Monitoring Scraper"]
    B --> C["Monitoring Backend"]
    B -.->|Periodic HTTP Request| A
```

Advantages:

* Centralized collection scheduling.
* Collector controls scrape intervals.
* Easier discovery of unavailable endpoints.
* Commonly used by Prometheus.

Limitations:

* The endpoint must be reachable.
* Short-lived jobs may disappear before collection.
* Scrape intervals affect detection granularity.

### 🖆 Push vs. Pull Comparison

| Characteristic | Push | Pull |
|---|---|---|
| Data transfer | Application sends metrics | Collector retrieves metrics |
| Scheduling | Application or exporter | Monitoring system |
| Common use | Cloud metric APIs | Prometheus scraping |
| Short-lived jobs | Often suitable | May require special handling |
| Connectivity | Outbound access required | Scraper must reach endpoint |
| Failure handling | Publisher retries and buffering | Scraper retries collection |

Choose the collection model according to workload lifecycle, platform capabilities, and network architecture.

# 🗁 Custom Metric Validation

### 🖆 Validate Metric Definitions

Before publishing a metric, verify:

* Metric name is meaningful.
* Unit is consistent.
* Value type is appropriate.
* Labels are bounded.
* Metric type matches the measurement.
* Metric represents a clearly defined concept.
* No sensitive information is exposed.

### 🖆 Validate Metric Values

Check for:

* Unexpected negative values.
* Invalid timestamps.
* Duplicate measurements.
* Incorrect units.
* Counter resets.
* Missing values.
* Impossible measurement ranges.

For example, a CPU utilization metric represented as a percentage should normally remain within 0–100%.

### 🖆 Validate Collection and Ingestion

Confirm that:

1. Application instrumentation records measurements.
2. The exporter or collector receives them.
3. Telemetry reaches the backend.
4. The monitoring platform stores the measurements.
5. Queries return expected values.
6. Dashboards display correct units.
7. Alert rules evaluate correctly.

# 🗁 Custom Metrics Security

### 🖆 Protect Metric Data

Custom metrics can reveal application behavior, business activity, and infrastructure details.

Use:

* Least-privilege IAM permissions.
* Dedicated service identities.
* Encrypted telemetry transport.
* Secure monitoring endpoints.
* Restricted dashboard access.
* Audit logging.
* Appropriate retention policies.

### 🖆 Avoid Sensitive Labels

Do not publish:

* Passwords.
* Access tokens.
* API keys.
* Payment card information.
* Personal email addresses.
* Authentication secrets.
* Sensitive customer identifiers.

Use non-sensitive classifications or bounded categories instead.

### 🖆 Secure Metric Publishing

For application-to-cloud publishing:

* Prefer workload identities or managed identities.
* Avoid hardcoded access keys.
* Restrict publication permissions to required metric namespaces or resources where supported.
* Rotate credentials when static credentials are unavoidable.
* Monitor unexpected metric publication.
* Protect collector configuration and endpoints.

# 🗁 Custom Metrics Performance and Cost

### 🖆 Instrumentation Overhead

Metric instrumentation consumes application resources.

Potential overhead includes:

* CPU usage.
* Memory allocation.
* Lock contention.
* Serialization.
* Network traffic.
* Exporter processing.

Use efficient libraries and avoid making synchronous telemetry network calls in critical request paths.

### 🖆 Batch Metric Publication

Publishing every event individually can create unnecessary network and ingestion overhead.

Batching can improve efficiency by sending multiple measurements together.

Example conceptual flow:

```mermaid
flowchart TD
    A["Application Events"] --> B["Metric Buffer"]
    B --> C["Batch Collection"]
    C --> D["Periodic Export"]
    D --> E["Monitoring Backend"]
```

Use bounded buffers and define behavior when the exporter is unavailable.

### 🖆 Control Cardinality

Avoid creating a new time series for every user, session, request, or arbitrary URL.

Prefer bounded labels such as:

```text
environment
service
region
method
status_class
operation
```

### 🖆 Sampling and Aggregation

For very high-volume applications, aggregate or sample measurements when appropriate.

Examples:

* Record request duration distributions rather than exporting every request as an individual metric.
* Aggregate counts over short intervals.
* Use histogram buckets for latency analysis.
* Export selected dimensions instead of every possible attribute.

Do not apply sampling to metrics in a way that silently changes their meaning.

# 🗁 Practical Lab: Build Custom Application Metrics

### 🖆 Lab Objective

Create custom metrics for a sample order-processing API.

The API should measure:

* Total orders created.
* Failed order attempts.
* Active requests.
* Request duration.
* Pending background jobs.

### 🖆 Step 1: Define the Metrics

| Metric | Type | Unit |
|---|---|---|
| `orders_created_total` | Counter | Count |
| `orders_failed_total` | Counter | Count |
| `active_requests` | Gauge | Count |
| `order_processing_duration_seconds` | Histogram | Seconds |
| `jobs_pending` | Gauge | Count |

### 🖆 Step 2: Define Labels

Use:

```text
service
environment
region
operation
status
```

Keep label values bounded and avoid customer-specific identifiers.

### 🖆 Step 3: Implement a Prometheus Python Example

Install the client library:

```bash
pip install prometheus-client
```

Create `app.py`:

```python
import time

from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    start_http_server
)

orders_created = Counter(
    "orders_created_total",
    "Total number of orders created",
    ["environment"]
)

orders_failed = Counter(
    "orders_failed_total",
    "Total number of failed order attempts",
    ["environment"]
)

active_requests = Gauge(
    "active_requests",
    "Number of requests currently being processed"
)

order_duration = Histogram(
    "order_processing_duration_seconds",
    "Order processing duration",
    buckets=(0.1, 0.25, 0.5, 1, 2, 5)
)

def create_order():
    active_requests.inc()
    started = time.perf_counter()

    try:
        # Simulate order processing.
        time.sleep(0.2)

        orders_created.labels(
            environment="development"
        ).inc()

    except Exception:
        orders_failed.labels(
            environment="development"
        ).inc()

        raise

    finally:
        order_duration.observe(
            time.perf_counter() - started
        )

        active_requests.dec()


if __name__ == "__main__":
    start_http_server(8000)

    while True:
        create_order()
        time.sleep(1)
```

### 🖆 Step 4: Run the Application

```bash
python app.py
```

Open the metrics endpoint:

```text
http://localhost:8000/metrics
```

You should see metrics such as:

```text
orders_created_total{environment="development"} 1.0
active_requests 0.0
```

Values will change as the application processes orders.

### 🖆 Step 5: Configure Prometheus

Create `prometheus.yml`:

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "order-api"
    static_configs:
      - targets:
          - "localhost:8000"
```

Start Prometheus with this configuration.

### 🖆 Step 6: Query the Metrics

Total orders:

```promql
orders_created_total
```

Order creation rate:

```promql
rate(orders_created_total[5m])
```

Average order processing duration:

```promql
rate(order_processing_duration_seconds_sum[5m])
/
rate(order_processing_duration_seconds_count[5m])
```

Current active requests:

```promql
active_requests
```

### 🖆 Step 7: Create an Alert

Example alert rule:

```yaml
groups:
  - name: order-service-alerts
    rules:
      - alert: HighOrderFailureRate
        expr: |
          (
            rate(orders_failed_total[5m])
            /
            (
              rate(orders_failed_total[5m])
              +
              rate(orders_created_total[5m])
            )
          ) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Order failure rate is high"
```

The example treats successful and failed attempts as separate outcome counters. In a production implementation, ensure both counters are incremented exactly once for every completed attempt and account for zero traffic.

### 🖆 Step 8: Extend the Lab

Add custom metrics for:

* Payment processing.
* Database query duration.
* Queue message count.
* Cache hit ratio.
* Background job failures.

Create a dashboard that displays the most important measurements.

# 🗁 Troubleshooting Custom Metrics

### 🖆 Custom Metric Is Not Appearing

Possible causes:

* Instrumentation is not executed.
* Exporter is not configured.
* Metrics endpoint is unavailable.
* Collector cannot reach the application.
* Cloud permissions are missing.
* Metric namespace is incorrect.
* Metric has not yet been ingested.
* Query uses incorrect labels.

Investigation:

1. Check the application instrumentation code.
2. Inspect the metrics endpoint.
3. Verify exporter configuration.
4. Check collector logs.
5. Confirm network connectivity.
6. Verify metric publishing permissions.
7. Search using the exact metric name.
8. Inspect the selected time range.

### 🖆 Metric Values Are Incorrect

Possible causes:

* Wrong metric type.
* Incorrect unit.
* Counter incremented more than once.
* Gauge not updated correctly.
* Incorrect aggregation.
* Process restart reset a counter.
* Duplicate telemetry publication.

Verify the measurement logic at the point where the application records the event.

### 🖆 Metrics Have Excessive Cardinality

Possible causes:

* User IDs used as labels.
* Request IDs included in dimensions.
* Arbitrary URLs used as labels.
* Unbounded error messages.
* Dynamic values embedded in metric names.

Improvements:

* Remove unnecessary labels.
* Use bounded categories.
* Move detailed event information to logs.
* Use traces for request-level correlation.
* Review metric definitions before deployment.

### 🖆 Metrics Are Delayed

Possible causes:

* Export interval is too long.
* Metric buffer is full.
* Collector is overloaded.
* Network connectivity is unstable.
* Backend ingestion is throttled.
* Exporter retries are excessive.

Check the timestamps of measurements, collection, and ingestion to identify where the delay occurs.

### 🖆 Application Performance Degrades After Instrumentation

Possible causes:

* Synchronous publishing in request handlers.
* Excessive metric creation.
* Expensive label processing.
* Unbounded buffers.
* Excessive collection frequency.
* Blocking exporter operations.

Improvements:

* Use asynchronous or buffered export where appropriate.
* Batch telemetry.
* Reduce unnecessary instruments.
* Bound buffers.
* Avoid high-cardinality labels.
* Benchmark instrumentation overhead.

# 🗁 Best Practices

* Define a clear purpose for every custom metric.
* Use descriptive and consistent names.
* Choose the correct metric instrument.
* Use consistent units.
* Keep labels bounded.
* Avoid personally identifiable and sensitive data.
* Monitor business-critical application events.
* Use histograms for latency distributions where appropriate.
* Calculate counter rates correctly.
* Batch metric publication when supported.
* Avoid synchronous telemetry operations in critical request paths.
* Validate metric values before publication.
* Monitor collector and exporter health.
* Apply least-privilege publishing permissions.
* Track ingestion volume and cardinality.
* Use metrics together with logs and traces.
* Test metric collection during application failures.
* Document metric definitions and ownership.
* Review custom metrics periodically.
* Remove unused and duplicate metrics.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What are custom cloud metrics?
2. Why are built-in metrics insufficient for some applications?
3. What is the difference between a counter and a gauge?
4. When should a histogram be used?
5. What is a metric label?
6. What is metric cardinality?
7. What is application instrumentation?
8. What is the difference between push-based and pull-based collection?
9. What is OpenTelemetry?
10. How does Prometheus collect metrics?
11. Why should request IDs not normally be metric labels?
12. Why is batching useful for metric publication?

### 🖆 Practical Questions

1. Design five custom metrics for an e-commerce application.
2. Create a counter for successful payments.
3. Create a gauge for pending queue messages.
4. Explain how to expose a Prometheus metrics endpoint.
5. Write a PromQL expression for request rate over five minutes.
6. Describe how to publish a custom metric to AWS CloudWatch.
7. Explain how Application Insights can record custom events.
8. Describe the process of creating a custom metric in Google Cloud Monitoring.
9. Explain how to investigate a missing custom metric.
10. Identify ways to reduce metric cardinality and ingestion costs.

### 🖆 Answers

1. Custom metrics are application- or organization-defined measurements that provide visibility beyond built-in cloud metrics.
2. Built-in metrics generally describe infrastructure and managed service behavior rather than internal business processes.
3. A counter increases cumulatively; a gauge represents a value that can increase or decrease.
4. Histograms are useful for recording distributions such as request duration.
5. A label provides context for filtering and grouping metric measurements.
6. Cardinality is the number of unique time series created by metric names and label combinations.
7. Instrumentation is the process of adding code or libraries that record application measurements.
8. Push sends metrics from the application; pull retrieves metrics from an endpoint.
9. OpenTelemetry is a framework for generating, collecting, and exporting metrics, logs, and traces.
10. Prometheus periodically scrapes configured application or exporter endpoints.
11. Request IDs are usually unique and can create excessive cardinality.
12. Batching reduces individual network operations and can improve telemetry publishing efficiency.

# 🗁 Summary

Custom metrics extend cloud monitoring beyond built-in infrastructure measurements. They provide visibility into application behavior, business transactions, background processing, and service-specific performance.

Effective custom metric implementation requires meaningful metric definitions, appropriate instruments, consistent units, bounded labels, reliable collection, and secure publication.

Prometheus, OpenTelemetry, AWS CloudWatch, Azure Monitor, and Google Cloud Monitoring provide different approaches to collecting and analyzing custom measurements.

The next topic focuses on cloud logging, another essential telemetry signal used to understand application events, investigate failures, and maintain operational visibility.
