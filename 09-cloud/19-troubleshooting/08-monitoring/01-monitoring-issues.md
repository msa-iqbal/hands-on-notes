# Cloud Monitoring Issues

Cloud monitoring provides visibility into the availability, performance, health, and behavior of cloud infrastructure, applications, and services.

Monitoring problems can make it difficult to identify production incidents, diagnose performance degradation, detect resource exhaustion, and respond to service failures.

A cloud environment may be operating normally while its monitoring system silently fails to collect metrics, ingest logs, evaluate alerts, or deliver notifications.

This document explains how to troubleshoot cloud monitoring failures, including missing metrics, unavailable logs, incorrect dashboards, alerting problems, telemetry collection failures, distributed tracing issues, and monitoring service integrations.

# 🗁 Understanding Cloud Monitoring Problems

### 🖆 Common Monitoring Failure Categories

| Category | Symptoms | Possible causes |
|---|---|---|
| Missing metrics | Metrics are unavailable | Agent failure or collection configuration |
| Missing logs | Application logs are absent | Logging permissions or ingestion failure |
| Incorrect dashboards | Displayed values are inaccurate | Wrong query or metric dimensions |
| Alert failures | Expected alerts are not triggered | Incorrect conditions or evaluation settings |
| Notification failures | Alerts occur but no notification arrives | Delivery integration failure |
| Delayed telemetry | Monitoring data arrives late | Network, ingestion, or processing delays |
| High monitoring costs | Unexpected monitoring charges | Excessive data volume or retention |
| Missing traces | Distributed requests cannot be followed | Instrumentation or propagation failure |
| Agent problems | Host metrics are unavailable | Agent stopped or misconfigured |
| Retention problems | Historical data disappears | Retention configuration or storage limits |

### 🖆 Monitoring Architecture

A typical cloud monitoring architecture contains several components.

```mermaid
flowchart TD
    A["Applications and Infrastructure"] --> B["Telemetry Collection"]
    B --> C["Metrics"]
    B --> D["Logs"]
    B --> E["Traces"]
    C --> F["Monitoring Platform"]
    D --> F
    E --> F
    F --> G["Dashboards"]
    F --> H["Alert Evaluation"]
    H --> I["Notification Channels"]
    I --> J["Operations Team"]
```

### 🖆 Monitoring Troubleshooting Workflow

```mermaid
flowchart TD
    A["Monitoring Problem Detected"] --> B["Identify Affected Resource"]
    B --> C["Verify Telemetry Generation"]
    C --> D["Check Collection Agent"]
    D --> E["Inspect Permissions and Network"]
    E --> F["Verify Ingestion"]
    F --> G["Validate Queries and Dashboards"]
    G --> H["Inspect Alert Evaluation"]
    H --> I["Test Notification Delivery"]
    I --> J{"Monitoring Restored?"}
    J -->|Yes| K["Document Root Cause"]
    J -->|No| C
```

# 🗁 Missing Metrics Problems

### 🖆 Understanding Missing Metrics

Metrics are numerical measurements used to evaluate resource and application behavior.

Examples include:

* CPU utilization.
* Memory utilization.
* Disk usage.
* Network throughput.
* Request count.
* Error rate.
* Request latency.
* Database connections.
* Queue depth.
* Function invocation count.

Missing metrics may result from failed collection, incorrect configuration, unsupported metric dimensions, delayed ingestion, or insufficient permissions.

### 🖆 Common Causes

| Cause | Description |
|---|---|
| Agent stopped | Monitoring agent is not running |
| Incorrect configuration | Collection settings are invalid |
| Missing permissions | Agent cannot publish telemetry |
| Network restrictions | Telemetry endpoint is unreachable |
| Wrong namespace | Metrics are published under another namespace |
| Incorrect dimensions | Dashboard queries target the wrong resource |
| Unsupported metric | Resource does not expose the expected measurement |
| Collection interval | Metric has not reached its next collection cycle |

### 🖆 Linux Host Metric Investigation

Check CPU and memory:

```bash
top
```

Check memory:

```bash
free -h
```

Check disk utilization:

```bash
df -h
```

Check disk I/O:

```bash
iostat -xz 1 5
```

Check network interfaces:

```bash
ip -s link
```

These commands validate operating-system measurements. Compare their output with cloud monitoring metrics to determine whether the problem exists at the host or telemetry collection layer.

### 🖆 AWS CloudWatch Metric Investigation

List available metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/EC2
```

Retrieve CPU utilization:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --start-time 2026-12-01T00:00:00Z \
  --end-time 2026-12-01T01:00:00Z \
  --period 300 \
  --statistics Average
```

Use a time range appropriate to the investigation.

### 🖆 Diagnose Custom Metric Problems

Check:

* Metric namespace.
* Metric name.
* Dimensions.
* Unit.
* Timestamp.
* Collection interval.
* Publishing permissions.
* Ingestion errors.

For AWS CloudWatch, inspect custom metric publication:

```bash
aws cloudwatch put-metric-data \
  --namespace ApplicationMetrics \
  --metric-name RequestCount \
  --value 100 \
  --unit Count
```

Verify that the metric appears in the expected namespace and that dashboards use matching dimensions.

# 🗁 Monitoring Agent Problems

### 🖆 Understanding Monitoring Agents

Monitoring agents collect system-level and application-level telemetry from workloads.

They may collect:

* CPU and memory measurements.
* Disk and filesystem statistics.
* Process information.
* Application logs.
* Custom metrics.
* Security telemetry.

Examples include:

* Amazon CloudWatch Agent.
* Azure Monitor Agent.
* Google Cloud Ops Agent.
* Prometheus exporters.
* OpenTelemetry Collector.

### 🖆 Check Agent Status

For Linux systems using systemd:

```bash
systemctl status amazon-cloudwatch-agent
```

For Azure Monitor Agent, inspect the Azure VM extension and agent health through Azure Monitor.

For Google Cloud Ops Agent:

```bash
sudo systemctl status google-cloud-ops-agent
```

### 🖆 Inspect Agent Logs

AWS CloudWatch Agent:

```bash
sudo tail -n 100 \
  /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

Google Cloud Ops Agent:

```bash
sudo journalctl \
  -u google-cloud-ops-agent \
  -n 100
```

Inspect:

* Authentication failures.
* Configuration parsing errors.
* Connection failures.
* Permission errors.
* Unsupported metrics.
* Resource utilization.
* Agent restart events.

### 🖆 Common Agent Problems

| Problem | Possible cause | Troubleshooting |
|---|---|---|
| Agent will not start | Invalid configuration | Validate configuration |
| Agent repeatedly restarts | Runtime or dependency failure | Inspect system logs |
| Metrics are missing | Collection plugin disabled | Review collection settings |
| Logs are missing | File path incorrect | Verify file discovery |
| Ingestion is delayed | Network or service issue | Inspect connectivity |
| High CPU usage | Excessive collection workload | Optimize collection intervals |

### 🖆 Agent Troubleshooting Procedure

1. Verify agent installation.
2. Check service status.
3. Inspect configuration files.
4. Review agent logs.
5. Verify execution permissions.
6. Test network connectivity.
7. Validate metric and log destinations.
8. Restart the agent after correcting configuration.
9. Confirm telemetry ingestion.

# 🗁 Missing Logs Problems

### 🖆 Understanding Log Collection

Cloud logging systems collect application, infrastructure, security, and platform events.

Common log sources include:

* Application logs.
* Operating-system logs.
* Web server logs.
* Database logs.
* API gateway logs.
* Authentication logs.
* Audit logs.
* Container logs.
* Serverless execution logs.

Missing logs may indicate a collection problem, ingestion failure, incorrect filtering, or access restrictions.

### 🖆 Linux Log Investigation

Inspect system logs:

```bash
sudo journalctl -n 100
```

Inspect a specific service:

```bash
sudo journalctl \
  -u nginx \
  -n 100
```

Inspect application log files:

```bash
sudo tail -f /var/log/application.log
```

Check log directory permissions:

```bash
ls -ld /var/log
```

Check disk capacity:

```bash
df -h
```

A full filesystem can prevent applications and agents from writing logs.

### 🖆 AWS CloudWatch Logs

List log groups:

```bash
aws logs describe-log-groups
```

List streams:

```bash
aws logs describe-log-streams \
  --log-group-name /aws/lambda/my-function
```

Read recent logs:

```bash
aws logs tail \
  /aws/lambda/my-function \
  --since 1h
```

### 🖆 Azure Log Investigation

Use Azure Monitor Logs and Log Analytics to inspect collected telemetry.

Example KQL query:

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| order by TimeGenerated desc
| take 100
```

Inspect application exceptions:

```kusto
AppExceptions
| where TimeGenerated > ago(1h)
| order by TimeGenerated desc
```

The available table names depend on the workspace schema and configured data sources.

### 🖆 Google Cloud Logging

Read recent logs:

```bash
gcloud logging read \
  'severity>=ERROR' \
  --limit=50 \
  --format=json
```

Filter by resource type:

```bash
gcloud logging read \
  'resource.type="gce_instance"' \
  --limit=50
```

### 🖆 Log Collection Troubleshooting Checklist

* Verify that the application generates logs.
* Confirm the expected log file or output stream.
* Check agent collection configuration.
* Verify log group or workspace destination.
* Check write and ingestion permissions.
* Inspect filtering rules.
* Verify retention settings.
* Check network connectivity.
* Confirm timestamps and timezone interpretation.

# 🗁 Dashboard Problems

### 🖆 Common Dashboard Issues

A monitoring dashboard may show incorrect or incomplete information because of:

* Invalid metric queries.
* Incorrect resource identifiers.
* Wrong time ranges.
* Incorrect aggregation.
* Missing metric dimensions.
* Timezone differences.
* Delayed data ingestion.
* Incorrect units.
* Incomplete dashboard permissions.

### 🖆 Validate Dashboard Queries

Check:

1. Metric namespace.
2. Metric name.
3. Resource identifier.
4. Dimensions.
5. Aggregation function.
6. Time interval.
7. Unit conversion.
8. Data source.
9. Query filters.

### 🖆 Aggregation Problems

Different aggregation methods produce different results.

| Aggregation | Meaning | Typical use |
|---|---|---|
| Average | Mean value | CPU utilization |
| Sum | Total value | Request count |
| Minimum | Lowest value | Minimum resource usage |
| Maximum | Highest value | Peak resource usage |
| Count | Number of observations | Event analysis |
| Percentile | Value below which a percentage of observations falls | Latency analysis |

For example, averaging request latency across all instances can hide a slow individual instance.

Use percentile metrics such as p95 and p99 when investigating user-facing latency.

### 🖆 Dashboard Troubleshooting

If a dashboard displays no data:

* Run the underlying metric query independently.
* Confirm the time range contains data.
* Verify the selected account or project.
* Check resource identifiers.
* Remove restrictive filters temporarily.
* Inspect dashboard permissions.
* Compare against source metrics.

If the underlying query returns correct data but the dashboard does not, investigate visualization configuration rather than telemetry collection.

# 🗁 Alerting Problems

### 🖆 Understanding Alert Failures

Monitoring alerts detect conditions that require investigation or action.

Examples:

* CPU utilization exceeds a threshold.
* Application error rate increases.
* Database connections approach capacity.
* Storage utilization reaches a critical level.
* Service availability decreases.
* Authentication failures increase.

An alerting problem can occur when the condition is not evaluated, the threshold is incorrect, or notifications are not delivered.

### 🖆 Common Alert Problems

| Problem | Possible cause |
|---|---|
| Alert never triggers | Incorrect condition |
| Alert triggers continuously | Threshold too sensitive |
| Alert triggers late | Evaluation interval too long |
| Alert repeatedly changes state | Unstable metric |
| Notification is missing | Delivery integration failure |
| Duplicate notifications | Multiple overlapping rules |
| Alert resolves incorrectly | Missing-data configuration |

### 🖆 Alert Evaluation

A typical alerting process:

```mermaid
flowchart TD
    A["Metric Published"] --> B["Monitoring Evaluation"]
    B --> C{"Threshold Breached?"}
    C -->|No| D["Remain Normal"]
    C -->|Yes| E["Evaluate Duration and Conditions"]
    E --> F{"Condition Confirmed?"}
    F -->|No| D
    F -->|Yes| G["Change Alert State"]
    G --> H["Execute Notification Action"]
    H --> I["Record Incident"]
```

### 🖆 AWS CloudWatch Alarm Investigation

List alarms:

```bash
aws cloudwatch describe-alarms
```

Inspect a specific alarm:

```bash
aws cloudwatch describe-alarms \
  --alarm-names HighCPUAlarm
```

Inspect alarm history:

```bash
aws cloudwatch describe-alarm-history \
  --alarm-name HighCPUAlarm \
  --history-item-type StateUpdate
```

Check:

* Metric namespace.
* Metric name.
* Dimensions.
* Threshold.
* Comparison operator.
* Evaluation periods.
* Datapoints to alarm.
* Missing-data treatment.
* Alarm actions.

### 🖆 Azure Alert Investigation

List metric alerts:

```bash
az monitor metrics alert list \
  --resource-group RESOURCE_GROUP \
  --output table
```

Inspect alert configuration and associated action groups.

Verify:

* Target resource.
* Metric condition.
* Aggregation.
* Evaluation frequency.
* Window size.
* Threshold.
* Action group configuration.

### 🖆 Google Cloud Alert Investigation

Use Cloud Monitoring to inspect:

* Alert policies.
* Condition filters.
* Metric selection.
* Threshold configuration.
* Notification channels.
* Incident history.

List alert policies:

```bash
gcloud monitoring policies list \
  --project=PROJECT_ID
```

### 🖆 Alert Threshold Design

Thresholds should reflect actual service behavior and operational objectives.

Example:

| Metric | Example condition | Purpose |
|---|---|---|
| CPU utilization | Above 85% for 10 minutes | Resource pressure |
| Memory utilization | Above 90% for 5 minutes | Memory exhaustion risk |
| HTTP 5xx rate | Above 5% | Application errors |
| Disk utilization | Above 90% | Storage capacity risk |
| Request latency | p95 above 2 seconds | Performance degradation |
| Queue backlog | Above expected processing capacity | Consumer bottleneck |

These are illustrative thresholds. Production thresholds should be based on workload baselines and service-level objectives.

# 🗁 Notification Delivery Problems

### 🖆 Common Notification Failures

* Email notification is not received.
* SMS delivery fails.
* Webhook endpoint returns an error.
* Chat integration is unavailable.
* Notification subscription is unconfirmed.
* Notification destination is incorrect.
* Service integration lacks permission.
* Notification rate limits are exceeded.

### 🖆 Notification Troubleshooting

Check:

1. Alert state.
2. Notification action configuration.
3. Destination address.
4. Subscription confirmation.
5. Endpoint availability.
6. Authentication credentials.
7. Firewall restrictions.
8. Delivery logs.
9. Rate limits.
10. Retry configuration.

### 🖆 AWS SNS Subscription Investigation

List subscriptions:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn TOPIC_ARN
```

Inspect topic subscriptions:

```bash
aws sns list-subscriptions
```

Verify that the intended endpoint has confirmed its subscription and that the topic policy allows publishing.

### 🖆 Webhook Troubleshooting

Test an HTTP endpoint:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"event":"monitoring-test"}' \
  https://example.com/webhook
```

Check:

* HTTP response status.
* Endpoint response time.
* Authentication.
* TLS certificate.
* Request body format.
* Rate limiting.
* Server-side logs.

A successful HTTP response confirms endpoint reachability, but it does not necessarily confirm that the receiving application processed the notification correctly.

# 🗁 Distributed Tracing Problems

### 🖆 Understanding Distributed Tracing

Distributed tracing follows a request as it moves through multiple services.

A typical application request may pass through:

* API gateway.
* Application service.
* Authentication service.
* Database.
* Message queue.
* Background worker.
* External API.

Tracing helps identify where latency or errors occur.

### 🖆 Common Tracing Problems

| Problem | Possible cause |
|---|---|
| Missing spans | Instrumentation is incomplete |
| Broken trace | Context propagation failure |
| Separate traces for one request | Correlation identifiers are not propagated |
| Missing service | Service instrumentation is disabled |
| High trace latency | Exporter or collector bottleneck |
| Missing attributes | Incorrect instrumentation configuration |
| Sampling gaps | Sampling policy excludes requests |

### 🖆 Trace Context Propagation

Distributed systems commonly use W3C Trace Context headers:

```text
traceparent: 00-<trace-id>-<parent-id>-01
```

Applications must propagate trace context between services to maintain a connected trace.

### 🖆 OpenTelemetry Troubleshooting

Inspect the collector:

```bash
otelcol --version
```

If the collector runs as a service:

```bash
sudo systemctl status otel-collector
```

Inspect its logs:

```bash
sudo journalctl \
  -u otel-collector \
  -n 100
```

Review:

* Receiver configuration.
* Processor configuration.
* Exporter configuration.
* Endpoint availability.
* Authentication.
* Sampling.
* Context propagation.
* Collector resource utilization.

### 🖆 Distributed Trace Analysis

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Gateway
    participant S as Application Service
    participant D as Database
    participant Q as Queue
    C->>A: Request with Trace Context
    A->>S: Forward Trace Context
    S->>D: Database Query
    D-->>S: Query Result
    S->>Q: Publish Event
    Q-->>S: Publish Acknowledgement
    S-->>A: Response
    A-->>C: HTTP Response
```

# 🗁 Monitoring Data Ingestion Problems

### 🖆 Common Ingestion Failures

Monitoring data may be generated successfully but fail to reach the monitoring platform.

Possible causes include:

* Network connectivity problems.
* Invalid credentials.
* Incorrect endpoint configuration.
* Service quotas.
* API throttling.
* Unsupported payload formats.
* Excessive ingestion volume.
* Collector buffer exhaustion.

### 🖆 Investigate Ingestion

Check:

* Source telemetry generation.
* Collector logs.
* Exporter errors.
* API response codes.
* Authentication.
* Network connectivity.
* Ingestion quotas.
* Data format.
* Retry and buffering behavior.

### 🖆 Common HTTP Errors

| Status | Meaning | Monitoring investigation |
|---|---|---|
| 400 | Invalid request | Inspect payload and metric format |
| 401 | Unauthorized | Verify credentials |
| 403 | Forbidden | Check ingestion permissions |
| 404 | Endpoint not found | Verify endpoint URL |
| 408 | Request timeout | Inspect network and service latency |
| 429 | Rate limited | Reduce ingestion pressure |
| 500 | Internal server error | Inspect service status and retry behavior |
| 503 | Service unavailable | Check service health and retry policy |

### 🖆 Test Network Connectivity

```bash
curl -I https://monitoring.example.com
```

Inspect DNS:

```bash
nslookup monitoring.example.com
```

Inspect the route:

```bash
traceroute monitoring.example.com
```

The actual monitoring endpoint and required network path depend on the provider and service configuration.

# 🗁 Monitoring Cost and Retention Problems

### 🖆 Common Cost Problems

Monitoring expenses can increase because of:

* Excessive log ingestion.
* High-cardinality metrics.
* Short metric collection intervals.
* Unnecessary custom metrics.
* Long retention periods.
* Excessive distributed tracing.
* Duplicate log ingestion.
* Uncontrolled debug logging.

### 🖆 Diagnose High Monitoring Usage

Inspect:

* Daily log ingestion.
* Metrics count.
* Custom metric volume.
* Trace ingestion volume.
* Storage retention.
* Data export costs.
* Query and dashboard usage.

### 🖆 Reduce Monitoring Costs

* Remove unnecessary debug logs.
* Use appropriate collection intervals.
* Avoid high-cardinality metric labels.
* Filter irrelevant telemetry.
* Set retention according to operational requirements.
* Apply sampling to high-volume traces.
* Avoid collecting duplicate data.
* Monitor ingestion volume.

Do not remove audit or security telemetry merely to reduce costs. Retain data required for operational, legal, and security purposes.

# 🗁 Provider-Specific Monitoring Troubleshooting

### 🖆 AWS CloudWatch

Useful commands:

List metrics:

```bash
aws cloudwatch list-metrics
```

List alarms:

```bash
aws cloudwatch describe-alarms
```

Inspect alarm history:

```bash
aws cloudwatch describe-alarm-history \
  --alarm-name ALARM_NAME
```

List log groups:

```bash
aws logs describe-log-groups
```

Read recent logs:

```bash
aws logs tail LOG_GROUP_NAME \
  --since 1h
```

Inspect CloudWatch Agent service:

```bash
sudo systemctl status amazon-cloudwatch-agent
```

### 🖆 Azure Monitor

Useful commands:

List metric alerts:

```bash
az monitor metrics alert list \
  --resource-group RESOURCE_GROUP
```

List action groups:

```bash
az monitor action-group list \
  --resource-group RESOURCE_GROUP
```

Inspect Activity Logs:

```bash
az monitor activity-log list \
  --max-events 50
```

Azure Monitor investigation may also require reviewing:

* Log Analytics workspaces.
* Application Insights.
* Diagnostic settings.
* Data collection rules.
* Azure Monitor Agent.
* Managed identity permissions.

### 🖆 Google Cloud Monitoring

List alert policies:

```bash
gcloud monitoring policies list \
  --project=PROJECT_ID
```

Read recent logs:

```bash
gcloud logging read \
  'severity>=WARNING' \
  --limit=50
```

Inspect VM monitoring agent:

```bash
sudo systemctl status google-cloud-ops-agent
```

Review:

* Monitoring metric descriptors.
* Alert policies.
* Notification channels.
* Uptime checks.
* Dashboard queries.
* Cloud Logging sinks.
* Ops Agent configuration.

# 🗁 Monitoring Incident Response

### 🖆 Monitoring Outage Response

When the monitoring system itself fails, operational teams may lose visibility into infrastructure and application health.

Recommended procedure:

1. Identify the affected monitoring service.
2. Determine which resources have lost telemetry.
3. Check whether application and infrastructure services remain operational.
4. Inspect collection agents.
5. Verify ingestion endpoints.
6. Check provider service health.
7. Restore monitoring collection.
8. Validate dashboards and alerts.
9. Review telemetry gaps.
10. Document the monitoring outage.

### 🖆 Monitoring Recovery Priorities

| Priority | Recovery task |
|---|---|
| Critical | Restore essential infrastructure and security telemetry |
| High | Restore production application metrics and logs |
| High | Restore critical alerts and notifications |
| Medium | Restore dashboards and reporting |
| Medium | Recover historical telemetry where available |
| Low | Optimize nonessential monitoring features |

### 🖆 Independent Health Checks

Critical systems should have independent health checks where appropriate.

For example, an external uptime check can detect an application outage even when the application's internal monitoring agent is unavailable.

# 🗁 Monitoring Best Practices

### 🖆 Metrics

* Monitor resource utilization.
* Track application performance.
* Establish workload baselines.
* Use meaningful metric dimensions.
* Monitor service-level indicators.
* Avoid excessive metric cardinality.

### 🖆 Logs

* Use structured logging.
* Centralize important logs.
* Include correlation identifiers.
* Configure retention.
* Protect sensitive information.
* Monitor ingestion failures.

### 🖆 Alerts

* Use actionable alert conditions.
* Avoid unnecessary notifications.
* Configure escalation procedures.
* Monitor notification delivery.
* Test alert policies.
* Define ownership for critical alerts.

### 🖆 Tracing

* Instrument important service boundaries.
* Propagate trace context.
* Monitor external dependencies.
* Configure appropriate sampling.
* Verify collector health.

### 🖆 Operational Readiness

* Document monitoring architecture.
* Monitor monitoring agents.
* Maintain backup alert channels.
* Test incident response procedures.
* Review monitoring costs.
* Validate telemetry after deployments.

# 🗁 Practical Labs

### 🖆 Lab: Diagnose Missing VM Metrics

Objective: Identify why a virtual machine's metrics are not appearing in the monitoring platform.

Tasks:

1. Deploy a test virtual machine.
2. Inspect native cloud metrics.
3. Install or verify the monitoring agent.
4. Stop the agent in the test environment.
5. Observe missing guest-level metrics.
6. Inspect agent logs.
7. Restart the agent.
8. Verify metric collection.

Expected result: You can distinguish between provider-native metrics and guest-level metrics collected by an agent.

### 🖆 Lab: Troubleshoot Missing Application Logs

Objective: Identify a log ingestion problem.

Tasks:

1. Configure an application to generate logs.
2. Configure a log collector.
3. Introduce an incorrect log file path.
4. Inspect collector logs.
5. Correct the collection configuration.
6. Verify the destination log group or workspace.
7. Confirm new log events are available.

Expected result: Application logs are successfully collected and searchable.

### 🖆 Lab: Diagnose an Alert That Does Not Trigger

Objective: Identify an incorrect monitoring alert configuration.

Tasks:

1. Create a metric alert.
2. Configure an incorrect metric dimension.
3. Generate test metric values.
4. Inspect alert evaluation.
5. Correct the metric filter.
6. Generate values above the threshold.
7. Verify the alert changes state.
8. Confirm notification delivery.

Expected result: The alert correctly detects the intended metric condition.

### 🖆 Lab: Investigate a Webhook Notification Failure

Objective: Troubleshoot alert notification delivery.

Tasks:

1. Create a test webhook endpoint.
2. Connect it to a monitoring notification channel.
3. Configure an incorrect endpoint path.
4. Trigger a test alert.
5. Inspect delivery errors.
6. Correct the endpoint configuration.
7. Trigger another alert.
8. Verify the receiving application processes the notification.

Expected result: Alert notifications reach the intended webhook and are processed successfully.

### 🖆 Lab: Troubleshoot Distributed Tracing

Objective: Identify broken trace context propagation.

Tasks:

1. Create a small application with two services.
2. Enable OpenTelemetry instrumentation.
3. Generate a request across both services.
4. Inspect the resulting trace.
5. Introduce a missing context propagation step.
6. Observe the disconnected trace.
7. Restore context propagation.
8. Verify the complete trace.

Expected result: Requests can be followed across service boundaries using distributed tracing.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between metrics, logs, and traces?
2. Why can a monitoring agent fail to publish metrics?
3. How can insufficient permissions affect telemetry collection?
4. What causes missing application logs?
5. Why might a dashboard display incorrect values?
6. What is metric cardinality?
7. What is the purpose of an alert evaluation interval?
8. How can a notification channel fail even when an alert triggers?
9. What is distributed tracing?
10. Why is trace context propagation important?
11. How can an incorrect metric dimension cause missing dashboard data?
12. What is the purpose of monitoring data retention?
13. How can excessive debug logging increase monitoring costs?
14. Why should monitoring agents themselves be monitored?
15. What is the purpose of an independent uptime check?

### 🖆 Practical Challenge

A production monitoring dashboard shows missing application metrics, delayed logs, and several alerts that have stopped notifying the operations team.

Investigate the incident by:

1. Identifying affected applications and resources.
2. Verifying telemetry generation.
3. Inspecting monitoring agent health.
4. Checking network connectivity.
5. Reviewing ingestion permissions.
6. Investigating log collection delays.
7. Validating dashboard queries.
8. Inspecting alert conditions.
9. Testing notification channels.
10. Reviewing monitoring service health.
11. Restoring telemetry collection.
12. Validating alerts and dashboards.
13. Documenting the monitoring outage.

Expected outcome: A restored monitoring system with functioning telemetry collection, accurate dashboards, operational alerts, and verified notification delivery.
