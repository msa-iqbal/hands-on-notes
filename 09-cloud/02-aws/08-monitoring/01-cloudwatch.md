# Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and observability service that collects and analyzes metrics, logs, and events from AWS resources and applications.

It helps engineers understand system health, detect operational problems, investigate failures, and automate responses to infrastructure conditions.

CloudWatch is commonly used to monitor:

* EC2 instances and their CPU utilization.
* Application response times and error rates.
* RDS database performance.
* Lambda function invocations and errors.
* S3 storage metrics.
* Application logs.
* Infrastructure alarms.
* Distributed application behavior.

For example, an organization can create a CloudWatch alarm that detects high EC2 CPU utilization and sends a notification through Amazon SNS.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What Amazon CloudWatch is and why it is used.
* The major CloudWatch components.
* CloudWatch metrics, namespaces, dimensions, and statistics.
* CloudWatch dashboards and alarms.
* CloudWatch Logs and Logs Insights.
* Metric filters and custom metrics.
* CloudWatch agent installation and configuration.
* Event-driven automation with alarms.
* CloudWatch integration with AWS services.
* Monitoring best practices and troubleshooting.

# 🗁 What Is Amazon CloudWatch?

Amazon CloudWatch is a monitoring service that provides operational visibility into AWS infrastructure and applications.

It collects telemetry from AWS services, applications, and supported external sources.

CloudWatch helps answer questions such as:

* Is the application healthy?
* Is CPU utilization increasing?
* Are requests failing?
* Is database latency growing?
* Which application component is producing errors?
* When did a system failure begin?
* Is an automated response required?

CloudWatch provides several monitoring capabilities:

| Component | Purpose |
|---|---|
| Metrics | Numerical measurements over time |
| Logs | Application and system log collection |
| Alarms | Detect metric conditions |
| Dashboards | Visualize monitoring information |
| Logs Insights | Query and analyze log data |
| Metric filters | Extract metrics from log events |
| Anomaly detection | Identify unusual metric behavior |
| Synthetics | Monitor application endpoints and workflows |
| Container Insights | Monitor containerized workloads |
| Application Insights | Help monitor supported application workloads |

# 🗁 CloudWatch Architecture

CloudWatch receives telemetry from AWS services, applications, and monitoring agents.

```mermaid
flowchart TD
    A["AWS Resources"] --> B["CloudWatch Metrics"]
    C["Applications"] --> D["CloudWatch Logs"]
    E["CloudWatch Agent"] --> B
    E --> D
    B --> F["CloudWatch Alarms"]
    B --> G["CloudWatch Dashboards"]
    D --> H["Logs Insights"]
    D --> I["Metric Filters"]
    I --> B
    F --> J["Amazon SNS"]
    F --> K["Auto Scaling"]
    F --> L["EC2 Actions"]
    F --> M["Incident Automation"]
```

The architecture separates telemetry collection, analysis, visualization, and response.

# 🗁 CloudWatch Metrics

A metric is a time-ordered collection of numerical data points.

Metrics help measure the behavior and performance of infrastructure and applications.

Examples:

* CPU utilization.
* Network traffic.
* Disk operations.
* Request count.
* Error count.
* Application latency.
* Database connections.

A metric data point generally contains:

* Metric name.
* Namespace.
* Timestamp.
* Value.
* Unit.
* Dimensions.

Example metric:

```text
Namespace: AWS/EC2
MetricName: CPUUtilization
InstanceId: i-0123456789abcdef0
Timestamp: 2026-11-30T10:00:00Z
Value: 72.5
Unit: Percent
```

# 🗁 Metric Namespaces

A namespace is a container for CloudWatch metrics.

AWS services publish metrics under service-specific namespaces.

Examples:

| AWS service | Namespace |
|---|---|
| EC2 | `AWS/EC2` |
| RDS | `AWS/RDS` |
| Lambda | `AWS/Lambda` |
| S3 | `AWS/S3` |
| DynamoDB | `AWS/DynamoDB` |
| Application Load Balancer | `AWS/ApplicationELB` |
| API Gateway | `AWS/ApiGateway` |
| SQS | `AWS/SQS` |

Custom application metrics can use a custom namespace.

Example:

```text
Company/Production/API
```

Using meaningful namespaces helps organize metrics across applications and environments.

# 🗁 Metric Dimensions

Dimensions are name-value pairs that identify a metric's characteristics.

For example, EC2 CPU utilization can include an instance identifier:

```text
Namespace: AWS/EC2
MetricName: CPUUtilization
Dimension:
  InstanceId = i-0123456789abcdef0
```

A custom application metric might use:

```text
Namespace: Company/Production/API
MetricName: RequestCount
Dimensions:
  Application = CustomerAPI
  Environment = Production
  Region = ap-southeast-1
```

Dimensions help distinguish metrics belonging to different resources or application components.

CloudWatch treats different dimension combinations as separate metric identities.

# 🗁 CloudWatch Metric Statistics

Statistics summarize metric data over a specified period.

Common statistics include:

| Statistic | Description |
|---|---|
| Average | Arithmetic mean |
| Sum | Total of the values |
| Minimum | Smallest value |
| Maximum | Largest value |
| SampleCount | Number of samples |

For example, suppose an application reports the following response times:

```text
100 ms
150 ms
200 ms
250 ms
```

The statistics are:

```text
Average     = 175 ms
Minimum     = 100 ms
Maximum     = 250 ms
Sum         = 700 ms
SampleCount = 4
```

The correct statistic depends on the metric's meaning.

For example:

* CPU utilization is commonly monitored using Average or Maximum.
* Request counts are often monitored using Sum.
* Error counts are commonly monitored using Sum.
* Latency may require Average and percentile statistics.

# 🗁 Metric Resolution and Periods

A metric period determines the interval over which CloudWatch aggregates data points for visualization or alarm evaluation.

Standard-resolution metrics have a minimum resolution of one minute.

High-resolution custom metrics can be published at intervals as short as one second.

Common periods include:

```text
1 second
10 seconds
30 seconds
1 minute
5 minutes
15 minutes
1 hour
```

The selected period affects how frequently the metric is evaluated and displayed.

High-resolution metrics and alarms have different capabilities and pricing considerations from standard-resolution monitoring.

# 🗁 Default Metrics vs Custom Metrics

### 🖆 Default Metrics

AWS services automatically publish many metrics to CloudWatch.

For example, EC2 publishes metrics such as:

* CPUUtilization.
* NetworkIn.
* NetworkOut.
* NetworkPacketsIn.
* NetworkPacketsOut.
* StatusCheckFailed.

The available metrics depend on the service and resource.

Some operating-system-level metrics, such as memory utilization and filesystem usage, are not automatically available from basic EC2 monitoring and generally require the CloudWatch agent or another telemetry solution.

### 🖆 Custom Metrics

Custom metrics allow applications to publish their own measurements.

Examples:

* Number of successful payments.
* Active user sessions.
* Queue processing duration.
* Business transaction failures.
* Application-specific cache hit rates.

Publish a custom metric using AWS CLI:

```bash
aws cloudwatch put-metric-data \
  --namespace "Company/Production/API" \
  --metric-name RequestCount \
  --value 125 \
  --unit Count \
  --dimensions Application=CustomerAPI,Environment=Production
```

Retrieve metric information:

```bash
aws cloudwatch list-metrics \
  --namespace "Company/Production/API"
```

Custom metrics allow infrastructure monitoring to include application-level business measurements.

# 🗁 EC2 Monitoring

Amazon EC2 publishes performance metrics to CloudWatch.

Important EC2 metrics include:

| Metric | Description |
|---|---|
| CPUUtilization | Percentage of allocated CPU capacity used |
| NetworkIn | Incoming network bytes |
| NetworkOut | Outgoing network bytes |
| NetworkPacketsIn | Incoming network packets |
| NetworkPacketsOut | Outgoing network packets |
| StatusCheckFailed | Failed status checks |
| DiskReadOps | Disk read operations |
| DiskWriteOps | Disk write operations |

Basic EC2 monitoring generally publishes metrics at five-minute intervals. Detailed monitoring provides one-minute metric intervals.

The CloudWatch agent can collect additional operating-system metrics such as:

* Memory utilization.
* Filesystem utilization.
* Swap usage.
* Process metrics.
* Additional disk measurements.

Retrieve EC2 metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization
```

Retrieve statistics:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --statistics Average Maximum \
  --period 300 \
  --start-time 2026-11-30T08:00:00Z \
  --end-time 2026-11-30T10:00:00Z
```

The example uses a five-minute period and retrieves average and maximum CPU utilization.

# 🗁 CloudWatch Agent

The CloudWatch agent collects metrics, logs, and supported telemetry from EC2 instances and on-premises servers.

It is useful when default AWS service metrics are insufficient.

The agent can collect:

* Memory metrics.
* Disk and filesystem metrics.
* Swap metrics.
* CPU metrics.
* Log files.
* Windows performance counters.
* Supported application telemetry.

Typical architecture:

```mermaid
flowchart TD
    A["Linux or Windows Server"] --> B["CloudWatch Agent"]
    B --> C["Operating System Metrics"]
    B --> D["Application Log Files"]
    C --> E["CloudWatch Metrics"]
    D --> F["CloudWatch Logs"]
    E --> G["Dashboards and Alarms"]
    F --> H["Logs Insights"]
```

### 🖆 Installing the CloudWatch Agent

On supported Amazon Linux systems, the package can be installed using:

```bash
sudo yum install amazon-cloudwatch-agent
```

On supported Debian or Ubuntu systems, install the appropriate agent package for the operating system and architecture.

The CloudWatch agent is also available through AWS Systems Manager and other supported installation methods.

### 🖆 Creating an Agent Configuration

Example Linux configuration:

```json
{
  "agent": {
    "metrics_collection_interval": 60,
    "run_as_user": "root"
  },
  "metrics": {
    "namespace": "Company/EC2",
    "metrics_collected": {
      "cpu": {
        "measurement": [
          "usage_idle",
          "usage_user",
          "usage_system"
        ],
        "totalcpu": true
      },
      "mem": {
        "measurement": [
          "mem_used_percent"
        ]
      },
      "disk": {
        "measurement": [
          "used_percent"
        ],
        "resources": [
          "/"
        ]
      }
    }
  }
}
```

Save the configuration to:

```text
/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

The exact installation path and available measurements depend on the operating system and package configuration.

### 🖆 Starting the CloudWatch Agent

Use the agent control script:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json \
  -s
```

Check agent status:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a status
```

Inspect agent logs:

```bash
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

The EC2 instance needs appropriate IAM permissions to publish telemetry, commonly through an attached role with the required CloudWatch agent permissions.

# 🗁 CloudWatch Logs

CloudWatch Logs provides centralized log collection, storage, monitoring, and analysis.

Applications and infrastructure can send log events to CloudWatch Logs.

Examples:

* Application logs.
* Web server logs.
* Operating-system logs.
* Lambda execution logs.
* Container logs.
* Custom service logs.

CloudWatch Logs organizes data into log groups and log streams.

### 🖆 Log Groups

A log group is a logical container for log streams.

Example:

```text
/application/customer-api
/application/payment-service
/aws/lambda/order-processor
```

A log group can define:

* Retention settings.
* Encryption configuration.
* Access controls.
* Metric filters.
* Subscription filters.

### 🖆 Log Streams

A log stream is a sequence of log events from a particular source.

For example, each Lambda execution environment or application instance can produce a separate log stream.

```text
Log Group:
/application/customer-api

Log Streams:
  instance-01
  instance-02
  instance-03
```

### 🖆 Log Events

A log event contains a timestamp and message.

Example:

```text
2026-11-30T10:00:00Z INFO Application started
2026-11-30T10:01:00Z INFO Database connection established
2026-11-30T10:02:00Z ERROR Payment request failed
```

# 🗁 Creating CloudWatch Log Groups

Create a log group:

```bash
aws logs create-log-group \
  --log-group-name /application/customer-api
```

Create a log stream:

```bash
aws logs create-log-stream \
  --log-group-name /application/customer-api \
  --log-stream-name application-instance-01
```

List log groups:

```bash
aws logs describe-log-groups
```

List streams:

```bash
aws logs describe-log-streams \
  --log-group-name /application/customer-api
```

# 🗁 Publishing Log Events

Applications can publish log events through AWS APIs or supported logging integrations.

Example CLI command:

```bash
aws logs put-log-events \
  --log-group-name /application/customer-api \
  --log-stream-name application-instance-01 \
  --log-events \
  timestamp=1796032800000,message="Application started"
```

The timestamp must be supplied in Unix epoch milliseconds.

For production applications, use the AWS SDK, CloudWatch agent, or an appropriate logging integration instead of manually publishing individual events through the CLI.

# 🗁 Log Retention

CloudWatch Logs retention determines how long log events are retained before expiration.

Example:

```bash
aws logs put-retention-policy \
  --log-group-name /application/customer-api \
  --retention-in-days 30
```

Common retention choices include:

```text
1 day
7 days
14 days
30 days
60 days
90 days
180 days
365 days
```

CloudWatch Logs also supports other documented retention periods and indefinite retention.

Delete a log group:

```bash
aws logs delete-log-group \
  --log-group-name /application/customer-api
```

Retention policies are important for controlling storage costs and meeting operational or compliance requirements.

# 🗁 CloudWatch Logs Insights

CloudWatch Logs Insights provides a query language for searching and analyzing log data.

It is useful for investigating:

* Application errors.
* Request failures.
* Slow operations.
* API traffic.
* User activity.
* Infrastructure events.

Example: Find recent error messages.

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

Example: Count errors over time.

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() as errorCount by bin(5m)
```

Example: Identify frequently occurring error messages.

```sql
fields @message
| filter @message like /ERROR/
| stats count() as occurrences by @message
| sort occurrences desc
| limit 20
```

Example: Find slow requests in structured application logs.

```sql
fields @timestamp, requestPath, responseTime
| filter responseTime > 1000
| sort responseTime desc
| limit 50
```

The last query assumes that the log events contain the specified structured fields.

Logs Insights queries can help identify patterns that would be difficult to find by manually inspecting large log files.

# 🗁 Metric Filters

Metric filters extract numerical measurements from incoming log events and publish them as CloudWatch metrics.

For example, an application may produce:

```text
ERROR PaymentProcessingFailed
ERROR PaymentProcessingFailed
INFO PaymentCompleted
```

A metric filter can count matching error messages.

Create a metric filter:

```bash
aws logs put-metric-filter \
  --log-group-name /application/customer-api \
  --filter-name PaymentErrorCount \
  --filter-pattern '"PaymentProcessingFailed"' \
  --metric-transformations \
  metricName=PaymentErrors,metricNamespace=Company/Payments,metricValue=1
```

Each matching log event contributes one to the custom metric.

Metric filters are useful for converting application log patterns into measurable signals that can be used in dashboards and alarms.

# 🗁 CloudWatch Alarms

CloudWatch alarms monitor metrics and perform actions when defined conditions are met.

For example, an alarm can detect when EC2 CPU utilization remains above 80%.

CloudWatch alarm states include:

| State | Meaning |
|---|---|
| OK | Metric is not currently breaching the configured threshold |
| ALARM | Metric is breaching the configured threshold |
| INSUFFICIENT_DATA | Not enough data is available to evaluate the alarm |

An alarm can evaluate a metric using:

* Metric name.
* Namespace.
* Dimensions.
* Statistic.
* Period.
* Evaluation periods.
* Threshold.
* Comparison operator.
* Missing-data treatment.

### 🖆 Alarm Architecture

```mermaid
flowchart TD
    A["CloudWatch Metric"] --> B["Alarm Evaluation"]
    B --> C{"Threshold Breached?"}
    C -->|No| D["OK State"]
    C -->|Yes| E["ALARM State"]
    E --> F["Amazon SNS Notification"]
    E --> G["Auto Scaling Action"]
    E --> H["EC2 Action"]
```

### 🖆 Creating a CPU Alarm

Example:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name High-EC2-CPU \
  --alarm-description "Alert when EC2 CPU exceeds 80 percent" \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing
```

This alarm evaluates average CPU utilization over five-minute periods and requires two consecutive breaching evaluation periods before entering the alarm state, subject to the metric's available data and alarm evaluation rules.

### 🖆 Describing Alarms

```bash
aws cloudwatch describe-alarms
```

Describe one alarm:

```bash
aws cloudwatch describe-alarms \
  --alarm-names High-EC2-CPU
```

### 🖆 Deleting an Alarm

```bash
aws cloudwatch delete-alarms \
  --alarm-names High-EC2-CPU
```

# 🗁 Alarm Thresholds and Evaluation

An alarm can use different comparison operators.

Examples:

```text
GreaterThanThreshold
GreaterThanOrEqualToThreshold
LessThanThreshold
LessThanOrEqualToThreshold
```

Suppose an alarm is configured as follows:

```text
Metric: CPUUtilization
Statistic: Average
Period: 300 seconds
Threshold: 80
Evaluation Periods: 2
Comparison: GreaterThanThreshold
```

Conceptually:

```text
Period 1: 84%
Period 2: 87%

Result: ALARM
```

If the metric values do not breach the configured threshold, the alarm can return to the OK state.

Alarm behavior depends on evaluation periods, datapoints to alarm, missing-data treatment, and available metric data.

# 🗁 CloudWatch Composite Alarms

Composite alarms combine the states of multiple CloudWatch alarms using logical expressions.

For example, an application might be considered unhealthy only when both CPU utilization and application error rate are high.

```mermaid
flowchart TD
    A["High CPU Alarm"] --> C["Composite Alarm"]
    B["High Error Rate Alarm"] --> C
    C --> D{"Combined Condition Met?"}
    D -->|Yes| E["Notify Operations Team"]
    D -->|No| F["No Composite Alarm Action"]
```

Example expression:

```text
ALARM("High-EC2-CPU") AND ALARM("High-API-Errors")
```

Composite alarms help reduce alert noise by requiring multiple conditions to be satisfied.

# 🗁 CloudWatch Dashboards

CloudWatch dashboards provide a visual overview of infrastructure and application health.

A dashboard can display:

* Metric graphs.
* Alarm status.
* Text widgets.
* Log query results.
* Service performance information.

Example dashboard design:

```mermaid
flowchart TD
    A["Production Dashboard"] --> B["Infrastructure"]
    A --> C["Application"]
    A --> D["Database"]
    A --> E["Network"]
    B --> F["CPU and Memory"]
    C --> G["Request Rate and Errors"]
    D --> H["Connections and Latency"]
    E --> I["Network Throughput"]
```

Create a dashboard:

```bash
aws cloudwatch put-dashboard \
  --dashboard-name ProductionMonitoring \
  --dashboard-body file://dashboard.json
```

A simplified dashboard JSON:

```json
{
  "widgets": [
    {
      "type": "metric",
      "x": 0,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "metrics": [
          [
            "AWS/EC2",
            "CPUUtilization",
            "InstanceId",
            "i-0123456789abcdef0"
          ]
        ],
        "period": 300,
        "stat": "Average",
        "region": "ap-southeast-1",
        "title": "EC2 CPU Utilization"
      }
    }
  ]
}
```

List dashboards:

```bash
aws cloudwatch list-dashboards
```

Delete a dashboard:

```bash
aws cloudwatch delete-dashboards \
  --dashboard-names ProductionMonitoring
```

Dashboards are useful for operational monitoring, incident response, and management reporting.

# 🗁 CloudWatch Anomaly Detection

CloudWatch anomaly detection uses machine learning to model expected metric behavior.

Instead of relying only on a fixed threshold, anomaly detection creates a model of normal metric patterns and identifies unusual deviations.

For example, an application may experience higher traffic during normal business hours.

A fixed threshold might generate unnecessary alerts during these expected traffic peaks.

Anomaly detection can help account for recurring patterns.

Common use cases:

* Unusual CPU utilization.
* Unexpected request volume.
* Abnormal error rates.
* Unexpected network traffic.
* Unusual application behavior.

Anomaly detection is useful when normal metric behavior changes over time or follows recurring patterns.

# 🗁 CloudWatch Synthetics

CloudWatch Synthetics enables monitoring of application endpoints and user workflows through configurable canaries.

A canary periodically executes a script to test application behavior.

For example, a canary might:

1. Open a website.
2. Navigate to a login page.
3. Submit test credentials.
4. Verify that a dashboard loads.
5. Record execution results.

Typical architecture:

```mermaid
flowchart TD
    A["CloudWatch Synthetics Canary"] --> B["Execute Test Script"]
    B --> C["Application Endpoint"]
    C --> D["Validate Response"]
    D --> E["Publish Monitoring Results"]
    E --> F["CloudWatch Metrics and Alarms"]
```

Synthetics helps identify availability problems before users report them.

# 🗁 Container Insights

CloudWatch Container Insights provides monitoring information for supported container environments.

It can collect metrics and operational data for:

* Amazon ECS.
* Amazon EKS.
* Kubernetes workloads.
* Container instances.
* Containerized applications.

Depending on the environment and configuration, it can provide information about:

* CPU utilization.
* Memory utilization.
* Network activity.
* Container restarts.
* Pod health.
* Cluster resource utilization.

Container monitoring is especially useful for diagnosing resource pressure and workload failures in distributed systems.

# 🗁 CloudWatch Application Insights

CloudWatch Application Insights helps monitor supported applications and their underlying AWS resources.

It can help detect and diagnose issues involving application components and infrastructure dependencies.

Common monitoring targets include:

* Application servers.
* Databases.
* Load balancers.
* Supporting AWS resources.

It complements metrics and logs by helping correlate operational problems across application components.

# 🗁 CloudWatch and Amazon SNS

Amazon SNS can deliver notifications when CloudWatch alarms enter configured states.

Common notification destinations include:

* Email.
* SMS.
* HTTP or HTTPS endpoints.
* Supported application integrations.
* AWS service integrations.

Example architecture:

```mermaid
flowchart TD
    A["CloudWatch Alarm"] --> B["Amazon SNS Topic"]
    B --> C["Email Subscription"]
    B --> D["HTTP Endpoint"]
    B --> E["Incident Management Integration"]
```

Example alarm action:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name High-EC2-CPU \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-southeast-1:111122223333:OperationsAlerts
```

The SNS topic must exist, and the required permissions and subscriptions must be configured.

# 🗁 CloudWatch and Auto Scaling

CloudWatch alarms can trigger Amazon EC2 Auto Scaling policies.

For example, an application can increase its desired capacity when CPU utilization remains high.

```mermaid
flowchart TD
    A["Application Load Increases"] --> B["EC2 CPU Utilization Rises"]
    B --> C["CloudWatch Alarm"]
    C --> D["Auto Scaling Policy"]
    D --> E["Increase Desired Capacity"]
    E --> F["Launch Additional EC2 Instances"]
```

Scaling decisions should consider application behavior, instance startup time, cooldown or warmup configuration, and suitable scaling metrics.

CloudWatch alarms are one component of an Auto Scaling design, not a replacement for capacity planning.

# 🗁 CloudWatch Security

CloudWatch monitoring data can contain sensitive information, especially application logs.

Important security practices include:

* Use IAM policies to restrict access to monitoring data.
* Encrypt CloudWatch Logs data at rest.
* Use customer managed KMS keys when required by security policy.
* Avoid logging passwords, tokens, and secret keys.
* Configure retention according to organizational requirements.
* Restrict dashboard and alarm modification permissions.
* Monitor changes to monitoring configurations.
* Use secure transport when publishing telemetry.
* Apply least privilege to CloudWatch agents and applications.

CloudWatch Logs supports encryption using AWS-managed encryption by default and can be configured to use customer managed KMS keys.

# 🗁 Monitoring Best Practices

A production monitoring strategy should combine infrastructure, application, and business-level signals.

Recommended practices:

* Monitor service availability and application health.
* Track CPU, memory, disk, and network utilization.
* Monitor application error rates and latency.
* Collect structured application logs.
* Use meaningful metric namespaces and dimensions.
* Configure alarms for actionable conditions.
* Avoid excessive alert thresholds that generate noise.
* Use composite alarms when multiple signals are needed.
* Create dashboards around operational responsibilities.
* Configure log retention intentionally.
* Use metric filters for important application events.
* Monitor the monitoring agents themselves.
* Use anomaly detection for suitable metrics.
* Test notification and incident response workflows.
* Review monitoring coverage after deployments and architecture changes.

A useful production monitoring model includes:

| Monitoring layer | Important signals |
|---|---|
| Infrastructure | CPU, memory, disk, network |
| Application | Errors, latency, request rate |
| Database | Connections, query latency, storage |
| Availability | Endpoint health, synthetic tests |
| Business | Payments, orders, transactions |
| Security | Authentication failures, suspicious activity |

# 🗁 Common CloudWatch Problems

### 🖆 Missing EC2 Memory Metrics

**Possible cause:** Basic EC2 monitoring does not automatically publish operating-system memory utilization.

**Solution:**

* Install the CloudWatch agent.
* Configure memory measurements.
* Attach the required IAM permissions.
* Verify that the agent is running.
* Check the custom metric namespace.

### 🖆 CloudWatch Agent Not Publishing Metrics

**Possible causes:**

* Incorrect configuration file.
* Missing IAM permissions.
* Network connectivity problems.
* Incorrect agent installation.
* Invalid metric configuration.

Check status:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a status
```

Inspect logs:

```bash
sudo tail -n 100 \
  /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

### 🖆 Alarm Stuck in INSUFFICIENT_DATA

**Possible causes:**

* Metric has not been published.
* Incorrect namespace or dimensions.
* Metric data is delayed.
* The selected time range has insufficient data.
* Missing-data treatment is inappropriate for the use case.

Verify the metric:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization
```

### 🖆 CloudWatch Logs Not Appearing

**Possible causes:**

* Missing `logs:CreateLogStream` permission.
* Missing `logs:PutLogEvents` permission.
* Incorrect log group or stream name.
* Agent configuration problems.
* Network or endpoint connectivity issues.

Check the application or agent logs and verify the IAM role permissions.

### 🖆 Too Many Alarm Notifications

**Possible causes:**

* Thresholds are too sensitive.
* Evaluation periods are too short.
* Multiple alarms monitor the same underlying condition.
* Normal workload variation is treated as a failure.

**Solution:**

* Review thresholds against normal behavior.
* Use appropriate evaluation periods.
* Apply anomaly detection where suitable.
* Use composite alarms for correlated conditions.
* Ensure each alert has a clear operational action.

# 🗁 Practical Exercise

Build a basic monitoring environment for an EC2-hosted application.

Requirements:

* Monitor EC2 CPU utilization.
* Collect operating-system memory metrics.
* Collect application logs.
* Create a CloudWatch dashboard.
* Create a high-CPU alarm.
* Configure an SNS notification.
* Query application errors using Logs Insights.

Tasks:

1. Launch an EC2 instance.
2. Attach an IAM role with the required CloudWatch agent permissions.
3. Install the CloudWatch agent.
4. Configure CPU, memory, and disk metrics.
5. Start the agent.
6. Create an application log group.
7. Send sample application logs.
8. Query errors using Logs Insights.
9. Create a CPU utilization alarm.
10. Configure an SNS topic and subscription.
11. Create a dashboard containing CPU and memory graphs.
12. Generate test load and verify the alarm behavior.
13. Document the monitoring architecture and operational findings.

# 🗁 Knowledge Check

1. What is Amazon CloudWatch?
2. What is the difference between a metric and a log event?
3. What is a metric namespace?
4. What are metric dimensions?
5. What is the difference between standard and high-resolution metrics?
6. Why is the CloudWatch agent needed on many EC2 instances?
7. What is the difference between a log group and a log stream?
8. What are CloudWatch Logs Insights used for?
9. What is the purpose of a CloudWatch alarm?
10. What are the three primary alarm states?
11. How do composite alarms help reduce alert noise?
12. How can CloudWatch alarms trigger Auto Scaling actions?
13. What is CloudWatch anomaly detection?
14. How do metric filters connect log events to metrics?
15. Why should production monitoring include application-level metrics?

# 🗁 Summary

Amazon CloudWatch provides monitoring and observability capabilities for AWS infrastructure and applications.

Metrics provide numerical measurements, Logs collect operational events, and Alarms detect conditions that require attention. Dashboards provide visual monitoring, while Logs Insights supports investigation and analysis.

The CloudWatch agent extends monitoring to operating-system and application telemetry. Metric filters, anomaly detection, Synthetics, and Container Insights provide additional monitoring capabilities.

A well-designed CloudWatch implementation combines infrastructure metrics, application logs, actionable alarms, meaningful dashboards, and automated response workflows.
