# Prometheus Targets

Prometheus targets are the endpoints from which Prometheus collects metrics. A target typically exposes an HTTP metrics endpoint that Prometheus periodically scrapes.

Targets are central to Prometheus service discovery, monitoring configuration, and metric collection.

A target can represent an application, server, database, container platform, exporter, or any service that exposes metrics in a supported format.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Prometheus targets are.
* How scrape targets work.
* The relationship between jobs and instances.
* Static target configuration.
* Service discovery mechanisms.
* Target labels and relabeling.
* Scrape intervals and timeouts.
* Target health and troubleshooting.
* Monitoring dynamic infrastructure.

# 🗁 Understanding Prometheus Targets

### 🖆 What Is a Target?

A target is an endpoint that Prometheus monitors by collecting metrics from it.

Example targets:

| Target | Metrics endpoint |
|---|---|
| Node Exporter | `server-01:9100/metrics` |
| Application | `app-server:3000/metrics` |
| Prometheus | `localhost:9090/metrics` |
| Custom exporter | `exporter:9200/metrics` |

Prometheus periodically sends HTTP requests to these endpoints and stores the returned metrics.

### 🖆 Scraping

Scraping is the process through which Prometheus retrieves metrics from targets.

A typical scraping cycle:

1. Prometheus discovers configured targets.
2. Prometheus determines each target's scrape endpoint.
3. Prometheus sends an HTTP request.
4. The target returns metric samples.
5. Prometheus validates and ingests the samples.
6. Prometheus makes the collected metrics available for querying.

```mermaid
flowchart TD
    A[Prometheus Server] --> B[Target Discovery]
    B --> C[Scrape Configuration]
    C --> D[HTTP Request]
    D --> E[Metrics Endpoint]
    E --> F[Metric Response]
    F --> G[Time-Series Database]
    G --> H[PromQL Queries]
```

### 🖆 Pull-Based Monitoring

Prometheus primarily uses a pull-based monitoring model.

This means Prometheus initiates requests to targets instead of requiring every application to continuously push metrics into the server.

Advantages include:

* Centralized collection control.
* Easier target health monitoring.
* Consistent scrape intervals.
* Direct inspection of target endpoints.
* Dynamic service discovery.

Applications and exporters generally expose metrics through HTTP endpoints.

# 🗁 Jobs and Instances

### 🖆 What Is a Job?

A job represents a collection of targets that perform a similar monitoring role.

Examples:

* `node-exporter`
* `application`
* `database`
* `nginx`
* `prometheus`

A job groups related targets under a common configuration.

### 🖆 What Is an Instance?

An instance is an individual scrape target within a job.

Example:

```yaml
scrape_configs:
  - job_name: node-exporter
    static_configs:
      - targets:
          - server-01:9100
          - server-02:9100
          - server-03:9100
```

This configuration defines:

* One job: `node-exporter`.
* Three instances: `server-01:9100`, `server-02:9100`, and `server-03:9100`.

Prometheus automatically attaches the `job` and `instance` labels to scraped metrics unless the corresponding labels are deliberately changed through configuration or relabeling.

Example:

```text
up{
  job="node-exporter",
  instance="server-01:9100"
} 1
```

The `up` metric indicates whether the latest scrape succeeded.

* `1`: Scrape succeeded.
* `0`: Scrape failed.

# 🗁 Scrape Configuration

### 🖆 Basic Scrape Configuration

Prometheus defines scraping behavior through the `scrape_configs` section of its configuration file.

Example:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090

  - job_name: node-exporter
    static_configs:
      - targets:
          - server-01:9100
          - server-02:9100
```

This configuration defines two jobs.

The first monitors the Prometheus server itself.

The second monitors two Node Exporter instances.

### 🖆 Scrape Interval

The scrape interval determines how frequently Prometheus collects metrics from a target.

Example:

```yaml
scrape_interval: 15s
```

Prometheus attempts to scrape each target every 15 seconds.

Different jobs can use different intervals.

Example:

```yaml
scrape_configs:
  - job_name: critical-application
    scrape_interval: 5s
    static_configs:
      - targets:
          - app-01:3000

  - job_name: node-exporter
    scrape_interval: 30s
    static_configs:
      - targets:
          - server-01:9100
```

Shorter intervals provide more frequent observations but increase scraping and storage overhead.

### 🖆 Scrape Timeout

The scrape timeout specifies how long Prometheus waits for a scrape response before considering the scrape unsuccessful.

Example:

```yaml
scrape_configs:
  - job_name: application
    scrape_interval: 15s
    scrape_timeout: 10s
    static_configs:
      - targets:
          - app-server:3000
```

The timeout must not exceed the configured scrape interval.

### 🖆 Metrics Path

Prometheus normally retrieves metrics from `/metrics`.

The `metrics_path` option allows a different endpoint.

Example:

```yaml
scrape_configs:
  - job_name: custom-application
    metrics_path: /internal/metrics
    static_configs:
      - targets:
          - app-server:3000
```

Prometheus now requests:

```text
http://app-server:3000/internal/metrics
```

### 🖆 Scrape Scheme

The scrape scheme determines whether Prometheus uses HTTP or HTTPS.

Example:

```yaml
scrape_configs:
  - job_name: secure-application
    scheme: https
    static_configs:
      - targets:
          - app.example.com:443
```

HTTPS should be used when scraping endpoints that require encrypted communication.

# 🗁 Static Target Discovery

### 🖆 What Is Static Discovery?

Static discovery allows administrators to manually define target addresses in the Prometheus configuration file.

Example:

```yaml
scrape_configs:
  - job_name: application
    static_configs:
      - targets:
          - app-01:3000
          - app-02:3000
          - app-03:3000
```

This approach is useful for:

* Small infrastructure environments.
* Fixed server addresses.
* Development environments.
* Simple monitoring deployments.

### 🖆 Adding Target Labels

Static target configurations can include custom labels.

Example:

```yaml
scrape_configs:
  - job_name: node-exporter
    static_configs:
      - targets:
          - server-01:9100
          - server-02:9100
        labels:
          environment: production
          region: asia
          team: infrastructure
```

These labels are attached to metrics collected from the configured targets.

### 🖆 Multiple Static Groups

Different target groups can have different labels.

Example:

```yaml
scrape_configs:
  - job_name: node-exporter
    static_configs:
      - targets:
          - server-01:9100
        labels:
          environment: production

      - targets:
          - server-02:9100
        labels:
          environment: staging
```

This allows targets within the same job to carry different metadata.

# 🗁 Service Discovery

### 🖆 What Is Service Discovery?

Service discovery is the process of automatically identifying monitoring targets.

In dynamic infrastructure, manually maintaining every target becomes difficult.

Examples include:

* Kubernetes pods being created and removed.
* Cloud virtual machines changing addresses.
* Containers being deployed dynamically.
* Services scaling up and down.
* Infrastructure instances being replaced.

Prometheus supports multiple service discovery mechanisms.

### 🖆 Common Discovery Mechanisms

| Mechanism | Purpose |
|---|---|
| Static discovery | Manually configured targets |
| Kubernetes SD | Discover Kubernetes resources |
| Consul SD | Discover Consul services |
| DNS SD | Discover targets through DNS |
| EC2 SD | Discover Amazon EC2 instances |
| Azure SD | Discover Azure virtual machines |
| GCE SD | Discover Google Compute Engine instances |
| File SD | Read targets from external files |

The appropriate mechanism depends on the infrastructure platform.

### 🖆 File-Based Service Discovery

File-based service discovery allows target information to be maintained outside the main Prometheus configuration.

Example target file:

```json
[
  {
    "targets": [
      "server-01:9100",
      "server-02:9100"
    ],
    "labels": {
      "environment": "production"
    }
  },
  {
    "targets": [
      "server-03:9100"
    ],
    "labels": {
      "environment": "staging"
    }
  }
]
```

Save the file as:

```text
/etc/prometheus/targets.json
```

Configure Prometheus:

```yaml
scrape_configs:
  - job_name: file-discovery
    file_sd_configs:
      - files:
          - /etc/prometheus/targets.json
        refresh_interval: 30s
```

Prometheus periodically checks the target file for changes.

When the file changes, Prometheus updates the discovered targets without requiring the main configuration to be manually rewritten.

### 🖆 DNS Service Discovery

DNS service discovery allows Prometheus to discover targets through DNS records.

Example:

```yaml
scrape_configs:
  - job_name: dns-discovery
    dns_sd_configs:
      - names:
          - node-exporter.example.com
        type: A
        port: 9100
        refresh_interval: 30s
```

Prometheus resolves the configured DNS name and discovers addresses for scraping.

This is useful when DNS records are maintained automatically by infrastructure systems.

### 🖆 Kubernetes Service Discovery

Prometheus can discover Kubernetes resources through the Kubernetes API.

Example:

```yaml
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
```

This discovers Kubernetes pods.

The discovered targets can be filtered and modified through relabeling.

A production configuration generally requires:

* Kubernetes API connectivity.
* Appropriate authentication.
* RBAC permissions.
* Network connectivity to discovered endpoints.
* Relabeling rules to select intended pods and ports.

Kubernetes discovery supports several roles, including:

* `node`
* `pod`
* `service`
* `endpoints`
* `endpointslice`
* `ingress`

The appropriate role depends on what should be monitored.

# 🗁 Relabeling

### 🖆 What Is Relabeling?

Relabeling transforms target labels before Prometheus scrapes a target.

It is useful for:

* Filtering unwanted targets.
* Renaming labels.
* Combining labels.
* Adding metadata.
* Changing scrape addresses.
* Selecting specific infrastructure resources.

Prometheus supports different relabeling stages.

### 🖆 Target Relabeling

`relabel_configs` operates on discovered target labels before scraping.

Example:

```yaml
scrape_configs:
  - job_name: node-exporter
    static_configs:
      - targets:
          - server-01:9100
          - server-02:9100

    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
```

This copies the discovered address into the `instance` label.

The `instance` label is normally populated automatically, so this example demonstrates the relabeling mechanism rather than a necessary production modification.

### 🖆 Keeping Specific Targets

The `keep` action retains targets matching a condition.

Example:

```yaml
relabel_configs:
  - source_labels: [environment]
    regex: production
    action: keep
```

Only targets whose `environment` label matches `production` remain.

### 🖆 Dropping Targets

The `drop` action removes matching targets.

Example:

```yaml
relabel_configs:
  - source_labels: [environment]
    regex: development
    action: drop
```

Targets labeled `development` are excluded from scraping.

### 🖆 Renaming Labels

The `replace` action can copy or transform label values.

Example:

```yaml
relabel_configs:
  - source_labels: [__address__]
    regex: "([^:]+):[0-9]+"
    target_label: server_name
    replacement: "$1"
```

For a target address such as:

```text
server-01:9100
```

The resulting label is:

```text
server_name="server-01"
```

### 🖆 Combining Multiple Labels

Multiple source labels can be combined.

Example:

```yaml
relabel_configs:
  - source_labels: [environment, region]
    separator: "_"
    target_label: deployment
    action: replace
```

If the source labels contain:

```text
environment="production"
region="asia"
```

The resulting label is:

```text
deployment="production_asia"
```

### 🖆 Metric Relabeling

`metric_relabel_configs` operates on individual scraped samples rather than discovered targets.

It can be used to:

* Drop unwanted metrics.
* Rename metric labels.
* Modify sample labels.
* Reduce unnecessary ingestion.

Example:

```yaml
scrape_configs:
  - job_name: node-exporter
    static_configs:
      - targets:
          - server-01:9100

    metric_relabel_configs:
      - source_labels: [__name__]
        regex: "node_network_.*"
        action: drop
```

This drops matching network metrics before they are ingested into Prometheus.

Metric relabeling should be used carefully because dropping metrics may remove information required by dashboards and alerts.

### 🖆 Relabeling Stage Comparison

| Configuration | Processing stage | Purpose |
|---|---|---|
| `relabel_configs` | Before scraping | Modify or filter targets |
| `metric_relabel_configs` | After scraping, before ingestion | Modify or filter samples |
| `write_relabel_configs` | Before remote writing | Modify or filter remotely written samples |

# 🗁 Target Health Monitoring

### 🖆 The `up` Metric

Prometheus automatically creates the `up` metric for each configured scrape target.

Example:

```promql
up
```

Possible output:

```text
up{job="node-exporter",instance="server-01:9100"} 1
up{job="node-exporter",instance="server-02:9100"} 0
```

Interpretation:

* `1`: The last scrape succeeded.
* `0`: The last scrape failed.

### 🖆 Find Unavailable Targets

```promql
up == 0
```

This returns targets whose latest scrape failed.

### 🖆 Count Healthy Targets

```promql
sum(up)
```

This counts targets with successful scrapes.

### 🖆 Count Total Targets

```promql
count(up)
```

This counts discovered scrape series represented by the `up` metric.

### 🖆 Count Failed Targets

```promql
count(up == 0)
```

This counts targets whose latest scrape failed.

### 🖆 Check Scrape Duration

Prometheus exposes the `scrape_duration_seconds` metric.

Example:

```promql
scrape_duration_seconds
```

Find targets with scrape durations greater than one second:

```promql
scrape_duration_seconds > 1
```

### 🖆 Check Scraped Samples

The `scrape_samples_scraped` metric reports how many samples were retrieved during a scrape.

Example:

```promql
scrape_samples_scraped
```

The `scrape_samples_post_metric_relabeling` metric reports how many samples remain after metric relabeling.

These metrics help identify unexpectedly large or small scrape results.

# 🗁 Target Management

### 🖆 Reloading Configuration

Prometheus configuration changes must be reloaded before they become active.

When lifecycle reload is enabled, Prometheus supports an HTTP reload endpoint:

```bash
curl -X POST http://localhost:9090/-/reload
```

The server must have been started with:

```bash
--web.enable-lifecycle
```

Alternatively, send `SIGHUP` to the Prometheus process.

Configuration reloads allow scrape jobs and discovery settings to be updated without a full process restart.

### 🖆 Validating Configuration

Use `promtool` to validate a Prometheus configuration file.

```bash
promtool check config /etc/prometheus/prometheus.yml
```

This checks the configuration syntax and reports validation errors.

### 🖆 Inspecting Active Targets

Open the Prometheus targets page:

```text
http://localhost:9090/targets
```

This page provides information about:

* Active targets.
* Discovered labels.
* Scrape health.
* Last scrape time.
* Scrape duration.
* Scrape error messages.

The targets page is one of the most useful interfaces for troubleshooting scraping problems.

# 🗁 Security for Scrape Targets

### 🖆 Authentication

Some metrics endpoints require authentication.

Prometheus supports basic authentication and other authentication mechanisms through scrape configuration.

Example:

```yaml
scrape_configs:
  - job_name: protected-application
    basic_auth:
      username: prometheus
      password_file: /etc/prometheus/secrets/password.txt
    static_configs:
      - targets:
          - app-server:3000
```

Keep authentication credentials outside publicly accessible configuration repositories.

### 🖆 HTTPS Scraping

Prometheus supports TLS configuration for encrypted scraping.

Example:

```yaml
scrape_configs:
  - job_name: secure-exporter
    scheme: https

    tls_config:
      ca_file: /etc/prometheus/certs/ca.crt
      cert_file: /etc/prometheus/certs/client.crt
      key_file: /etc/prometheus/certs/client.key

    static_configs:
      - targets:
          - exporter.example.com:9443
```

This example configures HTTPS with a trusted CA and client certificate.

The endpoint must be configured to support the corresponding TLS requirements.

### 🖆 Network Restrictions

Metrics endpoints should generally be accessible only to authorized monitoring systems.

Recommended practices:

* Restrict access to metrics ports.
* Use firewall rules.
* Protect endpoints containing sensitive information.
* Apply authentication where required.
* Use TLS for untrusted networks.
* Limit access to the Prometheus administrative interface.

# 🗁 Target Troubleshooting

### 🖆 Target Is Down

Symptoms:

```promql
up == 0
```

Possible causes:

* Target process is stopped.
* Incorrect target address.
* Network connectivity failure.
* Firewall blocking the metrics port.
* Metrics endpoint returning an error.
* DNS resolution failure.

Useful checks:

```bash
ping server-01
```

```bash
nc -zv server-01 9100
```

```bash
curl -v http://server-01:9100/metrics
```

These commands help distinguish network failures from application-level endpoint problems.

### 🖆 Connection Refused

Example error:

```text
connection refused
```

Possible causes:

* Exporter is not running.
* Incorrect port.
* Service is listening only on another interface.
* Container port is not published.
* Firewall or network configuration is incorrect.

Check the service:

```bash
systemctl status prometheus-node-exporter
```

Check listening ports:

```bash
ss -lntp
```

### 🖆 Context Deadline Exceeded

This error commonly indicates that a target did not respond before the scrape timeout.

Possible causes:

* Slow metrics generation.
* Overloaded target.
* Network latency.
* Large metrics response.
* Incorrect scrape timeout.

Useful checks:

```bash
curl -w "\nTotal time: %{time_total}s\n" \
  -o /dev/null \
  http://server-01:9100/metrics
```

Investigate target performance before increasing scrape timeouts.

### 🖆 Target Not Discovered

Possible causes:

* Incorrect service discovery configuration.
* Invalid file discovery format.
* Missing cloud permissions.
* Kubernetes RBAC restrictions.
* DNS resolution problems.
* Relabeling rules dropping targets.

Check the Prometheus targets page and discovery-related logs.

### 🖆 Target Returns No Metrics

Possible causes:

* Exporter has not initialized certain metrics.
* The endpoint exposes a different metric path.
* The exporter cannot access the monitored system.
* Metrics are filtered by configuration.
* Application instrumentation is incomplete.

Inspect the raw endpoint:

```bash
curl -s http://server-01:9100/metrics
```

Compare its output with the metrics expected in Prometheus.

# 🗁 Practical Target Monitoring Checklist

### 🖆 Configuration

* [ ] Scrape jobs have meaningful names.
* [ ] Target addresses are correct.
* [ ] Metrics paths are correct.
* [ ] Scrape intervals are appropriate.
* [ ] Scrape timeouts are configured correctly.
* [ ] Custom labels are consistent.
* [ ] Configuration passes `promtool` validation.

### 🖆 Discovery

* [ ] Static targets are configured where appropriate.
* [ ] Dynamic discovery is configured for dynamic infrastructure.
* [ ] Discovery permissions are sufficient.
* [ ] Relabeling rules are tested.
* [ ] Unwanted targets are filtered correctly.

### 🖆 Health and Security

* [ ] Targets are reachable.
* [ ] The `up` metric is monitored.
* [ ] Scrape durations are reasonable.
* [ ] Scrape errors are investigated.
* [ ] Metrics endpoints are protected.
* [ ] HTTPS and authentication are configured where required.

# 🗁 Key Takeaways

* Targets are endpoints from which Prometheus collects metrics.
* Scraping is the process of retrieving metrics from targets.
* Jobs group related targets.
* Instances identify individual scrape targets.
* Static discovery manually defines target addresses.
* Service discovery automatically identifies dynamic targets.
* Relabeling modifies or filters targets and metrics.
* The `up` metric indicates the latest scrape result.
* Scrape intervals and timeouts control collection behavior.
* Prometheus provides target inspection through its `/targets` page.
* Authentication, TLS, and network restrictions help secure metrics collection.
* Reliable target discovery and scraping are essential for effective monitoring.

# 🗁 Further Learning

* [Prometheus Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
* [Prometheus Service Discovery](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config)
* [Prometheus Relabeling](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config)
* [Prometheus Targets](https://prometheus.io/docs/prometheus/latest/querying/api/)
* [Prometheus Command-Line Flags](https://prometheus.io/docs/prometheus/latest/command-line/prometheus/)
