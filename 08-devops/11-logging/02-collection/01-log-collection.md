# Log Collection

Log collection is the process of gathering log records from applications, containers, operating systems, databases, network devices, and infrastructure services.

Collected logs are typically sent to a centralized logging platform where they can be stored, searched, analyzed, and monitored.

In DevOps environments, log collection is an essential part of observability because applications and infrastructure often run across multiple servers, containers, virtual machines, and cloud platforms.

Without a reliable collection strategy, important events may remain isolated on individual machines or disappear when temporary infrastructure is destroyed.

# 🗁 What Is Log Collection?

Log collection involves retrieving log data from its original source and making it available for further processing.

Common log sources include:

* Application log files.
* Linux system logs.
* Docker container logs.
* Kubernetes container logs.
* Nginx and Apache access logs.
* Database logs.
* Firewall and network device logs.
* Cloud platform audit logs.

For example, a production application may run across several servers. Each server generates application and system logs.

A log collector gathers these records and sends them to a centralized destination.

# 🗁 Log Collection Architecture

A typical log collection architecture contains the following components:

1. **Log Sources:** Applications and infrastructure generate log events.
2. **Log Collectors:** Agents or services retrieve log records.
3. **Processing:** Records are parsed, filtered, enriched, or normalized.
4. **Forwarding:** Processed records are transmitted to a logging destination.
5. **Storage:** Logs are stored in a centralized system.
6. **Analysis:** Engineers search, visualize, and investigate collected events.

```mermaid
flowchart TD
    A["Application Logs"] --> D["Log Collector"]
    B["System Logs"] --> D
    C["Container Logs"] --> D
    E["Web Server Logs"] --> D
    F["Database Logs"] --> D

    D --> G["Parsing and Processing"]
    G --> H["Log Forwarding"]
    H --> I["Centralized Storage"]
    I --> J["Search and Analysis"]
    J --> K["Dashboards and Alerts"]
```

# 🗁 Types of Log Collection

Different collection methods are suitable for different infrastructure environments.

**Agent-Based Collection**

An agent is installed on the machine that generates logs.

The agent reads local files, system journals, or container logs and forwards them to a centralized platform.

Examples:

* Fluent Bit.
* Fluentd.
* Filebeat.
* Vector.

Advantages:

* Local access to log sources.
* Continuous log collection.
* Flexible filtering and processing.
* Suitable for distributed infrastructure.

Disadvantages:

* Requires agent installation and configuration.
* Consumes local CPU and memory.
* Agent upgrades and maintenance are necessary.

**Agentless Collection**

Logs are collected remotely without installing a dedicated logging agent on every source machine.

Common methods include:

* Syslog forwarding.
* SSH-based collection.
* HTTP log endpoints.
* Cloud provider logging integrations.
* Native platform APIs.

Advantages:

* Less software to install on source systems.
* Useful for network devices and managed services.
* Centralized collection configuration.

Disadvantages:

* Remote connectivity is required.
* Some collection methods introduce additional latency.
* Authentication and access management can be complex.

**Application-Level Collection**

Applications send log events directly to a logging endpoint or service.

For example, an application may use a logging library to send structured events over HTTP.

Advantages:

* Application-specific context can be included.
* Direct integration with observability platforms.
* Flexible event formatting.

Disadvantages:

* Application code becomes dependent on logging integration.
* Network failures can affect delivery.
* Logging configuration must be maintained across applications.

# 🗁 Log Collection Methods

Common methods include:

| Method | Description | Typical Use |
|---|---|---|
| File Tailing | Continuously reads log files | Application logs |
| System Journal | Reads operating-system journal entries | Linux services |
| Standard Output | Collects container output streams | Docker and Kubernetes |
| Syslog | Receives forwarded system messages | Network devices and servers |
| HTTP API | Receives log events over HTTP | Application integrations |
| Cloud Integration | Retrieves provider-managed logs | Cloud infrastructure |
| Database Export | Retrieves database diagnostic records | Database monitoring |

# 🗁 File-Based Log Collection

Many applications write logs to files.

A log collector monitors these files and reads new entries as they are appended.

Example log file:

```text
/var/log/myapp/application.log
```

A collector can monitor the file continuously rather than repeatedly reading the entire file.

Common file collection requirements include:

* Tracking file positions.
* Detecting file changes.
* Handling log rotation.
* Processing multiline events.
* Recovering from temporary interruptions.
* Maintaining delivery state.

A file offset or checkpoint helps a collector resume reading from the last processed position after a restart.

Example using Fluent Bit:

```ini
[SERVICE]
    Flush        5
    Log_Level    info
    Parsers_File parsers.conf

[INPUT]
    Name              tail
    Path              /var/log/myapp/*.log
    Tag               application.*
    Read_from_Head    true
    DB                /var/lib/fluent-bit/application.db

[OUTPUT]
    Name   stdout
    Match  application.*
```

This configuration:

* Monitors application log files.
* Assigns tags to collected records.
* Reads existing content from the beginning when appropriate.
* Maintains file tracking information.
* Sends collected records to standard output.

The actual deployment should ensure that the state database directory is writable and persistent where required.

# 🗁 Linux System Log Collection

Linux systems commonly use systemd-journald or traditional syslog services.

With systemd-journald, logs can be inspected using:

```bash
# Display system journal entries
journalctl

# Follow new journal entries
journalctl -f

# Collect logs from a specific service
journalctl -u nginx

# Display logs from the current boot
journalctl -b

# Export journal records as JSON
journalctl -o json
```

A log collector can read journal entries directly or receive messages through a syslog service.

For example, Fluent Bit supports systemd journal collection through its `systemd` input plugin.

Example:

```ini
[INPUT]
    Name              systemd
    Tag               system.*
    Read_From_Tail    On
    DB                /var/lib/fluent-bit/systemd.db

[OUTPUT]
    Name   stdout
    Match  system.*
```

This allows journal entries to enter the same processing pipeline as application logs.

# 🗁 Docker Log Collection

Docker containers commonly expose application output through standard output and standard error.

Docker logging drivers determine how container logs are handled.

Check the configured logging driver:

```bash
docker info --format '{{.LoggingDriver}}'
```

Inspect a container's logging configuration:

```bash
docker inspect \
  --format '{{.HostConfig.LogConfig.Type}}' \
  web-app
```

Read container logs:

```bash
docker logs web-app
```

Follow logs:

```bash
docker logs -f web-app
```

Common Docker logging drivers include:

| Driver | Purpose |
|---|---|
| `json-file` | Stores container logs as JSON files |
| `local` | Uses Docker's local log storage format |
| `journald` | Sends logs to systemd-journald |
| `syslog` | Forwards logs to a syslog server |
| `fluentd` | Forwards logs to Fluentd |
| `gelf` | Sends logs using GELF |

A centralized logging system can collect Docker logs directly or use a node-level logging agent.

# 🗁 Kubernetes Log Collection

Kubernetes applications commonly write logs to standard output and standard error.

The container runtime stores container log output on the node, and a logging agent can collect it.

A common Kubernetes architecture uses a DaemonSet to run one logging agent on each eligible node.

```mermaid
flowchart TD
    A["Pod on Node 1"] --> D["Logging Agent"]
    B["Pod on Node 2"] --> E["Logging Agent"]
    C["Pod on Node 3"] --> F["Logging Agent"]

    D --> G["Centralized Logging Platform"]
    E --> G
    F --> G
```

A DaemonSet ensures that the logging agent runs on each eligible node according to its scheduling rules.

Common node-level collectors include:

* Fluent Bit.
* Fluentd.
* Filebeat.
* Vector.

Example Kubernetes DaemonSet structure:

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
          image: fluent/fluent-bit:3.2
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

This is an illustrative skeleton rather than a complete production deployment. A real deployment also requires appropriate configuration, image-version management, resource limits, security settings, and permissions for accessing container logs.

Inspect Kubernetes logs:

```bash
# List pods
kubectl get pods -A

# Read logs from a pod
kubectl logs my-pod -n default

# Follow logs
kubectl logs -f my-pod -n default

# Read logs from a particular container
kubectl logs my-pod -c app -n default
```

# 🗁 Centralized Log Collection

Centralized log collection gathers records from multiple sources into a common platform.

For example:

```text
Server 1 ─┐
Server 2 ─┤
Server 3 ─┼──> Log Collectors ──> Centralized Logging Platform
Docker  ──┤
Kubernetes┘
```

Benefits include:

* One location for searching logs.
* Easier troubleshooting across services.
* Centralized retention management.
* Cross-server event correlation.
* Shared operational dashboards.
* Better incident investigation.
* Reduced dependence on individual machines.

Centralized collection is particularly important for ephemeral infrastructure, where application instances may be replaced frequently.

# 🗁 Log Collection Challenges

Log collection introduces several operational challenges.

**High Log Volume**

Large applications can generate millions of log events.

Solutions:

* Filter unnecessary events.
* Reduce excessive DEBUG logging.
* Use buffering and batching.
* Apply appropriate retention policies.

**Network Failures**

A collector may temporarily lose connectivity to the logging destination.

Solutions:

* Configure local buffering.
* Use persistent queues where supported.
* Implement retry policies.
* Monitor delivery failures.

**Log Rotation**

Applications may rotate or replace log files while collectors are reading them.

Solutions:

* Use collectors that track file identity and offsets.
* Configure rotation-aware file discovery.
* Test rename and copy-truncate rotation behavior.

**Multiline Logs**

Stack traces and other multiline events may be split into separate records.

Solutions:

* Configure multiline parsers.
* Use structured single-record error events when possible.
* Test event boundaries carefully.

**Resource Consumption**

Collectors consume CPU, memory, storage, and network bandwidth.

Solutions:

* Set resource limits.
* Monitor collector performance.
* Tune batch sizes and flush intervals.
* Avoid unnecessary parsing and enrichment.

**Data Loss**

Events may be lost during application crashes, collector restarts, or network interruptions.

Solutions:

* Use persistent buffering.
* Configure checkpoints.
* Monitor dropped-record counters.
* Choose delivery guarantees appropriate to the application.

# 🗁 Log Collection Reliability

A reliable collection pipeline should address several properties.

| Property | Purpose |
|---|---|
| Checkpointing | Resume collection from a known position |
| Buffering | Temporarily store records before forwarding |
| Retry | Recover from temporary delivery failures |
| Backpressure | Control ingestion when downstream systems slow down |
| Deduplication | Handle repeated events where necessary |
| Monitoring | Detect collector failures and dropped records |
| Persistent Queues | Preserve buffered data across supported restarts |

Exactly-once delivery is difficult to guarantee across distributed logging pipelines. Many systems use at-least-once delivery with event identifiers or deduplication strategies to handle duplicates.

# 🗁 Log Collection Security

Collected logs may contain operational details and sensitive information.

Important security practices include:

* Encrypt log traffic using TLS where supported.
* Authenticate logging agents and receivers.
* Restrict access to log sources and destinations.
* Use least-privilege permissions.
* Avoid collecting unnecessary sensitive data.
* Protect collector configuration and credentials.
* Validate incoming log records.
* Monitor unauthorized changes to logging configurations.

Logs should be treated as operational data that requires appropriate access controls and protection.

# 🗁 Practical Example: Multi-Server Collection

Consider an environment containing three application servers:

| Server | Log Source |
|---|---|
| `app-server-01` | `/var/log/app/application.log` |
| `app-server-02` | `/var/log/app/application.log` |
| `app-server-03` | `/var/log/app/application.log` |

Each server runs a logging agent.

The agents collect records and forward them to a centralized logging endpoint.

Example event from one server:

```json
{
  "timestamp": "2026-11-29T10:15:32Z",
  "level": "ERROR",
  "service": "order-api",
  "hostname": "app-server-01",
  "message": "Database connection failed"
}
```

The centralized platform can filter records using fields such as:

```text
service = "order-api"
level = "ERROR"
```

Engineers can then identify whether the same problem is occurring on one server or across the entire application environment.

# 🗁 Log Collection Best Practices

* Define all important log sources before deployment.
* Prefer structured logs for modern applications.
* Use lightweight collectors where possible.
* Centralize logs from distributed infrastructure.
* Configure checkpoints and persistent buffering.
* Handle rotation and multiline events correctly.
* Monitor collection delays and dropped records.
* Protect log traffic and collector credentials.
* Apply filtering without discarding important diagnostic events.
* Test collection recovery after collector restarts.
* Set appropriate resource limits.
* Document the collection architecture and operational procedures.

# 🗁 Key Takeaways

* Log collection gathers events from applications and infrastructure.
* Collection can use agents, remote integrations, or application-level delivery.
* File tailing, system journals, container streams, and syslog are common collection methods.
* Docker and Kubernetes environments commonly collect application output from standard streams.
* Centralized collection simplifies troubleshooting across distributed systems.
* Checkpointing, buffering, retries, and monitoring improve collection reliability.
* Security and access controls are essential throughout the collection pipeline.
