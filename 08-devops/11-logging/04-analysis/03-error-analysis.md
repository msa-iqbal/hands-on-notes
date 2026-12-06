# Error Analysis

Error analysis is the systematic process of examining application logs, infrastructure events, metrics, and traces to identify, understand, and resolve failures.

In DevOps and production environments, errors can originate from application code, databases, network connections, external services, infrastructure resources, or deployment changes.

Effective error analysis goes beyond finding error messages. It identifies the underlying cause, determines the impact, and provides evidence for preventing similar failures.

# 🗁 What Is Error Analysis?

Error analysis involves collecting and examining error-related information to understand why a system failed or behaved unexpectedly.

Typical activities include:

* Identifying error events.
* Filtering logs by severity.
* Grouping similar errors.
* Correlating events across services.
* Identifying recurring failure patterns.
* Investigating error frequency and trends.
* Determining root causes.
* Evaluating the impact of failures.
* Verifying corrective actions.

Example application log:

```json
{
  "@timestamp": "2026-11-29T10:30:00Z",
  "level": "ERROR",
  "service": "payment-api",
  "error_code": "DB_CONNECTION_TIMEOUT",
  "message": "Unable to establish database connection",
  "correlation_id": "corr-1001"
}
```

This record provides information about the error, affected service, timestamp, error category, and associated request.

# 🗁 Why Error Analysis Matters

| Purpose | Benefit |
|---|---|
| Root Cause Analysis | Identifies the underlying reason for failure |
| Incident Response | Helps engineers investigate production incidents |
| Reliability Improvement | Reveals recurring failure patterns |
| Performance Optimization | Identifies errors associated with slow operations |
| Security Monitoring | Detects suspicious or abnormal activities |
| Capacity Planning | Reveals resource-related failures |
| Quality Assurance | Identifies defects that require code changes |

Error analysis helps teams move from reactive troubleshooting toward proactive reliability engineering.

# 🗁 Common Error Categories

Understanding error categories helps narrow down investigations.

| Category | Examples |
|---|---|
| Application Errors | Unhandled exceptions, invalid operations |
| Authentication Errors | Invalid credentials, expired tokens |
| Authorization Errors | Forbidden access, insufficient permissions |
| Database Errors | Connection failures, query timeouts |
| Network Errors | Connection refused, DNS failures |
| Infrastructure Errors | Disk exhaustion, memory pressure |
| Dependency Errors | External API failures, unavailable services |
| Configuration Errors | Missing environment variables, invalid settings |
| Deployment Errors | Missing dependencies, incompatible versions |
| Resource Errors | CPU throttling, out-of-memory failures |

A useful error classification system should reflect the actual architecture and operational requirements.

# 🗁 Error Severity Classification

Error severity helps determine which failures require immediate attention.

| Severity | Meaning | Example |
|---|---|---|
| DEBUG | Detailed diagnostic information | Internal execution details |
| INFO | Normal operational event | Request completed |
| WARN | Unexpected but recoverable condition | Retry required |
| ERROR | Operation failed | Database query failed |
| FATAL | Critical failure affecting process or service availability | Application cannot initialize |

Severity levels should be used consistently.

An HTTP 500 response is generally an error event, but not every HTTP 4xx response represents an application defect. For example, an expected validation failure may be a normal business outcome.

# 🗁 Error Detection

Error detection identifies failures in logs and other observability signals.

Common detection methods include:

**Severity-Based Detection**

Search for records with an error severity.

```text
level: ERROR
```

**Error Code Detection**

Search for a specific error category.

```text
error_code: "DB_CONNECTION_TIMEOUT"
```

**Exception Detection**

Find application exception records.

```text
message: "Unhandled exception"
```

**Threshold-Based Detection**

Detect an abnormal increase in errors over a defined period.

**Pattern-Based Detection**

Identify recurring messages, exception types, or failure signatures.

**Anomaly-Based Detection**

Detect unusual error behavior compared with established baselines.

Detection should consider both error volume and operational impact.

# 🗁 Error Frequency Analysis

Error frequency analysis measures how often failures occur within a specific time interval.

For example:

| Time | Error Count |
|---|---:|
| 10:00 | 5 |
| 10:05 | 8 |
| 10:10 | 12 |
| 10:15 | 65 |
| 10:20 | 72 |
| 10:25 | 14 |

The sudden increase between 10:15 and 10:20 may indicate an incident.

A simple error rate can be calculated as:

\[
\text{Error Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
\]

Example:

* Total requests: 10,000
* Failed requests: 250

\[
\text{Error Rate} =
\frac{250}{10000}\times100=2.5\%
\]

Error rate provides more context than raw error count because traffic volume can vary significantly.

# 🗁 Grouping Similar Errors

A single underlying problem can generate thousands of similar log records.

Grouping errors helps reduce noise and reveal recurring failure patterns.

Useful grouping fields include:

* Error code.
* Exception type.
* Error message.
* Service name.
* Application version.
* Endpoint.
* Hostname.
* Dependency name.

Example:

```text
Database connection timeout
Database connection timeout
Database connection timeout
Database connection timeout
```

Instead of treating these as four independent problems, group them into one error category and examine their frequency and distribution.

Error grouping should normalize variable values such as request IDs, timestamps, and dynamic identifiers so that similar failures can be recognized.

# 🗁 Error Signatures

An error signature is a normalized representation of an error pattern.

Example:

```text
Original:
Connection timeout for customer 1001

Original:
Connection timeout for customer 1002

Normalized signature:
Connection timeout for customer <ID>
```

Both events can now be grouped under the same signature.

Useful signature components include:

* Exception class.
* Error code.
* Normalized message.
* Relevant stack trace frames.
* Affected component.

Error signatures make recurring issues easier to identify and prioritize.

# 🗁 Root Cause Analysis

Root cause analysis identifies the fundamental reason an incident occurred.

A visible error is not necessarily the root cause.

Example:

```text
Observed Error:
Payment API returned HTTP 500

Related Events:
Database connection timeout
Connection pool exhausted
Database response latency increased

Possible Root Cause:
Database capacity or connection management problem
```

A useful investigation sequence is:

1. Identify the initial error.
2. Locate related events using correlation identifiers.
3. Examine events immediately before the failure.
4. Inspect application and infrastructure metrics.
5. Check recent deployments and configuration changes.
6. Identify the earliest causal failure.
7. Verify the suspected cause using evidence.
8. Document corrective and preventive actions.

Root cause analysis should distinguish confirmed causes from hypotheses.

# 🗁 Five Whys Technique

The Five Whys technique investigates a problem by repeatedly asking why it occurred.

Example:

**Problem:** Payment requests are failing.

1. Why are payment requests failing?

   Because the application cannot connect to the database.

2. Why can it not connect?

   Because the database connection pool is exhausted.

3. Why is the pool exhausted?

   Because connections are not being released correctly.

4. Why are connections not being released?

   Because an error-handling path does not close connections.

5. Why was this not detected earlier?

   Because connection lifecycle tests and pool saturation alerts were missing.

Possible corrective actions:

* Fix connection cleanup.
* Add connection lifecycle tests.
* Monitor connection pool utilization.
* Alert when available connections fall below a threshold.

The Five Whys method is useful for exploring causal chains, but investigations should validate conclusions with technical evidence.

# 🗁 Correlating Errors Across Services

Distributed applications often generate related failures across several components.

Example:

```text
API Gateway
    |
    v
Authentication Service
    |
    v
Payment Service
    |
    v
Database Service
```

Suppose the database service fails first, causing the payment service to return an error, which then causes the API gateway to return HTTP 500.

Searching only for the gateway error reveals the symptom, not necessarily the root cause.

A correlation ID helps connect the entire sequence.

Example:

| Time | Service | Event |
|---|---|---|
| 10:30:00 | API Gateway | Request received |
| 10:30:01 | Authentication | Authentication successful |
| 10:30:02 | Database | Connection timeout |
| 10:30:02 | Payment | Payment operation failed |
| 10:30:03 | API Gateway | HTTP 500 returned |

The earliest causal event is often more useful than the final visible error.

# 🗁 Stack Trace Analysis

A stack trace describes the sequence of function calls associated with an exception.

Example:

```text
Error: Database connection timeout
    at Database.connect()
    at PaymentRepository.create()
    at PaymentService.process()
    at PaymentController.handle()
```

A stack trace helps identify:

* The exception type.
* The failure location.
* The call sequence.
* The affected application components.
* Potentially relevant source-code paths.

When analyzing stack traces:

* Start with the exception type and message.
* Identify the first relevant application frame.
* Inspect the surrounding function calls.
* Check the original cause and nested exceptions.
* Compare stack traces from repeated occurrences.
* Correlate the failure with deployment and infrastructure events.

Some runtimes provide chained exceptions. Examine the underlying cause rather than focusing only on the outer exception.

# 🗁 Error Analysis in Elasticsearch

Elasticsearch supports filtering, grouping, and aggregating error events.

Find all error-level records:

```json
{
  "query": {
    "term": {
      "level": "ERROR"
    }
  }
}
```

Find errors from a specific service:

```json
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "level": "ERROR"
          }
        },
        {
          "term": {
            "service": "payment-api"
          }
        }
      ]
    }
  }
}
```

Group errors by error code:

```json
{
  "size": 0,
  "query": {
    "term": {
      "level": "ERROR"
    }
  },
  "aggs": {
    "errors_by_code": {
      "terms": {
        "field": "error_code",
        "size": 20
      }
    }
  }
}
```

This aggregation identifies the most frequently occurring error categories.

For reliable exact-match filtering and aggregation, fields such as `level`, `service`, and `error_code` should have appropriate keyword mappings.

# 🗁 Error Analysis in Kibana

Kibana Query Language (KQL) can filter errors interactively.

Find all error events:

```text
level: "ERROR"
```

Find database errors:

```text
error_code: "DB_CONNECTION_TIMEOUT"
```

Find errors from a service:

```text
service: "payment-api" and level: "ERROR"
```

Find errors within a specific request:

```text
correlation_id: "corr-1001"
```

Find errors for a particular application version:

```text
service: "payment-api" and version: "2.4.0" and level: "ERROR"
```

Kibana dashboards can visualize:

* Error counts over time.
* Error rates by service.
* Most common exception types.
* Errors by application version.
* Errors by endpoint.
* Error distribution across hosts.

These visualizations help engineers identify sudden changes and recurring problems.

# 🗁 Error Analysis in Linux

Linux provides several tools for examining system and service errors.

View system journal errors:

```bash
journalctl -p err
```

View errors from a specific service:

```bash
journalctl -u nginx -p err
```

Inspect recent service events:

```bash
journalctl -u nginx -n 100
```

Follow service logs:

```bash
journalctl -u nginx -f
```

Search a log file for error messages:

```bash
grep -i "error" /var/log/application.log
```

Search for a specific error code:

```bash
grep "DB_CONNECTION_TIMEOUT" /var/log/application.log
```

Count matching error messages:

```bash
grep -ic "error" /var/log/application.log
```

These commands provide a practical starting point for investigating failures on Linux servers.

# 🗁 Error Analysis in Docker

Docker container logs can help identify application startup failures, runtime exceptions, and dependency problems.

List running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs my-app
```

Show the latest 100 log lines:

```bash
docker logs --tail 100 my-app
```

Follow logs in real time:

```bash
docker logs -f my-app
```

Include timestamps:

```bash
docker logs -t my-app
```

Inspect container state and exit information:

```bash
docker inspect my-app
```

Check container resource usage:

```bash
docker stats my-app
```

Combine log analysis with container state and resource information to investigate issues such as crashes, memory exhaustion, and dependency failures.

# 🗁 Error Analysis in Kubernetes

Kubernetes troubleshooting often requires examining logs from containers, pods, and cluster events.

List pods:

```bash
kubectl get pods
```

View pod logs:

```bash
kubectl logs my-pod
```

View logs from a specific container:

```bash
kubectl logs my-pod -c app
```

View logs from the previous container instance:

```bash
kubectl logs my-pod --previous
```

Follow pod logs:

```bash
kubectl logs -f my-pod
```

Inspect pod events and configuration:

```bash
kubectl describe pod my-pod
```

List recent namespace events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Kubernetes events can reveal scheduling failures, image-pull problems, failed probes, and resource constraints that may explain application errors.

# 🗁 Error Rate Monitoring

Error analysis becomes more effective when connected to metrics.

Useful indicators include:

| Metric | Description |
|---|---|
| Error Count | Number of recorded errors |
| Error Rate | Percentage of failed operations |
| HTTP 5xx Rate | Server-side HTTP failure percentage |
| Exception Rate | Frequency of application exceptions |
| Timeout Rate | Percentage of timed-out operations |
| Retry Rate | Frequency of retried operations |
| Failure Duration | Time spent in failed operations |

For HTTP services, a Prometheus-style error-rate expression could be:

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

This calculates the proportion of HTTP 5xx requests over a five-minute window.

The metric labels and instrumentation must match the actual application's telemetry schema. Handle zero request volume appropriately when building dashboards and alerts.

# 🗁 Error Budgets and SLOs

Error analysis is closely connected to Service Level Objectives (SLOs).

An SLO defines a reliability target for a service.

Example:

```text
Availability SLO: 99.9%
Measurement Window: 30 days
```

An error budget represents the allowed unreliability within that target.

For an SLO based on successful requests:

\[
\text{Error Budget} = 1 - \text{SLO}
\]

For a 99.9% SLO:

\[
1 - 0.999 = 0.001
\]

The allowed failure ratio is 0.1%.

Error budget analysis helps teams determine whether reliability is improving or deteriorating and whether engineering effort should prioritize new features or stability improvements.

# 🗁 Alerting on Errors

Error alerts should identify meaningful operational problems rather than notify engineers about every individual error.

Useful alert conditions include:

* Error rate exceeds an established threshold.
* Critical exceptions occur.
* A dependency becomes unavailable.
* Database connection failures increase.
* A service repeatedly restarts.
* Error budget consumption accelerates.
* A major endpoint begins returning HTTP 5xx responses.

A useful alert should include:

* Alert name.
* Affected service.
* Severity.
* Detection time.
* Relevant error count or rate.
* Example error message.
* Correlation or trace identifier, when available.
* Dashboard or investigation link.

Alerting should focus on actionable conditions and avoid excessive notifications.

# 🗁 Error Analysis Best Practices

* Use structured logging with consistent error fields.
* Record meaningful error codes and exception types.
* Preserve original exception information.
* Include request and trace identifiers.
* Group repeated errors using normalized signatures.
* Distinguish expected business outcomes from genuine failures.
* Correlate application errors with infrastructure metrics.
* Track error rates rather than relying only on raw counts.
* Compare error patterns across application versions.
* Protect sensitive information in exception messages and stack traces.
* Avoid logging passwords, access tokens, and other secrets.
* Define clear incident severity and escalation criteria.
* Record confirmed root causes and corrective actions.
* Review recurring errors to prevent future incidents.

# 🗁 Practical Error Investigation Workflow

Consider a production API that suddenly starts returning HTTP 500 responses.

A structured investigation can follow this sequence:

```mermaid
flowchart TD
    A["Detect Error Increase"] --> B["Identify Affected Service"]
    B --> C["Search Error Logs"]
    C --> D["Group Similar Errors"]
    D --> E["Extract Correlation IDs"]
    E --> F["Inspect Related Events and Traces"]
    F --> G["Check Metrics and Recent Changes"]
    G --> H["Identify Root Cause"]
    H --> I["Apply Corrective Action"]
    I --> J["Verify Recovery"]
    J --> K["Document Findings"]
```

Example investigation checklist:

1. Confirm the time period and scope of the incident.
2. Determine which services and endpoints are affected.
3. Identify the most frequent error signatures.
4. Compare error rates with normal operating conditions.
5. Trace representative failed requests.
6. Inspect database, network, and infrastructure health.
7. Review recent deployments and configuration changes.
8. Verify the root cause.
9. Apply and validate the fix.
10. Document preventive improvements.

# 🗁 Key Takeaways

* Error analysis identifies, classifies, and investigates system failures.
* Error severity helps prioritize operational response.
* Frequency analysis reveals abnormal failure patterns.
* Error signatures group repeated failures into meaningful categories.
* Root cause analysis distinguishes symptoms from underlying causes.
* Correlation IDs and traces connect failures across distributed services.
* Elasticsearch and Kibana support searching and aggregating error events.
* Linux, Docker, and Kubernetes provide tools for investigating operational errors.
* Metrics, SLOs, and error budgets provide reliability context.
* Effective error analysis produces corrective actions and measurable reliability improvements.
