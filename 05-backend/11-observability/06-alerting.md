# Alerting

Alerting is the process of automatically notifying developers, operators, or responsible teams when a system experiences abnormal behavior or violates defined operational conditions.

In backend engineering, alerting is an essential part of observability and production operations.

Monitoring helps us understand what is happening inside a system. Alerting tells us when something requires attention.

For example, a backend application might experience:

* A sudden increase in HTTP 500 errors.
* High API response latency.
* Database connection exhaustion.
* CPU or memory saturation.
* Failed background jobs.
* Message queue backlogs.
* Unavailable application instances.
* Failed scheduled tasks.

An alerting system continuously evaluates monitoring data and generates notifications when configured conditions are met.

# 🗁 Why Alerting Matters

Alerting helps engineering teams detect and respond to production incidents.

Its primary purposes include:

* **Incident detection:** Identify failures before they become widespread.
* **Service availability:** Detect application downtime and degraded performance.
* **Performance monitoring:** Identify latency, throughput, and resource problems.
* **Infrastructure monitoring:** Detect CPU, memory, disk, and network issues.
* **Database monitoring:** Identify connection failures and slow queries.
* **Business monitoring:** Detect failures in important business operations.
* **Incident response:** Notify the appropriate team when intervention is required.

Without alerting, developers may discover production problems only after customers report them.

# 🗁 Monitoring vs Alerting

Monitoring and alerting are closely related but serve different purposes.

| Monitoring | Alerting |
| --- | --- |
| Collects and analyzes system data | Notifies people about important conditions |
| Provides visibility into system behavior | Identifies situations requiring attention |
| Uses dashboards and metrics | Uses rules and notification channels |
| Helps investigate system behavior | Helps initiate incident response |
| Can be continuous without notifications | Generates notifications when conditions match |

Example:

A monitoring dashboard displays that API response latency has increased to 2.5 seconds.

An alerting rule detects that latency has remained above the configured threshold for five minutes and sends a notification to the engineering team.

# 🗁 How Alerting Works

A typical alerting architecture looks like this:

```text
Backend Application
        |
        v
 Metrics / Logs / Traces
        |
        v
 Monitoring Platform
        |
        v
 Alert Evaluation
        |
        v
 Alert Rules
        |
        v
 Alert Manager
        |
        v
 Notification Channels
        |
        +---- Email
        |
        +---- Slack
        |
        +---- Microsoft Teams
        |
        +---- PagerDuty
        |
        +---- SMS
```

The main stages are:

* **Data collection:** Gather metrics, logs, and other telemetry.
* **Evaluation:** Compare collected data against configured conditions.
* **Rule matching:** Determine whether an alert condition has been satisfied.
* **Alert management:** Group, deduplicate, silence, or route alerts.
* **Notification:** Send the alert to the responsible team.
* **Incident response:** Investigate and resolve the underlying problem.

# 🗁 Types of Alerts

Backend systems commonly use several categories of alerts.

**Availability Alerts**

Detect whether an application or service is unavailable.

Examples:

* API endpoint is returning HTTP 503.
* Application instance is unhealthy.
* Database connection cannot be established.
* Critical external service is unavailable.

**Performance Alerts**

Detect degraded application performance.

Examples:

* API response time exceeds the defined threshold.
* Database queries become unusually slow.
* Request throughput suddenly drops.
* Queue processing latency increases.

**Error Alerts**

Detect unexpected application failures.

Examples:

* HTTP 500 error rate increases.
* Unhandled exceptions occur.
* Background jobs fail repeatedly.
* Message processing failures increase.

**Resource Alerts**

Detect infrastructure resource problems.

Examples:

* CPU utilization exceeds 90%.
* Memory utilization approaches the container limit.
* Disk storage becomes nearly full.
* Network traffic reaches capacity.

**Security Alerts**

Detect suspicious or potentially malicious activity.

Examples:

* Repeated authentication failures.
* Unusual administrative activity.
* Unexpected privilege changes.
* Suspicious API request patterns.

**Business Alerts**

Detect failures in important business processes.

Examples:

* Payment processing failures increase.
* Order creation stops unexpectedly.
* Email delivery failures increase.
* Subscription renewal processing fails.

# 🗁 Alert Severity Levels

Alert severity indicates how urgently an issue should be investigated.

A common classification is:

| Severity | Meaning | Example |
| --- | --- | --- |
| Critical | Major service disruption | Production API unavailable |
| High | Serious degradation | Payment processing failing |
| Medium | Important operational problem | Background queue backlog increasing |
| Low | Minor issue requiring attention | Noncritical scheduled job failed |
| Informational | Useful operational event | Deployment completed |

Severity should reflect actual business and operational impact, not simply the magnitude of a metric.

# 🗁 Alert Rules

An alert rule defines the conditions under which an alert should be generated.

A typical rule includes:

* Metric or data source.
* Evaluation condition.
* Threshold.
* Evaluation interval.
* Duration requirement.
* Severity.
* Notification destination.

Example:

```text
Alert Name: High API Error Rate

Metric: HTTP 5xx error percentage

Condition: Greater than 5%

Duration: 5 minutes

Severity: Critical

Notification: Backend On-Call Team
```

This rule generates an alert when the HTTP 5xx error percentage remains above 5% for five minutes.

A duration requirement helps prevent notifications caused by short-lived fluctuations.

# 🗁 Threshold-Based Alerting

Threshold-based alerting compares a metric against a predefined value.

Example:

```text
CPU Usage > 90%
Memory Usage > 85%
Disk Usage > 90%
API Latency > 1000ms
```

A threshold can be configured using either:

* Upper thresholds.
* Lower thresholds.

For example, CPU utilization may trigger an alert when it exceeds 90%.

Queue processing may trigger an alert when the number of unprocessed messages exceeds a defined limit.

Thresholds should be based on system capacity, normal operating behavior, and service requirements.

# 🗁 Rate-Based Alerting

Rate-based alerting evaluates how quickly something changes over time.

For example, monitoring the percentage of failed HTTP requests is often more useful than monitoring the absolute number of failures.

Consider:

```text
Total Requests: 10,000
Failed Requests: 500
```

Error rate:

```text
Error Rate = (Failed Requests / Total Requests) × 100

Error Rate = (500 / 10,000) × 100

Error Rate = 5%
```

A rate-based alert can detect when the error percentage exceeds an acceptable threshold.

This approach is useful for:

* HTTP error rates.
* Failed payment percentages.
* Message processing failures.
* Authentication failure rates.
* Database transaction failures.

# 🗁 Duration-Based Alerting

Duration-based alerting requires a condition to remain true for a specified period before generating an alert.

For example:

```text
Condition: API latency > 1 second

Duration: 5 minutes
```

A single slow request does not generate an alert.

The condition must remain active for the configured period.

This reduces unnecessary notifications caused by temporary spikes.

# 🗁 Prometheus Alerting

Prometheus supports alert rules written in PromQL.

These rules can evaluate metrics and generate alerts.

Example Prometheus alert configuration:

```yaml
groups:
  - name: backend-alerts

    rules:
      - alert: HighErrorRate

        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > 0.05

        for: 5m

        labels:
          severity: critical

        annotations:
          summary: High API error rate
          description: HTTP 5xx error rate has exceeded 5% for five minutes.
```

Explanation:

* `alert`: Defines the alert name.
* `expr`: Contains the PromQL expression.
* `for`: Specifies how long the condition must remain true.
* `labels`: Adds metadata such as severity.
* `annotations`: Provides descriptive information for notifications.

This example assumes the application exports an HTTP request counter with `status` and that the metric labels are consistent.

# 🗁 CPU Usage Alert

Example Prometheus alert rule:

```yaml
groups:
  - name: infrastructure-alerts

    rules:
      - alert: HighCPUUsage

        expr: |
          100 - (
            avg by (instance) (
              rate(node_cpu_seconds_total{mode="idle"}[5m])
            ) * 100
          ) > 90

        for: 5m

        labels:
          severity: warning

        annotations:
          summary: High CPU utilization
          description: CPU usage has exceeded 90% for five minutes.
```

This rule uses CPU metrics exported by Node Exporter.

# 🗁 Memory Usage Alert

Example:

```yaml
groups:
  - name: infrastructure-alerts

    rules:
      - alert: HighMemoryUsage

        expr: |
          (
            1 -
            node_memory_MemAvailable_bytes
            /
            node_memory_MemTotal_bytes
          ) * 100 > 90

        for: 5m

        labels:
          severity: critical

        annotations:
          summary: High memory utilization
          description: Available memory has fallen below the configured threshold.
```

The expression calculates memory usage based on available and total memory.

# 🗁 Alertmanager

Prometheus Alertmanager manages alerts generated by Prometheus.

Its responsibilities include:

* Grouping related alerts.
* Deduplicating repeated alerts.
* Routing alerts to notification channels.
* Silencing alerts temporarily.
* Inhibiting lower-priority alerts when related higher-priority alerts are active.

A simplified architecture:

```text
Prometheus
    |
    | Alert Rules
    v
Alertmanager
    |
    +---- Grouping
    |
    +---- Deduplication
    |
    +---- Routing
    |
    +---- Silencing
    |
    v
Notification Channels
```

Alertmanager is particularly useful in systems where multiple application instances generate similar alerts.

# 🗁 Alertmanager Configuration

Example configuration:

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: default-receiver

  group_by:
    - alertname
    - severity

  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

  routes:
    - matchers:
        - severity="critical"
      receiver: critical-receiver

receivers:
  - name: default-receiver
    # Configure notification integrations here.

  - name: critical-receiver
    # Configure critical notification integrations here.
```

Important settings:

| Setting | Purpose |
| --- | --- |
| `receiver` | Default notification destination |
| `group_by` | Labels used to group alerts |
| `group_wait` | Initial delay before sending a grouped notification |
| `group_interval` | Minimum interval between updates for a group |
| `repeat_interval` | Interval before repeating an unresolved notification |
| `routes` | Rules for routing alerts |
| `matchers` | Conditions used to select alerts |

The receiver examples above are placeholders. Configure an actual integration, such as email, Slack, or another supported notification receiver.

# 🗁 Grafana Alerting

Grafana provides an alerting system that can evaluate data from supported data sources.

It supports:

* Metric-based alert rules.
* Log-based alerting through supported data sources.
* Notification policies.
* Contact points.
* Alert grouping.
* Alert silences.
* Alert history.

A typical Grafana alerting workflow:

```text
Data Source
    |
    v
Alert Rule
    |
    v
Condition Evaluation
    |
    v
Notification Policy
    |
    v
Contact Point
    |
    v
Notification
```

Common contact points include:

* Email.
* Slack.
* Microsoft Teams.
* PagerDuty.
* Webhook integrations.

Grafana can be used with Prometheus, Loki, and other supported data sources.

# 🗁 Application-Level Alerting

Not every important alert comes from infrastructure metrics.

Backend applications can generate alerts based on application-specific events.

Examples:

* Payment provider requests repeatedly fail.
* A critical background job stops processing.
* Message queue consumers fall behind.
* A scheduled report fails.
* Authentication failures increase unexpectedly.

For example, an application may publish an operational event when payment failures exceed an acceptable threshold.

```typescript
interface PaymentFailureEvent {
  type: "payment.failure.threshold";
  failedPayments: number;
  windowMinutes: number;
  occurredAt: string;
}

async function notifyPaymentFailures(
  event: PaymentFailureEvent
) {
  await fetch(
    process.env.ALERT_WEBHOOK_URL!,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(event),
    }
  );
}
```

This demonstrates the structure of an application-level notification. Production implementations should handle authentication, timeouts, retries, delivery failures, and secret management.

For critical operational alerting, a durable notification or event-processing mechanism is generally more reliable than depending directly on a single synchronous webhook request.

# 🗁 Alerting with Webhooks

A webhook allows an application or monitoring platform to send event information to another service through HTTP.

Example payload:

```json
{
  "event": "application.unavailable",
  "severity": "critical",
  "service": "backend-api",
  "environment": "production",
  "timestamp": "2026-11-22T10:30:00Z",
  "message": "The application health check failed."
}
```

A webhook receiver can process the event and forward it to a notification service.

Common webhook destinations include:

* Slack applications.
* Microsoft Teams integrations.
* Internal incident-management services.
* Custom notification gateways.

# 🗁 Alert Fatigue

Alert fatigue occurs when engineers receive too many notifications, especially notifications that are irrelevant, repetitive, or not actionable.

For example:

```text
09:00 - CPU usage reached 81%
09:02 - CPU usage reached 83%
09:04 - CPU usage reached 82%
09:06 - CPU usage reached 84%
09:08 - CPU usage reached 81%
```

If every small fluctuation generates a notification, important incidents can become difficult to recognize.

Common causes include:

* Too many alert rules.
* Poorly chosen thresholds.
* Alerts for noncritical conditions.
* Duplicate notifications.
* Missing alert grouping.
* Alerts without clear actions.
* Repeated alerts caused by temporary fluctuations.

Ways to reduce alert fatigue:

* Alert only on meaningful conditions.
* Use duration-based evaluation.
* Group related alerts.
* Deduplicate repeated notifications.
* Assign appropriate severity.
* Suppress dependent alerts when a root-cause alert is active.
* Review and remove obsolete rules.
* Make every actionable alert explain what happened and what to investigate.

# 🗁 Actionable Alerts

An actionable alert provides enough information for someone to understand the problem and begin investigating it.

A useful alert should include:

* Alert name.
* Service name.
* Environment.
* Severity.
* Affected component.
* Start time.
* Relevant metric or condition.
* Impact description.
* Dashboard link.
* Runbook or troubleshooting instructions.

Example:

```text
Alert: High API Error Rate

Severity: Critical

Service: Backend API

Environment: Production

Condition: HTTP 5xx error rate > 5%

Duration: 5 minutes

Impact: Requests are failing at an elevated rate.

Investigation:
- Check API error logs.
- Inspect recent deployments.
- Check database availability.
- Review the API latency dashboard.

Runbook: /runbooks/high-api-error-rate
```

A notification that only says "Something went wrong" is not a useful operational alert.

# 🗁 Alerting and SLOs

Service Level Objectives (SLOs) define measurable reliability targets for a service.

For example:

```text
Availability SLO: 99.9%

Latency SLO: 95% of requests complete within 300ms.
```

Alerting can monitor whether the application is consuming its error budget too quickly.

An error budget represents the amount of unreliability permitted by an SLO over a defined period.

For a 99.9% availability target:

```text
Allowed Unavailability = 0.1%
```

For a 30-day period:

```text
30 days × 24 hours × 60 minutes
= 43,200 minutes

43,200 × 0.001
= 43.2 minutes
```

The service has approximately 43.2 minutes of allowed unavailability during that period.

A rapid increase in error-budget consumption can trigger an alert even before the overall SLO is violated.

# 🗁 Multi-Window, Multi-Burn-Rate Alerting

Burn rate describes how quickly a service consumes its error budget.

A burn rate of 1 means the service is consuming its error budget at the rate expected under its SLO.

A burn rate greater than 1 indicates faster-than-expected consumption.

For example:

```text
Burn Rate = 10
```

This means the service is consuming its error budget ten times faster than the target rate.

Multi-window, multi-burn-rate alerting evaluates different time windows to identify both rapid incidents and sustained reliability problems.

It helps reduce alerts caused by isolated short-lived spikes while detecting meaningful SLO degradation.

# 🗁 Alerting Best Practices

* Define alerts around user impact and service objectives.
* Use meaningful thresholds.
* Prefer rate-based metrics for error monitoring.
* Use duration requirements to avoid transient alerts.
* Separate warning and critical severity levels.
* Group and deduplicate related notifications.
* Route alerts to responsible teams.
* Include dashboards and runbooks.
* Avoid exposing sensitive information in notifications.
* Test notification delivery.
* Review alert rules regularly.
* Monitor alerting-system failures.
* Use SLO-based alerting for critical services.
* Define ownership and escalation procedures.
* Ensure critical alerts are actionable.

# 🗁 Common Alerting Mistakes

**Alerting on every metric**

Not every metric requires immediate notification. Focus on conditions that require investigation or action.

**Using static thresholds without context**

A CPU threshold that is appropriate for one service may be inappropriate for another.

**Ignoring duration**

Short-lived spikes can generate unnecessary notifications.

**Sending every alert to everyone**

Route alerts to the teams responsible for the affected service.

**Missing recovery notifications**

Teams should know when an incident has been resolved or an alert condition has cleared.

**No runbooks**

Alerts without investigation guidance increase incident-response time.

**Ignoring alert delivery failures**

A monitoring system is ineffective if notifications cannot reach the responsible team.

**Treating alerts as incidents automatically**

An alert is a signal that requires evaluation. Not every alert represents a confirmed production incident.

# 🗁 Practical Exercise

Build an alerting system for a production-style backend application.

Your environment should include:

* Node.js or NestJS.
* PostgreSQL.
* Redis.
* Prometheus.
* Grafana.
* Alertmanager.
* Docker.

Complete the following tasks:

* Instrument the backend application with metrics.
* Configure Prometheus to scrape application metrics.
* Create an HTTP error-rate alert.
* Create an API latency alert.
* Create a CPU utilization alert.
* Create a memory utilization alert.
* Create a database availability alert.
* Create a Redis availability alert.
* Configure warning and critical severity levels.
* Configure Alertmanager routing.
* Add a notification contact point.
* Create a Grafana dashboard for alert investigation.
* Add runbook instructions for critical alerts.
* Simulate an application failure.
* Simulate a database outage.
* Verify alert generation and notification delivery.
* Verify alert resolution after recovery.
* Test alert grouping and deduplication.

Example alert scenarios:

| Scenario | Expected Alert |
| --- | --- |
| API returns excessive HTTP 500 responses | High API Error Rate |
| API latency remains above threshold | High API Latency |
| CPU remains above 90% | High CPU Usage |
| Database becomes unavailable | Database Unavailable |
| Redis becomes unavailable | Redis Unavailable |
| Queue backlog grows excessively | High Queue Backlog |

The objective is to build an alerting pipeline that detects meaningful production problems and notifies the correct engineering team.

# 🗁 Knowledge Check

* What is alerting?
* What is the difference between monitoring and alerting?
* How does an alerting pipeline work?
* What are common alert categories?
* What are alert severity levels?
* What is an alert rule?
* What is threshold-based alerting?
* What is rate-based alerting?
* Why is duration-based alerting useful?
* What is Prometheus alerting?
* What is PromQL?
* What is Alertmanager?
* What are alert grouping and deduplication?
* What are notification policies?
* What is Grafana Alerting?
* What is a webhook?
* What is alert fatigue?
* How can alert fatigue be reduced?
* What makes an alert actionable?
* What is an SLO?
* What is an error budget?
* What does error-budget burn rate measure?
* Why should alerts include runbooks?
* How should alerts be routed to engineering teams?

# 🗁 Key Takeaways

* Alerting automatically notifies teams when important operational conditions occur.
* Monitoring provides system visibility, while alerting identifies conditions requiring attention.
* Alert rules evaluate metrics and other telemetry against defined conditions.
* Threshold-based, rate-based, and duration-based alerting address different monitoring needs.
* Prometheus supports alert rules through PromQL.
* Alertmanager handles grouping, deduplication, routing, and silencing.
* Grafana provides alert evaluation and notification management.
* Application-level alerts can detect failures in business operations and background processing.
* Alert fatigue reduces the effectiveness of operational notifications.
* Actionable alerts should include context, investigation guidance, and ownership.
* SLO-based alerting helps teams detect excessive error-budget consumption.
* Effective alerting improves incident detection and response.

# 🗁 Further Reading

* [Prometheus Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
* [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
* [Grafana Alerting Documentation](https://grafana.com/docs/grafana/latest/alerting/)
* [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
* [Google SRE: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
* [PagerDuty Incident Response Documentation](https://response.pagerduty.com/)
