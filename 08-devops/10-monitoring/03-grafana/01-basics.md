# Grafana Basics

Grafana is an open-source observability and visualization platform used to query, analyze, visualize, and monitor data from different sources.

It allows engineers to build dashboards, explore metrics, investigate system behavior, and configure alerts through a centralized interface.

Grafana is commonly integrated with Prometheus, Loki, Elasticsearch, InfluxDB, PostgreSQL, and many other data sources.

In DevOps environments, Grafana is frequently used to monitor infrastructure, applications, databases, containers, and Kubernetes clusters.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Grafana is and why it is used.
* Grafana architecture and components.
* Grafana installation and configuration.
* Grafana data sources.
* How Grafana connects to Prometheus.
* Basic dashboard concepts.
* Panels and queries.
* Grafana variables.
* Dashboard management.
* Grafana users and permissions.
* Basic troubleshooting and best practices.

# 🗁 Understanding Grafana

### 🖆 What Is Grafana?

Grafana is a data visualization and observability platform.

It provides a web interface for exploring data from different systems and presenting that data through interactive dashboards.

For example, Grafana can visualize:

* CPU utilization.
* Memory consumption.
* Disk usage.
* Network traffic.
* HTTP request rates.
* Application error rates.
* Database performance.
* Container resource utilization.
* Kubernetes cluster health.

### 🖆 Why Use Grafana?

Grafana makes monitoring data easier to understand and investigate.

Its major benefits include:

* Interactive dashboards.
* Support for multiple data sources.
* Flexible query-based visualizations.
* Alerting capabilities.
* Dashboard sharing.
* User and team management.
* Plugin ecosystem.
* Integration with observability tools.

### 🖆 Grafana Use Cases

| Use case | Example |
|---|---|
| Infrastructure monitoring | Server CPU and memory |
| Application monitoring | Request rate and latency |
| Database monitoring | Connections and query performance |
| Container monitoring | Container resource consumption |
| Kubernetes monitoring | Pod and node health |
| Network monitoring | Bandwidth and packet traffic |
| Business monitoring | Orders and revenue metrics |

# 🗁 Grafana Architecture

### 🖆 Core Architecture

Grafana consists of several major components:

* Web frontend.
* Backend server.
* Data source integrations.
* Dashboard and panel engine.
* Alerting subsystem.
* Authentication and authorization.
* Database for internal configuration and metadata.

```mermaid
flowchart TD
    A[User Browser] --> B[Grafana Frontend]
    B --> C[Grafana Backend]
    C --> D[Data Source Plugins]
    D --> E[Prometheus]
    D --> F[Loki]
    D --> G[Elasticsearch]
    D --> H[SQL Databases]
    C --> I[Grafana Database]
    C --> J[Alerting Engine]
```

### 🖆 Grafana Frontend

The frontend provides the user interface.

Users interact with it to:

* Create dashboards.
* Add panels.
* Execute queries.
* Explore metrics.
* Configure alerts.
* Manage users and permissions.

### 🖆 Grafana Backend

The backend handles server-side operations.

Responsibilities include:

* API requests.
* Authentication.
* Authorization.
* Dashboard storage and retrieval.
* Data source communication.
* Alert processing.
* Plugin management.

### 🖆 Grafana Database

Grafana stores internal application information in a database.

Depending on the deployment configuration, this can be:

* SQLite.
* PostgreSQL.
* MySQL.

The database stores information such as:

* Users.
* Organizations.
* Dashboards.
* Data source configurations.
* Alerting configuration.
* Preferences.
* Other application metadata.

Grafana's internal database is separate from the databases used as monitoring data sources.

# 🗁 Grafana Installation

### 🖆 Installation Using Docker

Docker provides a convenient way to run Grafana.

Pull the official image:

```bash
docker pull grafana/grafana
```

Start Grafana:

```bash
docker run -d \
  --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

Open:

```text
http://localhost:3000
```

The initial login credentials for a standard fresh installation are:

```text
Username: admin
Password: admin
```

Grafana normally prompts for a password change after the initial login.

### 🖆 Docker Compose Installation

Create a project directory:

```bash
mkdir grafana-lab
cd grafana-lab
```

Create `compose.yml`:

```yaml
services:
  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped

volumes:
  grafana-data:
```

Start the service:

```bash
docker compose up -d
```

Check its status:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f grafana
```

Stop the service:

```bash
docker compose down
```

The named volume preserves Grafana's persistent application data when the container is recreated.

### 🖆 Installation Using Linux Packages

Grafana provides official packages for supported Linux distributions.

On Debian or Ubuntu, installation can be performed using the official Grafana APT repository.

After configuring the repository and installing the package:

```bash
sudo apt-get update
sudo apt-get install grafana
```

Start and enable the service:

```bash
sudo systemctl enable --now grafana-server
```

Check service status:

```bash
sudo systemctl status grafana-server
```

Grafana normally listens on port `3000`.

### 🖆 Verify Installation

Check the HTTP endpoint:

```bash
curl -I http://localhost:3000
```

Check the Grafana health API:

```bash
curl http://localhost:3000/api/health
```

A healthy installation should return a successful response containing database and version information.

# 🗁 Grafana Configuration

### 🖆 Configuration File

Grafana's main configuration file is commonly located at:

```text
/etc/grafana/grafana.ini
```

The exact location can vary depending on the installation method.

The configuration file controls:

* Server settings.
* HTTP networking.
* Database connections.
* Authentication.
* Security.
* Logging.
* Plugins.
* Alerting.

### 🖆 Server Configuration

Example:

```ini
[server]
protocol = http
http_addr = 0.0.0.0
http_port = 3000
domain = grafana.example.com
root_url = https://grafana.example.com/
```

Important settings:

| Setting | Purpose |
|---|---|
| `protocol` | HTTP or HTTPS |
| `http_addr` | Listening address |
| `http_port` | Listening port |
| `domain` | Public hostname |
| `root_url` | External URL used by Grafana |

When Grafana operates behind a reverse proxy, `root_url` should reflect the externally accessible URL.

### 🖆 Database Configuration

Grafana can use SQLite, PostgreSQL, or MySQL for its internal database.

Example PostgreSQL configuration:

```ini
[database]
type = postgres
host = postgres:5432
name = grafana
user = grafana
password = $__file{/etc/grafana/secrets/db-password}
ssl_mode = require
```

The PostgreSQL database must already exist, and the configured user must have appropriate permissions.

For production deployments, use a dedicated database and secure credential management.

### 🖆 Logging Configuration

Example:

```ini
[log]
mode = console file
level = info
```

Common log levels include:

* `debug`
* `info`
* `warn`
* `error`

Debug logging is useful during investigations but can produce substantial output.

### 🖆 Environment Variables

Grafana configuration can also be overridden through environment variables.

The general format is:

```text
GF_SECTION_SETTING
```

Example:

```bash
GF_SERVER_HTTP_PORT=3000
GF_SECURITY_ADMIN_USER=admin
```

Docker Compose example:

```yaml
services:
  grafana:
    image: grafana/grafana
    environment:
      GF_SERVER_HTTP_PORT: 3000
      GF_SECURITY_ADMIN_USER: admin
```

Use secure secrets management for passwords and tokens rather than committing credentials to source control.

# 🗁 Grafana Web Interface

### 🖆 Main Navigation

The Grafana interface provides access to major features.

Common navigation areas include:

* Dashboards.
* Explore.
* Alerting.
* Connections.
* Administration.

The exact navigation labels and organization can vary between Grafana versions.

### 🖆 Home Dashboard

The home page provides an entry point to Grafana functionality.

From here, users can:

* Open existing dashboards.
* Create new dashboards.
* Explore data sources.
* Manage alerting.
* Access configuration options.

### 🖆 Explore

Explore provides an interactive environment for querying data sources without first creating a dashboard.

It is particularly useful for:

* Testing PromQL expressions.
* Investigating metric behavior.
* Exploring labels.
* Debugging queries.
* Identifying anomalies.

### 🖆 Administration

Administration provides management features for:

* Users.
* Teams.
* Organizations.
* Authentication.
* Plugins.
* Server configuration.

Available features depend on the deployment edition and assigned permissions.

# 🗁 Grafana Data Sources

### 🖆 What Is a Data Source?

A data source is an external system from which Grafana retrieves information.

Grafana does not normally collect and store infrastructure metrics itself.

Instead, it queries configured data sources and visualizes the returned results.

Common data sources include:

| Data source | Purpose |
|---|---|
| Prometheus | Metrics and time-series data |
| Loki | Log aggregation |
| Elasticsearch | Search and analytics |
| InfluxDB | Time-series data |
| PostgreSQL | Relational data |
| MySQL | Relational data |
| Tempo | Distributed traces |
| CloudWatch | AWS monitoring data |

### 🖆 Adding a Data Source

General procedure:

1. Open Grafana.
2. Navigate to Connections.
3. Open Data Sources.
4. Select Add data source.
5. Choose the required integration.
6. Configure the connection.
7. Save and test.

### 🖆 Data Source Configuration

A data source configuration generally contains:

* Connection URL.
* Authentication settings.
* TLS settings.
* Access mode.
* Query-specific options.

Example Prometheus endpoint:

```text
http://prometheus:9090
```

The hostname must be reachable from the Grafana server or container.

### 🖆 Data Source Access Modes

Grafana commonly supports two connection approaches:

**Server-side access**

Grafana's backend communicates with the data source.

This is the usual choice for centralized deployments.

**Browser-side access**

The user's browser communicates directly with the data source.

This requires the data source to be accessible from the browser and configured appropriately for browser requests.

Server-side access is generally preferable for centralized monitoring systems.

# 🗁 Connecting Grafana to Prometheus

### 🖆 Prometheus Data Source

Prometheus is one of the most common data sources used with Grafana.

It provides metrics that can be queried through PromQL.

Example architecture:

```mermaid
flowchart LR
    A[Application] --> B[Prometheus]
    C[Node Exporter] --> B
    D[Database Exporter] --> B
    B --> E[Grafana]
    E --> F[Dashboard]
```

### 🖆 Configure Prometheus

Assume Prometheus is running at:

```text
http://prometheus:9090
```

In Grafana:

1. Navigate to Connections.
2. Select Data Sources.
3. Choose Prometheus.
4. Enter the Prometheus server URL.
5. Select Save and test.

If Prometheus is running in Docker Compose on the same network, the service name can be used as the hostname.

### 🖆 Verify the Connection

After saving the data source, use Grafana's connection test.

A successful connection confirms that Grafana can communicate with Prometheus.

If the connection fails, verify:

* Prometheus is running.
* The URL is correct.
* Network connectivity exists.
* DNS resolution works.
* Firewall rules permit communication.
* Authentication and TLS settings are correct.

### 🖆 Example PromQL Query

Once connected, open Explore and execute:

```promql
up
```

This returns the availability status of Prometheus scrape targets.

Another example:

```promql
rate(http_requests_total[5m])
```

This calculates the average per-second increase in HTTP request counters over five minutes.

The metric must exist in Prometheus for the query to return results.

# 🗁 Dashboards and Panels

### 🖆 What Is a Dashboard?

A dashboard is a collection of visualizations arranged to provide an overview of a system or application.

A dashboard can contain multiple panels displaying different metrics and information.

Example dashboard sections:

* System overview.
* CPU utilization.
* Memory consumption.
* Disk usage.
* Network traffic.
* Application performance.
* Error rates.

### 🖆 What Is a Panel?

A panel is an individual visualization within a dashboard.

Each panel typically contains:

* Data source.
* Query.
* Visualization type.
* Display settings.
* Optional transformations.
* Field configuration.

### 🖆 Common Visualization Types

| Visualization | Purpose |
|---|---|
| Time series | Metrics over time |
| Stat | Single summarized value |
| Gauge | Value against a range |
| Bar chart | Category comparisons |
| Table | Structured data |
| Pie chart | Proportional distribution |
| Heatmap | Distribution over time or value ranges |
| Logs | Log entries |
| State timeline | State changes over time |

### 🖆 Creating a Dashboard

General procedure:

1. Open Dashboards.
2. Select New dashboard.
3. Add a visualization.
4. Select a data source.
5. Enter a query.
6. Choose a visualization type.
7. Configure display options.
8. Save the dashboard.

### 🖆 Example CPU Dashboard Panel

Assuming the Prometheus data source contains Node Exporter metrics, the following query calculates average CPU utilization across non-idle CPU modes:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

Choose a time-series visualization to display CPU utilization over time.

### 🖆 Example Memory Dashboard Panel

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

This calculates memory utilization as a percentage.

### 🖆 Example Disk Dashboard Panel

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{
    fstype!~"tmpfs|overlay"
  }
  /
  node_filesystem_size_bytes{
    fstype!~"tmpfs|overlay"
  }
)
```

This calculates filesystem utilization as a percentage.

Production dashboards should filter out irrelevant or temporary filesystems and display the mount point and instance labels.

# 🗁 Grafana Dashboard Variables

### 🖆 What Are Variables?

Dashboard variables allow users to create dynamic dashboards.

Instead of hardcoding values into every panel, variables let users select values such as:

* Environment.
* Server.
* Application.
* Region.
* Namespace.
* Cluster.

Variables can be referenced inside panel queries.

### 🖆 Creating a Variable

General procedure:

1. Open a dashboard.
2. Enter dashboard settings.
3. Open Variables.
4. Select Add variable.
5. Define its name and type.
6. Configure its data source and query.
7. Save the variable.

### 🖆 Query Variable Example

Create a variable named:

```text
instance
```

For a Prometheus data source, use:

```promql
label_values(up, instance)
```

This retrieves instance label values from the `up` metric.

The exact query support depends on the Grafana version and Prometheus data source implementation.

### 🖆 Using Variables in Queries

Example:

```promql
rate(
  http_requests_total{
    instance="$instance"
  }[5m]
)
```

The query changes based on the selected instance.

### 🖆 Multi-Value Variables

A variable can allow multiple selections.

Example:

```promql
rate(
  http_requests_total{
    instance=~"$instance"
  }[5m]
)
```

The regular-expression matcher `=~` supports multiple selected values.

# 🗁 Grafana Users and Permissions

### 🖆 User Management

Grafana supports user accounts and role-based access.

Common built-in roles include:

| Role | General permissions |
|---|---|
| Viewer | View dashboards and data |
| Editor | Create and modify dashboards |
| Admin | Manage organization resources |

Server administrators have broader privileges than organization-level administrators.

### 🖆 Organizations

Grafana organizations provide logical separation between teams and their resources.

An organization can have its own:

* Dashboards.
* Users.
* Teams.
* Data sources.
* Permissions.

Organizations are useful when multiple groups share one Grafana installation but require separate monitoring environments.

### 🖆 Teams

Teams allow administrators to assign permissions to groups of users.

Example teams:

* Infrastructure.
* Backend.
* Database.
* Security.
* Operations.

Team-based permissions simplify access management in larger environments.

### 🖆 Folder Permissions

Dashboards can be organized into folders.

Folder permissions allow administrators to control which users and teams can view or modify dashboards.

Example structure:

```text
Dashboards/
├── Infrastructure/
├── Applications/
├── Databases/
├── Kubernetes/
└── Security/
```

This structure makes monitoring resources easier to organize.

# 🗁 Grafana APIs

### 🖆 HTTP API

Grafana exposes HTTP APIs for programmatic management.

Common use cases include:

* Dashboard automation.
* Data source management.
* Folder management.
* User administration.
* Alert rule management.

API access is typically authenticated using an appropriate service account token.

### 🖆 Health API

Check Grafana health:

```bash
curl http://localhost:3000/api/health
```

### 🖆 List Dashboards

An authenticated request can retrieve dashboard search results:

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/search
```

### 🖆 Create Dashboards

Dashboard provisioning and HTTP APIs can be used to automate dashboard deployment.

This is useful for:

* Infrastructure as Code workflows.
* Reproducible monitoring environments.
* Version-controlled dashboards.
* Automated environment setup.

Avoid placing access tokens directly in scripts committed to source control.

# 🗁 Grafana Provisioning

### 🖆 What Is Provisioning?

Provisioning allows Grafana resources to be configured through files.

It is useful for managing dashboards, data sources, and other resources consistently across environments.

Instead of creating every resource manually through the UI, administrators can define configurations in version-controlled files.

### 🖆 Data Source Provisioning

Example file:

```text
/etc/grafana/provisioning/datasources/prometheus.yml
```

Configuration:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

Grafana loads the data source configuration through its provisioning system.

### 🖆 Dashboard Provisioning

Create a dashboard provider configuration:

```text
/etc/grafana/provisioning/dashboards/provider.yml
```

Example:

```yaml
apiVersion: 1

providers:
  - name: default
    orgId: 1
    folder: Infrastructure
    type: file
    disableDeletion: false
    editable: true
    options:
      path: /var/lib/grafana/dashboards
```

Place dashboard JSON files in the configured directory.

Grafana loads dashboards from the configured provider.

### 🖆 Provisioning Benefits

* Repeatable deployments.
* Version-controlled configurations.
* Consistent environments.
* Reduced manual configuration.
* Easier recovery.
* Integration with CI/CD pipelines.

# 🗁 Grafana Troubleshooting

### 🖆 Grafana Service Is Not Running

Check service status:

```bash
sudo systemctl status grafana-server
```

Start the service:

```bash
sudo systemctl start grafana-server
```

Check logs:

```bash
sudo journalctl -u grafana-server -f
```

### 🖆 Grafana Web Interface Is Unreachable

Possible causes:

* Grafana service is stopped.
* Port `3000` is blocked.
* Incorrect listening address.
* Reverse proxy configuration is incorrect.
* Container port mapping is missing.

Check listening ports:

```bash
sudo ss -lntp | grep 3000
```

Check the HTTP endpoint:

```bash
curl -v http://localhost:3000
```

### 🖆 Data Source Connection Failed

Possible causes:

* Incorrect data source URL.
* Prometheus is unavailable.
* DNS resolution failure.
* Network isolation between containers.
* Authentication failure.
* TLS certificate problems.

Test connectivity from the Grafana environment rather than relying only on connectivity from the host machine.

### 🖆 Dashboard Shows No Data

Possible causes:

* Query is incorrect.
* The metric does not exist.
* Time range is incorrect.
* Data source is unavailable.
* Dashboard variables do not match existing labels.
* Prometheus has not collected the expected metrics.

Test the query in Explore before changing dashboard configuration.

### 🖆 Dashboard Loads Slowly

Possible causes:

* Expensive PromQL expressions.
* Large time ranges.
* Excessive panel refresh frequency.
* High-cardinality metrics.
* Too many panels.
* Slow data sources.

Improve query efficiency and reduce unnecessary visualization work.

# 🗁 Grafana Best Practices

### 🖆 Dashboard Design

* Organize dashboards by system or responsibility.
* Place important indicators near the top.
* Use meaningful panel titles.
* Include units and appropriate thresholds.
* Avoid unnecessary visualizations.
* Keep dashboard layouts consistent.
* Use variables for reusable dashboards.

### 🖆 Data Source Management

* Use meaningful data source names.
* Secure authentication credentials.
* Configure TLS when appropriate.
* Test connections after changes.
* Avoid exposing internal services unnecessarily.

### 🖆 Access Control

* Apply least-privilege permissions.
* Use teams for shared access.
* Separate production and development dashboards where appropriate.
* Protect administrative accounts.
* Use service accounts for automation.

### 🖆 Performance

* Optimize queries.
* Avoid unnecessary high-cardinality data.
* Use suitable dashboard time ranges.
* Avoid excessive refresh intervals.
* Monitor Grafana server resource consumption.

### 🖆 Configuration Management

* Provision data sources and dashboards.
* Store dashboard definitions in version control.
* Keep environment-specific configuration separate.
* Use secure secret management.
* Test configuration changes before production deployment.

# 🗁 Practical Grafana Project

### 🖆 Project Objective

Build a basic infrastructure monitoring environment using:

* Docker.
* Prometheus.
* Node Exporter.
* Grafana.

### 🖆 Project Structure

```text
monitoring-stack/
├── compose.yml
├── prometheus/
│   └── prometheus.yml
└── grafana/
    └── provisioning/
        └── datasources/
            └── prometheus.yml
```

### 🖆 Docker Compose Configuration

Create `compose.yml`:

```yaml
services:
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    restart: unless-stopped

volumes:
  grafana-data:
```

### 🖆 Prometheus Configuration

Create `prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090

  - job_name: node-exporter
    static_configs:
      - targets:
          - node-exporter:9100
```

### 🖆 Grafana Data Source Provisioning

Create `grafana/provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

### 🖆 Start the Monitoring Stack

Run:

```bash
docker compose up -d
```

Verify the containers:

```bash
docker compose ps
```

Open the interfaces:

| Service | URL |
|---|---|
| Prometheus | `http://localhost:9090` |
| Node Exporter | `http://localhost:9100/metrics` |
| Grafana | `http://localhost:3000` |

### 🖆 Build the First Dashboard

1. Log in to Grafana.
2. Open Dashboards.
3. Create a new dashboard.
4. Add a visualization.
5. Select the Prometheus data source.
6. Query CPU utilization.
7. Select a time-series visualization.
8. Add memory and disk panels.
9. Save the dashboard.

Example CPU query:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

Example memory query:

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

Example network receive rate:

```promql
rate(node_network_receive_bytes_total[5m])
```

### 🖆 Expected Result

The completed environment should provide:

* Prometheus metrics collection.
* Node Exporter infrastructure metrics.
* Grafana data source connectivity.
* Interactive dashboards.
* CPU utilization visualization.
* Memory utilization visualization.
* Network traffic visualization.

This project establishes the foundation for more advanced Grafana dashboards and alerting workflows.

# 🗁 Key Takeaways

* Grafana is a visualization and observability platform.
* It queries external data sources and presents the results through dashboards.
* Prometheus is a common metrics data source.
* Dashboards contain panels, and panels contain queries and visualizations.
* Variables make dashboards dynamic and reusable.
* Grafana supports users, teams, organizations, and permissions.
* Provisioning enables configuration through files.
* APIs support automated dashboard and resource management.
* Secure credentials, efficient queries, and consistent dashboard design are important in production environments.

# 🗁 Further Learning

* [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
* [Grafana Installation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/)
* [Grafana Data Sources](https://grafana.com/docs/grafana/latest/datasources/)
* [Grafana Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)
* [Grafana Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)
* [Grafana Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
* [Grafana HTTP API](https://grafana.com/docs/grafana/latest/developers/http_api/)
