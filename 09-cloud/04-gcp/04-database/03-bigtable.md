# Google Cloud Bigtable

Google Cloud Bigtable is a fully managed, scalable NoSQL wide-column database designed for large analytical and operational workloads.

It is optimized for applications that require high-throughput reads and writes, low-latency access, and the ability to process massive amounts of structured or semi-structured data.

Bigtable is particularly suitable for time-series data, IoT telemetry, financial data, monitoring systems, recommendation engines, and large-scale analytical workloads.

Unlike Firestore, which uses documents organized into collections, Bigtable organizes data into rows, column families, and columns.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Bigtable architecture.
* Explain the wide-column data model.
* Understand instances, clusters, tables, rows, and column families.
* Create and configure Bigtable instances.
* Understand row keys and schema design.
* Perform read and write operations.
* Use Bigtable from Node.js.
* Understand replication and garbage collection.
* Configure IAM permissions.
* Monitor and optimize Bigtable performance.
* Compare Bigtable with Firestore and Cloud SQL.
* Apply Bigtable data modeling best practices.

# 🗁 What Is Google Cloud Bigtable?

Bigtable is a distributed NoSQL database designed to store and retrieve large volumes of data efficiently.

It is based on Google's Bigtable distributed storage architecture and is designed for workloads that need high scalability and predictable access patterns.

Key characteristics include:

* Wide-column data model.
* Distributed storage architecture.
* Horizontal scalability.
* High-throughput data processing.
* Low-latency access.
* Automatic data partitioning.
* Replication across clusters.
* Integration with Google Cloud services.

Bigtable is designed for applications that need efficient access to large datasets rather than complex relational queries.

# 🗁 Bigtable Architecture

A Bigtable instance contains one or more clusters. Each cluster serves a particular location and manages a copy of the instance's data.

A cluster contains nodes that provide compute capacity for serving database requests.

```mermaid
flowchart TD
    A["Application"]
    A --> B["Bigtable Instance"]
    B --> C["Cluster: Region A"]
    B --> D["Cluster: Region B"]
    C --> E["Bigtable Nodes"]
    D --> F["Bigtable Nodes"]
    E --> G["Distributed Storage"]
    F --> H["Distributed Storage"]
    G --> I["Tables and Rows"]
    H --> I
```

Important architectural components:

* **Instance:** Logical container for Bigtable resources.
* **Cluster:** A deployment of Bigtable in a specific location.
* **Node:** Compute capacity used to serve requests.
* **Table:** Stores rows and column families.
* **Row:** Contains data identified by a unique row key.
* **Column family:** Groups related columns.
* **Column qualifier:** Identifies a column within a family.
* **Cell:** Stores a value associated with a row and column, potentially with multiple timestamped versions.

# 🗁 Bigtable Data Model

Bigtable uses a sparse, multidimensional, sorted map.

A value is addressed through:

* Row key.
* Column family.
* Column qualifier.
* Timestamp.

Conceptually, a cell can be represented as:

```text
(row_key, column_family, column_qualifier, timestamp) -> value
```

Example:

```text
Table: sensor-data

Row Key: sensor-001#2026-11-30T10:00:00Z

Column Family: metrics
    temperature: 28.5
    humidity: 65
    pressure: 1012

Column Family: metadata
    location: Dhaka
    deviceType: weather-station
```

The data model is flexible because different rows do not need to contain identical columns.

# 🗁 Row Keys

A row key uniquely identifies a row within a table.

Bigtable stores rows in lexicographic order by row key.

Row-key design is one of the most important decisions in Bigtable architecture because it influences data distribution and query performance.

Example row keys:

```text
user-001
user-002
user-003
```

For time-series workloads:

```text
sensor-001#20261130T100000
sensor-001#20261130T100500
sensor-001#20261130T101000
```

A poorly designed row key can concentrate traffic on a small portion of the table, creating hotspots.

# 🗁 Column Families

Column families group related columns.

They are defined at the table level, while individual column qualifiers can vary between rows.

Example:

```text
Table: users

Row Key: user-001

Column Family: profile
    name: Alice
    email: alice@example.com

Column Family: activity
    lastLogin: 2026-11-30
    loginCount: 25
```

Column families help organize data and configure storage behavior.

Design a small number of meaningful column families based on data access patterns and retention requirements.

# 🗁 Column Qualifiers

A column qualifier identifies a column within a column family.

For example:

```text
profile:name
profile:email
activity:lastLogin
activity:loginCount
```

Here:

* `profile` and `activity` are column families.
* `name`, `email`, `lastLogin`, and `loginCount` are qualifiers.

Column qualifiers can be created dynamically as data is written.

# 🗁 Cells and Timestamps

A cell stores a value for a specific row and column.

Bigtable can retain multiple versions of a cell, identified by timestamps.

Example:

```text
Row Key: sensor-001

Column: metrics:temperature

Timestamp: 10:00 -> 27.5
Timestamp: 10:05 -> 28.0
Timestamp: 10:10 -> 28.5
```

Multiple versions are useful for historical and time-series workloads.

Garbage collection policies determine when older versions are removed.

# 🗁 Bigtable vs Other Google Cloud Databases

| Feature | Bigtable | Firestore | Cloud SQL |
|---|---|---|---|
| Database model | Wide-column | Document | Relational |
| Data organization | Rows and column families | Collections and documents | Tables and rows |
| Horizontal scalability | Designed for large-scale workloads | Managed scaling | Depends on engine and configuration |
| SQL support | No general-purpose SQL interface | No SQL | Yes |
| Complex joins | Not designed for joins | Not supported as relational joins | Supported |
| Real-time listeners | Not native like Firestore | Supported by client SDKs | Not native in the same manner |
| Typical workload | High-throughput key-based access | Application documents | Relational business data |

Bigtable is appropriate when the application needs high-throughput access to massive datasets with predictable row-key access patterns.

# 🗁 Bigtable Use Cases

Bigtable is commonly used for the following workloads.

**Time-series data**

Store metrics, sensor readings, and historical measurements.

**Internet of Things**

Collect high-volume telemetry from connected devices.

**Financial services**

Store transaction-related events, market data, and analytical datasets.

**Monitoring systems**

Store application metrics, infrastructure measurements, and operational events.

**Personalization systems**

Store large-scale user activity and recommendation-related data.

**Large-scale analytics**

Provide low-latency access to datasets used by analytical applications.

# 🗁 Creating a Bigtable Instance

Bigtable instances can be created through Google Cloud Console, Google Cloud CLI, APIs, and infrastructure-as-code tools.

Enable the Bigtable APIs:

```bash
gcloud services enable \
  bigtable.googleapis.com \
  bigtableadmin.googleapis.com
```

Set the project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Create an instance:

```bash
gcloud bigtable instances create production-instance \
  --display-name="Production Bigtable" \
  --cluster=production-cluster \
  --cluster-zone=asia-south1-a \
  --cluster-num-nodes=3
```

This creates an instance with one cluster containing three nodes.

The selected zone must support the chosen Bigtable configuration.

# 🗁 Understanding Bigtable Instance Types

Bigtable provides different instance configurations for different workload requirements.

Common considerations include:

* Production workloads.
* Development and testing.
* Single-cluster deployments.
* Multi-cluster deployments.
* Compute capacity.
* Storage capacity.
* Replication requirements.

Production and development configurations should be selected according to availability, performance, and cost requirements.

# 🗁 Bigtable Clusters

A cluster represents a Bigtable deployment in a particular location.

An instance can contain multiple clusters.

Clusters can be used for:

* Geographic distribution.
* Replication.
* Higher availability.
* Serving applications from different locations.
* Separating workloads.

Example:

```mermaid
flowchart TD
    A["Bigtable Instance"]
    A --> B["Cluster A: Asia"]
    A --> C["Cluster B: Europe"]
    B --> D["Application Region A"]
    C --> E["Application Region B"]
    B <--> C
```

Multi-cluster replication is asynchronous.

Applications should account for replication latency and possible differences in the visibility of recent writes across clusters.

# 🗁 Bigtable Nodes

Nodes provide compute capacity for Bigtable clusters.

They are responsible for serving reads and writes and managing database workload.

The required number of nodes depends on:

* Data volume.
* Request throughput.
* Read and write patterns.
* Query complexity.
* Latency requirements.
* Storage configuration.

Adding nodes can increase serving capacity, but node count should be based on workload measurements rather than storage size alone.

# 🗁 Listing Bigtable Instances

List available instances:

```bash
gcloud bigtable instances list
```

Describe an instance:

```bash
gcloud bigtable instances describe production-instance
```

List clusters:

```bash
gcloud bigtable clusters list \
  --instances=production-instance
```

Describe a cluster:

```bash
gcloud bigtable clusters describe production-cluster \
  --instance=production-instance
```

# 🗁 Creating a Bigtable Table

A table stores rows and column families.

Create a table:

```bash
cbt -instance=production-instance createtable sensor-data
```

List tables:

```bash
cbt -instance=production-instance ls
```

Describe a table:

```bash
cbt -instance=production-instance ls sensor-data
```

The `cbt` command-line tool is useful for administering and inspecting Bigtable resources.

# 🗁 Installing the Bigtable CLI

The `cbt` command-line tool is part of the Google Cloud Bigtable tooling.

Install it using Google Cloud CLI components where available:

```bash
gcloud components install cbt
```

Verify installation:

```bash
cbt -help
```

Authenticate using Google Cloud credentials:

```bash
gcloud auth login
```

For local application development, configure Application Default Credentials when required:

```bash
gcloud auth application-default login
```

The identity must have the appropriate Bigtable IAM permissions.

# 🗁 Creating Column Families

Create a column family:

```bash
cbt -instance=production-instance \
  createfamily sensor-data metrics
```

Create another column family:

```bash
cbt -instance=production-instance \
  createfamily sensor-data metadata
```

List column families:

```bash
cbt -instance=production-instance \
  ls sensor-data
```

Column families should be defined according to the application's data model.

# 🗁 Writing Data

Bigtable supports writing individual cells through its client libraries and command-line tools.

Example using `cbt`:

```bash
cbt -instance=production-instance \
  set sensor-data sensor-001 \
  metrics:temperature=28.5
```

Write additional data:

```bash
cbt -instance=production-instance \
  set sensor-data sensor-001 \
  metrics:humidity=65
```

Write metadata:

```bash
cbt -instance=production-instance \
  set sensor-data sensor-001 \
  metadata:location=Dhaka
```

A row can contain multiple column families and qualifiers.

# 🗁 Reading Data

Read a specific row:

```bash
cbt -instance=production-instance \
  read sensor-data \
  prefix=sensor-001
```

Read a table:

```bash
cbt -instance=production-instance \
  read sensor-data
```

For large tables, avoid unrestricted reads.

Use row prefixes, ranges, filters, or application-specific access patterns to retrieve only the required data.

# 🗁 Updating Data

Writing a new value to an existing row and column creates another cell version.

Example:

```bash
cbt -instance=production-instance \
  set sensor-data sensor-001 \
  metrics:temperature=29.0
```

The new value is associated with a timestamp.

Whether older versions remain available depends on the table's garbage collection policy.

# 🗁 Deleting Data

Delete a specific row:

```bash
cbt -instance=production-instance \
  deleterow sensor-data sensor-001
```

Deleting data should be performed carefully because the operation removes the selected row's stored cells.

For production workloads, define deletion and retention policies that match application and compliance requirements.

# 🗁 Row Key Design Strategies

Row-key design should reflect how the application reads and writes data.

A good row key should:

* Support common query patterns.
* Distribute writes across the keyspace.
* Avoid concentrated traffic.
* Allow efficient prefix and range scans.
* Provide predictable data access.

Consider a telemetry application storing sensor measurements.

A simple row key:

```text
sensor-001#20261130T100000
```

This supports sensor-specific prefix scans.

However, workloads that write heavily to the newest timestamp range may create hotspots if the key design concentrates writes.

# 🗁 Avoiding Hotspots

Bigtable stores rows in lexicographic order.

Sequential row keys can cause new writes to concentrate in a narrow key range.

Example:

```text
event-000001
event-000002
event-000003
event-000004
```

This can create an uneven write distribution.

A better strategy may distribute writes across multiple key ranges.

Example:

```text
03#event-000001
11#event-000002
07#event-000003
15#event-000004
```

The prefix distributes records across key ranges.

The application must know how to calculate and query these prefixes.

Avoid introducing random prefixes without considering the cost of querying and aggregating the resulting data.

# 🗁 Time-Series Data Modeling

Time-series workloads are among Bigtable's important use cases.

A table can store measurements using a row key containing a device identifier and timestamp.

Example:

```text
sensor-001#20261130T100000
sensor-001#20261130T100500
sensor-001#20261130T101000
sensor-002#20261130T100000
sensor-002#20261130T100500
```

Example columns:

```text
metrics:temperature
metrics:humidity
metadata:deviceType
```

A suitable row-key design allows the application to retrieve a device's measurements over a time range efficiently.

For very high write rates, consider key distribution and the effect of timestamp ordering.

# 🗁 Garbage Collection Policies

Bigtable can retain multiple versions of cells.

Garbage collection policies determine when older versions or expired data are removed.

Common policy strategies include:

* Maximum number of cell versions.
* Maximum age of cell versions.
* Combinations of version and age limits.

For example, an application may retain only the latest three versions of a measurement.

Another application may retain data for a defined period.

Garbage collection is important for controlling storage growth and implementing retention requirements.

# 🗁 Bigtable Replication

Bigtable supports replication across clusters within an instance.

Replication can improve availability and support applications operating in multiple regions.

Important characteristics include:

* Data is replicated asynchronously.
* Replication latency can vary.
* Clusters may temporarily observe different data states.
* Replication does not eliminate the need for backup and recovery planning.
* Application consistency requirements must be considered.

A multi-cluster configuration should be designed around application behavior, geographic distribution, and failure scenarios.

# 🗁 Bigtable App Profiles

App profiles determine how application requests are routed to clusters.

They are especially useful in multi-cluster instances.

Common routing approaches include:

**Single-cluster routing**

Requests are directed to a selected cluster.

This is useful when an application needs predictable routing to one cluster.

**Multi-cluster routing**

Requests can be routed across available clusters.

This can improve availability and distribute workload.

App profiles allow applications to use different routing behavior without changing the underlying database structure.

# 🗁 IAM and Access Control

Bigtable integrates with Google Cloud IAM.

IAM controls which identities can access Bigtable resources and what operations they can perform.

Common roles include:

| Role | Purpose |
|---|---|
| Bigtable Reader | Read Bigtable data |
| Bigtable User | Access data and perform supported data operations |
| Bigtable Administrator | Manage Bigtable resources |
| Bigtable Viewer | View Bigtable resource information |
| Bigtable Editor | Perform broader Bigtable management operations |

Prefer predefined roles with the minimum permissions required.

Example: grant a service account access to Bigtable data.

```bash
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:APP_SERVICE_ACCOUNT" \
  --role="roles/bigtable.user"
```

Replace the service account with the identity used by the application.

# 🗁 Bigtable with Node.js

Node.js applications can use the official Google Cloud Bigtable client library.

Install the package:

```bash
npm install @google-cloud/bigtable
```

Initialize the client:

```javascript
const { Bigtable } = require("@google-cloud/bigtable");

const bigtable = new Bigtable({
  projectId: "YOUR_PROJECT_ID"
});

const instance = bigtable.instance(
  "production-instance"
);

const table = instance.table("sensor-data");
```

The application uses Google Cloud authentication through Application Default Credentials or an appropriately configured workload identity.

# 🗁 Writing Data with Node.js

Write a row:

```javascript
async function writeSensorData() {
  const rowKey = "sensor-001#20261130T100000";

  await table.insert({
    key: rowKey,
    data: {
      metrics: {
        temperature: 28.5,
        humidity: 65
      },
      metadata: {
        location: "Dhaka"
      }
    }
  });

  console.log("Sensor data inserted");
}

writeSensorData().catch(console.error);
```

The data structure maps to row keys, column families, and qualifiers.

The column families must already exist in the table.

# 🗁 Reading Data with Node.js

Read a row:

```javascript
async function readSensorData() {
  const [row] = await table.row(
    "sensor-001#20261130T100000"
  ).get();

  console.log(row.data);
}

readSensorData().catch(console.error);
```

Read multiple rows using a prefix:

```javascript
async function readSensorHistory() {
  const [rows] = await table.getRows({
    prefix: "sensor-001#"
  });

  for (const row of rows) {
    console.log(row.id, row.data);
  }
}

readSensorHistory().catch(console.error);
```

For production workloads, use appropriate filters and limits to control the amount of data returned.

# 🗁 Deleting Data with Node.js

Delete a row:

```javascript
async function deleteSensorData() {
  await table.row(
    "sensor-001#20261130T100000"
  ).delete();

  console.log("Row deleted");
}

deleteSensorData().catch(console.error);
```

For large-scale deletion, use a controlled process that avoids excessive request load.

# 🗁 Bigtable Monitoring

Google Cloud provides monitoring tools for observing Bigtable performance and resource usage.

Important metrics include:

* CPU utilization.
* Storage utilization.
* Read request rate.
* Write request rate.
* Request latency.
* Replication delay.
* Node utilization.
* Request errors.

Cloud Monitoring can be used to create dashboards and alerting policies.

Cloud Logging can help investigate operational issues and administrative events.

# 🗁 Performance Optimization

Bigtable performance depends on data modeling, request patterns, cluster capacity, and workload distribution.

Important practices include:

**Design row keys carefully**

Choose keys that support efficient access and distribute workload.

**Use appropriate column families**

Group data based on access patterns and retention needs.

**Avoid full-table scans**

Prefer row prefixes, ranges, and filters.

**Monitor node capacity**

Evaluate CPU utilization and request latency before adjusting cluster size.

**Use replication appropriately**

Deploy multiple clusters when availability and geographic distribution justify the additional cost and complexity.

**Optimize application requests**

Batch related operations where supported and avoid unnecessary reads.

**Review garbage collection**

Control historical data retention and storage growth.

**Monitor hotspots**

Investigate uneven request distribution and adjust row-key design when necessary.

# 🗁 Bigtable Backup and Recovery

Bigtable provides backup capabilities for protecting table data.

Backups can help recover data after accidental deletion or application errors.

A recovery strategy should include:

* Backup frequency.
* Retention periods.
* Backup location.
* Recovery objectives.
* Restore testing.
* Access controls.
* Operational ownership.

A backup is not a substitute for replication.

Replication helps with availability, while backups provide a recovery point for restoring data.

# 🗁 Bigtable Cost Management

Bigtable costs depend on the selected configuration and usage.

Important cost factors include:

* Provisioned compute capacity.
* Storage consumption.
* Replication configuration.
* Backup storage.
* Network usage.
* Additional service features.

Cost optimization practices include:

* Right-sizing cluster nodes.
* Monitoring actual workload demand.
* Removing unused tables and instances.
* Applying appropriate data retention policies.
* Reviewing replication requirements.
* Using suitable configurations for development and testing.

Review the pricing model for the selected Bigtable configuration before deploying production workloads.

# 🗁 Bigtable Best Practices

* Design row keys around application access patterns.
* Avoid sequential write hotspots.
* Keep the number of column families manageable.
* Use column families for logically related data.
* Avoid unrestricted table scans.
* Use prefixes and ranges for efficient reads.
* Monitor CPU utilization and request latency.
* Scale nodes based on measured workload.
* Use multi-cluster replication when required.
* Understand asynchronous replication behavior.
* Configure garbage collection policies.
* Apply least-privilege IAM permissions.
* Use workload identities where appropriate.
* Protect sensitive application data.
* Implement backup and recovery procedures.
* Test recovery procedures regularly.
* Monitor storage and compute costs.
* Benchmark representative workloads before production deployment.

# 🗁 Practical Lab: Build an IoT Sensor Database

In this lab, you will create a Bigtable instance, create a table, define column families, write sensor data, and retrieve records using the `cbt` command-line tool.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Bigtable APIs enabled.
* Appropriate IAM permissions.
* `cbt` command-line tool installed.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Bigtable APIs**

```bash
gcloud services enable \
  bigtable.googleapis.com \
  bigtableadmin.googleapis.com
```

**Step 3: Create a Bigtable instance**

```bash
gcloud bigtable instances create iot-instance \
  --display-name="IoT Sensor Database" \
  --cluster=iot-cluster \
  --cluster-zone=asia-south1-a \
  --cluster-num-nodes=1
```

This is a small lab configuration. Select production capacity based on workload measurements and requirements.

**Step 4: Verify the instance**

```bash
gcloud bigtable instances list
```

**Step 5: Create a table**

```bash
cbt -instance=iot-instance \
  createtable sensor-data
```

**Step 6: Create column families**

```bash
cbt -instance=iot-instance \
  createfamily sensor-data metrics

cbt -instance=iot-instance \
  createfamily sensor-data metadata
```

**Step 7: Insert sensor data**

```bash
cbt -instance=iot-instance \
  set sensor-data \
  sensor-001#20261130T100000 \
  metrics:temperature=28.5
```

Insert humidity:

```bash
cbt -instance=iot-instance \
  set sensor-data \
  sensor-001#20261130T100000 \
  metrics:humidity=65
```

Insert metadata:

```bash
cbt -instance=iot-instance \
  set sensor-data \
  sensor-001#20261130T100000 \
  metadata:location=Dhaka
```

**Step 8: Insert another record**

```bash
cbt -instance=iot-instance \
  set sensor-data \
  sensor-001#20261130T100500 \
  metrics:temperature=29.0
```

**Step 9: Read sensor records**

```bash
cbt -instance=iot-instance \
  read sensor-data \
  prefix=sensor-001#
```

**Step 10: Inspect the table**

```bash
cbt -instance=iot-instance \
  ls sensor-data
```

**Step 11: Delete a test row**

```bash
cbt -instance=iot-instance \
  deleterow sensor-data \
  sensor-001#20261130T100500
```

**Step 12: Clean up lab resources**

Delete the table:

```bash
cbt -instance=iot-instance \
  deletetable sensor-data
```

Delete the instance after confirming that it contains no required data:

```bash
gcloud bigtable instances delete iot-instance
```

**Expected Result**

You should have:

* Created a Bigtable instance.
* Created a cluster.
* Created a table.
* Defined column families.
* Inserted sensor measurements.
* Retrieved records using a row-key prefix.
* Deleted a test row.
* Cleaned up the lab resources.

# 🗁 Troubleshooting Common Bigtable Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Instance creation fails | Invalid location or configuration | Verify supported locations and configuration |
| Permission denied | Missing IAM permissions | Review the active identity and IAM roles |
| `cbt` command not found | Tool not installed or PATH issue | Install the tool and verify its location |
| Table does not exist | Incorrect table name | List tables and verify the name |
| Column family not found | Family was not created | Create the required column family |
| Row not found | Incorrect row key | Verify the exact row key |
| High CPU utilization | Insufficient cluster capacity or inefficient workload | Inspect workload distribution and capacity |
| High request latency | Hotspots or overloaded cluster | Review row keys, traffic patterns, and node capacity |
| Uneven write distribution | Sequential or poorly distributed keys | Redesign row-key distribution |
| Replication delay | Cross-cluster replication is asynchronous | Monitor replication metrics and application expectations |
| Unexpected storage growth | Historical cell versions retained | Review garbage collection policies |
| Application authentication fails | Incorrect credentials or identity configuration | Configure Application Default Credentials |
| Node.js request fails | Incorrect project, instance, or table configuration | Verify resource identifiers and API access |

# 🗁 Knowledge Check

1. What is Google Cloud Bigtable?
2. What is a wide-column database?
3. What is the difference between an instance and a cluster?
4. What role do Bigtable nodes perform?
5. How does Bigtable organize data?
6. What is a row key?
7. Why is row-key design important?
8. What is a column family?
9. What is a column qualifier?
10. What is a cell?
11. How does Bigtable handle multiple cell versions?
12. What causes hotspots?
13. How can sequential row keys affect performance?
14. What is a time-series workload?
15. What is a garbage collection policy?
16. How does multi-cluster replication work?
17. What is an app profile?
18. How does IAM control Bigtable access?
19. How can Node.js communicate with Bigtable?
20. What is the purpose of the `cbt` tool?
21. Which metrics should be monitored?
22. How can Bigtable performance be optimized?
23. What is the difference between replication and backup?
24. When should an application use Bigtable instead of Firestore?
25. Which workloads are better suited to Cloud SQL?

# 🗁 Official Documentation

* [Cloud Bigtable Documentation](https://cloud.google.com/bigtable/docs)
* [Bigtable Architecture](https://cloud.google.com/bigtable/docs/overview)
* [Bigtable Data Model](https://cloud.google.com/bigtable/docs/schema-design)
* [Create and Manage Instances](https://cloud.google.com/bigtable/docs/creating-instance)
* [Create and Manage Tables](https://cloud.google.com/bigtable/docs/managing-tables)
* [Designing Row Keys](https://cloud.google.com/bigtable/docs/schema-design)
* [Bigtable CLI](https://cloud.google.com/bigtable/docs/cbt-overview)
* [Node.js Client Library](https://cloud.google.com/nodejs/docs/reference/bigtable/latest)
* [Bigtable Replication](https://cloud.google.com/bigtable/docs/replication-overview)
* [Bigtable Garbage Collection](https://cloud.google.com/bigtable/docs/garbage-collection)
* [Bigtable Monitoring](https://cloud.google.com/bigtable/docs/monitoring-instance)
* [Bigtable Backups](https://cloud.google.com/bigtable/docs/backups)
* [Bigtable IAM](https://cloud.google.com/bigtable/docs/access-control)
* [Bigtable Pricing](https://cloud.google.com/bigtable/pricing)
