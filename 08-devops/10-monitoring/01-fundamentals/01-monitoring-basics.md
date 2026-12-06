# Monitoring Basics

Monitoring basics cover the fundamental concepts, techniques, and practices used to observe infrastructure, applications, and services.

A monitoring system collects operational data, evaluates system behavior, and provides information that helps engineers maintain availability, performance, and reliability.

In DevOps environments, monitoring is an essential part of production operations because applications and infrastructure must remain observable throughout their lifecycle.

# 🗁 Learning Objectives

* Understand monitoring components and workflows.
* Identify monitoring targets and signals.
* Understand active and passive monitoring.
* Learn monitoring collection methods.
* Understand monitoring intervals and thresholds.
* Explore service-level indicators and objectives.
* Build a basic monitoring strategy.

# 🗁 Monitoring Fundamentals

Monitoring involves continuously observing measurable properties of a system.

A typical monitoring process follows these steps:

1. Identify the systems and services that need monitoring.
2. Determine which measurements represent their operational health.
3. Collect measurements from monitoring targets.
4. Store and process collected data.
5. Compare measurements against expected behavior.
6. Display information through dashboards.
7. Generate alerts when conditions require attention.

For example, a web server monitoring system may collect:

```text
CPU Usage:          65%
Memory Usage:       72%
Disk Usage:         81%
HTTP Requests:      1,250 requests/min
HTTP Error Rate:    0.8%
Average Latency:    145 ms
Service Status:     UP
```

These measurements provide a snapshot of the server and application state.

# 🗁 Monitoring Targets

A monitoring target is a system, service, or component from which monitoring information is collected.

Common monitoring targets include:

**Servers**

* Physical servers.
* Virtual machines.
* Cloud instances.
* Operating systems.

**Applications**

* Web applications.
* REST APIs.
* Background workers.
* Microservices.

**Databases**

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.

**Containers and Orchestration**

* Docker containers.
* Kubernetes nodes.
* Kubernetes pods.
* Container workloads.

**Network Infrastructure**

* Routers.
* Switches.
* Firewalls.
* Load balancers.
* Network interfaces.

**Storage Infrastructure**

* Local disks.
* Network storage.
* Object storage.
* Distributed storage systems.

# 🗁 Monitoring Signals

Monitoring signals are the information used to understand system behavior.

Common signals include:

| Signal | Description | Example |
|---|---|---|
| Metrics | Numeric measurements over time | CPU usage: 70% |
| Logs | Records of system events | Application error |
| Traces | Records of request execution paths | API request across services |
| Events | Significant changes or occurrences | Server restarted |
| Health Status | Current operational condition | Database healthy |

Metrics, logs, and traces are the primary telemetry signals used in modern observability systems.

# 🗁 Active Monitoring

Active monitoring generates requests or performs checks to verify whether a system is functioning correctly.

Instead of waiting for the monitored system to produce information, the monitoring system actively tests it.

Examples include:

* Sending HTTP requests to an application.
* Checking whether a TCP port is accessible.
* Performing DNS resolution checks.
* Sending ICMP echo requests.
* Executing synthetic transactions.

Example HTTP check:

```bash
curl -I https://example.com
```

The command sends an HTTP request and displays the response headers.

A monitoring system can periodically perform similar checks and record response time, status code, and availability.

**Advantages**

* Detects service availability problems.
* Verifies external accessibility.
* Measures response time.
* Tests important user-facing workflows.

**Limitations**

* Generates additional network traffic.
* May not reveal internal application failures.
* Can produce false positives if monitoring infrastructure has connectivity problems.

# 🗁 Passive Monitoring

Passive monitoring collects information generated naturally by the monitored system.

Examples include:

* Reading CPU and memory statistics.
* Collecting application logs.
* Scraping Prometheus metrics.
* Reading database performance statistics.
* Collecting network interface counters.

On Linux, system information can be inspected using:

```bash
top
free -h
df -h
uptime
```

These commands expose operational information without generating application-level synthetic requests.

**Advantages**

* Provides detailed internal system information.
* Supports historical analysis.
* Helps identify resource utilization trends.
* Usually avoids unnecessary application requests.

**Limitations**

* Depends on available instrumentation.
* May not directly verify external service availability.
* Requires suitable collection agents, exporters, or integrations.

# 🗁 Active vs Passive Monitoring

| Active Monitoring | Passive Monitoring |
|---|---|
| Generates test requests | Observes existing activity |
| Checks external availability | Measures internal behavior |
| Uses probes and synthetic tests | Uses metrics, logs, and events |
| Detects connectivity problems | Helps diagnose system conditions |
| Example: HTTP health check | Example: CPU utilization metric |

A comprehensive monitoring strategy combines both approaches.

# 🗁 Monitoring Collection Methods

Monitoring systems use different methods to collect information.

**Pull-Based Monitoring**

The monitoring server periodically requests metrics from monitored targets.

Example:

```text
Prometheus
    |
    | HTTP scrape request
    v
Node Exporter
    |
    v
System Metrics
```

Prometheus commonly uses this model.

The target exposes metrics through an HTTP endpoint, and Prometheus retrieves them at configured intervals.

**Push-Based Monitoring**

The monitored system or an agent sends information to a monitoring backend.

Example:

```text
Application
    |
    | Sends telemetry
    v
Monitoring Backend
```

Push-based collection is useful when:

* Targets cannot accept incoming connections.
* Short-lived jobs need to publish results.
* Telemetry is forwarded through an agent.
* A monitoring gateway is used.

**Agent-Based Monitoring**

An agent runs on the monitored machine and collects local information.

Examples include:

* Node Exporter.
* Telegraf.
* Zabbix Agent.
* OpenTelemetry Collector.

**Agentless Monitoring**

Monitoring occurs without installing a dedicated agent on every target.

Examples include:

* SNMP polling.
* HTTP endpoint checks.
* SSH-based system inspection.
* Cloud provider monitoring APIs.

Each collection approach has different deployment, security, and scalability characteristics.

# 🗁 Monitoring Intervals

A monitoring interval determines how frequently a monitoring system collects information or performs a health check.

Example:

```yaml
scrape_interval: 15s
```

This configuration indicates that a monitoring system should collect metrics every 15 seconds.

Common monitoring intervals include:

| Interval | Typical Use |
|---|---|
| 5 seconds | High-frequency operational monitoring |
| 15 seconds | General application and infrastructure metrics |
| 30 seconds | Standard infrastructure monitoring |
| 1 minute | Less time-sensitive measurements |
| 5 minutes | Long-term or lower-frequency checks |

The appropriate interval depends on:

* System criticality.
* Detection requirements.
* Collection overhead.
* Data retention requirements.
* Storage capacity.
* Alert evaluation frequency.

Shorter intervals provide more granular information but increase collection and storage requirements.

# 🗁 Monitoring Thresholds

A monitoring threshold defines a boundary used to identify unusual or potentially problematic conditions.

For example:

```text
CPU Warning Threshold:      75%
CPU Critical Threshold:     90%

Disk Warning Threshold:     80%
Disk Critical Threshold:    95%

Memory Warning Threshold:   80%
Memory Critical Threshold:  95%
```

A monitoring system can compare measurements against these thresholds and generate alerts.

However, thresholds should consider duration and context.

For example, CPU usage reaching 95% for a few seconds may be normal during a short workload spike. Sustained CPU usage at that level may indicate a capacity problem.

A better alert condition could be:

```text
CPU usage > 90%
for 5 consecutive minutes
```

Thresholds should be based on expected workload behavior rather than arbitrary values.

# 🗁 Baselines and Anomaly Detection

A baseline represents the normal operating behavior of a system over a representative period.

Examples:

* Normal CPU utilization.
* Typical API response time.
* Average network throughput.
* Expected database connection count.
* Normal request volume.

Baselines help engineers distinguish ordinary variations from unusual behavior.

**Static Threshold Detection**

Uses predefined values.

```text
Alert when memory usage > 90%
```

**Anomaly Detection**

Identifies behavior that differs significantly from established patterns.

For example:

* Request volume suddenly doubles.
* Database latency increases unexpectedly.
* Network traffic drops during normal operating hours.
* Authentication failures increase significantly.

Anomaly detection can use statistical methods, historical patterns, or machine learning models.

# 🗁 Service-Level Indicators

A Service-Level Indicator (SLI) is a quantitative measurement of a service's performance or reliability from a defined perspective.

Common SLIs include:

* Availability.
* Request latency.
* Error rate.
* Throughput.
* Successful transaction rate.

For example, an availability SLI can be defined as:

$$
Availability =
\frac{Successful\ Requests}{Total\ Valid\ Requests}
\times 100
$$

Suppose an API receives 100,000 valid requests and successfully handles 99,500.

$$
Availability =
\frac{99,500}{100,000}\times100
=99.5\%
$$

The resulting SLI is 99.5%.

SLIs should have clear measurement rules, including which requests count as successful and which requests are excluded.

# 🗁 Service-Level Objectives

A Service-Level Objective (SLO) is a target value for a service-level indicator over a specified measurement window.

Example:

```text
Availability SLO: 99.9%
Measurement Window: 30 days
```

This means the service should maintain at least 99.9% availability during the measurement window.

Other examples:

```text
API Latency SLO:
99% of requests complete within 300 ms.

Error Rate SLO:
Fewer than 0.1% of valid requests fail.
```

An SLO provides an operational reliability target for engineering teams.

# 🗁 Service-Level Agreements

A Service-Level Agreement (SLA) is a formal agreement defining expected service levels between a service provider and a customer.

An SLA may specify:

* Availability commitments.
* Support response times.
* Service maintenance conditions.
* Incident handling responsibilities.
* Service credits or contractual remedies.

# 🗁 SLI vs SLO vs SLA

| Term | Meaning | Example |
|---|---|---|
| SLI | Actual measured performance | 99.95% availability |
| SLO | Internal reliability target | 99.9% availability |
| SLA | Formal service commitment | 99.9% monthly availability guarantee |

These concepts are related but serve different purposes.

An SLI measures actual performance, an SLO defines a target, and an SLA establishes a formal commitment.

# 🗁 Error Budgets

An error budget represents the amount of unreliability permitted by an SLO.

For example, if a service has a 99.9% availability SLO, its error budget is 0.1%.

For a 30-day measurement window:

$$
30 \times 24 \times 60 = 43,200\ minutes
$$

Allowed downtime:

$$
43,200 \times 0.001 = 43.2\ minutes
$$

Therefore, a 99.9% availability SLO allows approximately 43.2 minutes of downtime in a 30-day period, assuming availability is measured using time.

Error budgets help teams balance reliability improvements and feature development.

If the error budget is being consumed too quickly, teams may prioritize reliability work and reduce risky deployments.

# 🗁 Golden Signals

The four golden signals are commonly used to monitor user-facing services.

**Latency**

Measures the time required to process a request.

Example:

```text
Average API latency: 120 ms
```

**Traffic**

Measures the amount of demand placed on a service.

Example:

```text
HTTP requests: 2,000 requests/second
```

**Errors**

Measures the rate of failed requests.

Example:

```text
HTTP 5xx error rate: 0.5%
```

**Saturation**

Measures how close a system is to its capacity limits.

Example:

```text
CPU utilization: 92%
Memory utilization: 95%
```

These four signals provide a useful starting point for monitoring distributed services.

# 🗁 The RED Method

The RED method is commonly used for monitoring request-driven services.

It focuses on:

* **Rate:** Number of requests processed per unit of time.
* **Errors:** Number or percentage of failed requests.
* **Duration:** Time required to process requests.

Example:

```text
Request Rate:       1,500 requests/second
Error Rate:         0.8%
Request Duration:   180 ms
```

RED is particularly useful for APIs and microservices.

# 🗁 The USE Method

The USE method is commonly used for infrastructure and resource monitoring.

It focuses on:

* **Utilization:** Percentage of resource capacity being used.
* **Saturation:** Amount of queued work or demand exceeding available capacity.
* **Errors:** Number of resource-related errors.

For example, a CPU monitoring strategy may track:

```text
CPU Utilization: 85%
CPU Run Queue:   12 processes
CPU Errors:      0
```

The USE method helps identify infrastructure bottlenecks.

# 🗁 Monitoring Dashboards

A monitoring dashboard presents important system information through visual components.

Typical dashboard elements include:

* Time-series graphs.
* Numeric statistics.
* Availability indicators.
* Tables.
* Histograms.
* Alert status panels.
* Resource utilization charts.

A basic server dashboard might contain:

| Panel | Measurement |
|---|---|
| CPU | CPU utilization |
| Memory | Memory consumption |
| Disk | Filesystem usage |
| Network | Incoming and outgoing traffic |
| Availability | Server uptime |
| Application | Request rate |
| Errors | HTTP error rate |
| Latency | API response time |

Dashboards should prioritize information that helps users understand system health and investigate problems.

# 🗁 Practical Monitoring Strategy

A basic monitoring strategy for a production web application can follow this structure:

**Infrastructure Monitoring**

* CPU utilization.
* Memory utilization.
* Disk usage.
* Network traffic.
* Server availability.

**Application Monitoring**

* Request rate.
* Request latency.
* HTTP error rate.
* Application process status.
* Database connection status.

**Availability Monitoring**

* HTTP endpoint checks.
* TCP connectivity checks.
* DNS resolution checks.
* External availability probes.

**Alerting**

* Critical service unavailable.
* Disk usage approaching capacity.
* Sustained high CPU utilization.
* High application error rate.
* Excessive API latency.

**Visualization**

* Infrastructure dashboard.
* Application performance dashboard.
* Service availability dashboard.
* Alert overview dashboard.

# 🗁 Common Monitoring Mistakes

| Mistake | Better Approach |
|---|---|
| Monitoring only CPU and memory | Include application and service-level signals |
| Using arbitrary thresholds | Establish baselines and meaningful thresholds |
| Collecting too much telemetry | Prioritize useful signals |
| Ignoring historical trends | Retain data for capacity and performance analysis |
| Creating noisy alerts | Alert on actionable conditions |
| Monitoring only internal components | Include external availability checks |
| Ignoring monitoring infrastructure | Monitor collectors, storage, and alert delivery |
| Confusing uptime with reliability | Track latency, errors, and successful transactions |

# 🗁 Summary

Monitoring basics establish the foundation for operating reliable infrastructure and applications.

Important concepts include:

* Monitoring targets and telemetry signals.
* Active and passive monitoring.
* Pull-based and push-based collection.
* Monitoring intervals and thresholds.
* Baselines and anomaly detection.
* SLI, SLO, SLA, and error budgets.
* Golden signals, RED, and USE methods.
* Dashboards and monitoring strategies.

A good monitoring system should measure what matters to users, provide useful operational context, and help engineering teams detect and investigate problems before they become major incidents.
