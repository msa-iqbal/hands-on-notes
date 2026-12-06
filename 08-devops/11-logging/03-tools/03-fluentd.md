# Fluentd

Fluentd is an open-source data collector designed to unify log collection, processing, and forwarding across distributed infrastructure.

It provides a flexible, plugin-based architecture that allows applications, servers, containers, and cloud services to send logs into a centralized pipeline.

Fluentd is commonly used in DevOps environments to collect logs from multiple sources, transform records into consistent formats, and deliver them to storage systems and observability platforms.

# 🗁 What Is Fluentd?

Fluentd acts as a unified logging layer between log producers and log destinations.

Instead of configuring every application to communicate directly with multiple logging systems, applications can send their records to Fluentd.

Fluentd then handles processing, filtering, buffering, and forwarding.

```text id="j9w8qh"
Application Servers ──┐
Docker Containers ────┤
Kubernetes Nodes ─────┤
Database Servers ────┼──> Fluentd
System Logs ──────────┤       |
Network Devices ──────┘       v
                         Processing
                              |
                              v
                       Centralized Storage
                              |
                              v
                       Search and Analysis
```

# 🗁 Fluentd Architecture

Fluentd uses a plugin-based architecture built around a data processing pipeline.

Its main components include:

| Component | Responsibility |
|---|---|
| Input Plugins | Collect events from sources |
| Parser Plugins | Convert raw messages into structured records |
| Filter Plugins | Modify, enrich, or discard records |
| Buffer | Temporarily store events before delivery |
| Output Plugins | Send events to destinations |
| Routing | Direct events to matching outputs |

A typical pipeline:

```mermaid id="4mjgzs"
flowchart TD
    A["Log Sources"] --> B["Input Plugins"]
    B --> C["Parser"]
    C --> D["Filter"]
    D --> E["Routing"]
    E --> F["Buffer"]
    F --> G["Output Plugin"]
    G --> H["Centralized Logging"]
```

Fluentd uses tags to identify events and determine how they move through the pipeline.

# 🗁 Fluentd vs. Fluent Bit

Fluentd and Fluent Bit are related projects, but they have different resource and processing characteristics.

| Feature | Fluentd | Fluent Bit |
|---|---|---|
| Primary Language | Ruby and C | C |
| Resource Usage | Generally higher | Lightweight |
| Main Purpose | Flexible data collection and processing | Efficient collection and forwarding |
| Plugin Architecture | Yes | Yes |
| Processing | Extensive plugin ecosystem | Efficient built-in processing |
| Buffering | Memory and file-based buffering | Memory and filesystem buffering |
| Kubernetes | Supported | Widely used |
| Typical Deployment | Centralized collectors and processing services | Node-level agents and edge systems |

A common architecture uses Fluent Bit on individual servers or Kubernetes nodes and Fluentd as a centralized processing layer.

```text id="h84zmp"
Application Servers
        |
        v
   Fluent Bit
        |
        v
     Fluentd
        |
        v
 Elasticsearch / Other Storage
```

This separation allows lightweight agents to collect and forward events while centralized Fluentd instances perform more complex processing.

# 🗁 Installing Fluentd

Fluentd installation depends on the operating system and deployment method.

The Fluentd project provides installation options through its official packages, container images, and Ruby-based distribution.

For Debian-based systems, the package installation process commonly uses the Fluent package repository.

After configuring the official repository for the distribution:

```bash id="1us13x"
sudo apt-get update
sudo apt-get install fluentd
```

Check the installation:

```bash id="jwrp6n"
fluentd --version
```

The package name and service configuration may differ depending on the distribution and installation method.

# 🗁 Starting and Managing Fluentd

If Fluentd was installed with a system service:

```bash id="x1bc7w"
sudo systemctl start fluentd
```

Check service status:

```bash id="bslzjq"
sudo systemctl status fluentd
```

Enable startup at boot:

```bash id="9l8qso"
sudo systemctl enable fluentd
```

Restart Fluentd:

```bash id="m8g5ji"
sudo systemctl restart fluentd
```

Inspect service logs:

```bash id="yvn9kf"
sudo journalctl -u fluentd -f
```

The service name depends on the package and installation method.

# 🗁 Fluentd Configuration File

Fluentd commonly uses a configuration file named:

```text id="w2y4sq"
/etc/fluent/fluent.conf
```

The configuration describes the logging pipeline.

Important directives include:

* `<source>`: Defines where events originate.
* `<filter>`: Modifies events.
* `<match>`: Defines event destinations and routing.
* `<label>`: Groups routing rules.
* `<system>`: Defines global Fluentd settings.

Example:

```xml id="y7v3qp"
<system>
  log_level info
</system>

<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match **>
  @type stdout
</match>
```

This configuration:

1. Enables Fluentd's Forward input.
2. Listens on TCP port `24224`.
3. Receives forwarded events.
4. Writes matching records to standard output.

The Forward input should be protected with authentication and network restrictions in production.

# 🗁 Input Plugins

Input plugins collect events from different sources.

Common Fluentd input plugins include:

| Plugin | Purpose |
|---|---|
| `in_tail` | Reads log files |
| `in_forward` | Receives Fluent Forward protocol events |
| `in_http` | Receives HTTP requests |
| `in_syslog` | Receives syslog messages |
| `in_tcp` | Receives TCP events |
| `in_udp` | Receives UDP events |
| `in_exec` | Executes external commands to collect data |

**Reading a Log File**

The `in_tail` plugin monitors files and reads new records.

Example:

```xml id="o4kjwa"
<source>
  @type tail
  path /var/log/myapp/application.log
  pos_file /var/log/fluentd/myapp.pos
  tag application.logs

  <parse>
    @type none
  </parse>
</source>
```

Important settings:

| Setting | Purpose |
|---|---|
| `path` | Log file location |
| `pos_file` | Stores the file reading position |
| `tag` | Identifies collected events |
| `parse` | Defines how incoming records are interpreted |

The position file allows Fluentd to resume reading from the previous offset after a restart.

Ensure the position file is stored in a persistent, writable directory.

# 🗁 Parsing Log Records

Parsing converts raw log messages into structured records.

For example, an application may produce:

```text id="c1js48"
2026-11-29 11:20:30 ERROR Database connection failed
```

A parser can extract its fields.

Example configuration:

```xml id="ny8lsk"
<source>
  @type tail
  path /var/log/myapp/application.log
  pos_file /var/log/fluentd/myapp.pos
  tag application.logs

  <parse>
    @type regexp
    expression /^(?<time>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (?<level>[A-Z]+) (?<message>.*)$/
    time_key time
    time_format %Y-%m-%d %H:%M:%S
  </parse>
</source>
```

The resulting event contains:

```json id="5ew2ns"
{
  "level": "ERROR",
  "message": "Database connection failed"
}
```

The timestamp is also assigned to the event's time metadata.

# 🗁 JSON Log Parsing

Applications often produce JSON logs.

Example:

```json id="vtgxxq"
{
  "timestamp": "2026-11-29T11:20:30Z",
  "level": "ERROR",
  "service": "payment-api",
  "message": "Database connection failed"
}
```

Fluentd can parse JSON directly.

```xml id="d3xw5f"
<source>
  @type tail
  path /var/log/myapp/application.json
  pos_file /var/log/fluentd/application-json.pos
  tag application.json

  <parse>
    @type json
    time_key timestamp
    time_format %Y-%m-%dT%H:%M:%SZ
  </parse>
</source>
```

Structured JSON logging generally simplifies processing and reduces the need for complex regular expressions.

# 🗁 Filter Plugins

Filter plugins modify records before they reach their destination.

Common filters include:

| Plugin | Purpose |
|---|---|
| `record_transformer` | Add, remove, or modify fields |
| `grep` | Include or exclude records |
| `parser` | Parse a field into structured data |
| `record_modifier` | Modify record fields |
| `stdout` | Output records for debugging |

**Adding Metadata**

```xml id="tq7j1x"
<filter application.**>
  @type record_transformer

  <record>
    environment production
    team platform
  </record>
</filter>
```

This adds environment and team information to matching records.

**Filtering Error Logs**

```xml id="q6w1jt"
<filter application.**>
  @type grep

  <regexp>
    key level
    pattern ^ERROR$
  </regexp>
</filter>
```

This keeps records whose `level` field matches `ERROR`.

**Removing Unnecessary Fields**

```xml id="k3j2rr"
<filter application.**>
  @type record_transformer
  remove_keys debug_data,temporary_field
</filter>
```

Filtering and field removal can reduce storage usage and improve downstream processing.

# 🗁 Routing with Tags

Tags identify events and control how Fluentd routes them.

Example sources:

```xml id="4kh9gw"
<source>
  @type tail
  path /var/log/nginx/access.log
  pos_file /var/log/fluentd/access.pos
  tag nginx.access

  <parse>
    @type none
  </parse>
</source>

<source>
  @type tail
  path /var/log/nginx/error.log
  pos_file /var/log/fluentd/error.pos
  tag nginx.error

  <parse>
    @type none
  </parse>
</source>
```

Separate outputs can be configured:

```xml id="o0gsv8"
<match nginx.access>
  @type stdout
</match>

<match nginx.error>
  @type stdout
</match>
```

Wildcard matching is also supported:

```xml id="v4qg9k"
<match nginx.**>
  @type stdout
</match>
```

The `nginx.**` pattern matches tags under the `nginx` hierarchy.

# 🗁 Output Plugins

Output plugins send events to external destinations.

Common outputs include:

| Plugin | Destination |
|---|---|
| `out_stdout` | Standard output |
| `out_file` | Local files |
| `out_forward` | Another Fluentd or compatible Forward receiver |
| `out_http` | HTTP endpoint |
| `out_elasticsearch` | Elasticsearch |
| `out_s3` | Amazon S3 |
| `out_kafka` | Apache Kafka |
| `out_opensearch` | OpenSearch |

Some outputs require separately installed plugins.

**Standard Output**

```xml id="1vvw4e"
<match **>
  @type stdout
</match>
```

**File Output**

```xml id="5rtvnn"
<match application.**>
  @type file
  path /var/log/fluentd/aggregated
</match>
```

**Elasticsearch Output**

```xml id="0f8q2s"
<match application.**>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
</match>
```

The Elasticsearch output plugin must be installed and configured with appropriate connectivity and authentication.

# 🗁 Buffering

Fluentd uses buffers to temporarily store events before delivering them to an output.

Buffering is important when:

* A destination becomes temporarily unavailable.
* Event generation exceeds destination processing capacity.
* Network connections are interrupted.
* Large volumes of logs arrive simultaneously.

Fluentd supports memory and file-based buffering.

**Memory Buffering**

Records are temporarily stored in memory.

Advantages:

* Fast processing.
* Low disk I/O.
* Simple configuration.

Disadvantages:

* Limited by available memory.
* Buffered records can be lost during process or machine failures.

**File Buffering**

Records are written to disk before delivery.

Example:

```xml id="8sz5pj"
<match application.**>
  @type forward

  <server>
    host 192.168.1.100
    port 24224
  </server>

  <buffer>
    @type file
    path /var/log/fluentd/buffer/application
    flush_interval 5s
    retry_forever true
  </buffer>
</match>
```

This configuration uses file-based buffering and retries delivery.

The buffer directory must have sufficient disk capacity and appropriate permissions.

# 🗁 Retry and Delivery Management

Fluentd supports retry mechanisms for failed output operations.

Important retry settings include:

| Setting | Purpose |
|---|---|
| `retry_forever` | Continue retrying indefinitely |
| `retry_max_times` | Maximum retry attempts |
| `retry_wait` | Initial retry delay |
| `retry_type` | Retry delay strategy |
| `retry_max_interval` | Maximum retry interval |
| `retry_timeout` | Maximum retry duration where supported |

Example:

```xml id="v7cn1w"
<buffer>
  @type file
  path /var/log/fluentd/buffer/application
  retry_type exponential_backoff
  retry_wait 1s
  retry_max_interval 60s
  retry_forever true
</buffer>
```

Exponential backoff gradually increases the delay between repeated delivery attempts.

Production systems should monitor retry counts, queue growth, and storage consumption.

# 🗁 Fluent Forward Protocol

Fluentd uses the Fluent Forward protocol to exchange structured events between Fluent-compatible systems.

It supports event forwarding with:

* Tags.
* Timestamps.
* Structured records.
* Event metadata.
* Acknowledgment mechanisms.
* Optional transport security.

Example receiver:

```xml id="k6x7tb"
<source>
  @type forward
  bind 0.0.0.0
  port 24224
</source>
```

Example sender:

```xml id="h51v4s"
<match application.**>
  @type forward

  <server>
    host 192.168.1.100
    port 24224
  </server>
</match>
```

This creates a forwarding relationship between two Fluent-compatible systems.

For production, configure authentication, TLS where supported, network restrictions, and appropriate buffer settings.

# 🗁 Fluentd in Docker

Fluentd can run as a centralized logging service for Docker environments.

Example:

```bash id="9v7l8n"
docker run -d \
  --name fluentd \
  -p 24224:24224 \
  -v ./fluent.conf:/fluentd/etc/fluent.conf:ro \
  fluent/fluentd:v1-debian
```

This example exposes the Fluent Forward port and mounts a custom configuration.

The selected image tag should be pinned to a version appropriate for the deployment.

A Docker container can send logs using the Fluentd logging driver:

```bash id="5d4c1x"
docker run -d \
  --name web-app \
  --log-driver=fluentd \
  --log-opt fluentd-address=tcp://127.0.0.1:24224 \
  nginx
```

The address must be reachable from the container's network namespace. When the Fluentd receiver runs in another container, use the appropriate service name or network address instead of assuming that `127.0.0.1` refers to the host.

# 🗁 Fluentd in Kubernetes

Fluentd can be deployed as a DaemonSet to collect logs from Kubernetes nodes.

Typical architecture:

```mermaid id="xj7f6g"
flowchart TD
    A["Application Pods"] --> D["Container Runtime Logs"]
    B["Application Pods"] --> D
    C["Application Pods"] --> D
    D --> E["Fluentd DaemonSet"]
    E --> F["Kubernetes Metadata Enrichment"]
    F --> G["Centralized Logging Backend"]
```

A DaemonSet schedules a Fluentd agent on each eligible node.

Example:

```yaml id="t1e4pm"
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      containers:
        - name: fluentd
          image: fluent/fluentd:v1-debian
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
            - name: config
              mountPath: /fluentd/etc
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: config
          configMap:
            name: fluentd-config
```

This is a simplified deployment example. A complete production configuration requires appropriate container log paths, permissions, resource limits, plugin installation, backend connectivity, and persistent buffering where needed.

**Kubernetes Metadata Enrichment**

Fluentd can use Kubernetes metadata plugins to add contextual information to container logs.

Useful metadata includes:

* Namespace.
* Pod name.
* Container name.
* Container ID.
* Labels.
* Annotations.

This makes it easier to filter logs by workload, namespace, and application.

# 🗁 Monitoring Fluentd

Fluentd provides monitoring capabilities through its built-in monitoring endpoints and plugins.

The `monitor_agent` input exposes internal metrics over HTTP.

Example:

```xml id="w7rj3c"
<source>
  @type monitor_agent
  bind 127.0.0.1
  port 24220
</source>
```

Inspect the monitoring endpoint:

```bash id="l9d0up"
curl http://127.0.0.1:24220/api/plugins.json
```

Monitoring can reveal:

* Plugin status.
* Input event counts.
* Output event counts.
* Buffer queue length.
* Retry counts.
* Plugin errors.
* Processing throughput.

For production monitoring, restrict access to the endpoint and integrate metrics with an appropriate monitoring platform.

# 🗁 Fluentd Security

A centralized logging service can receive data from many infrastructure components, making it an important security boundary.

Recommended controls include:

* Enable authentication for remote clients.
* Use TLS for supported connections.
* Restrict listening interfaces.
* Apply firewall rules.
* Protect configuration files.
* Secure buffer directories.
* Avoid logging secrets and credentials.
* Filter sensitive fields before storage.
* Keep Fluentd and its plugins updated.
* Use trusted plugin sources.
* Monitor unauthorized connection attempts.

A Forward input exposed on all network interfaces should never be treated as automatically secure.

# 🗁 Troubleshooting Fluentd

**Check Service Status**

```bash id="q50s8e"
sudo systemctl status fluentd
```

**Inspect Service Logs**

```bash id="9f2f3m"
sudo journalctl -u fluentd -n 100
```

**Follow Logs in Real Time**

```bash id="e8x9t2"
sudo journalctl -u fluentd -f
```

**Validate Configuration**

Run Fluentd using the configuration test option:

```bash id="m8b7zw"
fluentd --dry-run -c /etc/fluent/fluent.conf
```

**Check Listening Ports**

```bash id="t7g1pz"
sudo ss -lntp | grep 24224
```

**Check Destination Connectivity**

```bash id="c2w5kx"
nc -vz 192.168.1.100 24224
```

**Inspect Buffer Storage**

```bash id="n3y5fr"
du -sh /var/log/fluentd/buffer/
```

These checks help identify configuration, connectivity, permission, and buffering problems.

# 🗁 Common Fluentd Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| No logs received | Incorrect input configuration | Verify source plugins and paths |
| Duplicate records | Overlapping inputs or retries | Review collection and delivery behavior |
| Parser errors | Incorrect parser pattern | Test against actual log samples |
| Output failures | Destination unavailable | Verify connectivity and receiver status |
| Buffer overflow | Destination slower than ingestion | Increase capacity or scale consumers |
| High memory usage | Large memory buffers | Use file buffering and tune limits |
| Position tracking problems | Incorrect or non-persistent position file | Verify `pos_file` configuration |
| Plugin unavailable | Plugin not installed | Install a compatible plugin |
| Authentication failures | Incorrect credentials | Verify sender and receiver configuration |

# 🗁 Fluentd Best Practices

* Use structured JSON logging whenever possible.
* Assign meaningful tags to collected events.
* Use unique position files for independent tail inputs.
* Normalize and enrich records before storage.
* Filter unnecessary or sensitive fields.
* Configure file-based buffering for important log streams.
* Monitor retry counts and buffer utilization.
* Protect remote Forward endpoints.
* Use TLS and authentication where supported.
* Keep plugin versions compatible with Fluentd.
* Test configuration changes before deployment.
* Use resource limits for containerized deployments.
* Monitor Fluentd itself as part of the observability infrastructure.

# 🗁 Key Takeaways

* Fluentd is a flexible, plugin-based log collection and processing system.
* Its pipeline consists of inputs, parsers, filters, buffers, and outputs.
* Tags determine event routing.
* Fluentd supports multiple sources and destinations.
* File-based buffering helps preserve records during temporary failures.
* Fluent Forward enables communication between Fluent-compatible systems.
* Fluentd can operate as a centralized collector or Kubernetes DaemonSet.
* Monitoring, authentication, encryption, and capacity planning are essential for production deployments.
