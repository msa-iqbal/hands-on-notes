# Grafana Dashboards

Grafana dashboards provide a centralized interface for visualizing, analyzing, and monitoring data from different systems.

A dashboard consists of panels arranged in a layout. Each panel displays information retrieved from a configured data source through queries, transformations, and visualization settings.

Dashboards help DevOps engineers understand infrastructure health, investigate incidents, identify performance bottlenecks, and monitor application behavior.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Grafana dashboard architecture.
* Dashboard creation and configuration.
* Panels and visualization types.
* Dashboard layouts and organization.
* Time ranges and refresh intervals.
* Dashboard variables and templating.
* Query transformations.
* Dashboard links and annotations.
* Dashboard sharing and exporting.
* Dashboard provisioning.
* Dashboard design and performance best practices.

# 🗁 Dashboard Fundamentals

### 🖆 What Is a Dashboard?

A dashboard is a collection of visualizations that present related monitoring information in one interface.

For example, an infrastructure dashboard may contain:

* CPU utilization.
* Memory consumption.
* Disk utilization.
* Network traffic.
* Server availability.
* System load.
* Scrape health.

An application dashboard may contain:

* Request rate.
* Response latency.
* HTTP error rate.
* Active connections.
* Database query duration.
* Application throughput.

### 🖆 Dashboard Components

| Component | Purpose |
|---|---|
| Dashboard | Container for monitoring visualizations |
| Panel | Individual visualization |
| Query | Retrieves data from a data source |
| Transformation | Processes query results |
| Variable | Makes dashboard queries dynamic |
| Annotation | Marks significant events |
| Time range | Controls the displayed time window |
| Dashboard settings | Controls dashboard behavior and metadata |

### 🖆 Dashboard Structure

```mermaid
flowchart TD
    A[Grafana Dashboard] --> B[Dashboard Settings]
    A --> C[Dashboard Variables]
    A --> D[Panels]
    D --> E[Queries]
    E --> F[Data Sources]
    D --> G[Transformations]
    D --> H[Visualization]
    A --> I[Annotations]
```

# 🗁 Creating Dashboards

### 🖆 Creating a New Dashboard

General procedure:

1. Open Grafana.
2. Navigate to Dashboards.
3. Select New.
4. Select New dashboard.
5. Add a visualization.
6. Choose a data source.
7. Configure the query.
8. Select a visualization type.
9. Configure the panel.
10. Save the dashboard.

### 🖆 Dashboard Naming

Use meaningful dashboard names that identify the monitored system.

Examples:

```text
Infrastructure Overview
Production Application Monitoring
Database Performance
Kubernetes Cluster Health
Network Monitoring
Docker Container Monitoring
```

Avoid generic names such as `Dashboard 1` or `Test Dashboard` for production resources.

### 🖆 Dashboard Metadata

Dashboard settings can contain:

* Dashboard title.
* Description.
* Tags.
* Folder.
* Time zone.
* Default time range.
* Refresh interval.
* Variables.
* Links.
* Annotations.

Useful tags include:

```text
production
infrastructure
application
database
kubernetes
networking
```

Tags make dashboards easier to search and organize.

# 🗁 Dashboard Panels

### 🖆 What Is a Panel?

A panel is an individual component inside a Grafana dashboard.

Each panel typically contains:

1. A data source.
2. One or more queries.
3. Optional transformations.
4. A visualization.
5. Display and field settings.

A dashboard can contain multiple panels that monitor different aspects of the same system.

### 🖆 Adding a Panel

General procedure:

1. Open a dashboard.
2. Select Add.
3. Select Visualization.
4. Choose a data source.
5. Enter a query.
6. Select a visualization.
7. Configure the panel.
8. Save changes.

### 🖆 Panel Titles and Descriptions

Use titles that explain what the panel measures.

Good examples:

```text
CPU Utilization (%)
Memory Usage (GB)
HTTP Requests per Second
Disk Utilization by Mount Point
Network Receive Throughput
```

Descriptions should explain the metric, its unit, and any important interpretation details.

### 🖆 Panel Query Example

For Node Exporter CPU utilization:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

The query returns CPU utilization percentages grouped by instance.

# 🗁 Visualization Types

### 🖆 Time Series

Time series visualizations display measurements over time.

Common uses:

* CPU utilization.
* Memory consumption.
* Network throughput.
* Request rates.
* Response latency.

Example:

```promql
rate(http_requests_total[5m])
```

This calculates the per-second request rate over five minutes.

### 🖆 Stat

Stat panels display a summarized value.

Examples:

* Total active servers.
* Current error rate.
* Number of unavailable targets.
* Total HTTP requests.

Example:

```promql
sum(up)
```

This counts successful scrape target series.

### 🖆 Gauge

Gauge visualizations display a value against a configured range.

Useful metrics include:

* CPU utilization.
* Memory utilization.
* Disk usage.
* Connection pool utilization.

Example:

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

A gauge can use thresholds to communicate operational conditions.

### 🖆 Bar Chart

Bar charts compare values across categories.

Examples:

* CPU usage by server.
* Requests by application.
* Disk utilization by filesystem.
* Errors by service.

Example:

```promql
sum by (instance) (
  rate(http_requests_total[5m])
)
```

### 🖆 Table

Table visualizations display structured information.

Useful for:

* Server inventories.
* Target health.
* Application status.
* Database connections.
* Deployment information.

Example:

```promql
up
```

A table can display labels such as `job` and `instance` alongside the returned value.

### 🖆 Heatmap

Heatmaps visualize distributions across time and value ranges.

Common use cases include:

* Request latency distributions.
* Response-time patterns.
* Traffic distribution.
* Histogram-based performance analysis.

Heatmaps are particularly useful when investigating latency behavior.

### 🖆 State Timeline

State timeline panels display how states change over time.

Examples:

* Service availability.
* Deployment states.
* Job execution status.
* Infrastructure maintenance periods.

### 🖆 Choosing the Right Visualization

| Monitoring requirement | Recommended visualization |
|---|---|
| Trends over time | Time series |
| Current summarized value | Stat |
| Value against thresholds | Gauge |
| Category comparison | Bar chart |
| Structured records | Table |
| Distribution analysis | Heatmap |
| State transitions | State timeline |

# 🗁 Dashboard Layouts

### 🖆 Rows and Panels

Grafana dashboards organize panels in a grid-based layout.

Panels can be resized and repositioned to establish a logical visual hierarchy.

A typical infrastructure layout:

```text
Infrastructure Overview
├── Availability
│   ├── Active Servers
│   └── Unavailable Targets
├── Resource Utilization
│   ├── CPU Usage
│   ├── Memory Usage
│   └── Disk Usage
└── Network Monitoring
    ├── Receive Throughput
    └── Transmit Throughput
```

### 🖆 Organizing Panels

Recommended organization:

* Place critical health indicators near the top.
* Group related resource metrics together.
* Keep network metrics in a dedicated section.
* Separate infrastructure and application metrics.
* Avoid unnecessary panel duplication.

### 🖆 Panel Repetition

Panel repetition allows Grafana to create multiple instances of a panel based on dashboard variable values.

For example, a CPU panel can be repeated for each selected server.

This is useful when monitoring many similar resources.

# 🗁 Time Range and Refresh

### 🖆 Dashboard Time Range

The time range determines which period of data is displayed.

Common options include:

* Last 5 minutes.
* Last 15 minutes.
* Last 1 hour.
* Last 6 hours.
* Last 24 hours.
* Last 7 days.
* Custom time range.

A shorter time range is useful for incident investigation.

A longer time range helps identify trends and recurring behavior.

### 🖆 Relative Time Range

Grafana supports relative time ranges.

Examples:

```text
now-5m to now
now-1h to now
now-6h to now
now-24h to now
now-7d to now
```

These ranges automatically move forward as time passes.

### 🖆 Auto Refresh

Auto refresh periodically updates dashboard data.

Common refresh intervals include:

```text
5s
10s
30s
1m
5m
15m
```

Choose an interval appropriate for the monitoring requirement.

Very frequent refreshes can increase query load and data source overhead.

### 🖆 Time Zone

Grafana supports browser-local and UTC-based time display.

For distributed infrastructure, UTC is often useful because it provides a consistent reference across servers and regions.

Ensure that timestamps from applications and monitoring systems are synchronized.

# 🗁 Dashboard Variables

### 🖆 Understanding Variables

Variables allow dashboards to adapt dynamically to different environments, servers, applications, and other dimensions.

For example, instead of creating separate dashboards for each server, create one dashboard with an `instance` variable.

Users can select the desired instance from a dashboard dropdown.

### 🖆 Creating an Instance Variable

Create a variable named:

```text
instance
```

For a Prometheus data source, use:

```promql
label_values(up, instance)
```

This retrieves available instance label values.

### 🖆 Using Variables in Queries

Example:

```promql
rate(
  http_requests_total{
    instance="$instance"
  }[5m]
)
```

The query uses the selected instance.

### 🖆 Multi-Value Variables

A variable can support selecting multiple values.

Use a regular-expression matcher:

```promql
rate(
  http_requests_total{
    instance=~"$instance"
  }[5m]
)
```

### 🖆 Common Variable Types

| Variable type | Purpose |
|---|---|
| Query | Retrieves values from a data source |
| Custom | Uses manually defined values |
| Text box | Accepts user-provided text |
| Constant | Defines a fixed value |
| Data source | Selects a data source |
| Interval | Selects a query interval |

### 🖆 Cascading Variables

Cascading variables depend on other variables.

Example:

```text
Environment
    ↓
Cluster
    ↓
Namespace
    ↓
Application
```

Selecting a production environment can restrict the available clusters, namespaces, and applications.

This makes complex dashboards easier to navigate.

### 🖆 All Option

A variable can support an All option so that users can select every available value.

For Prometheus queries, regular-expression matching is commonly used:

```promql
up{
  instance=~"$instance"
}
```

Configure the All value appropriately when using custom variable values.

# 🗁 Query Transformations

### 🖆 What Are Transformations?

Transformations modify query results before Grafana displays them.

They are useful when data needs to be reorganized, filtered, combined, or calculated.

Common transformations include:

* Filter fields.
* Organize fields.
* Rename fields.
* Join by field.
* Merge series.
* Add field from calculation.
* Group by.
* Reduce.

Available transformations depend on Grafana version and data source behavior.

### 🖆 Organize Fields

Organize fields can:

* Rename columns.
* Reorder columns.
* Hide unnecessary fields.

Example:

```text
instance
Value
job
```

Can be presented as:

```text
Server
CPU Utilization (%)
Monitoring Job
```

### 🖆 Filter Fields

Filtering removes unnecessary fields from a visualization.

For example, a dashboard table may only need:

* Instance.
* Job.
* Availability.

Additional metadata can be hidden.

### 🖆 Reduce

Reduce transforms multiple data points into a single summary value.

Common calculations include:

* Last.
* First.
* Mean.
* Minimum.
* Maximum.
* Sum.

This is useful when converting a time series into a summary panel.

### 🖆 Add Field From Calculation

This transformation creates a new field from existing fields.

For example, if a table contains used and total storage values, a calculated field can represent utilization percentage.

For complex calculations, it is often better to perform the calculation in the data source query itself.

# 🗁 Dashboard Annotations

### 🖆 What Are Annotations?

Annotations mark important events on dashboard visualizations.

They provide context for interpreting changes in monitoring data.

Examples include:

* Application deployments.
* Server restarts.
* Database migrations.
* Configuration changes.
* Scheduled maintenance.
* Incident start and resolution times.

### 🖆 Annotation Example

Suppose an application deployment occurs at 14:30.

An annotation can mark that timestamp on a request-latency graph.

If latency increases immediately afterward, engineers can investigate whether the deployment caused the change.

### 🖆 Creating Annotations

General procedure:

1. Open dashboard settings.
2. Navigate to Annotations.
3. Add an annotation source.
4. Configure the data source and query.
5. Define event fields.
6. Save the configuration.

Grafana also supports dashboard annotations created directly through the interface.

# 🗁 Dashboard Links

### 🖆 What Are Dashboard Links?

Dashboard links connect related dashboards or external resources.

They help users navigate between monitoring views.

Examples:

* Infrastructure overview to individual server dashboards.
* Application dashboard to database monitoring.
* Kubernetes dashboard to namespace details.
* Monitoring dashboard to incident documentation.

### 🖆 Dashboard Links

A dashboard link can point to:

* Another Grafana dashboard.
* A dashboard using selected variable values.
* An external URL.
* A related monitoring resource.

### 🖆 Panel Links

Panel links allow users to navigate from a specific visualization to another resource.

For example, clicking a server-related panel can open a detailed dashboard filtered to that server.

Use variables and URL parameters to preserve relevant context during navigation.

# 🗁 Dashboard Sharing

### 🖆 Sharing Dashboards

Grafana supports several ways to share dashboards.

Common options include:

* Direct dashboard links.
* Shared links.
* Snapshots.
* Dashboard exports.
* Embedded visualizations.

Available sharing features depend on permissions and deployment configuration.

### 🖆 Dashboard Links

A dashboard URL can be shared with users who have the required access permissions.

For example:

```text
https://grafana.example.com/d/abc123/infrastructure-overview
```

The user must be authenticated and authorized to access the dashboard.

### 🖆 Dashboard Snapshots

Snapshots capture dashboard data and visualizations at a particular point in time.

They are useful for sharing a static view of monitoring information.

Treat snapshots carefully because they can expose operational information.

### 🖆 Exporting Dashboards

Grafana dashboards can be exported as JSON.

General procedure:

1. Open the dashboard.
2. Open dashboard settings.
3. Select JSON Model.
4. Copy or download the dashboard definition.

Dashboard JSON can be stored in version control and reused in other Grafana environments.

# 🗁 Dashboard Provisioning

### 🖆 What Is Dashboard Provisioning?

Provisioning allows dashboards to be managed through configuration files.

This is particularly useful in DevOps environments where monitoring configuration should be reproducible.

Benefits include:

* Automated deployment.
* Version control.
* Consistent environments.
* Easier recovery.
* Reduced manual configuration.

### 🖆 Dashboard Provider Configuration

Create:

```text
/etc/grafana/provisioning/dashboards/provider.yml
```

Example:

```yaml
apiVersion: 1

providers:
  - name: infrastructure
    orgId: 1
    folder: Infrastructure
    type: file
    disableDeletion: false
    editable: true
    options:
      path: /var/lib/grafana/dashboards
```

This configures a file-based dashboard provider.

### 🖆 Dashboard JSON Files

Place dashboard JSON files in:

```text
/var/lib/grafana/dashboards/
```

Example structure:

```text
dashboards/
├── infrastructure-overview.json
├── application-monitoring.json
└── database-performance.json
```

Grafana loads dashboards from the configured directory.

### 🖆 Version Control

Store dashboard definitions in a Git repository.

Example:

```text
monitoring/
├── dashboards/
│   ├── infrastructure.json
│   ├── applications.json
│   └── databases.json
├── provisioning/
│   └── dashboards/
│       └── provider.yml
└── datasources/
    └── prometheus.yml
```

This makes dashboard changes reviewable and reproducible.

# 🗁 Dashboard Performance Optimization

### 🖆 Query Optimization

Dashboard performance depends heavily on query efficiency.

Recommended practices:

* Use appropriate rate windows.
* Avoid unnecessary high-cardinality queries.
* Filter data using relevant labels.
* Use recording rules for expensive repeated calculations.
* Avoid querying unnecessary metrics.
* Test queries in Explore.

Example:

Instead of repeatedly calculating a complex expression in many panels, define a Prometheus recording rule and reuse the resulting metric.

### 🖆 Panel Optimization

* Avoid excessive panels.
* Use suitable visualization types.
* Avoid redundant queries.
* Reuse dashboard variables.
* Remove unnecessary transformations.
* Reduce overly frequent refresh intervals.

### 🖆 Time Range Optimization

Long time ranges can increase query cost.

For operational dashboards, use an appropriate default time range.

For historical analysis, allow users to select longer periods when necessary.

### 🖆 Data Source Optimization

Monitor the performance of the data sources themselves.

For Prometheus, investigate:

* Query execution time.
* Cardinality.
* Storage usage.
* Scrape volume.
* Recording rule performance.

Grafana cannot compensate for an overloaded or poorly configured data source.

# 🗁 Production Dashboard Design

### 🖆 Infrastructure Overview Dashboard

A useful infrastructure dashboard can contain:

| Panel | Metric |
|---|---|
| Active instances | `sum(up)` |
| Unavailable instances | `sum(up == 0)` |
| CPU utilization | Node Exporter CPU metrics |
| Memory utilization | Node Exporter memory metrics |
| Disk utilization | Node Exporter filesystem metrics |
| Network traffic | Node Exporter network metrics |

### 🖆 Application Dashboard

Recommended panels:

* Requests per second.
* HTTP 4xx and 5xx rates.
* Request latency.
* Active connections.
* Application errors.
* Queue depth.
* Dependency health.

### 🖆 Database Dashboard

Recommended panels:

* Active connections.
* Maximum connections.
* Transaction rate.
* Query duration.
* Lock activity.
* Cache hit ratio.
* Replication lag.
* Database availability.

### 🖆 Kubernetes Dashboard

Recommended panels:

* Cluster node availability.
* Pod counts.
* Pod restarts.
* CPU requests and usage.
* Memory requests and usage.
* Container throttling.
* Pending pods.
* Persistent volume utilization.

### 🖆 Dashboard Design Principles

A production dashboard should answer important operational questions quickly.

Consider these principles:

1. Put critical health indicators first.
2. Group related metrics.
3. Use consistent units.
4. Use meaningful labels.
5. Include useful descriptions.
6. Avoid unnecessary complexity.
7. Provide links to detailed dashboards.
8. Use thresholds carefully.
9. Keep queries efficient.
10. Review dashboards regularly.

# 🗁 Practical Dashboard Project

### 🖆 Project Objective

Build an infrastructure dashboard using Grafana and Prometheus.

The dashboard should monitor:

* Server availability.
* CPU utilization.
* Memory utilization.
* Disk utilization.
* Network throughput.

### 🖆 Prerequisites

The environment should contain:

* Grafana.
* Prometheus.
* Node Exporter.
* A configured Prometheus data source.

### 🖆 Create the Dashboard

Create a new dashboard named:

```text
Infrastructure Overview
```

Create the following panels.

**Server Availability**

```promql
up
```

Visualization: Stat or Table.

**CPU Utilization**

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

Visualization: Time series.

**Memory Utilization**

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

Visualization: Gauge or Time series.

**Disk Utilization**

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

Visualization: Bar chart or Time series.

**Network Receive Throughput**

```promql
rate(node_network_receive_bytes_total[5m])
```

Visualization: Time series.

**Network Transmit Throughput**

```promql
rate(node_network_transmit_bytes_total[5m])
```

Visualization: Time series.

### 🖆 Add Dashboard Variables

Create an `instance` variable using:

```promql
label_values(up, instance)
```

Update relevant panel queries to filter by the selected instance.

For example:

```promql
rate(
  node_network_receive_bytes_total{
    instance=~"$instance"
  }[5m]
)
```

### 🖆 Configure Dashboard Refresh

Set:

```text
Default time range: Last 1 hour
Refresh interval: 30 seconds
```

Adjust these values according to monitoring requirements.

### 🖆 Save and Export

1. Save the dashboard.
2. Verify all panels display data.
3. Test the instance variable.
4. Export the dashboard JSON.
5. Store the JSON in version control.

### 🖆 Expected Result

The completed dashboard should provide a centralized view of infrastructure health and resource utilization.

# 🗁 Key Takeaways

* Grafana dashboards organize monitoring information into interactive visualizations.
* Panels display data retrieved through queries.
* Visualization types should match the monitoring requirement.
* Dashboard variables make dashboards reusable and dynamic.
* Transformations modify query results before visualization.
* Annotations provide context for important events.
* Dashboard links improve navigation between monitoring views.
* Provisioning supports automated and version-controlled dashboard management.
* Query efficiency and sensible refresh intervals improve performance.
* Production dashboards should be clear, actionable, and organized around operational needs.

# 🗁 Further Learning

* [Grafana Dashboard Documentation](https://grafana.com/docs/grafana/latest/dashboards/)
* [Grafana Panel Documentation](https://grafana.com/docs/grafana/latest/panels/)
* [Grafana Visualization Documentation](https://grafana.com/docs/grafana/latest/visualizations/)
* [Grafana Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)
* [Grafana Transformations](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/transform-data/)
* [Grafana Dashboard Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
* [Grafana Dashboard JSON Model](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/)
