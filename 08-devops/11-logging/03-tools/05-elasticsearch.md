# Elasticsearch

Elasticsearch is a distributed, RESTful search and analytics engine designed to store, index, search, and analyze large volumes of data.

It is commonly used in DevOps environments for centralized logging, application monitoring, security analytics, infrastructure observability, and real-time data exploration.

Within a logging architecture, Elasticsearch acts as the storage and search layer. Log collectors and processing systems send structured events to Elasticsearch, where they are indexed and made available for fast queries.

# 🗁 What Is Elasticsearch?

Elasticsearch is built on Apache Lucene and provides distributed search capabilities through a JSON-based REST API.

It organizes information into documents, indexes those documents, and makes their fields searchable.

Typical applications include:

* Centralized application logging.
* Infrastructure log analysis.
* Security event monitoring.
* Application performance investigation.
* Full-text search.
* Operational analytics.
* Real-time dashboards.

# 🗁 Elasticsearch in a Logging Architecture

Elasticsearch commonly operates as part of the Elastic Stack.

```mermaid
flowchart TD
    A["Applications"] --> D["Filebeat / Fluent Bit"]
    B["Servers"] --> D
    C["Containers"] --> D
    D --> E["Logstash / Ingest Pipelines"]
    E --> F["Elasticsearch"]
    F --> G["Kibana"]
    G --> H["Dashboards and Log Analysis"]
```

Each component has a specific responsibility:

| Component | Responsibility |
|---|---|
| Filebeat | Collects and forwards log files |
| Fluent Bit | Lightweight log collection and forwarding |
| Logstash | Processes and transforms events |
| Elasticsearch | Indexes, stores, and searches events |
| Kibana | Provides dashboards and data exploration |

Not every deployment requires all these components. For example, Filebeat can send data directly to Elasticsearch, and Elasticsearch ingest pipelines can perform certain transformations without Logstash.

# 🗁 Core Elasticsearch Concepts

Understanding Elasticsearch requires familiarity with its data model.

| Concept | Description |
|---|---|
| Cluster | A collection of Elasticsearch nodes |
| Node | A running Elasticsearch instance |
| Index | A logical collection of documents |
| Document | A JSON data record |
| Field | A property inside a document |
| Mapping | Defines field types and indexing behavior |
| Shard | A partition of an index |
| Replica | A copy of a primary shard |
| Query DSL | JSON-based search and filtering language |

Example document:

```json
{
  "@timestamp": "2026-11-29T10:30:00Z",
  "level": "ERROR",
  "service": "payment-api",
  "message": "Database connection failed",
  "environment": "production"
}
```

This document represents a single application log event.

# 🗁 Installing Elasticsearch

Elasticsearch can be installed using official packages, archive distributions, or Docker images.

For Debian-based systems, configure the official Elastic package repository and install Elasticsearch:

```bash
sudo apt-get update
sudo apt-get install elasticsearch
```

Check the installed version:

```bash
/usr/share/elasticsearch/bin/elasticsearch --version
```

The installation process and repository configuration depend on the operating system and Elasticsearch version.

# 🗁 Managing the Elasticsearch Service

Start Elasticsearch:

```bash
sudo systemctl start elasticsearch
```

Check its status:

```bash
sudo systemctl status elasticsearch
```

Enable automatic startup:

```bash
sudo systemctl enable elasticsearch
```

Restart the service:

```bash
sudo systemctl restart elasticsearch
```

Follow service logs:

```bash
sudo journalctl -u elasticsearch -f
```

# 🗁 Elasticsearch Configuration

The primary configuration file is:

```text
/etc/elasticsearch/elasticsearch.yml
```

Common settings include:

| Setting | Purpose |
|---|---|
| `cluster.name` | Identifies the cluster |
| `node.name` | Identifies the node |
| `path.data` | Stores index data |
| `path.logs` | Stores application logs |
| `network.host` | Defines network binding |
| `http.port` | Defines the REST API port |
| `discovery.seed_hosts` | Lists nodes for cluster discovery |
| `cluster.initial_master_nodes` | Helps bootstrap a new cluster |

Example single-node configuration:

```yaml
cluster.name: devops-logging
node.name: es-node-01

path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

network.host: 127.0.0.1
http.port: 9200

discovery.type: single-node
```

The `discovery.type: single-node` setting is appropriate for a standalone development or testing instance, not a production cluster.

# 🗁 Elasticsearch REST API

Elasticsearch exposes an HTTP API, commonly using port `9200`.

Check cluster information:

```bash
curl -k -u elastic \
  https://localhost:9200/
```

Check cluster health:

```bash
curl -k -u elastic \
  "https://localhost:9200/_cluster/health?pretty"
```

List indices:

```bash
curl -k -u elastic \
  "https://localhost:9200/_cat/indices?v"
```

Inspect nodes:

```bash
curl -k -u elastic \
  "https://localhost:9200/_cat/nodes?v"
```

The `-u elastic` option prompts for the password when it is not supplied inline.

Modern Elasticsearch installations commonly enable security and HTTPS automatically. Use the appropriate CA certificate and credentials rather than disabling certificate verification in production.

# 🗁 Creating an Index

An index is a logical collection of documents.

Create an index:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/application-logs"
```

Check whether it exists:

```bash
curl -k -u elastic \
  -I "https://localhost:9200/application-logs"
```

Delete an index:

```bash
curl -k -u elastic \
  -X DELETE "https://localhost:9200/application-logs"
```

Deleting an index removes its documents. Always verify the target index before performing destructive operations.

# 🗁 Indexing Documents

Documents are stored as JSON records inside an index.

Create a document with an automatically generated ID:

```bash
curl -k -u elastic \
  -X POST "https://localhost:9200/application-logs/_doc" \
  -H "Content-Type: application/json" \
  -d '{
    "@timestamp": "2026-11-29T10:30:00Z",
    "level": "ERROR",
    "service": "payment-api",
    "message": "Database connection failed"
  }'
```

Create or replace a document using a specific ID:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/application-logs/_doc/1001" \
  -H "Content-Type: application/json" \
  -d '{
    "level": "INFO",
    "service": "authentication-api",
    "message": "User login successful"
  }'
```

Retrieve a document:

```bash
curl -k -u elastic \
  "https://localhost:9200/application-logs/_doc/1001?pretty"
```

# 🗁 Updating Documents

Elasticsearch supports partial document updates.

Example:

```bash
curl -k -u elastic \
  -X POST "https://localhost:9200/application-logs/_update/1001" \
  -H "Content-Type: application/json" \
  -d '{
    "doc": {
      "level": "WARN"
    }
  }'
```

This updates the specified field without requiring the complete document to be resubmitted.

# 🗁 Deleting Documents

Delete a document by ID:

```bash
curl -k -u elastic \
  -X DELETE "https://localhost:9200/application-logs/_doc/1001"
```

Delete documents matching a query:

```bash
curl -k -u elastic \
  -X POST "https://localhost:9200/application-logs/_delete_by_query" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "term": {
        "level": "DEBUG"
      }
    }
  }'
```

Delete-by-query operations can affect many records and consume significant resources on large indices.

# 🗁 Bulk API

The Bulk API allows multiple indexing, update, and delete operations in one request.

Example:

```bash
curl -k -u elastic \
  -X POST "https://localhost:9200/application-logs/_bulk" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary '
{"index":{"_id":"2001"}}
{"level":"ERROR","service":"payment-api","message":"Payment failed"}
{"index":{"_id":"2002"}}
{"level":"INFO","service":"auth-api","message":"Login successful"}
'
```

Important characteristics:

* Uses newline-delimited JSON.
* Each operation requires its own action line.
* The final line must end with a newline.
* Individual operations can succeed or fail independently.
* The response contains results for each operation.

Bulk indexing improves ingestion efficiency by reducing the overhead of individual requests.

# 🗁 Elasticsearch Data Types

Elasticsearch supports multiple field types.

| Type | Purpose |
|---|---|
| `text` | Full-text search |
| `keyword` | Exact matching and aggregations |
| `integer` | 32-bit integer values |
| `long` | 64-bit integer values |
| `float` | Floating-point values |
| `double` | Double-precision values |
| `boolean` | True or false |
| `date` | Date and time values |
| `ip` | IPv4 and IPv6 addresses |
| `object` | Nested JSON objects |
| `nested` | Independently searchable objects within arrays |
| `geo_point` | Geographic coordinates |

Choosing appropriate field types improves search accuracy and storage efficiency.

# 🗁 Mapping

Mapping defines how Elasticsearch interprets document fields.

Example:

```json
{
  "mappings": {
    "properties": {
      "@timestamp": {
        "type": "date"
      },
      "level": {
        "type": "keyword"
      },
      "service": {
        "type": "keyword"
      },
      "message": {
        "type": "text"
      },
      "response_time": {
        "type": "float"
      }
    }
  }
}
```

Create an index with explicit mappings:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/application-logs" \
  -H "Content-Type: application/json" \
  -d @mapping.json
```

Inspect mappings:

```bash
curl -k -u elastic \
  "https://localhost:9200/application-logs/_mapping?pretty"
```

Mappings should be designed carefully because most field types cannot be changed directly after documents have been indexed. Changing an incompatible field type generally requires creating a new index and reindexing the documents.

# 🗁 Text vs. Keyword Fields

The distinction between `text` and `keyword` is important for log analysis.

| Feature | Text | Keyword |
|---|---|---|
| Analysis | Analyzed into terms | Not analyzed by default |
| Full-text search | Yes | No |
| Exact matching | Not the primary use | Yes |
| Aggregations | Usually unsuitable by default | Suitable |
| Sorting | Usually unsuitable by default | Suitable |

Example:

```json
{
  "level": "ERROR",
  "message": "Database connection failed"
}
```

The `level` field should generally use `keyword`, while `message` should generally use `text`.

A `text` field can also expose a `keyword` multi-field when both full-text search and exact operations are required.

# 🗁 Searching Documents

Elasticsearch uses the Search API.

Retrieve documents:

```bash
curl -k -u elastic \
  "https://localhost:9200/application-logs/_search?pretty"
```

Search using a query:

```bash
curl -k -u elastic \
  -X POST "https://localhost:9200/application-logs/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "match": {
        "message": "database connection"
      }
    }
  }'
```

The `match` query analyzes the search text and searches for matching terms.

# 🗁 Query DSL

Elasticsearch Query DSL is a JSON-based language for searching and filtering documents.

**Match Query**

Used for full-text search.

```json
{
  "query": {
    "match": {
      "message": "database failure"
    }
  }
}
```

**Term Query**

Used for exact matching.

```json
{
  "query": {
    "term": {
      "level": "ERROR"
    }
  }
}
```

**Range Query**

Used for numeric or date ranges.

```json
{
  "query": {
    "range": {
      "response_time": {
        "gte": 500
      }
    }
  }
}
```

**Exists Query**

Finds documents containing a particular field.

```json
{
  "query": {
    "exists": {
      "field": "user_id"
    }
  }
}
```

# 🗁 Boolean Queries

Boolean queries combine multiple conditions.

The main clauses are:

| Clause | Purpose |
|---|---|
| `must` | Conditions that must match and contribute to scoring |
| `filter` | Conditions that must match without affecting relevance scoring |
| `should` | Optional or preference conditions |
| `must_not` | Conditions that must not match |

Example:

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "message": "database"
          }
        }
      ],
      "filter": [
        {
          "term": {
            "level": "ERROR"
          }
        }
      ],
      "must_not": [
        {
          "term": {
            "environment": "development"
          }
        }
      ]
    }
  }
}
```

This searches for database-related error logs while excluding development events.

# 🗁 Filtering by Time

Time-based filtering is fundamental to log analysis.

Example:

```json
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2026-11-29T00:00:00Z",
        "lt": "2026-11-30T00:00:00Z"
      }
    }
  }
}
```

This retrieves events within the specified UTC date range.

For relative time ranges, Elasticsearch also supports date math expressions such as:

```json
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-15m",
        "lte": "now"
      }
    }
  }
}
```

# 🗁 Sorting and Pagination

Sort search results:

```json
{
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ]
}
```

Control the number of returned documents:

```json
{
  "from": 0,
  "size": 20,
  "query": {
    "match_all": {}
  }
}
```

Deep pagination using large `from` values is expensive.

For large result sets, prefer `search_after` with a stable sort order. For consistent multi-request traversal, use a Point in Time (PIT) search context.

# 🗁 Aggregations

Aggregations summarize and analyze indexed data.

They are useful for:

* Counting errors.
* Measuring average response times.
* Grouping events by service.
* Identifying frequently occurring messages.
* Analyzing traffic distribution.

**Count Events by Log Level**

```json
{
  "size": 0,
  "aggs": {
    "logs_by_level": {
      "terms": {
        "field": "level"
      }
    }
  }
}
```

**Average Response Time**

```json
{
  "size": 0,
  "aggs": {
    "average_response_time": {
      "avg": {
        "field": "response_time"
      }
    }
  }
}
```

**Events Over Time**

```json
{
  "size": 0,
  "aggs": {
    "events_over_time": {
      "date_histogram": {
        "field": "@timestamp",
        "fixed_interval": "5m"
      }
    }
  }
}
```

Aggregations provide the data needed for operational dashboards and reports.

# 🗁 Shards and Replicas

Elasticsearch distributes index data using shards.

An index is divided into primary shards, and optional replica shards provide additional copies.

| Component | Purpose |
|---|---|
| Primary shard | Holds the original partition of index data |
| Replica shard | Copies a primary shard |
| Shard allocation | Determines which nodes hold shards |
| Rebalancing | Moves shards to improve cluster distribution |

Example index settings:

```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}
```

The three primary shards partition the index data. One replica for each primary shard provides additional copies.

Primary and replica shards are normally allocated to different nodes when possible.

# 🗁 Cluster Architecture

A production Elasticsearch cluster can contain multiple nodes.

Common node roles include:

| Node Role | Responsibility |
|---|---|
| Master-eligible | Participates in cluster coordination and master election |
| Data | Stores data and executes data operations |
| Ingest | Processes documents through ingest pipelines |
| Coordinating | Routes requests and combines results |
| Machine Learning | Supports machine learning workloads where licensed and configured |

A node may perform multiple roles.

A simplified architecture:

```mermaid
flowchart TD
    A["Applications and Log Collectors"] --> B["Coordinating Node"]
    B --> C["Data Node 1"]
    B --> D["Data Node 2"]
    B --> E["Data Node 3"]
    C <--> F["Cluster Coordination"]
    D <--> F
    E <--> F
```

For production environments, node roles should be designed around workload, availability, and resource requirements.

# 🗁 Cluster Health

Elasticsearch exposes cluster health through the Cluster Health API.

```bash
curl -k -u elastic \
  "https://localhost:9200/_cluster/health?pretty"
```

Three primary health statuses exist:

| Status | Meaning |
|---|---|
| Green | All primary and replica shards are allocated |
| Yellow | All primary shards are allocated, but some replicas are not |
| Red | At least one primary shard is not allocated |

A single-node cluster with replicas configured may remain yellow because Elasticsearch cannot allocate replicas to the same node as their primary shards.

Production clusters should be monitored for persistent yellow or red states.

# 🗁 Index Lifecycle Management

Index Lifecycle Management (ILM) automates index management based on age, size, or other configured conditions.

Common lifecycle phases include:

| Phase | Purpose |
|---|---|
| Hot | Active indexing and frequent searches |
| Warm | Less frequently updated data |
| Cold | Infrequently accessed data |
| Frozen | Very low-cost storage and slower search access |
| Delete | Removes expired indices |

A typical logging lifecycle:

```text
Hot
 |
 v
Warm
 |
 v
Cold
 |
 v
Delete
```

Example ILM policy:

```json
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "1d"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

This is a simplified policy. A complete production setup also needs an index template or data stream configuration that associates the policy with newly created indices.

# 🗁 Data Streams

Data streams provide a convenient way to manage time-series data such as application logs and metrics.

A data stream consists of multiple backing indices.

Applications write to the data stream name instead of managing individual index names.

Example:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/_data_stream/application-logs"
```

Check the data stream:

```bash
curl -k -u elastic \
  "https://localhost:9200/_data_stream/application-logs?pretty"
```

Data streams work with index templates and lifecycle management to simplify rollover and retention.

They are especially useful for continuous log ingestion.

# 🗁 Ingest Pipelines

Elasticsearch ingest pipelines transform documents before indexing.

They can perform operations such as:

* Renaming fields.
* Parsing dates.
* Extracting information.
* Removing fields.
* Enriching records.
* Converting data types.

Example pipeline:

```json
{
  "description": "Normalize application log records",
  "processors": [
    {
      "set": {
        "field": "environment",
        "value": "production"
      }
    },
    {
      "uppercase": {
        "field": "level"
      }
    },
    {
      "remove": {
        "field": "temporary_field",
        "ignore_missing": true
      }
    }
  ]
}
```

Create the pipeline:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/_ingest/pipeline/application-pipeline" \
  -H "Content-Type: application/json" \
  -d @pipeline.json
```

Use it while indexing:

```bash
curl -k -u elastic \
  -X POST "https://localhost:9200/application-logs/_doc?pipeline=application-pipeline" \
  -H "Content-Type: application/json" \
  -d '{
    "level": "error",
    "message": "Payment failed"
  }'
```

Ingest pipelines can reduce the need for a separate processing service when transformations are relatively straightforward.

# 🗁 Connecting Logstash to Elasticsearch

Logstash can forward processed events to Elasticsearch using its Elasticsearch output plugin.

Example:

```ruby
input {
  beats {
    port => 5044
  }
}

filter {
  mutate {
    add_field => {
      "environment" => "production"
    }
  }
}

output {
  elasticsearch {
    hosts => ["https://localhost:9200"]
    index => "application-logs-%{+YYYY.MM.dd}"
    user => "logstash_writer"
    password => "${ELASTICSEARCH_PASSWORD}"
    ssl_enabled => true
    ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
  }
}
```

This example assumes that:

* The Elasticsearch output plugin supports the configured options.
* The certificate authority file is available.
* The writer account has appropriate index permissions.
* The password is configured in the Logstash keystore or another secure environment.

Use a dedicated service account rather than the built-in administrative account for routine ingestion.

# 🗁 Elasticsearch and Kibana

Kibana provides a graphical interface for exploring Elasticsearch data.

It supports:

* Discover for searching documents.
* Dashboards for operational visualization.
* Lens for creating visualizations.
* Alerts for monitoring conditions.
* Index management.
* Data views.

A typical log analysis workflow:

1. Collect application logs.
2. Send events to Elasticsearch.
3. Create or select a Kibana data view.
4. Select the timestamp field.
5. Open Discover.
6. Filter events by service, level, and time.
7. Build dashboards for recurring operational analysis.

# 🗁 Monitoring Elasticsearch

Elasticsearch provides several APIs for monitoring cluster health and resource utilization.

**Cluster Health**

```bash
curl -k -u elastic \
  "https://localhost:9200/_cluster/health?pretty"
```

**Node Statistics**

```bash
curl -k -u elastic \
  "https://localhost:9200/_nodes/stats?pretty"
```

**Index Statistics**

```bash
curl -k -u elastic \
  "https://localhost:9200/_stats?pretty"
```

**Shard Allocation**

```bash
curl -k -u elastic \
  "https://localhost:9200/_cat/shards?v"
```

**Disk Allocation**

```bash
curl -k -u elastic \
  "https://localhost:9200/_cat/allocation?v"
```

Important metrics include:

* JVM heap utilization.
* CPU utilization.
* Disk usage.
* Indexing throughput.
* Search latency.
* Search and indexing thread-pool rejections.
* Shard allocation status.
* Cluster health.
* Query and aggregation performance.

# 🗁 Elasticsearch Security

Elasticsearch can store sensitive application, infrastructure, and security information.

Security controls should include:

* Enable authentication.
* Use TLS for HTTP and transport communication.
* Apply role-based access control.
* Create dedicated service accounts.
* Restrict network exposure.
* Protect configuration and certificate files.
* Avoid storing credentials in source code.
* Apply field-level and document-level security where required.
* Configure snapshots and recovery procedures.
* Keep Elasticsearch and plugins updated.

Do not expose Elasticsearch directly to untrusted networks.

# 🗁 Backup and Recovery

Elasticsearch supports snapshots for backing up indices and cluster metadata.

Snapshots are created in configured snapshot repositories.

A filesystem repository must be configured in `elasticsearch.yml`:

```yaml
path.repo:
  - /mnt/elasticsearch-backups
```

Create a repository:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/_snapshot/backup-repository" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "fs",
    "settings": {
      "location": "/mnt/elasticsearch-backups"
    }
  }'
```

Create a snapshot:

```bash
curl -k -u elastic \
  -X PUT "https://localhost:9200/_snapshot/backup-repository/snapshot-001?wait_for_completion=true"
```

List snapshots:

```bash
curl -k -u elastic \
  "https://localhost:9200/_snapshot/backup-repository/_all?pretty"
```

Snapshots are incremental and should be stored in a repository accessible to the cluster.

A backup strategy should include retention, off-site storage where appropriate, and regular restoration tests.

# 🗁 Elasticsearch Troubleshooting

**Check Service Status**

```bash
sudo systemctl status elasticsearch
```

**Inspect Logs**

```bash
sudo journalctl -u elasticsearch -n 100
```

**Check API Availability**

```bash
curl -k -u elastic \
  "https://localhost:9200/"
```

**Check Cluster Health**

```bash
curl -k -u elastic \
  "https://localhost:9200/_cluster/health?pretty"
```

**Check Shard Allocation**

```bash
curl -k -u elastic \
  "https://localhost:9200/_cat/shards?v"
```

**Explain an Unassigned Shard**

```bash
curl -k -u elastic \
  -X GET "https://localhost:9200/_cluster/allocation/explain?pretty" \
  -H "Content-Type: application/json" \
  -d '{}'
```

This API helps identify why a shard cannot be allocated.

# 🗁 Common Elasticsearch Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Service fails to start | Configuration or permission errors | Inspect logs and validate configuration |
| Cluster is yellow | Replica shards are unassigned | Check node count and replica allocation |
| Cluster is red | Primary shards are unavailable | Investigate shard allocation and node failures |
| High disk usage | Excessive retention or indexing volume | Apply lifecycle policies and capacity planning |
| High JVM memory usage | Large queries or indexing pressure | Review heap, queries, and workload |
| Slow searches | Expensive queries or poor mappings | Optimize queries and field types |
| Mapping conflicts | Inconsistent field types | Normalize data and use explicit mappings |
| Indexing rejections | Ingestion exceeds processing capacity | Tune bulk requests and indexing resources |
| Too many shards | Poor index design | Use appropriate shard sizing and rollover |
| Authentication failures | Invalid credentials or permissions | Verify users, roles, and certificates |

# 🗁 Elasticsearch Best Practices

* Use explicit mappings for important fields.
* Prefer keyword fields for exact matching and aggregations.
* Use data streams for continuous time-series logging where appropriate.
* Configure index lifecycle policies for retention.
* Avoid creating excessive small indices and shards.
* Use bulk indexing for high-volume ingestion.
* Keep document structures consistent.
* Monitor cluster health and disk utilization.
* Use dedicated service accounts.
* Protect APIs with authentication and TLS.
* Use persistent storage for Elasticsearch data.
* Configure regular snapshots and test recovery.
* Tune queries and aggregations based on actual workload.
* Separate production workloads across appropriately sized nodes.

# 🗁 Key Takeaways

* Elasticsearch is a distributed search and analytics engine.
* It stores information as JSON documents inside indices.
* Mappings define how document fields are indexed.
* Query DSL supports full-text search, filtering, and aggregations.
* Shards distribute index data across nodes.
* Replicas provide additional copies and improve availability.
* Data streams and ILM simplify time-series log management.
* Ingest pipelines provide document processing before indexing.
* Kibana provides search, dashboards, and visualization.
* Security, monitoring, snapshots, and capacity planning are essential for production logging systems.
