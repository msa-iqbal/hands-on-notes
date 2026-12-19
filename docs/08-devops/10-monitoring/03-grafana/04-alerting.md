# Grafana Alerting

Grafana Alerting is a monitoring capability that evaluates conditions against data sources and generates notifications when defined conditions are met.

It helps engineering teams detect system failures, performance degradation, unusual behavior, and service availability problems before they significantly affect users.

Instead of continuously checking dashboards manually, teams can configure alert rules that automatically evaluate monitoring data and notify responsible engineers when specific conditions occur.

Grafana Alerting supports multiple data sources, notification channels, alert grouping, routing policies, and contact points.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Grafana Alerting is.
* How alert rules work.
* The difference between alert conditions and notification policies.
* How to create alert rules.
* How to configure contact points.
* How notification policies route alerts.
* How alert labels and annotations work.
* How to configure alert evaluation.
* How to manage alert states.
* How to troubleshoot alerting problems.
* Alerting best practices for production environments.

# 🗁 Understanding Grafana Alerting

### 🖆 What Is Grafana Alerting?

Grafana Alerting is a system for defining, evaluating, managing, and notifying users about monitoring conditions.

An alert rule contains a query and evaluation logic that determines whether a condition requires attention.

For example, an engineering team might configure alerts for:

* CPU utilization above 90%.
* Memory usage above 85%.
* HTTP error rate above 5%.
* Application response time above two seconds.
* Service availability below an acceptable threshold.
* Database connection failures.

When an alert condition is satisfied, Grafana changes the alert state and can send notifications to configured destinations.

### 🖆 Alerting Architecture

A simplified Grafana Alerting architecture:

```mermaid
flowchart TD
    A[Monitoring Data Source] --> B[Alert Rule Query]
    B --> C[Expression Evaluation]
    C --> D[Condition Evaluation]
    D --> E[Alert State]
    E --> F[Notification Policy]
    F --> G[Contact Point]
    G --> H[Email / Slack / Webhook]
```

The major components are:

| Component | Responsibility |
|---|---|
| Data source | Provides monitoring data |
| Alert rule | Defines what to monitor |
| Query | Retrieves relevant data |
| Expression | Processes query results |
| Condition | Determines whether an alert fires |
| Evaluation group | Controls evaluation scheduling |
| Notification policy | Determines notification routing |
| Contact point | Defines notification destinations |
| Notification template | Controls notification formatting |

# 🗁 Grafana Alert Rules

### 🖆 What Is an Alert Rule?

An alert rule defines the conditions under which Grafana should generate an alert.

An alert rule typically contains:

* A query.
* Optional expressions.
* A threshold or condition.
* An evaluation interval.
* A pending period.
* Labels.
* Annotations.
* Notification behavior.

### 🖆 Example Alert Rule

Suppose an application exposes a metric:

```text
http_requests_total
```

An alert should fire when the HTTP 5xx error ratio exceeds 5% for five minutes.

PromQL query:

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
* 100
```

Condition:

```text
WHEN query result IS ABOVE 5
```

Pending period:

```text
5 minutes
```

This means the condition must remain true for the configured pending period before the alert enters the firing state.

### 🖆 Creating an Alert Rule

General procedure:

1. Open Grafana.
2. Navigate to Alerting.
3. Open Alert Rules.
4. Select New alert rule.
5. Enter a descriptive rule name.
6. Select a data source.
7. Configure the query.
8. Add expressions or conditions if necessary.
9. Configure the evaluation behavior.
10. Add labels and annotations.
11. Select the notification routing behavior.
12. Save the alert rule.

The exact interface may differ between Grafana versions.

### 🖆 Alert Rule Naming

Use names that clearly describe the monitored condition.

Examples:

```text
HighCPUUsage
HighMemoryUsage
HighHTTP5xxRate
DatabaseConnectionFailure
ApplicationDown
HighRequestLatency
```

Avoid generic names such as:

```text
Alert1
Warning
Test
Problem
```

Clear names make alert investigation easier.

# 🗁 Alert Queries and Expressions

### 🖆 Alert Queries

An alert query retrieves the monitoring data used to evaluate an alert rule.

Grafana supports queries from different data sources.

Examples:

**Prometheus:**

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

This calculates CPU utilization by instance.

**Loki:**

```logql
sum by (service) (
  count_over_time(
    {job="application"} |= "ERROR" [5m]
  )
)
```

This counts matching error log entries over five minutes, grouped by service.

**PostgreSQL:**

```sql
SELECT
    NOW() AS time,
    COUNT(*) AS failed_jobs
FROM background_jobs
WHERE status = 'failed'
  AND created_at >= NOW() - INTERVAL '5 minutes';
```

This retrieves the number of failed jobs during the previous five minutes.

### 🖆 Expressions

Expressions process query results before the alert condition is evaluated.

Common expression types include:

* Reduce.
* Math.
* Resample.
* Classic condition.

**Reduce expression**

Reduces a series of values into a single value.

For example:

```text
Input: [10, 15, 20, 25]
Function: Mean
Output: 17.5
```

**Math expression**

Performs mathematical operations on query results.

Example:

```text
$A / $B * 100
```

This calculates a percentage using query results A and B.

**Resample expression**

Resamples data into a consistent time interval when necessary.

This is useful when working with series that have different sampling intervals.

### 🖆 Threshold Conditions

A threshold condition compares a query result against a defined value.

Examples:

| Metric | Condition | Threshold |
|---|---|---:|
| CPU usage | Above | 90% |
| Memory usage | Above | 85% |
| Error rate | Above | 5% |
| Disk usage | Above | 90% |
| Response time | Above | 2000 ms |

Thresholds should reflect service requirements rather than arbitrary values.

# 🗁 Alert Evaluation

### 🖆 Evaluation Interval

The evaluation interval determines how frequently Grafana evaluates an alert rule.

Example:

```text
Evaluation interval: 1 minute
```

Grafana evaluates the rule approximately once per minute according to its configured evaluation group.

A shorter interval can reduce detection delay but increases evaluation workload.

### 🖆 Pending Period

The pending period determines how long a condition must remain true before the alert becomes firing.

Example:

```text
Condition: CPU usage > 90%
Pending period: 5 minutes
```

If CPU utilization exceeds 90% for only 30 seconds, the alert may return to normal without firing.

If it remains above 90% for five minutes, the alert transitions to firing.

### 🖆 Keep Firing For

Keep firing for controls how long an alert remains in the firing state after its condition stops being true.

This can reduce rapid transitions between firing and resolved states.

For example:

```text
Keep firing for: 2 minutes
```

This is useful when short-lived metric fluctuations could otherwise produce repeated notifications.

### 🖆 Evaluation Groups

Evaluation groups allow related alert rules to share an evaluation schedule.

Example:

```text
Group: Infrastructure
Interval: 1 minute

Rules:
- HighCPUUsage
- HighMemoryUsage
- HighDiskUsage
```

Grouping rules can make evaluation schedules easier to manage.

# 🗁 Alert States

### 🖆 Normal

The alert condition is not currently satisfied.

The monitored system is within the configured threshold.

### 🖆 Pending

The alert condition is satisfied, but the pending period has not yet completed.

The alert is waiting to determine whether the condition persists.

### 🖆 Firing

The alert condition has remained satisfied long enough to trigger the alert.

Grafana can send notifications according to the configured notification policies.

### 🖆 Recovering

An alert can enter a recovering state when its condition has cleared but its configured keep-firing period has not yet completed.

This state helps prevent immediate resolution after short-lived recovery.

### 🖆 Normal State Transition

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Pending: Condition becomes true
    Pending --> Normal: Condition clears
    Pending --> Firing: Pending period completes
    Firing --> Recovering: Condition clears
    Recovering --> Firing: Condition returns
    Recovering --> Normal: Keep firing period completes
```

### 🖆 No Data State

No Data occurs when Grafana cannot obtain usable data for an alert evaluation.

Possible causes include:

* Data source unavailable.
* Missing metrics.
* Incorrect query.
* No matching time series.
* Monitoring target stopped reporting.

Grafana allows administrators to configure how No Data situations should be handled.

### 🖆 Error State

An Error state indicates that Grafana encountered a problem while evaluating the alert rule.

Possible causes:

* Query execution failure.
* Data source errors.
* Invalid expressions.
* Configuration problems.
* Timeout conditions.

No Data and Error should be investigated separately from normal threshold violations.

# 🗁 Alert Labels and Annotations

### 🖆 Alert Labels

Labels are key-value pairs used to identify and organize alerts.

Example:

```yaml
labels:
  severity: critical
  team: backend
  environment: production
  service: payment-api
```

Labels are important for:

* Notification routing.
* Alert grouping.
* Filtering.
* Alert identification.
* Ownership assignment.

### 🖆 Severity Labels

A common severity classification:

| Severity | Meaning |
|---|---|
| critical | Immediate operational attention |
| warning | Potential or developing problem |
| info | Informational event |

Severity levels should be defined consistently across monitoring environments.

### 🖆 Alert Annotations

Annotations provide human-readable information about an alert.

Example:

```yaml
annotations:
  summary: "High CPU usage detected"
  description: "CPU utilization is above 90% on {{ $labels.instance }}."
  runbook_url: "https://docs.example.com/runbooks/high-cpu"
```

Annotations help engineers understand:

* What happened.
* Which resource is affected.
* Why the alert matters.
* How to investigate the problem.

### 🖆 Useful Annotation Templates

Grafana supports templating in alert labels and annotations.

Examples:

```text
{{ $labels.instance }}
```

References an instance label.

```text
{{ $values.A.Value }}
```

References a query or expression value where supported by the alert rule context.

Template availability depends on the context in which the expression is evaluated.

# 🗁 Notification Contact Points

### 🖆 What Is a Contact Point?

A contact point defines where Grafana sends alert notifications.

Examples include:

* Email.
* Slack.
* Microsoft Teams through supported integrations or webhooks.
* Discord through supported integrations or webhooks.
* PagerDuty.
* Webhook endpoints.

A contact point can contain one or more notification integrations.

### 🖆 Creating a Contact Point

General procedure:

1. Navigate to Alerting.
2. Open Contact Points.
3. Select New contact point.
4. Enter a descriptive name.
5. Select the notification integration.
6. Configure the destination.
7. Configure credentials or tokens.
8. Save the contact point.
9. Send a test notification if supported.

### 🖆 Email Contact Point

An email integration requires SMTP configuration.

A simplified Grafana configuration example:

```ini
[smtp]
enabled = true
host = smtp.example.com:587
user = grafana@example.com
password = ${SMTP_PASSWORD}
from_address = grafana@example.com
from_name = Grafana Alerts
startTLS_policy = MandatoryStartTLS
```

The SMTP password should be supplied through a protected configuration mechanism.

After configuring SMTP, restart or reload Grafana as required by the deployment.

### 🖆 Slack Contact Point

A Slack contact point can use a supported Slack integration.

Typical configuration includes:

* Contact point name.
* Slack destination.
* Authentication or webhook configuration.
* Message formatting.

Example destination:

```text
#production-alerts
```

Credentials should be stored securely and should not be exposed in source control.

### 🖆 Webhook Contact Point

A webhook sends an HTTP request to an external endpoint.

Typical use cases:

* Internal incident management systems.
* Custom notification services.
* Automation platforms.
* Ticket creation workflows.

Example endpoint:

```text
https://alerts.example.com/webhooks/grafana
```

The receiving application should validate requests and authenticate the sender.

# 🗁 Notification Policies

### 🖆 What Is a Notification Policy?

A notification policy determines how Grafana routes alert notifications to contact points.

Policies use alert labels to determine which destination should receive a notification.

For example:

* Critical production alerts go to PagerDuty.
* Warning alerts go to Slack.
* Database alerts go to the database operations team.
* Development alerts go to a development channel.

### 🖆 Default Notification Policy

A default notification policy acts as the root policy.

Alerts that do not match a more specific child policy are handled by the default policy.

### 🖆 Child Notification Policies

Child policies provide more specific routing rules.

Example:

```text
Default Policy
|
├── severity = critical
|   └── PagerDuty
|
├── team = backend
|   └── Backend Slack
|
└── environment = development
    └── Development Email
```

A policy can use multiple label matchers to identify the intended alerts.

### 🖆 Notification Policy Grouping

Grouping combines related alerts into fewer notification messages.

Common grouping labels include:

```text
alertname
environment
service
severity
```

Example:

Instead of sending 50 individual notifications for one service outage, Grafana can group related alerts into a smaller number of notifications.

### 🖆 Group Wait

Group wait determines how long Grafana waits before sending the first notification for a newly created alert group.

This allows additional related alerts to join the same notification.

### 🖆 Group Interval

Group interval determines how long Grafana waits before sending updates about an existing alert group.

### 🖆 Repeat Interval

Repeat interval determines how long Grafana waits before resending a notification for an alert group that remains active.

These settings help balance timely notifications against excessive message volume.

# 🗁 Notification Templates

### 🖆 What Are Notification Templates?

Notification templates define the content and formatting of alert notifications.

They can include:

* Alert names.
* Severity.
* Affected instances.
* Descriptions.
* Current values.
* Runbook links.
* Dashboard links.

### 🖆 Example Notification Template

A simplified Go template example:

```gotemplate
{{ define "custom.message" }}
{{ range .Alerts }}
Alert: {{ .Labels.alertname }}
Severity: {{ .Labels.severity }}
Instance: {{ .Labels.instance }}
Summary: {{ .Annotations.summary }}
Description: {{ .Annotations.description }}
{{ end }}
{{ end }}
```

Templates use Go template syntax.

The exact template fields depend on the notification context.

### 🖆 Notification Content Best Practices

A useful notification should answer:

* What happened?
* Where did it happen?
* How serious is it?
* When did it happen?
* Who owns the service?
* What should the engineer do next?

Avoid notifications that contain only an alert name without actionable context.

# 🗁 Alert Silences and Muting

### 🖆 What Is a Silence?

A silence temporarily prevents matching alerts from generating notifications.

Silences are useful during:

* Planned maintenance.
* Infrastructure upgrades.
* Database migrations.
* Known operational incidents.
* Temporary troubleshooting.

A silence does not stop alert rule evaluation.

It suppresses matching notifications for the configured period.

### 🖆 Creating a Silence

General procedure:

1. Open Alerting.
2. Navigate to Silences.
3. Create a new silence.
4. Configure label matchers.
5. Set the start and end times.
6. Add a reason.
7. Add the responsible person's information.
8. Save the silence.

### 🖆 Silence Example

```text
Matcher:
environment = production

Start:
2026-11-29 22:00

End:
2026-11-30 00:00

Comment:
Planned database maintenance
```

The example represents a scheduled maintenance window.

### 🖆 Time Intervals

Notification policies can also use mute timings and active timings.

These features control when notifications are sent without requiring individual alert rules to be disabled.

For example, a team might suppress non-critical notifications outside working hours while preserving critical incident notifications.

# 🗁 Grafana Alerting and Prometheus Alertmanager

### 🖆 Grafana-Managed Alerts

Grafana-managed alert rules are created and evaluated by Grafana.

They can query multiple supported data sources and use Grafana's notification policies and contact points.

### 🖆 Data Source-Managed Alerts

Some data sources have their own alerting systems.

Prometheus commonly uses Prometheus rule files and Alertmanager for alert evaluation and notification management.

Grafana can integrate with these systems and display or manage compatible alert information.

### 🖆 Key Differences

| Feature | Grafana Alerting | Prometheus Alertmanager |
|---|---|---|
| Main role | Alert evaluation and notification management | Alert notification management |
| Data sources | Multiple supported sources | Prometheus alert rules |
| Query language | Depends on data source | PromQL |
| Routing | Notification policies | Alertmanager routes |
| Notification targets | Contact points | Receivers |
| Silencing | Supported | Supported |
| Grouping | Supported | Supported |

Grafana Alerting and Prometheus Alertmanager can coexist in the same monitoring architecture.

Avoid creating duplicate alerting paths that send repeated notifications for the same incident.

# 🗁 Provisioning Alert Rules

### 🖆 What Is Alert Rule Provisioning?

Grafana supports file-based provisioning for alerting resources.

This allows teams to manage alert definitions through configuration files and version control.

Provisionable resources include:

* Alert rules.
* Contact points.
* Notification policies.
* Notification templates.
* Mute timings.
* Related alerting configuration.

### 🖆 Provisioning Directory

A common provisioning directory is:

```text
/etc/grafana/provisioning/alerting/
```

Example structure:

```text
alerting/
├── alert-rules.yml
├── contact-points.yml
├── notification-policies.yml
└── templates.yml
```

### 🖆 Example Provisioned Alert Rule

A simplified file-provisioning example:

```yaml
apiVersion: 1

groups:
  - orgId: 1
    name: infrastructure-alerts
    folder: Infrastructure
    interval: 1m
    rules:
      - uid: high-cpu-usage
        title: High CPU Usage
        condition: C
        data:
          - refId: A
            datasourceUid: prometheus
            relativeTimeRange:
              from: 300
              to: 0
            model:
              expr: |
                100 - (
                  avg by (instance) (
                    rate(
                      node_cpu_seconds_total{mode="idle"}[5m]
                    )
                  ) * 100
                )
              instant: true
              refId: A
          - refId: C
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params:
                      - 90
                  operator:
                    type: and
                  query:
                    params:
                      - C
                  reducer:
                    type: last
                  type: query
              refId: C
        for: 5m
        labels:
          severity: critical
          team: infrastructure
        annotations:
          summary: High CPU usage detected
          description: CPU usage is above 90 percent.
```

Provisioning schemas can vary with Grafana versions and alert rule features. Validate the configuration against the version deployed before using it in production.

### 🖆 Provisioning Benefits

* Reproducible alert configuration.
* Version-controlled monitoring rules.
* Automated environment deployment.
* Consistent alert definitions.
* Easier configuration review.
* Reduced manual configuration errors.

# 🗁 Alerting Troubleshooting

### 🖆 Alert Does Not Fire

Possible causes:

* Query returns no matching data.
* Threshold is incorrect.
* Pending period has not completed.
* Evaluation group is not running.
* Alert rule is paused.
* Query returns an unexpected data structure.

Investigation:

1. Open the alert rule.
2. Inspect its query.
3. Test the query in Explore.
4. Review the expression results.
5. Check the evaluation interval.
6. Inspect the alert state and history.

### 🖆 Alert Fires Repeatedly

Possible causes:

* Threshold is too sensitive.
* Metric values fluctuate around the threshold.
* Pending period is too short.
* Keep-firing configuration is unsuitable.
* Notification grouping is ineffective.

Possible improvements:

* Review threshold selection.
* Increase the pending period.
* Use suitable aggregation.
* Configure notification grouping.
* Evaluate whether hysteresis or a more stable condition is appropriate.

### 🖆 Notification Is Not Delivered

Possible causes:

* Contact point configuration is incorrect.
* SMTP credentials are invalid.
* Webhook endpoint is unavailable.
* Notification policy routes to another destination.
* Notification integration has authentication problems.
* Network connectivity is blocked.

Check:

* Contact point configuration.
* Notification policy matchers.
* Grafana logs.
* Integration response codes.
* Network connectivity.
* Notification delivery history where available.

### 🖆 Duplicate Notifications

Possible causes:

* Multiple notification policies match unexpectedly.
* Duplicate alert rules monitor the same condition.
* Grafana and Alertmanager both send notifications.
* Grouping labels are inconsistent.
* Repeat intervals are too short.

Review routing and grouping before changing alert thresholds.

### 🖆 No Data Alert

Possible causes:

* Prometheus target stopped scraping.
* Application stopped exporting metrics.
* Query filters exclude all series.
* Data source is unavailable.
* Dashboard time range and alert query behavior differ.

Create separate alerts for service availability and metric threshold violations when they represent different operational concerns.

# 🗁 Production Alerting Best Practices

### 🖆 Actionable Alerts

Every production alert should represent a condition that requires investigation or action.

Avoid creating alerts for every metric fluctuation.

Prioritize alerts based on user impact and service reliability requirements.

### 🖆 Severity Classification

Use consistent severity labels.

Example:

```yaml
labels:
  severity: critical
```

```yaml
labels:
  severity: warning
```

```yaml
labels:
  severity: info
```

Define clear escalation expectations for each severity.

### 🖆 Avoid Alert Fatigue

Alert fatigue occurs when engineers receive too many notifications, especially notifications that are not actionable.

Reduce alert fatigue by:

* Removing noisy alerts.
* Grouping related alerts.
* Setting meaningful thresholds.
* Using suitable pending periods.
* Suppressing duplicate notifications.
* Reviewing alert quality regularly.

### 🖆 Alert on Symptoms and Causes

Symptom-based alerts identify problems affecting users.

Examples:

* High request latency.
* Increased HTTP error rate.
* Failed transactions.
* Service unavailability.

Cause-based alerts identify underlying infrastructure problems.

Examples:

* High CPU utilization.
* Disk exhaustion.
* Memory pressure.
* Database connection exhaustion.

Both are useful, but user-impacting symptoms should generally receive priority.

### 🖆 Use Runbooks

A runbook describes the operational steps required to investigate or resolve an alert.

Example annotation:

```yaml
annotations:
  summary: Database connections exhausted
  description: Connection utilization is above 90 percent.
  runbook_url: https://docs.example.com/runbooks/database-connections
```

Runbooks reduce investigation time and make incident response more consistent.

### 🖆 Test Alert Delivery

Before relying on an alert in production:

1. Verify the query.
2. Test the alert condition.
3. Verify the state transitions.
4. Test notification delivery.
5. Confirm the correct team receives the notification.
6. Verify the runbook link.
7. Test the recovery notification.

# 🗁 Practical Alerting Project

### 🖆 Project Objective

Configure production-style alerts for a web application monitored through Prometheus and Grafana.

The project includes:

* High CPU usage.
* High memory usage.
* Application availability.
* HTTP error rate.
* Notification delivery.

### 🖆 High CPU Usage

PromQL:

```promql
100 - (
  avg by (instance) (
    rate(
      node_cpu_seconds_total{mode="idle"}[5m]
    )
  ) * 100
)
```

Condition:

```text
CPU usage > 90%
```

Pending period:

```text
5 minutes
```

Labels:

```yaml
severity: warning
team: infrastructure
```

### 🖆 High Memory Usage

PromQL:

```promql
(
  1 -
  (
    node_memory_MemAvailable_bytes
    /
    node_memory_MemTotal_bytes
  )
) * 100
```

Condition:

```text
Memory usage > 85%
```

Pending period:

```text
5 minutes
```

### 🖆 Application Availability

PromQL:

```promql
up{job="web-application"}
```

Condition:

```text
Value < 1
```

Pending period:

```text
2 minutes
```

This alert identifies targets that Prometheus reports as unavailable.

### 🖆 HTTP Error Rate

PromQL:

```promql
(
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total[5m]))
) * 100
```

Condition:

```text
Error rate > 5%
```

Pending period:

```text
5 minutes
```

The application must expose the expected metric and status label for this query to work.

### 🖆 Configure Notification Routing

Create the following contact points:

```text
Infrastructure-Email
Backend-Slack
Critical-PagerDuty
```

Create notification policies:

```text
Default Policy
|
├── severity = critical
|   └── Critical-PagerDuty
|
├── team = infrastructure
|   └── Infrastructure-Email
|
└── team = backend
    └── Backend-Slack
```

Ensure the policy order, matchers, and grouping behavior produce the intended routing.

### 🖆 Project Verification

Verify the following:

* CPU alert changes state when the threshold is exceeded.
* Memory alert detects sustained high utilization.
* Availability alert detects an unavailable target.
* HTTP error alert detects an increased error rate.
* Critical alerts reach the intended destination.
* Warning alerts reach the responsible team.
* Resolved alerts produce appropriate recovery notifications.
* Silences suppress notifications during planned maintenance.

### 🖆 Expected Result

The completed project should provide automated detection and notification for important infrastructure and application failures.

# 🗁 Key Takeaways

* Grafana Alerting evaluates monitoring data and generates alerts.
* Alert rules define queries and triggering conditions.
* Evaluation intervals control how frequently rules execute.
* Pending periods help prevent alerts caused by short-lived fluctuations.
* Alert states include Normal, Pending, Firing, and Recovering.
* No Data and Error states require separate investigation.
* Labels organize alerts and control notification routing.
* Annotations provide useful incident context.
* Contact points define notification destinations.
* Notification policies determine how alerts are routed.
* Silences temporarily suppress notifications.
* Provisioning makes alert configuration reproducible.
* Production alerts should be actionable, meaningful, and tested.

# 🗁 Further Learning

* [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)
* [Grafana Alert Rules](https://grafana.com/docs/grafana/latest/alerting/alerting-rules/)
* [Notification Policies](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/)
* [Contact Points](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/)
* [Notification Templates](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/template-notifications/)
* [Alert Rule Provisioning](https://grafana.com/docs/grafana/latest/alerting/set-up/provision-alerting-resources/)
* [Prometheus Alerting](https://prometheus.io/docs/alerting/latest/overview/)
