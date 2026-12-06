# System Monitoring

System monitoring is the process of collecting, analyzing, and observing information about an operating system's resources, processes, services, hardware, and overall performance.

It helps administrators and engineers understand system behavior, identify performance bottlenecks, detect failures, and maintain system reliability.

Monitoring is an essential part of operating system administration, server management, infrastructure operations, and performance engineering.

# 🗁 Monitoring Fundamentals

### 🖆 What Is System Monitoring?

System monitoring continuously or periodically collects information about system activity.

Common monitoring areas include:

* CPU utilization.
* Memory consumption.
* Disk usage and I/O.
* Network traffic.
* Running processes.
* System services.
* Hardware health.
* System logs.
* Overall system performance.

### 🖆 Monitoring Objectives

| Objective | Description |
|---|---|
| Performance analysis | Understand resource utilization |
| Fault detection | Identify failures and abnormal behavior |
| Capacity planning | Estimate future resource requirements |
| Availability monitoring | Track system and service availability |
| Security monitoring | Detect suspicious system activity |
| Troubleshooting | Investigate system problems |
| Optimization | Improve resource efficiency |

### 🖆 Monitoring vs Observability

Monitoring and observability are related but different concepts.

**Monitoring** tracks predefined metrics and conditions to identify known problems.

**Observability** uses system outputs to understand internal system behavior, including problems that were not anticipated in advance.

Common observability signals include:

* Metrics.
* Logs.
* Traces.

Monitoring is an important component of an observable system.

# 🗁 Monitoring Architecture

A monitoring system typically contains data sources, collectors, storage, analysis components, and visualization tools.

### 🖆 Monitoring Data Flow

```mermaid
flowchart TD
    A[Operating System] --> B[Metrics and Logs]
    B --> C[Monitoring Agent]
    C --> D[Data Collection]
    D --> E[Monitoring Storage]
    E --> F[Analysis and Alerting]
    F --> G[Dashboard]
    F --> H[Notifications]
```

### 🖆 Monitoring Components

| Component | Responsibility |
|---|---|
| Data source | Produces system information |
| Agent | Collects local system data |
| Collector | Receives monitoring data |
| Storage | Stores collected information |
| Analyzer | Evaluates metrics and conditions |
| Dashboard | Displays system information |
| Alert manager | Generates notifications |

### 🖆 Monitoring Methods

**Agent-based monitoring**

An agent runs on the monitored machine and collects information locally.

Examples:

* Node Exporter.
* Zabbix Agent.
* Telegraf.

**Agentless monitoring**

Monitoring information is collected remotely without installing a dedicated monitoring agent on the target system.

Common approaches include:

* SNMP.
* SSH.
* HTTP APIs.
* Remote management interfaces.

**Local monitoring**

Tools run directly on the operating system to inspect its current state.

Examples:

```bash
top
free -h
df -h
iostat
```

# 🗁 Monitoring Metrics

Metrics are numerical measurements that describe system behavior over time.

### 🖆 Resource Metrics

| Resource | Example Metrics |
|---|---|
| CPU | Utilization, load, frequency |
| Memory | Used, free, available, swap |
| Storage | Capacity, IOPS, latency |
| Network | Throughput, packets, errors |
| Processes | Count, CPU usage, memory usage |
| Services | State, uptime, response time |

### 🖆 Common Metric Types

**Gauge**

A gauge represents a value that can increase or decrease.

Examples:

* Current memory usage.
* CPU utilization.
* Active connections.

**Counter**

A counter represents a cumulative value that normally increases over time.

Examples:

* Total network packets.
* Total HTTP requests.
* Total system interrupts.

**Histogram**

A histogram groups observations into configurable buckets.

Examples:

* Request duration.
* Disk operation latency.
* Network response time.

**Summary**

A summary calculates statistical observations over a time window, often including quantiles.

Examples:

* Application request latency.
* Processing duration.

### 🖆 Metric Units

| Metric | Common Unit |
|---|---|
| CPU utilization | Percentage |
| Memory | Bytes, MiB, GiB |
| Network throughput | bits/s or bytes/s |
| Disk throughput | bytes/s |
| IOPS | Operations/s |
| Latency | Milliseconds |
| Uptime | Seconds |

Always distinguish between bits and bytes when interpreting throughput measurements.

# 🗁 Linux Monitoring Tools

Linux provides several command-line utilities for inspecting system resources.

### 🖆 Basic System Information

Display kernel information:

```bash
uname -a
```

Display operating system information:

```bash
cat /etc/os-release
```

Display uptime:

```bash
uptime
```

Display hardware and CPU information:

```bash
lscpu
```

### 🖆 CPU and Process Monitoring

Monitor processes interactively:

```bash
top
```

Alternative process monitor:

```bash
htop
```

Install htop on Debian-based systems:

```bash
sudo apt install htop
```

Display CPU statistics:

```bash
mpstat -P ALL 1
```

### 🖆 Memory Monitoring

Display memory information:

```bash
free -h
```

Display detailed memory statistics:

```bash
cat /proc/meminfo
```

Monitor virtual memory:

```bash
vmstat 1
```

### 🖆 Disk Monitoring

Display disk usage:

```bash
df -h
```

Display block devices:

```bash
lsblk
```

Monitor disk I/O:

```bash
iostat -xz 1
```

### 🖆 Network Monitoring

Display network interfaces:

```bash
ip addr
```

Display network statistics:

```bash
ip -s link
```

Display listening ports:

```bash
ss -tuln
```

Monitor network traffic:

```bash
sudo iftop
```

### 🖆 System Resource Summary

A simple monitoring sequence:

```bash
uptime
free -h
df -h
top
```

These commands provide a quick overview of system load, memory, storage, and running processes.

# 🗁 Monitoring Logs

System logs record events generated by the operating system, kernel, services, and applications.

Logs are essential for diagnosing failures and understanding historical system behavior.

### 🖆 Linux Logging Sources

Common logging locations include:

| Location | Description |
|---|---|
| `/var/log/syslog` | General system messages on some distributions |
| `/var/log/messages` | General system messages on some distributions |
| `/var/log/auth.log` | Authentication events on Debian-based systems |
| `/var/log/secure` | Authentication events on some RHEL-based systems |
| `/var/log/kern.log` | Kernel messages on systems that maintain this file |
| `/var/log/dmesg` | Boot and kernel messages on systems that maintain this file |

Not every Linux distribution uses every file. Some systems rely primarily on systemd-journald.

### 🖆 View System Logs

Display recent system journal entries:

```bash
journalctl
```

Display recent boot messages:

```bash
journalctl -b
```

Follow new log entries:

```bash
journalctl -f
```

Display kernel messages:

```bash
journalctl -k
```

Display logs for a service:

```bash
journalctl -u ssh
```

### 🖆 Log Filtering

Display error-level messages:

```bash
journalctl -p err
```

Display logs from a specific time:

```bash
journalctl --since "1 hour ago"
```

Search traditional log files:

```bash
grep -i error /var/log/syslog
```

# 🗁 Monitoring and Alerting

Alerting notifies administrators when monitored conditions indicate potential problems.

### 🖆 Common Alert Conditions

| Condition | Example Alert |
|---|---|
| High CPU | CPU utilization remains above 90% |
| Low memory | Available memory falls below a threshold |
| Disk capacity | Filesystem usage exceeds 85% |
| Service failure | Critical service becomes unavailable |
| Network failure | Interface loses connectivity |
| High latency | Response time exceeds an acceptable limit |
| System downtime | Host stops sending monitoring data |

These thresholds are examples. Production thresholds should reflect workload behavior and operational requirements.

### 🖆 Alert Severity

A common severity model includes:

| Severity | Meaning |
|---|---|
| Critical | Immediate action required |
| High | Serious operational impact |
| Medium | Degraded operation |
| Low | Minor issue |
| Informational | Useful operational event |

### 🖆 Alert Lifecycle

```mermaid
flowchart TD
    A[Metric Collection] --> B[Evaluate Condition]
    B --> C{Threshold Exceeded?}
    C -->|No| A
    C -->|Yes| D[Generate Alert]
    D --> E[Notify Administrator]
    E --> F[Investigate]
    F --> G[Resolve Problem]
    G --> H[Verify Recovery]
    H --> A
```

### 🖆 Alert Fatigue

Alert fatigue occurs when administrators receive too many notifications, particularly when many alerts are irrelevant or repetitive.

Reduce alert fatigue by:

* Defining meaningful thresholds.
* Removing duplicate alerts.
* Grouping related notifications.
* Applying alert priorities.
* Using appropriate evaluation periods.
* Creating actionable alert descriptions.

# 🗁 Monitoring Platforms

Monitoring platforms collect and visualize system information across multiple machines.

### 🖆 Prometheus

<text> </text>

Prometheus is an open-source monitoring and alerting toolkit commonly used in infrastructure and cloud-native environments.

Important features:

* Time-series metric storage.
* PromQL query language.
* Pull-based metric collection.
* Service discovery.
* Alert rule evaluation.
* Integration with Grafana.

Typical architecture:

```mermaid
flowchart TD
    A[Linux Server] --> B[Node Exporter]
    B --> C[Prometheus]
    C --> D[PromQL]
    D --> E[Grafana]
    C --> F[Alertmanager]
```

### 🖆 Grafana

Grafana is an observability and visualization platform.

It can connect to data sources such as:

* Prometheus.
* Loki.
* InfluxDB.
* Elasticsearch.
* PostgreSQL.

Common capabilities:

* Interactive dashboards.
* Metric visualization.
* Alerting.
* Data exploration.
* Dashboard sharing.

### 🖆 Zabbix

Zabbix is an infrastructure monitoring platform.

It supports monitoring of:

* Servers.
* Network devices.
* Applications.
* Virtual machines.
* Databases.
* Services.

Common features include agents, SNMP monitoring, triggers, dashboards, and alert notifications.

### 🖆 Nagios

Nagios is a monitoring system commonly used for infrastructure and service availability checks.

It can monitor:

* Host availability.
* Network services.
* System resources.
* Application services.
* Custom monitoring checks.

### 🖆 Monitoring Platform Comparison

| Platform | Primary Focus | Common Use |
|---|---|---|
| Prometheus | Metrics and alerting | Cloud-native infrastructure |
| Grafana | Visualization and observability | Dashboards and analysis |
| Zabbix | Infrastructure monitoring | Enterprise infrastructure |
| Nagios | Host and service checks | Availability monitoring |
| Netdata | Real-time system monitoring | Detailed host-level visibility |

# 🗁 Monitoring Best Practices

* Monitor critical resources continuously.
* Establish performance baselines.
* Use consistent metric naming and units.
* Collect metrics and logs with appropriate retention policies.
* Configure actionable alerts.
* Avoid excessive monitoring overhead.
* Protect monitoring endpoints and credentials.
* Monitor the monitoring infrastructure itself.
* Document thresholds and alert ownership.
* Review historical trends for capacity planning.
* Test notification and recovery procedures.
* Use centralized monitoring for multiple servers.

# 🗁 Practical Labs

### 🖆 Lab: Inspect System Health

Objective: Collect a basic system health report.

Run:

```bash
uname -a
uptime
lscpu
free -h
df -h
lsblk
```

Tasks:

* Identify the kernel version.
* Record the CPU architecture.
* Observe system load averages.
* Inspect available memory.
* Identify mounted filesystems.
* Record storage device capacities.

### 🖆 Lab: Monitor Processes

Objective: Observe process resource consumption.

Run:

```bash
top
```

Tasks:

* Identify the highest CPU-consuming process.
* Identify the highest memory-consuming process.
* Observe process IDs.
* Inspect process states.
* Observe CPU utilization over time.

### 🖆 Lab: Monitor Disk Activity

Objective: Observe storage utilization and performance.

Install the required package:

```bash
sudo apt install sysstat
```

Run:

```bash
iostat -xz 1
```

Tasks:

* Identify available block devices.
* Observe read and write activity.
* Inspect device utilization.
* Observe average I/O latency.
* Identify potential storage bottlenecks.

### 🖆 Lab: Analyze System Logs

Objective: Investigate recent operating system events.

Run:

```bash
journalctl -b
```

Display errors:

```bash
journalctl -p err -b
```

Follow new messages:

```bash
journalctl -f
```

Tasks:

* Identify recent system errors.
* Inspect service-related messages.
* Identify kernel warnings.
* Record timestamps and event descriptions.

### 🖆 Lab: Build a Basic Monitoring Checklist

Objective: Create a repeatable server monitoring procedure.

Inspect these categories:

| Category | Inspection |
|---|---|
| CPU | Utilization and load average |
| Memory | Available memory and swap |
| Storage | Filesystem capacity and disk I/O |
| Network | Interface status and traffic |
| Processes | High resource-consuming processes |
| Services | Critical service availability |
| Logs | Errors and warnings |

Record findings, identify abnormal conditions, and document corrective actions.

# 🗁 Summary

System monitoring provides visibility into operating system health, resource utilization, service availability, and performance.

Important concepts include:

* Monitoring architecture.
* Metrics and metric types.
* Linux monitoring utilities.
* System logs.
* Alerting and notification.
* Monitoring platforms.
* Performance analysis.
* Operational monitoring practices.

Effective monitoring helps administrators detect problems early, improve system reliability, and make informed infrastructure decisions.
