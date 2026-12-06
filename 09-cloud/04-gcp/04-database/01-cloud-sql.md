# Google Cloud SQL

Google Cloud SQL is a fully managed relational database service provided by Google Cloud.

It allows developers and organizations to deploy, operate, and scale relational databases without managing the underlying database infrastructure manually.

Cloud SQL supports three major database engines:

* MySQL
* PostgreSQL
* SQL Server

Google Cloud manages many operational responsibilities, including infrastructure provisioning, automated backups, patching, maintenance, monitoring integration, and high-availability configurations.

Cloud SQL is commonly used for web applications, business systems, APIs, content management platforms, and applications that require traditional relational database capabilities.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud SQL and its architecture.
* Identify supported database engines.
* Create and configure Cloud SQL instances.
* Connect applications to Cloud SQL.
* Understand database users and authentication.
* Configure networking and private connectivity.
* Understand backups and point-in-time recovery.
* Configure high availability and read replicas.
* Monitor database performance.
* Apply security and operational best practices.

# 🗁 What Is Cloud SQL?

Cloud SQL is a managed relational database service that provides database engines without requiring users to manage database servers directly.

With traditional database hosting, administrators are responsible for installing, configuring, patching, backing up, and maintaining database infrastructure.

With Cloud SQL, Google Cloud manages much of this infrastructure while users remain responsible for database design, queries, schemas, application access, and data management.

**Common use cases**

* Web application databases.
* E-commerce platforms.
* Customer management systems.
* Business applications.
* Content management systems.
* REST and GraphQL APIs.
* Internal enterprise applications.

# 🗁 Cloud SQL Architecture

A typical application architecture uses a backend service to communicate with Cloud SQL.

```mermaid
flowchart TD
    A["Web or Mobile Client"]
    A --> B["Application Backend"]
    B --> C["Cloud SQL Connection"]
    C --> D["Cloud SQL Instance"]
    D --> E["MySQL"]
    D --> F["PostgreSQL"]
    D --> G["SQL Server"]
    D --> H["Database Storage"]
    D --> I["Automated Backups"]
    D --> J["Cloud Monitoring"]
```

The application connects to a Cloud SQL instance through an approved connection method.

The database instance contains one or more databases, users, schemas, tables, and other database objects.

# 🗁 Supported Database Engines

Cloud SQL supports three relational database engines.

| Database Engine | Common Use Cases |
|---|---|
| MySQL | Web applications, CMS platforms, transactional applications |
| PostgreSQL | Complex queries, relational applications, advanced SQL workloads |
| SQL Server | Microsoft-based applications and enterprise systems |

Each database engine has its own supported versions, configuration options, extensions, and feature limitations.

Version availability changes over time. Select a supported database version when creating an instance and plan upgrades according to the engine's lifecycle.

# 🗁 Cloud SQL Instance

A Cloud SQL instance is a managed database server resource.

It provides the compute, memory, storage, networking, and database engine configuration required to run a relational database.

An instance can contain multiple databases, depending on the selected engine.

Important instance configuration options include:

* Database engine and version.
* Region.
* Machine configuration.
* Storage capacity.
* Storage type.
* Availability configuration.
* Backup configuration.
* Maintenance settings.
* Networking.
* Database flags.
* Authentication settings.

Example:

```text
Cloud SQL Instance
│
├── Instance Name: production-db
├── Engine: PostgreSQL
├── Region: asia-south1
├── Machine: Configured CPU and memory
├── Storage: SSD
├── High Availability: Enabled
│
├── Database: application_db
│   ├── users
│   ├── products
│   └── orders
│
└── Database: reporting_db
    ├── reports
    └── analytics
```

# 🗁 Creating a Cloud SQL Instance

Cloud SQL instances can be created through Google Cloud Console, Google Cloud CLI, APIs, or infrastructure-as-code tools.

Before creating an instance, consider:

* Database engine.
* Database version.
* Region.
* CPU and memory requirements.
* Storage capacity.
* High availability requirements.
* Backup and recovery requirements.
* Network connectivity.
* Authentication requirements.

Enable the Cloud SQL Admin API:

```bash
gcloud services enable sqladmin.googleapis.com
```

Create a PostgreSQL instance:

```bash
gcloud sql instances create hands-on-postgres \
  --database-version=POSTGRES_16 \
  --region=asia-south1 \
  --tier=db-custom-2-7680 \
  --storage-type=SSD \
  --storage-size=20GB \
  --storage-auto-increase
```

The selected database version, machine tier, and region must be supported by the service.

Inspect the instance:

```bash
gcloud sql instances describe hands-on-postgres
```

List instances:

```bash
gcloud sql instances list
```

# 🗁 Creating a MySQL Instance

Create a MySQL instance:

```bash
gcloud sql instances create hands-on-mysql \
  --database-version=MYSQL_8_0 \
  --region=asia-south1 \
  --tier=db-custom-2-7680 \
  --storage-type=SSD \
  --storage-size=20GB \
  --storage-auto-increase
```

Inspect the instance:

```bash
gcloud sql instances describe hands-on-mysql
```

Database version availability should be verified before using a version in production.

# 🗁 Creating a SQL Server Instance

Cloud SQL also supports Microsoft SQL Server.

A SQL Server instance can be created using a supported SQL Server edition and version.

Example:

```bash
gcloud sql instances create hands-on-sqlserver \
  --database-version=SQLSERVER_2019_STANDARD \
  --region=asia-south1 \
  --tier=db-custom-2-7680 \
  --storage-type=SSD \
  --storage-size=50GB
```

The available SQL Server versions, editions, machine configurations, and licensing requirements vary.

# 🗁 Understanding Database and Instance Configuration

A Cloud SQL instance is not the same as an individual database.

The instance provides the managed database server.

A database is a logical container within that instance.

For example:

```text
Cloud SQL Instance: production-db
│
├── Database: ecommerce
│   ├── users
│   ├── products
│   ├── orders
│   └── payments
│
├── Database: analytics
│   ├── events
│   └── reports
│
└── Database: inventory
    ├── warehouses
    └── stock
```

Applications connect to the instance and select the required database.

# 🗁 Creating a Database

Create a PostgreSQL database:

```bash
gcloud sql databases create application_db \
  --instance=hands-on-postgres
```

Create a MySQL database:

```bash
gcloud sql databases create application_db \
  --instance=hands-on-mysql
```

List databases:

```bash
gcloud sql databases list \
  --instance=hands-on-postgres
```

Inspect a database:

```bash
gcloud sql databases describe application_db \
  --instance=hands-on-postgres
```

# 🗁 Creating Database Users

Cloud SQL supports database-native users and additional authentication mechanisms.

Create a PostgreSQL user:

```bash
gcloud sql users create app_user \
  --instance=hands-on-postgres \
  --password='REPLACE_WITH_A_SECURE_PASSWORD'
```

Create a MySQL user:

```bash
gcloud sql users create app_user \
  --instance=hands-on-mysql \
  --password='REPLACE_WITH_A_SECURE_PASSWORD'
```

List users:

```bash
gcloud sql users list \
  --instance=hands-on-postgres
```

Database users should receive only the privileges required by their applications.

Avoid using the database administrator account for routine application operations.

# 🗁 Connecting to Cloud SQL

Applications can connect to Cloud SQL through several supported methods.

**Cloud SQL Auth Proxy**

The Cloud SQL Auth Proxy provides secure connectivity and handles connection authentication and encryption.

**Cloud SQL Language Connectors**

Language-specific connectors provide supported connectivity integrations for application environments.

**Private IP**

Applications can connect through an authorized private network configuration.

**Public IP**

Applications can connect through a public IP when public connectivity is enabled and appropriate network authorization is configured.

Connection method selection depends on application architecture, network design, security requirements, and deployment environment.

# 🗁 Cloud SQL Auth Proxy

The Cloud SQL Auth Proxy is a tool that provides secure access to Cloud SQL instances.

It uses Google Cloud authentication and instance connection information to establish a connection.

The proxy does not replace database authentication. Applications still authenticate to the database using an authorized database user or supported IAM database authentication.

Install the Cloud SQL Auth Proxy according to the official installation documentation.

Start the proxy:

```bash
cloud-sql-proxy PROJECT_ID:asia-south1:INSTANCE_NAME
```

For example:

```bash
cloud-sql-proxy \
  YOUR_PROJECT_ID:asia-south1:hands-on-postgres
```

The proxy normally listens on a local TCP port, commonly `5432` for PostgreSQL.

Connect through the local endpoint:

```bash
psql \
  "host=127.0.0.1 port=5432 dbname=application_db user=app_user"
```

For MySQL, the typical local port is `3306`.

The proxy requires suitable IAM permissions to connect to the instance.

# 🗁 Cloud SQL Connection Architecture

```mermaid
flowchart TD
    A["Application"]
    A --> B["Cloud SQL Auth Proxy"]
    B --> C["Google Cloud Authentication"]
    C --> D["Cloud SQL Instance"]
    D --> E["Database Authentication"]
    E --> F["Application Database"]
```

The proxy establishes the secure transport connection, while database authentication controls access to database objects.

# 🗁 Connecting Through Private IP

Private IP allows applications in an appropriately configured Virtual Private Cloud network to connect to Cloud SQL without using a publicly reachable database IP address.

Private connectivity is useful for:

* Production applications.
* Internal APIs.
* Private microservices.
* Enterprise systems.
* Applications with strict network isolation requirements.

Private IP configuration requires supported network connectivity, commonly through Private Services Access or another supported private connectivity architecture.

A simplified architecture:

```mermaid
flowchart TD
    A["Application VM"]
    A --> B["VPC Network"]
    B --> C["Private Connectivity"]
    C --> D["Cloud SQL Private IP"]
    D --> E["Database Instance"]
```

Private IP does not automatically grant database access. IAM, network configuration, and database authentication must still be configured correctly.

# 🗁 Connecting Through Public IP

Cloud SQL can be configured with a public IP address.

Public connectivity should be restricted to approved clients and networks.

Authorized networks can be configured for direct IP-based access.

For example:

```bash
gcloud sql instances patch hands-on-postgres \
  --authorized-networks=203.0.113.10/32
```

Replace the example address with the actual trusted client IP or network range.

Avoid unrestricted access from `0.0.0.0/0`.

For production applications, prefer Cloud SQL Auth Proxy, supported language connectors, or private connectivity where appropriate.

# 🗁 Cloud SQL and Node.js

Node.js applications can connect to Cloud SQL using standard database drivers and supported Cloud SQL integration methods.

For PostgreSQL:

```bash
npm install pg
```

Example connection using a local Cloud SQL Auth Proxy:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  host: "127.0.0.1",
  port: 5432,
  database: "application_db",
  user: "app_user",
  password: process.env.DB_PASSWORD,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000
});

async function getUsers() {
  const result = await pool.query(
    "SELECT id, name, email FROM users LIMIT 10"
  );

  return result.rows;
}

getUsers()
  .then(console.log)
  .catch(console.error)
  .finally(() => pool.end());
```

For MySQL:

```bash
npm install mysql2
```

Example:

```javascript
const mysql = require("mysql2/promise");

async function main() {
  const connection = await mysql.createConnection({
    host: "127.0.0.1",
    port: 3306,
    user: "app_user",
    password: process.env.DB_PASSWORD,
    database: "application_db"
  });

  try {
    const [rows] = await connection.execute(
      "SELECT id, name FROM users LIMIT 10"
    );

    console.log(rows);
  } finally {
    await connection.end();
  }
}

main().catch(console.error);
```

For production workloads, use connection pooling and manage credentials through an appropriate secret-management solution.

# 🗁 Automated Backups

Cloud SQL supports automated backups to help protect database data.

Automated backups can be configured according to operational and recovery requirements.

Backup configuration includes:

* Backup schedule.
* Backup retention.
* Backup storage location.
* Point-in-time recovery configuration.
* Backup window.

Configure backup settings using supported instance options.

Inspect backup configuration:

```bash
gcloud sql instances describe hands-on-postgres
```

List backups:

```bash
gcloud sql backups list \
  --instance=hands-on-postgres
```

Automated backups help protect against data loss, but recovery procedures should be tested regularly.

# 🗁 On-Demand Backups

An on-demand backup can be created before maintenance, database migrations, or major application changes.

Create a backup:

```bash
gcloud sql backups create \
  --instance=hands-on-postgres
```

List backups:

```bash
gcloud sql backups list \
  --instance=hands-on-postgres
```

Inspect a backup:

```bash
gcloud sql backups describe BACKUP_ID \
  --instance=hands-on-postgres
```

An on-demand backup provides an additional recovery point outside the regular backup schedule.

# 🗁 Point-in-Time Recovery

Point-in-time recovery allows a database to be restored to a specific supported time using backups and transaction logs.

It is useful when:

* A user accidentally deletes important records.
* An application introduces incorrect data.
* A migration damages database content.
* A database operation causes unexpected changes.

A simplified recovery workflow:

```mermaid
flowchart TD
    A["Database Backup"]
    A --> B["Transaction Logs"]
    B --> C["Choose Recovery Timestamp"]
    C --> D["Restore to New Instance"]
    D --> E["Validate Database"]
    E --> F["Redirect Application"]
```

Point-in-time recovery capabilities and configuration requirements depend on the database engine and instance configuration.

A recovery operation may create a new instance rather than replacing the original instance.

# 🗁 High Availability

Cloud SQL supports high-availability configurations for supported database engines and regions.

A highly available instance uses a primary instance and a standby configuration.

If a qualifying failure occurs, Cloud SQL can perform an automatic failover.

```mermaid
flowchart TD
    A["Application"]
    A --> B["Cloud SQL Primary"]
    B --> C["Synchronous Replication"]
    C --> D["Standby Instance"]
    B --> E["Database Operations"]
    D --> F["Failover"]
    F --> G["New Primary"]
    A -.-> G
```

High availability helps reduce downtime caused by certain infrastructure failures.

It does not replace backups.

A high-availability configuration should be selected according to application availability requirements and cost constraints.

# 🗁 Read Replicas

A read replica is a separate database instance that receives replicated data from a primary instance.

Read replicas are commonly used to distribute read workloads.

Typical use cases include:

* Reporting queries.
* Analytics workloads.
* Read-heavy applications.
* Reducing read traffic on a primary database.
* Supporting geographically distributed read access where available.

```mermaid
flowchart TD
    A["Application"]
    A --> B["Primary Cloud SQL"]
    B --> C["Replication"]
    C --> D["Read Replica 1"]
    C --> E["Read Replica 2"]
    D --> F["Read Queries"]
    E --> G["Reporting Queries"]
    B --> H["Write Queries"]
```

Read replicas are not automatically interchangeable with high availability.

They can have replication lag, and application architecture must account for consistency requirements.

Create a read replica:

```bash
gcloud sql instances create hands-on-postgres-replica \
  --master-instance-name=hands-on-postgres \
  --region=asia-south1 \
  --tier=db-custom-2-7680
```

Inspect replication configuration:

```bash
gcloud sql instances describe hands-on-postgres-replica
```

Exact flags and supported replica configurations depend on the database engine and Cloud SQL capabilities.

# 🗁 Storage Management

Cloud SQL storage configuration determines how much database storage is available.

Important considerations include:

* Initial storage capacity.
* Storage type.
* Automatic storage increase.
* Storage utilization.
* Growth projections.
* Backup storage.
* Database maintenance requirements.

Enable automatic storage increase when creating an instance:

```bash
gcloud sql instances create hands-on-postgres \
  --database-version=POSTGRES_16 \
  --region=asia-south1 \
  --tier=db-custom-2-7680 \
  --storage-type=SSD \
  --storage-size=20GB \
  --storage-auto-increase
```

Automatic storage increase can help prevent unexpected storage exhaustion, but it should be monitored because increased capacity can affect costs.

# 🗁 Database Flags

Database flags allow administrators to configure supported database engine settings.

Examples include:

* Connection limits.
* Query logging.
* Timeout behavior.
* Engine-specific configuration.
* Replication-related settings.

Inspect the instance configuration:

```bash
gcloud sql instances describe hands-on-postgres
```

Set a supported PostgreSQL flag:

```bash
gcloud sql instances patch hands-on-postgres \
  --database-flags=log_min_duration_statement=1000
```

This example configures logging for statements that take at least 1000 milliseconds, where supported by the selected database version.

Database flags should be reviewed before changing production configuration because some changes can require restarts or affect application behavior.

# 🗁 Monitoring Cloud SQL

Cloud SQL integrates with Google Cloud Monitoring and Cloud Logging.

Important metrics include:

* CPU utilization.
* Memory utilization.
* Storage utilization.
* Database connections.
* Read and write operations.
* Network traffic.
* Query performance.
* Replication lag.
* Database availability.

Monitoring helps identify:

* Database overload.
* Connection exhaustion.
* Storage growth.
* Slow queries.
* Replication delays.
* Unexpected traffic patterns.

Cloud SQL insights and database-specific monitoring features can provide additional visibility into query behavior.

# 🗁 Cloud SQL Security

Cloud SQL security combines infrastructure-level controls, network restrictions, identity management, and database-native permissions.

Important security practices include:

**Use private connectivity**

Prefer private IP or supported secure connection methods when appropriate.

**Use least-privilege IAM**

Grant only the permissions required to manage or connect to the instance.

**Use dedicated database users**

Applications should not use administrative database accounts.

**Protect credentials**

Store passwords and connection secrets in Secret Manager or another approved secret-management system.

**Enable encryption**

Use supported encryption configurations and key-management policies.

**Restrict network access**

Avoid exposing database instances to unrestricted public networks.

**Use secure connection methods**

Use Cloud SQL Auth Proxy or supported language connectors where appropriate.

**Monitor database access**

Review audit logs and database activity.

**Maintain backup policies**

Configure backups and recovery procedures according to business requirements.

# 🗁 IAM Database Authentication

Cloud SQL supports IAM database authentication for supported database engines and configurations.

It allows authorized IAM identities to authenticate to a database without relying exclusively on traditional database passwords.

The process combines:

* Google Cloud IAM identity.
* Cloud SQL IAM database authentication configuration.
* Appropriate database permissions.
* Supported database connectivity.

IAM database authentication does not automatically grant access to every database or table.

Database-level privileges must still be configured.

# 🗁 Cloud SQL Maintenance

Cloud SQL performs managed maintenance activities, including supported infrastructure and database maintenance operations.

Maintenance planning should consider:

* Maintenance windows.
* Database engine updates.
* Version upgrades.
* Instance restarts.
* Application connection handling.
* High availability configuration.
* Backup availability.

Applications should implement connection retry behavior and handle temporary database disconnections gracefully.

Database upgrades should be tested in a non-production environment before production rollout.

# 🗁 Cloud SQL vs Self-Managed Databases

| Feature | Cloud SQL | Self-Managed Database |
|---|---|---|
| Infrastructure | Google-managed | User-managed |
| Database installation | Managed | User installs and configures |
| Automated backups | Supported | Must be configured |
| Patching | Managed maintenance | User-managed |
| High availability | Managed configuration | User designs and operates |
| OS access | Limited infrastructure access | Full server control |
| Operational responsibility | Reduced | Higher |
| Customization | Service-supported options | Greater control |

Cloud SQL is appropriate when managed relational database operations are preferred over managing database infrastructure directly.

Self-managed databases may be appropriate when specific operating system access, unsupported extensions, custom configurations, or specialized database architectures are required.

# 🗁 Cloud SQL Best Practices

**Choose the correct database engine**

Select MySQL, PostgreSQL, or SQL Server according to application requirements and compatibility.

**Select appropriate machine resources**

Estimate CPU, memory, connection, and workload requirements.

**Enable automated backups**

Configure backup retention according to recovery objectives.

**Configure point-in-time recovery**

Use it when the application requires finer-grained recovery.

**Use high availability for critical systems**

Choose a suitable availability configuration based on business requirements.

**Use read replicas strategically**

Distribute read-heavy workloads without assuming replicas provide immediate consistency.

**Prefer private connectivity**

Reduce unnecessary exposure of database endpoints.

**Use Cloud SQL Auth Proxy or connectors**

Use supported secure connectivity mechanisms.

**Implement connection pooling**

Avoid opening excessive database connections.

**Monitor resource utilization**

Track CPU, memory, storage, and connections.

**Optimize SQL queries**

Use indexes, query analysis, and appropriate schema design.

**Store credentials securely**

Avoid embedding database credentials in source code or container images.

**Test database recovery**

Regularly verify that backups can be restored successfully.

**Plan maintenance and upgrades**

Test changes before applying them to production.

**Review database costs**

Monitor instance compute, storage, backup, network, and licensing costs.

# 🗁 Practical Lab: Create and Connect to Cloud SQL PostgreSQL

In this lab, you will create a Cloud SQL PostgreSQL instance, create a database and user, connect through the Cloud SQL Auth Proxy, and execute basic SQL queries.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Cloud SQL Admin API enabled.
* Cloud SQL permissions.
* Cloud SQL Auth Proxy installed.
* PostgreSQL client installed.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable the Cloud SQL Admin API**

```bash
gcloud services enable sqladmin.googleapis.com
```

**Step 3: Create a PostgreSQL instance**

```bash
gcloud sql instances create hands-on-postgres \
  --database-version=POSTGRES_16 \
  --region=asia-south1 \
  --tier=db-custom-2-7680 \
  --storage-type=SSD \
  --storage-size=20GB \
  --storage-auto-increase
```

**Step 4: Create a database**

```bash
gcloud sql databases create application_db \
  --instance=hands-on-postgres
```

**Step 5: Create an application user**

```bash
gcloud sql users create app_user \
  --instance=hands-on-postgres \
  --password='REPLACE_WITH_A_SECURE_PASSWORD'
```

Use a securely managed password rather than keeping credentials in shell history or documentation.

**Step 6: Inspect the instance**

```bash
gcloud sql instances describe hands-on-postgres
```

**Step 7: Start Cloud SQL Auth Proxy**

Replace `YOUR_PROJECT_ID` with the actual project ID:

```bash
cloud-sql-proxy \
  YOUR_PROJECT_ID:asia-south1:hands-on-postgres
```

Keep the proxy process running.

**Step 8: Connect using PostgreSQL client**

In another terminal:

```bash
psql \
  "host=127.0.0.1 port=5432 dbname=application_db user=app_user"
```

Enter the database password when prompted.

**Step 9: Create a table**

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

**Step 10: Insert sample data**

```sql
INSERT INTO users (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');
```

**Step 11: Query the records**

```sql
SELECT id, name, email, created_at
FROM users
ORDER BY id;
```

**Step 12: Create an on-demand backup**

Exit the PostgreSQL client:

```sql
\q
```

Create a backup:

```bash
gcloud sql backups create \
  --instance=hands-on-postgres
```

**Step 13: Inspect backups**

```bash
gcloud sql backups list \
  --instance=hands-on-postgres
```

**Step 14: Clean up the lab**

Delete the instance after confirming that the data and backup are no longer required:

```bash
gcloud sql instances delete hands-on-postgres
```

**Expected Result**

You should have:

* Created a managed PostgreSQL instance.
* Created a database.
* Created a database user.
* Connected using Cloud SQL Auth Proxy.
* Created a table.
* Inserted and queried records.
* Created an on-demand backup.
* Removed the lab instance.

# 🗁 Troubleshooting Common Cloud SQL Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Instance creation fails | Invalid configuration or quota limits | Verify region, machine tier, quota, and API status |
| Connection refused | Proxy not running or incorrect port | Check proxy process and connection settings |
| Authentication failed | Incorrect database credentials | Verify database username and password |
| Proxy connection fails | Missing IAM permissions | Review Cloud SQL Client permissions |
| Application cannot connect | Incorrect host or connection configuration | Verify endpoint, port, database, and network |
| Private IP connection fails | VPC or private connectivity misconfiguration | Review network configuration and routes |
| Public IP connection fails | Authorized network restriction | Verify the client IP and authorized networks |
| Too many connections | Excessive application connections | Implement connection pooling and review limits |
| Storage exhausted | Database growth exceeds capacity | Increase capacity and review storage usage |
| High CPU utilization | Expensive queries or insufficient resources | Analyze queries and consider resizing |
| Read replica lag | Heavy replication workload or network conditions | Inspect replication metrics and workload |
| Backup creation fails | Configuration, quota, or permission issue | Review instance state and IAM permissions |
| Database upgrade fails | Unsupported version or incompatible configuration | Review upgrade requirements and test first |

# 🗁 Knowledge Check

1. What is Google Cloud SQL?
2. Which database engines does Cloud SQL support?
3. What is a Cloud SQL instance?
4. What is the difference between an instance and a database?
5. How do you create a Cloud SQL PostgreSQL instance?
6. What is the purpose of the Cloud SQL Auth Proxy?
7. Does the Cloud SQL Auth Proxy replace database authentication?
8. What is the difference between public IP and private IP connectivity?
9. What is a database user?
10. Why should applications avoid using administrative database accounts?
11. What are automated backups?
12. What is point-in-time recovery?
13. What is the purpose of high availability?
14. What is a read replica?
15. How does connection pooling help database applications?
16. What is IAM database authentication?
17. Which metrics should be monitored in Cloud SQL?
18. How does Cloud SQL differ from a self-managed database?

# 🗁 Official Documentation

* [Cloud SQL Documentation](https://cloud.google.com/sql/docs)
* [Cloud SQL Overview](https://cloud.google.com/sql/docs/introduction)
* [Create and Manage Instances](https://cloud.google.com/sql/docs/postgres/create-instance)
* [Cloud SQL for PostgreSQL](https://cloud.google.com/sql/docs/postgres)
* [Cloud SQL for MySQL](https://cloud.google.com/sql/docs/mysql)
* [Cloud SQL for SQL Server](https://cloud.google.com/sql/docs/sqlserver)
* [Cloud SQL Auth Proxy](https://cloud.google.com/sql/docs/postgres/sql-proxy)
* [Cloud SQL Networking](https://cloud.google.com/sql/docs/postgres/configure-private-ip)
* [Cloud SQL Backups](https://cloud.google.com/sql/docs/postgres/backup-recovery/backups)
* [Point-in-Time Recovery](https://cloud.google.com/sql/docs/postgres/backup-recovery/restore)
* [High Availability](https://cloud.google.com/sql/docs/postgres/high-availability)
* [Read Replicas](https://cloud.google.com/sql/docs/postgres/replication)
* [Cloud SQL Monitoring](https://cloud.google.com/sql/docs/postgres/monitor-instance)
* [Cloud SQL Pricing](https://cloud.google.com/sql/pricing)
