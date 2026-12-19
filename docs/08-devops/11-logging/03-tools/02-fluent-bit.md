# Fluent Bit

Fluent Bit is an open-source, lightweight log processor and forwarder designed to collect, process, and route telemetry data from different sources to various destinations.

It is widely used in DevOps, cloud-native infrastructure, Docker, and Kubernetes environments because of its low resource consumption, flexible configuration, and support for multiple input and output plugins.

Fluent Bit can collect application logs, system logs, container logs, and other event data, transform them, and forward them to centralized logging platforms.

# 🗁 What Is Fluent Bit?

Fluent Bit is a telemetry pipeline component that performs three primary operations:

* **Collect:** Read events from files, system services, containers, and other sources.
* **Process:** Parse, filter, enrich, and modify collected events.
* **Forward:** Send processed events to storage systems, observability platforms, and other destinations.

A typical pipeline looks like this:

```text
Application Logs
       |
       v
Fluent Bit
       |
       v
   Processing
       |
       v
  Log Forwarding
       |
       v
Centralized Logging
```

Fluent Bit is written primarily in C and is designed to run efficiently in resource-constrained environments.

# 🗁 Fluent Bit Architecture

Fluent Bit uses a plugin-based architecture.

Its main components are:

| Component | Responsibility |
|---|---|
| Inputs | Collect data from sources |
| Parsers | Convert raw records into structured events |
| Filters | Modify, enrich, or remove records |
| Router | Determine where records should be sent |
| Outputs | Deliver records to destinations |
| Buffering | Temporarily store records before delivery |
| Storage | Support memory and filesystem buffering |

Architecture:

```mermaid
flowchart TD
    A["Log Sources"] --> B["Input Plugins"]
    B --> C["Parsers"]
    C --> D["Filters"]
    D --> E["Router"]
    E --> F["Output Plugins"]
    F --> G["Centralized Logging Platform"]

    D --> H["Buffering"]
    H --> E
```

Not every pipeline requires an explicit parser. Some inputs already generate structured records.

# 🗁 Fluent Bit vs. Fluentd

Fluent Bit and Fluentd are related projects in the Fluent ecosystem, but they target different operational requirements.

| Feature | Fluent Bit | Fluentd |
|---|---|---|
| Primary Language | C | Ruby |
| Resource Consumption | Lightweight | Generally higher |
| Primary Role | Collection and forwarding | Flexible data collection and processing |
| Architecture | Plugin-based | Plugin-based |
| Deployment | Agents, containers, edge systems | Servers and aggregation services |
| Kubernetes Support | Yes | Yes |
| Processing Capabilities | Efficient filtering and routing | Extensive plugin ecosystem |
| Typical Use | Node-level log collection | Advanced log processing and aggregation |

Fluent Bit is often deployed close to the log source, while Fluentd may be used as a more centralized processing layer.

They can also be used together.

# 🗁 Installing Fluent Bit on Linux

Fluent Bit provides packages and installation instructions for supported Linux distributions.

On Debian-based systems, installation can be performed using the official Fluent Bit package repository.

After configuring the repository according to the official installation instructions, install the package:

```bash
sudo apt-get update
sudo apt-get install fluent-bit
```

Check the installed version:

```bash
fluent-bit --version
```

Check the service:

```bash
sudo systemctl status fluent-bit
```

Enable the service at startup:

```bash
sudo systemctl enable fluent-bit
```

Start the service:

```bash
sudo systemctl start fluent-bit
```

Restart after configuration changes:

```bash
sudo systemctl restart fluent-bit
```

The available package repository and supported installation steps depend on the Linux distribution and architecture.

# 🗁 Fluent Bit Configuration File

The main configuration file is commonly located at:

```text
/etc/fluent-bit/fluent-bit.conf
```

A basic configuration contains service, input, filter, and output sections.

Example:

```ini
[SERVICE]
    Flush        5
    Log_Level    info

[INPUT]
    Name   tail
    Path   /var/log/myapp/*.log
    Tag    application.logs

[OUTPUT]
    Name   stdout
    Match  application.logs
```

Explanation:

* `SERVICE` defines global runtime settings.
* `INPUT` identifies the log source.
* `OUTPUT` defines the destination.
* `Tag` assigns an identifier to collected records.
* `Match` selects records for an output plugin.

The `stdout` output is useful for testing and troubleshooting.

# 🗁 Service Configuration

The `[SERVICE]` section defines global Fluent Bit behavior.

Example:

```ini
[SERVICE]
    Flush                     5
    Daemon                    Off
    Log_Level                 info
    Parsers_File              parsers.conf
    HTTP_Server               On
    HTTP_Listen               127.0.0.1
    HTTP_Port                 2020
```

Important settings:

| Setting | Purpose |
|---|---|
| `Flush` | Output flush interval in seconds |
| `Daemon` | Controls daemon mode |
| `Log_Level` | Controls Fluent Bit internal logging verbosity |
| `Parsers_File` | Loads parser definitions |
| `HTTP_Server` | Enables the monitoring HTTP server |
| `HTTP_Listen` | Defines the monitoring listener address |
| `HTTP_Port` | Defines the monitoring port |

The HTTP monitoring server should be protected appropriately when enabled.

# 🗁 Input Plugins

Input plugins collect records from different sources.

Common input plugins include:

| Plugin | Purpose |
|---|---|
| `tail` | Reads log files |
| `systemd` | Reads systemd journal records |
| `cpu` | Collects CPU metrics |
| `mem` | Collects memory metrics |
| `netif` | Collects network interface metrics |
| `http` | Receives records through HTTP |
| `forward` | Receives Fluent Forward protocol events |
| `tcp` | Receives TCP-based events |
| `dummy` | Generates test records |

**Reading Application Logs**

```ini
[INPUT]
    Name   tail
    Path   /var/log/myapp/*.log
    Tag    application.*
```

This collects records from matching files.

**Reading Systemd Journal Logs**

```ini
[INPUT]
    Name          systemd
    Tag           system.*
    Read_From_Tail On
```

The systemd input plugin reads records from the journal.

Access to journal data depends on the operating system's permissions and Fluent Bit's runtime identity.

# 🗁 Tail Input Configuration

The `tail` input is commonly used for application and container log files.

Example:

```ini
[INPUT]
    Name              tail
    Path              /var/log/myapp/*.log
    Tag               myapp.logs
    Read_from_Head    true
    Refresh_Interval  5
    DB                /var/lib/fluent-bit/myapp.db
```

Important properties:

| Property | Purpose |
|---|---|
| `Path` | Log files to monitor |
| `Tag` | Tag assigned to records |
| `Read_from_Head` | Read existing file content from the beginning |
| `Refresh_Interval` | Interval for discovering matching files |
| `DB` | SQLite database for tracking file offsets |

The database helps Fluent Bit resume reading files without unnecessarily starting from the beginning after a restart.

Ensure the database directory is writable and persistent.

# 🗁 Parsing Logs

Parsing converts unstructured log lines into structured records.

For example, a raw log entry:

```text
2026-11-29 10:30:15 ERROR Payment failed
```

Can be converted into:

```json
{
  "time": "2026-11-29 10:30:15",
  "level": "ERROR",
  "message": "Payment failed"
}
```

Define a parser in a parser configuration file:

```ini
[PARSER]
    Name        application_parser
    Format      regex
    Regex       ^(?<time>[^ ]+ [^ ]+) (?<level>[A-Z]+) (?<message>.*)$
    Time_Key    time
    Time_Format %Y-%m-%d %H:%M:%S
```

Use it with the tail input:

```ini
[INPUT]
    Name         tail
    Path         /var/log/myapp/*.log
    Tag          myapp.logs
    Parser       application_parser
```

The parser extracts timestamp, severity, and message fields.

# 🗁 JSON Log Parsing

Applications frequently generate structured JSON logs.

Example application log:

```json
{
  "timestamp": "2026-11-29T10:30:15Z",
  "level": "ERROR",
  "service": "payment-api",
  "message": "Payment failed"
}
```

A JSON parser can be configured as follows:

```ini
[PARSER]
    Name        json_parser
    Format      json
    Time_Key    timestamp
    Time_Format %Y-%m-%dT%H:%M:%SZ
```

Apply the parser:

```ini
[INPUT]
    Name      tail
    Path      /var/log/myapp/*.json
    Tag       application.json
    Parser    json_parser
```

Using structured logs reduces the need for complex regular-expression parsing.

# 🗁 Filter Plugins

Filter plugins modify records between collection and output.

Common filters include:

| Filter | Purpose |
|---|---|
| `grep` | Include or exclude records based on conditions |
| `modify` | Add, remove, or rename fields |
| `record_modifier` | Add or remove record fields |
| `parser` | Parse a field containing structured data |
| `nest` | Group or lift nested fields |
| `rewrite_tag` | Change event tags and routing |
| `kubernetes` | Enrich container logs with Kubernetes metadata |

**Adding Metadata**

```ini
[FILTER]
    Name   record_modifier
    Match  application.*
    Record environment production
    Record team platform
```

This adds two fields to matching records.

**Filtering Error Logs**

```ini
[FILTER]
    Name   grep
    Match  application.*
    Regex  level ^ERROR$
```

This keeps records whose `level` field matches `ERROR`.

**Removing Fields**

```ini
[FILTER]
    Name   modify
    Match  application.*
    Remove debug_data
```

This removes the `debug_data` field from matching records.

# 🗁 Output Plugins

Output plugins send processed records to external destinations.

Common outputs include:

| Plugin | Destination |
|---|---|
| `stdout` | Standard output |
| `forward` | Fluent Forward endpoint |
| `http` | HTTP endpoint |
| `elasticsearch` | Elasticsearch |
| `opensearch` | OpenSearch |
| `kafka` | Apache Kafka |
| `loki` | Grafana Loki |
| `s3` | Amazon S3 |

**Standard Output**

```ini
[OUTPUT]
    Name   stdout
    Match  *
```

**Elasticsearch**

```ini
[OUTPUT]
    Name                es
    Match               application.*
    Host                elasticsearch
    Port                9200
    Index               application-logs
    Suppress_Type_Name  On
```

**HTTP Endpoint**

```ini
[OUTPUT]
    Name   http
    Match  application.*
    Host   logs.example.com
    Port   443
    URI    /api/logs
    Format json
    TLS    On
```

Each output plugin has its own configuration requirements, authentication options, and delivery behavior.

# 🗁 Routing with Tags

Tags identify events and help determine which output plugins receive them.

Example:

```ini
[INPUT]
    Name   tail
    Path   /var/log/nginx/access.log
    Tag    nginx.access

[INPUT]
    Name   tail
    Path   /var/log/nginx/error.log
    Tag    nginx.error
```

Configure separate outputs:

```ini
[OUTPUT]
    Name   stdout
    Match  nginx.access

[OUTPUT]
    Name   stdout
    Match  nginx.error
```

Tags can also use wildcard matching.

Example:

```ini
[OUTPUT]
    Name   stdout
    Match  nginx.*
```

This matches both access and error log tags.

# 🗁 Buffering and Storage

Fluent Bit uses buffering to manage records between inputs and outputs.

Buffering helps handle temporary destination failures and differences between ingestion and delivery rates.

Two main storage approaches are available.

**Memory Buffering**

Records are stored in memory.

Advantages:

* Fast processing.
* Low configuration complexity.
* Suitable for lightweight workloads.

Disadvantages:

* Memory is limited.
* Buffered records may be lost during crashes or restarts.

**Filesystem Buffering**

Records can be stored on disk.

Example:

```ini
[SERVICE]
    Flush        5
    Log_Level    info
    storage.path /var/lib/fluent-bit/storage
```

Enable filesystem storage for an input:

```ini
[INPUT]
    Name          tail
    Path          /var/log/myapp/*.log
    Tag           application.*
    storage.type  filesystem
```

Configure the storage directory with appropriate ownership, permissions, and available disk capacity.

Filesystem buffering improves resilience, but it does not automatically guarantee that every record will be delivered under every failure condition.

# 🗁 Retry and Delivery

When an output destination becomes unavailable, Fluent Bit can retry delivery according to its retry configuration.

Example:

```ini
[OUTPUT]
    Name          forward
    Match         application.*
    Host          192.168.1.100
    Port          24224
    Retry_Limit   False
```

A retry limit of `False` configures unlimited retries for this output.

Production deployments should combine retry policies with:

* Filesystem buffering.
* Queue capacity planning.
* Destination health monitoring.
* Network failure handling.
* Disk usage monitoring.
* Alerting for persistent delivery failures.

Retries can lead to duplicate events depending on the transport and acknowledgment behavior.

# 🗁 Fluent Bit Monitoring

Fluent Bit provides an HTTP monitoring interface.

Example:

```ini
[SERVICE]
    HTTP_Server  On
    HTTP_Listen  127.0.0.1
    HTTP_Port    2020
```

Inspect service metrics:

```bash
curl http://127.0.0.1:2020/api/v1/metrics
```

Inspect detailed metrics:

```bash
curl http://127.0.0.1:2020/api/v1/metrics/prometheus
```

The Prometheus-compatible endpoint can be scraped by Prometheus.

Important monitoring indicators include:

* Input records.
* Output records.
* Failed output records.
* Retry counts.
* Buffer utilization.
* Memory usage.
* Storage utilization.
* Plugin errors.

The exact available metrics depend on the Fluent Bit version and enabled plugins.

# 🗁 Fluent Bit in Docker

Fluent Bit can run as a Docker container and collect logs from the host.

Example:

```bash
docker run -d \
  --name fluent-bit \
  -v /var/log:/var/log:ro \
  -v ./fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro \
  fluent/fluent-bit:latest
```

This mounts host log files as read-only and supplies a custom configuration.

For production, use a pinned image version or digest rather than relying on the mutable `latest` tag.

Also configure:

* Persistent storage for buffering and database state.
* Appropriate user permissions.
* Resource limits.
* Secure destination credentials.
* Network access to the logging backend.

# 🗁 Fluent Bit in Kubernetes

Fluent Bit is commonly deployed as a DaemonSet.

A DaemonSet ensures that a logging agent runs on each eligible node.

Typical architecture:

```mermaid
flowchart TD
    A["Application Pod"] --> D["Container Log Files"]
    B["Application Pod"] --> D
    C["Application Pod"] --> D

    D --> E["Fluent Bit DaemonSet"]
    E --> F["Kubernetes Metadata Filter"]
    F --> G["Centralized Logging Backend"]
```

A simplified DaemonSet definition:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:latest
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
            - name: config
              mountPath: /fluent-bit/etc
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: config
          configMap:
            name: fluent-bit-config
```

This is a simplified example. A production deployment needs a complete configuration, appropriate runtime log paths, service account permissions, resource limits, persistent buffering where required, and a pinned image version.

**Kubernetes Metadata Enrichment**

The Kubernetes filter can attach metadata such as:

* Pod name.
* Namespace.
* Container name.
* Container ID.
* Pod labels.
* Pod annotations, when configured.

Example:

```ini
[FILTER]
    Name                kubernetes
    Match               kube.*
    Kube_Tag_Prefix     kube.var.log.containers.
    Merge_Log           On
    Keep_Log            Off
```

The exact tag prefix must match the tags produced by the input configuration.

# 🗁 Fluent Bit Security

Log pipelines can carry sensitive application and infrastructure data.

Important security practices include:

* Use TLS for remote communication.
* Protect authentication credentials.
* Restrict access to monitoring endpoints.
* Use least-privilege filesystem permissions.
* Avoid collecting passwords and tokens.
* Apply filtering to sensitive fields.
* Validate input and output configuration.
* Restrict network access to trusted destinations.
* Use pinned and trusted container images.
* Keep Fluent Bit updated.

Example TLS settings for a supported output plugin:

```ini
[OUTPUT]
    Name            http
    Match           application.*
    Host            logs.example.com
    Port            443
    URI             /api/logs
    TLS             On
    TLS.Verify      On
```

The destination certificate must be valid and trusted by the Fluent Bit runtime.

# 🗁 Troubleshooting Fluent Bit

**Check Service Status**

```bash
sudo systemctl status fluent-bit
```

**Inspect Service Logs**

```bash
sudo journalctl -u fluent-bit -n 100
```

**Follow Fluent Bit Logs**

```bash
sudo journalctl -u fluent-bit -f
```

**Validate Configuration**

Run Fluent Bit in configuration validation mode:

```bash
fluent-bit --dry-run -c /etc/fluent-bit/fluent-bit.conf
```

Check the supported command-line options for the installed version.

**Check Input Files**

```bash
ls -lah /var/log/myapp/
```

Verify that Fluent Bit can read the files.

**Check Network Connectivity**

```bash
nc -vz 192.168.1.100 24224
```

Verify that the destination is reachable.

**Check Output Errors**

Inspect Fluent Bit's internal logs and monitoring metrics for:

* Connection failures.
* Authentication errors.
* Parsing failures.
* Buffer exhaustion.
* Retry exhaustion.
* Permission problems.

# 🗁 Common Fluent Bit Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| No logs collected | Incorrect input path | Verify file paths and permissions |
| Duplicate records | Incorrect offset tracking or overlapping inputs | Review input configuration and database state |
| Parsing errors | Incorrect parser definition | Validate the parser and sample records |
| Logs not forwarded | Incorrect output configuration | Verify destination and plugin settings |
| High memory usage | Large buffers or excessive event volume | Tune buffering and resource limits |
| Disk usage increases | Persistent queue growth | Monitor storage and destination health |
| Kubernetes metadata missing | Incorrect tags or filter configuration | Check tag format and Kubernetes filter |
| Connection failures | Firewall or destination problems | Verify connectivity and receiver status |
| Missing records after restart | Non-persistent buffering or state | Configure persistent storage |

# 🗁 Fluent Bit Best Practices

* Use structured JSON logging where possible.
* Assign meaningful and consistent tags.
* Configure appropriate input and output plugins.
* Use parsers only when records require parsing.
* Apply filters to enrich and normalize events.
* Configure filesystem buffering for important logs.
* Persist tail database files and storage directories.
* Monitor input, output, and retry metrics.
* Protect remote communication with TLS.
* Apply resource limits in containerized environments.
* Use pinned versions in production deployments.
* Test configuration changes before deployment.
* Avoid collecting unnecessary sensitive data.
* Monitor the health of the logging pipeline itself.

# 🗁 Key Takeaways

* Fluent Bit is a lightweight, plugin-based log processor and forwarder.
* Its architecture uses inputs, parsers, filters, routing, and outputs.
* It supports files, systemd journals, containers, and many other sources.
* Tags control event routing between pipeline components.
* Filters support parsing, enrichment, modification, and filtering.
* Memory and filesystem buffering help manage delivery interruptions.
* Fluent Bit is widely used as a Kubernetes node-level logging agent.
* Monitoring, secure transport, and persistent state are important for production reliability.
