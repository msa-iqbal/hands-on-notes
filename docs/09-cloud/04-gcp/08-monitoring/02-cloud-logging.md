# Google Cloud Logging

Google Cloud Logging is a centralized log management service that collects, stores, searches, analyzes, and routes log data from Google Cloud services, applications, virtual machines, and supported external systems.

It helps developers and infrastructure engineers understand application behavior, investigate errors, troubleshoot production incidents, monitor security events, and maintain operational visibility.

Cloud Logging integrates with Cloud Monitoring, allowing teams to create log-based metrics, configure alerts, and correlate logs with infrastructure metrics.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Logging.
* Explain logs, log entries, and log buckets.
* Understand structured and unstructured logging.
* Explore logs using Logs Explorer.
* Write Logging Query Language queries.
* Understand log severity levels.
* Configure log sinks and routing.
* Create and manage log-based metrics.
* Understand log retention and exclusions.
* Export logs to BigQuery, Cloud Storage, and Pub/Sub.
* Integrate application logging.
* Understand audit logs.
* Troubleshoot logging problems.
* Apply logging security and cost-management best practices.

# 🗁 What Is Google Cloud Logging?

Google Cloud Logging is a managed service for collecting and analyzing log data.

A log records an event that occurred within an application, infrastructure component, or cloud service.

Examples include:

* Application startup events.
* HTTP requests.
* Database connection failures.
* Authentication attempts.
* Permission-denied errors.
* Virtual machine system events.
* API requests.
* Security-related activities.
* Deployment operations.

Cloud Logging provides a centralized location for examining these events.

# 🗁 Cloud Logging Architecture

Cloud Logging receives log entries from different sources and routes them according to configured logging rules.

```mermaid
flowchart TD
    A["Google Cloud Services"] --> D["Cloud Logging"]
    B["Applications and VMs"] --> D
    C["External Systems"] --> D
    D --> E["Log Router"]
    E --> F["Log Buckets"]
    E --> G["BigQuery"]
    E --> H["Cloud Storage"]
    E --> I["Pub/Sub"]
    F --> J["Logs Explorer"]
    F --> K["Log-Based Metrics"]
    K --> L["Cloud Monitoring"]
```

The Log Router processes incoming log entries and determines their destinations.

Log buckets provide storage and querying capabilities within Cloud Logging.

# 🗁 Key Cloud Logging Components

| Component | Purpose |
|---|---|
| Log entry | Individual recorded event |
| Log name | Identifies the log stream |
| Resource | Identifies the source of the event |
| Payload | Contains event information |
| Severity | Indicates event importance |
| Log bucket | Stores log entries |
| Log sink | Routes matching logs to a destination |
| Log exclusion | Prevents selected entries from being stored in a particular destination |
| Logs Explorer | Searches and analyzes logs |
| Log-based metric | Converts log events into measurable metrics |
| Audit log | Records administrative and access-related activities |

# 🗁 Understanding Log Entries

A log entry is an individual record containing information about an event.

A typical log entry contains:

* Timestamp.
* Log name.
* Monitored resource.
* Severity.
* Payload.
* Labels.
* Trace information, when available.

Example structured log:

```json
{
  "timestamp": "2026-11-30T10:30:00Z",
  "severity": "ERROR",
  "resource": {
    "type": "global"
  },
  "jsonPayload": {
    "service": "backend-api",
    "message": "Database connection failed",
    "error_code": "DB_CONNECTION_TIMEOUT"
  }
}
```

Structured logs make it easier to filter, search, and analyze individual fields.

# 🗁 Log Payload Types

Cloud Logging supports different payload representations.

| Payload | Description |
|---|---|
| `textPayload` | Plain text log content |
| `jsonPayload` | Structured JSON data |
| `protoPayload` | Protocol buffer data, commonly used by audit logs |

Example text payload:

```text
Application started successfully
```

Example JSON payload:

```json
{
  "service": "payment-api",
  "status": "success",
  "duration_ms": 125
}
```

Example audit log payload:

```json
{
  "protoPayload": {
    "methodName": "google.cloud.run.v2.Services.UpdateService",
    "resourceName": "projects/PROJECT_ID/locations/REGION/services/backend-api"
  }
}
```

# 🗁 Log Severity Levels

Severity indicates the importance or seriousness of a log entry.

| Severity | Meaning |
|---|---|
| DEFAULT | Default or unspecified severity |
| DEBUG | Detailed diagnostic information |
| INFO | Informational event |
| NOTICE | Normal but significant event |
| WARNING | Potential problem |
| ERROR | Operation failed |
| CRITICAL | Critical failure |
| ALERT | Immediate action required |
| EMERGENCY | System unusable or severe emergency |

Example:

```json
{
  "severity": "ERROR",
  "message": "Payment processing failed"
}
```

Severity levels help engineers prioritize investigation and build effective log queries.

# 🗁 Structured Logging vs Unstructured Logging

**Unstructured logging**

Unstructured logging stores events as plain text.

Example:

```text
2026-11-30 10:30:00 ERROR Payment processing failed for order 1001
```

Advantages:

* Simple to implement.
* Easy for humans to read.
* Suitable for basic diagnostics.

Limitations:

* Difficult to filter reliably.
* Requires text parsing.
* Inconsistent message formats can complicate analysis.

**Structured logging**

Structured logging stores events as fields in JSON or another supported structured representation.

Example:

```json
{
  "severity": "ERROR",
  "service": "payment-api",
  "order_id": "1001",
  "message": "Payment processing failed",
  "error_code": "PAYMENT_DECLINED"
}
```

Advantages:

* Easier filtering.
* Consistent data structure.
* Better aggregation.
* Easier integration with monitoring and analytics.

Structured logging is generally preferable for production applications.

# 🗁 Log Sources

Cloud Logging can receive logs from multiple sources.

| Source | Examples |
|---|---|
| Google Cloud services | Compute Engine, Cloud Run, Cloud SQL |
| Applications | Node.js, Python, Java, Go |
| Virtual machines | Linux and Windows system logs |
| Kubernetes | Container and cluster logs |
| Audit logging | Administrative and access events |
| External systems | Supported agents and logging integrations |

Different sources use different collection mechanisms.

# 🗁 Accessing Cloud Logging

Open Google Cloud Console:

[Google Cloud Logging](https://console.cloud.google.com/logs)

The Logging interface provides access to:

* Logs Explorer.
* Log Analytics.
* Log Router.
* Log buckets.
* Log-based metrics.
* Log-based alerts.
* Audit log configuration.

Available functionality depends on IAM permissions and project configuration.

# 🗁 Enabling Cloud Logging API

Check whether the Logging API is enabled:

```bash
gcloud services list \
  --enabled \
  --filter="name:logging.googleapis.com"
```

Enable it if necessary:

```bash
gcloud services enable logging.googleapis.com
```

The identity performing this operation must have the appropriate service-usage permissions.

# 🗁 Logs Explorer

Logs Explorer is the primary interface for searching and analyzing log entries.

It allows users to:

* Select a time range.
* Filter by resource.
* Filter by severity.
* Search log names.
* Query structured payload fields.
* Inspect individual log entries.
* Correlate logs with trace information.

Example workflow:

1. Open Logs Explorer.
2. Select the project.
3. Choose a time range.
4. Select a resource type.
5. Enter a query.
6. Run the query.
7. Inspect matching entries.

Logs Explorer uses Logging Query Language (LQL).

# 🗁 Logging Query Language

Logging Query Language is used to filter log entries.

A query consists of expressions that identify the log entries to retrieve.

Example: Find error logs.

```text
severity >= ERROR
```

Find Compute Engine logs:

```text
resource.type = "gce_instance"
```

Find Cloud Run logs:

```text
resource.type = "cloud_run_revision"
```

Find entries from a specific log:

```text
logName = "projects/PROJECT_ID/logs/run.googleapis.com%2Fstdout"
```

Find a specific service:

```text
resource.labels.service_name = "backend-api"
```

Find a message containing a keyword:

```text
textPayload:"connection failed"
```

Find a structured JSON field:

```text
jsonPayload.error_code = "DB_CONNECTION_TIMEOUT"
```

# 🗁 Combining Log Filters

LQL supports logical operators.

**AND condition**

```text
severity >= ERROR
resource.type = "cloud_run_revision"
```

**OR condition**

```text
severity = WARNING OR severity = ERROR
```

**NOT condition**

```text
NOT severity = INFO
```

**Combined query**

```text
resource.type = "cloud_run_revision"
resource.labels.service_name = "backend-api"
severity >= ERROR
```

This query selects error-level or more severe entries for the specified Cloud Run service.

# 🗁 Time-Based Log Queries

Logs Explorer supports time-based filtering.

Example:

```text
timestamp >= "2026-11-30T00:00:00Z"
timestamp <= "2026-11-30T23:59:59Z"
```

You can combine timestamp filters with resource and severity filters.

Example:

```text
timestamp >= "2026-11-30T00:00:00Z"
severity >= ERROR
resource.type = "gce_instance"
```

The time range selected in the interface also affects which log entries are returned.

# 🗁 Log Names

A log name identifies a specific log stream within a project.

Typical format:

```text
projects/PROJECT_ID/logs/LOG_ID
```

Example:

```text
projects/my-project/logs/application
```

Some log IDs contain encoded characters.

For example:

```text
run.googleapis.com/stdout
```

The corresponding URL-encoded log ID is:

```text
run.googleapis.com%2Fstdout
```

Log names help identify the source and category of events.

# 🗁 Log Buckets

Log buckets are Cloud Logging storage containers.

They store log entries and provide querying capabilities.

Google Cloud projects have a default `_Default` log bucket and a `_Required` log bucket in supported configurations.

The `_Required` bucket stores logs that must be retained according to Google Cloud's logging requirements.

The `_Default` bucket stores other logs routed to the default destination, subject to the configured routing and exclusions.

Organizations can create additional log buckets to support different retention, access, and operational requirements.

# 🗁 Log Bucket Architecture

```mermaid
flowchart TD
    A["Incoming Log Entries"] --> B["Log Router"]
    B --> C["_Required Bucket"]
    B --> D["_Default Bucket"]
    B --> E["Custom Log Bucket"]
    C --> F["Required Log Storage"]
    D --> G["Default Log Storage"]
    E --> H["Custom Retention and Access"]
```

Log buckets can be regional.

Their location should be selected according to data residency, operational, and compliance requirements.

# 🗁 Creating a Log Bucket

Create a log bucket using the Logging API.

Example:

```bash
ACCESS_TOKEN=$(gcloud auth print-access-token)

curl -X POST \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  "https://logging.googleapis.com/v2/projects/PROJECT_ID/locations/global/buckets?bucketId=application-logs" \
  -d '{
    "retentionDays": 30,
    "description": "Application log storage"
  }'
```

The example uses the global bucket location. Choose an appropriate supported location for the actual environment.

# 🗁 Log Retention

Log retention determines how long log entries remain available in a log bucket.

Retention depends on:

* Bucket configuration.
* Log bucket type.
* Organizational requirements.
* Regulatory obligations.
* Current Cloud Logging service limits.

A 30-day retention period might be appropriate for ordinary application diagnostics, while security or audit records may require longer retention.

Do not assume all logs have identical retention policies.

# 🗁 Log Sinks

A log sink routes selected log entries to a destination.

Common destinations include:

* Cloud Logging log buckets.
* BigQuery datasets.
* Cloud Storage buckets.
* Pub/Sub topics.

A sink contains:

* Destination.
* Inclusion filter.
* Optional exclusions.
* Writer identity.

Log sinks are useful for centralizing logs, building analytics pipelines, and exporting records to external systems.

# 🗁 Log Routing Architecture

```mermaid
flowchart TD
    A["Cloud Logging"] --> B["Log Router"]
    B --> C["Sink: Application Logs"]
    B --> D["Sink: Security Logs"]
    B --> E["Sink: Analytics Logs"]
    C --> F["Cloud Logging Bucket"]
    D --> G["Cloud Storage"]
    E --> H["BigQuery"]
    E --> I["Pub/Sub"]
```

Different sinks can route different categories of logs to different destinations.

# 🗁 Creating a Log Sink

Example: Create a sink that routes selected application error logs to a Cloud Storage bucket.

```bash
gcloud logging sinks create application-errors \
  storage.googleapis.com/BUCKET_NAME \
  --log-filter='severity >= ERROR'
```

Inspect the sink:

```bash
gcloud logging sinks describe application-errors
```

A sink has a writer identity that must have permission to write to its destination.

For Cloud Storage destinations, grant the appropriate storage permission to that writer identity.

Example:

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="serviceAccount:SINK_WRITER_IDENTITY" \
  --role="roles/storage.objectCreator"
```

Replace `SINK_WRITER_IDENTITY` with the actual writer identity returned by the sink description.

# 🗁 Log Exclusions

Log exclusions prevent matching log entries from being stored in a particular logging destination.

Example use cases:

* Excluding noisy health-check requests.
* Excluding repetitive debug events.
* Reducing unnecessary ingestion.
* Filtering low-value operational records.

Example exclusion filter:

```text
resource.type = "cloud_run_revision"
severity = DEBUG
```

Exclusions should be designed carefully.

Do not exclude security, audit, or diagnostic records required for incident investigation and compliance.

An exclusion in a sink affects that sink's routing behavior. It does not automatically remove an entry from every other destination.

# 🗁 Log-Based Metrics

Log-based metrics convert matching log entries into measurable metrics.

They are useful when an application does not already expose a required metric.

Example:

A payment service emits structured error logs:

```json
{
  "severity": "ERROR",
  "jsonPayload": {
    "service": "payment-api",
    "event": "payment_failure"
  }
}
```

A log-based counter metric can count matching payment failures.

That metric can then be visualized and used in Cloud Monitoring alerting policies.

# 🗁 Types of Log-Based Metrics

| Type | Purpose |
|---|---|
| Counter metric | Counts matching log entries |
| Distribution metric | Records numerical values using a distribution |

A counter metric is useful for tracking the number of errors.

A distribution metric can measure values such as request duration or response size when those values are present in structured logs.

# 🗁 Creating a Log-Based Metric

Example: Create a counter metric for payment failures.

```bash
gcloud logging metrics create payment_failures \
  --description="Counts payment processing failures" \
  --log-filter='severity >= ERROR AND jsonPayload.event="payment_failure"'
```

List log-based metrics:

```bash
gcloud logging metrics list
```

Describe a metric:

```bash
gcloud logging metrics describe payment_failures
```

Delete a metric:

```bash
gcloud logging metrics delete payment_failures
```

Log-based metrics can be used in Cloud Monitoring dashboards and alerting policies.

# 🗁 Audit Logs

Cloud Audit Logs record administrative activities and access-related events in Google Cloud.

They help organizations understand who performed an operation, what resource was affected, and when the operation occurred.

Cloud Audit Logs include four major categories.

| Audit Log Type | Purpose |
|---|---|
| Admin Activity | Administrative operations that modify resource configuration or metadata |
| Data Access | Reads and writes of user data or configuration, depending on service audit coverage |
| System Event | Google Cloud system-generated administrative events |
| Policy Denied | Requests denied by security policies |

Admin Activity and System Event audit logs are generally enabled automatically.

Data Access logging often requires explicit configuration, except where a service or operation has different requirements.

Policy Denied logs provide visibility into requests rejected by applicable security policies.

# 🗁 Admin Activity Logs

Admin Activity logs record administrative changes.

Examples:

* Creating a virtual machine.
* Deleting a storage bucket.
* Changing IAM policies.
* Updating a Cloud Run service.
* Modifying network configurations.

These logs are valuable during configuration audits and incident investigations.

# 🗁 Data Access Logs

Data Access logs record supported data-access operations.

Examples:

* Reading a secret.
* Accessing stored objects.
* Reading database data.
* Calling supported data-access APIs.

Data Access logging can generate substantial log volume.

Enable it according to security, audit, and compliance requirements.

# 🗁 Policy Denied Logs

Policy Denied logs record requests denied by applicable security policies.

They can help investigate:

* Missing access permissions.
* Deny policy enforcement.
* Security policy restrictions.
* Authorization failures.

They are useful when determining why a user or workload cannot access a resource.

# 🗁 Viewing Audit Logs

Find Admin Activity logs:

```text
log_id("cloudaudit.googleapis.com/activity")
```

Find Data Access logs:

```text
log_id("cloudaudit.googleapis.com/data_access")
```

Find Policy Denied logs:

```text
log_id("cloudaudit.googleapis.com/policy")
```

Filter by principal:

```text
protoPayload.authenticationInfo.principalEmail = "developer@example.com"
```

Filter by method:

```text
protoPayload.methodName = "google.cloud.run.v2.Services.UpdateService"
```

Combine filters:

```text
log_id("cloudaudit.googleapis.com/activity")
protoPayload.authenticationInfo.principalEmail = "developer@example.com"
```

# 🗁 Exporting Logs to BigQuery

BigQuery is useful for analyzing large volumes of log data.

A logging sink can route matching entries to a BigQuery dataset.

Example:

```bash
gcloud logging sinks create application-analytics \
  bigquery.googleapis.com/projects/PROJECT_ID/datasets/LOG_DATASET \
  --log-filter='resource.type="cloud_run_revision"'
```

BigQuery can support:

* Historical log analysis.
* Reporting.
* Trend analysis.
* Security analytics.
* Custom SQL queries.

The sink writer identity needs the appropriate permissions on the destination dataset.

# 🗁 Exporting Logs to Cloud Storage

Cloud Storage can store exported log data for archival and external processing.

Example:

```bash
gcloud logging sinks create log-archive \
  storage.googleapis.com/LOG_ARCHIVE_BUCKET \
  --log-filter='severity >= WARNING'
```

Cloud Storage is useful for:

* Long-term archives.
* External data processing.
* Retention workflows.
* Offline analysis.

The sink writer identity must have the required destination permissions.

# 🗁 Exporting Logs to Pub/Sub

Pub/Sub can distribute log events to downstream processing systems.

Example:

```bash
gcloud logging sinks create log-stream \
  pubsub.googleapis.com/projects/PROJECT_ID/topics/application-logs \
  --log-filter='resource.type="cloud_run_revision"'
```

A Pub/Sub-based logging pipeline can be used for:

* Event-driven processing.
* Security analytics.
* External SIEM integrations.
* Automated incident processing.
* Streaming data pipelines.

The sink writer identity must be able to publish to the destination topic.

# 🗁 Application Logging

Applications should produce consistent and meaningful logs.

A good application logging strategy includes:

* Structured JSON output.
* Appropriate severity levels.
* Request and trace identifiers.
* Service names.
* Environment labels.
* Error codes.
* Useful contextual information.
* Avoidance of sensitive data.

Example Node.js structured log:

```javascript
const logger = {
  info(message, metadata = {}) {
    console.log(JSON.stringify({
      severity: "INFO",
      message,
      ...metadata,
      timestamp: new Date().toISOString()
    }));
  },

  error(message, metadata = {}) {
    console.error(JSON.stringify({
      severity: "ERROR",
      message,
      ...metadata,
      timestamp: new Date().toISOString()
    }));
  }
};

logger.info("Application started", {
  service: "backend-api",
  environment: "production"
});

logger.error("Database connection failed", {
  service: "backend-api",
  error_code: "DB_CONNECTION_TIMEOUT"
});
```

When running in supported Google Cloud environments, structured logs written to standard output or error can be collected and interpreted by the platform's logging integration.

# 🗁 Logging in Python

Example:

```python
import json
import logging

class JsonFormatter(logging.Formatter):
    def format(self, record):
        entry = {
            "severity": record.levelname,
            "message": record.getMessage(),
            "service": "backend-api"
        }

        if record.exc_info:
            entry["exception"] = self.formatException(record.exc_info)

        return json.dumps(entry)

logger = logging.getLogger("backend-api")
logger.setLevel(logging.INFO)

handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())

logger.addHandler(handler)

logger.info("Application started")
logger.error("Database connection failed")
```

Production applications should also configure exception handling, request correlation, and appropriate log filtering.

# 🗁 Trace Correlation

Trace correlation connects application logs with distributed traces.

A trace identifier helps engineers follow a request across multiple services.

Example structured log fields:

```json
{
  "severity": "ERROR",
  "message": "Payment service failed",
  "logging.googleapis.com/trace": "projects/PROJECT_ID/traces/TRACE_ID",
  "service": "payment-api"
}
```

The trace identifier should refer to a valid trace in the appropriate project.

Correlation allows engineers to move between logs and traces during distributed-system investigations.

# 🗁 Cloud Logging IAM Roles

Cloud Logging uses IAM roles to control log access and administration.

Common roles include:

| Role | Purpose |
|---|---|
| `roles/logging.viewer` | View supported logs |
| `roles/logging.privateLogViewer` | View additional private log entries, including supported Data Access logs |
| `roles/logging.logWriter` | Write log entries |
| `roles/logging.configWriter` | Manage supported logging configuration |
| `roles/logging.admin` | Broad logging administration |

Choose roles according to operational responsibilities.

For example, an application that only needs to write log entries should not receive broad logging administration permissions.

# 🗁 Log Analytics

Log Analytics provides SQL-based analysis for supported log buckets that have been upgraded for analytics.

It allows users to query log data using SQL.

Example conceptual query:

```sql
SELECT
  severity,
  COUNT(*) AS total_entries
FROM
  `PROJECT_ID.LOCATION.BUCKET_ID.LOG_VIEW_ID`
GROUP BY
  severity
ORDER BY
  total_entries DESC;
```

The exact table reference depends on the log bucket and log view configuration.

Log Analytics is useful for complex reporting, aggregation, and operational analysis.

# 🗁 Cloud Logging Costs

Cloud Logging pricing can depend on:

* Billable log ingestion.
* Log storage and retention.
* Log Analytics usage.
* Destination services.
* Additional data processing and integration costs.

Log volume can increase rapidly in high-traffic applications.

Monitor ingestion volume and configure appropriate exclusions without sacrificing important diagnostic or audit records.

Review the current pricing documentation before designing large-scale logging pipelines.

# 🗁 Troubleshooting Cloud Logging

| Problem | Possible Cause | Solution |
|---|---|---|
| Logs are missing | Incorrect collection configuration | Verify the source and logging integration |
| VM system logs unavailable | Logging agent missing or inactive | Inspect the Ops Agent |
| Application logs are malformed | Incorrect structured logging format | Validate JSON output |
| Logs Explorer returns no results | Incorrect filter or time range | Review LQL and selected time range |
| Sink does not export logs | Incorrect filter or destination | Inspect sink configuration |
| Export destination receives no data | Writer identity lacks permission | Grant destination permissions |
| Audit logs are missing | Data Access logging not enabled | Review audit configuration |
| Log metric is not updating | Filter does not match incoming entries | Test the metric filter |
| Access denied | Missing logging IAM role | Review principal permissions |
| Unexpected logging costs | Excessive log volume | Review exclusions and application verbosity |
| Logs are difficult to correlate | Missing trace context | Add trace identifiers |

# 🗁 Logging Best Practices

* Prefer structured JSON logging.
* Use meaningful severity levels.
* Include service and environment identifiers.
* Add request and trace correlation identifiers.
* Avoid logging passwords, access tokens, private keys, and sensitive personal data.
* Use consistent field names.
* Centralize application and infrastructure logs.
* Configure retention according to operational requirements.
* Use log sinks for appropriate archival and analytics workflows.
* Enable required Data Access audit logs.
* Monitor log ingestion volume.
* Avoid excessively verbose production logging.
* Use log-based metrics for important operational events.
* Configure alerts for actionable error patterns.
* Restrict access to sensitive log data.
* Review exclusions carefully.
* Test logging pipelines before production deployment.

# 🗁 Practical Lab: Configure Application Logging

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Cloud Logging API enabled.
* A Cloud Run service or Compute Engine VM.
* Appropriate IAM permissions.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Enable the Logging API**

```bash
gcloud services enable logging.googleapis.com
```

**Step 3: Generate a structured log entry**

For a Cloud Run application, write JSON to standard output:

```javascript
console.log(JSON.stringify({
  severity: "INFO",
  message: "Application started",
  service: "backend-api",
  environment: "production"
}));
```

**Step 4: Deploy or update the application**

Deploy the application using the appropriate Cloud Run deployment workflow.

**Step 5: Open Logs Explorer**

Navigate to:

<https://console.cloud.google.com/logs>

**Step 6: Search application logs**

Use:

```text
resource.type = "cloud_run_revision"
resource.labels.service_name = "backend-api"
```

**Step 7: Filter error logs**

```text
resource.type = "cloud_run_revision"
resource.labels.service_name = "backend-api"
severity >= ERROR
```

**Step 8: Create a log-based metric**

```bash
gcloud logging metrics create backend_errors \
  --description="Counts backend application errors" \
  --log-filter='resource.type="cloud_run_revision" AND resource.labels.service_name="backend-api" AND severity >= ERROR'
```

**Step 9: Inspect the metric**

```bash
gcloud logging metrics describe backend_errors
```

**Step 10: Create an alerting policy**

Use Cloud Monitoring to create an alert based on the log-based metric.

Configure an appropriate notification channel.

**Step 11: Generate a test error**

Generate an application error and verify that it appears in Logs Explorer.

**Step 12: Clean up**

Delete the test metric if it is no longer needed:

```bash
gcloud logging metrics delete backend_errors
```

Remove any lab-specific alert policies and test resources that are no longer required.

# 🗁 Knowledge Check

1. What is Google Cloud Logging?
2. What is a log entry?
3. What information does a log entry contain?
4. What is the difference between `textPayload`, `jsonPayload`, and `protoPayload`?
5. What are the Cloud Logging severity levels?
6. Why is structured logging useful?
7. What is Logs Explorer?
8. What is Logging Query Language?
9. How do you filter error-level logs?
10. What is a log name?
11. What is a log bucket?
12. What is the difference between `_Default` and `_Required` buckets?
13. What is log retention?
14. What is a log sink?
15. What destinations can receive routed logs?
16. What is a log exclusion?
17. What is a log-based metric?
18. What is the difference between counter and distribution metrics?
19. What are Cloud Audit Logs?
20. What are the four major audit log categories?
21. Why might Data Access audit logs require explicit configuration?
22. What is the purpose of trace correlation?
23. How can Cloud Logging export logs to BigQuery?
24. How does Pub/Sub support log processing?
25. What is Log Analytics?
26. How do you troubleshoot missing application logs?
27. Why should sensitive information not be written to logs?
28. How can logging costs be controlled?

# 🗁 Official Documentation

* [Cloud Logging Overview](https://cloud.google.com/logging/docs)
* [Log Entries](https://cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry)
* [Logging Query Language](https://cloud.google.com/logging/docs/view/logging-query-language)
* [Logs Explorer](https://cloud.google.com/logging/docs/view/logs-explorer-interface)
* [Log Buckets](https://cloud.google.com/logging/docs/buckets)
* [Log Routing](https://cloud.google.com/logging/docs/routing/overview)
* [Log Sinks](https://cloud.google.com/logging/docs/export/configure_export_v2)
* [Log Exclusions](https://cloud.google.com/logging/docs/routing/overview#exclusions)
* [Log-Based Metrics](https://cloud.google.com/logging/docs/logs-based-metrics)
* [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit)
* [Structured Logging](https://cloud.google.com/logging/docs/structured-logging)
* [Log Analytics](https://cloud.google.com/logging/docs/log-analytics)
* [Cloud Logging IAM](https://cloud.google.com/logging/docs/access-control)
* [Cloud Logging Pricing](https://cloud.google.com/stackdriver/pricing)
