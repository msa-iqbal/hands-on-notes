# Logging Troubleshooting

Logging troubleshooting is the process of identifying and resolving problems that prevent applications, infrastructure, and services from generating, collecting, processing, storing, or displaying log data correctly.

Logs provide detailed records of events occurring inside a system. They help engineers investigate failures, understand application behavior, identify security incidents, and reconstruct operational timelines.

A typical logging pipeline includes:

* Log generation.
* Log collection.
* Log parsing.
* Log forwarding.
* Log aggregation.
* Log indexing.
* Log storage.
* Log searching and analysis.
* Log retention and archival.

Common logging problems include:

* Application logs are missing.
* Log files are not being written.
* Permission denied errors.
* Incorrect log levels.
* Journald logs are unavailable.
* Log rotation is not working.
* Log files consume excessive disk space.
* Log forwarding fails.
* Fluent Bit or Fluentd stops collecting logs.
* Logstash pipeline errors.
* Elasticsearch indexing failures.
* Logs are duplicated or dropped.
* Structured logs cannot be parsed.
* Timestamps are incorrect.
* Log searches return incomplete results.
* Sensitive information appears in logs.

Effective troubleshooting requires following the complete log lifecycle, from the source application to the final storage and search system.

# 🗁 Logging Architecture

A centralized logging architecture collects logs from multiple sources and makes them available through a common analysis platform.

```mermaid
flowchart TD
    A["Applications and Infrastructure"] --> B["Log Sources"]
    B --> C["Log Agents and Collectors"]
    C --> D["Log Forwarding"]
    D --> E["Log Processing and Parsing"]
    E --> F["Centralized Log Storage"]
    F --> G["Indexing and Search"]
    G --> H["Dashboards and Analysis"]
    G --> I["Alerts and Notifications"]
```

Each component introduces potential failure points.

| Component | Common failure |
|---|---|
| Application | Logs not generated |
| Log file | Permission or disk problem |
| Journald | Missing or unavailable entries |
| Collector | Agent stopped |
| Forwarder | Network connection failure |
| Parser | Incorrect format |
| Log processor | Pipeline errors |
| Storage | Disk exhaustion |
| Indexing | Rejected documents |
| Search engine | Query or indexing problems |
| Dashboard | Missing or misleading results |

# 🗁 Initial Diagnostic Commands

Start by inspecting the system and logging services.

Check disk space:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Inspect large directories:

```bash
sudo du -sh /var/log/*
```

List log files:

```bash
sudo ls -lah /var/log/
```

Inspect running services:

```bash
systemctl --failed
```

Inspect a service:

```bash
sudo systemctl status rsyslog
```

Read recent system logs:

```bash
sudo journalctl -n 100
```

Follow system logs:

```bash
sudo journalctl -f
```

Inspect a specific service:

```bash
sudo journalctl -u nginx -n 100
```

Follow service logs:

```bash
sudo journalctl -u nginx -f
```

Check listening ports:

```bash
sudo ss -tulpn
```

Inspect the logging process:

```bash
ps aux | grep -E 'rsyslog|fluent-bit|fluentd|logstash'
```

These commands help identify service failures, storage problems, permission issues, and missing log activity.

# 🗁 Troubleshooting Missing Application Logs

Missing application logs occur when an application does not generate logs or when the logging pipeline fails to capture them.

Common causes:

* Application logging disabled.
* Incorrect log file path.
* Incorrect log level.
* Application process failure.
* Logging framework misconfiguration.
* Filesystem permissions.
* Disk exhaustion.
* Incorrect container logging configuration.
* Logs written to standard output instead of files.

Inspect application processes:

```bash
ps aux | grep myapp
```

Check the expected log directory:

```bash
ls -lah /var/log/myapp/
```

Inspect application service logs:

```bash
sudo journalctl -u myapp -n 100
```

Inspect open file descriptors:

```bash
sudo lsof -p <PID>
```

Replace `<PID>` with the application process ID.

Check whether the application can write to its log directory:

```bash
sudo -u myapp test -w /var/log/myapp \
  && echo "Writable" \
  || echo "Not writable"
```

Verify:

* The application is running.
* Logging is enabled.
* The configured log level includes the expected events.
* The log path is correct.
* The application user has write permissions.
* Sufficient disk space is available.

# 🗁 Troubleshooting Log File Permissions

Logging failures frequently occur because an application cannot write to its configured log directory.

Typical errors:

```text
Permission denied
```

Inspect file ownership:

```bash
ls -l /var/log/myapp/
```

Inspect directory permissions:

```bash
ls -ld /var/log/myapp/
```

Inspect parent directory permissions:

```bash
namei -l /var/log/myapp/application.log
```

Check the application user:

```bash
id myapp
```

Correct ownership when appropriate:

```bash
sudo chown -R myapp:myapp /var/log/myapp/
```

Set suitable directory permissions:

```bash
sudo chmod 750 /var/log/myapp/
```

Set suitable file permissions:

```bash
sudo chmod 640 /var/log/myapp/application.log
```

Avoid making log directories universally writable with permissions such as `777`.

Ensure that ownership and permissions remain compatible with the application service account and log rotation configuration.

# 🗁 Troubleshooting Incorrect Log Levels

Log levels determine which events an application records.

Typical levels include:

| Level | Purpose |
|---|---|
| TRACE | Extremely detailed execution information |
| DEBUG | Diagnostic information |
| INFO | Normal operational events |
| WARN | Unexpected conditions that may need attention |
| ERROR | Failed operations |
| FATAL | Critical failures that prevent continued operation |

For example, if an application is configured with `ERROR`, informational and debugging messages will not appear.

Inspect the application's logging configuration.

Example:

```yaml
logging:
  level:
    root: INFO
    com.example.application: DEBUG
```

For temporary troubleshooting, increase the relevant component's log level.

Avoid permanently enabling extremely verbose logging in production unless there is a specific operational requirement.

Excessive debug logging can increase storage consumption, reduce performance, and expose sensitive operational information.

# 🗁 Troubleshooting Journald

Systemd-journald collects and stores system and service logs.

Common problems:

* Journald service unavailable.
* Missing service logs.
* Journal storage exhausted.
* Incorrect retention settings.
* Persistent logs not configured.
* Access permission restrictions.
* Journal corruption.

Check journald status:

```bash
systemctl status systemd-journald
```

Read all available journal entries:

```bash
sudo journalctl
```

Inspect logs from the current boot:

```bash
sudo journalctl -b
```

Inspect logs from the previous boot:

```bash
sudo journalctl -b -1
```

Inspect a specific service:

```bash
sudo journalctl -u nginx
```

Check journal disk usage:

```bash
sudo journalctl --disk-usage
```

Verify journal integrity:

```bash
sudo journalctl --verify
```

Inspect journald configuration:

```bash
sudo cat /etc/systemd/journald.conf
```

If persistent journal storage is required, verify the storage configuration and the availability of the appropriate journal directory.

A common persistent storage location is:

```text
/var/log/journal/
```

After configuration changes, restart journald when appropriate:

```bash
sudo systemctl restart systemd-journald
```

# 🗁 Troubleshooting Rsyslog

Rsyslog is a system logging service that receives, processes, and forwards log messages.

Common problems:

* Service not running.
* Invalid configuration.
* Incorrect file destination.
* Missing input modules.
* Permission problems.
* Forwarding failures.
* Duplicate log entries.

Check the service:

```bash
sudo systemctl status rsyslog
```

Validate configuration:

```bash
sudo rsyslogd -N1
```

Inspect logs:

```bash
sudo journalctl -u rsyslog -n 100
```

Inspect configuration files:

```bash
sudo ls -lah /etc/rsyslog.d/
```

Inspect the main configuration:

```bash
sudo cat /etc/rsyslog.conf
```

Check whether the service is listening for remote syslog messages:

```bash
sudo ss -tulpn | grep -E ':514'
```

For remote forwarding, verify:

* Destination hostname or IP.
* Destination port.
* TCP or UDP transport.
* Firewall rules.
* Receiver availability.
* Network connectivity.

Validate configuration before restarting the service.

# 🗁 Troubleshooting Log Rotation

Log rotation prevents log files from growing indefinitely.

On Linux systems, logrotate is commonly used to rotate, compress, and remove old log files.

Common problems:

* Logs are not rotated.
* Rotation runs but files remain large.
* Incorrect configuration.
* Permission errors.
* Application continues writing to an old file.
* Duplicate rotation jobs.
* Compression failures.

Inspect logrotate configuration:

```bash
cat /etc/logrotate.conf
```

Inspect application-specific rules:

```bash
ls -lah /etc/logrotate.d/
```

Test configuration without performing rotation:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Force rotation for testing:

```bash
sudo logrotate -f /etc/logrotate.conf
```

Inspect logrotate state:

```bash
sudo cat /var/lib/logrotate/status
```

Example configuration:

```text
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl kill -s HUP myapp.service
    endscript
}
```

The post-rotation action must match the application's actual log reopening behavior. Some applications require a reload or restart instead of a signal.

# 🗁 Troubleshooting Log Forwarding

Log forwarding sends log messages from one system to another.

Common forwarding problems:

* Destination unavailable.
* Incorrect destination address.
* Firewall restrictions.
* Incorrect transport protocol.
* TLS certificate problems.
* Authentication failure.
* Network congestion.
* Buffer exhaustion.
* Receiver rejecting messages.

Test TCP connectivity:

```bash
nc -vz 192.168.1.50 514
```

Inspect network connections:

```bash
ss -tnp
```

Test DNS resolution:

```bash
getent hosts logging.example.local
```

Inspect forwarding service logs:

```bash
sudo journalctl -u rsyslog -n 100
```

For UDP-based syslog, a successful TCP connection test is not applicable because UDP does not establish a TCP session.

Verify the forwarding protocol and port configured on both the sender and receiver.

# 🗁 Troubleshooting Fluent Bit

Fluent Bit is a lightweight log processor and forwarder commonly used in container and infrastructure environments.

Common problems:

* Fluent Bit service stopped.
* Invalid configuration.
* Input plugin failure.
* Parser mismatch.
* Output connection failure.
* Buffer exhaustion.
* Missing Kubernetes metadata.
* Log duplication.
* Excessive memory consumption.

Check the service:

```bash
sudo systemctl status fluent-bit
```

Inspect logs:

```bash
sudo journalctl -u fluent-bit -n 100
```

Validate the configuration using the installed Fluent Bit version's supported configuration-testing options.

Inspect the configuration:

```bash
sudo cat /etc/fluent-bit/fluent-bit.conf
```

Inspect input and output plugin settings:

```bash
sudo grep -nE '^\[INPUT\]|^\[OUTPUT\]|Name|Path|Host|Port' \
  /etc/fluent-bit/fluent-bit.conf
```

Example configuration:

```ini
[SERVICE]
    Flush        5
    Log_Level    info

[INPUT]
    Name         tail
    Path         /var/log/myapp/*.log
    Tag          application.*

[OUTPUT]
    Name         stdout
    Match        application.*
```

Common investigation points:

* Is the input path correct?
* Can Fluent Bit read the files?
* Is the parser configured correctly?
* Does the output match the input tags?
* Is the destination reachable?
* Are buffering limits being reached?

The stdout output plugin is useful for testing whether records are collected before investigating an external destination.

# 🗁 Troubleshooting Fluentd

Fluentd is a data collection and processing system used to unify log collection across different sources.

Common problems:

* Fluentd service unavailable.
* Configuration syntax errors.
* Plugin dependencies missing.
* Buffer overflow.
* Output plugin failures.
* Incorrect tag routing.
* Permission errors.
* Slow processing.

Check the service:

```bash
sudo systemctl status fluentd
```

Inspect service logs:

```bash
sudo journalctl -u fluentd -n 100
```

Inspect the configuration:

```bash
sudo cat /etc/fluent/fluent.conf
```

Check installed plugins:

```bash
fluent-gem list
```

Inspect running processes:

```bash
ps aux | grep '[f]luentd'
```

Investigate:

* Input plugin configuration.
* Tag matching rules.
* Filter configuration.
* Parser behavior.
* Buffer settings.
* Output plugin configuration.
* Plugin compatibility.

When forwarding fails, inspect buffer-related errors before increasing buffer capacity. A growing buffer may indicate that the destination is unavailable or cannot process records quickly enough.

# 🗁 Troubleshooting Logstash

Logstash processes log events through input, filter, and output stages.

A typical pipeline:

```mermaid
flowchart LR
    A["Input"] --> B["Filter"]
    B --> C["Output"]
    C --> D["Destination"]
```

Common problems:

* Pipeline fails to start.
* Invalid pipeline configuration.
* Missing plugins.
* Grok parsing errors.
* Incorrect field mappings.
* Output connection failures.
* Persistent queue problems.
* Excessive memory consumption.

Check the service:

```bash
sudo systemctl status logstash
```

Inspect logs:

```bash
sudo journalctl -u logstash -n 100
```

Validate pipeline configuration:

```bash
sudo -u logstash /usr/share/logstash/bin/logstash \
  --path.settings /etc/logstash \
  --config.test_and_exit
```

Inspect pipeline files:

```bash
sudo ls -lah /etc/logstash/conf.d/
```

Inspect pipeline configuration:

```bash
sudo cat /etc/logstash/conf.d/*.conf
```

Example pipeline:

```ruby
input {
  beats {
    port => 5044
  }
}

filter {
  if [message] {
    mutate {
      add_field => {
        "environment" => "production"
      }
    }
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

The stdout output is useful for verifying that input and filtering stages work before investigating Elasticsearch or another destination.

# 🗁 Troubleshooting Elasticsearch Logging Storage

Elasticsearch is commonly used to index and search centralized log data.

Common problems:

* Elasticsearch service unavailable.
* Cluster health is red.
* Index creation failure.
* Disk watermark exceeded.
* Shard allocation failure.
* Mapping conflicts.
* Rejected documents.
* Memory pressure.
* Authentication problems.

Check the service:

```bash
sudo systemctl status elasticsearch
```

Check the cluster health endpoint:

```bash
curl -u elastic:password \
  http://localhost:9200/_cluster/health?pretty
```

Inspect cluster nodes:

```bash
curl -u elastic:password \
  http://localhost:9200/_cat/nodes?v
```

Inspect indices:

```bash
curl -u elastic:password \
  http://localhost:9200/_cat/indices?v
```

Inspect shard allocation:

```bash
curl -u elastic:password \
  http://localhost:9200/_cat/shards?v
```

Check disk space:

```bash
df -h
```

Investigate:

* Cluster node availability.
* Shard allocation.
* Disk watermarks.
* Index mappings.
* Ingestion pipeline errors.
* Authentication and authorization.
* JVM heap pressure.

The example credentials are placeholders. Use securely managed credentials rather than exposing passwords in shell history.

# 🗁 Troubleshooting Elasticsearch Indexing Failures

Indexing failures occur when Elasticsearch cannot accept or process incoming documents.

Common causes:

* Mapping conflicts.
* Invalid document structure.
* Field type mismatch.
* Index read-only state.
* Disk watermark restrictions.
* Bulk request rejection.
* Authentication failure.

Inspect index health:

```bash
curl -u elastic:password \
  http://localhost:9200/_cat/indices?v
```

Inspect index settings:

```bash
curl -u elastic:password \
  http://localhost:9200/my-logs/_settings?pretty
```

Inspect mapping:

```bash
curl -u elastic:password \
  http://localhost:9200/my-logs/_mapping?pretty
```

Inspect cluster allocation:

```bash
curl -u elastic:password \
  http://localhost:9200/_cluster/allocation/explain?pretty \
  -H 'Content-Type: application/json' \
  -d '{}'
```

Typical indexing problems include:

* A field previously stored as a string is now sent as an object.
* A timestamp uses an unexpected format.
* An index is blocked because of disk pressure.
* Bulk requests contain invalid documents.

Inspect the indexing response to identify the exact rejected document and error reason.

# 🗁 Troubleshooting Log Parsing

Log parsing converts raw log messages into structured fields.

Incorrect parsing can make log searches unreliable or cause fields to disappear.

Common causes:

* Incorrect parser selection.
* Invalid regular expressions.
* Unexpected log formats.
* Missing delimiters.
* Multiline messages.
* Escaping problems.
* Timestamp format mismatch.

Example raw log:

```text
2026-11-29 10:15:30 ERROR Payment processing failed
```

Structured representation:

```json
{
  "timestamp": "2026-11-29T10:15:30",
  "level": "ERROR",
  "message": "Payment processing failed"
}
```

Verify that the parser extracts the expected fields.

For Logstash, inspect Grok parsing errors.

Example:

```ruby
filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{GREEDYDATA:message}"
    }
  }
}
```

For Fluent Bit, verify parser definitions and input parser references.

For JSON logs, prefer a JSON parser instead of complex regular expressions.

# 🗁 Troubleshooting Multiline Logs

Multiline logs contain related information across multiple lines.

Examples include:

* Java stack traces.
* Python exceptions.
* PHP error traces.
* Application debug dumps.

If multiline events are not handled correctly, one exception may be split into many independent records.

Example:

```text
2026-11-29 10:15:30 ERROR Application failure
java.lang.RuntimeException: Database connection failed
    at com.example.Database.connect(Database.java:42)
    at com.example.Application.start(Application.java:18)
```

Potential problems:

* Incorrect multiline start pattern.
* Buffer timeout.
* Incorrect stream handling.
* Events arriving out of order.
* Collector version differences.

Configure multiline handling at the collection layer using the syntax supported by the installed collector version.

Verify that the complete stack trace appears as one logical event in the destination.

# 🗁 Troubleshooting Structured Logging

Structured logging records events as machine-readable data, commonly JSON.

Common problems:

* Invalid JSON.
* Inconsistent field names.
* Incorrect data types.
* Missing timestamps.
* Nested fields parsed incorrectly.
* Sensitive data included.
* Unstructured messages mixed with structured records.

Example structured event:

```json
{
  "timestamp": "2026-11-29T10:15:30Z",
  "level": "ERROR",
  "service": "payment-api",
  "environment": "production",
  "message": "Payment processing failed",
  "request_id": "req-12345"
}
```

Validate JSON syntax:

```bash
echo '{"level":"ERROR","message":"Failure"}' | jq .
```

Inspect the raw log before investigating the parser.

Check:

* Field consistency.
* Timestamp format.
* JSON validity.
* Numeric and string types.
* Nested object structure.
* Parser configuration.

Consistent structured logging makes filtering, aggregation, and incident investigation more reliable.

# 🗁 Troubleshooting Log Duplication

Duplicate logs occur when the same event is collected or forwarded multiple times.

Common causes:

* Multiple collectors reading the same file.
* Duplicate input configuration.
* Incorrect forwarding rules.
* Application writing to multiple destinations.
* Collector retry behavior.
* Incorrect event identification.

Investigation:

1. Compare duplicated events.
2. Inspect source timestamps.
3. Check host and service identifiers.
4. Review collector input configuration.
5. Inspect forwarding rules.
6. Check retry and acknowledgment behavior.

Use stable event identifiers when available.

Avoid assuming that every repeated message is a duplicate. An application may legitimately emit identical events multiple times.

# 🗁 Troubleshooting Missing or Dropped Logs

Log loss occurs when events are generated but do not reach the expected destination.

Common causes:

* Collector downtime.
* Buffer overflow.
* Network interruption.
* Disk exhaustion.
* Output rejection.
* Incorrect filtering.
* Queue limits.
* Retry exhaustion.
* Retention or indexing problems.

Trace a test event through each stage.

```mermaid
flowchart TD
    A["Generate Test Event"] --> B["Check Source Log"]
    B --> C{"Event Present?"}
    C -->|No| D["Investigate Application"]
    C -->|Yes| E["Check Collector"]
    E --> F{"Collected?"}
    F -->|No| G["Inspect Input and Permissions"]
    F -->|Yes| H["Check Forwarding"]
    H --> I{"Delivered?"}
    I -->|No| J["Inspect Network and Buffer"]
    I -->|Yes| K["Check Destination"]
    K --> L{"Indexed or Stored?"}
    L -->|No| M["Inspect Parsing and Storage"]
    L -->|Yes| N["Verify Search and Retention"]
```

When possible, use a unique test identifier in the event message.

Example:

```bash
logger "logging-test-2026-11-29-001"
```

Search for that identifier at each stage.

This helps identify exactly where the event disappears.

# 🗁 Troubleshooting Incorrect Timestamps

Incorrect timestamps can make logs appear in the wrong order or outside the expected search time range.

Common causes:

* Incorrect system clock.
* Different time zones.
* Missing timezone information.
* Incorrect parser format.
* Timestamp conversion errors.
* Delayed log forwarding.
* Ingestion timestamps confused with event timestamps.

Check system time:

```bash
date
```

Inspect timezone:

```bash
timedatectl
```

Inspect time synchronization:

```bash
timedatectl status
```

Use UTC timestamps where possible.

A common structured timestamp format is:

```text
2026-11-29T10:15:30Z
```

Distinguish between:

* Event timestamp: When the event actually occurred.
* Ingestion timestamp: When the logging system received the event.
* Processing timestamp: When the event was processed.

These timestamps can differ because of buffering, network delays, or clock drift.

# 🗁 Troubleshooting Log Search Problems

Log search problems occur when expected events cannot be found or search results appear incomplete.

Common causes:

* Incorrect time range.
* Incorrect index or data stream.
* Wrong field name.
* Incorrect query syntax.
* Missing indexed fields.
* Parser failure.
* Retention expiration.
* Delayed ingestion.
* User permissions.

A practical search investigation:

1. Confirm that the original log exists.
2. Identify the destination index or data stream.
3. Verify the ingestion timestamp.
4. Check the selected time range.
5. Inspect the actual field names.
6. Test a simple search.
7. Add filters incrementally.

Example Elasticsearch search:

```bash
curl -u elastic:password \
  -X GET "http://localhost:9200/my-logs/_search?pretty" \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "match": {
        "message": "Payment processing failed"
      }
    }
  }'
```

If a broad search works but a filtered query does not, inspect field mappings and actual indexed values.

# 🗁 Troubleshooting Log Storage and Disk Exhaustion

Log storage can grow rapidly in production environments.

Symptoms:

* Disk usage reaches 100%.
* Applications cannot write logs.
* Log processors stop.
* Elasticsearch rejects writes.
* System services fail.
* Monitoring alerts indicate disk pressure.

Inspect filesystem usage:

```bash
df -h
```

Inspect inode usage:

```bash
df -i
```

Find large log files:

```bash
sudo find /var/log -type f -size +100M -ls
```

Find the largest log directories:

```bash
sudo du -h -d 1 /var/log | sort -h
```

Inspect open deleted files:

```bash
sudo lsof +L1
```

A deleted file may still consume disk space while a process keeps it open.

Investigate:

* Excessive log volume.
* Missing rotation rules.
* Incorrect retention.
* Uncompressed archives.
* Stuck file descriptors.
* High-cardinality indexing.
* Excessive debug logging.

Use controlled cleanup and retention policies. Do not delete active log files blindly.

# 🗁 Troubleshooting Log Retention

Log retention defines how long logs remain available before deletion or archival.

Problems include:

* Logs disappearing too early.
* Storage filling because logs are retained indefinitely.
* Retention policies not executing.
* Incorrect index lifecycle policies.
* Archived logs becoming inaccessible.

Inspect:

* Logrotate configuration.
* Journald retention settings.
* Elasticsearch index lifecycle policies.
* Object storage lifecycle rules.
* Application-specific retention configuration.

For journald:

```bash
sudo journalctl --disk-usage
```

For Elasticsearch indices:

```bash
curl -u elastic:password \
  http://localhost:9200/_cat/indices?v
```

Define retention according to operational, security, compliance, and storage requirements.

Separate frequently accessed logs from long-term archived data when appropriate.

# 🗁 Troubleshooting Logging in Docker Containers

Containerized applications commonly write logs to standard output and standard error.

Docker captures these streams according to the configured logging driver.

Common problems:

* Container logs are empty.
* Logging driver unavailable.
* Log files consume excessive disk space.
* Log forwarding fails.
* Container output is not structured.
* Container log rotation is misconfigured.

Inspect container logs:

```bash
docker logs my-container
```

Follow logs:

```bash
docker logs -f my-container
```

Display recent lines:

```bash
docker logs --tail 100 my-container
```

Inspect container configuration:

```bash
docker inspect my-container
```

Inspect logging configuration:

```bash
docker inspect --format '{{.HostConfig.LogConfig.Type}}' my-container
```

Check container disk usage:

```bash
docker system df
```

Inspect Docker daemon configuration:

```bash
sudo cat /etc/docker/daemon.json
```

Example JSON-file logging configuration:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

Docker daemon logging configuration changes generally apply to newly created containers. Recreate affected containers when required.

For Docker Compose:

```yaml
services:
  app:
    image: myapp:latest
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
```

# 🗁 Troubleshooting Kubernetes Logs

Kubernetes applications commonly write logs to standard output and standard error.

The container runtime and Kubernetes node logging infrastructure manage these logs.

Common problems:

* Pod logs unavailable.
* Container repeatedly restarting.
* Logs disappearing after container replacement.
* Incorrect container selection.
* Node log storage exhaustion.
* Log collector not discovering pods.
* Missing Kubernetes metadata.

List pods:

```bash
kubectl get pods -A
```

Inspect pod logs:

```bash
kubectl logs my-pod
```

Follow logs:

```bash
kubectl logs -f my-pod
```

Inspect logs from a previous container instance:

```bash
kubectl logs my-pod --previous
```

Select a container in a multi-container pod:

```bash
kubectl logs my-pod -c my-container
```

Inspect pod events:

```bash
kubectl describe pod my-pod
```

Inspect node conditions:

```bash
kubectl describe node worker-01
```

Check collector pods:

```bash
kubectl get pods -n logging
```

Check collector logs:

```bash
kubectl logs -n logging fluent-bit-xxxxx
```

Investigate:

* Container restart history.
* Pod scheduling.
* Container runtime behavior.
* Node disk pressure.
* Collector permissions.
* DaemonSet configuration.
* Namespace and metadata filters.

For production Kubernetes environments, use centralized log collection rather than relying exclusively on local container logs.

# 🗁 Troubleshooting Logging Security

Logging systems can expose sensitive information when applications or collectors are incorrectly configured.

Common problems:

* Passwords recorded in logs.
* Access tokens exposed.
* Personal information stored unnecessarily.
* Log files readable by unauthorized users.
* Insecure remote forwarding.
* Missing audit records.
* Logs modified or deleted without detection.

Inspect log file permissions:

```bash
ls -l /var/log/myapp/
```

Review application logging statements for sensitive fields.

Use structured logging with explicit field selection and redaction.

Example:

```json
{
  "level": "INFO",
  "message": "User authenticated",
  "username": "example-user",
  "password": "[REDACTED]"
}
```

Investigate:

* Access control.
* File ownership.
* Transport encryption.
* Retention policies.
* Audit logging.
* Secret redaction.
* Integrity and access monitoring.

Avoid logging passwords, authentication tokens, private keys, or unnecessary sensitive data.

# 🗁 Troubleshooting Logging Performance

Logging can become a performance bottleneck when applications generate excessive output or logging pipelines cannot process incoming events quickly enough.

Symptoms:

* Increased application latency.
* High CPU consumption.
* High memory usage.
* Growing collector buffers.
* Delayed log ingestion.
* Slow indexing.
* Dropped events.

Inspect system resources:

```bash
top
```

Inspect memory:

```bash
free -h
```

Inspect disk I/O:

```bash
iostat -xz 1
```

Inspect log file growth:

```bash
sudo du -sh /var/log/*
```

Investigate:

* Excessive DEBUG logging.
* Synchronous logging.
* Large multiline events.
* Expensive parsing.
* Insufficient buffering.
* Slow storage.
* Elasticsearch indexing pressure.
* Excessive log ingestion volume.

Possible improvements:

* Reduce unnecessary log volume.
* Use asynchronous logging where appropriate.
* Apply structured logging.
* Optimize parsing rules.
* Tune buffering and batching.
* Scale processing capacity based on measured throughput.
* Use suitable retention and compression policies.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Logging Problem Detected"] --> B["Identify Affected Log Source"]
    B --> C["Check Application and Service"]
    C --> D{"Logs Generated?"}
    D -->|No| E["Inspect Application Logging Configuration"]
    D -->|Yes| F["Check Log File or Journal"]
    F --> G{"Logs Readable?"}
    G -->|No| H["Inspect Permissions and Storage"]
    G -->|Yes| I["Check Collector"]
    I --> J{"Events Collected?"}
    J -->|No| K["Inspect Input and Parser"]
    J -->|Yes| L["Check Forwarding"]
    L --> M{"Events Delivered?"}
    M -->|No| N["Inspect Network and Buffers"]
    M -->|Yes| O["Check Destination Storage"]
    O --> P{"Events Indexed?"}
    P -->|No| Q["Inspect Processing and Indexing"]
    P -->|Yes| R["Verify Search and Dashboard"]
    E --> S["Identify Root Cause"]
    H --> S
    K --> S
    N --> S
    Q --> S
    R --> T["Verify Complete Logging Pipeline"]
    S --> U["Apply Corrective Action"]
    U --> V["Retest Event Delivery"]
    V --> T
```

# 🗁 Practical Troubleshooting Scenarios

**Scenario 1: Application logs are missing**

Symptoms:

* Application is running.
* Expected log file is empty.
* No recent events appear.

Investigation:

```bash
sudo systemctl status myapp
sudo journalctl -u myapp -n 100
sudo ls -lah /var/log/myapp/
sudo lsof -p <PID>
```

Possible resolution:

* Correct application logging configuration.
* Verify the configured log path.
* Correct file permissions.
* Check the application log level.
* Verify available disk space.

**Scenario 2: Log files grow until the disk is full**

Symptoms:

```text
No space left on device
```

Investigation:

```bash
df -h
sudo du -sh /var/log/*
sudo find /var/log -type f -size +100M -ls
```

Possible resolution:

* Configure logrotate.
* Correct excessive logging.
* Implement suitable retention.
* Compress archived logs.
* Investigate open deleted files.
* Restore available disk capacity safely.

**Scenario 3: Fluent Bit collects logs but Elasticsearch receives nothing**

Symptoms:

* Local logs exist.
* Fluent Bit is running.
* Elasticsearch has no new documents.

Investigation:

```bash
sudo journalctl -u fluent-bit -n 100
curl -u elastic:password http://localhost:9200/_cluster/health?pretty
```

Possible resolution:

* Verify Fluent Bit output configuration.
* Check destination connectivity.
* Inspect authentication.
* Investigate Elasticsearch indexing errors.
* Verify the output tag matches.
* Check buffer and retry errors.

**Scenario 4: Logstash cannot start**

Symptoms:

```text
Pipeline configuration error
```

Investigation:

```bash
sudo journalctl -u logstash -n 100
sudo -u logstash /usr/share/logstash/bin/logstash \
  --path.settings /etc/logstash \
  --config.test_and_exit
```

Possible resolution:

* Correct pipeline syntax.
* Install missing plugins.
* Fix input and output configuration.
* Correct file permissions.
* Verify the destination is available.

**Scenario 5: Kubernetes logs are unavailable**

Symptoms:

* Pod exists.
* Application is restarting.
* Expected logs are missing.

Investigation:

```bash
kubectl describe pod my-pod
kubectl logs my-pod --previous
kubectl get pods -n logging
```

Possible resolution:

* Inspect previous container logs.
* Verify container selection.
* Check node disk pressure.
* Inspect the logging DaemonSet.
* Verify collector permissions and metadata configuration.

**Scenario 6: Search results show incorrect timestamps**

Symptoms:

* Events appear outside the expected time range.
* Log order is inconsistent.
* Different systems report conflicting event times.

Investigation:

```bash
date
timedatectl status
```

Inspect timestamp parsing and timezone conversion in the collector and destination.

Possible resolution:

* Synchronize system clocks.
* Use consistent UTC timestamps.
* Correct parser configuration.
* Distinguish event and ingestion timestamps.

# 🗁 Logging Troubleshooting Checklist

* [ ] Identify the affected application or logging component.
* [ ] Verify application logging is enabled.
* [ ] Check the configured log level.
* [ ] Confirm the expected log path.
* [ ] Verify file and directory permissions.
* [ ] Check available disk space.
* [ ] Inspect systemd journal entries.
* [ ] Verify rsyslog status and configuration.
* [ ] Inspect logrotate rules.
* [ ] Confirm collectors are running.
* [ ] Validate collector configuration.
* [ ] Check input paths and permissions.
* [ ] Verify parser and multiline behavior.
* [ ] Test log forwarding connectivity.
* [ ] Inspect collector buffers and retry errors.
* [ ] Validate Logstash pipelines where applicable.
* [ ] Check Elasticsearch cluster health.
* [ ] Investigate rejected documents and mapping conflicts.
* [ ] Verify log timestamps and time zones.
* [ ] Check search filters and index selection.
* [ ] Inspect container and Kubernetes logs.
* [ ] Review log retention policies.
* [ ] Check sensitive data redaction.
* [ ] Verify end-to-end event delivery.
* [ ] Document the root cause and resolution.

# 🗁 Best Practices

* Use structured logging whenever possible.
* Standardize timestamps and time zones.
* Maintain consistent field names.
* Use appropriate log levels.
* Avoid logging secrets and sensitive information.
* Configure log rotation and retention.
* Monitor collector and forwarding health.
* Use buffering and retry mechanisms appropriately.
* Validate parsing rules before production deployment.
* Monitor logging storage capacity.
* Protect log files through access controls.
* Encrypt remote log transport.
* Use centralized logging for distributed infrastructure.
* Track event delivery through the complete pipeline.
* Monitor ingestion latency and dropped records.
* Keep logging configurations under version control.
* Test log recovery and archival procedures.
* Document logging architecture and dependencies.

# 🗁 Summary

Logging troubleshooting requires understanding the entire lifecycle of log events, from application generation to collection, forwarding, processing, indexing, storage, and analysis.

The most useful diagnostic tools include:

* `journalctl` for systemd journal inspection.
* `rsyslogd -N1` for Rsyslog configuration validation.
* `logrotate -d` for rotation debugging.
* `fluent-bit` diagnostics for log collection.
* `fluent-gem` for Fluentd plugin inspection.
* Logstash configuration testing for pipeline validation.
* Elasticsearch APIs for cluster and index inspection.
* `docker logs` for container log inspection.
* `kubectl logs` for Kubernetes container logs.
* `df`, `du`, and `lsof` for storage troubleshooting.

A reliable logging system must preserve events accurately, deliver them consistently, retain them appropriately, and make them searchable when incidents occur.
