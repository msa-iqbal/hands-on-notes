# Managed Relational Databases

Managed relational databases are cloud database services that provide familiar relational database engines while allowing the cloud provider to manage much of the underlying infrastructure and operational lifecycle.

Instead of manually provisioning database servers, installing database software, configuring storage, and maintaining hardware, organizations can provision database instances through a cloud console, CLI, API, or Infrastructure as Code.

Managed relational database services commonly support engines such as:

* PostgreSQL.
* MySQL.
* MariaDB.
* Microsoft SQL Server.
* Oracle Database.
* Cloud-native relational engines.

Examples include:

* Amazon RDS.
* Amazon Aurora.
* Google Cloud SQL.
* Google Cloud AlloyDB.
* Azure SQL Database.
* Azure Database for PostgreSQL.

Managed relational databases are widely used for transactional applications, enterprise systems, e-commerce platforms, SaaS products, and backend services.

# 🗁 Learning Objectives

After completing this document, you should understand:

* Managed relational database architecture.
* Responsibilities of cloud providers and customers.
* Database instances and deployment options.
* Storage, compute, and connection management.
* High availability and read replicas.
* Automated backups and maintenance.
* Database security and networking.
* Performance monitoring and scaling.
* Common AWS, Google Cloud, and Azure services.
* Operational best practices.

# 🗁 Managed Relational Database Architecture

A managed relational database typically consists of a database engine running on provider-managed infrastructure.

```mermaid
flowchart TD
    A[Application] --> B[Private Network]
    B --> C[Database Endpoint]
    C --> D[Managed Database Instance]
    D --> E[Database Engine]
    E --> F[Persistent Storage]
    D --> G[Automated Backups]
    D --> H[Monitoring]
    D --> I[Maintenance and Patching]
    D --> J[High Availability Infrastructure]
```

**Application**

Connects to the database through a supported driver or database protocol.

**Database endpoint**

Provides the hostname or connection address used by clients.

**Database instance**

Provides allocated compute, memory, and database engine resources.

**Database engine**

Executes SQL statements, manages transactions, maintains indexes, and controls concurrency.

**Persistent storage**

Stores database files, transaction logs, and related persistent data.

**Managed operations**

The provider performs supported infrastructure maintenance, monitoring integration, backup operations, and availability functions.

The exact responsibilities depend on the selected service and configuration.

# 🗁 Provider Responsibilities vs Customer Responsibilities

Managed databases use a shared responsibility model.

| Responsibility | Cloud provider | Customer |
|---|---|---|
| Physical infrastructure | Yes | No |
| Hardware maintenance | Yes | No |
| Host infrastructure security | Yes | No |
| Database engine maintenance | Service-dependent | Service-dependent |
| Database configuration | Service-dependent | Yes |
| Schema design | No | Yes |
| Query optimization | No | Yes |
| Application security | No | Yes |
| Database user permissions | No | Yes |
| Data classification | No | Yes |
| Backup configuration | Service-dependent | Yes |
| Recovery testing | No | Yes |
| Application integration | No | Yes |

A managed service reduces operational overhead, but the customer remains responsible for application behavior, data correctness, access policies, and workload performance.

# 🗁 Database Instance Fundamentals

A database instance is a provisioned database environment with allocated resources and a database engine.

Common configuration properties include:

| Property | Description |
|---|---|
| Engine | PostgreSQL, MySQL, SQL Server, or another supported engine |
| Version | Database engine release |
| Instance class | Compute and memory capacity |
| Storage type | Supported persistent storage configuration |
| Storage size | Allocated database storage |
| Availability zone | Deployment location |
| Network | VPC, subnet, or virtual network placement |
| Authentication | Database credentials or supported identity integration |
| Backup retention | How long automated recovery points are retained |
| Maintenance window | Preferred maintenance period |
| Encryption | Data-at-rest encryption configuration |

A database instance is not necessarily equivalent to one physical server. The provider may use managed infrastructure, virtualization, distributed storage, and other internal components.

# 🗁 Compute and Memory

Database compute resources determine how much processing capacity is available for database operations.

Important resources include:

**Virtual CPUs**

Execute query operations, background processes, transaction processing, and maintenance tasks.

**Memory**

Supports:

* Buffer caches.
* Query execution.
* Sorting and aggregation.
* Connection management.
* Internal database structures.

**Instance sizing**

A larger instance may improve throughput and reduce resource contention, but it also increases cost.

Common sizing considerations:

* Number of concurrent connections.
* Query complexity.
* Transaction throughput.
* Working-set size.
* Memory-intensive operations.
* CPU utilization.
* Workload growth.

Do not select an instance solely based on the number of application users. Measure database activity and resource consumption.

# 🗁 Storage Architecture

Managed relational databases use persistent storage to preserve database contents across instance restarts and infrastructure events.

Storage characteristics may include:

* Provisioned capacity.
* Automatic storage growth.
* SSD-backed storage.
* Configurable IOPS.
* Throughput limits.
* Storage encryption.
* Snapshot support.
* Backup integration.

Storage performance can significantly affect database latency.

Important metrics include:

| Metric | Meaning |
|---|---|
| IOPS | Number of storage operations per second |
| Throughput | Amount of data transferred per second |
| Latency | Time required to complete an operation |
| Queue depth | Number of outstanding storage operations |
| Capacity utilization | Percentage of allocated storage in use |

For example, a database with sufficient CPU and memory can still perform poorly if its storage subsystem cannot handle the workload.

# 🗁 Database Endpoints

Managed database services provide connection endpoints.

An endpoint usually consists of:

* Hostname.
* Port.
* Database name.
* Authentication credentials.
* Connection security settings.

Common default ports:

| Database engine | Default port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| Microsoft SQL Server | 1433 |
| Oracle Database | 1521 |

These are conventional defaults. A managed service may allow a custom port.

Example PostgreSQL connection:

```bash
psql \
  --host=db.example.internal \
  --port=5432 \
  --username=appuser \
  --dbname=appdb
```

Applications should use DNS endpoints rather than hardcoding database IP addresses.

Some managed services provide separate endpoints for:

* Primary database connections.
* Read-only connections.
* Cluster connections.
* Individual database instances.
* Proxy or connection-pooling services.

# 🗁 Private Networking

Database instances should generally be placed in private network environments when public access is unnecessary.

A common architecture separates application and database subnets.

```mermaid
flowchart TD
    A[Internet] --> B[Public Load Balancer]
    B --> C[Application Subnet]
    C --> D[Application Instances]
    D --> E[Private Database Subnet]
    E --> F[Managed Relational Database]
    G[Administrator VPN or Private Access] --> E
```

Recommended network controls:

* Place database instances in private subnets.
* Allow database traffic only from approved application networks.
* Restrict administrative access.
* Use security groups or network security rules.
* Require encrypted database connections.
* Avoid exposing database ports directly to the internet.
* Monitor network configuration changes.

A private database endpoint is not automatically secure. Network isolation must be combined with authentication and database authorization.

# 🗁 Automated Backups

Managed relational database services commonly support automated backup mechanisms.

Depending on the service, backups may include:

* Database snapshots.
* Transaction logs.
* Continuous backup data.
* Point-in-time recovery support.
* Configurable retention periods.

A typical backup workflow:

```mermaid
flowchart TD
    A[Managed Database] --> B[Automated Backup Process]
    B --> C[Database Snapshot]
    B --> D[Transaction Log Backup]
    C --> E[Backup Storage]
    D --> E
    E --> F[Recovery Point]
    F --> G[Restore Database]
```

Important backup considerations:

* Backup retention period.
* Backup scheduling.
* Backup storage charges.
* Cross-region backup requirements.
* Encryption.
* Access permissions.
* Point-in-time recovery window.
* Restoration testing.

Automated backups do not remove the need for independent recovery planning.

# 🗁 High Availability

Managed relational database services may provide high-availability configurations using standby instances or other replication mechanisms.

A primary database handles application operations while a standby environment supports failover.

```mermaid
flowchart TD
    A[Application] --> B[Database Endpoint]
    B --> C[Primary Database]
    C --> D[Replication]
    D --> E[Standby Database]
    F[Health Monitoring] --> C
    F --> E
    F --> G[Failover Controller]
    G -->|Primary Failure| E
    E --> H[Promoted Database]
    H --> B
```

High-availability implementations differ by provider and engine.

Consider:

* Failover detection time.
* Recovery time.
* Replication behavior.
* Synchronous or asynchronous replication.
* Application reconnection behavior.
* DNS or endpoint changes.
* Transaction interruption.
* Availability-zone support.

High availability does not guarantee zero data loss or uninterrupted application connections. The actual recovery behavior depends on the service architecture and failure scenario.

# 🗁 Read Replicas

Read replicas provide additional database instances that receive replicated data from a primary database.

They can reduce read workload on the primary instance.

```mermaid
flowchart TD
    A[Application] --> B[Write Endpoint]
    B --> C[Primary Database]
    C --> D[Replication]
    D --> E[Read Replica 1]
    D --> F[Read Replica 2]
    G[Read-Heavy Application] --> H[Read Endpoint]
    H --> E
    H --> F
```

Common use cases:

* Reporting.
* Analytics queries.
* Read-heavy applications.
* Geographic read distribution.
* Workload isolation.

Read replicas may introduce replication lag. Applications requiring immediately consistent reads should use an appropriate consistency strategy.

Read replicas are not automatically failover standbys. Their promotion and failover behavior depends on the database service.

# 🗁 Database Maintenance

Managed database maintenance can include:

* Database engine patching.
* Operating-system maintenance.
* Infrastructure updates.
* Security updates.
* Hardware replacement.
* Database configuration changes.

Customers commonly configure:

* Maintenance windows.
* Engine upgrade schedules.
* Minor-version update behavior.
* Maintenance notifications.
* Application compatibility testing.

Before a major database upgrade:

1. Review release notes.
2. Check extension and driver compatibility.
3. Test schema and query behavior.
4. Verify backup availability.
5. Run upgrade tests in a non-production environment.
6. Prepare a rollback or recovery strategy.
7. Monitor the application after the upgrade.

A managed database does not guarantee that every upgrade is transparent to the application.

# 🗁 Database Scaling

Managed relational databases generally support several scaling approaches.

**Vertical scaling**

Increase compute or memory resources.

```mermaid
flowchart LR
    A[Small Instance] --> B[Medium Instance] --> C[Large Instance]
```

Vertical scaling can improve query execution capacity, but it has service-specific limits and may require a restart or failover.

**Storage scaling**

Increase database storage capacity or configure supported automatic storage growth.

**Read scaling**

Add read replicas to distribute eligible read operations.

**Connection scaling**

Use connection pooling or database proxy services to reduce connection overhead.

**Partitioning and sharding**

Distribute data across tables, partitions, or database instances when the workload and database architecture justify it.

Managed relational databases do not automatically provide unlimited horizontal write scaling. Scaling write workloads may require database-specific architecture changes.

# 🗁 Connection Pooling

Creating a new database connection for every application request is inefficient.

Connection pooling maintains reusable connections and reduces connection establishment overhead.

```mermaid
flowchart TD
    A[Application Requests] --> B[Connection Pool]
    B --> C[Connection 1]
    B --> D[Connection 2]
    B --> E[Connection 3]
    C --> F[Managed Database]
    D --> F
    E --> F
```

Benefits include:

* Reduced connection overhead.
* Controlled connection counts.
* Improved resource utilization.
* Better application throughput.
* Reduced connection storms.

Connection pool settings should be based on database connection limits, application concurrency, query duration, and available database resources.

Useful settings include:

* Maximum pool size.
* Minimum idle connections.
* Connection timeout.
* Idle timeout.
* Maximum connection lifetime.
* Retry policy.

Avoid configuring every application instance with an unnecessarily large pool. The combined pool size across all application instances must remain within database capacity.

# 🗁 Security Configuration

Managed relational database security should cover infrastructure, network access, database identities, and stored information.

**Authentication**

Use strong authentication and managed identity integration where supported.

**Authorization**

Create separate database users and roles for applications, administrators, and reporting workloads.

**Network restrictions**

Restrict inbound traffic to approved application environments.

**Encryption at rest**

Enable supported storage encryption and protect encryption keys.

**Encryption in transit**

Require TLS for database connections and validate server certificates.

**Secrets management**

Store credentials in an appropriate secret-management service rather than source code or plain configuration files.

**Auditing**

Enable supported database and administrative activity logging.

Example PostgreSQL role:

```sql
CREATE ROLE app_reader
WITH LOGIN
PASSWORD 'replace-with-secret';

GRANT CONNECT ON DATABASE appdb TO app_reader;
```

Connect to the target database and grant access to the required schema and tables:

```sql
GRANT USAGE ON SCHEMA public TO app_reader;

GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO app_reader;
```

Configure default privileges for future tables as appropriate for the schema owner:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT ON TABLES TO app_reader;
```

Production passwords should be generated and managed securely. The example password is only a placeholder.

# 🗁 Monitoring and Performance

Managed relational database services commonly integrate with cloud monitoring platforms.

Important metrics include:

| Metric | What it indicates |
|---|---|
| CPU utilization | Database processing demand |
| Free memory | Available memory |
| Storage utilization | Remaining storage capacity |
| Read IOPS | Storage read activity |
| Write IOPS | Storage write activity |
| Read latency | Time spent on storage reads |
| Write latency | Time spent on storage writes |
| Active connections | Current database connections |
| Database connections limit | Maximum supported connections |
| Replica lag | Delay between primary and replica |
| Deadlocks | Conflicting transactions |
| Query latency | Time required to execute queries |

Monitoring should include database-engine metrics and application-level query behavior.

A monitoring workflow:

```mermaid
flowchart TD
    A[Managed Database] --> B[Infrastructure Metrics]
    A --> C[Database Logs]
    A --> D[Query Statistics]
    B --> E[Cloud Monitoring]
    C --> E
    D --> E
    E --> F[Dashboards]
    E --> G[Alerts]
    G --> H[Investigation and Optimization]
```

Use database-native query analysis tools to identify expensive queries, missing indexes, and lock contention.

# 🗁 Amazon RDS

Amazon Relational Database Service (Amazon RDS) is a managed relational database service provided by AWS.

It supports multiple database engines, including:

* PostgreSQL.
* MySQL.
* MariaDB.
* Oracle.
* Microsoft SQL Server.
* Amazon Aurora.

Common capabilities include:

* Managed database instances.
* Automated backups.
* Manual snapshots.
* Multi-AZ deployment options.
* Read replicas for supported engines.
* Storage encryption.
* Monitoring integration.
* Maintenance controls.

Example: create a PostgreSQL RDS instance.

```bash
aws rds create-db-instance \
  --db-instance-identifier app-postgres \
  --db-instance-class db.t4g.medium \
  --engine postgres \
  --allocated-storage 30 \
  --master-username dbadmin \
  --manage-master-user-password \
  --publicly-accessible false
```

The command is illustrative. Verify the selected engine version, instance class, storage settings, subnet group, security group, and regional availability before deployment.

Inspect the instance:

```bash
aws rds describe-db-instances \
  --db-instance-identifier app-postgres
```

Example: create a manual snapshot.

```bash
aws rds create-db-snapshot \
  --db-instance-identifier app-postgres \
  --db-snapshot-identifier app-postgres-backup
```

# 🗁 Amazon Aurora

Amazon Aurora is an AWS-managed relational database engine compatible with PostgreSQL and MySQL.

Aurora uses a cluster-based architecture with a shared distributed storage layer.

```mermaid
flowchart TD
    A[Application] --> B[Aurora Cluster Endpoint]
    B --> C[Writer Instance]
    B --> D[Reader Endpoint]
    C --> E[Distributed Cluster Storage]
    F[Reader Instance 1] --> E
    G[Reader Instance 2] --> E
    D --> F
    D --> G
```

Important concepts:

**Aurora cluster**

A database cluster containing a shared storage architecture and one or more database instances.

**Writer instance**

Handles write operations and other supported database operations.

**Reader instances**

Can serve eligible read traffic.

**Cluster endpoint**

Provides a connection endpoint associated with the current writer.

**Reader endpoint**

Distributes read connections among available reader instances.

Aurora is designed for managed relational workloads that benefit from its architecture, availability options, and supported scaling features.

Its compatibility with PostgreSQL or MySQL does not mean every extension, feature, or operational behavior is identical to the corresponding community engine.

# 🗁 Google Cloud SQL

Cloud SQL is Google's managed relational database service.

It supports:

* PostgreSQL.
* MySQL.
* SQL Server.

Common capabilities include:

* Managed database instances.
* Automated backups.
* Point-in-time recovery for supported configurations.
* High availability options.
* Read replicas.
* Private IP connectivity.
* Encryption.
* Monitoring through Google Cloud services.

Example: create a PostgreSQL Cloud SQL instance.

```bash
gcloud sql instances create app-postgres \
  --database-version=POSTGRES_16 \
  --tier=db-custom-2-7680 \
  --region=asia-south1
```

The engine version, machine tier, and regional availability must be verified for the target project.

Inspect the instance:

```bash
gcloud sql instances describe app-postgres
```

Create a database:

```bash
gcloud sql databases create appdb \
  --instance=app-postgres
```

Create a database user:

```bash
gcloud sql users create appuser \
  --instance=app-postgres \
  --password=REPLACE_WITH_SECRET
```

For production, manage database passwords through an appropriate secret-management workflow rather than exposing them in shell history or automation logs.

# 🗁 Google Cloud AlloyDB

AlloyDB for PostgreSQL is a managed relational database service designed for demanding PostgreSQL-compatible workloads.

It provides a managed database architecture with a distributed storage layer and compute instances.

Common architectural components include:

* Primary instance.
* Read-pool instances.
* Cluster configuration.
* Managed storage.
* Backup and recovery.
* Monitoring and performance capabilities.

```mermaid
flowchart TD
    A[Application] --> B[AlloyDB Cluster]
    B --> C[Primary Instance]
    B --> D[Read Pool]
    C --> E[Managed Storage]
    D --> E
    F[Backup and Recovery] --> E
    G[Monitoring] --> B
```

AlloyDB should be evaluated for workloads that require its supported PostgreSQL compatibility, performance characteristics, and operational model.

It is not simply another name for Cloud SQL. The services have different architectures, capabilities, and workload suitability.

# 🗁 Azure SQL Database

Azure SQL Database is Microsoft's managed relational database service based on the SQL Server engine.

It provides a managed platform for SQL-based applications.

Common capabilities include:

* Managed database provisioning.
* Automated backups.
* Point-in-time restore.
* High availability.
* Elastic pools.
* Compute scaling.
* Encryption.
* Microsoft Entra authentication options.
* Monitoring integration.

Azure SQL Database offers different purchasing models, including:

**DTU-based purchasing**

Combines compute, memory, and I/O resources into a service-level performance unit.

**vCore-based purchasing**

Allows compute and storage-related configuration using virtual core-based options.

**Serverless compute**

Supports automatic compute scaling and configured auto-pause behavior for eligible service tiers and workloads.

Example: create an Azure SQL logical server.

```bash
az sql server create \
  --name my-sql-server \
  --resource-group my-resource-group \
  --location southeastasia \
  --admin-user sqladmin \
  --admin-password 'REPLACE_WITH_SECRET'
```

Create a database:

```bash
az sql db create \
  --resource-group my-resource-group \
  --server my-sql-server \
  --name appdb \
  --service-objective S0
```

The service objective and region must be selected according to workload requirements and current service availability.

# 🗁 Azure Database for PostgreSQL

Azure Database for PostgreSQL provides a managed PostgreSQL database service.

Its Flexible Server deployment model offers configuration options for compute, storage, networking, availability, and maintenance.

Common capabilities include:

* Managed PostgreSQL infrastructure.
* Automated backups.
* Point-in-time restore.
* Private networking options.
* High availability options.
* Configurable maintenance windows.
* Monitoring integration.
* Supported PostgreSQL extensions.

Example: create a Flexible Server.

```bash
az postgres flexible-server create \
  --resource-group my-resource-group \
  --name app-postgres-server \
  --location southeastasia \
  --admin-user dbadmin \
  --admin-password 'REPLACE_WITH_SECRET' \
  --sku-name Standard_D2s_v3 \
  --tier GeneralPurpose \
  --storage-size 64 \
  --version 16
```

The SKU and version are illustrative and must be checked for regional and service availability.

# 🗁 Comparing Managed Relational Database Services

| Service | Database compatibility | Typical workload |
|---|---|---|
| Amazon RDS | PostgreSQL, MySQL, MariaDB, SQL Server, Oracle | General managed relational workloads |
| Amazon Aurora | PostgreSQL-compatible, MySQL-compatible | AWS workloads requiring Aurora architecture |
| Cloud SQL | PostgreSQL, MySQL, SQL Server | Managed relational applications on Google Cloud |
| AlloyDB | PostgreSQL-compatible | Demanding PostgreSQL workloads on Google Cloud |
| Azure SQL Database | SQL Server-based | Managed SQL Server application workloads |
| Azure Database for PostgreSQL | PostgreSQL | Managed PostgreSQL applications on Azure |

The best service depends on engine compatibility, migration requirements, performance, availability, networking, operations, and total cost.

# 🗁 Common Operational Challenges

**Connection exhaustion**

Too many application connections can exceed database limits.

Use connection pooling and monitor active connections.

**Slow queries**

Poor query plans, missing indexes, and inefficient joins can increase latency.

Use execution plans and query statistics.

**Storage exhaustion**

Database storage can fill because of data growth, indexes, logs, or temporary operations.

Monitor capacity and configure appropriate storage growth.

**Failover interruptions**

Applications may lose existing database connections during failover.

Use retry logic and reconnect safely.

**Replication lag**

Read replicas may return older data.

Route consistency-sensitive reads to an appropriate endpoint.

**Maintenance interruptions**

Engine updates and infrastructure maintenance can affect connectivity.

Plan maintenance windows and test application reconnection behavior.

**Credential exposure**

Passwords embedded in source code or deployment scripts can be compromised.

Use secure secret management and short-lived credentials where supported.

# 🗁 Best Practices

* Choose a managed database engine that matches application requirements.
* Use private networking whenever possible.
* Enable encryption at rest and TLS in transit.
* Use separate database roles for application and administrative access.
* Store credentials in a secure secret-management system.
* Configure automated backups and appropriate retention.
* Test database restoration regularly.
* Use high availability for workloads that require it.
* Add read replicas only when workload patterns justify them.
* Configure connection pooling.
* Monitor CPU, memory, storage, connections, and query latency.
* Analyze slow queries and execution plans.
* Review maintenance and engine upgrade policies.
* Test failover and application reconnection behavior.
* Monitor database costs and capacity growth.
* Document operational ownership and recovery procedures.

# 🗁 Practical Exercises

**Exercise: Managed database design**

Design a PostgreSQL database deployment for an e-commerce application.

Your architecture should include:

* A private database endpoint.
* An application subnet.
* A managed PostgreSQL instance.
* Automated backups.
* Encryption.
* Monitoring.
* A recovery strategy.

**Exercise: Connection management**

Create a small Node.js application that connects to a managed PostgreSQL instance using a connection pool.

Measure the effect of changing:

* Maximum pool size.
* Connection timeout.
* Query duration.
* Concurrent requests.

**Exercise: High availability**

Research how Amazon RDS Multi-AZ, Cloud SQL high availability, and Azure Database for PostgreSQL high availability differ.

Compare their failover behavior and application reconnection requirements.

**Exercise: Performance monitoring**

Identify the metrics needed to detect:

* CPU saturation.
* Storage latency.
* Connection exhaustion.
* Slow queries.
* Replication lag.

# 🗁 Knowledge Check

1. What is a managed relational database?
2. Which database responsibilities are typically handled by a cloud provider?
3. What is the difference between a database instance and a database endpoint?
4. Why should database instances generally use private networking?
5. What is the purpose of automated backups?
6. How does a standby database support high availability?
7. What is the difference between a read replica and a standby instance?
8. Why is connection pooling important?
9. What is the difference between Amazon RDS and Amazon Aurora?
10. Which relational database engines does Google Cloud SQL support?
11. What is Azure SQL Database?
12. Why should managed database restoration and failover procedures be tested?

# 🗁 Summary

Managed relational databases provide cloud-hosted database engines with provider-managed infrastructure and operational capabilities.

They simplify provisioning, maintenance, backup integration, monitoring, and availability configuration. However, organizations remain responsible for schema design, query optimization, identity management, application connectivity, security policies, and recovery testing.

Amazon RDS, Amazon Aurora, Google Cloud SQL, AlloyDB, Azure SQL Database, and Azure Database for PostgreSQL offer different architectures and capabilities.

A successful deployment combines the appropriate database engine with private networking, secure credentials, automated backups, connection pooling, performance monitoring, and a tested recovery strategy.

# 🗁 Official Documentation

* [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
* [Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
* [Google Cloud SQL Documentation](https://cloud.google.com/sql/docs)
* [Google Cloud AlloyDB Documentation](https://cloud.google.com/alloydb/docs)
* [Azure SQL Database Documentation](https://learn.microsoft.com/en-us/azure/azure-sql/database/)
* [Azure Database for PostgreSQL Documentation](https://learn.microsoft.com/en-us/azure/postgresql/)
