# Service Monitoring

Service monitoring is the continuous observation and evaluation of services to determine their availability, performance, health, and reliability.

Operating systems and applications depend on services for essential functionality. Monitoring helps administrators detect failures, investigate performance problems, identify resource bottlenecks, and maintain operational stability.

Understanding service monitoring is essential for system administration, infrastructure engineering, DevOps, and production operations.

# 🗁 Service Monitoring Fundamentals

### 🖆 What Is Service Monitoring?

Service monitoring is the process of collecting and analyzing information about service behavior and operational conditions.

It helps determine whether a service:

* Is running correctly.
* Is accepting requests.
* Is responding within expected time limits.
* Has sufficient system resources.
* Can communicate with its dependencies.
* Is experiencing errors or failures.
* Meets availability and performance requirements.

### 🖆 Why Service Monitoring Matters

Monitoring provides visibility into system behavior.

Common benefits include:

* Early failure detection.
* Faster troubleshooting.
* Performance optimization.
* Resource capacity planning.
* Availability measurement.
* Security investigation.
* Operational reporting.
* Better incident response.

### 🖆 Monitoring Versus Logging

Monitoring and logging are related but serve different purposes.

| Aspect | Monitoring | Logging |
|---|---|---|
| Primary purpose | Observe system health and performance | Record events and application activity |
| Data | Metrics, states, events, health checks | Timestamped event records |
| Typical use | Detect anomalies and failures | Investigate specific events |
| Analysis | Trends, thresholds, alerts | Event searches and correlation |
| Examples | CPU utilization, request latency | Authentication errors, application exceptions |

Logs can support monitoring systems, but monitoring does not depend exclusively on logs.

# 🗁 Monitoring Architecture

### 🖆 Monitoring Components

A typical monitoring architecture contains:

* **Monitored service:** The application or system component being observed.
* **Metric exporter or agent:** Collects operational measurements.
* **Collector:** Retrieves or receives monitoring data.
* **Time-series database:** Stores metric values over time.
* **Visualization system:** Displays metrics and trends.
* **Alerting engine:** Evaluates conditions and generates notifications.

### 🖆 Basic Monitoring Architecture

```mermaid
flowchart TD
    A["Operating System"] --> B["Service Processes"]
    B --> C["Metrics and Events"]
    C --> D["Monitoring Agent or Exporter"]
    D --> E["Monitoring Collector"]
    E --> F["Time-Series Storage"]
    F --> G["Dashboard"]
    F --> H["Alerting Engine"]
    H --> I["Administrator or Operations Team"]
```

### 🖆 Monitoring Data Sources

Monitoring systems collect information from different sources:

* Operating-system counters.
* Process statistics.
* Service-manager state.
* Application metrics.
* Network statistics.
* Database performance counters.
* Log files.
* Health-check endpoints.
* Hardware sensors.

# 🗁 Service Health Monitoring

### 🖆 Process Health

Process monitoring determines whether the service process is running.

Linux example:

```bash
pgrep -a nginx
```

Inspect process details:

```bash
ps -C nginx -o pid,ppid,user,%cpu,%mem,stat,cmd
```

A running process does not necessarily mean that the service is functioning correctly.

### 🖆 Service State Monitoring

On systemd-based Linux systems:

```bash
systemctl status nginx
```

Check whether a service is active:

```bash
systemctl is-active nginx
```

List failed services:

```bash
systemctl --failed
```

These commands provide information about the service manager's view of service state.

### 🖆 Availability Monitoring

Availability monitoring determines whether a service can be reached and used.

For a network service, checks may include:

* DNS resolution.
* TCP connection establishment.
* HTTP response status.
* Application health endpoint.
* Successful completion of a functional request.

Example:

```bash
curl -I http://localhost
```

### 🖆 Health Endpoints

Applications commonly expose health endpoints for monitoring systems.

Example:

```http
GET /health HTTP/1.1
Host: localhost:8080
```

Possible response:

```json
{
  "status": "healthy"
}
```

A more detailed endpoint may report dependency conditions:

```json
{
  "status": "degraded",
  "checks": {
    "database": "healthy",
    "cache": "unhealthy"
  }
}
```

Health endpoint design should distinguish process liveness from service readiness.

# 🗁 Performance Monitoring

### 🖆 CPU Monitoring

CPU monitoring helps identify excessive processing and computational bottlenecks.

Important measurements include:

* CPU utilization.
* User-space CPU time.
* Kernel CPU time.
* I/O wait.
* Load average.
* Context switches.

Inspect system CPU activity:

```bash
top
```

Alternative:

```bash
mpstat -P ALL 1
```

The `mpstat` command is provided by the `sysstat` package on many Linux distributions.

### 🖆 Memory Monitoring

Memory monitoring helps detect memory pressure and abnormal resource consumption.

Important measurements include:

* Resident Set Size (RSS).
* Virtual memory size.
* Available memory.
* Swap utilization.
* Page faults.
* Memory allocation trends.

Inspect memory:

```bash
free -h
```

Inspect process memory:

```bash
ps aux --sort=-%mem | head
```

### 🖆 Disk Monitoring

Disk monitoring helps identify storage bottlenecks and capacity problems.

Important measurements include:

* Disk utilization.
* Read and write throughput.
* I/O operations per second.
* I/O wait.
* Disk latency.
* Available storage capacity.

Inspect disk usage:

```bash
df -h
```

Inspect disk I/O:

```bash
iostat -xz 1
```

### 🖆 Network Monitoring

Network monitoring evaluates communication performance and connectivity.

Important measurements include:

* Incoming and outgoing traffic.
* Active connections.
* Connection failures.
* Packet loss.
* Network latency.
* Retransmissions.
* Interface errors.

Inspect network interfaces:

```bash
ip -s link
```

Inspect listening sockets:

```bash
ss -lntup
```

# 🗁 Monitoring Metrics

### 🖆 Common Service Metrics

Service monitoring commonly uses metrics to evaluate operational behavior.

| Metric | Description |
|---|---|
| Availability | Percentage of time a service is available |
| Request rate | Number of requests processed per unit of time |
| Error rate | Percentage of failed requests |
| Response time | Time required to process a request |
| CPU utilization | CPU resources consumed |
| Memory utilization | Memory resources consumed |
| Active connections | Number of current connections |
| Queue depth | Number of pending operations |
| Restart count | Number of service restarts |
| Uptime | Duration of continuous operation |

### 🖆 The Four Golden Signals

The four golden signals are commonly used to monitor user-facing services.

1. **Latency:** Time required to serve a request.
2. **Traffic:** Amount of demand placed on the service.
3. **Errors:** Rate of unsuccessful requests.
4. **Saturation:** How close the service is to its resource limits.

These signals provide a practical starting point for monitoring application reliability.

### 🖆 Latency Percentiles

Average response time can hide slow requests.

Percentiles provide a better understanding of response-time distribution.

| Percentile | Meaning |
|---|---|
| p50 | Median response time |
| p90 | 90% of requests complete within this time |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |

For example, a p99 latency of 800 milliseconds means that 99% of measured requests completed in 800 milliseconds or less.

# 🗁 Service Logs and Event Monitoring

### 🖆 System Logs

System logs record events generated by operating-system components and services.

On systemd-based Linux systems:

```bash
journalctl
```

View logs for a service:

```bash
sudo journalctl -u nginx
```

Follow new entries:

```bash
sudo journalctl -u nginx -f
```

### 🖆 Log Severity Levels

Common severity levels include:

| Level | Purpose |
|---|---|
| Emergency | System is unusable |
| Alert | Immediate action is required |
| Critical | Critical failure condition |
| Error | An error occurred |
| Warning | A potentially problematic condition |
| Notice | Significant normal event |
| Informational | General operational information |
| Debug | Detailed diagnostic information |

These levels follow the traditional syslog severity model.

### 🖆 Event Correlation

Event correlation connects related events from different services or system components.

For example:

1. A database connection fails.
2. An application reports request errors.
3. The web service begins returning HTTP 500 responses.
4. Monitoring detects increased application error rates.

Correlating these events helps identify the underlying database failure instead of treating each symptom as an unrelated problem.

# 🗁 Alerting and Notifications

### 🖆 What Is Alerting?

Alerting is the process of notifying administrators when monitored conditions require investigation or action.

Alerts can be generated when:

* A service becomes unavailable.
* CPU utilization remains unusually high.
* Memory pressure increases.
* Disk space approaches capacity.
* Error rates exceed acceptable limits.
* Response times become excessive.
* A service repeatedly restarts.
* A dependency becomes unavailable.

### 🖆 Alert Thresholds

An alert threshold defines a condition that triggers a notification.

Example:

```text
Condition: CPU utilization > 90%
Duration: 5 minutes
Severity: Warning
```

Thresholds should reflect actual service requirements rather than arbitrary values.

### 🖆 Alert Severity

A simple alert classification:

| Severity | Meaning |
|---|---|
| Critical | Major service failure or severe operational impact |
| High | Significant degradation requiring prompt attention |
| Medium | Abnormal behavior requiring investigation |
| Low | Informational or minor condition |

### 🖆 Alert Fatigue

Alert fatigue occurs when administrators receive excessive, repetitive, or low-value notifications.

It can be reduced by:

* Removing noisy alerts.
* Using meaningful thresholds.
* Grouping related alerts.
* Applying alert deduplication.
* Defining escalation policies.
* Separating warnings from critical incidents.
* Alerting on user impact where possible.

# 🗁 Service Monitoring Tools

### 🖆 systemd

systemd provides built-in service state and journal inspection.

Useful commands:

```bash
systemctl status nginx
systemctl list-units --type=service
systemctl --failed
journalctl -u nginx
```

### 🖆 top and htop

`top` and `htop` provide interactive process and resource monitoring.

```bash
top
```

```bash
htop
```

`htop` may need to be installed separately.

### 🖆 Prometheus

Prometheus is an open-source monitoring and alerting system designed for collecting and querying time-series metrics.

Common capabilities include:

* Metric scraping.
* Time-series storage.
* PromQL queries.
* Alert rule evaluation.
* Integration with exporters.

### 🖆 Grafana

Grafana is a visualization and observability platform.

It can display metrics from Prometheus and other supported data sources.

Common uses include:

* Infrastructure dashboards.
* Application performance dashboards.
* Service availability visualization.
* Alert dashboards.
* Historical trend analysis.

### 🖆 Zabbix

Zabbix is an infrastructure monitoring platform that supports:

* Server monitoring.
* Network-device monitoring.
* Service availability checks.
* Alerting.
* Historical metric storage.
* Visualization and reporting.

### 🖆 Nagios

Nagios is a monitoring system commonly used for infrastructure and service availability checks.

It supports plugins for checking hosts, services, and operational conditions.

# 🗁 Service Monitoring with Prometheus

### 🖆 Prometheus Architecture

Prometheus commonly uses a pull-based model in which the server periodically scrapes metrics exposed by monitored targets.

```mermaid
flowchart TD
    A["Application"] --> B["Metrics Endpoint"]
    C["Node Exporter"] --> D["System Metrics"]
    B --> E["Prometheus Server"]
    D --> E
    E --> F["Time-Series Database"]
    F --> G["PromQL"]
    G --> H["Grafana Dashboard"]
    G --> I["Alert Rules"]
```

### 🖆 Example Metrics Endpoint

An application may expose metrics:

```text
http_requests_total 12500
http_errors_total 35
active_connections 18
```

Prometheus-compatible metrics commonly use a text exposition format with metric names, optional labels, values, and metadata.

### 🖆 Example Prometheus Configuration

A simplified scrape configuration:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "application"
    static_configs:
      - targets:
          - "localhost:8080"
```

This configuration tells Prometheus to collect metrics from the specified endpoint every 15 seconds.

### 🖆 Example PromQL Queries

Calculate the request rate:

```promql
rate(http_requests_total[5m])
```

Calculate the error rate:

```promql
rate(http_errors_total[5m])
```

Inspect CPU utilization using Node Exporter metrics:

```promql
100 - (avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)
```

These queries assume the relevant metrics are being exposed and collected.

# 🗁 Service Monitoring Security

### 🖆 Monitoring Access Control

Monitoring interfaces may expose sensitive infrastructure information.

Protect them with:

* Authentication.
* Role-based authorization.
* Network restrictions.
* Secure administrative accounts.
* Audit logging.

### 🖆 Metric Exposure

Metrics can reveal:

* Internal service names.
* Network addresses.
* Application versions.
* Request patterns.
* Infrastructure capacity.
* Operational errors.

Avoid exposing sensitive information through publicly accessible metrics endpoints.

### 🖆 Secure Monitoring Communication

Use encrypted communication between monitoring agents, collectors, and dashboards where appropriate.

Restrict access to monitoring ports and administrative APIs.

# 🗁 Monitoring Best Practices

### 🖆 Define Service Objectives

Monitoring should reflect service expectations.

Define:

* Availability targets.
* Latency objectives.
* Error-rate limits.
* Resource thresholds.
* Recovery expectations.

### 🖆 Monitor Dependencies

A service may appear healthy while a required dependency is unavailable.

Monitor important dependencies such as:

* Databases.
* Caches.
* Message brokers.
* DNS.
* Authentication providers.
* External APIs.

### 🖆 Use Actionable Alerts

Every important alert should have:

* A clear condition.
* A meaningful severity.
* Relevant diagnostic information.
* An expected response.
* An escalation path when necessary.

### 🖆 Retain Historical Data

Historical monitoring data helps identify:

* Gradual performance degradation.
* Recurring failures.
* Resource consumption trends.
* Seasonal workload changes.
* Capacity requirements.

### 🖆 Monitor User Experience

Infrastructure metrics alone do not prove that users can successfully use a service.

Combine internal monitoring with external checks such as synthetic requests and end-to-end tests.

# 🗁 Troubleshooting with Monitoring

### 🖆 Service Is Unavailable

Investigate:

1. Service-manager state.
2. Process existence.
3. Listening sockets.
4. Network connectivity.
5. Firewall rules.
6. Application logs.
7. Dependency availability.

Useful commands:

```bash
systemctl status nginx
pgrep -a nginx
ss -lntp
journalctl -u nginx -n 100
```

### 🖆 High CPU Utilization

Identify processes consuming CPU:

```bash
ps aux --sort=-%cpu | head
```

Observe resource activity:

```bash
top
```

Investigate:

* Excessive request traffic.
* Inefficient algorithms.
* Background jobs.
* Unexpected process loops.
* Thread contention.

### 🖆 High Memory Utilization

Identify memory-intensive processes:

```bash
ps aux --sort=-%mem | head
```

Inspect system memory:

```bash
free -h
```

Investigate memory leaks, unbounded caches, and excessive workload concurrency.

### 🖆 Slow Service Response

Measure HTTP response time:

```bash
curl -o /dev/null -s -w \
  'Connect: %{time_connect}s\nTotal: %{time_total}s\n' \
  http://localhost
```

Investigate:

* Application processing time.
* Database query latency.
* Network delays.
* Resource saturation.
* Dependency response times.

### 🖆 Repeated Service Restarts

Inspect restart information:

```bash
systemctl show nginx -p NRestarts -p ExecMainStatus
```

Review recent logs:

```bash
sudo journalctl -u nginx -b -n 200
```

Identify whether restarts are caused by crashes, configuration errors, resource limits, or external failures.

# 🗁 Practical Exercises

### 🖆 Exercise: Monitor a Linux Service

Choose an installed service.

Inspect its state:

```bash
systemctl status nginx
```

Observe its process:

```bash
pgrep -a nginx
```

Inspect listening sockets:

```bash
sudo ss -lntp
```

Document its state, process information, and network endpoints.

### 🖆 Exercise: Monitor Resource Utilization

Run:

```bash
top
```

Identify the CPU and memory usage of several services.

Record their resource consumption and compare the results over time.

### 🖆 Exercise: Analyze Service Logs

Read recent logs:

```bash
sudo journalctl -u nginx -n 100
```

Identify:

* Informational events.
* Warnings.
* Errors.
* Startup messages.
* Shutdown messages.

Explain what the events indicate about service behavior.

### 🖆 Exercise: Test Service Availability

Check a local HTTP service:

```bash
curl -I http://localhost
```

Measure response time:

```bash
curl -o /dev/null -s -w \
  'HTTP Status: %{http_code}\nTotal Time: %{time_total}s\n' \
  http://localhost
```

Compare results while the service is healthy and after stopping the test service.

### 🖆 Exercise: Build a Monitoring Dashboard

Install Prometheus and Grafana in a test environment.

Configure a Node Exporter target and create a dashboard showing:

* CPU utilization.
* Memory utilization.
* Disk utilization.
* Network traffic.
* System uptime.

Add an alert for a deliberately simulated test condition.

# 🗁 Key Takeaways

* Service monitoring provides visibility into service health, availability, and performance.
* Process state alone does not prove that a service is functioning correctly.
* Monitoring and logging provide complementary operational information.
* CPU, memory, storage, and network metrics help identify resource bottlenecks.
* The four golden signals are latency, traffic, errors, and saturation.
* Health checks distinguish running processes from ready services.
* Alerting helps administrators respond to operational problems.
* Prometheus, Grafana, Zabbix, and Nagios provide monitoring capabilities.
* Dependency monitoring helps identify failures beyond the service itself.
* Historical metrics support performance analysis and capacity planning.
* Effective monitoring improves reliability, troubleshooting, and operational visibility.
