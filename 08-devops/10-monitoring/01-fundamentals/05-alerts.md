# Alerting and Notifications

Alerting is an essential part of monitoring and observability. It allows engineering teams to detect abnormal system behavior and receive notifications when predefined conditions are met.

Monitoring collects information about infrastructure and application behavior. Alerting evaluates that information against defined rules and notifies responsible people or systems when intervention may be necessary.

A well-designed alerting system helps teams detect incidents early, reduce downtime, and maintain service reliability.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What alerting is and why it matters.
* How alert rules and conditions work.
* The difference between symptoms and causes.
* Alert severity levels and prioritization.
* Notification channels and routing.
* Alert lifecycle and incident management.
* Alert fatigue and noise reduction.
* Alerting best practices.

# 🗁 Understanding Alerting

### 🖆 What Is Alerting?

Alerting is the process of continuously evaluating system measurements or events and generating notifications when predefined conditions are satisfied.

For example, an alert may be triggered when:

* CPU utilization remains above 90%.
* Available disk space falls below 10%.
* HTTP 5xx errors increase significantly.
* Application response time exceeds an acceptable threshold.
* A service becomes unavailable.
* A database connection pool becomes exhausted.

An alert communicates that a condition requires investigation or action.

### 🖆 Why Alerting Matters

Without alerting, engineers may discover problems only after users report them.

Alerting provides:

* Early detection of service failures.
* Faster incident response.
* Visibility into infrastructure problems.
* Automated notification delivery.
* Improved service availability.
* Reduced manual monitoring effort.
* Better operational awareness.

### 🖆 Monitoring vs Alerting

| Monitoring | Alerting |
|---|---|
| Collects and analyzes telemetry | Evaluates conditions |
| Shows system health | Identifies actionable problems |
| Uses dashboards and reports | Uses alert rules and notifications |
| Helps investigate behavior | Notifies responsible people |
| Provides historical visibility | Supports timely intervention |

Monitoring and alerting work together. Monitoring provides the data; alerting determines when that data requires attention.

# 🗁 Alerting Architecture

### 🖆 Basic Alerting Workflow

A typical alerting architecture contains the following components:

```mermaid
flowchart TD
    A[Applications and Infrastructure] --> B[Telemetry Collection]
    B --> C[Monitoring System]
    C --> D[Alert Rule Evaluation]
    D --> E{Condition Met?}
    E -->|No| C
    E -->|Yes| F[Alert Manager]
    F --> G[Notification Routing]
    G --> H[Email / Chat / Pager]
    H --> I[Engineer or Operations Team]
    I --> J[Investigation and Resolution]
```

### 🖆 Alert Rule Evaluation

An alert rule defines a condition that the monitoring system evaluates.

Example:

```text
Metric: CPU Utilization
Condition: Greater than 90%
Duration: 5 minutes
Severity: Critical
Action: Notify on-call engineer
```

The condition should generally remain true for the configured duration before an alert fires.

This prevents short-lived fluctuations from generating unnecessary notifications.

### 🖆 Alert Manager

An alert manager receives alerts and handles notification management.

Its responsibilities commonly include:

* Grouping related alerts.
* Deduplicating repeated notifications.
* Routing alerts to appropriate teams.
* Applying notification delays.
* Managing silences.
* Managing inhibition rules.
* Sending notifications through configured integrations.

An alert manager helps prevent notification overload during incidents.

# 🗁 Alert Conditions and Rules

### 🖆 Threshold-Based Alerts

Threshold-based alerts trigger when a metric crosses a configured value.

Example:

```text
IF CPU Usage > 90%
THEN Trigger Alert
```

Other examples:

```text
IF Memory Usage > 85%
THEN Trigger Alert
```

```text
IF Disk Usage > 90%
THEN Trigger Alert
```

Thresholds should be selected based on actual service requirements and operating characteristics.

### 🖆 Duration-Based Alerts

A duration-based alert requires a condition to remain true for a specified period.

Example:

```text
Condition:
CPU Usage > 90%

Evaluation:
Every 30 seconds

Required Duration:
5 minutes
```

This reduces alerts caused by temporary spikes.

In Prometheus alerting rules, the `for` field provides this behavior.

### 🖆 Rate-Based Alerts

Rate-based alerts detect changes over time rather than evaluating only an absolute value.

For example:

* A sudden increase in HTTP error rate.
* Rapid growth in failed login attempts.
* Increasing request latency.
* A sharp rise in database connection failures.

Rate-based conditions are particularly useful for detecting unusual behavior.

### 🖆 Absence-Based Alerts

Absence-based alerts detect when expected telemetry or activity stops appearing.

Examples:

* A monitoring target stops reporting metrics.
* A scheduled backup job stops producing completion records.
* An expected heartbeat disappears.
* A service stops receiving requests unexpectedly.

Absence detection requires understanding whether the missing activity actually indicates a problem. A service receiving no traffic may be normal in some environments.

### 🖆 Composite Alerts

Composite alerts combine multiple conditions into one logical rule.

Example:

```text
IF
    CPU Usage > 90%
AND
    Application Latency > 1000 ms
THEN
    Trigger Critical Alert
```

Composite conditions can reduce noise by identifying problems that affect service behavior rather than alerting on every isolated resource fluctuation.

# 🗁 Alert Severity Levels

### 🖆 Critical

A critical alert indicates a serious issue requiring immediate action.

Examples:

* Production service is unavailable.
* Database is unreachable.
* Payment processing is completely failing.
* Critical infrastructure has stopped operating.

Typical response: immediate notification to the on-call team.

### 🖆 Warning

A warning indicates abnormal behavior that may become a serious issue.

Examples:

* CPU utilization remains unusually high.
* Disk capacity is approaching its limit.
* Error rates are increasing.
* Database response time is degrading.

Typical response: investigate within the defined operational response window.

### 🖆 Informational

An informational alert communicates an operational event that may not require immediate intervention.

Examples:

* Deployment completed.
* Backup completed successfully.
* A maintenance operation started.
* A service entered a planned maintenance state.

Informational events are often better delivered through dashboards, activity feeds, or operational channels instead of paging engineers.

### 🖆 Severity and Priority

Severity describes the technical impact of a condition.

Priority describes how urgently the organization should respond.

For example, a warning affecting a business-critical service during peak traffic may deserve higher response priority than a similar warning in a non-production environment.

Severity and priority should be defined separately when operational requirements justify it.

# 🗁 Actionable Alert Design

### 🖆 Symptom-Based Alerts

A symptom-based alert identifies a problem experienced by users or customers.

Examples:

* Request success rate has dropped.
* API latency exceeds the service objective.
* Checkout transactions are failing.
* A service is unavailable.

These alerts are usually more actionable because they indicate a direct impact on service behavior.

### 🖆 Cause-Based Alerts

A cause-based alert identifies a potential technical reason behind a problem.

Examples:

* CPU utilization is high.
* Memory consumption is increasing.
* Database connections are exhausted.
* Disk usage is approaching capacity.

Cause-based alerts provide useful diagnostic information but do not always indicate user impact.

### 🖆 Actionable Alert Content

An alert notification should provide enough information for an engineer to understand and investigate the issue.

Recommended fields:

| Field | Description |
|---|---|
| Alert name | Identifies the condition |
| Severity | Indicates technical impact |
| Service | Identifies the affected component |
| Environment | Production, staging, or development |
| Summary | Brief problem description |
| Description | Additional diagnostic context |
| Started at | When the alert began |
| Dashboard | Link to relevant monitoring data |
| Runbook | Investigation and resolution instructions |
| Owner | Responsible team |

Example:

```text
Alert: High API Error Rate

Severity: Critical
Service: Payment API
Environment: Production

Summary:
HTTP 5xx error rate exceeded 10%.

Started:
2026-11-29 10:15 UTC

Recommended Investigation:
1. Inspect API error metrics.
2. Review application logs.
3. Check payment provider availability.
4. Inspect recent deployments.

Dashboard:
https://monitoring.example.com/payment-api

Runbook:
https://docs.example.com/runbooks/payment-api
```

The example URLs are placeholders illustrating the notification structure.

# 🗁 Alert Notification Channels

### 🖆 Email Notifications

Email is useful for:

* Operational reports.
* Warning notifications.
* Maintenance events.
* Daily or weekly summaries.
* Non-urgent incidents.

Email is generally less suitable as the only channel for urgent production incidents because delivery and acknowledgment may be delayed.

### 🖆 Chat Notifications

Chat integrations can deliver alerts to team communication platforms.

Common examples include:

* Slack.
* Microsoft Teams.
* Other supported messaging systems.

Chat notifications help teams coordinate investigation and share incident updates.

### 🖆 Pager and On-Call Notifications

Paging systems notify engineers who are responsible for responding to urgent incidents.

They may support:

* Mobile push notifications.
* SMS.
* Phone calls.
* Escalation policies.
* On-call schedules.
* Acknowledgment tracking.

These mechanisms are appropriate for critical alerts that require immediate attention.

### 🖆 Webhooks

A webhook sends an HTTP request to an external service when an event occurs.

Webhooks can integrate alerting systems with:

* Incident management platforms.
* Custom automation services.
* Ticketing systems.
* Internal dashboards.
* Deployment workflows.

Example payload:

```json
{
  "status": "firing",
  "alert": "HighCPUUsage",
  "severity": "critical",
  "service": "api-server",
  "environment": "production"
}
```

The receiving service can process the event and execute an appropriate workflow.

# 🗁 Alert Lifecycle

### 🖆 Pending

A condition has become true, but its configured waiting duration has not yet elapsed.

For example, a CPU alert requiring five minutes of sustained high usage may remain pending while the condition is evaluated.

### 🖆 Firing

The alert condition has satisfied its configured evaluation requirements.

The monitoring system marks the alert as firing and sends it to the alert management and notification pipeline.

### 🖆 Resolved

The condition is no longer active.

The monitoring system marks the alert as resolved, and the notification system may send a recovery notification.

### 🖆 Silenced

A silence suppresses notifications for matching alerts during a specified period.

Silences are useful for planned maintenance or known conditions being actively handled.

A silence does not necessarily stop alert rule evaluation or remove the underlying problem.

### 🖆 Acknowledged

Acknowledgment indicates that someone has accepted responsibility for investigating an incident.

This is commonly managed by incident management or paging systems rather than being a universal alert state.

Acknowledgment should not automatically be treated as resolution.

# 🗁 Alert Grouping and Noise Reduction

### 🖆 Alert Grouping

When multiple alerts occur together, grouping combines related notifications into a single notification.

For example, a network outage may cause alerts from several dependent services.

Instead of sending dozens of independent notifications, an alert manager can group them by relevant labels.

Example:

```text
Group:
environment=production
cluster=main-cluster

Alerts:
- API Unavailable
- Payment Service Unavailable
- Inventory Service Unavailable
- Authentication Service Unavailable
```

Grouping helps engineers understand that several symptoms may belong to one incident.

### 🖆 Deduplication

Deduplication prevents repeated notifications for the same alert condition.

For example, a CPU alert may remain active across multiple evaluation cycles. Deduplication avoids sending a completely new notification every time the same condition is evaluated.

### 🖆 Inhibition

Inhibition suppresses certain alerts when another higher-level alert is active.

For example:

```text
Primary Alert:
Database Unavailable

Related Alerts:
- Application Database Timeout
- Payment Database Failure
- Reporting Database Failure
```

When the primary database outage is active, dependent alerts may be inhibited to reduce noise.

### 🖆 Alert Silencing

A silence suppresses matching notifications temporarily.

Common uses include:

* Planned infrastructure maintenance.
* Scheduled deployments.
* Known issues under investigation.
* Temporary notification suppression during testing.

Silences should have appropriate expiration times and clear ownership.

### 🖆 Alert Fatigue

Alert fatigue occurs when engineers receive too many notifications, especially alerts that are repetitive, irrelevant, or non-actionable.

Consequences include:

* Important alerts being overlooked.
* Delayed incident response.
* Reduced confidence in monitoring.
* Unnecessary operational workload.
* Increased risk of missed outages.

Reduce alert fatigue by:

* Removing alerts without meaningful actions.
* Using appropriate thresholds.
* Applying duration requirements.
* Grouping related notifications.
* Deduplicating repeated alerts.
* Routing alerts to responsible teams.
* Reviewing noisy rules regularly.

# 🗁 Prometheus Alerting

### 🖆 Prometheus Alerting Rules

Prometheus evaluates alerting rules against time-series data.

Example alerting rule:

```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: HighCPUUsage
        expr: cpu_usage_percent > 90
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High CPU usage detected
          description: CPU usage has remained above 90% for five minutes.
```

Important fields:

* `alert`: Name of the alert.
* `expr`: PromQL expression evaluated by Prometheus.
* `for`: Required duration before the alert fires.
* `labels`: Classification and routing metadata.
* `annotations`: Human-readable descriptions.

The metric in this example is illustrative. Its availability depends on the configured exporter and metric instrumentation.

### 🖆 Alertmanager

Prometheus Alertmanager manages alerts generated by Prometheus.

Its capabilities include:

* Grouping.
* Deduplication.
* Inhibition.
* Silencing.
* Notification routing.
* Integration with notification receivers.

A typical architecture looks like this:

```mermaid
flowchart TD
    A[Application and Exporters] --> B[Prometheus]
    B --> C[Alert Rule Evaluation]
    C --> D[Alertmanager]
    D --> E{Routing Rules}
    E --> F[Email]
    E --> G[Chat]
    E --> H[Pager]
```

### 🖆 Example Alertmanager Configuration

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: default-team
  group_by:
    - alertname
    - service
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

  routes:
    - matchers:
        - severity="critical"
      receiver: on-call-team

receivers:
  - name: default-team

  - name: on-call-team
```

This configuration defines:

* A default notification receiver.
* Grouping by alert name and service.
* Initial grouping delay.
* Notification group intervals.
* Repeated notification intervals.
* Separate routing for critical alerts.

The receiver names must be configured with actual notification integrations before the configuration can deliver notifications.

# 🗁 Alerting Best Practices

### 🖆 Alert on User Impact

Prioritize conditions that represent service degradation or failure.

Resource alerts are useful, but they should be connected to meaningful operational risks whenever possible.

### 🖆 Use Appropriate Thresholds

Thresholds should be based on:

* Historical behavior.
* Capacity planning.
* Service-level objectives.
* Expected traffic patterns.
* Operational experience.

Avoid selecting arbitrary thresholds without understanding the system.

### 🖆 Include Runbooks

A runbook should explain how to investigate and resolve a particular alert.

A useful runbook contains:

* Symptoms.
* Potential causes.
* Diagnostic commands.
* Relevant dashboards.
* Resolution procedures.
* Escalation contacts.

### 🖆 Define Alert Ownership

Every actionable alert should have a responsible team or operational owner.

Unowned alerts often remain unresolved because nobody knows who should respond.

### 🖆 Test Alert Rules

Test alert rules before depending on them in production.

Verify:

* The condition evaluates correctly.
* The alert fires at the expected time.
* Notifications reach the correct destination.
* Recovery notifications work.
* Silences and grouping behave as expected.

### 🖆 Review Alert Quality

Periodically review:

* Number of alerts generated.
* False-positive rate.
* Missed incidents.
* Average acknowledgment time.
* Average resolution time.
* Repeated notifications.
* Alerts without documented actions.

Use these observations to improve alert quality.

# 🗁 Practical Alerting Checklist

### 🖆 Alert Configuration

* [ ] Critical services have appropriate alerts.
* [ ] User-facing availability is monitored.
* [ ] Error rates and latency are evaluated.
* [ ] Infrastructure capacity is monitored.
* [ ] Duration requirements prevent transient alerts.
* [ ] Severity levels are consistent.
* [ ] Alert ownership is defined.

### 🖆 Notification Configuration

* [ ] Critical alerts reach the on-call team.
* [ ] Warning alerts reach the responsible team.
* [ ] Notification routing is tested.
* [ ] Escalation procedures are defined.
* [ ] Recovery notifications are enabled where appropriate.
* [ ] Duplicate notifications are controlled.

### 🖆 Operational Management

* [ ] Runbooks exist for important alerts.
* [ ] Planned maintenance uses appropriate silences.
* [ ] Alert noise is reviewed regularly.
* [ ] Alert rules are tested after changes.
* [ ] Alertmanager or equivalent infrastructure is monitored.
* [ ] Incident acknowledgment and resolution are tracked.

# 🗁 Key Takeaways

* Alerting evaluates telemetry against predefined conditions.
* Alert rules define when a notification should be generated.
* Duration-based conditions help prevent transient noise.
* Severity and priority describe different aspects of incident handling.
* Actionable alerts should include context, ownership, and investigation guidance.
* Alert managers provide grouping, deduplication, inhibition, and silencing.
* Alert fatigue reduces the effectiveness of incident response.
* Prometheus and Alertmanager provide a common open-source alerting architecture.
* Every critical alert should have a clear response procedure.
* Alert quality should be continuously reviewed and improved.

# 🗁 Further Learning

* [Prometheus Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
* [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
* [Alertmanager Configuration](https://prometheus.io/docs/alerting/latest/configuration/)
* [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
* [Grafana Alerting Documentation](https://grafana.com/docs/grafana/latest/alerting/)
