# Logstash

Logstash is an open-source data processing pipeline developed as part of the Elastic Stack. It collects data from multiple sources, transforms and enriches it, and forwards it to destinations such as Elasticsearch.

It is commonly used in centralized logging architectures to process application logs, infrastructure events, security records, and other machine-generated data.

Logstash is particularly useful when incoming log formats require parsing, normalization, filtering, or enrichment before storage and analysis.

# 🗁 What Is Logstash?

Logstash is a server-side data processing engine built around a configurable pipeline.

A typical pipeline has three main stages:

1. **Input:** Collects data from external sources.
2. **Filter:** Parses, transforms, and enriches events.
3. **Output:** Sends processed events to destinations.

```mermaid
flowchart LR
    A["Applications"] --> D["Input"]
    B["Servers"] --> D
    C["Network Devices"] --> D
    D --> E["Filter"]
    E --> F["Output"]
    F --> G["Elasticsearch"]
    F --> H["Other Destinations"]
```

Logstash processes events as they move through the pipeline.

# 🗁 Logstash and the Elastic Stack

Logstash is one of the core components of the Elastic Stack.

| Component | Responsibility |
|---|---|
| Elasticsearch | Stores, indexes, and searches data |
| Logstash | Collects and processes data |
| Kibana | Provides visualization and dashboards |
| Beats | Lightweight agents that collect and forward data |

A common architecture:

```text
Application Servers
        |
        v
      Beats
        |
        v
     Logstash
        |
        v
  Elasticsearch
        |
        v
      Kibana
```

Beats can collect data close to its source, Logstash can perform centralized processing, Elasticsearch can index the resulting events, and Kibana can visualize them.

# 🗁 Logstash Architecture

Logstash consists of several internal components.

| Component | Description |
|---|---|
| Input | Receives events |
| Codec | Decodes or encodes event data |
| Filter | Processes and transforms events |
| Output | Delivers events to destinations |
| Pipeline | Defines the complete processing flow |
| Queue | Temporarily stores events between pipeline stages |
| Persistent Queue | Stores queued events on disk |
| Dead Letter Queue | Stores certain events that cannot be processed or delivered |

Logstash uses plugins to extend its functionality.

# 🗁 Installing Logstash

Logstash is distributed through Elastic's official installation packages and container images.

For Debian-based systems, configure the official Elastic package repository and install Logstash using the package manager.

```bash
sudo apt-get update
sudo apt-get install logstash
```

Check the installed version:

```bash
/usr/share/logstash/bin/logstash --version
```

The exact installation steps depend on the operating system and the Elastic Stack version.

# 🗁 Managing the Logstash Service

On systems where Logstash is installed as a systemd service:

Start Logstash:

```bash
sudo systemctl start logstash
```

Check status:

```bash
sudo systemctl status logstash
```

Enable startup at boot:

```bash
sudo systemctl enable logstash
```

Restart the service:

```bash
sudo systemctl restart logstash
```

Stop the service:

```bash
sudo systemctl stop logstash
```

Follow service logs:

```bash
sudo journalctl -u logstash -f
```

# 🗁 Logstash Configuration Files

Logstash pipelines are defined using configuration files.

Common locations include:

| Path | Purpose |
|---|---|
| `/etc/logstash/logstash.yml` | Main Logstash settings |
| `/etc/logstash/pipelines.yml` | Pipeline definitions |
| `/etc/logstash/conf.d/` | Pipeline configuration files |
| `/var/log/logstash/` | Logstash application logs |
| `/var/lib/logstash/` | Runtime and persistent data |

A basic pipeline configuration contains three sections:

```ruby
input {
  # Data collection
}

filter {
  # Data processing
}

output {
  # Data delivery
}
```

The configuration language is commonly called Logstash configuration syntax.

# 🗁 Input Plugins

Input plugins receive data from external sources.

Common input plugins include:

| Plugin | Purpose |
|---|---|
| `file` | Reads data from files |
| `beats` | Receives events from Beats agents |
| `tcp` | Receives data over TCP |
| `udp` | Receives data over UDP |
| `http` | Receives HTTP requests |
| `syslog` | Receives syslog messages |
| `stdin` | Reads input from standard input |
| `kafka` | Consumes events from Kafka |
| `jdbc` | Collects data from relational databases |

**Reading Standard Input**

```ruby
input {
  stdin {
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

Run the pipeline:

```bash
sudo /usr/share/logstash/bin/logstash \
  -f /etc/logstash/conf.d/stdin.conf
```

Enter a message in the terminal to see the generated event.

# 🗁 Reading Log Files

The `file` input plugin reads records from files.

Example:

```ruby
input {
  file {
    path => "/var/log/myapp/application.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/sincedb"
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

Important options:

| Option | Purpose |
|---|---|
| `path` | Specifies files to monitor |
| `start_position` | Controls the initial reading position |
| `sincedb_path` | Stores file-reading state |
| `exclude` | Excludes matching files |
| `mode` | Controls file monitoring behavior where supported |

Logstash tracks file positions using sincedb so that it can resume reading without unnecessarily processing previously consumed records.

The `start_position` option primarily affects files that Logstash has not previously tracked.

# 🗁 Beats Input

The Beats input plugin receives events from Filebeat and other compatible Beats agents.

Example:

```ruby
input {
  beats {
    port => 5044
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

Logstash listens on TCP port `5044` for incoming Beats connections.

A Filebeat configuration can forward events to Logstash:

```yaml
output.logstash:
  hosts: ["192.168.1.100:5044"]
```

This separates lightweight log collection from centralized event processing.

# 🗁 Filter Plugins

Filter plugins transform incoming events.

Common filters include:

| Plugin | Purpose |
|---|---|
| `grok` | Parses unstructured text |
| `date` | Parses timestamps |
| `mutate` | Modifies event fields |
| `json` | Parses JSON content |
| `dissect` | Extracts fields using delimiters |
| `geoip` | Adds geographic information |
| `aggregate` | Combines related events |
| `drop` | Discards events |
| `clone` | Creates copies of events |

Filters execute in the order defined in the pipeline.

# 🗁 Grok Filter

Grok is used to extract structured fields from unstructured log messages.

Example input:

```text
2026-11-29 12:30:15 ERROR Payment processing failed
```

Configuration:

```ruby
input {
  stdin {
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{GREEDYDATA:message}"
    }
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

Grok patterns:

| Pattern | Meaning |
|---|---|
| `WORD` | A word |
| `NUMBER` | A numeric value |
| `INT` | An integer |
| `IP` | An IP address |
| `IPV4` | An IPv4 address |
| `IPV6` | An IPv6 address |
| `TIMESTAMP_ISO8601` | ISO 8601 timestamp |
| `LOGLEVEL` | Common log-level names |
| `GREEDYDATA` | Matches remaining text |

Grok is useful when processing application logs that do not already have a structured format.

# 🗁 Date Filter

The date filter parses timestamps and assigns the correct event timestamp.

Example:

```ruby
filter {
  date {
    match => ["timestamp", "yyyy-MM-dd HH:mm:ss"]
    target => "@timestamp"
    timezone => "Asia/Dhaka"
  }
}
```

This is important when source logs use local time instead of UTC.

Correct timestamp handling improves time-based searches, dashboards, and event correlation.

# 🗁 Mutate Filter

The mutate filter modifies event fields.

Common operations include:

* Adding fields.
* Removing fields.
* Renaming fields.
* Converting field types.
* Replacing values.
* Lowercasing or uppercasing strings.
* Splitting and joining values.

Example:

```ruby
filter {
  mutate {
    add_field => {
      "environment" => "production"
      "team" => "platform"
    }

    rename => {
      "hostname" => "host.name"
    }

    remove_field => ["temporary_field"]
  }
}
```

This enriches events and removes unnecessary information.

# 🗁 JSON Filter

The JSON filter parses JSON data stored inside an event field.

Example input:

```json
{
  "message": "{\"level\":\"ERROR\",\"service\":\"payment-api\",\"status\":500}"
}
```

Configuration:

```ruby
filter {
  json {
    source => "message"
    target => "application"
  }
}
```

The resulting event contains an `application` object with the parsed JSON fields.

This is useful when JSON records arrive as plain text inside another event field.

# 🗁 Dissect Filter

The dissect filter extracts fields from messages with predictable delimiters.

Example message:

```text
2026-11-29 ERROR payment-api Database unavailable
```

Configuration:

```ruby
filter {
  dissect {
    mapping => {
      "message" => "%{timestamp} %{level} %{service} %{description}"
    }
  }
}
```

Dissect is generally faster and simpler than Grok for consistently structured delimiter-based messages.

Use Grok when the input structure requires pattern matching or regular expressions.

# 🗁 Output Plugins

Output plugins send processed events to external destinations.

Common outputs include:

| Plugin | Destination |
|---|---|
| `stdout` | Terminal output |
| `file` | Local files |
| `elasticsearch` | Elasticsearch |
| `http` | HTTP endpoints |
| `kafka` | Apache Kafka |
| `s3` | Amazon S3 |
| `tcp` | TCP destinations |
| `udp` | UDP destinations |
| `opensearch` | OpenSearch, with compatible plugin support |

**Elasticsearch Output**

```ruby
output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "application-logs-%{+YYYY.MM.dd}"
  }
}
```

For production deployments, configure authentication, TLS, and appropriate index lifecycle management.

# 🗁 Codecs

Codecs control how incoming data is decoded and outgoing data is encoded.

Common codecs include:

| Codec | Purpose |
|---|---|
| `plain` | Processes plain text |
| `json` | Encodes or decodes JSON |
| `json_lines` | Handles newline-delimited JSON |
| `rubydebug` | Displays detailed event structures |
| `multiline` | Combines related lines into a single event |

Example:

```ruby
input {
  tcp {
    port => 5000
    codec => json
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

Codecs are useful when a source or destination uses a specific serialization format.

# 🗁 Multiline Logs

Some applications produce log events across multiple lines.

Java stack traces are a common example.

Without multiline processing, each line may be interpreted as a separate event.

Example:

```text
2026-11-29 12:00:00 ERROR Request failed
java.lang.RuntimeException: Database error
    at com.example.PaymentService.process(PaymentService.java:45)
    at com.example.Application.main(Application.java:12)
```

A multiline codec can combine related lines.

```ruby
input {
  file {
    path => "/var/log/myapp/application.log"

    codec => multiline {
      pattern => "^\d{4}-\d{2}-\d{2}"
      negate => true
      what => "previous"
    }
  }
}
```

This configuration treats lines that do not begin with a timestamp as continuations of the previous event.

Multiline processing should generally happen at the collection edge when possible, because independently processing fragments across distributed pipelines can produce incorrect event grouping.

# 🗁 Conditional Processing

Logstash supports conditional statements to apply processing rules based on event fields.

Supported operators include:

* Equality: `==`
* Inequality: `!=`
* Regular expression matching: `=~`
* Negated regular expression matching: `!~`
* Comparisons: `>`, `<`, `>=`, `<=`
* Boolean operators: `and`, `or`, `nand`, `xor`
* Negation: `!`

Example:

```ruby
filter {
  if [level] == "ERROR" {
    mutate {
      add_tag => ["critical"]
    }
  } else if [level] == "WARN" {
    mutate {
      add_tag => ["warning"]
    }
  } else {
    mutate {
      add_tag => ["normal"]
    }
  }
}
```

Conditional processing helps route and enrich events according to their content.

# 🗁 Complete Logstash Pipeline

The following example demonstrates a practical pipeline that reads application logs, extracts fields, normalizes timestamps, adds metadata, and prints the resulting events.

```ruby
input {
  file {
    path => "/var/log/myapp/application.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/myapp.sincedb"
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:log_timestamp} %{LOGLEVEL:level} %{GREEDYDATA:message}"
    }
  }

  date {
    match => ["log_timestamp", "ISO8601"]
    target => "@timestamp"
  }

  mutate {
    add_field => {
      "environment" => "production"
      "service" => "myapp"
    }

    remove_field => ["log_timestamp"]
  }

  if [level] == "ERROR" {
    mutate {
      add_tag => ["error"]
    }
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

This pipeline demonstrates the complete input, filter, and output workflow.

# 🗁 Pipeline Configuration Management

Logstash supports multiple pipelines through `pipelines.yml`.

Example:

```yaml
- pipeline.id: application
  path.config: "/etc/logstash/application.conf"
  pipeline.workers: 2

- pipeline.id: system
  path.config: "/etc/logstash/system.conf"
  pipeline.workers: 1
```

Each pipeline has its own configuration and processing workers.

Multiple pipelines help isolate workloads and apply different processing rules to different data sources.

# 🗁 Pipeline Workers and Performance

Logstash uses pipeline workers to process events concurrently.

Important settings include:

| Setting | Purpose |
|---|---|
| `pipeline.workers` | Number of worker threads |
| `pipeline.batch.size` | Maximum events in a worker batch |
| `pipeline.batch.delay` | Maximum time to wait for a batch |
| `queue.type` | Queue implementation |
| `queue.max_bytes` | Maximum persistent queue size |
| `pipeline.ordered` | Controls event ordering behavior |

Example configuration:

```yaml
pipeline.workers: 4
pipeline.batch.size: 125
pipeline.batch.delay: 50
```

These values are examples, not universal performance recommendations.

Tune worker counts and batch sizes according to CPU capacity, event size, plugin behavior, destination throughput, and measured pipeline performance.

# 🗁 Persistent Queues

Logstash uses an in-memory queue by default.

A persistent queue stores events on disk before they are processed by the pipeline.

Enable it in `logstash.yml`:

```yaml
queue.type: persisted
path.queue: /var/lib/logstash/queue
queue.max_bytes: 2gb
```

Persistent queues can help protect against data loss during unexpected shutdowns and temporary downstream failures.

They do not replace source-side retention, backups, or end-to-end delivery guarantees.

# 🗁 Dead Letter Queues

A Dead Letter Queue (DLQ) stores certain events that cannot be processed or delivered successfully.

It is useful when an event fails because of issues such as:

* Elasticsearch mapping conflicts.
* Unsupported field types.
* Certain output delivery failures.

Enable DLQ support:

```yaml
dead_letter_queue.enable: true
path.dead_letter_queue: /var/lib/logstash/dead_letter_queue
```

DLQ support is plugin-dependent and does not capture every possible pipeline error.

DLQ events should be monitored, inspected, corrected, and replayed through a controlled recovery process.

# 🗁 Monitoring Logstash

Logstash exposes an HTTP monitoring API.

The API can provide information about:

* Pipeline status.
* Event throughput.
* Worker utilization.
* Queue statistics.
* JVM memory usage.
* Plugin performance.

The API is commonly available on port `9600`.

Check node information:

```bash
curl http://localhost:9600/
```

Inspect pipeline statistics:

```bash
curl http://localhost:9600/_node/stats/pipelines?pretty
```

Inspect JVM statistics:

```bash
curl http://localhost:9600/_node/stats/jvm?pretty
```

Restrict monitoring API access to trusted management networks.

# 🗁 Logstash Security

Logstash often receives sensitive information from applications and infrastructure.

Recommended security practices include:

* Enable TLS for supported network inputs and outputs.
* Authenticate remote clients.
* Restrict network access to input ports.
* Protect pipeline configuration files.
* Store credentials in the Logstash keystore.
* Avoid embedding passwords in configuration files.
* Remove sensitive fields before forwarding events.
* Use least-privilege permissions.
* Keep Logstash and plugins updated.
* Monitor pipeline errors and unauthorized access attempts.

The Logstash keystore can store sensitive configuration values separately from pipeline files.

Example:

```bash
sudo -u logstash /usr/share/logstash/bin/logstash-keystore \
  add ELASTICSEARCH_PASSWORD
```

A pipeline can reference the stored value:

```ruby
output {
  elasticsearch {
    hosts => ["https://elasticsearch:9200"]
    user => "logstash_writer"
    password => "${ELASTICSEARCH_PASSWORD}"
  }
}
```

Configure the keystore and service permissions correctly so that Logstash can access the stored credentials.

# 🗁 Troubleshooting Logstash

**Check Service Status**

```bash
sudo systemctl status logstash
```

**Inspect Application Logs**

```bash
sudo journalctl -u logstash -n 100
```

**Follow Logs**

```bash
sudo journalctl -u logstash -f
```

**Validate Pipeline Configuration**

```bash
sudo -u logstash /usr/share/logstash/bin/logstash \
  --path.settings /etc/logstash \
  --config.test_and_exit \
  -f /etc/logstash/conf.d/
```

**Check Listening Ports**

```bash
sudo ss -lntp | grep -E '5044|9600'
```

**Inspect Pipeline Statistics**

```bash
curl http://localhost:9600/_node/stats/pipelines?pretty
```

# 🗁 Common Logstash Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Pipeline fails to start | Invalid configuration syntax | Validate configuration |
| Events are missing | Incorrect input path or permissions | Check input configuration and file access |
| Grok parsing failures | Pattern does not match actual messages | Test and adjust patterns |
| Elasticsearch rejects events | Mapping or authentication errors | Inspect output errors and index mappings |
| High CPU usage | Expensive filters or excessive workers | Profile filters and tune concurrency |
| High memory usage | Large batches or oversized events | Review JVM heap and batch settings |
| Queue fills up | Destination cannot process events quickly enough | Investigate output throughput and queue capacity |
| Duplicate events | Reprocessing or delivery retries | Review source tracking and delivery behavior |
| Multiline records split incorrectly | Incorrect event boundary pattern | Test multiline configuration against real logs |

# 🗁 Fluentd vs. Logstash

Both Fluentd and Logstash provide flexible event collection and processing pipelines.

| Feature | Fluentd | Logstash |
|---|---|---|
| Ecosystem | Cloud Native Computing Foundation project | Elastic ecosystem |
| Main Language | Ruby and C | JRuby |
| Architecture | Plugin-based pipeline | Plugin-based pipeline |
| Input Support | Extensive | Extensive |
| Processing | Parsing, filtering, enrichment | Parsing, filtering, enrichment |
| Buffering | Memory and file buffers | Memory and persistent queues |
| Elastic Integration | Supported through plugins | Native Elastic ecosystem integration |
| Typical Use | General-purpose log collection and forwarding | Centralized processing and Elastic Stack ingestion |

The best choice depends on infrastructure, operational requirements, available plugins, resource constraints, and integration needs.

# 🗁 Best Practices

* Separate collection, processing, and storage responsibilities.
* Use structured JSON logs whenever possible.
* Prefer Dissect for predictable delimiter-based formats.
* Use Grok for complex unstructured messages.
* Normalize timestamps and field names.
* Use conditional filters to avoid unnecessary processing.
* Configure persistent queues for important pipelines.
* Monitor queue growth and pipeline throughput.
* Keep pipeline configurations in version control.
* Protect credentials with the Logstash keystore.
* Test configuration changes before deployment.
* Tune JVM heap and pipeline workers based on measurements.
* Monitor failed events and DLQ storage.
* Keep plugins compatible with the installed Logstash version.

# 🗁 Key Takeaways

* Logstash is a data collection and processing engine in the Elastic Stack.
* Its pipeline consists of input, filter, and output stages.
* Plugins support many data sources and destinations.
* Grok and Dissect extract structured fields from log messages.
* Date and Mutate filters normalize and enrich events.
* Persistent queues help protect events during interruptions.
* Dead Letter Queues provide a recovery path for certain failed events.
* Monitoring and performance tuning are essential for reliable production pipelines.
