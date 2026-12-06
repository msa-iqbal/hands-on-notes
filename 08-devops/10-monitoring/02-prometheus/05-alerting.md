# Prometheus Alerting

Prometheus alerting is the process of detecting important conditions in monitored systems and notifying responsible teams when those conditions occur.

Prometheus evaluates alerting rules against collected metrics. When a rule's expression matches its configured condition, Prometheus creates an alert.

Prometheus Alertmanager handles alert notifications, including grouping, routing, deduplication, silencing, and inhibition.

Alerting is an essential part of production monitoring because it helps teams identify failures, performance degradation, capacity problems, and abnormal application behavior.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How Prometheus alerting works.
* What alerting rules are.
* How to configure alert expressions.
* Alert states and pending durations.
* Labels and annotations.
* How Prometheus integrates with Alertmanager.
* Alert routing and notification receivers.
* Alert grouping, inhibition, and silencing.
* How to test and troubleshoot alerts.
* Best practices for production alerting.

# 🗁 Prometheus Alerting Architecture

### 🖆 How Alerting Works

Prometheus evaluates alerting rules at configured intervals.

When an expression produces matching results, Prometheus creates corresponding alert instances.

Alert notifications are then sent to Alertmanager.

Alertmanager processes those alerts and delivers notifications to configured destinations.

```mermaid
flowchart TD
    A[Application and Infrastructure] --> B[Prometheus Scraping]
    B --> C[Time-Series Database]
    C --> D[Alerting Rules]
    D --> E{Alert Condition Met?}
    E -->|No| F[Continue Monitoring]
    E -->|Yes| G[Create Alert]
    G --> H[Alertmanager]
    H --> I[Grouping and Routing]
    I --> J[Notification Receiver]
    J --> K[Email, Slack, Webhook]
```

### 🖆 Prometheus Responsibilities

Prometheus is responsible for:

* Collecting metrics.
* Evaluating alerting expressions.
* Determining alert states.
* Attaching labels and annotations.
* Sending alerts to Alertmanager.

### 🖆 Alertmanager Responsibilities

Alertmanager is responsible for:

* Grouping related alerts.
* Deduplicating repeated alerts.
* Routing alerts to receivers.
* Sending notifications.
* Managing silences.
* Applying inhibition rules.

Prometheus and Alertmanager work together, but they have separate responsibilities.

# 🗁 Alerting Rules

### 🖆 What Is an Alerting Rule?

An alerting rule defines a condition that Prometheus continuously evaluates.

When the expression returns one or more matching time series, Prometheus creates alert instances.

Example:

```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: "The target {{ $labels.instance }} has been unavailable for more than two minutes."
```

This rule detects unavailable targets.

Its components include:

| Field | Purpose |
|---|---|
| `alert` | Alert rule name |
| `expr` | PromQL expression |
| `for` | Required duration before firing |
| `labels` | Additional alert metadata |
| `annotations` | Human-readable alert information |

### 🖆 Alert Rule Files

Alerting rules are commonly stored in separate YAML files.

Example directory:

```text
/etc/prometheus/
├── prometheus.yml
└── rules/
    ├── infrastructure.yml
    ├── application.yml
    └── database.yml
```

Reference the rule files from `prometheus.yml`:

```yaml
rule_files:
  - "rules/*.yml"
```

Example complete configuration:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "rules/*.yml"

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090
```

Prometheus loads the referenced rule files and evaluates their rules according to the configured evaluation interval.

### 🖆 Rule Groups

Alerting rules are organized into groups.

Rules within a group are evaluated together at the group's evaluation interval.

Example:

```yaml
groups:
  - name: server-alerts
    interval: 30s
    rules:
      - alert: InstanceDown
        expr: up == 0

      - alert: HighCPUUsage
        expr: cpu_usage_percent > 90

  - name: application-alerts
    interval: 1m
    rules:
      - alert: HighHTTPErrorRate
        expr: http_error_rate > 5
```

Group configuration helps organize related rules and control evaluation frequency.

# 🗁 Alert States

### 🖆 Pending

An alert enters the pending state when its expression becomes active but the configured `for` duration has not yet elapsed.

Example:

```yaml
- alert: HighCPUUsage
  expr: cpu_usage_percent > 90
  for: 5m
```

If CPU usage remains above 90%, the alert stays pending for five minutes before becoming firing.

### 🖆 Firing

An alert becomes firing when its expression remains active for the configured `for` duration.

If the `for` field is omitted, an active alert can enter the firing state immediately after rule evaluation.

### 🖆 Inactive

An alert is inactive when its expression does not currently produce a matching result.

The normal lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: Expression matches
    Pending --> Firing: For duration elapsed
    Pending --> Inactive: Expression stops matching
    Firing --> Inactive: Expression stops matching
```

### 🖆 The `for` Duration

The `for` field prevents temporary fluctuations from immediately generating notifications.

Example:

```yaml
- alert: HighMemoryUsage
  expr: memory_usage_percent > 85
  for: 10m
```

The alert fires only if the condition remains active for ten minutes.

This helps reduce notifications caused by short-lived spikes.

### 🖆 The `keep_firing_for` Duration

Prometheus also supports `keep_firing_for`.

It specifies how long an alert remains firing after its expression stops matching.

Example:

```yaml
- alert: InstanceDown
  expr: up == 0
  for: 2m
  keep_firing_for: 5m
```

This can help prevent rapid alert resolution and reactivation when a condition briefly disappears.

# 🗁 Alert Labels and Annotations

### 🖆 Labels

Labels provide structured metadata for alerts.

They can be used for:

* Routing.
* Filtering.
* Grouping.
* Prioritization.
* Identifying affected services.

Example:

```yaml
labels:
  severity: critical
  team: infrastructure
  environment: production
```

Common severity levels include:

| Severity | Meaning |
|---|---|
| `critical` | Immediate operational impact |
| `warning` | Potential or developing problem |
| `info` | Informational event |

These values are conventions rather than mandatory Prometheus categories.

### 🖆 Annotations

Annotations contain descriptive information intended for people receiving notifications.

Example:

```yaml
annotations:
  summary: "High CPU usage on {{ $labels.instance }}"
  description: "CPU utilization has exceeded 90% for five minutes."
  runbook_url: "https://docs.example.com/runbooks/high-cpu"
```

Prometheus supports template expressions in alert labels and annotations.

Common template variables include:

* `$labels`: Labels associated with the alert.
* `$value`: The evaluated expression value.
* `$externalLabels`: External labels configured in Prometheus.

Example:

```yaml
annotations:
  summary: "High memory usage on {{ $labels.instance }}"
  description: "Current memory usage is {{ $value }} percent."
```

Labels should contain stable identification and routing metadata. Annotations should contain descriptive information.

# 🗁 Common Alerting Rules

### 🖆 Instance Down

Detect targets that cannot be scraped:

```yaml
groups:
  - name: availability
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: "Prometheus cannot successfully scrape this target."
```

### 🖆 High CPU Usage

Assuming `cpu_usage_percent` is an application or exporter metric:

```yaml
- alert: HighCPUUsage
  expr: cpu_usage_percent > 90
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "High CPU usage on {{ $labels.instance }}"
```

Metric names depend on the exporter and instrumentation being used.

### 🖆 High Memory Usage

```yaml
- alert: HighMemoryUsage
  expr: memory_usage_percent > 90
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "High memory usage on {{ $labels.instance }}"
```

### 🖆 High Disk Usage

For Node Exporter, a filesystem utilization expression can be written as:

```yaml
- alert: HighDiskUsage
  expr: |
    (
      1 -
      node_filesystem_avail_bytes{
        fstype!~"tmpfs|overlay"
      }
      /
      node_filesystem_size_bytes{
        fstype!~"tmpfs|overlay"
      }
    ) * 100 > 85
  for: 10m
  labels:
    severity: warning
  annotations:
    summary: "High disk usage on {{ $labels.instance }}"
    description: "Filesystem {{ $labels.mountpoint }} is more than 85% full."
```

Production rules should also exclude filesystems that are not relevant to capacity monitoring.

### 🖆 High HTTP Error Rate

Assuming the application exposes `http_requests_total` with a `status` label:

```yaml
- alert: HighHTTPErrorRate
  expr: |
    (
      sum(rate(http_requests_total{status=~"5.."}[5m]))
      /
      sum(rate(http_requests_total[5m]))
    ) * 100 > 5
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "HTTP 5xx error rate is above 5%"
```

A production expression should preserve relevant service or instance labels so alerts identify the affected application.

It should also handle zero traffic appropriately.

### 🖆 High Request Latency

Assuming the application exposes a histogram named `http_request_duration_seconds`:

```yaml
- alert: HighRequestLatency
  expr: |
    histogram_quantile(
      0.95,
      sum by (le, job) (
        rate(http_request_duration_seconds_bucket[5m])
      )
    ) > 1
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "95th percentile request latency is above one second"
```

This alert measures the 95th percentile request latency.

### 🖆 Prometheus Target Scrape Failure

```yaml
- alert: PrometheusScrapeFailure
  expr: scrape_samples_scraped == 0
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "No samples scraped from {{ $labels.instance }}"
```

This can identify targets that return no samples, although it should be evaluated against the behavior of the monitored exporter.

# 🗁 Alertmanager

### 🖆 What Is Alertmanager?

Alertmanager is a component of the Prometheus monitoring ecosystem that manages alert notifications.

Prometheus sends firing and resolved alerts to Alertmanager.

Alertmanager then processes them according to its configuration.

Its main capabilities include:

* Grouping.
* Deduplication.
* Routing.
* Inhibition.
* Silencing.
* Notification delivery.

### 🖆 Alertmanager Architecture

```mermaid
flowchart TD
    A[Prometheus] --> B[Alertmanager]
    B --> C[Deduplication]
    C --> D[Grouping]
    D --> E[Routing]
    E --> F[Receiver]
    F --> G[Email]
    F --> H[Slack]
    F --> I[Webhook]
    F --> J[PagerDuty]
```

### 🖆 Configuring Alertmanager in Prometheus

Prometheus can be configured to communicate with Alertmanager through its `alerting` section.

Example:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093
```

This configuration assumes Prometheus can resolve and reach the `alertmanager` service on port `9093`.

### 🖆 Alertmanager Configuration

Alertmanager uses a YAML configuration file.

Example:

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: default-receiver
  group_by:
    - alertname
    - cluster
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: default-receiver
```

This defines a default notification receiver and basic grouping behavior.

A receiver must be configured with an actual integration before notifications can be delivered.

# 🗁 Alert Routing

### 🖆 What Is Routing?

Routing determines where alerts are sent.

Alertmanager evaluates alert labels against a routing tree and selects the matching receiver.

Example:

```yaml
route:
  receiver: default-receiver
  routes:
    - matchers:
        - severity="critical"
      receiver: critical-receiver

    - matchers:
        - severity="warning"
      receiver: warning-receiver

receivers:
  - name: default-receiver

  - name: critical-receiver

  - name: warning-receiver
```

This configuration routes critical and warning alerts to different receivers.

### 🖆 Nested Routing

Routes can be nested to create more specific notification policies.

Example:

```yaml
route:
  receiver: default-receiver
  routes:
    - matchers:
        - team="infrastructure"
      receiver: infrastructure-receiver
      routes:
        - matchers:
            - severity="critical"
          receiver: infrastructure-critical

receivers:
  - name: default-receiver
  - name: infrastructure-receiver
  - name: infrastructure-critical
```

A nested route allows more specific routing decisions based on multiple labels.

### 🖆 Continue Behavior

By default, Alertmanager stops evaluating sibling routes after a matching child route is found.

The `continue: true` option allows evaluation to continue to subsequent sibling routes.

Example:

```yaml
routes:
  - matchers:
      - severity="critical"
    receiver: critical-receiver
    continue: true

  - matchers:
      - team="infrastructure"
    receiver: infrastructure-receiver
```

An alert matching both routes can be sent to both receivers.

# 🗁 Notification Receivers

### 🖆 Email Notifications

Alertmanager supports email notifications through SMTP.

Example:

```yaml
global:
  smtp_smarthost: "smtp.example.com:587"
  smtp_from: "alerts@example.com"
  smtp_auth_username: "alerts@example.com"
  smtp_auth_password_file: "/etc/alertmanager/secrets/smtp-password"

route:
  receiver: email-receiver

receivers:
  - name: email-receiver
    email_configs:
      - to: "operations@example.com"
        send_resolved: true
```

This configuration requires a reachable SMTP server and valid credentials.

### 🖆 Webhook Notifications

Webhooks allow Alertmanager to send alert information to an HTTP endpoint.

Example:

```yaml
route:
  receiver: webhook-receiver

receivers:
  - name: webhook-receiver
    webhook_configs:
      - url: "http://notification-service:8080/alerts"
        send_resolved: true
```

The receiving service must implement an endpoint that understands Alertmanager's webhook payload.

### 🖆 Slack Notifications

Alertmanager supports Slack integrations.

Example:

```yaml
route:
  receiver: slack-receiver

receivers:
  - name: slack-receiver
    slack_configs:
      - api_url_file: /etc/alertmanager/secrets/slack-webhook-url
        channel: "#monitoring-alerts"
        send_resolved: true
```

Store webhook credentials securely rather than embedding them in public configuration repositories.

### 🖆 PagerDuty Notifications

PagerDuty can be used for incident escalation and on-call notifications.

Example:

```yaml
receivers:
  - name: pagerduty-receiver
    pagerduty_configs:
      - routing_key_file: /etc/alertmanager/secrets/pagerduty-routing-key
        send_resolved: true
```

This requires a valid PagerDuty integration and routing key.

# 🗁 Alert Grouping

### 🖆 What Is Grouping?

Grouping combines related alerts into a single notification.

Without grouping, a failure affecting many instances can generate a large number of individual notifications.

Example:

```yaml
route:
  receiver: default-receiver
  group_by:
    - alertname
    - cluster
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
```

### 🖆 Group Wait

`group_wait` determines how long Alertmanager waits before sending the first notification for a new alert group.

This allows related alerts to arrive and be included in the initial notification.

### 🖆 Group Interval

`group_interval` determines how long Alertmanager waits before sending an updated notification for an existing group.

### 🖆 Repeat Interval

`repeat_interval` determines how long Alertmanager waits before repeating a notification for an alert group that remains active.

These intervals help balance timely notification delivery with notification volume.

# 🗁 Alert Inhibition

### 🖆 What Is Inhibition?

Inhibition suppresses certain notifications when another alert is already firing.

It is useful when a higher-level failure makes many lower-level alerts redundant.

Example:

```yaml
inhibit_rules:
  - source_matchers:
      - alertname="ClusterDown"

    target_matchers:
      - severity="warning"

    equal:
      - cluster
```

When `ClusterDown` is firing, warning alerts with the same `cluster` label are inhibited.

The alerts still exist; inhibition suppresses their notifications.

### 🖆 Source and Target Alerts

* Source alert: The alert that triggers inhibition.
* Target alert: The alert whose notifications are suppressed.
* Equal labels: Labels that must match between source and target alerts.

Careful inhibition rules reduce notification noise without hiding unrelated incidents.

# 🗁 Alert Silencing

### 🖆 What Is a Silence?

A silence temporarily prevents matching alerts from generating notifications.

Silences are useful during:

* Planned maintenance.
* Infrastructure upgrades.
* Scheduled deployments.
* Controlled testing.
* Temporary operational investigations.

A silence does not stop Prometheus from evaluating alert rules.

### 🖆 Creating a Silence

Alertmanager provides a web interface for creating silences.

Open:

```text
http://localhost:9093
```

A silence typically contains:

* Matchers.
* Start time.
* End time or duration.
* Creator information.
* A comment explaining the reason.

Example matcher:

```text
alertname="HighCPUUsage"
```

This silence matches alerts named `HighCPUUsage`.

### 🖆 Silence Best Practices

* Use narrow matchers.
* Set an explicit expiration.
* Provide a meaningful comment.
* Review active silences regularly.
* Avoid silencing broad alert categories unnecessarily.

# 🗁 Alert Validation and Testing

### 🖆 Validate Rule Files

Prometheus provides `promtool` for validating alerting rules.

```bash
promtool check rules /etc/prometheus/rules/infrastructure.yml
```

This checks rule syntax and reports validation errors.

### 🖆 Test Rule Expressions

PromQL expressions can be tested in the Prometheus expression browser.

Open:

```text
http://localhost:9090/graph
```

Example expression:

```promql
up == 0
```

Verify that the expression returns the expected time series before using it in an alert.

### 🖆 Test Alertmanager Configuration

Use:

```bash
amtool check-config /etc/alertmanager/alertmanager.yml
```

This validates the Alertmanager configuration.

### 🖆 Inspect Alert States

Open the Prometheus alerts page:

```text
http://localhost:9090/alerts
```

This page displays:

* Loaded alert rules.
* Current alert states.
* Pending alerts.
* Firing alerts.
* Alert labels.
* Alert annotations.

### 🖆 Inspect Alertmanager

Open:

```text
http://localhost:9093
```

The Alertmanager interface provides information about:

* Active alerts.
* Notification groups.
* Silences.
* Routing configuration.

### 🖆 Simulate an Alert

For practical testing, create a temporary rule with an expression that is known to match.

Example:

```yaml
groups:
  - name: test-alerts
    rules:
      - alert: TestAlert
        expr: vector(1)
        labels:
          severity: warning
        annotations:
          summary: "Prometheus alert testing"
```

The expression `vector(1)` always returns a value, so the alert becomes active when evaluated.

Remove the temporary rule after testing.

# 🗁 Troubleshooting Alerting

### 🖆 Alert Does Not Fire

Possible causes:

* The PromQL expression returns no results.
* The configured threshold is incorrect.
* The `for` duration has not elapsed.
* The rule file is not loaded.
* The evaluation interval delays the state transition.
* The relevant metric is missing.

Useful checks:

```bash
promtool check rules /etc/prometheus/rules/infrastructure.yml
```

Inspect the expression directly in the Prometheus interface.

### 🖆 Alert Remains Pending

Possible causes:

* The expression repeatedly stops matching.
* The configured `for` duration is too long.
* Metric values fluctuate around the threshold.
* The rule is evaluated less frequently than expected.

Check the metric history and evaluate whether the threshold and duration are appropriate.

### 🖆 Alert Fires but No Notification Arrives

Possible causes:

* Alertmanager is unreachable.
* Prometheus has incorrect Alertmanager configuration.
* Alertmanager routing does not match the alert labels.
* The receiver is misconfigured.
* Notification credentials are invalid.
* The destination service is unavailable.
* A silence or inhibition rule suppresses notifications.

Inspect both Prometheus and Alertmanager logs.

### 🖆 Duplicate Notifications

Possible causes:

* Multiple Alertmanager instances are not clustered correctly.
* Grouping labels are poorly designed.
* Repeated notifications are expected from `repeat_interval`.
* Multiple routes deliver the same alert.
* Multiple independent Prometheus servers send equivalent alerts.

Review grouping, routing, and Alertmanager high-availability configuration.

### 🖆 Excessive Notifications

Possible causes:

* Alert thresholds are too sensitive.
* Alerts lack appropriate `for` durations.
* Grouping is not configured effectively.
* Low-value conditions are treated as critical.
* Inhibition rules are missing.

Improve alert quality rather than simply suppressing notifications.

# 🗁 Production Alerting Best Practices

### 🖆 Alert on Symptoms

Prioritize alerts that indicate user-visible problems.

Examples:

* High HTTP error rates.
* Increased request latency.
* Failed service availability checks.
* Queue processing delays.
* Database connection failures.

Infrastructure metrics are valuable, but they should be connected to actual operational impact.

### 🖆 Use Meaningful Severity Levels

Establish consistent severity conventions.

Example:

| Severity | Response |
|---|---|
| Critical | Immediate investigation |
| Warning | Investigate during normal operations |
| Info | Record or review for awareness |

Define clear operational expectations for each severity level.

### 🖆 Avoid Alert Fatigue

Alert fatigue occurs when teams receive too many low-value or repetitive notifications.

Reduce it through:

* Meaningful thresholds.
* Appropriate `for` durations.
* Alert grouping.
* Inhibition.
* Actionable alerts.
* Regular rule reviews.

### 🖆 Include Runbook References

Every important alert should provide a useful troubleshooting reference.

Example:

```yaml
annotations:
  summary: "Database connections are exhausted"
  description: "The database connection pool has reached its configured limit."
  runbook_url: "https://docs.example.com/runbooks/database-connections"
```

A runbook should explain symptoms, investigation steps, likely causes, and remediation procedures.

### 🖆 Design Actionable Alerts

A good alert should answer:

* What happened?
* Which service or instance is affected?
* How severe is the issue?
* When did it start?
* What should the operator investigate?
* Where is the relevant runbook?

### 🖆 Monitor the Monitoring System

Prometheus and Alertmanager are themselves production services.

Monitor:

* Prometheus availability.
* Scrape failures.
* Rule evaluation failures.
* Rule evaluation duration.
* Alertmanager availability.
* Notification delivery failures.
* Monitoring storage capacity.

A monitoring system that fails silently cannot reliably report infrastructure problems.

# 🗁 Practical Alerting Project

### 🖆 Project Objective

Build a basic infrastructure alerting system using:

* Prometheus.
* Node Exporter.
* Alertmanager.
* Email or webhook notifications.

### 🖆 Prometheus Alert Rules

Create:

```text
/etc/prometheus/rules/infrastructure.yml
```

Add:

```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: "The target has failed Prometheus scraping for two minutes."

      - alert: HighScrapeDuration
        expr: scrape_duration_seconds > 5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Scrape duration is unusually high"
          description: "The scrape duration for {{ $labels.instance }} exceeds five seconds."
```

### 🖆 Prometheus Configuration

Configure rule loading and Alertmanager communication:

```yaml
rule_files:
  - "rules/*.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093
```

### 🖆 Alertmanager Configuration

Create a basic webhook configuration:

```yaml
route:
  receiver: default-webhook
  group_by:
    - alertname
    - instance
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: default-webhook
    webhook_configs:
      - url: "http://notification-service:8080/alerts"
        send_resolved: true
```

### 🖆 Testing Procedure

1. Start Prometheus, Node Exporter, and Alertmanager.
2. Verify that Prometheus can scrape Node Exporter.
3. Validate the alert rule file.
4. Confirm the rules are loaded.
5. Stop Node Exporter temporarily.
6. Wait for the alert's pending duration.
7. Verify that the alert becomes firing.
8. Confirm that Alertmanager receives the alert.
9. Verify that the webhook receives a notification.
10. Restart Node Exporter and verify alert resolution.

# 🗁 Key Takeaways

* Prometheus evaluates alerting rules using PromQL expressions.
* Alert rules can include thresholds, durations, labels, and annotations.
* Alert states include inactive, pending, and firing.
* The `for` field prevents alerts from firing on brief condition changes.
* Alertmanager handles grouping, routing, deduplication, inhibition, silencing, and notification delivery.
* Receivers define notification destinations such as email, Slack, PagerDuty, and webhooks.
* Rule and configuration validation helps prevent deployment errors.
* Production alerts should be meaningful, actionable, and tied to operational impact.
* Monitoring the monitoring infrastructure is essential for reliability.

# 🗁 Further Learning

* [Prometheus Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
* [Prometheus Alerting Overview](https://prometheus.io/docs/alerting/latest/overview/)
* [Alertmanager Configuration](https://prometheus.io/docs/alerting/latest/configuration/)
* [Alertmanager Documentation](https://prometheus.io/docs/alerting/latest/alertmanager/)
* [Prometheus Rule Unit Testing](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
* [Prometheus Tooling](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)
