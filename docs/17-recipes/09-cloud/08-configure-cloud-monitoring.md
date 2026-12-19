# Configure Cloud Monitoring

Cloud monitoring provides visibility into the availability, performance, health, and resource utilization of cloud infrastructure and applications.

Google Cloud Observability provides monitoring, logging, alerting, tracing, and diagnostic capabilities for cloud workloads.

A monitoring system helps engineering and operations teams:

* Detect infrastructure and application failures.
* Monitor CPU, memory, disk, and network utilization.
* Track application latency and error rates.
* Define service-level objectives (SLOs).
* Receive alerts when operational conditions deteriorate.
* Investigate incidents using metrics, logs, and traces.
* Build dashboards for operational visibility.
* Identify capacity and performance trends.

This guide uses **Google Cloud Monitoring** and **Cloud Logging** to configure monitoring for a Google Cloud environment.

### 🖆 Monitoring Architecture

```mermaid
flowchart TB
    subgraph Workloads["Cloud Workloads"]
        VM["Compute Engine VM"]
        APP["Application Service"]
        DB["Cloud Database"]
        CONTAINER["Container Workloads"]
    end

    subgraph Observability["Google Cloud Observability"]
        AGENT["Ops Agent"]
        METRICS["Cloud Monitoring"]
        LOGGING["Cloud Logging"]
        ALERTS["Alerting"]
        DASHBOARD["Dashboards"]
    end

    subgraph Operations["Operations"]
        TEAM["Operations Team"]
        INCIDENT["Incident Response"]
    end

    VM --> AGENT
    APP --> METRICS
    APP --> LOGGING
    DB --> METRICS
    CONTAINER --> METRICS
    AGENT --> METRICS
    AGENT --> LOGGING
    METRICS --> ALERTS
    METRICS --> DASHBOARD
    LOGGING --> DASHBOARD
    ALERTS --> TEAM
    TEAM --> INCIDENT
```

The exact telemetry collection method depends on the workload. Google Cloud services often publish metrics automatically, while VM operating-system metrics and application-specific telemetry may require additional instrumentation.

# 🗁 Prerequisites

Prepare the following:

* An active Google Cloud project.
* Billing enabled.
* Google Cloud CLI installed.
* An authenticated Google Cloud account.
* Permission to configure monitoring and logging.
* At least one cloud resource to monitor.

Authenticate:

```bash
gcloud auth login
```

Set the active project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Define the project variable:

```bash
export PROJECT_ID="YOUR_PROJECT_ID"
```

Verify the active project:

```bash
gcloud config get-value project
```

Enable the required APIs:

```bash
gcloud services enable \
  monitoring.googleapis.com \
  logging.googleapis.com \
  cloudtrace.googleapis.com
```

The Trace API is included for distributed tracing scenarios. Enable additional APIs when required by the services being monitored.

# 🗁 Understand Cloud Monitoring Fundamentals

### 🖆 Metrics

A metric is a numerical measurement collected over time.

Examples include:

* CPU utilization.
* Memory utilization.
* Disk read and write operations.
* Network traffic.
* Request count.
* HTTP error rate.
* Application response latency.
* Database connection count.

Metrics are generally associated with a resource, metric type, labels, and timestamps.

A time series represents measurements for a particular metric and monitored resource over time.

### 🖆 Monitored Resources

A monitored resource identifies the entity associated with a metric or log entry.

Examples include:

| Resource | Description |
|---|---|
| `gce_instance` | Compute Engine VM |
| `k8s_container` | Kubernetes container |
| `k8s_pod` | Kubernetes pod |
| `cloud_run_revision` | Cloud Run revision |
| `gce_instance` with agent metrics | VM operating-system telemetry |

Resource types determine which labels and metric dimensions are available for filtering and aggregation.

### 🖆 Logs

Logs are timestamped records describing events or application behavior.

Examples include:

* Application errors.
* Authentication failures.
* HTTP requests.
* System startup messages.
* Database connection failures.
* Deployment events.
* Administrative operations.

Cloud Logging stores, searches, routes, and analyzes log entries.

### 🖆 Traces

Distributed traces show how a request travels through multiple services.

A trace can help identify:

* Slow application components.
* Database query delays.
* External API latency.
* Service-to-service communication problems.
* Bottlenecks across distributed systems.

### 🖆 Alerts

An alerting policy evaluates metrics or other supported conditions and creates incidents when defined criteria are met.

For example:

```text
Condition:
VM CPU utilization > 80%

Duration:
5 minutes

Notification:
Operations email
```

Alerting helps teams detect operational problems without continuously watching dashboards.

# 🗁 Understand the Monitoring Workflow

```mermaid
flowchart TD
    A["Cloud Resource"] --> B["Collect Telemetry"]
    B --> C["Store Metrics and Logs"]
    C --> D["Analyze Measurements"]
    D --> E{"Alert Condition Met?"}
    E -->|No| F["Continue Monitoring"]
    F --> B
    E -->|Yes| G["Create Incident"]
    G --> H["Notify Operations Team"]
    H --> I["Investigate and Resolve"]
    I --> B
```

A monitoring workflow should cover collection, storage, analysis, alerting, investigation, and operational improvement.

# 🗁 Configure Monitoring Access

IAM controls who can view monitoring data, configure dashboards, create alerting policies, and manage notification channels.

Common monitoring roles include:

| Role | Purpose |
|---|---|
| `roles/monitoring.viewer` | View monitoring data and dashboards |
| `roles/monitoring.editor` | Create and modify monitoring resources |
| `roles/monitoring.admin` | Full monitoring administration |
| `roles/logging.viewer` | Read logs |
| `roles/logging.admin` | Manage logging resources |
| `roles/logging.configWriter` | Configure log sinks and related settings |

Grant monitoring viewer access:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="roles/monitoring.viewer"
```

Grant logging viewer access:

```bash
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="user:developer@example.com" \
  --role="roles/logging.viewer"
```

Use the narrowest roles that satisfy the operational requirements.

# 🗁 Monitor Compute Engine Instances

Google Cloud automatically collects many infrastructure metrics for Compute Engine resources.

Examples include:

* CPU utilization.
* Network traffic.
* Disk throughput.
* Instance state.
* Resource-level performance measurements.

List Compute Engine instances:

```bash
gcloud compute instances list
```

Inspect a specific instance:

```bash
gcloud compute instances describe app-server \
  --zone=asia-south1-a
```

Open the Google Cloud Console:

1. Navigate to Monitoring.
2. Open Metrics Explorer.
3. Select the Compute Engine VM resource type.
4. Select the metric to inspect.
5. Configure the time range and aggregation.
6. Review the resulting time series.

Console URL:

<https://console.cloud.google.com/monitoring>

### 🖆 Install the Ops Agent

The Ops Agent collects operating-system metrics and logs from supported Compute Engine VM environments.

It can collect:

* CPU metrics.
* Memory metrics.
* Disk metrics.
* Network metrics.
* Operating-system logs.
* Application logs when configured.

Connect to the VM through an approved administrative method.

For supported Debian or Ubuntu environments, install the agent using Google's installation script:

```bash
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh

sudo bash add-google-cloud-ops-agent-repo.sh --also-install
```

The script configures the repository and installs the agent for supported environments.

Review the official installation instructions for the operating system and architecture before deploying it broadly:

<https://cloud.google.com/stackdriver/docs/solutions/agents/ops-agent/installation>

### 🖆 Check the Agent Service

Check the service status:

```bash
sudo systemctl status google-cloud-ops-agent
```

Restart the agent:

```bash
sudo systemctl restart google-cloud-ops-agent
```

Enable it at boot:

```bash
sudo systemctl enable google-cloud-ops-agent
```

Inspect agent logs:

```bash
sudo journalctl -u google-cloud-ops-agent -f
```

Verify that the VM's attached service account has the required permissions to write monitoring and logging data.

The installation alone does not guarantee successful telemetry delivery.

# 🗁 Configure Application Monitoring

Infrastructure metrics cannot fully describe application health.

Applications should expose or export meaningful telemetry, such as:

* Request count.
* Request duration.
* HTTP status codes.
* Failed request count.
* Active connections.
* Queue depth.
* Background job failures.
* Dependency response times.

### 🖆 Define Application Health Metrics

Consider a backend API with the following metrics:

| Metric | Purpose |
|---|---|
| `http_requests_total` | Total HTTP requests |
| `http_request_duration_seconds` | Request duration |
| `http_errors_total` | Failed HTTP requests |
| `active_connections` | Current active connections |
| `job_failures_total` | Failed background jobs |

Metric names and formats depend on the instrumentation library and monitoring backend.

### 🖆 Instrument a Node.js Application

Install OpenTelemetry packages:

```bash
npm install \
  @opentelemetry/api \
  @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-http
```

Create a file named `instrumentation.js`:

```javascript
const { NodeSDK } = require("@opentelemetry/sdk-node");

const {
  getNodeAutoInstrumentations,
} = require("@opentelemetry/auto-instrumentations-node");

const {
  OTLPTraceExporter,
} = require("@opentelemetry/exporter-trace-otlp-http");

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT,
  }),

  instrumentations: [
    getNodeAutoInstrumentations(),
  ],
});

sdk.start();

process.on("SIGTERM", async () => {
  await sdk.shutdown();
  process.exit(0);
});
```

Load the instrumentation before application modules:

```bash
node --require ./instrumentation.js server.js
```

Configure the OpenTelemetry exporter endpoint for the selected telemetry collector or backend.

This example demonstrates trace instrumentation. Metrics and logs require their corresponding instrumentation and export configuration.

For production systems, configure resource attributes such as service name, deployment environment, and service version.

### 🖆 Use Structured Application Logs

Prefer structured JSON logs over unstructured text.

Example:

```javascript
function logError(error, requestId) {
  console.error(
    JSON.stringify({
      severity: "ERROR",
      message: error.message,
      requestId,
      timestamp: new Date().toISOString(),
    })
  );
}
```

Structured logs make it easier to filter and analyze application events.

Do not log passwords, access tokens, private keys, or unnecessary personal information.

# 🗁 Explore Metrics with Metrics Explorer

Metrics Explorer provides a graphical interface for selecting metrics, applying filters, grouping time series, and configuring aggregations.

### 🖆 Open Metrics Explorer

Navigate to:

<https://console.cloud.google.com/monitoring/metrics-explorer>

Select:

* Resource type.
* Metric.
* Time interval.
* Aggregation.
* Filters.
* Grouping labels.

### 🖆 Example: CPU Utilization

For a Compute Engine VM:

1. Select the `gce_instance` resource.
2. Select a CPU utilization metric.
3. Filter by instance name or zone.
4. Choose an appropriate alignment period.
5. Review the utilization trend.

Metric availability and naming can vary by resource and metric source.

### 🖆 Example: Application Error Rate

For an application exporting request metrics, calculate:

$$
\text{Error Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
$$

For example:

```text
Total requests: 10,000
Failed requests: 250

Error rate:
(250 / 10,000) × 100 = 2.5%
```

Use a consistent measurement window and define which response codes or failures count as errors.

# 🗁 Create a Monitoring Dashboard

Dashboards provide a centralized view of important system metrics.

A production dashboard should answer questions such as:

* Is the application available?
* Is request latency increasing?
* Are error rates rising?
* Are servers approaching capacity?
* Are database connections saturated?
* Are background jobs falling behind?

### 🖆 Create a Dashboard in the Console

1. Open Cloud Monitoring.
2. Navigate to Dashboards.
3. Create a new dashboard.
4. Add charts.
5. Select the required metrics.
6. Configure filters and aggregation.
7. Save the dashboard.

### 🖆 Example Dashboard Layout

```mermaid
flowchart TB
    Dashboard["Production Dashboard"]

    Dashboard --> Availability["Service Availability"]
    Dashboard --> Performance["Application Performance"]
    Dashboard --> Infrastructure["Infrastructure Health"]
    Dashboard --> Database["Database Health"]

    Availability --> Uptime["Uptime / Success Rate"]
    Performance --> Latency["Request Latency"]
    Performance --> Errors["HTTP Error Rate"]

    Infrastructure --> CPU["CPU Utilization"]
    Infrastructure --> Memory["Memory Usage"]
    Infrastructure --> Disk["Disk Utilization"]

    Database --> Connections["Connection Count"]
    Database --> Query["Query Latency"]
    Database --> Storage["Storage Utilization"]
```

### 🖆 Recommended Dashboard Panels

| Panel | Metric |
|---|---|
| Application availability | Successful request ratio |
| Request volume | Requests per second |
| Request latency | p50, p95, and p99 latency |
| Application errors | Error count and error ratio |
| CPU | VM CPU utilization |
| Memory | Memory usage |
| Disk | Disk utilization and I/O |
| Network | Ingress and egress traffic |
| Database | Connections and query performance |
| Background jobs | Queue depth and failed jobs |

### 🖆 Create a Dashboard with JSON

Dashboards can also be managed through the Monitoring API.

A simplified dashboard configuration:

```json
{
  "displayName": "Production Infrastructure",
  "gridLayout": {
    "columns": "2",
    "widgets": [
      {
        "title": "CPU Utilization",
        "scorecard": {
          "timeSeriesQuery": {
            "timeSeriesFilter": {
              "filter": "metric.type=\"compute.googleapis.com/instance/cpu/utilization\""
            }
          }
        }
      }
    ]
  }
}
```

This illustrates the dashboard resource structure. Validate the complete dashboard schema and metric filter against the current Monitoring API before deploying it.

# 🗁 Configure Alerting Policies

Alerting policies notify operators when monitored conditions indicate a potential problem.

Useful alert conditions include:

* CPU utilization exceeds a threshold.
* Memory usage becomes critically high.
* Disk space approaches capacity.
* Application error rate increases.
* Request latency exceeds the service objective.
* A service stops responding.
* Database connections approach the configured limit.

### 🖆 Understand Alerting Components

| Component | Purpose |
|---|---|
| Condition | Defines what is being monitored |
| Threshold | Defines the trigger value |
| Duration | Defines how long the condition must remain true |
| Notification channel | Defines where alerts are sent |
| Incident | Represents an active alert event |

### 🖆 Create a Notification Channel

Open:

<https://console.cloud.google.com/monitoring/alerting/notifications>

Create an email notification channel.

Provide an appropriate operations email address and complete the verification process.

Other supported notification methods may include mobile notifications, SMS, webhooks, and third-party integrations depending on the configuration and availability.

### 🖆 Create a CPU Alert Policy

Open Cloud Monitoring:

<https://console.cloud.google.com/monitoring/alerting>

Create a new alerting policy.

Example configuration:

```text
Policy name:
High VM CPU Utilization

Metric:
Compute Engine CPU utilization

Condition:
CPU utilization > 80%

Duration:
5 minutes

Notification:
Operations email

Severity:
Warning
```

Select the appropriate VM resource and configure the alignment and aggregation settings.

Thresholds should reflect actual workload characteristics rather than arbitrary values.

### 🖆 Create an Alerting Policy with YAML

Google Cloud alerting policies can be managed through the Monitoring API.

Example policy definition:

```yaml
displayName: "High VM CPU Utilization"

conditions:
  - displayName: "CPU above 80 percent"
    conditionThreshold:
      filter: >
        metric.type="compute.googleapis.com/instance/cpu/utilization"
        AND resource.type="gce_instance"

      comparison: COMPARISON_GT
      thresholdValue: 0.8
      duration: 300s

      aggregations:
        - alignmentPeriod: 60s
          perSeriesAligner: ALIGN_MEAN

combiner: OR

enabled: true

notificationChannels:
  - "projects/PROJECT_ID/notificationChannels/CHANNEL_ID"
```

Save the file as `cpu-alert.yaml`.

Create the policy using the Cloud Monitoring API:

```bash
gcloud monitoring policies create \
  --policy-from-file=cpu-alert.yaml
```

Replace the project and notification channel identifiers with actual values.

Validate the metric filter, aggregation, and notification channel configuration before deployment.

### 🖆 List Alerting Policies

```bash
gcloud monitoring policies list
```

Describe a policy:

```bash
gcloud monitoring policies describe POLICY_ID
```

Delete a policy:

```bash
gcloud monitoring policies delete POLICY_ID
```

# 🗁 Configure Cloud Logging

Cloud Logging collects and stores log entries from Google Cloud services, applications, and supported logging agents.

### 🖆 View Logs in the Console

Open:

<https://console.cloud.google.com/logs>

Use Logs Explorer to filter log entries by:

* Resource type.
* Project.
* Severity.
* Service name.
* Timestamp.
* Request identifier.
* Log name.

### 🖆 Query Logs with the CLI

Retrieve recent error-level logs:

```bash
gcloud logging read \
  'severity>=ERROR' \
  --project="$PROJECT_ID" \
  --limit=50 \
  --format=json
```

Filter logs by resource:

```bash
gcloud logging read \
  'resource.type="gce_instance" AND severity>=WARNING' \
  --project="$PROJECT_ID" \
  --limit=50
```

Filter application logs using a known log identifier:

```bash
gcloud logging read \
  'logName:"YOUR_LOG_ID" AND severity>=ERROR' \
  --project="$PROJECT_ID" \
  --limit=50
```

### 🖆 Understand Log Severity

Common severity levels include:

| Severity | Meaning |
|---|---|
| `DEFAULT` | Default or unspecified severity |
| `DEBUG` | Diagnostic details |
| `INFO` | Normal operational information |
| `NOTICE` | Significant normal event |
| `WARNING` | Potential problem |
| `ERROR` | Operation failed |
| `CRITICAL` | Critical failure |
| `ALERT` | Immediate action required |
| `EMERGENCY` | System unusable or emergency condition |

Consistent severity levels improve filtering, alerting, and incident investigation.

### 🖆 Create a Log-Based Metric

Log-based metrics convert matching log entries into measurable time series.

They are useful for monitoring application events that are not available as built-in metrics.

For example, create a counter metric for application errors:

```bash
gcloud logging metrics create application_errors \
  --description="Counts application error log entries" \
  --log-filter='resource.type="cloud_run_revision" AND severity>=ERROR'
```

List log-based metrics:

```bash
gcloud logging metrics list
```

Describe a metric:

```bash
gcloud logging metrics describe application_errors
```

A counter metric can help track error volume over time. For error ratios, compare the error metric with a suitable total-request metric using consistent filters and time windows.

# 🗁 Configure Log Retention and Export

Cloud Logging provides log buckets and sinks for storing or routing log entries.

### 🖆 Understand Log Buckets

Log buckets store log entries for a defined retention period.

Consider:

* Retention requirements.
* Security and compliance requirements.
* Operational investigation needs.
* Storage costs.
* Access permissions.

### 🖆 Create a Log Sink

A log sink routes matching log entries to a supported destination, such as Cloud Storage, BigQuery, or Pub/Sub.

Example:

```bash
gcloud logging sinks create application-log-sink \
  storage.googleapis.com/YOUR_LOG_ARCHIVE_BUCKET \
  --log-filter='severity>=ERROR'
```

Inspect the sink:

```bash
gcloud logging sinks describe application-log-sink
```

A sink has a writer identity that must be granted the appropriate permissions on the destination.

For a Cloud Storage destination, grant that writer identity the necessary bucket-level permission.

Log routing is not automatically equivalent to granting the sink destination access. Verify the writer identity and destination permissions.

Documentation:

<https://cloud.google.com/logging/docs/routing/overview>

# 🗁 Define Service-Level Indicators and Objectives

Monitoring becomes more useful when metrics are connected to measurable service reliability goals.

### 🖆 Service-Level Indicator

A Service-Level Indicator (SLI) is a quantitative measurement of service performance.

Examples:

* Availability.
* Request latency.
* Successful request ratio.
* Data processing delay.
* Queue processing time.

### 🖆 Service-Level Objective

A Service-Level Objective (SLO) defines a target for an SLI over a measurement window.

For example:

```text
Service:
Backend API

SLI:
Successful HTTP requests

SLO:
99.9% successful requests over 30 days
```

### 🖆 Calculate Availability

$$
\text{Availability} =
\frac{\text{Successful Requests}}{\text{Total Valid Requests}}
\times 100
$$

Example:

```text
Successful requests: 999,000
Total valid requests: 1,000,000

Availability = 99.9%
```

### 🖆 Understand Error Budgets

An error budget represents the amount of unreliability permitted by an SLO.

For a 99.9% availability target:

$$
\text{Error Budget} = 1 - 0.999 = 0.001
$$

For a 30-day period:

$$
30 \times 24 \times 60 \times 0.001 = 43.2
$$

The service has an approximate error budget of 43.2 minutes over a 30-day period when measured using time-based availability.

Request-based SLOs use failed-request ratios instead of downtime minutes.

### 🖆 Monitor Latency Percentiles

Average latency can hide slow requests.

Monitor:

* p50: median latency.
* p90: latency below which 90% of requests complete.
* p95: latency below which 95% of requests complete.
* p99: latency below which 99% of requests complete.

For example:

| Percentile | Latency |
|---|---:|
| p50 | 80 ms |
| p90 | 180 ms |
| p95 | 250 ms |
| p99 | 900 ms |

A high p99 latency may indicate a problem affecting a small but important portion of requests.

# 🗁 Configure Monitoring for Cloud Run

Cloud Run provides service metrics that can be used to monitor serverless application workloads.

Common metrics include:

* Request count.
* Request latency.
* Container instance count.
* Container CPU utilization.
* Container memory utilization.
* Container startup latency.

Inspect Cloud Run services:

```bash
gcloud run services list \
  --region=asia-south1
```

Describe a service:

```bash
gcloud run services describe backend-api \
  --region=asia-south1
```

Use Metrics Explorer to select the Cloud Run resource and inspect relevant service metrics.

### 🖆 Monitor Request Errors

Define alert conditions for:

* Increasing HTTP 5xx responses.
* Elevated request latency.
* Repeated container startup failures.
* Unusual instance scaling.
* High memory utilization.

Correlate Cloud Run metrics with application logs to identify the underlying cause.

Documentation:

<https://cloud.google.com/run/docs/monitoring>

# 🗁 Configure Monitoring for Cloud SQL

Cloud SQL provides database metrics that help monitor database availability and performance.

Important metrics include:

* CPU utilization.
* Memory utilization.
* Storage utilization.
* Database connections.
* Network traffic.
* Transaction and query performance where supported.

List Cloud SQL instances:

```bash
gcloud sql instances list
```

Describe an instance:

```bash
gcloud sql instances describe DATABASE_INSTANCE
```

### 🖆 Recommended Database Alerts

| Alert | Example condition |
|---|---|
| High CPU | CPU utilization exceeds the operational threshold |
| High memory | Memory usage remains elevated |
| Storage pressure | Available storage approaches the configured limit |
| Connection saturation | Connections approach the configured maximum |
| Replication lag | Replication delay exceeds the service objective |
| Database availability | Database health or connectivity check fails |

Use thresholds based on the database edition, instance size, workload, and actual operational behavior.

Documentation:

<https://cloud.google.com/sql/docs/monitoring>

# 🗁 Incident Investigation Workflow

When an alert is triggered, follow a repeatable investigation process.

```mermaid
flowchart TD
    A["Alert Triggered"] --> B["Open Incident"]
    B --> C["Identify Affected Service"]
    C --> D["Review Metrics"]
    D --> E["Inspect Logs"]
    E --> F["Check Recent Deployments"]
    F --> G["Identify Root Cause"]
    G --> H["Apply Corrective Action"]
    H --> I["Verify Service Recovery"]
    I --> J["Document Incident"]
    J --> K["Improve Monitoring"]
```

### 🖆 Initial Investigation

Check:

* Whether the issue affects one instance or the entire service.
* Whether error rates increased.
* Whether latency increased.
* Whether infrastructure utilization changed.
* Whether a recent deployment introduced a regression.
* Whether an external dependency is unavailable.

### 🖆 Validate Recovery

After applying a fix:

* Confirm the relevant metrics have returned to normal.
* Verify application health endpoints.
* Check for new error logs.
* Confirm that the alert condition has cleared.
* Record the resolution and root cause.

Do not close an incident solely because a deployment or restart completed successfully.

# 🗁 Monitoring Best Practices

### 🖆 Monitor the Four Golden Signals

For service-oriented applications, monitor:

| Signal | Description |
|---|---|
| Latency | Time required to serve requests |
| Traffic | Number of requests or workload volume |
| Errors | Failed requests or operations |
| Saturation | How close resources are to capacity |

These signals provide a practical starting point for application observability.

### 🖆 Use Actionable Alerts

An alert should indicate:

* What failed.
* Which service is affected.
* How severe the problem is.
* Which team should respond.
* Where to investigate.
* What operational objective is at risk.

Avoid alerting on every minor metric fluctuation.

### 🖆 Reduce Alert Fatigue

* Use meaningful thresholds.
* Configure appropriate evaluation durations.
* Avoid duplicate alerts.
* Group related incidents.
* Separate warning and critical conditions.
* Review frequently triggered alerts.

### 🖆 Monitor Capacity Trends

Track resource utilization over time.

Use historical metrics to plan:

* VM resizing.
* Database scaling.
* Storage expansion.
* Autoscaling policies.
* Network capacity.
* Application architecture improvements.

### 🖆 Use Consistent Labels

Use consistent resource attributes and labels, such as:

```text
environment=production
service=backend-api
team=platform
region=asia-south1
version=1.2.0
```

Consistent labels make filtering, grouping, and dashboard management easier.

Avoid high-cardinality metric labels such as unique request IDs or user IDs unless there is a carefully justified design.

### 🖆 Control Monitoring Costs

Monitoring and logging can generate significant data volume.

Manage costs by:

* Selecting useful metrics.
* Avoiding unnecessary high-frequency collection.
* Reviewing log volume.
* Configuring appropriate retention.
* Filtering noisy logs.
* Reviewing log-based metric usage.
* Monitoring telemetry ingestion.

# 🗁 Common Monitoring Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| VM metrics missing | Ops Agent not installed or not running | Check agent service and logs |
| Metrics not appearing | Missing permissions or wrong project | Verify service account and project configuration |
| Alert does not trigger | Incorrect filter or threshold | Inspect alert policy and metric time series |
| Too many alerts | Threshold too sensitive | Review evaluation duration and workload behavior |
| Application traces missing | Exporter or instrumentation configuration issue | Inspect OpenTelemetry configuration |
| Logs missing | Logging agent or application output issue | Check agent status and log routing |
| Dashboard empty | Wrong resource type or metric filter | Validate selected resource and metric |
| Log sink not exporting | Destination permissions missing | Inspect sink writer identity and destination IAM |
| Monitoring costs increasing | Excessive metric or log ingestion | Review collection frequency and retention |

# 🗁 Clean Up Example Resources

Remove the example log-based metric:

```bash
gcloud logging metrics delete application_errors
```

Delete the example log sink:

```bash
gcloud logging sinks delete application-log-sink
```

Delete the example alerting policy:

```bash
gcloud monitoring policies delete POLICY_ID
```

Remove the Ops Agent from a Debian or Ubuntu VM if it was installed only for testing:

```bash
sudo apt-get remove google-cloud-ops-agent
```

Do not remove production monitoring resources without checking whether other services, teams, or incident-response processes depend on them.

# 🗁 Production Readiness Checklist

* [ ] Monitoring API enabled.
* [ ] Logging API enabled.
* [ ] Appropriate IAM roles assigned.
* [ ] Compute Engine infrastructure metrics verified.
* [ ] Ops Agent installed on supported VMs where required.
* [ ] Application metrics and telemetry configured.
* [ ] Structured application logging implemented.
* [ ] Distributed tracing configured where appropriate.
* [ ] Metrics Explorer validated.
* [ ] Production dashboard created.
* [ ] Alert notification channels verified.
* [ ] Critical alerting policies configured.
* [ ] Cloud Logging queries tested.
* [ ] Log retention and export requirements reviewed.
* [ ] SLI and SLO definitions documented.
* [ ] Cloud Run monitoring configured where applicable.
* [ ] Cloud SQL monitoring configured where applicable.
* [ ] Incident investigation workflow documented.
* [ ] Monitoring costs and telemetry volume reviewed.
* [ ] Alert ownership and escalation procedures defined.

# 🗁 Official Documentation

* Google Cloud Observability: <https://cloud.google.com/products/observability>
* Cloud Monitoring overview: <https://cloud.google.com/monitoring/docs>
* Metrics Explorer: <https://cloud.google.com/monitoring/charts>
* Dashboards: <https://cloud.google.com/monitoring/dashboards>
* Alerting policies: <https://cloud.google.com/monitoring/alerts>
* Notification channels: <https://cloud.google.com/monitoring/support/notification-options>
* Ops Agent: <https://cloud.google.com/stackdriver/docs/solutions/agents/ops-agent>
* Cloud Logging: <https://cloud.google.com/logging/docs>
* Log-based metrics: <https://cloud.google.com/logging/docs/logs-based-metrics>
* Log routing: <https://cloud.google.com/logging/docs/routing/overview>
* Cloud Trace: <https://cloud.google.com/trace/docs>
* OpenTelemetry: <https://opentelemetry.io/docs/>
* Cloud Run monitoring: <https://cloud.google.com/run/docs/monitoring>
* Cloud SQL monitoring: <https://cloud.google.com/sql/docs/monitoring>
* Service monitoring and SLOs: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
