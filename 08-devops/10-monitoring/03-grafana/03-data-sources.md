# Grafana Data Sources

Grafana data sources are external systems from which Grafana retrieves information for visualization, analysis, and monitoring.

Grafana supports multiple data sources, allowing engineers to work with metrics, logs, traces, relational databases, and cloud monitoring services through a centralized interface.

Instead of requiring every monitoring system to use the same storage technology, Grafana connects to different systems through data source plugins.

In DevOps environments, common integrations include Prometheus for metrics, Loki for logs, Tempo for distributed traces, and Elasticsearch for search and analytics.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Grafana data sources are.
* How data source integrations work.
* Supported data source categories.
* How to configure Prometheus.
* How to connect SQL databases.
* How to configure Loki and Elasticsearch.
* Data source authentication and security.
* Data source provisioning.
* Data source health and troubleshooting.
* Data source management best practices.

# 🗁 Understanding Data Sources

### 🖆 What Is a Data Source?

A data source is an external system that provides data to Grafana.

Grafana communicates with the data source, executes queries, receives results, and displays those results through panels and dashboards.

Examples:

| Data source | Data |
|---|---|
| Prometheus | Metrics |
| Loki | Logs |
| Tempo | Distributed traces |
| Elasticsearch | Searchable documents and logs |
| InfluxDB | Time-series measurements |
| PostgreSQL | Relational data |
| MySQL | Relational data |
| AWS CloudWatch | AWS monitoring data |

### 🖆 How Data Sources Work

A typical data retrieval process:

1. A user opens a dashboard.
2. Grafana loads the panel configuration.
3. The panel executes its configured query.
4. Grafana sends the query to the selected data source.
5. The data source processes the request.
6. Grafana receives the results.
7. The panel transforms and visualizes the returned data.

```mermaid id="xj8h7m"
flowchart TD
    A[User] --> B[Grafana Dashboard]
    B --> C[Panel Query]
    C --> D[Grafana Backend]
    D --> E[Data Source Plugin]
    E --> F[External Data Source]
    F --> G[Query Results]
    G --> H[Grafana Visualization]
```

### 🖆 Data Source Plugins

Grafana uses plugins to integrate with external systems.

A data source plugin provides the integration logic required to communicate with a particular system.

Depending on the plugin, it may support:

* Query execution.
* Query editors.
* Authentication.
* Configuration interfaces.
* Result transformations.
* Variable queries.
* Health checks.

Some integrations are built into Grafana, while others can be installed separately.

# 🗁 Data Source Categories

### 🖆 Metrics Data Sources

Metrics data sources provide numerical measurements, usually associated with timestamps and labels.

Examples:

* Prometheus.
* InfluxDB.
* Graphite.
* OpenTelemetry-compatible metric backends.

Typical use cases:

* CPU utilization.
* Memory consumption.
* Request rates.
* Network throughput.
* Application latency.

### 🖆 Logs Data Sources

Log data sources provide application and infrastructure log records.

Examples:

* Loki.
* Elasticsearch.
* OpenSearch.
* Other supported log backends.

Typical use cases:

* Application errors.
* Authentication failures.
* Request logs.
* System events.
* Container logs.

### 🖆 Tracing Data Sources

Tracing data sources store distributed traces that describe requests moving through multiple services.

Examples:

* Grafana Tempo.
* Jaeger.
* Zipkin.

Typical use cases:

* Request latency investigation.
* Service dependency analysis.
* Distributed application troubleshooting.
* Identifying slow services.

### 🖆 SQL Data Sources

SQL data sources allow Grafana to execute queries against relational databases.

Examples:

* PostgreSQL.
* MySQL.
* Microsoft SQL Server.

Typical use cases:

* Business metrics.
* Transaction reporting.
* Operational statistics.
* Database monitoring.

### 🖆 Cloud Data Sources

Cloud data sources integrate Grafana with infrastructure and monitoring platforms.

Examples:

* AWS CloudWatch.
* Azure Monitor.
* Google Cloud Monitoring.

Typical use cases:

* Cloud resource monitoring.
* Managed database metrics.
* Cloud service health.
* Infrastructure cost analysis.

# 🗁 Managing Data Sources

### 🖆 Opening Data Source Management

General procedure:

1. Open Grafana.
2. Navigate to Connections.
3. Select Data Sources.
4. Review existing integrations.
5. Select Add data source to configure a new integration.

The exact navigation labels may differ between Grafana versions.

### 🖆 Data Source Configuration

A typical configuration contains:

| Setting | Purpose |
|---|---|
| Name | Identifies the data source |
| Type | Selects the integration |
| URL | Defines the endpoint |
| Access | Determines how Grafana connects |
| Authentication | Provides credentials |
| TLS | Configures encrypted communication |
| Timeout | Controls request waiting time |

Additional options depend on the selected data source plugin.

### 🖆 Default Data Source

Grafana allows one data source to be configured as the default.

When a panel is created without explicitly selecting another source, Grafana can use the default data source.

For Prometheus-based monitoring environments, Prometheus is commonly configured as the default metrics source.

### 🖆 Data Source Naming

Use descriptive names.

Examples:

```text
Prometheus-Production
Prometheus-Staging
Loki-Production
PostgreSQL-Analytics
Elasticsearch-Logs
```

Meaningful names make dashboards and query configurations easier to understand.

# 🗁 Prometheus Data Source

### 🖆 Prometheus Integration

Prometheus is a popular metrics data source for Grafana.

Grafana communicates with the Prometheus HTTP API and executes PromQL queries.

Common use cases:

* Infrastructure monitoring.
* Application monitoring.
* Container monitoring.
* Kubernetes monitoring.
* Alert investigation.

### 🖆 Prometheus Endpoint

A local Prometheus installation commonly exposes:

```text
http://localhost:9090
```

A Docker-based deployment might use:

```text
http://prometheus:9090
```

The correct address depends on where Grafana runs.

For example, `localhost` inside a Grafana container refers to that container itself, not the Docker host or another container.

### 🖆 Configure Prometheus in Grafana

General procedure:

1. Open Connections.
2. Select Data Sources.
3. Select Add data source.
4. Choose Prometheus.
5. Enter the Prometheus server URL.
6. Configure authentication if required.
7. Configure TLS if required.
8. Select Save and test.

### 🖆 Example Prometheus Configuration

A provisioning file can configure the integration automatically.

Create:

```text
/etc/grafana/provisioning/datasources/prometheus.yml
```

Example:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus-Production
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```

Grafana loads this configuration during startup or provisioning refresh.

### 🖆 Testing Prometheus Queries

Open Explore and execute:

```promql
up
```

This returns the availability status of monitored targets.

Another example:

```promql
rate(http_requests_total[5m])
```

This calculates the per-second rate of HTTP requests over five minutes.

### 🖆 Prometheus Query Types

Prometheus supports several query patterns.

**Instant query**

Returns values at a particular evaluation time.

Example:

```promql
up
```

**Range query**

Evaluates an expression across a time range.

Example:

```promql
rate(http_requests_total[5m])
```

Grafana commonly uses range queries when building time-series visualizations.

# 🗁 Loki Data Source

### 🖆 What Is Loki?

Loki is a log aggregation system designed to store and query logs.

It is part of the Grafana observability ecosystem.

Unlike traditional full-text indexing systems, Loki primarily indexes log labels rather than the entire content of every log line.

Loki is commonly used with Grafana for centralized application and infrastructure log analysis.

### 🖆 Loki Architecture

A simplified logging architecture:

```mermaid id="d4f0bp"
flowchart TD
    A[Applications] --> B[Log Collector]
    C[Containers] --> B
    D[Servers] --> B
    B --> E[Loki]
    E --> F[Grafana]
    F --> G[Log Exploration]
    F --> H[Dashboards]
```

Log collectors such as Grafana Alloy can forward logs to Loki.

### 🖆 Loki Endpoint

A typical Loki HTTP endpoint is:

```text
http://loki:3100
```

### 🖆 Configure Loki

Create a data source through the Grafana interface:

1. Navigate to Connections.
2. Select Data Sources.
3. Add a new data source.
4. Choose Loki.
5. Enter the Loki URL.
6. Configure authentication if required.
7. Save and test.

### 🖆 Loki Provisioning Example

```yaml
apiVersion: 1

datasources:
  - name: Loki-Production
    type: loki
    access: proxy
    url: http://loki:3100
    editable: true
```

### 🖆 LogQL Query Example

LogQL is Loki's query language.

Find error messages:

```logql
{job="application"} |= "error"
```

Find logs from a specific service:

```logql
{service="api"}
```

Find logs containing a particular HTTP status:

```logql
{job="nginx"} |= "500"
```

### 🖆 Metric Queries from Logs

Loki can also calculate metrics from log streams.

Example:

```logql
count_over_time({job="application"}[5m])
```

This counts matching log entries over five minutes.

# 🗁 Elasticsearch Data Source

### 🖆 What Is Elasticsearch?

Elasticsearch is a distributed search and analytics engine.

It stores and indexes documents, making it useful for searching large volumes of logs and structured data.

Grafana can connect to Elasticsearch to query and visualize indexed information.

### 🖆 Elasticsearch Use Cases

* Centralized log analysis.
* Application error investigation.
* Search analytics.
* Infrastructure event monitoring.
* Operational reporting.

### 🖆 Elasticsearch Endpoint

A typical endpoint is:

```text
http://elasticsearch:9200
```

The actual endpoint depends on the deployment architecture.

### 🖆 Configure Elasticsearch

General procedure:

1. Navigate to Connections.
2. Select Data Sources.
3. Add Elasticsearch.
4. Enter the server URL.
5. Configure authentication.
6. Configure the index pattern.
7. Select the timestamp field.
8. Save and test.

### 🖆 Index Patterns

An index pattern identifies which Elasticsearch indices Grafana should query.

Example:

```text
logs-*
```

This can match indices such as:

```text
logs-2026.11.01
logs-2026.11.02
logs-2026.11.03
```

The timestamp field must match the field used by the indexed documents.

### 🖆 Elasticsearch Query Use Cases

Grafana supports Elasticsearch-specific query configuration through its data source integration.

Common operations include:

* Filtering documents.
* Aggregating values.
* Grouping by fields.
* Counting events.
* Analyzing timestamps.

The available query editor and options depend on the Grafana version and Elasticsearch integration.

# 🗁 SQL Data Sources

### 🖆 SQL Integration

Grafana supports querying relational databases.

SQL data sources are useful when monitoring data is stored in structured tables rather than dedicated time-series systems.

Supported relational integrations include:

* PostgreSQL.
* MySQL.
* Microsoft SQL Server.

### 🖆 PostgreSQL Data Source

A typical PostgreSQL connection uses:

```text
Host: postgres:5432
Database: monitoring
User: grafana
```

The database user should have only the permissions needed to execute monitoring queries.

### 🖆 PostgreSQL Provisioning

Example:

```yaml
apiVersion: 1

datasources:
  - name: PostgreSQL-Monitoring
    type: postgres
    url: postgres:5432
    database: monitoring
    user: grafana
    secureJsonData:
      password: ${POSTGRES_PASSWORD}
    jsonData:
      sslmode: require
      postgresVersion: 1600
      timescaledb: false
```

This example uses environment-variable substitution for the database password.

Ensure the environment variable is available to Grafana and that the database supports the configured connection requirements.

### 🖆 SQL Query Example

Suppose a database contains an `application_metrics` table:

```sql
CREATE TABLE application_metrics (
    id BIGSERIAL PRIMARY KEY,
    recorded_at TIMESTAMPTZ NOT NULL,
    service_name VARCHAR(100) NOT NULL,
    request_count BIGINT NOT NULL
);
```

A Grafana query can retrieve request counts:

```sql
SELECT
    recorded_at AS time,
    service_name,
    request_count
FROM application_metrics
WHERE $__timeFilter(recorded_at)
ORDER BY recorded_at;
```

Grafana macros such as `$__timeFilter` help apply the dashboard time range to SQL queries.

### 🖆 SQL Query Best Practices

* Use appropriate indexes.
* Filter data by dashboard time range.
* Avoid unnecessarily large result sets.
* Use read-only database accounts where practical.
* Avoid expensive joins in frequently refreshed panels.
* Return timestamps in a format Grafana can interpret correctly.

# 🗁 Cloud Monitoring Data Sources

### 🖆 AWS CloudWatch

CloudWatch provides monitoring data for AWS services.

Grafana can retrieve information such as:

* EC2 CPU utilization.
* EBS volume performance.
* RDS metrics.
* Load balancer metrics.
* Lambda invocation counts.
* CloudWatch logs.

The integration requires suitable AWS credentials and IAM permissions.

### 🖆 Azure Monitor

Azure Monitor provides monitoring information for Azure resources.

Examples include:

* Virtual machine metrics.
* Application Insights data.
* Azure database metrics.
* Resource health.
* Log Analytics information.

Authentication is commonly configured through an Azure service principal or supported managed identity mechanism.

### 🖆 Google Cloud Monitoring

Google Cloud Monitoring provides metrics for Google Cloud services.

Examples include:

* Compute Engine metrics.
* Cloud SQL metrics.
* Kubernetes Engine metrics.
* Application performance data.

Grafana requires appropriate Google Cloud authentication and permissions.

# 🗁 Data Source Access and Authentication

### 🖆 Server-Side Access

With server-side access, Grafana's backend communicates with the data source.

This is commonly called proxy access in data source configuration.

Benefits include:

* Centralized network access.
* Credentials remain on the server.
* No requirement for direct browser-to-source connectivity.
* Easier access control.

### 🖆 Browser-Side Access

With browser-side access, the user's browser communicates directly with the data source.

This requires:

* Browser network access to the endpoint.
* Appropriate cross-origin configuration where necessary.
* Secure handling of authentication.
* Data source support for browser requests.

Use this mode only when its networking and security requirements are understood.

### 🖆 Basic Authentication

Some data sources support HTTP basic authentication.

Credentials can be configured through the data source settings.

Example provisioning:

```yaml
apiVersion: 1

datasources:
  - name: Protected-Prometheus
    type: prometheus
    access: proxy
    url: https://prometheus.example.com
    basicAuth: true
    basicAuthUser: grafana
    secureJsonData:
      basicAuthPassword: ${PROMETHEUS_PASSWORD}
```

### 🖆 TLS Configuration

TLS encrypts communication between Grafana and supported data sources.

Example:

```yaml
apiVersion: 1

datasources:
  - name: Secure-Prometheus
    type: prometheus
    access: proxy
    url: https://prometheus.example.com
    jsonData:
      tlsAuth: true
      tlsAuthWithCACert: true
    secureJsonData:
      tlsCACert: |
        -----BEGIN CERTIFICATE-----
        REPLACE_WITH_CA_CERTIFICATE
        -----END CERTIFICATE-----
```

Client certificate and key configuration may also be required for mutual TLS.

Certificate verification should remain enabled for production connections.

### 🖆 Secrets Management

Sensitive configuration includes:

* Database passwords.
* API keys.
* Access tokens.
* Client private keys.
* Cloud credentials.

Recommended practices:

* Use environment variables or secret files.
* Use Grafana secure configuration fields.
* Restrict filesystem permissions.
* Avoid committing credentials to Git.
* Rotate credentials periodically.
* Apply least-privilege access.

# 🗁 Data Source Provisioning

### 🖆 What Is Provisioning?

Data source provisioning allows Grafana integrations to be configured using YAML files.

It is especially useful for automated deployments and infrastructure environments.

Instead of configuring data sources manually through the web interface, administrators can define them as configuration files.

### 🖆 Provisioning Directory

The standard provisioning directory is:

```text
/etc/grafana/provisioning/datasources/
```

Example structure:

```text
datasources/
├── prometheus.yml
├── loki.yml
└── postgres.yml
```

### 🖆 Multiple Data Sources

Example:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100

  - name: Elasticsearch
    type: elasticsearch
    access: proxy
    url: http://elasticsearch:9200
    database: logs-*
```

This defines multiple integrations in one provisioning file.

### 🖆 Provisioning Benefits

* Repeatable configuration.
* Version-controlled data sources.
* Automated environment setup.
* Consistent deployment.
* Easier recovery.
* Reduced manual work.

### 🖆 Updating Provisioned Data Sources

Provisioned data sources are managed through their configuration files.

When configuration changes are deployed, Grafana applies the updated provisioning configuration according to its provisioning behavior.

Some provisioned resources may be read-only in the web interface.

# 🗁 Data Source Health and Troubleshooting

### 🖆 Testing Data Source Connectivity

Grafana provides a connection test for supported data sources.

General procedure:

1. Open Connections.
2. Select Data Sources.
3. Open the required data source.
4. Select Save and test.
5. Review the result.

### 🖆 Connection Refused

Example:

```text
dial tcp: connect: connection refused
```

Possible causes:

* Data source service is stopped.
* Incorrect host or port.
* Firewall blocks the connection.
* Container network is misconfigured.
* Service is listening on a different interface.

Useful checks:

```bash
nc -zv prometheus 9090
```

```bash
curl -v http://prometheus:9090/-/healthy
```

### 🖆 DNS Resolution Failure

Example:

```text
no such host
```

Possible causes:

* Incorrect service hostname.
* DNS configuration problems.
* Docker containers are on different networks.
* Kubernetes service name is incorrect.

Check hostname resolution from the Grafana runtime environment.

### 🖆 Authentication Failure

Example:

```text
401 Unauthorized
```

Possible causes:

* Incorrect username.
* Incorrect password.
* Expired token.
* Missing authentication headers.
* Incorrect credential configuration.

Verify the configured authentication mechanism and credentials.

### 🖆 TLS Certificate Failure

Possible causes:

* Expired certificate.
* Untrusted certificate authority.
* Incorrect hostname in the certificate.
* Missing intermediate certificates.
* Incorrect client certificate or private key.

Inspect the certificate chain and ensure that Grafana trusts the issuing CA.

### 🖆 Query Returns No Data

Possible causes:

* The requested metric or index does not exist.
* The selected time range is incorrect.
* The query syntax is invalid.
* Labels or filters do not match.
* The source has not received data.
* The data source is connected to the wrong environment.

Test the query directly in Explore and inspect the underlying data source.

### 🖆 Slow Queries

Possible causes:

* Large time ranges.
* Missing database indexes.
* High-cardinality metrics.
* Expensive aggregations.
* Slow network connections.
* Overloaded data sources.

Improve query efficiency and investigate data source resource usage.

# 🗁 Data Source Best Practices

### 🖆 Naming and Organization

* Use descriptive names.
* Separate production and staging sources.
* Organize data sources by responsibility.
* Avoid duplicate integrations without a clear purpose.
* Document endpoint ownership.

### 🖆 Security

* Use encrypted connections.
* Store credentials securely.
* Apply least-privilege permissions.
* Restrict network access.
* Rotate credentials.
* Avoid exposing internal endpoints unnecessarily.

### 🖆 Performance

* Optimize source queries.
* Use suitable query time ranges.
* Avoid unnecessary high-cardinality queries.
* Monitor backend resource usage.
* Configure reasonable timeouts.
* Reduce unnecessary refresh activity.

### 🖆 Configuration Management

* Use provisioning where appropriate.
* Store non-secret configuration in version control.
* Keep environment-specific values separate.
* Use secret management for credentials.
* Test configuration changes before production deployment.

# 🗁 Practical Multi-Source Integration Project

### 🖆 Project Objective

Build a Grafana environment connected to multiple observability data sources.

The environment will include:

* Prometheus for metrics.
* Loki for logs.
* PostgreSQL for structured operational data.

### 🖆 Project Structure

```text
observability/
├── compose.yml
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── provisioning/
│       └── datasources/
│           ├── prometheus.yml
│           ├── loki.yml
│           └── postgres.yml
└── loki/
    └── loki.yml
```

### 🖆 Configure Prometheus

Create `prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090
```

### 🖆 Configure Loki

Create `loki/loki.yml` using a Loki configuration appropriate for the chosen Loki version and deployment mode.

For a single-node development environment, a local filesystem-backed configuration can be used.

### 🖆 Configure Grafana Data Sources

Create `grafana/provisioning/datasources/sources.yml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100

  - name: PostgreSQL
    type: postgres
    access: proxy
    url: postgres:5432
    database: monitoring
    user: grafana
    secureJsonData:
      password: ${POSTGRES_PASSWORD}
    jsonData:
      sslmode: disable
      postgresVersion: 1600
```

For production, configure PostgreSQL TLS appropriately and use a read-only account for dashboard queries.

### 🖆 Verify Integrations

After deploying the services:

1. Open Grafana.
2. Check the configured data sources.
3. Test the Prometheus connection.
4. Test the Loki connection.
5. Test the PostgreSQL connection.
6. Open Explore for each source.
7. Execute a sample query.
8. Verify that expected data is returned.

### 🖆 Expected Result

The completed environment should support:

* Metrics visualization through Prometheus.
* Log exploration through Loki.
* Structured data queries through PostgreSQL.
* Multiple data source integrations.
* Centralized monitoring through Grafana.

# 🗁 Key Takeaways

* Data sources connect Grafana to external monitoring and storage systems.
* Grafana supports metrics, logs, traces, SQL databases, and cloud monitoring systems.
* Prometheus is commonly used for metrics.
* Loki is commonly used for log aggregation.
* Elasticsearch provides search and analytics capabilities.
* SQL data sources support structured operational reporting.
* Server-side access is commonly used for centralized deployments.
* Provisioning makes data source configuration reproducible.
* Authentication, TLS, and secret management protect data source connections.
* Query optimization and connection troubleshooting are essential for reliable monitoring.

# 🗁 Further Learning

* [Grafana Data Sources](https://grafana.com/docs/grafana/latest/datasources/)
* [Prometheus Data Source](https://grafana.com/docs/grafana/latest/datasources/prometheus/)
* [Loki Data Source](https://grafana.com/docs/grafana/latest/datasources/loki/)
* [Elasticsearch Data Source](https://grafana.com/docs/grafana/latest/datasources/elasticsearch/)
* [PostgreSQL Data Source](https://grafana.com/docs/grafana/latest/datasources/postgres/)
* [Grafana Data Source Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/#data-sources)
* [Grafana Plugin Catalog](https://grafana.com/grafana/plugins/)
