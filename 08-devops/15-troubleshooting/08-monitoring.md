# Monitoring Troubleshooting

Monitoring troubleshooting is the process of identifying and resolving problems that prevent infrastructure, applications, and services from being monitored correctly.

Monitoring systems collect and analyze operational data to provide visibility into system health, performance, availability, and resource utilization.

Common monitoring components include:

* Metrics collection.
* Monitoring agents.
* Exporters.
* Metrics storage.
* Time-series databases.
* Dashboards.
* Alerting systems.
* Health checks.
* Service discovery.
* Monitoring integrations.

A monitoring failure can create blind spots in production environments. An application may be unavailable while dashboards continue displaying old data, or an alert may fail to notify the responsible team.

Typical monitoring problems include:

* Monitoring targets are down.
* Metrics are missing.
* Exporters are unavailable.
* Prometheus cannot scrape targets.
* Service discovery fails.
* PromQL queries return unexpected results.
* Grafana dashboards display no data.
* Alerts do not fire.
* Alert notifications are not delivered.
* Monitoring agents consume excessive resources.
* Health checks report incorrect status.
* Monitoring data becomes stale.
* Time synchronization problems affect metric correlation.

Effective troubleshooting requires validating the entire monitoring pipeline rather than investigating dashboards alone.

# 🗁 Monitoring Architecture

A typical monitoring architecture consists of monitored systems, exporters, a metrics collection system, storage, visualization, and alerting.

```mermaid
flowchart TD
    A["Applications and Infrastructure"] --> B["Exporters and Monitoring Agents"]
    B --> C["Metrics Collection"]
    C --> D["Time-Series Storage"]
    D --> E["Query Engine"]
    E --> F["Grafana Dashboards"]
    E --> G["Alert Evaluation"]
    G --> H["Alertmanager"]
    H --> I["Email / Chat / Incident Platform"]
```

Each component introduces a potential failure point.

| Component | Common failure |
|---|---|
| Application | Metrics endpoint unavailable |
| Exporter | Process stopped |
| Monitoring agent | Collection failure |
| Service discovery | Target not discovered |
| Prometheus | Scrape failure |
| Time-series database | Storage problems |
| PromQL | Incorrect query |
| Grafana | Data source unavailable |
| Alertmanager | Notification delivery failure |
| Health checks | Incorrect health status |

# 🗁 Initial Diagnostic Commands

Start by identifying the affected monitoring component.

Check system resource utilization:

```bash
top
```

Inspect memory:

```bash
free -h
```

Inspect disk space:

```bash
df -h
```

Inspect filesystem inode usage:

```bash
df -i
```

Inspect network connections:

```bash
ss -tulpn
```

Check running services:

```bash
systemctl --failed
```

Inspect a monitoring service:

```bash
sudo systemctl status prometheus
```

Inspect recent service logs:

```bash
sudo journalctl -u prometheus -n 100
```

Follow service logs:

```bash
sudo journalctl -u prometheus -f
```

Inspect application endpoints:

```bash
curl -v http://localhost:9090/-/healthy
```

Check whether a metrics endpoint responds:

```bash
curl -v http://localhost:9100/metrics
```

These commands help distinguish application failures, network failures, service failures, and resource exhaustion.

# 🗁 Troubleshooting Prometheus

<text>Prometheus</text> is a monitoring and alerting toolkit that collects metrics from configured targets and stores them as time-series data.

Common Prometheus problems include:

* Prometheus service unavailable.
* Targets marked as down.
* Scrape failures.
* Invalid configuration.
* Missing metrics.
* Storage exhaustion.
* High memory consumption.
* Query performance problems.
* Alert evaluation failures.

Check the service:

```bash
sudo systemctl status prometheus
```

Check whether the HTTP endpoint responds:

```bash
curl http://localhost:9090/-/healthy
```

Check Prometheus readiness:

```bash
curl http://localhost:9090/-/ready
```

Inspect recent logs:

```bash
sudo journalctl -u prometheus -n 100 --no-pager
```

Validate the Prometheus configuration:

```bash
promtool check config /etc/prometheus/prometheus.yml
```

Inspect the Prometheus command-line arguments and configuration file path:

```bash
ps aux | grep '[p]rometheus'
```

Check whether Prometheus is listening:

```bash
sudo ss -tulpn | grep ':9090'
```

If the service fails after a configuration change:

1. Inspect the configuration file.
2. Run `promtool check config`.
3. Review service logs.
4. Correct the invalid configuration.
5. Reload or restart Prometheus.
6. Verify the readiness endpoint.

# 🗁 Troubleshooting Prometheus Targets

Prometheus targets represent endpoints from which Prometheus collects metrics.

A target may appear as `DOWN` when Prometheus cannot successfully scrape its metrics endpoint.

Inspect targets through the Prometheus interface:

```text
http://localhost:9090/targets
```

Query target health:

```promql
up
```

Filter a specific job:

```promql
up{job="node-exporter"}
```

Interpretation:

| Value | Meaning |
|---|---|
| `1` | Target scrape succeeded |
| `0` | Target scrape failed |
| No series | Target may not be configured, discovered, or retained |

Inspect the target endpoint directly:

```bash
curl http://192.168.1.20:9100/metrics
```

Common causes:

* Exporter process stopped.
* Incorrect target address.
* Incorrect port.
* Firewall blocking traffic.
* DNS resolution failure.
* Incorrect scrape path.
* TLS configuration mismatch.
* Authentication failure.
* Network routing problem.

Example Prometheus configuration:

```yaml
scrape_configs:
  - job_name: node-exporter
    scrape_interval: 15s
    static_configs:
      - targets:
          - "192.168.1.20:9100"
          - "192.168.1.21:9100"
```

After changing the configuration, validate it:

```bash
promtool check config /etc/prometheus/prometheus.yml
```

Check whether the target becomes healthy after reloading the configuration.

# 🗁 Troubleshooting Node Exporter

Node Exporter exposes hardware and operating system metrics for Prometheus.

Typical problems include:

* Exporter service stopped.
* Port unavailable.
* Metrics endpoint inaccessible.
* Permission restrictions.
* Incorrect service configuration.
* Exporter process crashing.

Check the service:

```bash
sudo systemctl status prometheus-node-exporter
```

Depending on the installation, the service may be named:

```bash
sudo systemctl status node_exporter
```

Check the listening port:

```bash
sudo ss -tulpn | grep ':9100'
```

Inspect metrics:

```bash
curl http://localhost:9100/metrics
```

Check exporter logs:

```bash
sudo journalctl -u prometheus-node-exporter -n 100
```

Test an important metric:

```bash
curl -s http://localhost:9100/metrics | grep node_cpu_seconds_total
```

If the endpoint is unavailable:

1. Verify the exporter binary exists.
2. Inspect service configuration.
3. Verify the listening address and port.
4. Check firewall rules.
5. Inspect service logs.
6. Restart the exporter if appropriate.

Example systemd service status check:

```bash
sudo systemctl is-active prometheus-node-exporter
```

# 🗁 Troubleshooting Missing Metrics

Missing metrics can indicate a collection failure, incorrect metric name, exporter limitation, or unexpected metric labels.

Common causes:

* Target is down.
* Metric is not exposed by the exporter.
* Scrape configuration excludes the metric.
* Metric name changed.
* Incorrect label filters.
* Time range is incorrect.
* Metric retention has expired.
* Scrape interval is too long for the expected observation.

Start with a broad query:

```promql
up
```

Inspect available metric names through Prometheus autocomplete or its metrics interface.

Query a specific metric:

```promql
node_memory_MemAvailable_bytes
```

Inspect the number of available series:

```promql
count(node_memory_MemAvailable_bytes)
```

Inspect all metrics associated with a job:

```promql
{job="node-exporter"}
```

Verify the raw exporter output:

```bash
curl -s http://localhost:9100/metrics
```

If a metric exists at the exporter but not in Prometheus, inspect scrape configuration, target health, relabeling rules, and scrape logs.

If the metric does not exist at the exporter, investigate exporter configuration and supported collectors.

# 🗁 Troubleshooting Scrape Failures

A scrape failure occurs when Prometheus cannot collect metrics from a configured target successfully.

Important scrape-related metrics include:

```promql
up
```

Scrape duration:

```promql
scrape_duration_seconds
```

Scraped sample count:

```promql
scrape_samples_scraped
```

Scrape failures by job:

```promql
sum by (job) (up == 0)
```

Common causes:

* Target response timeout.
* Network latency.
* Exporter overload.
* Invalid HTTP response.
* Incorrect metrics path.
* TLS certificate problems.
* Authentication failure.
* Scrape timeout shorter than response time.

Example scrape configuration:

```yaml
scrape_configs:
  - job_name: node-exporter
    scrape_interval: 15s
    scrape_timeout: 10s
    metrics_path: /metrics
    static_configs:
      - targets:
          - "localhost:9100"
```

The scrape timeout must not exceed the scrape interval.

Do not immediately increase timeouts without investigating slow endpoints. A slow exporter may indicate an underlying performance problem.

# 🗁 Troubleshooting PromQL Queries

PromQL is the query language used to retrieve and analyze Prometheus time-series data.

Incorrect queries can produce empty results, misleading calculations, or unexpected aggregation.

Common problems:

* Incorrect metric names.
* Incorrect label selectors.
* Wrong aggregation.
* Missing time ranges.
* Counter metrics used incorrectly.
* Unexpected label cardinality.
* Division by zero.
* Incorrect rate windows.

Check whether the metric exists:

```promql
node_cpu_seconds_total
```

Filter by a specific job:

```promql
node_cpu_seconds_total{job="node-exporter"}
```

Calculate CPU usage:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

Calculate memory utilization:

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

Calculate incoming network traffic:

```promql
rate(node_network_receive_bytes_total[5m])
```

Inspect query execution time and returned series count when investigating expensive queries.

Useful practices:

* Verify metric names before building complex queries.
* Check label names and values.
* Use `rate()` for counter rates.
* Choose suitable range windows.
* Avoid unnecessary high-cardinality queries.
* Test expressions incrementally.

# 🗁 Troubleshooting Metric Cardinality

Metric cardinality refers to the number of distinct time series created by metric names and their label combinations.

High cardinality can increase memory consumption, storage usage, and query execution costs.

Common causes:

* User IDs used as labels.
* Request IDs used as labels.
* Unbounded URL paths.
* Dynamic session identifiers.
* Excessive label combinations.
* Application-generated labels with unlimited values.

Inspect active series:

```promql
prometheus_tsdb_head_series
```

Inspect memory usage:

```promql
process_resident_memory_bytes{job="prometheus"}
```

Inspect the number of series by metric name:

```promql
topk(
  10,
  count by (__name__) ({__name__!=""})
)
```

Reduce unnecessary labels at the instrumentation or collection layer.

Prefer bounded labels such as:

```text
method="GET"
status="200"
route="/users/{id}"
```

Avoid unbounded values such as:

```text
user_id="928372"
request_id="a8f9d2..."
```

Use logs or traces for high-cardinality diagnostic details instead of turning every identifier into a metric label.

# 🗁 Troubleshooting Prometheus Storage

Prometheus stores time-series data on disk.

Storage problems can result in unavailable metrics, service failures, or degraded query performance.

Common causes:

* Disk space exhaustion.
* High metric cardinality.
* Excessive retention period.
* Large scrape volumes.
* Filesystem permission problems.
* Storage corruption.
* Insufficient I/O performance.

Inspect disk usage:

```bash
df -h
```

Inspect the Prometheus data directory:

```bash
sudo du -sh /var/lib/prometheus
```

Inspect filesystem permissions:

```bash
ls -ld /var/lib/prometheus
```

Check Prometheus storage-related metrics:

```promql
prometheus_tsdb_storage_blocks_bytes
```

```promql
prometheus_tsdb_head_series
```

Configure retention limits where appropriate:

```bash
prometheus \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=15d \
  --storage.tsdb.retention.size=20GB
```

The actual service configuration may use systemd arguments rather than a direct shell command.

Do not manually delete active TSDB files to free space. Use supported retention and storage management mechanisms, and preserve backups when investigating storage corruption.

# 🗁 Troubleshooting Grafana

<text>Grafana</text> provides dashboards and visualization for monitoring data.

Common Grafana problems include:

* Web interface unavailable.
* Data source connection failure.
* Dashboards displaying no data.
* Authentication problems.
* Incorrect dashboard variables.
* Query errors.
* Missing plugins.
* Slow dashboard loading.
* Alerting configuration errors.

Check the service:

```bash
sudo systemctl status grafana-server
```

Inspect logs:

```bash
sudo journalctl -u grafana-server -n 100
```

Check the HTTP endpoint:

```bash
curl http://localhost:3000/api/health
```

Check whether the port is listening:

```bash
sudo ss -tulpn | grep ':3000'
```

If Grafana is unavailable:

1. Verify the service status.
2. Inspect Grafana logs.
3. Check port availability.
4. Verify configuration.
5. Check disk and memory usage.
6. Restart the service only after identifying the likely cause.

# 🗁 Troubleshooting Grafana Data Sources

A Grafana data source connects Grafana to a metrics, logs, or other data backend.

For Prometheus, a common data source URL is:

```text
http://localhost:9090
```

When Grafana and Prometheus run in separate containers, `localhost` refers to the Grafana container itself, not the Prometheus container.

Use a reachable service hostname or network address instead.

Example:

```text
http://prometheus:9090
```

Common data source failures:

* Incorrect URL.
* DNS resolution failure.
* Network isolation.
* Prometheus unavailable.
* Authentication failure.
* TLS certificate validation error.
* Incorrect proxy configuration.

Test connectivity from the Grafana environment:

```bash
curl -v http://prometheus:9090/-/ready
```

Check the data source configuration in Grafana.

Use Grafana's data source test function to identify connection and query errors.

# 🗁 Troubleshooting Grafana Dashboards

Dashboards may display no data even when Prometheus is collecting metrics successfully.

Common causes:

* Incorrect dashboard query.
* Wrong data source.
* Invalid time range.
* Dashboard variables returning no values.
* Incorrect label filters.
* Missing metric names.
* Incorrect panel transformations.
* Time synchronization problems.

Troubleshooting procedure:

1. Open the affected dashboard.
2. Inspect the selected time range.
3. Open the problematic panel.
4. Inspect its query.
5. Run the query directly in Prometheus.
6. Verify the selected data source.
7. Inspect dashboard variables.
8. Review panel transformations.
9. Check browser and Grafana logs when necessary.

Test a basic query:

```promql
up
```

If the basic query works but the dashboard query does not, investigate the panel expression and its variables.

# 🗁 Troubleshooting Monitoring Alerts

Monitoring alerts notify teams when defined conditions indicate a problem.

Alerts may fail because of incorrect expressions, missing time-series data, invalid thresholds, or notification configuration.

Common problems:

* Alert never fires.
* Alert fires continuously.
* Alert enters pending state unexpectedly.
* Alert resolves too early.
* Alert notifications are missing.
* Duplicate notifications.
* Incorrect alert labels or annotations.

Example Prometheus alert rule:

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
          summary: "Instance is unavailable"
          description: "Instance {{ $labels.instance }} is down."
```

Validate alert rules:

```bash
promtool check rules /etc/prometheus/rules/*.yml
```

Inspect loaded rules:

```text
http://localhost:9090/rules
```

Inspect active alerts:

```text
http://localhost:9090/alerts
```

Check:

* The expression returns the expected series.
* The threshold is correct.
* The `for` duration is appropriate.
* The rule file is loaded.
* The alert labels and annotations are valid.
* The alerting pipeline is operational.

# 🗁 Troubleshooting Alertmanager

Alertmanager handles alert grouping, deduplication, silencing, inhibition, and notification routing.

Common problems:

* Alertmanager service unavailable.
* Prometheus cannot reach Alertmanager.
* Invalid routing configuration.
* Incorrect receiver configuration.
* Notification delivery failure.
* Incorrect grouping.
* Alerts silenced unintentionally.

Check service status:

```bash
sudo systemctl status alertmanager
```

Check the API health endpoint:

```bash
curl http://localhost:9093/-/healthy
```

Inspect logs:

```bash
sudo journalctl -u alertmanager -n 100
```

Validate configuration:

```bash
amtool check-config /etc/alertmanager/alertmanager.yml
```

Inspect Alertmanager status:

```bash
amtool alert query
```

Inspect active silences:

```bash
amtool silence query
```

Example routing configuration:

```yaml
route:
  receiver: default
  group_by:
    - alertname
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: default
```

A valid configuration does not guarantee successful notification delivery. Check the receiver integration, credentials, network connectivity, and external provider response.

# 🗁 Troubleshooting Notification Delivery

Notification failures can occur even when alerts are firing correctly.

Common causes:

* Invalid SMTP configuration.
* Incorrect recipient address.
* Authentication failure.
* Firewall restrictions.
* External service outage.
* API token expiration.
* Incorrect notification routing.
* Rate limiting.
* Provider rejection.

Check the notification component logs.

For SMTP integrations, verify:

* SMTP hostname.
* Port.
* TLS requirements.
* Authentication credentials.
* Sender address.
* Recipient address.

For webhook integrations, verify:

* Endpoint URL.
* HTTP status code.
* Authentication headers.
* Request payload.
* Network connectivity.
* Receiver application logs.

Do not expose notification credentials in troubleshooting logs or shell commands.

# 🗁 Troubleshooting Monitoring Agents

Monitoring agents collect system or application metrics and send them to a monitoring backend.

Examples include:

* Node Exporter.
* Telegraf.
* Datadog Agent.
* Zabbix Agent.
* OpenTelemetry Collector.

Common agent problems:

* Agent process stopped.
* Incorrect configuration.
* Missing permissions.
* Network connectivity failure.
* Invalid credentials.
* Unsupported metrics.
* Excessive CPU or memory usage.
* Incorrect collection intervals.

Check a service:

```bash
sudo systemctl status telegraf
```

Inspect logs:

```bash
sudo journalctl -u telegraf -n 100
```

Check listening ports:

```bash
sudo ss -tulpn
```

Validate the agent configuration using its supported validation command.

For OpenTelemetry Collector, for example:

```bash
otelcol validate --config=/etc/otelcol/config.yaml
```

The exact executable and configuration path depend on the installed distribution.

# 🗁 Troubleshooting Health Checks

Health checks determine whether applications and services are operating correctly.

A health check may be:

* Liveness check.
* Readiness check.
* Startup check.
* Dependency check.
* Synthetic availability check.

Common problems:

* Incorrect health endpoint.
* Incorrect expected HTTP status.
* Health check timeout.
* Dependency unavailable.
* Authentication requirement.
* Incorrect probe interval.
* Overly aggressive failure threshold.

Test an HTTP health endpoint:

```bash
curl -i http://localhost:8080/health
```

Check response time:

```bash
curl -s -o /dev/null \
  -w '%{http_code} %{time_total}\n' \
  http://localhost:8080/health
```

Inspect response details:

```bash
curl -v http://localhost:8080/health
```

A health endpoint should accurately represent the condition it is intended to measure.

For example, readiness should indicate whether an application can accept traffic, while liveness should indicate whether the process should continue running.

Avoid making liveness checks depend on every external service. A temporary database outage should not automatically cause an otherwise healthy application process to restart repeatedly.

# 🗁 Troubleshooting Monitoring Network Problems

Monitoring systems depend on communication between exporters, collectors, storage systems, dashboards, and notification providers.

Common problems:

* Firewall restrictions.
* Incorrect routing.
* DNS resolution failures.
* Port conflicts.
* TLS certificate errors.
* Network segmentation.
* Container network isolation.
* Proxy misconfiguration.

Inspect listening ports:

```bash
sudo ss -tulpn
```

Test a TCP endpoint:

```bash
nc -vz 192.168.1.20 9100
```

Test HTTP connectivity:

```bash
curl -v http://192.168.1.20:9100/metrics
```

Check DNS resolution:

```bash
getent hosts prometheus.example.local
```

Inspect routing:

```bash
ip route
```

For containerized monitoring systems, verify that containers share the required network and that service names resolve correctly.

# 🗁 Troubleshooting Time Synchronization

Monitoring systems rely on timestamps to correlate metrics, logs, traces, and alerts.

Incorrect system clocks can cause:

* Metrics appearing outside the expected time range.
* Incorrect event ordering.
* Misleading alert evaluations.
* Confusing log correlations.
* Authentication and TLS problems.
* Inconsistent distributed system observations.

Check system time:

```bash
date
```

Inspect synchronization:

```bash
timedatectl status
```

Inspect the active time synchronization service:

```bash
systemctl status chronyd
```

On systems using systemd-timesyncd:

```bash
systemctl status systemd-timesyncd
```

Check chrony synchronization:

```bash
chronyc tracking
```

Use a consistent time synchronization strategy across infrastructure nodes.

UTC is generally preferable for server-side logging and cross-system operational analysis.

# 🗁 Troubleshooting Resource Consumption

Monitoring components can consume significant resources when collecting large volumes of metrics or processing expensive queries.

Symptoms include:

* High CPU usage.
* Memory exhaustion.
* Slow dashboard loading.
* Scrape delays.
* Query timeouts.
* Disk saturation.
* Monitoring service restarts.

Inspect processes:

```bash
ps aux --sort=-%cpu | head
```

Inspect memory-intensive processes:

```bash
ps aux --sort=-%mem | head
```

Inspect disk usage:

```bash
df -h
```

Inspect Prometheus memory:

```promql
process_resident_memory_bytes{job="prometheus"}
```

Investigate:

* Metric cardinality.
* Scrape frequency.
* Number of monitored targets.
* Expensive PromQL expressions.
* Dashboard refresh intervals.
* Retention settings.
* Storage throughput.

Optimize collection and query design before simply increasing server resources.

# 🗁 Monitoring Troubleshooting Workflow

```mermaid
flowchart TD
    A["Monitoring Problem Detected"] --> B["Identify Affected Component"]
    B --> C["Check Service Status"]
    C --> D{"Service Running?"}
    D -->|No| E["Inspect Logs and Service Configuration"]
    D -->|Yes| F["Test Network and Endpoint"]
    E --> G["Identify Root Cause"]
    F --> H{"Endpoint Accessible?"}
    H -->|No| I["Investigate Network, Firewall, and Authentication"]
    H -->|Yes| J["Inspect Metrics and Queries"]
    I --> G
    J --> K{"Expected Data Available?"}
    K -->|No| L["Inspect Collection and Exporter Configuration"]
    K -->|Yes| M["Inspect Dashboards and Alerting"]
    L --> G
    M --> N{"Visualization and Notifications Correct?"}
    N -->|No| O["Correct Query, Dashboard, or Routing"]
    N -->|Yes| P["Verify Monitoring Pipeline"]
    O --> G
    G --> Q["Apply Targeted Fix"]
    Q --> R["Retest Affected Component"]
    R --> S{"Problem Resolved?"}
    S -->|No| C
    S -->|Yes| P
```

# 🗁 Practical Troubleshooting Scenarios

**Scenario 1: Prometheus reports a target as DOWN**

Symptoms:

```text
UP = 0
```

Investigation:

```bash
curl -v http://192.168.1.20:9100/metrics
nc -vz 192.168.1.20 9100
sudo systemctl status prometheus-node-exporter
```

Possible resolution:

* Start the exporter service.
* Correct the target address.
* Open the required firewall port.
* Correct the scrape path.
* Fix network routing.

**Scenario 2: Grafana dashboard displays no data**

Symptoms:

* Dashboard loads.
* Panels show `No data`.
* Prometheus appears operational.

Investigation:

```promql
up
```

Then inspect the panel's original query and selected data source.

Possible resolution:

* Correct the data source URL.
* Fix label filters.
* Adjust the dashboard time range.
* Correct dashboard variables.
* Verify the required metric exists.

**Scenario 3: Alert is firing but no notification arrives**

Symptoms:

* Prometheus shows an active alert.
* Alertmanager receives the alert.
* No email or webhook notification arrives.

Investigation:

```bash
amtool alert query
amtool silence query
sudo journalctl -u alertmanager -n 100
```

Possible resolution:

* Correct receiver configuration.
* Verify notification credentials.
* Check routing and inhibition rules.
* Check network connectivity.
* Investigate external provider responses.

**Scenario 4: Prometheus memory usage is continuously increasing**

Symptoms:

* Prometheus consumes increasing memory.
* Queries become slower.
* Monitoring service may restart.

Investigation:

```promql
prometheus_tsdb_head_series
```

```promql
prometheus_tsdb_head_samples_appended_total
```

Possible resolution:

* Identify high-cardinality metrics.
* Remove unnecessary labels.
* Reduce excessive scrape volume.
* Optimize instrumentation.
* Review recording rules and query patterns.
* Adjust resources based on measured requirements.

**Scenario 5: Metrics appear with incorrect timestamps**

Symptoms:

* Recent metrics appear outside the expected time range.
* Dashboard timelines look inconsistent.
* Alerts evaluate unexpectedly.

Investigation:

```bash
date
timedatectl status
chronyc tracking
```

Possible resolution:

* Restore time synchronization.
* Correct time service configuration.
* Verify clock consistency across monitored systems.

# 🗁 Monitoring Troubleshooting Checklist

* [ ] Identify the affected monitoring component.
* [ ] Verify service status.
* [ ] Inspect recent service logs.
* [ ] Check CPU, memory, disk, and inode usage.
* [ ] Verify listening ports.
* [ ] Test network connectivity.
* [ ] Validate DNS resolution.
* [ ] Verify exporter availability.
* [ ] Inspect Prometheus target health.
* [ ] Validate Prometheus configuration.
* [ ] Check scrape failures and timeouts.
* [ ] Confirm required metrics exist.
* [ ] Validate PromQL expressions.
* [ ] Inspect metric cardinality.
* [ ] Verify Prometheus storage health.
* [ ] Test Grafana data sources.
* [ ] Inspect dashboard queries and variables.
* [ ] Validate alert rules.
* [ ] Check Alertmanager routing and silences.
* [ ] Verify notification delivery.
* [ ] Inspect health check behavior.
* [ ] Verify system time synchronization.
* [ ] Retest the complete monitoring pipeline.
* [ ] Document the root cause and corrective action.

# 🗁 Best Practices

* Monitor the monitoring infrastructure itself.
* Use meaningful service and target labels.
* Keep metric cardinality under control.
* Establish appropriate scrape intervals.
* Monitor exporter availability.
* Validate configuration before deployment.
* Maintain suitable data retention policies.
* Use reliable time synchronization.
* Keep dashboards focused on operational questions.
* Test alert delivery regularly.
* Avoid noisy and redundant alerts.
* Define clear alert ownership and severity.
* Use recording rules for frequently evaluated expensive queries.
* Protect monitoring endpoints and credentials.
* Maintain backups of important monitoring configurations.
* Document monitoring dependencies and recovery procedures.
* Test monitoring behavior during infrastructure failures.

# 🗁 Summary

Monitoring troubleshooting requires validating the complete observability pipeline, from metric generation and collection to storage, querying, dashboards, and alert delivery.

The most useful diagnostic tools include:

* `systemctl` for service management.
* `journalctl` for service logs.
* `curl` for endpoint testing.
* `ss` for listening ports.
* `promtool` for Prometheus configuration and rule validation.
* `amtool` for Alertmanager inspection.
* PromQL for querying metrics.
* Grafana's data source and panel tools for visualization debugging.
* `timedatectl` and `chronyc` for time synchronization.

A reliable monitoring system must not only collect data but also detect failures accurately, display trustworthy information, and deliver actionable notifications.
