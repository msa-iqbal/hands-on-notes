# Monitoring Ports

Monitoring systems collect, process, visualize, and analyze infrastructure and application metrics, logs, traces, and events.

They help administrators and engineers monitor server health, application performance, network availability, resource utilization, security events, and service reliability.

Monitoring platforms commonly expose web interfaces, metrics endpoints, exporters, ingestion APIs, and communication ports between monitoring components.

This reference covers commonly used monitoring and observability ports, including Prometheus, Grafana, Zabbix, Nagios, exporters, logging systems, tracing platforms, and infrastructure monitoring services.

# 🗁 Monitoring Ports Overview

| Service / Component | Port | Transport | Purpose |
|---|---:|---|---|
| Prometheus | 9090 | TCP | Metrics collection and query interface |
| Prometheus Pushgateway | 9091 | TCP | Metrics ingestion for short-lived jobs |
| Alertmanager | 9093 | TCP | Alert management and web interface |
| Alertmanager Cluster | 9094 | TCP/UDP | Alertmanager cluster communication |
| Grafana | 3000 | TCP | Monitoring dashboards and visualization |
| Node Exporter | 9100 | TCP | Linux and Unix host metrics |
| Windows Exporter | 9182 | TCP | Windows system metrics |
| Blackbox Exporter | 9115 | TCP | HTTP, HTTPS, DNS, TCP, and ICMP probing |
| cAdvisor | 8080 | TCP | Container resource metrics |
| Kube State Metrics | 8080 | TCP | Kubernetes object-state metrics |
| SNMP | 161 | UDP | Network device monitoring queries |
| SNMP Trap | 162 | UDP | SNMP trap notifications |
| Zabbix Server | 10051 | TCP | Agent and proxy communication |
| Zabbix Agent | 10050 | TCP | Agent passive checks |
| Zabbix Web Interface | 80 / 443 | TCP | Web access through a web server |
| Nagios NRPE | 5666 | TCP | Remote plugin execution |
| Icinga 2 API | 5665 | TCP | Icinga API and cluster communication |
| Collectd | 25826 | UDP | Metrics collection and forwarding |
| StatsD | 8125 | UDP | Application metrics ingestion |
| InfluxDB HTTP API | 8086 | TCP | Time-series data ingestion and queries |
| InfluxDB Cluster RPC | 8088 | TCP | Legacy backup and restore RPC |
| Telegraf | Configurable | TCP/UDP | Metrics collection and output integrations |
| OpenTelemetry OTLP gRPC | 4317 | TCP | Telemetry ingestion |
| OpenTelemetry OTLP HTTP | 4318 | TCP | Telemetry ingestion |
| Jaeger UI / Query | 16686 | TCP | Distributed tracing interface |
| Jaeger Collector | 14250 | TCP | gRPC trace ingestion |
| Jaeger Collector HTTP | 14268 | TCP | HTTP trace ingestion |
| Jaeger Agent | 6831 | UDP | Legacy Jaeger compact Thrift ingestion |
| Jaeger Agent | 6832 | UDP | Legacy Jaeger binary Thrift ingestion |
| Elasticsearch | 9200 | TCP | HTTP API and search |
| Elasticsearch Transport | 9300 | TCP | Cluster node communication |
| Logstash Beats Input | 5044 | TCP | Beats log ingestion |
| Kibana | 5601 | TCP | Log and data visualization |
| Fluentd Forward | 24224 | TCP | Log forwarding |
| Loki | 3100 | TCP | Log ingestion and query API |
| Promtail | 9080 | TCP | Promtail HTTP metrics and status endpoint |
| Graylog Web / API | 9000 | TCP | Graylog web interface and REST API |
| Graylog GELF | 12201 | TCP/UDP | GELF log ingestion |
| Rsyslog | 514 | TCP/UDP | Syslog message transport |
| Syslog over TLS | 6514 | TCP | Encrypted syslog transport |
| Uptime Kuma | 3001 | TCP | Service availability dashboard |
| Netdata | 19999 | TCP | Real-time infrastructure monitoring |

Port assignments may differ by software version, deployment method, and configuration. Some services expose multiple ports for separate ingestion, query, management, and cluster communication functions.

# 🗁 Prometheus

<escape></escape>Prometheus is an open-source monitoring and alerting toolkit designed for collecting and querying time-series metrics.

| Port | Transport | Purpose |
|---:|---|---|
| 9090 | TCP | Prometheus web interface and HTTP API |

**Prometheus characteristics:**

* Collects metrics by scraping HTTP endpoints.
* Stores time-series data.
* Uses PromQL for querying metrics.
* Supports alerting rules.
* Integrates with exporters and service discovery.
* Provides an HTTP API for querying and managing monitoring data.

**Check Prometheus connectivity:**

```bash
# Test TCP connectivity
nc -vz 192.0.2.10 9090

# Check Prometheus HTTP endpoint
curl -I http://192.0.2.10:9090/

# Check Prometheus readiness
curl http://192.0.2.10:9090/-/ready

# Check Prometheus health
curl http://192.0.2.10:9090/-/healthy
```

**Example Prometheus configuration:**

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
          - 192.0.2.20:9100
          - 192.0.2.21:9100
```

**Common Prometheus metrics endpoint:**

```text
http://192.0.2.20:9100/metrics
```

Prometheus normally initiates outbound scrape connections to monitored targets. Therefore, the target's metrics port must be reachable from the Prometheus server.

# 🗁 Prometheus Pushgateway

Pushgateway allows short-lived jobs to expose metrics to Prometheus when those jobs cannot be scraped directly.

| Port | Transport | Purpose |
|---:|---|---|
| 9091 | TCP | Pushgateway HTTP interface |

**Example commands:**

```bash
# Check Pushgateway
curl http://192.0.2.10:9091/metrics

# Push a metric
echo "batch_job_success 1" | \
  curl --data-binary @- \
  http://192.0.2.10:9091/metrics/job/batch-job
```

Pushgateway is intended for specific short-lived batch workloads, not as a general replacement for Prometheus scraping.

# 🗁 Alertmanager

Alertmanager handles alerts generated by Prometheus and other compatible systems.

| Port | Transport | Purpose |
|---:|---|---|
| 9093 | TCP | Web interface and HTTP API |
| 9094 | TCP/UDP | Cluster communication |

**Main functions:**

* Groups related alerts.
* Deduplicates repeated alerts.
* Routes alerts to notification receivers.
* Supports silencing and inhibition.
* Sends notifications to email, chat platforms, and other integrations.

**Check Alertmanager:**

```bash
# Test the web interface
curl -I http://192.0.2.10:9093/

# Check readiness
curl http://192.0.2.10:9093/-/ready

# Check health
curl http://192.0.2.10:9093/-/healthy
```

Port 9094 is used for Alertmanager clustering when clustering is enabled. Its actual transport configuration should be checked before configuring firewalls.

# 🗁 Grafana

Grafana is a visualization and analytics platform used to create dashboards from monitoring and observability data sources.

| Port | Transport | Purpose |
|---:|---|---|
| 3000 | TCP | Default Grafana web interface |

**Grafana characteristics:**

* Provides interactive dashboards.
* Supports Prometheus, InfluxDB, Elasticsearch, Loki, and other data sources.
* Supports alerting and notification integrations.
* Provides user and role management.
* Supports dashboard provisioning and automation.

**Check Grafana connectivity:**

```bash
# Test TCP connectivity
nc -vz 192.0.2.10 3000

# Check HTTP response
curl -I http://192.0.2.10:3000/

# Check Grafana health
curl http://192.0.2.10:3000/api/health
```

**Default access URL:**

```text
http://192.0.2.10:3000
```

Grafana's default port is configurable. For production deployments, place it behind HTTPS and enforce appropriate authentication and access controls.

# 🗁 Node Exporter

Node Exporter collects hardware and operating-system metrics from Linux and Unix-like systems for Prometheus.

| Port | Transport | Purpose |
|---:|---|---|
| 9100 | TCP | Default metrics endpoint |

**Common metrics include:**

* CPU utilization.
* Memory usage.
* Filesystem capacity.
* Disk I/O.
* Network traffic.
* System load.
* Kernel and operating-system information.

**Check Node Exporter:**

```bash
# Test connectivity
nc -vz 192.0.2.20 9100

# Retrieve metrics
curl http://192.0.2.20:9100/metrics

# Filter CPU metrics
curl -s http://192.0.2.20:9100/metrics | grep node_cpu
```

**Prometheus target example:**

```yaml
scrape_configs:
  - job_name: linux-servers
    static_configs:
      - targets:
          - 192.0.2.20:9100
          - 192.0.2.21:9100
```

Node Exporter exposes system metrics but does not provide a complete monitoring dashboard by itself.

# 🗁 Windows Exporter

Windows Exporter collects Windows performance and system metrics for Prometheus.

| Port | Transport | Purpose |
|---:|---|---|
| 9182 | TCP | Default metrics endpoint |

**Common metrics include:**

* CPU utilization.
* Memory usage.
* Disk performance.
* Network interface statistics.
* Windows services.
* System uptime.
* Operating-system information.

**Check Windows Exporter:**

```powershell
# Test the exporter endpoint
Invoke-WebRequest http://localhost:9182/metrics

# Check whether port 9182 is listening
Get-NetTCPConnection -LocalPort 9182 -State Listen
```

**Prometheus configuration:**

```yaml
scrape_configs:
  - job_name: windows-servers
    static_configs:
      - targets:
          - 192.0.2.30:9182
          - 192.0.2.31:9182
```

Restrict access to the metrics endpoint to authorized monitoring servers.

# 🗁 Blackbox Exporter

Blackbox Exporter monitors external and internal endpoints by performing active probes.

| Port | Transport | Purpose |
|---:|---|---|
| 9115 | TCP | Exporter HTTP interface |

**Supported probe types include:**

* HTTP and HTTPS.
* DNS.
* TCP connections.
* ICMP ping.

**Example configuration:**

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      method: GET
      preferred_ip_protocol: ip4

  tcp_connect:
    prober: tcp
    timeout: 5s

  icmp:
    prober: icmp
    timeout: 5s
```

**Example probe URL:**

```text
http://192.0.2.10:9115/probe?target=https://example.com&module=http_2xx
```

The monitoring server must also have network access to the targets being probed.

# 🗁 cAdvisor

cAdvisor collects resource usage and performance metrics from containers.

| Port | Transport | Purpose |
|---:|---|---|
| 8080 | TCP | Common standalone web and metrics endpoint |

**Collected metrics include:**

* Container CPU usage.
* Memory consumption.
* Filesystem usage.
* Network statistics.
* Container resource limits.

**Check cAdvisor:**

```bash
curl http://192.0.2.20:8080/metrics
```

The port may differ when cAdvisor is deployed as part of another monitoring stack or behind a Kubernetes Service.

# 🗁 Kubernetes State Metrics

Kube State Metrics exposes metrics about Kubernetes API objects.

| Port | Transport | Purpose |
|---:|---|---|
| 8080 | TCP | Common metrics endpoint |

**Metrics include:**

* Pod status.
* Deployment replica counts.
* Node conditions.
* Persistent volume status.
* Job and CronJob status.
* Kubernetes resource metadata.

**Example endpoint:**

```text
http://192.0.2.20:8080/metrics
```

Kube State Metrics provides information about Kubernetes object states. It does not replace Node Exporter or container resource monitoring.

# 🗁 SNMP (Simple Network Management Protocol)

SNMP is widely used to monitor routers, switches, firewalls, printers, UPS devices, and other network equipment.

| Port | Transport | Purpose |
|---:|---|---|
| 161 | UDP | SNMP queries and responses |
| 162 | UDP | SNMP trap notifications |

**SNMP operations:**

* GET: Retrieve an object value.
* GETNEXT: Retrieve the next object in an OID sequence.
* GETBULK: Retrieve multiple values efficiently.
* SET: Modify supported managed objects.
* TRAP: Send an unsolicited notification.
* INFORM: Send a notification that requires acknowledgment.

**SNMP versions:**

| Version | Security |
|---|---|
| SNMPv1 | Community-string authentication |
| SNMPv2c | Community-string authentication with additional protocol features |
| SNMPv3 | Supports authentication, integrity, and optional encryption |

SNMPv3 is generally preferred for production monitoring because it supports stronger security mechanisms.

**Example commands:**

```bash
# Install SNMP utilities on Ubuntu
sudo apt install snmp snmp-mibs-downloader

# Query system description using SNMPv2c
snmpget -v2c -c <COMMUNITY> 192.0.2.50 sysDescr.0

# Query system uptime
snmpget -v2c -c <COMMUNITY> 192.0.2.50 sysUpTime.0

# Walk the system information tree
snmpwalk -v2c -c <COMMUNITY> 192.0.2.50 system
```

Use SNMPv3 authentication and privacy options in production rather than relying on SNMPv1 or SNMPv2c community strings.

# 🗁 Zabbix

Zabbix is an enterprise monitoring platform used to monitor servers, network devices, applications, and services.

| Port | Transport | Purpose |
|---:|---|---|
| 10050 | TCP | Zabbix Agent passive checks |
| 10051 | TCP | Zabbix Server and Proxy communication |
| 80 | TCP | Web interface through HTTP |
| 443 | TCP | Web interface through HTTPS |

**Zabbix architecture:**

* Zabbix Server processes monitoring data and triggers.
* Zabbix Agent collects host-level metrics.
* Zabbix Proxy collects data for remote monitoring environments.
* Zabbix Frontend provides the web interface.
* A database stores monitoring configuration and history.

**Communication direction:**

| Connection | Port | Direction |
|---|---:|---|
| Zabbix Server to Agent | 10050 | Server to agent |
| Agent to Server | 10051 | Agent to server |
| Proxy to Server | 10051 | Proxy to server |
| Browser to Web Frontend | 80 / 443 | Browser to web server |

**Check Zabbix connectivity:**

```bash
# Test agent port
nc -vz 192.0.2.20 10050

# Test server port
nc -vz 192.0.2.10 10051

# Check Zabbix agent service
sudo systemctl status zabbix-agent

# Check Zabbix server service
sudo systemctl status zabbix-server
```

Actual web frontend ports depend on the web server and reverse-proxy configuration.

# 🗁 Nagios and NRPE

Nagios is an infrastructure monitoring system that checks host and service availability.

NRPE (Nagios Remote Plugin Executor) allows a Nagios server to execute monitoring plugins on remote Linux and Unix systems.

| Port | Transport | Purpose |
|---:|---|---|
| 5666 | TCP | NRPE communication |
| 80 | TCP | Common Nagios web interface through HTTP |
| 443 | TCP | Nagios web interface through HTTPS |

**NRPE communication:**

* Nagios initiates a connection to the NRPE agent.
* NRPE executes configured monitoring plugins.
* The remote host returns the plugin result.
* Nagios evaluates the result and generates alerts when necessary.

**Check NRPE connectivity:**

```bash
# Test NRPE port
nc -vz 192.0.2.20 5666

# Query NRPE version
check_nrpe -H 192.0.2.20

# Check a configured remote command
check_nrpe -H 192.0.2.20 -c check_load
```

NRPE should be restricted to authorized monitoring servers.

# 🗁 Icinga

Icinga is an infrastructure monitoring platform that supports distributed monitoring and integrations.

| Port | Transport | Purpose |
|---:|---|---|
| 5665 | TCP | Icinga 2 API and cluster communication |
| 80 | TCP | Web interface through HTTP |
| 443 | TCP | Web interface through HTTPS |

**Check Icinga connectivity:**

```bash
# Test Icinga API port
nc -vz 192.0.2.10 5665

# Check Icinga service
sudo systemctl status icinga2

# Inspect recent service logs
sudo journalctl -u icinga2 -n 50 --no-pager
```

The API requires appropriate authentication and authorization.

# 🗁 Collectd

Collectd is a metrics collection daemon that gathers system and application statistics.

| Port | Transport | Purpose |
|---:|---|---|
| 25826 | UDP | Common network plugin communication |

**Common metrics include:**

* CPU and memory usage.
* Disk and filesystem statistics.
* Network interface traffic.
* Process statistics.
* Application-specific metrics.

The network plugin port is configurable. TCP can also be configured depending on the deployment.

# 🗁 StatsD

StatsD is a lightweight protocol and service pattern for collecting application metrics.

| Port | Transport | Purpose |
|---:|---|---|
| 8125 | UDP | Common StatsD metrics ingestion |

**Common metric types:**

* Counters.
* Gauges.
* Timers.
* Histograms.
* Sets.

**Example StatsD message:**

```text
page.views:1|c
```

This represents an increment of the `page.views` counter.

**Important considerations:**

* UDP avoids requiring a response for every metric.
* UDP delivery is not guaranteed.
* The StatsD listener may use a different port.
* Firewall rules must permit traffic from authorized application hosts.

# 🗁 InfluxDB

InfluxDB is a time-series database designed to store and query timestamped data.

| Port | Transport | Purpose |
|---:|---|---|
| 8086 | TCP | HTTP API |
| 8088 | TCP | Legacy backup and restore RPC in applicable versions |

Port 8088 is associated with older InfluxDB backup and restore functionality and should not be assumed to apply to every InfluxDB release.

**Check InfluxDB connectivity:**

```bash
# Test the HTTP API
curl -I http://192.0.2.10:8086/

# Check the health endpoint
curl http://192.0.2.10:8086/health

# Test TCP connectivity
nc -vz 192.0.2.10 8086
```

InfluxDB versions have different authentication, API, and deployment models. Verify the documentation for the installed version.

# 🗁 OpenTelemetry

OpenTelemetry provides standardized instrumentation and data collection for metrics, logs, and distributed traces.

| Port | Transport | Purpose |
|---:|---|---|
| 4317 | TCP | OTLP over gRPC |
| 4318 | TCP | OTLP over HTTP |
| 13133 | TCP | Common Collector health-check extension |
| 8888 | TCP | Common Collector internal telemetry endpoint |
| 8889 | TCP | Common Prometheus exporter endpoint |

These ports are common Collector defaults or example configuration values. Extensions and receivers must be explicitly enabled.

**OTLP endpoints:**

```text
http://192.0.2.10:4317
http://192.0.2.10:4318
```

**Example Collector configuration:**

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [debug]

    metrics:
      receivers: [otlp]
      exporters: [debug]

    logs:
      receivers: [otlp]
      exporters: [debug]
```

For production deployments, configure authentication, TLS, network restrictions, and appropriate exporters.

# 🗁 Jaeger

Jaeger is a distributed tracing platform used to monitor and troubleshoot request flows across microservices.

| Port | Transport | Purpose |
|---:|---|---|
| 16686 | TCP | Jaeger UI and query interface |
| 14250 | TCP | Collector gRPC ingestion |
| 14268 | TCP | Collector HTTP ingestion |
| 6831 | UDP | Legacy compact Thrift ingestion |
| 6832 | UDP | Legacy binary Thrift ingestion |

Jaeger deployments can use different architectures and ingestion protocols. The legacy agent ports should not be assumed to be enabled in modern deployments.

**Check Jaeger UI:**

```bash
curl -I http://192.0.2.10:16686/
```

**Check collector connectivity:**

```bash
nc -vz 192.0.2.10 14250
nc -vz 192.0.2.10 14268
```

# 🗁 Elasticsearch

Elasticsearch is a distributed search and analytics engine frequently used for log storage and analysis.

| Port | Transport | Purpose |
|---:|---|---|
| 9200 | TCP | HTTP API |
| 9300 | TCP | Internal transport communication between cluster nodes |

**Port descriptions:**

* `9200/TCP`: REST API for search, indexing, and cluster operations.
* `9300/TCP`: Internal node-to-node communication.

**Check Elasticsearch:**

```bash
# Test HTTP API connectivity
curl -I http://192.0.2.10:9200/

# Check cluster health
curl http://192.0.2.10:9200/_cluster/health

# Test transport port
nc -vz 192.0.2.10 9300
```

Production Elasticsearch deployments commonly use TLS and authentication. Restrict port 9300 to trusted cluster nodes.

# 🗁 Logstash

Logstash processes and forwards logs from different sources to storage and analysis systems.

| Port | Transport | Purpose |
|---:|---|---|
| 5044 | TCP | Common Beats input |
| 9600 | TCP | Monitoring API |

**Check Logstash connectivity:**

```bash
# Test Beats input
nc -vz 192.0.2.10 5044

# Check monitoring API
curl http://192.0.2.10:9600/
```

Logstash input ports depend on configured plugins. Port 5044 is common for Beats input but is not mandatory.

# 🗁 Kibana

Kibana provides a web interface for exploring Elasticsearch data and visualizing logs.

| Port | Transport | Purpose |
|---:|---|---|
| 5601 | TCP | Default web interface |

**Check Kibana:**

```bash
# Test TCP connectivity
nc -vz 192.0.2.10 5601

# Check HTTP response
curl -I http://192.0.2.10:5601/

# Check status endpoint
curl http://192.0.2.10:5601/api/status
```

Kibana should be protected with authentication and HTTPS in production.

# 🗁 Fluentd

Fluentd is a data collector used for gathering, processing, and forwarding logs.

| Port | Transport | Purpose |
|---:|---|---|
| 24224 | TCP | Common Forward input |
| 24224 | UDP | Forward input when configured for UDP |

**Example configuration:**

```xml
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>
```

**Check Fluentd connectivity:**

```bash
nc -vz 192.0.2.10 24224
```

Fluentd can expose other input ports depending on configured plugins.

# 🗁 Loki and Promtail

Loki is a log aggregation system designed to store and query logs. Promtail is a legacy log-collection agent used to send logs to Loki.

| Service | Port | Transport | Purpose |
|---|---:|---|---|
| Loki | 3100 | TCP | HTTP API and log ingestion |
| Promtail | 9080 | TCP | HTTP server and metrics endpoint |

**Check Loki:**

```bash
# Check Loki readiness
curl http://192.0.2.10:3100/ready

# Check Loki metrics
curl http://192.0.2.10:3100/metrics
```

**Important note:**

Promtail reached end of life in 2026. For new deployments, use Grafana Alloy or another supported log-collection agent.

Port 9080 is a common Promtail HTTP listen port, not a universal Loki ingestion port.

# 🗁 Graylog

Graylog is a centralized log-management platform.

| Port | Transport | Purpose |
|---:|---|---|
| 9000 | TCP | Web interface and REST API |
| 12201 | TCP/UDP | GELF input |
| 1514 | TCP/UDP | Common syslog input configuration |
| 5044 | TCP | Beats input when configured |

**GELF (Graylog Extended Log Format)** is a structured logging format designed for application log ingestion.

**Check Graylog:**

```bash
# Check web interface
curl -I http://192.0.2.10:9000/

# Test GELF TCP input
nc -vz 192.0.2.10 12201

# Test syslog TCP input when configured
nc -vz 192.0.2.10 1514
```

Graylog input ports must be configured in the Graylog interface or configuration. Do not assume that every input is active by default.

# 🗁 Syslog and Rsyslog

Syslog is a standard for transmitting system log messages.

| Port | Transport | Purpose |
|---:|---|---|
| 514 | UDP | Traditional syslog |
| 514 | TCP | Syslog over TCP when configured |
| 6514 | TCP | Syslog over TLS |

**Port descriptions:**

* `514/UDP`: Traditional connectionless syslog transport.
* `514/TCP`: Syslog over TCP when explicitly configured.
* `6514/TCP`: Common port for syslog over TLS.

**Check syslog service:**

```bash
# Check rsyslog service
sudo systemctl status rsyslog

# Check listening syslog ports
sudo ss -tulnp | grep ':514'

# Check TLS syslog port
sudo ss -tlnp | grep ':6514'
```

**Security recommendations:**

* Prefer TLS-protected syslog for remote log transmission.
* Restrict access to trusted log-producing systems.
* Protect log storage from unauthorized modification.
* Configure appropriate retention and access policies.

# 🗁 Uptime Kuma

Uptime Kuma is a self-hosted monitoring tool for checking website and service availability.

| Port | Transport | Purpose |
|---:|---|---|
| 3001 | TCP | Default web interface |

**Monitoring capabilities:**

* HTTP and HTTPS checks.
* TCP port monitoring.
* DNS monitoring.
* Ping monitoring.
* Certificate expiration checks.
* Notification integrations.

**Check Uptime Kuma:**

```bash
curl -I http://192.0.2.10:3001/
```

The default port can be changed through the application deployment configuration.

# 🗁 Netdata

Netdata provides real-time monitoring and visualization of system and application metrics.

| Port | Transport | Purpose |
|---:|---|---|
| 19999 | TCP | Default web interface and metrics API |

**Check Netdata:**

```bash
# Test connectivity
nc -vz 192.0.2.10 19999

# Check HTTP interface
curl -I http://192.0.2.10:19999/

# Retrieve metrics
curl http://192.0.2.10:19999/api/v1/info
```

For multi-node environments, Netdata can use additional streaming and management features with their own configuration requirements.

# 🗁 Monitoring Port Communication Flow

A typical Prometheus-based infrastructure monitoring environment contains several independent communication paths.

```mermaid
flowchart TD
    A[Linux Server] -->|TCP 9100| P[Prometheus]
    B[Windows Server] -->|TCP 9182| P
    C[Network Device] -->|UDP 161| P
    D[Kubernetes Cluster] -->|Configured Metrics Endpoints| P
    P -->|Metrics Queries| G[Grafana]
    P -->|Alerts| AM[Alertmanager]
    AM -->|Notifications| N[Email / Chat / Webhooks]
    G -->|Dashboard Access| U[Administrator]
```

A log and tracing environment may use a separate data flow:

```mermaid
flowchart TD
    A[Application] -->|OTLP 4317 / 4318| O[OpenTelemetry Collector]
    B[Application Logs] -->|Configured Input| L[Log Collector]
    L -->|Configured Ingestion| LK[Loki / Elasticsearch]
    O -->|Trace Export| J[Jaeger]
    LK -->|Query| G[Grafana / Kibana]
    J -->|Trace Query| G
    G --> U[Administrator]
```

These diagrams represent logical data flows. Actual port assignments and connection directions depend on the deployed architecture.

# 🗁 Common Firewall Requirements

| Service | Port | Transport | Typical Connection Direction |
|---|---:|---|---|
| Prometheus | 9090 | TCP | Administrator to Prometheus |
| Pushgateway | 9091 | TCP | Prometheus and authorized jobs to Pushgateway |
| Alertmanager | 9093 | TCP | Prometheus to Alertmanager; administrator to interface |
| Alertmanager Cluster | 9094 | TCP/UDP | Alertmanager nodes to each other |
| Grafana | 3000 | TCP | Administrator to Grafana |
| Node Exporter | 9100 | TCP | Prometheus to monitored hosts |
| Windows Exporter | 9182 | TCP | Prometheus to Windows hosts |
| Blackbox Exporter | 9115 | TCP | Prometheus to Blackbox Exporter |
| SNMP | 161 | UDP | Monitoring server to network device |
| SNMP Trap | 162 | UDP | Network device to trap receiver |
| Zabbix Agent | 10050 | TCP | Zabbix Server or Proxy to agent |
| Zabbix Server | 10051 | TCP | Agent or Proxy to server |
| NRPE | 5666 | TCP | Nagios server to remote agent |
| Icinga API | 5665 | TCP | Authorized Icinga components |
| InfluxDB | 8086 | TCP | Authorized clients to database |
| OTLP gRPC | 4317 | TCP | Applications or agents to Collector |
| OTLP HTTP | 4318 | TCP | Applications or agents to Collector |
| Jaeger UI | 16686 | TCP | Administrator to Jaeger |
| Elasticsearch API | 9200 | TCP | Authorized clients to Elasticsearch |
| Elasticsearch Transport | 9300 | TCP | Elasticsearch nodes to each other |
| Logstash Beats | 5044 | TCP | Beats agents to Logstash |
| Kibana | 5601 | TCP | Administrator to Kibana |
| Loki | 3100 | TCP | Log collectors and query clients to Loki |
| Syslog | 514 | TCP/UDP | Log-producing systems to log server |
| Syslog TLS | 6514 | TCP | Log-producing systems to secure log server |
| Uptime Kuma | 3001 | TCP | Administrator to Uptime Kuma |
| Netdata | 19999 | TCP | Administrator to Netdata |

**Firewall best practices:**

* Allow monitoring traffic only from authorized monitoring servers.
* Restrict dashboards to management networks.
* Avoid exposing exporters directly to the public internet.
* Use SNMPv3 where possible.
* Protect log ingestion endpoints with authentication and TLS where supported.
* Restrict Elasticsearch transport port 9300 to cluster members.
* Permit monitoring agents to communicate only with their intended collectors.
* Configure network policies when monitoring workloads inside Kubernetes.
* Avoid opening unused monitoring ports.
* Account for stateful firewall behavior and the actual connection initiator.

# 🗁 Checking Monitoring Ports

**Display listening TCP and UDP sockets:**

```bash
sudo ss -tulnp
```

**Check common monitoring ports:**

```bash
sudo ss -tulnp | grep -E ':(3000|3001|5044|5601|5665|5666|8086|8125|9000|9090|9091|9093|9100|9182|9200|19999)\b'
```

**Test TCP connectivity:**

```bash
# Prometheus
nc -vz 192.0.2.10 9090

# Grafana
nc -vz 192.0.2.10 3000

# Node Exporter
nc -vz 192.0.2.20 9100

# Windows Exporter
nc -vz 192.0.2.30 9182

# Elasticsearch
nc -vz 192.0.2.10 9200
```

**Check HTTP endpoints:**

```bash
# Prometheus
curl -I http://192.0.2.10:9090/

# Grafana
curl -I http://192.0.2.10:3000/

# Node Exporter
curl http://192.0.2.20:9100/metrics

# Loki readiness
curl http://192.0.2.10:3100/ready

# Netdata
curl -I http://192.0.2.10:19999/
```

**Scan selected TCP ports:**

```bash
nmap -sV -p 3000,3001,5044,5601,5665,5666,8086,9000,9090,9091,9093,9100,9182,9200,19999 \
  192.0.2.10
```

**Scan selected UDP ports:**

```bash
sudo nmap -sU -p 161,162,8125,25826 192.0.2.10
```

UDP scanning may return inconclusive results because many UDP services do not respond to arbitrary probes.

# 🗁 Troubleshooting Monitoring Connectivity

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Prometheus target is DOWN | Exporter unavailable or scrape traffic blocked | Check target port and Prometheus target status |
| Grafana dashboard shows no data | Data source connection or query problem | Test the data source and inspect queries |
| Node Exporter metrics unavailable | Exporter stopped or TCP 9100 blocked | Check exporter service and listening port |
| Windows metrics unavailable | Exporter stopped or firewall restriction | Check Windows Exporter service and port 9182 |
| SNMP device not responding | Wrong community or credentials, ACL, or UDP restriction | Verify SNMP version, authentication, and UDP 161 |
| Zabbix agent unavailable | Agent configuration or firewall problem | Check TCP 10050 and server configuration |
| Nagios NRPE check fails | NRPE service stopped or unauthorized source | Check TCP 5666 and allowed hosts |
| Logs are missing | Collector input or forwarding configuration problem | Check input listener and destination |
| Elasticsearch connection fails | API unavailable, TLS issue, or authentication failure | Check port 9200 and cluster health |
| OpenTelemetry data missing | Receiver not enabled or exporter misconfigured | Check OTLP ports and Collector pipelines |
| Jaeger traces unavailable | Ingestion endpoint or collector configuration problem | Check collector logs and configured protocol |
| Alert notifications not delivered | Alert routing or receiver configuration problem | Inspect Alertmanager configuration and logs |
| Uptime Kuma reports false outages | Probe target unreachable from monitoring host | Test DNS, routing, and target connectivity |

**Useful diagnostic commands:**

```bash
# Check Prometheus service
sudo systemctl status prometheus

# Check Grafana service
sudo systemctl status grafana-server

# Check Node Exporter service
sudo systemctl status prometheus-node-exporter

# Check Zabbix Agent service
sudo systemctl status zabbix-agent

# Inspect recent Prometheus logs
sudo journalctl -u prometheus -n 50 --no-pager

# Inspect recent Grafana logs
sudo journalctl -u grafana-server -n 50 --no-pager

# Inspect firewall status
sudo ufw status verbose

# Inspect listening ports
sudo ss -tulnp
```

Service names vary depending on the operating system, package, and deployment method.

# 🗁 Monitoring Protocols and Port Selection

| Protocol / Technology | Typical Port | Primary Use |
|---|---:|---|
| HTTP / HTTPS | 80 / 443 | Web dashboards and APIs |
| Prometheus exposition | Configurable | Metrics scraping |
| SNMP | 161 / 162 | Network device monitoring |
| Syslog | 514 | Log transmission |
| Syslog over TLS | 6514 | Encrypted log transmission |
| StatsD | 8125 | Application metrics |
| OTLP | 4317 / 4318 | OpenTelemetry ingestion |
| TCP | Configurable | Application and service checks |
| ICMP | No TCP/UDP port | Reachability and packet diagnostics |
| DNS | 53 | DNS monitoring and resolution |

**Important distinction:**

* Metrics describe numerical measurements over time.
* Logs record discrete events and messages.
* Traces describe request execution across distributed components.
* Alerts represent conditions that require attention.
* Dashboards present monitoring data in a visual form.

Monitoring platforms may use multiple protocols simultaneously. A service can be reachable through its web interface while its metrics ingestion or internal cluster communication remains unavailable.

# 🗁 Security Best Practices

Monitoring systems often collect sensitive infrastructure information, including hostnames, IP addresses, application behavior, internal service names, and operational events.

Apply these practices:

* Restrict monitoring interfaces to authorized users.
* Use HTTPS for dashboard and API access.
* Enforce strong authentication and role-based access control.
* Prefer SNMPv3 over SNMPv1 and SNMPv2c.
* Restrict exporter access to authorized collectors.
* Protect Elasticsearch and database endpoints.
* Use TLS for remote log and telemetry transmission where supported.
* Restrict cluster communication to trusted nodes.
* Avoid exposing Prometheus, Grafana, exporters, and monitoring APIs publicly.
* Protect monitoring configuration files and credentials.
* Apply network segmentation between management and application networks.
* Monitor changes to firewall rules and listening services.
* Configure log retention and access policies.
* Keep monitoring agents and servers updated.

# 🗁 Quick Reference Commands

```bash
# Display listening ports
sudo ss -tulnp

# Check Prometheus
nc -vz 192.0.2.10 9090

# Check Grafana
nc -vz 192.0.2.10 3000

# Check Node Exporter
curl http://192.0.2.20:9100/metrics

# Check Windows Exporter
curl http://192.0.2.30:9182/metrics

# Check Zabbix Agent
nc -vz 192.0.2.20 10050

# Check Zabbix Server
nc -vz 192.0.2.10 10051

# Check SNMP
snmpget -v2c -c <COMMUNITY> 192.0.2.50 sysDescr.0

# Check Elasticsearch
curl http://192.0.2.10:9200/_cluster/health

# Check Loki
curl http://192.0.2.10:3100/ready

# Check InfluxDB
curl http://192.0.2.10:8086/health

# Check Netdata
curl -I http://192.0.2.10:19999/

# Scan common monitoring TCP ports
nmap -sV -p 3000,3001,5601,5665,5666,8086,9000,9090,9093,9100,9182,9200,19999 \
  192.0.2.10
```

# 🗁 Key Takeaways

* Prometheus commonly uses TCP 9090 for its web interface and API.
* Grafana commonly uses TCP 3000 for dashboards.
* Node Exporter commonly uses TCP 9100 for Linux host metrics.
* Windows Exporter commonly uses TCP 9182 for Windows metrics.
* Alertmanager commonly uses TCP 9093 and TCP/UDP 9094 when clustering is enabled.
* SNMP uses UDP 161 for queries and UDP 162 for traps.
* Zabbix commonly uses TCP 10050 and 10051 for agent and server communication.
* Nagios NRPE commonly uses TCP 5666.
* OpenTelemetry uses TCP 4317 for gRPC and TCP 4318 for HTTP.
* Elasticsearch commonly uses TCP 9200 for its HTTP API and TCP 9300 for internal cluster communication.
* Logstash commonly uses TCP 5044 for Beats input.
* Kibana commonly uses TCP 5601.
* Loki commonly uses TCP 3100.
* Syslog commonly uses port 514, while syslog over TLS commonly uses TCP 6514.
* Netdata commonly uses TCP 19999.
* Always verify the actual service configuration before creating firewall rules.
