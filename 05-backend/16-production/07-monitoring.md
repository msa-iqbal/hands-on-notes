# Monitoring

**Monitoring** is the continuous process of collecting, analyzing, and observing information about an application's health, performance, availability, and resource usage.

Backend monitoring helps developers and operations teams understand whether an application is functioning correctly and identify problems before they significantly affect users.

A production backend may contain:

* API servers.
* Databases.
* Caches.
* Message brokers.
* Background workers.
* Reverse proxies.
* Load balancers.
* External services.
* Cloud infrastructure.

Monitoring provides visibility into these components and their interactions.

Example:

```text
                 Monitoring System
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
       Backend        Database      Redis
          │             │             │
          ▼             ▼             ▼
       Metrics         Metrics       Metrics
          │             │             │
          └─────────────┼─────────────┘
                        ▼
                    Dashboard
                        │
                        ▼
                      Alerts
```

# 🗁 Why Monitoring Matters

Monitoring helps maintain application reliability and operational stability.

It helps teams:

* Detect application failures.
* Identify performance bottlenecks.
* Monitor API response times.
* Track error rates.
* Monitor CPU and memory usage.
* Detect database problems.
* Identify overloaded services.
* Observe background job processing.
* Detect infrastructure failures.
* Investigate production incidents.
* Measure service availability.
* Plan infrastructure capacity.

Without monitoring, developers may discover problems only after users report them.

# 🗁 Monitoring vs Logging vs Observability

These concepts are closely related but serve different purposes.

**Monitoring**

Tracks predefined indicators and conditions to determine whether a system is operating within acceptable limits.

Example:

```text
CPU usage: 85%
HTTP error rate: 5%
Database connections: 95%
```

**Logging**

Records individual events that happen inside an application.

Example:

```text
Payment processing failed for order 123
```

**Observability**

Describes how well a system's internal state can be understood from its external outputs.

It commonly uses:

* Logs.
* Metrics.
* Distributed traces.

Example:

```text
A request became slow.

Metrics identify increased latency.

Traces identify the slow database operation.

Logs reveal the database timeout.
```

| Concept | Main Purpose | Typical Data |
| --- | --- | --- |
| Monitoring | Detect known problems | Metrics, thresholds, alerts |
| Logging | Record events | Structured log entries |
| Observability | Understand system behavior | Logs, metrics, traces |

Monitoring is an important part of observability, but observability goes beyond checking predefined conditions.

# 🗁 Types of Monitoring

Backend monitoring can be divided into several categories.

**Application Monitoring**

Tracks application behavior.

Examples:

* Request count.
* Response time.
* Error rate.
* Active requests.
* Endpoint performance.

**Infrastructure Monitoring**

Tracks server and infrastructure resources.

Examples:

* CPU utilization.
* Memory usage.
* Disk usage.
* Network traffic.
* Container health.

**Database Monitoring**

Tracks database performance and availability.

Examples:

* Active connections.
* Query execution time.
* Slow queries.
* Lock contention.
* Replication lag.

**API Monitoring**

Tracks API availability and performance.

Examples:

* Endpoint availability.
* HTTP status codes.
* Request latency.
* Rate-limit violations.

**Business Monitoring**

Tracks important business operations.

Examples:

* Orders created.
* Payments completed.
* Failed transactions.
* User registrations.
* Subscription renewals.

**Security Monitoring**

Tracks suspicious or unauthorized activity.

Examples:

* Failed login attempts.
* Unauthorized requests.
* Unusual traffic patterns.
* Privilege changes.
* Suspicious API usage.

# 🗁 Metrics

A **Metric** is a numerical measurement collected over time.

Metrics provide an overview of application behavior and infrastructure performance.

Examples:

```text
http_requests_total: 150000

http_request_duration_seconds: 0.245

process_cpu_usage: 42%

process_memory_usage_bytes: 524288000

database_connections_active: 18
```

Metrics can be collected periodically or whenever an event occurs, depending on the instrumentation system.

# 🗁 Common Monitoring Metrics

**Request Rate**

Measures how many requests an application receives over a period.

Example:

```text
Requests per second: 250
```

**Error Rate**

Measures the proportion of failed requests.

Formula:

\[
\text{Error Rate} =
\frac{\text{Failed Requests}}
{\text{Total Requests}}
\times 100
\]

Example:

```text
Total requests: 10,000
Failed requests: 200

Error rate = 2%
```

**Response Time**

Measures how long the application takes to respond.

Example:

```text
Average response time: 120 ms
```

**CPU Utilization**

Measures how much CPU capacity is being consumed.

Example:

```text
CPU utilization: 75%
```

**Memory Usage**

Measures application memory consumption.

Example:

```text
Memory usage: 512 MB
```

**Database Connections**

Measures active, idle, and available database connections.

Example:

```text
Active connections: 15
Idle connections: 5
Maximum connections: 30
```

**Queue Depth**

Measures how many jobs or messages are waiting to be processed.

Example:

```text
Waiting jobs: 2,500
```

**Cache Hit Rate**

Measures how frequently requested data is found in the cache.

Formula:

\[
\text{Cache Hit Rate} =
\frac{\text{Cache Hits}}
{\text{Cache Hits} + \text{Cache Misses}}
\times 100
\]

Example:

```text
Cache hits: 9,000
Cache misses: 1,000

Cache hit rate: 90%
```

# 🗁 The Four Golden Signals

The Four Golden Signals are a useful framework for monitoring distributed services.

They are:

* Latency.
* Traffic.
* Errors.
* Saturation.

**Latency**

Measures the time required to process requests.

Track successful and failed request latency separately when possible.

**Traffic**

Measures the amount of demand placed on the system.

Examples:

* Requests per second.
* Transactions per second.
* Messages processed per second.

**Errors**

Measures requests or operations that fail.

Examples:

* HTTP 5xx responses.
* Failed database queries.
* Payment processing failures.
* Background job failures.

**Saturation**

Measures how close a system is to its resource limits.

Examples:

* CPU saturation.
* Memory pressure.
* Database connection pool exhaustion.
* Queue buildup.

These signals provide a useful starting point for monitoring application reliability.

# 🗁 RED Method

The RED method is commonly used for monitoring request-driven services.

It focuses on:

**Rate**

Requests processed per second.

**Errors**

Failed requests per second or the percentage of requests that fail.

**Duration**

Time taken to process requests.

Example:

```text
Service: User API

Rate: 500 requests/second
Errors: 2%
Duration: p95 = 180 ms
```

RED is particularly useful for APIs and microservices.

# 🗁 USE Method

The USE method focuses on infrastructure resources.

It examines:

**Utilization**

How much of a resource is being used.

Example:

```text
CPU utilization: 80%
```

**Saturation**

How much work is waiting because the resource cannot keep up.

Example:

```text
CPU run queue: High
```

**Errors**

How many resource-related errors occur.

Example:

```text
Network interface errors: 12
```

USE is especially useful when investigating infrastructure bottlenecks.

# 🗁 Percentiles in Monitoring

Average response time does not always represent the actual user experience.

Consider these request durations:

```text
20 ms
25 ms
30 ms
35 ms
40 ms
50 ms
100 ms
200 ms
500 ms
2000 ms
```

The average can hide slow requests.

Percentiles provide a better understanding of response-time distribution.

Common percentiles include:

| Percentile | Meaning |
| --- | --- |
| p50 | 50% of requests complete within this time |
| p90 | 90% of requests complete within this time |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |

Example:

```text
p50: 40 ms
p90: 120 ms
p95: 180 ms
p99: 900 ms
```

This indicates that most requests are fast, but a small percentage experience significant delays.

Percentiles should be calculated from appropriate latency distributions or histograms rather than by averaging already aggregated percentile values.

# 🗁 Service Level Indicators

A **Service Level Indicator (SLI)** is a quantitative measurement of a service's behavior.

Examples:

* Request availability.
* Successful request ratio.
* Response latency.
* Data durability.
* Message processing delay.

Example availability SLI:

\[
\text{Availability} =
\frac{\text{Successful Requests}}
{\text{Total Valid Requests}}
\times 100
\]

Suppose an API handles 100,000 valid requests and 99,500 succeed.

\[
\text{Availability} = 99.5\%
\]

SLIs should represent outcomes that matter to users.

# 🗁 Service Level Objectives

A **Service Level Objective (SLO)** is a target value for an SLI over a defined measurement period.

Example:

```text
Availability SLO:
99.9% over 30 days

Latency SLO:
95% of requests complete within 300 ms
```

An SLO defines the reliability target a service aims to maintain.

It helps teams balance reliability improvements against development speed and operational cost.

# 🗁 Service Level Agreements

A **Service Level Agreement (SLA)** is a formal commitment between a service provider and a customer.

It may define:

* Availability commitments.
* Support response times.
* Service credits.
* Measurement periods.
* Exclusions.
* Responsibilities.

Example:

```text
Monthly availability commitment: 99.9%
```

An SLA is generally a contractual commitment, while an SLO is an internal or operational reliability target.

# 🗁 Error Budgets

An **Error Budget** represents the amount of unreliability permitted by an SLO.

If the availability objective is 99.9%, the error budget is 0.1%.

For a 30-day period:

```text
Total time: 43,200 minutes

Allowed downtime:
43,200 × 0.001

43.2 minutes
```

Error budgets help teams decide how much reliability risk is acceptable.

When the error budget is being consumed too quickly, teams may prioritize reliability work over new feature releases.

# 🗁 Monitoring in Node.js

Node.js exposes process information through built-in APIs.

Example:

```typescript
import os from "node:os";

function getSystemMetrics() {
  return {
    uptime: process.uptime(),

    memory: process.memoryUsage(),

    cpuCount: os.cpus().length,

    loadAverage: os.loadavg(),

    nodeVersion: process.version,
  };
}

console.log(getSystemMetrics());
```

`process.memoryUsage()` provides information about the Node.js process.

Important fields include:

* `rss`: Total resident memory.
* `heapTotal`: Allocated V8 heap memory.
* `heapUsed`: Used V8 heap memory.
* `external`: Memory associated with native objects and external allocations.
* `arrayBuffers`: Memory used by ArrayBuffers and related objects.

`os.loadavg()` is primarily meaningful on Unix-like systems. Windows reports zero values for these load averages.

# 🗁 Monitoring Memory Usage

Node.js applications can monitor memory consumption.

Example:

```typescript
import process from "node:process";

function monitorMemory(): void {
  const memory = process.memoryUsage();

  console.log({
    rss: memory.rss,
    heapTotal: memory.heapTotal,
    heapUsed: memory.heapUsed,
    external: memory.external,
  });
}

setInterval(monitorMemory, 10_000);
```

A continuous increase in memory usage may indicate:

* Memory leaks.
* Unreleased references.
* Unbounded caches.
* Large in-memory collections.
* Excessive buffering.

Memory monitoring should be combined with heap profiling when investigating suspected memory leaks.

# 🗁 Monitoring CPU Usage

Node.js can measure CPU consumption using process CPU time.

Example:

```typescript
import process from "node:process";

function measureCpuUsage() {
  const start = process.cpuUsage();

  const startedAt = performance.now();

  return () => {
    const cpu = process.cpuUsage(start);

    const elapsedMs = performance.now() - startedAt;

    return {
      elapsedMs,
      userCpuMicroseconds: cpu.user,
      systemCpuMicroseconds: cpu.system,
    };
  };
}
```

The returned CPU values represent process CPU time, not a direct system-wide CPU percentage.

For accurate system utilization, use operating-system or container metrics and account for the available CPU quota.

# 🗁 Monitoring in Express

Prometheus metrics can be exposed through an HTTP endpoint.

Install:

```bash
npm install prom-client
```

Create metrics:

```typescript
import express from "express";
import {
  collectDefaultMetrics,
  Counter,
  Histogram,
  Registry,
} from "prom-client";

const app = express();

const registry = new Registry();

collectDefaultMetrics({
  register: registry,
});

const httpRequests = new Counter({
  name: "http_requests_total",
  help: "Total HTTP requests",
  labelNames: ["method", "route", "status"],
  registers: [registry],
});

const httpDuration = new Histogram({
  name: "http_request_duration_seconds",
  help: "HTTP request duration in seconds",
  labelNames: ["method", "route"],
  registers: [registry],
});
```

Create middleware:

```typescript
app.use((req, res, next) => {
  const end = httpDuration.startTimer();

  res.on("finish", () => {
    const route = req.route?.path ?? "unmatched";

    httpRequests.inc({
      method: req.method,
      route,
      status: String(res.statusCode),
    });

    end({
      method: req.method,
      route,
    });
  });

  next();
});
```

Expose the metrics endpoint:

```typescript
app.get("/metrics", async (req, res) => {
  res.setHeader(
    "Content-Type",
    registry.contentType,
  );

  res.end(await registry.metrics());
});
```

The endpoint produces metrics in Prometheus exposition format.

For production, consider route normalization, metrics endpoint access control, and limiting high-cardinality labels.

# 🗁 Prometheus

**Prometheus** is an open-source monitoring and alerting toolkit.

It collects time-series metrics from instrumented applications and infrastructure exporters.

Typical architecture:

```text
Backend Application
        │
        ▼
   /metrics Endpoint
        │
        ▼
    Prometheus
        │
        ├──────────► Alerting
        │
        ▼
     Grafana
        │
        ▼
    Dashboard
```

Important Prometheus concepts:

* Metrics.
* Time series.
* Labels.
* Scraping.
* Exporters.
* PromQL.
* Alerting rules.

Prometheus generally uses a pull-based model: it periodically scrapes metrics endpoints.

Example configuration:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: backend
    static_configs:
      - targets:
          - backend:3000
```

This configuration assumes that the backend is reachable from Prometheus using the service name `backend` on port `3000`.

# 🗁 Prometheus Metric Types

Prometheus supports several metric types.

**Counter**

A value that can only increase or reset when the process restarts.

Example:

```text
http_requests_total
```

Useful for:

* Total requests.
* Failed operations.
* Completed jobs.

**Gauge**

A value that can increase or decrease.

Example:

```text
active_database_connections
```

Useful for:

* Memory usage.
* CPU-related measurements.
* Active connections.
* Queue depth.

**Histogram**

Records observations in configurable buckets and provides a count and sum.

Example:

```text
http_request_duration_seconds
```

Useful for:

* Request duration.
* Query duration.
* Job execution time.

**Summary**

Calculates streaming quantiles over observations within the instrumented process.

Useful for certain latency-distribution measurements, although histograms are generally more suitable when aggregating across multiple instances.

# 🗁 PromQL Basics

PromQL is Prometheus's query language.

Examples:

**Total Request Count**

```promql
http_requests_total
```

**Request Rate**

```promql
rate(http_requests_total[5m])
```

**Error Rate**

```promql
rate(http_requests_total{status=~"5.."}[5m])
```

**Memory Usage**

```promql
process_resident_memory_bytes
```

**CPU Usage**

```promql
rate(process_cpu_seconds_total[5m])
```

These queries provide the foundation for monitoring application performance.

# 🗁 Grafana

**Grafana** is an open-source platform for visualizing and analyzing metrics, logs, and traces.

It supports data sources such as:

* Prometheus.
* Loki.
* Elasticsearch.
* OpenSearch.
* InfluxDB.
* PostgreSQL.

A backend monitoring dashboard may contain:

```text
┌────────────────────────────────────────┐
│          Backend Monitoring            │
├───────────────────┬────────────────────┤
│ Requests / Second │ Error Rate         │
├───────────────────┼────────────────────┤
│ Response Time     │ CPU Usage          │
├───────────────────┼────────────────────┤
│ Memory Usage      │ Database Connections│
├───────────────────┴────────────────────┤
│          Request Latency Graph         │
├────────────────────────────────────────┤
│          Error Rate Graph              │
└────────────────────────────────────────┘
```

Dashboards should prioritize actionable information rather than displaying every available metric.

# 🗁 Application Performance Monitoring

**Application Performance Monitoring (APM)** provides deeper visibility into application execution and performance.

APM platforms commonly collect:

* Request traces.
* Database query timing.
* External API timing.
* Error information.
* Service dependencies.
* Runtime metrics.

Popular APM platforms include:

* Datadog.
* New Relic.
* Dynatrace.
* Elastic APM.
* Grafana Cloud.
* Sentry.

APM tools help identify which component contributes most to request latency.

# 🗁 Database Monitoring

Databases are often critical performance bottlenecks.

Important database metrics include:

* Active connections.
* Idle connections.
* Connection pool saturation.
* Query duration.
* Slow query count.
* Lock waits.
* Deadlocks.
* Cache hit rate.
* Replication lag.
* Database storage usage.

Example PostgreSQL query:

```sql
SELECT
    state,
    COUNT(*) AS connections
FROM pg_stat_activity
GROUP BY state;
```

This groups PostgreSQL connections by their current state.

Monitoring should also include database-specific metrics and query plans when investigating performance issues.

# 🗁 Redis Monitoring

Redis monitoring helps identify cache and memory problems.

Important metrics include:

* Connected clients.
* Memory usage.
* Evicted keys.
* Expired keys.
* Cache hit and miss counts.
* Commands processed.
* Keyspace information.
* Replication health.

Useful command:

```bash
redis-cli INFO
```

Inspect memory:

```bash
redis-cli INFO memory
```

Inspect statistics:

```bash
redis-cli INFO stats
```

These commands provide useful diagnostic information about Redis.

# 🗁 Background Job Monitoring

Background processing systems need their own monitoring.

Important metrics include:

* Waiting jobs.
* Active jobs.
* Completed jobs.
* Failed jobs.
* Retried jobs.
* Processing duration.
* Queue depth.
* Oldest waiting job age.

Example:

```text
Order Queue

Waiting: 120
Active: 8
Completed: 15,000
Failed: 12
Oldest waiting job: 45 seconds
```

A growing queue depth may indicate that workers cannot process incoming jobs quickly enough.

Monitoring queue age is particularly useful because a queue can have a moderate number of jobs but still contain very old work.

# 🗁 Infrastructure Monitoring

Infrastructure monitoring provides visibility into the resources used by applications.

Common metrics include:

**CPU**

* CPU utilization.
* Load average.
* CPU throttling.
* Process CPU time.

**Memory**

* Used memory.
* Available memory.
* Swap usage.
* Container memory usage.
* Out-of-memory events.

**Disk**

* Disk utilization.
* Available storage.
* Read and write operations.
* Disk latency.

**Network**

* Incoming traffic.
* Outgoing traffic.
* Packet loss.
* Connection errors.
* Network throughput.

For containerized workloads, monitor container-specific limits and usage rather than relying only on host-level measurements.

# 🗁 Docker Monitoring

Docker provides information about container resource usage.

Inspect running containers:

```bash
docker ps
```

Monitor resource usage:

```bash
docker stats
```

Inspect a container:

```bash
docker inspect backend
```

These commands help identify:

* High CPU usage.
* Memory consumption.
* Container restarts.
* Configuration problems.

For production deployments, integrate container metrics with a centralized monitoring system.

# 🗁 Kubernetes Monitoring

Kubernetes monitoring covers cluster and workload health.

Important components include:

* Nodes.
* Pods.
* Deployments.
* Services.
* Persistent volumes.
* Container resource usage.
* Pod restart counts.

Useful commands:

```bash
kubectl get nodes
```

```bash
kubectl get pods -A
```

```bash
kubectl top nodes
```

```bash
kubectl top pods -A
```

The `kubectl top` commands require the Kubernetes Metrics Server or another compatible metrics API provider.

For larger environments, Prometheus and Grafana are commonly used to collect and visualize cluster metrics.

# 🗁 Alerting

Alerting notifies responsible teams when monitored conditions indicate a problem.

Examples:

* High error rate.
* Excessive response latency.
* Database unavailable.
* High memory consumption.
* Disk almost full.
* Background queue growing continuously.
* Application instances repeatedly restarting.

A good alert should explain:

* What happened.
* Which service is affected.
* How severe the problem is.
* When it started.
* What action may be required.

Example alert:

```text
Alert: High API Error Rate

Service: Backend API
Environment: Production
Condition: HTTP 5xx rate > 5%
Duration: 5 minutes
Severity: Critical
```

Alerts should be based on user impact and operational significance.

Avoid alerting on every temporary fluctuation.

# 🗁 Alerting with Prometheus

Prometheus supports alerting rules.

Example:

```yaml
groups:
  - name: backend-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          clamp_min(sum(rate(http_requests_total[5m])), 1)
          > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: Backend error rate is high
          description: More than 5% of requests are failing.
```

This rule detects a sustained server-error ratio above 5%.

Prometheus can send firing alerts to Alertmanager, which handles routing, grouping, deduplication, and notification integrations.

# 🗁 Monitoring Dashboards

A useful backend dashboard should provide an overview of application health.

Recommended sections:

**Application Overview**

* Request rate.
* Error rate.
* Response latency.
* Active requests.

**Runtime Overview**

* CPU usage.
* Memory usage.
* Event-loop delay.
* Process restarts.

**Database Overview**

* Active connections.
* Query latency.
* Slow queries.
* Connection pool usage.

**Cache Overview**

* Hit rate.
* Miss rate.
* Memory usage.
* Evictions.

**Background Processing**

* Queue depth.
* Active jobs.
* Failed jobs.
* Processing duration.

**Infrastructure**

* Container health.
* Disk usage.
* Network traffic.
* Node availability.

A dashboard should make unusual behavior easy to identify and support investigation.

# 🗁 Monitoring Node.js Event Loop

Node.js uses an event loop to coordinate asynchronous operations.

A blocked event loop can increase request latency even when CPU and memory usage appear reasonable.

Node.js provides `monitorEventLoopDelay` through the `node:perf_hooks` module.

Example:

```typescript
import {
  monitorEventLoopDelay,
} from "node:perf_hooks";

const histogram = monitorEventLoopDelay({
  resolution: 20,
});

histogram.enable();

setInterval(() => {
  console.log({
    minMs: histogram.min / 1e6,
    maxMs: histogram.max / 1e6,
    meanMs: histogram.mean / 1e6,
    p99Ms: histogram.percentile(99) / 1e6,
  });

  histogram.reset();
}, 10_000);
```

Event-loop delay is measured in nanoseconds by this API, so the example converts values into milliseconds.

High event-loop delay can indicate:

* CPU-intensive synchronous operations.
* Large JSON serialization.
* Blocking filesystem operations.
* Expensive computation.
* Long-running callbacks.

# 🗁 Distributed Tracing and Monitoring

Distributed tracing tracks requests as they travel across multiple services.

Example:

```text
Client
  │
  ▼
API Gateway
  │
  ▼
Order Service
  │
  ├──────────────► Database
  │
  ▼
Payment Service
  │
  ▼
External Payment API
```

A trace consists of spans representing individual operations.

Tracing helps identify:

* Slow services.
* Failed dependencies.
* Database latency.
* External API delays.
* Cross-service failures.

Monitoring tells you that latency increased.

Distributed tracing helps identify where that latency occurred.

# 🗁 OpenTelemetry

**OpenTelemetry (OTel)** is an open-source observability framework for collecting and exporting telemetry data.

It supports:

* Metrics.
* Logs.
* Distributed traces.

OpenTelemetry provides APIs, SDKs, instrumentation libraries, and semantic conventions.

It can export telemetry to compatible observability platforms.

Example architecture:

```text
Node.js Application
        │
        ▼
 OpenTelemetry SDK
        │
        ▼
OpenTelemetry Collector
        │
        ├──────────────► Metrics Backend
        │
        ├──────────────► Trace Backend
        │
        └──────────────► Log Backend
```

OpenTelemetry helps standardize telemetry collection across different services and technologies.

# 🗁 Monitoring Security and Privacy

Monitoring data can contain sensitive information.

Examples include:

* User identifiers.
* IP addresses.
* Request metadata.
* Internal service names.
* Database information.
* Authentication-related events.

Best practices:

* Avoid collecting passwords and access tokens.
* Restrict dashboard access.
* Protect monitoring endpoints.
* Apply data retention policies.
* Avoid unnecessary personal information.
* Secure telemetry transmission.
* Protect alerting integrations.
* Audit administrative access.

Monitoring infrastructure should be treated as part of the production security boundary.

# 🗁 Common Monitoring Mistakes

**Monitoring Only CPU and Memory**

Application failures can happen even when infrastructure resources appear healthy.

Monitor request latency, error rates, dependencies, and business operations.

**Ignoring Percentiles**

Average response time can hide slow requests.

Monitor p95 and p99 latency where appropriate.

**Creating Too Many Alerts**

Excessive alerts lead to alert fatigue.

Prioritize actionable conditions.

**Ignoring Business Metrics**

Infrastructure can be healthy while important business operations are failing.

Monitor critical workflows such as payments and order processing.

**Using High-Cardinality Labels**

Labels containing unique request IDs or arbitrary user identifiers can create enormous time-series counts.

Keep metric labels bounded.

**Monitoring Without Action**

A dashboard is not useful if nobody responds to important problems.

Define alert ownership and incident procedures.

**Ignoring Monitoring-System Health**

Monitoring systems can themselves fail.

Track collection failures, missing data, and alert delivery problems.

# 🗁 Best Practices

* Monitor the Four Golden Signals.
* Use RED for request-driven services.
* Use USE for infrastructure resources.
* Track p50, p95, and p99 latency.
* Define meaningful SLIs and SLOs.
* Monitor application and infrastructure resources.
* Monitor databases, caches, and message queues.
* Track Node.js event-loop delay.
* Use Prometheus-compatible metrics where appropriate.
* Build actionable Grafana dashboards.
* Use centralized alert management.
* Avoid high-cardinality metric labels.
* Protect monitoring endpoints and dashboards.
* Monitor the health of monitoring infrastructure.
* Combine logs, metrics, and traces.
* Review alert quality and SLO performance regularly.

# 🗁 Practical Exercises

**Exercise: Collect Node.js Metrics**

Create a monitoring module that records:

* Process uptime.
* Memory usage.
* CPU time.
* Node.js version.
* Event-loop delay.

**Exercise: Add Express Metrics**

Use `prom-client` to collect:

* Total HTTP requests.
* HTTP error counts.
* Request duration.
* Active requests.

Expose a `/metrics` endpoint.

**Exercise: Set Up Prometheus**

Run Prometheus using Docker Compose.

Configure it to scrape metrics from your backend.

**Exercise: Build a Grafana Dashboard**

Connect Grafana to Prometheus.

Create panels for:

* Request rate.
* Error rate.
* p95 latency.
* CPU usage.
* Memory usage.

**Exercise: Monitor PostgreSQL**

Collect database connection counts and query performance metrics.

Identify slow queries and connection pool saturation.

**Exercise: Monitor Redis**

Collect memory usage, cache hits, cache misses, and connected clients.

**Exercise: Monitor Background Jobs**

Track waiting jobs, completed jobs, failed jobs, and processing duration.

Create an alert for a continuously growing queue.

**Exercise: Configure Alerting**

Create alerts for:

* High HTTP error rate.
* High request latency.
* High memory usage.
* Database connection exhaustion.

**Exercise: Monitor a Kubernetes Application**

Deploy your backend to Kubernetes.

Inspect Pod restarts, resource usage, and application metrics.

**Exercise: Define an SLO**

Define an availability objective for your API.

Calculate the corresponding error budget over a 30-day period.

**Exercise: Investigate a Performance Incident**

Simulate an increase in API latency.

Use metrics, logs, and traces to identify the bottleneck.

# 🗁 Key Takeaways

* Monitoring continuously tracks application and infrastructure behavior.
* Metrics provide numerical measurements over time.
* The Four Golden Signals are latency, traffic, errors, and saturation.
* RED is useful for monitoring services.
* USE is useful for monitoring infrastructure resources.
* Percentiles reveal latency distribution more effectively than averages alone.
* SLIs measure service behavior, while SLOs define reliability targets.
* SLAs represent formal service commitments.
* Error budgets help balance reliability and development speed.
* Prometheus collects time-series metrics.
* Grafana visualizes monitoring data.
* APM and distributed tracing help investigate application performance.
* Database, cache, queue, and event-loop monitoring improve backend visibility.
* Effective alerting should focus on actionable conditions.
* Monitoring works best when combined with logging and distributed tracing.

# 🗁 Further Reading

* [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
* [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
* [Prometheus Documentation](https://prometheus.io/docs/)
* [PromQL Documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/)
* [Grafana Documentation](https://grafana.com/docs/)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
* [Node.js Process API](https://nodejs.org/api/process.html)
* [Prometheus Node.js Client](https://github.com/siimon/prom-client)
* [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
