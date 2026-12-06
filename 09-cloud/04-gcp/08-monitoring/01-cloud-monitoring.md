# Google Cloud Monitoring

Google Cloud Monitoring is an observability service that helps organizations measure, analyze, and monitor the health, performance, availability, and behavior of their cloud infrastructure and applications.

It collects metrics from Google Cloud services, virtual machines, applications, and supported external systems.

Cloud Monitoring provides dashboards, alerting policies, uptime checks, service-level objectives, and monitoring integrations.

It helps engineering teams detect problems, investigate performance degradation, monitor resource utilization, and maintain reliable production environments.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Monitoring.
* Explain metrics, time series, and monitored resources.
* Understand metric types and labels.
* Navigate the Cloud Monitoring interface.
* Create dashboards and charts.
* Configure alerting policies.
* Understand notification channels.
* Create uptime checks.
* Understand service-level objectives.
* Use Monitoring Query Language (MQL) and PromQL.
* Monitor Compute Engine and Cloud Run.
* Integrate application metrics.
* Troubleshoot monitoring problems.
* Apply monitoring best practices.

# 🗁 What Is Google Cloud Monitoring?

Google Cloud Monitoring is a managed observability platform for collecting and analyzing time-series metrics.

It helps answer operational questions such as:

* Is an application available?
* How much CPU is a virtual machine using?
* Is memory consumption increasing?
* Are HTTP requests failing?
* Is application latency increasing?
* Are database connections approaching their limits?
* Is a service meeting its availability target?

Cloud Monitoring provides visibility into infrastructure and application behavior.

# 🗁 Cloud Monitoring Architecture

Monitoring involves collecting metrics, storing time-series data, evaluating conditions, and notifying operators.

```mermaid
flowchart TD
    A["Cloud Resources and Applications"] --> B["Metric Collection"]
    B --> C["Cloud Monitoring"]
    C --> D["Metrics and Time Series"]
    D --> E["Dashboards and Charts"]
    D --> F["Alerting Policies"]
    F --> G["Notification Channels"]
    G --> H["Operations Team"]
```

Metrics can originate from Google Cloud services, monitoring agents, application instrumentation, and supported external integrations.

# 🗁 Key Cloud Monitoring Components

| Component | Purpose |
|---|---|
| Metrics | Measurements of system behavior |
| Monitored resources | Resources associated with metric data |
| Time series | Measurements over time |
| Metric labels | Dimensions used to identify and filter data |
| Dashboards | Visual representation of metrics |
| Alerting policies | Rules that detect conditions requiring attention |
| Notification channels | Destinations for alert notifications |
| Uptime checks | Availability checks for endpoints |
| SLO monitoring | Evaluation of service-level objectives |
| Monitoring agents | Collect guest operating system and application metrics |

# 🗁 Understanding Metrics

A metric is a measurement describing the behavior or state of a system.

Examples include:

```text
CPU utilization
Memory utilization
Disk utilization
Network traffic
Request count
Request latency
Error rate
Database connections
```

Metrics allow engineers to understand system behavior over time.

For example, monitoring CPU utilization helps identify resource saturation and determine whether a virtual machine needs additional capacity.

# 🗁 Metric Types

Google Cloud Monitoring supports different metric kinds and value types.

Metric kinds describe how measurements behave over time.

| Metric Kind | Description |
|---|---|
| Gauge | Represents a value measured at a particular point in time |
| Delta | Represents a change over an interval |
| Cumulative | Represents an accumulated value that increases over time until reset |

Value types describe the data representation.

| Value Type | Description |
|---|---|
| BOOL | Boolean value |
| INT64 | Integer value |
| DOUBLE | Floating-point value |
| STRING | Text value |
| DISTRIBUTION | Statistical distribution of measurements |

For example, CPU utilization is commonly represented as a gauge, while request counts may be represented using delta or cumulative metrics depending on the metric definition.

# 🗁 Understanding Time Series

A time series represents measurements of a metric over time for a particular monitored resource and set of metric labels.

Example:

```text
Metric: CPU Utilization
Resource: Compute Engine VM
Instance: app-server-01

10:00 -> 35%
10:01 -> 42%
10:02 -> 48%
10:03 -> 71%
10:04 -> 83%
```

Time-series data helps identify trends, sudden changes, and performance anomalies.

# 🗁 Monitored Resources

A monitored resource represents the entity associated with a metric.

Examples include:

* Compute Engine instances.
* Cloud Run services.
* Cloud Storage buckets.
* Google Kubernetes Engine clusters.
* Cloud SQL instances.
* Application environments.

A metric identifies what is measured, while the monitored resource identifies where the measurement originates.

# 🗁 Metric Labels

Metric labels provide additional dimensions for filtering and grouping metric data.

For example, an HTTP request metric might contain labels such as:

```text
method = GET
status_code = 200
service = backend-api
region = asia-south1
```

Labels allow engineers to analyze metrics by service, location, response code, or other supported dimensions.

Avoid unnecessary high-cardinality labels, such as unique request IDs or arbitrary user identifiers, because they can increase monitoring costs and complicate analysis.

# 🗁 Built-In Metrics

Google Cloud services automatically provide many metrics.

Examples:

| Service | Example Metrics |
|---|---|
| Compute Engine | CPU utilization, disk throughput, network traffic |
| Cloud Run | Request count, request latency, container instance count |
| Cloud SQL | CPU utilization, memory usage, connections |
| Cloud Storage | Request count, storage usage |
| Google Kubernetes Engine | Node utilization, workload metrics |
| Load Balancing | Request count, latency, backend health |

Metric availability and naming depend on the service and resource configuration.

# 🗁 Google Cloud Monitoring Interface

Open Google Cloud Console:

[Google Cloud Monitoring](https://console.cloud.google.com/monitoring)

The Monitoring interface provides access to:

* Overview.
* Dashboards.
* Metrics Explorer.
* Alerting.
* Uptime checks.
* SLO monitoring.
* Service monitoring.
* Settings and integrations.

The available features depend on project configuration and permissions.

# 🗁 Enabling Cloud Monitoring

Cloud Monitoring is provided as a Google Cloud service.

Check whether the API is enabled:

```bash
gcloud services list \
  --enabled \
  --filter="name:monitoring.googleapis.com"
```

Enable it if necessary:

```bash
gcloud services enable monitoring.googleapis.com
```

The identity performing this operation needs permission to enable services.

# 🗁 Metrics Explorer

Metrics Explorer is used to explore, filter, aggregate, and visualize metric data.

Typical workflow:

1. Open Cloud Monitoring.
2. Navigate to Metrics Explorer.
3. Select a metric.
4. Select the monitored resource.
5. Apply filters.
6. Choose an aggregation method.
7. Configure the time range.
8. Inspect the resulting chart.

Example metric:

```text
Compute Engine
  → Instance
    → CPU utilization
```

Metrics Explorer is useful for investigating resource utilization and performance trends.

# 🗁 Metric Aggregation

Aggregation combines metric measurements to make data easier to analyze.

Common aggregation methods include:

| Aggregation | Purpose |
|---|---|
| Mean | Average measurements |
| Sum | Total measurements |
| Maximum | Highest observed value |
| Minimum | Lowest observed value |
| Count | Number of measurements |
| Rate | Change per unit of time, where applicable |

Example:

Suppose a service reports these request counts:

```text
Minute 1: 100
Minute 2: 150
Minute 3: 200
```

The total is:

```text
100 + 150 + 200 = 450 requests
```

The average is:

```text
450 / 3 = 150 requests per minute
```

Aggregation should match the metric kind and the operational question being investigated.

# 🗁 Creating a Monitoring Dashboard

Dashboards organize related metrics into a single view.

A production application dashboard might contain:

* CPU utilization.
* Memory utilization.
* Request rate.
* Error rate.
* Request latency.
* Database connections.
* Instance count.
* Availability.

A well-designed dashboard provides a quick overview of application health.

# 🗁 Dashboard Architecture

```mermaid
flowchart TD
    A["Application Dashboard"] --> B["Infrastructure Metrics"]
    A --> C["Application Metrics"]
    A --> D["Availability Metrics"]
    A --> E["Database Metrics"]
    B --> F["CPU, Memory, Disk, Network"]
    C --> G["Requests, Errors, Latency"]
    D --> H["Uptime and SLO"]
    E --> I["Connections and Query Performance"]
```

# 🗁 Creating a Dashboard Using Google Cloud CLI

Cloud Monitoring dashboards can be managed through the Cloud Monitoring API.

Create a dashboard definition file named `dashboard.json`:

```json
{
  "displayName": "Backend Application Dashboard",
  "mosaicLayout": {
    "columns": 12,
    "tiles": []
  }
}
```

Create the dashboard using the REST API:

```bash
ACCESS_TOKEN=$(gcloud auth print-access-token)

curl -X POST \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  "https://monitoring.googleapis.com/v1/projects/PROJECT_ID/dashboards" \
  -d @dashboard.json
```

The example creates an empty dashboard. Add chart tiles to the `tiles` array to visualize specific metrics.

# 🗁 Alerting Policies

Alerting policies detect conditions that require operational attention.

Examples:

* CPU utilization remains above 85%.
* An application returns too many HTTP 5xx responses.
* A VM becomes unavailable.
* Database connections approach the configured limit.
* Application latency exceeds a defined threshold.

An alerting policy evaluates one or more conditions and can generate incidents when the configured trigger criteria are met.

# 🗁 Alerting Architecture

```mermaid
flowchart TD
    A["Metric Data"] --> B["Alerting Policy"]
    B --> C["Evaluate Conditions"]
    C --> D{"Condition Met?"}
    D -->|No| E["Continue Monitoring"]
    D -->|Yes| F["Open Incident"]
    F --> G["Notification Channel"]
    G --> H["Operations Team"]
```

# 🗁 Types of Alert Conditions

Alert conditions can evaluate different types of monitoring signals.

| Condition | Example |
|---|---|
| Metric threshold | CPU utilization above 85% |
| Metric absence | Expected heartbeat metric missing |
| Rate of change | Sudden increase in errors |
| Monitoring query | PromQL expression evaluates to a problem |
| Log-based metric | Error count exceeds threshold |
| Service-level objective | Error budget consumption becomes excessive |

The available condition types depend on the alerting configuration.

# 🗁 Creating an Alerting Policy

Example: Create an alert when a VM's CPU utilization remains above a threshold.

The following example uses a Cloud Monitoring API policy definition.

```json
{
  "displayName": "High CPU Utilization",
  "conditions": [
    {
      "displayName": "CPU utilization above 85 percent",
      "conditionThreshold": {
        "filter": "metric.type=\"compute.googleapis.com/instance/cpu/utilization\" AND resource.type=\"gce_instance\"",
        "comparison": "COMPARISON_GT",
        "thresholdValue": 0.85,
        "duration": "300s",
        "aggregations": [
          {
            "alignmentPeriod": "60s",
            "perSeriesAligner": "ALIGN_MEAN"
          }
        ]
      }
    }
  ],
  "combiner": "OR",
  "enabled": true
}
```

Save the file as `cpu-alert.json`.

Create the policy:

```bash
ACCESS_TOKEN=$(gcloud auth print-access-token)

curl -X POST \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  "https://monitoring.googleapis.com/v3/projects/PROJECT_ID/alertPolicies" \
  -d @cpu-alert.json
```

The threshold value is expressed as a fraction for this metric.

# 🗁 Notification Channels

Notification channels define where alert notifications are delivered.

Common destinations include:

* Email.
* SMS, where supported.
* Google Chat integrations.
* PagerDuty integrations.
* Slack integrations.
* Webhook endpoints.
* Other supported notification integrations.

A notification channel must be configured before it can be selected in an alerting policy.

Example alert policy configuration:

```json
{
  "notificationChannels": [
    "projects/PROJECT_ID/notificationChannels/CHANNEL_ID"
  ]
}
```

A notification channel identifier refers to an existing channel in the project.

# 🗁 Incident Management

When an alerting policy triggers, Cloud Monitoring can create an incident.

An incident represents an active condition requiring investigation.

Operational workflow:

1. Receive the alert.
2. Open the incident.
3. Inspect the triggering condition.
4. Examine related metrics.
5. Review application logs.
6. Identify the underlying cause.
7. Apply corrective action.
8. Verify recovery.
9. Close the incident.

Alerting should provide actionable information rather than generating excessive notifications.

# 🗁 Uptime Checks

Uptime checks periodically test whether a resource or endpoint is accessible.

They can monitor:

* Public HTTP endpoints.
* HTTPS endpoints.
* Supported TCP services.
* Internal resources through supported private-check configurations.

Example:

```text
https://api.example.com/health
```

A health endpoint might return:

```json
{
  "status": "ok"
}
```

An uptime check can verify that the endpoint responds successfully within the configured conditions.

# 🗁 Uptime Check Architecture

```mermaid
flowchart TD
    A["Cloud Monitoring Uptime Check"] --> B["Target Endpoint"]
    B --> C["HTTP or HTTPS Request"]
    C --> D["Evaluate Response"]
    D --> E{"Check Successful?"}
    E -->|Yes| F["Record Successful Check"]
    E -->|No| G["Record Failed Check"]
    G --> H["Evaluate Alert Policy"]
```

Uptime checks help detect external availability problems but do not prove that every application feature works correctly.

# 🗁 Service-Level Indicators

A Service-Level Indicator (SLI) is a measurable indicator of service performance.

Examples include:

* Availability.
* Request latency.
* Error rate.
* Successful request ratio.
* Throughput.

Example availability calculation:

\[
Availability =
\frac{Successful\ Requests}{Total\ Requests}
\times 100
\]

If an application processes 99,000 successful requests out of 100,000 total requests:

\[
Availability = \frac{99,000}{100,000}\times100 = 99\%
\]

SLIs provide measurable evidence of service behavior.

# 🗁 Service-Level Objectives

A Service-Level Objective (SLO) defines a target value for an SLI over a specific measurement period.

Example:

```text
Availability SLO: 99.9%
Measurement Window: 30 days
```

An SLO helps teams evaluate whether a service is meeting its reliability goals.

Cloud Monitoring supports SLO monitoring for supported services.

# 🗁 Service-Level Agreements

A Service-Level Agreement (SLA) is a formal commitment between a service provider and a customer.

It may define:

* Availability commitments.
* Measurement methodology.
* Service credits.
* Exclusions.
* Support responsibilities.

An SLO is an operational reliability target, while an SLA is a formal service commitment.

| Concept | Meaning |
|---|---|
| SLI | What is measured |
| SLO | Target for the measurement |
| SLA | Formal service commitment |

# 🗁 Error Budgets

An error budget represents the amount of unreliability allowed under an SLO.

For an availability target of 99.9%:

\[
Error\ Budget = 100\% - 99.9\% = 0.1\%
\]

For a 30-day period:

\[
30 \times 24 \times 60 \times 0.001 = 43.2\ minutes
\]

The approximate downtime budget is 43.2 minutes during the 30-day measurement window.

Error budgets help engineering teams balance feature delivery and reliability work.

# 🗁 Monitoring Query Language

Monitoring Query Language (MQL) is a query language historically used to retrieve and manipulate Cloud Monitoring time-series data.

It supports operations such as:

* Selecting metrics.
* Filtering time series.
* Aggregating measurements.
* Grouping results.
* Joining compatible data sets.

Example MQL-style query:

```text
fetch gce_instance
| metric 'compute.googleapis.com/instance/cpu/utilization'
| group_by 1m, [avg_cpu: mean(value.utilization)]
```

MQL remains relevant to existing monitoring workflows, although Google Cloud has moved toward PromQL for many new query experiences.

# 🗁 PromQL

Prometheus Query Language (PromQL) is used to query time-series metrics.

Cloud Monitoring supports PromQL for querying compatible metrics.

Example:

```promql
avg(
  rate(http_requests_total[5m])
)
```

This calculates an average request rate over a five-minute range, subject to the metric's labels and available time series.

Another example:

```promql
100 *
(
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total[5m]))
)
```

This calculates the percentage of HTTP 5xx requests relative to total requests, assuming the metric exposes compatible request counters and labels.

# 🗁 Compute Engine Monitoring

Compute Engine provides metrics for monitoring virtual machine performance.

Common metrics include:

| Metric | Purpose |
|---|---|
| CPU utilization | Measures processor utilization |
| Disk read bytes | Measures disk read throughput |
| Disk write bytes | Measures disk write throughput |
| Network received bytes | Measures incoming traffic |
| Network sent bytes | Measures outgoing traffic |
| Instance uptime | Helps monitor instance availability |

Some guest operating system metrics require the Ops Agent.

# 🗁 Google Cloud Ops Agent

The Ops Agent collects guest operating system metrics and logs from supported Compute Engine environments.

It can provide:

* CPU metrics.
* Memory metrics.
* Disk metrics.
* Network metrics.
* Application logs.
* System logs.

Install the agent using the supported installation instructions for the VM's operating system.

For supported Linux environments, a common installation approach is:

```bash
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh

sudo bash add-google-cloud-ops-agent-repo.sh --also-install
```

Installation commands and supported operating systems can change. Verify compatibility with the current Ops Agent documentation.

# 🗁 Cloud Run Monitoring

Cloud Run exposes metrics for serverless application monitoring.

Examples include:

* Request count.
* Request latency.
* Container instance count.
* Container CPU utilization.
* Container memory utilization.
* Container startup latency.
* Billable instance time.

These metrics help identify scaling problems, resource pressure, and application performance degradation.

# 🗁 Custom Application Metrics

Applications can publish custom metrics to Cloud Monitoring using the Monitoring API or supported client libraries.

Custom metrics are useful when built-in metrics do not represent business or application-specific behavior.

Examples:

```text
orders_processed
payment_failures
active_sessions
queue_processing_time
```

A business application might publish the number of successfully processed orders.

Custom metric design should define:

* Metric type.
* Metric kind.
* Value type.
* Metric labels.
* Monitored resource.
* Unit of measurement.
* Collection frequency.

# 🗁 Monitoring API

The Cloud Monitoring API provides programmatic access to monitoring resources.

Common operations include:

| Operation | Purpose |
|---|---|
| Read time series | Retrieve metric data |
| Create time series | Write custom metric data |
| List dashboards | Retrieve dashboards |
| Create dashboard | Create dashboard configurations |
| List alert policies | Inspect alerting policies |
| Create alert policy | Configure monitoring alerts |
| List notification channels | Inspect notification destinations |

The API is useful for infrastructure automation, custom monitoring tools, and application integrations.

# 🗁 Monitoring IAM Permissions

Cloud Monitoring uses IAM permissions to control access to monitoring data and configuration.

Common roles include:

| Role | Purpose |
|---|---|
| `roles/monitoring.viewer` | View monitoring information |
| `roles/monitoring.editor` | Create and modify supported monitoring resources |
| `roles/monitoring.admin` | Broad monitoring administration |
| `roles/monitoring.metricWriter` | Write supported metric data |

Assign the minimum role needed for each user or workload.

For example, an application that only publishes custom metrics generally needs metric-writing permissions rather than broad monitoring administration.

# 🗁 Monitoring Costs

Cloud Monitoring pricing depends on the monitoring features and usage involved.

Potential cost factors include:

* Billable metric ingestion.
* Custom metrics.
* Metric volume and cardinality.
* Uptime checks.
* Monitoring data retention and related services.
* Other billable integrations or features.

Built-in metrics and custom metrics may have different billing treatment.

Review current Google Cloud pricing before designing a high-volume monitoring architecture.

# 🗁 Troubleshooting Cloud Monitoring

| Problem | Possible Cause | Solution |
|---|---|---|
| Metrics are missing | API disabled or collection issue | Verify API and metric source |
| VM memory metrics unavailable | Ops Agent not installed or running | Inspect agent installation and service status |
| Dashboard is empty | Incorrect metric or resource filter | Review chart configuration |
| Alert does not trigger | Threshold or duration incorrect | Inspect alert condition |
| Notifications are not delivered | Notification channel misconfigured | Verify channel status and destination |
| Custom metrics are missing | Invalid metric descriptor or write request | Inspect API response and metric definition |
| Monitoring access denied | Missing IAM role | Review monitoring permissions |
| Metrics appear delayed | Collection and ingestion latency | Inspect timestamps and collection pipeline |
| Too many alerts | Poor thresholds or duplicate conditions | Tune alerting policies |
| Unexpected metric costs | High-cardinality or excessive ingestion | Review metric design and usage |

# 🗁 Monitoring Best Practices

* Monitor infrastructure and application behavior together.
* Define service-level indicators for important user journeys.
* Establish realistic SLOs.
* Create actionable alerting policies.
* Avoid unnecessary alert noise.
* Use dashboards for critical production services.
* Monitor latency, traffic, errors, and saturation.
* Track database and dependency health.
* Use the Ops Agent when guest OS metrics are required.
* Instrument application-specific business metrics.
* Avoid high-cardinality labels.
* Assign least-privilege monitoring roles.
* Review monitoring costs and ingestion volume.
* Test alert notifications before production incidents.
* Document incident response procedures.
* Review SLO performance and error budgets regularly.

# 🗁 Practical Lab: Monitor a Compute Engine VM

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Monitoring API enabled.
* Permission to create and inspect Compute Engine resources.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Enable required APIs**

```bash
gcloud services enable \
  compute.googleapis.com \
  monitoring.googleapis.com
```

**Step 3: Create a Compute Engine VM**

```bash
gcloud compute instances create monitoring-lab-vm \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

**Step 4: Open Cloud Monitoring**

Navigate to:

<https://console.cloud.google.com/monitoring>

Select the project.

**Step 5: Explore Metrics Explorer**

Select the Compute Engine CPU utilization metric.

Choose the VM as the monitored resource and inspect its time series.

**Step 6: Install the Ops Agent**

Connect to the VM:

```bash
gcloud compute ssh monitoring-lab-vm \
  --zone=asia-south1-a
```

Install the agent using the supported installation instructions.

**Step 7: Inspect the agent**

On a supported Linux VM:

```bash
sudo systemctl status google-cloud-ops-agent
```

**Step 8: Create a dashboard**

Create a dashboard named:

```text
Monitoring Lab Dashboard
```

Add charts for:

* CPU utilization.
* Memory utilization.
* Disk usage.
* Network traffic.

**Step 9: Configure an alert**

Create an alert policy for sustained high CPU utilization.

Configure an appropriate notification channel.

**Step 10: Verify monitoring**

Generate some CPU activity and inspect the metric chart.

Verify that the monitoring data is visible and that the alert condition behaves as expected.

**Step 11: Clean up**

Delete the VM:

```bash
gcloud compute instances delete monitoring-lab-vm \
  --zone=asia-south1-a
```

Delete any lab-specific dashboards, alert policies, and notification channels that are no longer required.

# 🗁 Knowledge Check

1. What is Google Cloud Monitoring?
2. What is a metric?
3. What is a monitored resource?
4. What is a time series?
5. What are metric labels?
6. What is the difference between gauge, delta, and cumulative metrics?
7. What is Metrics Explorer?
8. What is metric aggregation?
9. How do monitoring dashboards help operations teams?
10. What is an alerting policy?
11. What is a notification channel?
12. What is an incident?
13. What is an uptime check?
14. What is the difference between an uptime check and an application health check?
15. What is an SLI?
16. What is an SLO?
17. What is an SLA?
18. How is an error budget calculated?
19. What is Monitoring Query Language?
20. What is PromQL?
21. What is the purpose of the Ops Agent?
22. Which metrics are available for Compute Engine?
23. Why are custom application metrics useful?
24. What is the purpose of the Cloud Monitoring API?
25. Why should high-cardinality metric labels be avoided?
26. How do you troubleshoot missing monitoring data?
27. How can monitoring costs be controlled?
28. Why should alerting policies be tested before production incidents?

# 🗁 Official Documentation

* [Cloud Monitoring Overview](https://cloud.google.com/monitoring/docs)
* [Metrics, Time Series, and Resources](https://cloud.google.com/monitoring/api/v3/metrics)
* [Metric Types](https://cloud.google.com/monitoring/api/v3/kinds-and-types)
* [Metrics Explorer](https://cloud.google.com/monitoring/charts)
* [Dashboards](https://cloud.google.com/monitoring/dashboards)
* [Alerting Overview](https://cloud.google.com/monitoring/alerts)
* [Notification Channels](https://cloud.google.com/monitoring/support/notification-options)
* [Uptime Checks](https://cloud.google.com/monitoring/uptime-checks)
* [Service Monitoring and SLOs](https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring)
* [Monitoring Query Language](https://cloud.google.com/monitoring/mql)
* [PromQL in Cloud Monitoring](https://cloud.google.com/monitoring/promql)
* [Ops Agent](https://cloud.google.com/stackdriver/docs/solutions/agents/ops-agent)
* [Cloud Monitoring API](https://cloud.google.com/monitoring/api)
* [Cloud Monitoring Pricing](https://cloud.google.com/stackdriver/pricing)
