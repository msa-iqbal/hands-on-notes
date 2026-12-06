# Monitoring

Monitoring is the process of collecting, analyzing, and visualizing information about the health, performance, availability, and behavior of systems and applications.

In DevOps, monitoring provides visibility into infrastructure and application behavior throughout the software delivery lifecycle. It helps engineering teams detect failures, identify performance bottlenecks, understand resource utilization, and maintain service reliability.

Modern monitoring systems combine metrics, logs, traces, health checks, dashboards, and alerts to provide a comprehensive view of production environments.

# 🗁 Learning Objectives

* Understand monitoring fundamentals and observability.
* Identify important infrastructure and application metrics.
* Understand logs, traces, and distributed monitoring.
* Learn how monitoring systems collect and process telemetry.
* Understand alerting and incident detection.
* Explore Prometheus and Grafana.
* Implement health checks for applications and infrastructure.

# 🗁 What Is Monitoring?

Monitoring continuously observes systems and collects information about their operational state.

A monitoring system typically performs the following activities:

1. Collects telemetry from applications and infrastructure.
2. Stores collected information.
3. Processes and analyzes measurements.
4. Visualizes information through dashboards.
5. Detects abnormal conditions.
6. Sends alerts when predefined conditions are met.

For example, a monitoring system may track:

* CPU utilization.
* Memory consumption.
* Disk usage.
* Network traffic.
* HTTP request latency.
* Application error rates.
* Database connection counts.
* Service availability.

# 🗁 Why Monitoring Matters

Monitoring is essential for operating reliable production systems.

**Availability**

Detects when applications, services, or infrastructure become unavailable.

**Performance**

Identifies slow requests, high resource consumption, and application bottlenecks.

**Reliability**

Helps engineering teams detect failures before they significantly affect users.

**Capacity Planning**

Provides historical information for estimating future infrastructure requirements.

**Incident Detection**

Identifies unusual behavior and helps teams respond to operational incidents.

**Troubleshooting**

Provides evidence for diagnosing application and infrastructure problems.

**Service-Level Objectives**

Helps teams measure whether services meet their reliability and performance targets.

# 🗁 Monitoring vs Observability

Monitoring and observability are related but different concepts.

| Concept | Description |
|---|---|
| Monitoring | Collecting and analyzing predefined operational signals |
| Observability | Understanding internal system behavior through externally exposed telemetry |

Monitoring generally answers questions that engineers already know to ask.

Observability helps investigate unexpected behavior and answer questions that were not anticipated when the system was designed.

For example:

* Monitoring identifies that API latency has increased.
* Observability helps investigate which service, database query, or downstream dependency caused the increase.

Observability commonly relies on three foundational telemetry signals:

* Metrics.
* Logs.
* Traces.

# 🗁 Monitoring Architecture

A typical monitoring architecture consists of several components.

```text
Applications and Infrastructure
              |
              v
       Telemetry Sources
              |
              v
       Collection Agents
              |
              v
       Monitoring Backend
              |
       +------+------+
       |             |
       v             v
   Dashboards      Alert Rules
       |             |
       v             v
   Engineers     Notifications
```

**Telemetry Sources**

Applications, servers, containers, databases, and network devices generate operational information.

**Collection Agents**

Agents or exporters collect information and expose it to monitoring systems.

**Monitoring Backend**

Stores, indexes, processes, and evaluates collected telemetry.

**Dashboards**

Present monitoring information through visualizations.

**Alerting System**

Evaluates conditions and sends notifications when problems are detected.

# 🗁 Types of Monitoring

**Infrastructure Monitoring**

Tracks the health and resource utilization of infrastructure components.

Examples:

* Servers.
* Virtual machines.
* Storage systems.
* Network devices.
* Cloud infrastructure.

**Application Performance Monitoring**

Tracks application behavior and performance.

Examples:

* Request latency.
* Error rates.
* Throughput.
* Database query performance.
* External API response times.

**Network Monitoring**

Tracks network connectivity, availability, traffic, and performance.

Examples:

* Bandwidth utilization.
* Packet loss.
* Network latency.
* Interface errors.
* Connection failures.

**Database Monitoring**

Tracks database health and query performance.

Examples:

* Active connections.
* Query execution time.
* Lock contention.
* Replication lag.
* Cache hit ratios.

**Container and Orchestration Monitoring**

Tracks containerized workloads and orchestration platforms.

Examples:

* Container resource usage.
* Pod availability.
* Container restarts.
* Kubernetes node health.
* Deployment status.

**Security Monitoring**

Detects suspicious activity and security-related events.

Examples:

* Authentication failures.
* Unexpected privilege changes.
* Suspicious network traffic.
* Unauthorized access attempts.

# 🗁 Monitoring vs Alerting

Monitoring collects and analyzes system information. Alerting notifies responsible people or systems when specific conditions require attention.

| Monitoring | Alerting |
|---|---|
| Collects operational data | Evaluates alert conditions |
| Provides system visibility | Notifies responsible teams |
| Supports trend analysis | Supports incident response |
| Uses metrics, logs, and traces | Uses thresholds and rule expressions |
| Usually presented in dashboards | Usually delivered through notification channels |

Example monitoring measurement:

```text
CPU utilization: 94%
```

Example alert condition:

```text
Alert when CPU utilization remains above 90%
for more than 5 minutes.
```

A useful alert should identify a condition that requires investigation or action, rather than simply reporting every unusual measurement.

# 🗁 Monitoring Tools

Different monitoring tools serve different operational requirements.

| Tool | Primary Purpose |
|---|---|
| Prometheus | Metrics collection, storage, and alert evaluation |
| Grafana | Dashboards and visualization |
| Alertmanager | Alert grouping, routing, and notification |
| Node Exporter | Linux system metrics |
| cAdvisor | Container resource metrics |
| Blackbox Exporter | External endpoint and network probing |
| OpenTelemetry | Vendor-neutral telemetry instrumentation and collection |
| Elasticsearch | Search and analysis of indexed data |
| Kibana | Visualization and exploration of Elasticsearch data |
| Zabbix | Infrastructure and network monitoring |

A typical open-source monitoring stack uses Prometheus for metrics collection, Grafana for visualization, and Alertmanager for alert delivery.

# 🗁 Monitoring Best Practices

1. Monitor critical infrastructure and application components.
2. Define meaningful service-level indicators.
3. Track availability, latency, traffic, and errors.
4. Monitor resource utilization and capacity trends.
5. Establish actionable alert thresholds.
6. Avoid excessive alerts and notification noise.
7. Retain historical telemetry for trend analysis.
8. Protect monitoring endpoints and credentials.
9. Monitor the monitoring infrastructure itself.
10. Test alert delivery and incident response procedures.
11. Use consistent labels and naming conventions.
12. Document dashboards, alert rules, and operational procedures.

# 🗁 Practical Monitoring Checklist

A basic production monitoring setup should include:

* [ ] CPU utilization monitoring.
* [ ] Memory utilization monitoring.
* [ ] Disk space and storage monitoring.
* [ ] Network availability and traffic monitoring.
* [ ] Application availability monitoring.
* [ ] HTTP response time monitoring.
* [ ] Application error-rate monitoring.
* [ ] Database availability monitoring.
* [ ] Container and service health monitoring.
* [ ] Centralized dashboards.
* [ ] Actionable alert rules.
* [ ] Alert notification channels.
* [ ] Historical data retention.
* [ ] Monitoring system availability checks.

# 🗁 Summary

Monitoring provides continuous visibility into infrastructure, applications, and services.

It helps engineering teams understand system behavior, identify failures, optimize performance, and maintain production reliability.

The main monitoring concepts include:

* Infrastructure and application monitoring.
* Metrics, logs, and traces.
* Monitoring architecture and telemetry collection.
* Dashboards and visualization.
* Alerting and incident detection.
* Observability and service reliability.

The following sections explore monitoring fundamentals, Prometheus, Grafana, and application health checks in greater detail.
