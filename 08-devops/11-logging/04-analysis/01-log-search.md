# Log Search

Log search is the process of locating specific events, messages, errors, and activities within collected log data.

It is an essential part of DevOps operations because logs provide detailed information about application behavior, infrastructure events, security activities, and system failures.

Effective log searching helps engineers investigate incidents, identify root causes, monitor application behavior, and understand system performance.

# 🗁 What Is Log Search?

Log search allows engineers to retrieve relevant records from large collections of log data using search terms, filters, timestamps, and structured fields.

For example, an engineer investigating a payment failure might search for:

* Error-level events.
* Payment service logs.
* Database connection failures.
* Requests associated with a particular transaction ID.
* Events generated during a specific time window.

A typical log search workflow:

```mermaid
flowchart TD
    A["Log Sources"] --> B["Log Collection"]
    B --> C["Centralized Storage"]
    C --> D["Search Query"]
    D --> E["Filtering and Matching"]
    E --> F["Relevant Log Events"]
    F --> G["Investigation"]
```

# 🗁 Why Log Search Matters

Log search supports several operational activities.

| Use Case | Description |
|---|---|
| Troubleshooting | Finds errors and failures |
| Incident Investigation | Reconstructs events during an incident |
| Performance Analysis | Identifies slow operations |
| Security Monitoring | Detects suspicious activities |
| Application Monitoring | Tracks application behavior |
| Compliance | Retrieves records required for audits |
| Root Cause Analysis | Helps identify underlying failure causes |

Without efficient log search, investigating problems across distributed infrastructure becomes difficult and time-consuming.

# 🗁 Log Search Architecture

A centralized logging architecture allows engineers to search events from multiple systems through a single interface.

```text
Application Logs ────┐
System Logs ─────────┤
Container Logs ──────┤
Database Logs ───────┼──> Log Collectors
Network Logs ────────┤          |
Security Logs ───────┘          v
                         Processing Layer
                                |
                                v
                         Elasticsearch
                                |
                                v
                             Kibana
                                |
                                v
                           Log Search
```

The search interface communicates with the storage backend and displays matching events.

# 🗁 Common Log Search Fields

Structured logging makes searching significantly easier.

Common searchable fields include:

| Field | Purpose | Example |
|---|---|---|
| `@timestamp` | Event time | `2026-11-29T10:30:00Z` |
| `level` | Log severity | `ERROR` |
| `service` | Application name | `payment-api` |
| `host.name` | Hostname | `server-01` |
| `environment` | Deployment environment | `production` |
| `message` | Log description | `Database connection failed` |
| `trace.id` | Distributed trace identifier | `abc123` |
| `request.id` | Request identifier | `req-1001` |
| `user.id` | User identifier | `user-42` |
| `status_code` | HTTP response status | `500` |

Consistent field naming across services makes cross-system searches more reliable.

# 🗁 Basic Search Techniques

Log search systems commonly support several search techniques.

**Exact Search**

Find records containing a specific value.

```text
level:ERROR
```

**Keyword Search**

Search for a word or phrase in log messages.

```text
"database connection failed"
```

**Partial Search**

Search using a portion of a known value when the search engine and field mapping support it.

```text
message:database
```

**Field-Based Search**

Search using structured fields.

```text
service:payment-api
```

**Combined Search**

Combine multiple conditions.

```text
level:ERROR AND service:payment-api
```

The exact syntax depends on the search platform and query language.

# 🗁 Searching Logs in Linux

Linux provides several command-line tools for searching local log files.

**Using grep**

Find error messages:

```bash
grep -i "error" /var/log/syslog
```

Search recursively:

```bash
grep -Rni "connection failed" /var/log/
```

Options:

| Option | Purpose |
|---|---|
| `-i` | Case-insensitive search |
| `-n` | Display line numbers |
| `-r` | Recursive search |
| `-R` | Recursive search while following symbolic links |
| `-E` | Extended regular expressions |
| `-v` | Exclude matching lines |
| `-C` | Display surrounding context |

**Using journalctl**

Search systemd journal entries:

```bash
journalctl -p err
```

Filter by service:

```bash
journalctl -u nginx
```

Filter by time:

```bash
journalctl --since "1 hour ago"
```

Follow logs in real time:

```bash
journalctl -f
```

Combine filters:

```bash
journalctl -u nginx -p err --since today
```

**Using awk**

Extract matching fields or records:

```bash
awk '$3 == "ERROR" { print $0 }' application.log
```

**Using less**

Inspect large log files interactively:

```bash
less /var/log/application.log
```

Inside `less`, search using:

```text
/error
```

Press `n` to move to the next match and `N` to move to the previous match.

# 🗁 Searching Logs with Elasticsearch

Elasticsearch provides the Search API for querying indexed log documents.

Retrieve recent documents:

```bash
curl -k -u elastic \
  "https://localhost:9200/application-logs/_search?pretty"
```

Search for a specific log message:

```json
{
  "query": {
    "match": {
      "message": "database connection failed"
    }
  }
}
```

Search for error-level events:

```json
{
  "query": {
    "term": {
      "level": "ERROR"
    }
  }
}
```

Search for events from a specific service:

```json
{
  "query": {
    "term": {
      "service": "payment-api"
    }
  }
}
```

Search for events within a time range:

```json
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-1h",
        "lte": "now"
      }
    }
  }
}
```

# 🗁 Boolean Search Queries

Boolean queries combine conditions to narrow search results.

**AND Condition**

Find errors from the payment service:

```json
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "level": "ERROR"
          }
        },
        {
          "term": {
            "service": "payment-api"
          }
        }
      ]
    }
  }
}
```

**OR Condition**

Find error or warning events:

```json
{
  "query": {
    "bool": {
      "should": [
        {
          "term": {
            "level": "ERROR"
          }
        },
        {
          "term": {
            "level": "WARN"
          }
        }
      ],
      "minimum_should_match": 1
    }
  }
}
```

**NOT Condition**

Exclude development events:

```json
{
  "query": {
    "bool": {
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

Boolean queries allow engineers to create precise searches across multiple fields.

# 🗁 Time-Based Log Search

Time-based filtering is one of the most important techniques in log investigation.

Instead of searching every available record, engineers narrow the search to the period when a problem occurred.

Example:

```json
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2026-11-29T10:00:00Z",
        "lt": "2026-11-29T11:00:00Z"
      }
    }
  }
}
```

Common relative time expressions include:

| Expression | Meaning |
|---|---|
| `now-5m` | Previous five minutes |
| `now-15m` | Previous fifteen minutes |
| `now-1h` | Previous hour |
| `now-24h` | Previous twenty-four hours |
| `now-7d` | Previous seven days |

Use consistent time zones and synchronized system clocks to avoid incorrect event ordering.

# 🗁 Searching with Regular Expressions

Regular expressions can identify patterns in log messages.

Examples:

Find HTTP 5xx status codes:

```bash
grep -E ' 5[0-9]{2} ' access.log
```

Find IPv4 addresses:

```bash
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' application.log
```

Find error or warning messages:

```bash
grep -Ei 'error|warning' application.log
```

Regular expressions are useful when log records are unstructured or contain variable values.

In Elasticsearch, regular-expression support depends on the query type and field mapping. Leading wildcards and complex patterns can be expensive, so use exact fields and structured filters where possible.

# 🗁 Searching HTTP Access Logs

Web server access logs provide information about incoming requests.

Example:

```text
192.168.1.20 - - [29/Nov/2026:10:30:00 +0600] "GET /api/users HTTP/1.1" 500 512
```

Useful search scenarios include:

**Find HTTP 500 Errors**

```bash
grep '" 500 ' /var/log/nginx/access.log
```

**Find HTTP 404 Errors**

```bash
grep '" 404 ' /var/log/nginx/access.log
```

**Find Requests to a Specific Endpoint**

```bash
grep '/api/users' /var/log/nginx/access.log
```

**Find Requests from a Specific IP**

```bash
grep '192.168.1.20' /var/log/nginx/access.log
```

These searches help identify application failures, missing resources, suspicious traffic, and endpoint usage.

# 🗁 Searching Container Logs

Docker provides commands for retrieving container logs.

List running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs web-app
```

Show recent records:

```bash
docker logs --tail 100 web-app
```

Follow logs:

```bash
docker logs -f web-app
```

Filter records using timestamps:

```bash
docker logs --since 30m web-app
```

Combine options:

```bash
docker logs --since 1h --tail 200 web-app
```

For Kubernetes workloads:

```bash
kubectl logs deployment/payment-api
```

Follow a pod's logs:

```bash
kubectl logs -f payment-api-7c8d9f6b5d-abc12
```

Inspect logs from a previous container instance:

```bash
kubectl logs payment-api-7c8d9f6b5d-abc12 --previous
```

These commands are useful for immediate troubleshooting, while centralized logging is better suited for long-term investigation across many containers and nodes.

# 🗁 Searching Logs in Kibana Discover

Kibana Discover provides an interface for searching and inspecting Elasticsearch documents.

Typical workflow:

1. Open Kibana.
2. Select Discover.
3. Choose the appropriate data view.
4. Select a time range.
5. Enter a search query.
6. Apply filters.
7. Inspect matching documents.
8. Expand individual events to examine their fields.

<text color="secondary" size="sm">Typical Kibana Discover interface</text>

```text
+--------------------------------------------------+
| Discover                                         |
+--------------------------------------------------+
| Data View: application-logs                      |
| Time: Last 1 hour                                |
+--------------------------------------------------+
| Search: level:ERROR AND service:payment-api      |
+--------------------------------------------------+
| Filters: environment = production                |
+--------------------------------------------------+
| @timestamp             level    service           |
| 10:30:00               ERROR    payment-api       |
| 10:25:12               ERROR    payment-api       |
| 10:18:45               ERROR    payment-api       |
+--------------------------------------------------+
| Selected Event Details                           |
| message: Database connection failed              |
| host.name: server-01                             |
+--------------------------------------------------+
```

The actual interface depends on the Kibana version and selected data view.

# 🗁 KQL in Kibana

Kibana Query Language (KQL) is used to filter documents in Kibana.

Examples:

**Search by Log Level**

```text
level: "ERROR"
```

**Search by Service**

```text
service: "payment-api"
```

**Combine Conditions**

```text
level: "ERROR" and service: "payment-api"
```

**Exclude Development Logs**

```text
not environment: "development"
```

**Search Multiple Levels**

```text
level: ("ERROR" or "WARN")
```

**Search for a Message**

```text
message: "database connection"
```

KQL is a filtering language rather than a complete Elasticsearch Query DSL replacement. It does not support every Elasticsearch query operation.

# 🗁 Lucene Query Syntax

Kibana also supports Lucene query syntax in supported search interfaces.

Examples:

Exact field value:

```text
level:ERROR
```

Multiple conditions:

```text
level:ERROR AND service:payment-api
```

Alternative values:

```text
level:ERROR OR level:WARN
```

Exclude a condition:

```text
NOT environment:development
```

Wildcard search:

```text
service:payment*
```

KQL and Lucene have different syntax and capabilities. Select the appropriate language based on the search interface and requirements.

# 🗁 Searching by Correlation ID

Distributed applications often process one request across multiple services.

A correlation ID or request ID allows engineers to locate related events across those services.

Example:

```json
{
  "request.id": "req-1001",
  "service": "payment-api",
  "level": "ERROR",
  "message": "Payment authorization failed"
}
```

Search for the same request:

```json
{
  "query": {
    "term": {
      "request.id": "req-1001"
    }
  }
}
```

This makes it possible to reconstruct a request's journey across API gateways, authentication services, payment systems, and databases.

For distributed tracing, use trace identifiers such as `trace.id` and `span.id` alongside request identifiers.

# 🗁 Log Search Optimization

Large logging systems may contain billions of records. Search performance depends on data organization, query design, and cluster resources.

Recommended techniques include:

* Use time filters to reduce the search range.
* Filter using structured fields.
* Use keyword fields for exact matching.
* Avoid unnecessary wildcard searches.
* Avoid leading wildcards on large datasets.
* Limit returned document counts.
* Use aggregations instead of retrieving every document.
* Apply index lifecycle policies.
* Use appropriate shard sizes.
* Avoid excessive concurrent searches.
* Use `search_after` for deep pagination.
* Monitor slow queries and search rejections.

**Inefficient Query**

```json
{
  "query": {
    "query_string": {
      "query": "*database*"
    }
  }
}
```

**More Efficient Structured Query**

```json
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "service": "payment-api"
          }
        },
        {
          "term": {
            "level": "ERROR"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "now-1h"
            }
          }
        }
      ]
    }
  }
}
```

Structured queries generally provide more predictable performance and clearer intent.

# 🗁 Practical Log Investigation Workflow

Consider an incident where users report that payments are failing.

A systematic investigation can follow these steps:

**Step 1: Identify the Time Window**

Determine when the problem started and select an appropriate search interval.

**Step 2: Search for Errors**

```text
level: "ERROR"
```

**Step 3: Filter by Service**

```text
level: "ERROR" and service: "payment-api"
```

**Step 4: Inspect Error Messages**

Look for database failures, timeout messages, authentication errors, and external API failures.

**Step 5: Search by Request ID**

Use a request or trace identifier to locate related events across services.

**Step 6: Compare Infrastructure Events**

Inspect database, network, and server logs during the same time window.

**Step 7: Identify the Root Cause**

Determine which dependency or operation caused the failure.

**Step 8: Verify the Resolution**

Search for new events after the corrective action and confirm that error rates have returned to normal.

# 🗁 Common Log Search Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| No search results | Incorrect time range | Expand the selected time window |
| Missing fields | Incorrect mappings or parsing | Inspect indexed documents |
| Unexpected matches | Full-text analysis | Use exact keyword fields |
| Slow searches | Expensive queries or large time ranges | Add structured filters |
| Missing recent events | Collection or ingestion delay | Inspect collectors and pipelines |
| Duplicate results | Duplicate ingestion | Review source collection and forwarding |
| Incorrect event order | Time zone or clock synchronization issues | Normalize timestamps |
| Incomplete investigations | Missing correlation identifiers | Add request and trace IDs |
| Search failures | Cluster resource pressure | Inspect cluster health and query load |

# 🗁 Log Search Best Practices

* Prefer structured JSON logs.
* Use consistent field names across services.
* Include timestamps in a consistent format.
* Include request IDs and trace IDs.
* Search using narrow time windows first.
* Filter using indexed fields.
* Use exact matching for identifiers and status values.
* Avoid unnecessary wildcard and regular-expression searches.
* Preserve relevant context when examining individual events.
* Combine application and infrastructure logs during investigations.
* Restrict access to sensitive log information.
* Document frequently used incident investigation queries.

# 🗁 Key Takeaways

* Log search helps locate and investigate events across applications and infrastructure.
* Linux tools such as `grep`, `awk`, and `journalctl` support local log searches.
* Elasticsearch provides powerful structured search and aggregation capabilities.
* Kibana Discover provides an interactive log investigation interface.
* KQL and Lucene are commonly used in Kibana for filtering.
* Time ranges, service names, severity levels, and correlation IDs improve search precision.
* Structured logging makes large-scale investigations faster and more reliable.
* Search optimization is essential when working with high-volume logging systems.
