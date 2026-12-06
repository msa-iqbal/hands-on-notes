# Azure Database for PostgreSQL

Azure Database for PostgreSQL is a fully managed relational database service provided by Microsoft Azure. It runs the PostgreSQL database engine and allows developers to deploy, operate, scale, and secure PostgreSQL databases without managing the underlying database infrastructure.

Azure Database for PostgreSQL Flexible Server is the current deployment option and provides configurable compute, storage, networking, backups, and high availability.

It is commonly used for:

* Web applications and REST APIs.
* SaaS platforms.
* Enterprise applications.
* E-commerce systems.
* Microservices.
* Content management systems.
* Analytics and reporting applications.
* Applications built with Node.js, Python, Java, PHP, and .NET.

# 🗁 What Is Azure Database for PostgreSQL?

Azure Database for PostgreSQL Flexible Server is a Platform as a Service (PaaS) database offering.

Microsoft manages infrastructure-level responsibilities such as:

* Database server provisioning.
* Infrastructure maintenance.
* Operating system maintenance.
* Database engine updates.
* Automated backups.
* Infrastructure monitoring.
* High availability features.
* Managed service operations.

Developers and database administrators focus on:

* Database schema design.
* SQL queries.
* Indexing.
* PostgreSQL configuration.
* Access control.
* Application connectivity.
* Performance optimization.
* Backup and recovery requirements.

```mermaid
flowchart TD
    Application["Application / API"]
    Driver["PostgreSQL Driver"]
    Azure["Azure Database for PostgreSQL"]
    Engine["PostgreSQL Engine"]
    Storage["Managed Database Storage"]

    Application --> Driver
    Driver --> Azure
    Azure --> Engine
    Engine --> Storage
```

# 🗁 Flexible Server

Flexible Server provides configurable compute and storage resources for PostgreSQL workloads.

Important capabilities include:

* Burstable, General Purpose, and Memory Optimized compute tiers.
* Configurable storage.
* Storage auto-grow.
* Automated backups.
* Point-in-time restore.
* High availability options.
* Public and private networking.
* Microsoft Entra authentication.
* Read replicas.
* PostgreSQL extensions, subject to service support.

Flexible Server provides more control over maintenance windows, compute configuration, and networking than the earlier Single Server deployment model.

# 🗁 Azure PostgreSQL Architecture

An Azure Database for PostgreSQL Flexible Server deployment consists of a managed server resource with PostgreSQL databases hosted on it.

```mermaid
flowchart TD
    Subscription["Azure Subscription"]
    ResourceGroup["Resource Group"]
    Server["PostgreSQL Flexible Server"]
    Engine["PostgreSQL Database Engine"]
    DB1["Application Database"]
    DB2["Reporting Database"]
    DB3["Development Database"]
    Storage["Managed Storage"]

    Subscription --> ResourceGroup
    ResourceGroup --> Server
    Server --> Engine
    Engine --> DB1
    Engine --> DB2
    Engine --> DB3
    Engine --> Storage
```

A PostgreSQL server can host multiple databases.

Each database contains its own schemas, tables, views, functions, indexes, and other PostgreSQL objects.

# 🗁 Compute Tiers

Flexible Server provides three primary compute tiers.

| Tier | Characteristics | Typical workloads |
|---|---|---|
| Burstable | Cost-effective compute with variable CPU capacity | Development and intermittent workloads |
| General Purpose | Balanced CPU and memory | Production web applications |
| Memory Optimized | Higher memory-to-CPU ratio | Memory-intensive workloads |

**Burstable**

Suitable for workloads that do not continuously require high CPU utilization.

Examples:

* Development environments.
* Small applications.
* Testing databases.
* Intermittent workloads.

**General Purpose**

Suitable for typical production database workloads.

Examples:

* Business applications.
* REST APIs.
* E-commerce systems.
* SaaS applications.

**Memory Optimized**

Suitable for workloads that require substantial memory capacity.

Examples:

* Large working sets.
* Memory-intensive queries.
* High-concurrency database workloads.
* Applications with substantial caching requirements.

# 🗁 Storage Configuration

Flexible Server provides configurable database storage.

Storage configuration includes:

* Storage capacity.
* Storage type.
* IOPS performance.
* Storage auto-grow.
* Backup storage configuration.

Storage capacity can generally be increased but not reduced after provisioning.

Storage auto-grow can automatically increase allocated storage when the server approaches its configured capacity, subject to service limits.

Monitor storage utilization to avoid database interruptions caused by insufficient capacity.

# 🗁 PostgreSQL Versions

Azure Database for PostgreSQL supports selected PostgreSQL major versions.

Version selection should consider:

* Application compatibility.
* Extension availability.
* Driver compatibility.
* PostgreSQL feature requirements.
* Upgrade strategy.
* Azure service support lifecycle.

Check the supported versions in the Azure Portal or current Azure documentation before deployment.

Example:

```bash
az postgres flexible-server create \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --location eastus \
  --admin-user pgadmin \
  --admin-password "Use-A-Strong-Unique-Password!" \
  --version 16
```

# 🗁 Creating a PostgreSQL Flexible Server

Azure CLI provides commands for provisioning and managing PostgreSQL Flexible Server.

**Step 1: Sign in to Azure**

```bash
az login
```

**Step 2: Select a subscription**

```bash
az account list --output table
```

```bash
az account set \
  --subscription "YOUR-SUBSCRIPTION-ID"
```

**Step 3: Create a resource group**

```bash
az group create \
  --name rg-postgresql \
  --location eastus
```

**Step 4: Create a PostgreSQL Flexible Server**

```bash
az postgres flexible-server create \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --location eastus \
  --admin-user pgadmin \
  --admin-password "Use-A-Strong-Unique-Password!" \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 16 \
  --public-access None
```

The server name must be globally unique. The selected SKU and PostgreSQL version must be available in the target region.

This example disables public access. Configure private networking or enable public access with specific firewall rules according to the intended connectivity model.

**Step 5: Inspect the server**

```bash
az postgres flexible-server show \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --output table
```

**Step 6: Retrieve the server hostname**

```bash
az postgres flexible-server show \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --query fullyQualifiedDomainName \
  --output tsv
```

# 🗁 Creating a Database

A PostgreSQL Flexible Server includes a default `postgres` database.

Create an application database:

```bash
az postgres flexible-server db create \
  --resource-group rg-postgresql \
  --server-name pg-practice-001 \
  --database-name ApplicationDB
```

List databases:

```bash
az postgres flexible-server db list \
  --resource-group rg-postgresql \
  --server-name pg-practice-001 \
  --output table
```

Database names should follow PostgreSQL naming conventions and application requirements.

# 🗁 Networking Options

Flexible Server supports two primary networking approaches.

**Public Access**

The server has a public endpoint. Connections are controlled through firewall rules.

**Private Access**

The server is deployed with private networking through Azure Virtual Network integration.

The networking approach is selected during server creation and has important migration implications.

```mermaid
flowchart TD
    Application["Application"]
    Choice{"Networking Model"}
    Public["Public Access"]
    Private["Private Access"]
    Firewall["Firewall Rules"]
    VNet["Azure Virtual Network"]
    PostgreSQL["PostgreSQL Flexible Server"]

    Application --> Choice
    Choice --> Public
    Choice --> Private
    Public --> Firewall
    Private --> VNet
    Firewall --> PostgreSQL
    VNet --> PostgreSQL
```

# 🗁 Configuring Public Access

Public access allows clients to connect through the server's public hostname.

Firewall rules control which client IP addresses are permitted.

Create a firewall rule:

```bash
az postgres flexible-server firewall-rule create \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --rule-name AllowDeveloperIP \
  --start-ip-address YOUR_PUBLIC_IP \
  --end-ip-address YOUR_PUBLIC_IP
```

Replace `YOUR_PUBLIC_IP` with the actual public IPv4 address of the client.

List firewall rules:

```bash
az postgres flexible-server firewall-rule list \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --output table
```

Delete a firewall rule:

```bash
az postgres flexible-server firewall-rule delete \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --rule-name AllowDeveloperIP
```

Avoid broad firewall rules that expose the database to unnecessary network sources.

# 🗁 Private Networking

Private networking allows applications to access PostgreSQL through an Azure Virtual Network.

Benefits include:

* Reduced public network exposure.
* Private IP-based connectivity.
* Network segmentation.
* Integration with private application infrastructure.
* Centralized network security controls.

A private networking architecture:

```mermaid
flowchart TD
    VNet["Azure Virtual Network"]
    AppSubnet["Application Subnet"]
    DBSubnet["Delegated PostgreSQL Subnet"]
    App["Application Service"]
    PostgreSQL["PostgreSQL Flexible Server"]
    DNS["Private DNS Zone"]

    VNet --> AppSubnet
    VNet --> DBSubnet
    AppSubnet --> App
    DBSubnet --> PostgreSQL
    DNS -.-> PostgreSQL
    App -->|Private connection| PostgreSQL
```

Private networking requires suitable subnet delegation, address planning, and DNS configuration.

For applications hosted outside the virtual network, configure an appropriate connectivity path such as VPN or ExpressRoute.

# 🗁 Connecting with psql

`psql` is the standard interactive PostgreSQL command-line client.

Install the PostgreSQL client tools on the local machine.

Connect to the server:

```bash
psql \
  "host=pg-practice-001.postgres.database.azure.com \
  port=5432 \
  dbname=postgres \
  user=pgadmin \
  sslmode=require"
```

Enter the administrator password when prompted.

For a specific application database:

```bash
psql \
  "host=pg-practice-001.postgres.database.azure.com \
  port=5432 \
  dbname=ApplicationDB \
  user=pgadmin \
  sslmode=require"
```

Azure Database for PostgreSQL requires encrypted connections. Use TLS-enabled client connections and validate certificates according to the client and deployment configuration.

# 🗁 PostgreSQL Client Commands

After connecting with `psql`, useful commands include:

| Command | Purpose |
|---|---|
| `\l` | List databases |
| `\c database_name` | Connect to a database |
| `\dt` | List tables |
| `\dn` | List schemas |
| `\du` | List roles |
| `\d table_name` | Describe a table |
| `\x` | Toggle expanded output |
| `\conninfo` | Show connection information |
| `\q` | Exit psql |

Example:

```sql
SELECT
    current_database(),
    current_user,
    version();
```

# 🗁 Creating Schemas and Tables

PostgreSQL supports schemas for organizing database objects.

Create a schema:

```sql
CREATE SCHEMA application;
```

Create a table:

```sql
CREATE TABLE application.users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert records:

```sql
INSERT INTO application.users (
    full_name,
    email
)
VALUES
    ('Muhammad Iqbal', 'iqbal@example.com'),
    ('Example Developer', 'developer@example.com');
```

Retrieve records:

```sql
SELECT
    id,
    full_name,
    email,
    is_active,
    created_at
FROM application.users;
```

Create an index:

```sql
CREATE INDEX idx_users_full_name
ON application.users (full_name);
```

# 🗁 PostgreSQL Extensions

PostgreSQL extensions add functionality to the database engine.

Common extensions include:

| Extension | Purpose |
|---|---|
| `pg_stat_statements` | Query execution statistics |
| `uuid-ossp` | UUID generation functions |
| `pg_trgm` | Trigram-based text similarity |
| `postgis` | Geographic and spatial data |
| `hstore` | Key-value data type |

Azure Database for PostgreSQL supports selected extensions.

Availability depends on the PostgreSQL version, server configuration, and managed service restrictions.

Enable an available extension:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Check installed extensions:

```sql
SELECT
    extname,
    extversion
FROM pg_extension
ORDER BY extname;
```

Before using an extension, verify that it is supported and that any required server parameters are configured.

# 🗁 Server Parameters

Flexible Server exposes configurable PostgreSQL server parameters.

Examples include:

* `max_connections`
* `shared_buffers`
* `work_mem`
* `maintenance_work_mem`
* `log_min_duration_statement`
* `statement_timeout`

Some parameters are managed or restricted by Azure.

Inspect a parameter:

```bash
az postgres flexible-server parameter show \
  --resource-group rg-postgresql \
  --server-name pg-practice-001 \
  --name statement_timeout
```

Update a parameter:

```bash
az postgres flexible-server parameter set \
  --resource-group rg-postgresql \
  --server-name pg-practice-001 \
  --name statement_timeout \
  --value 60000
```

The value is expressed in milliseconds for `statement_timeout`.

Some parameter changes require a server restart. Check the parameter metadata and Azure documentation before applying configuration changes.

# 🗁 Authentication and Authorization

PostgreSQL separates authentication from authorization.

**Authentication**

Determines whether a client is allowed to connect as a particular database identity.

**Authorization**

Determines which database objects and operations that identity can access.

Flexible Server supports PostgreSQL password authentication and Microsoft Entra authentication.

# 🗁 PostgreSQL Roles

Roles represent database identities and permission groups.

Create a role:

```sql
CREATE ROLE app_user
WITH LOGIN
PASSWORD 'Use-A-Strong-Password!';
```

Grant database connection access:

```sql
GRANT CONNECT
ON DATABASE ApplicationDB
TO app_user;
```

Grant schema access:

```sql
GRANT USAGE
ON SCHEMA application
TO app_user;
```

Grant table permissions:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA application
TO app_user;
```

Grant sequence permissions:

```sql
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA application
TO app_user;
```

Default privileges can be configured for future objects:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA application
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES
TO app_user;
```

Use separate roles for application access, database administration, and reporting.

# 🗁 Microsoft Entra Authentication

Microsoft Entra authentication allows supported identities to authenticate to PostgreSQL without relying exclusively on PostgreSQL passwords.

It can be used with:

* Microsoft Entra users.
* Microsoft Entra groups.
* Service principals.
* Managed identities.

The server must be configured for Microsoft Entra authentication, and the identity must be assigned the necessary database permissions.

Example Azure CLI configuration:

```bash
az postgres flexible-server microsoft-entra-admin create \
  --resource-group rg-postgresql \
  --server-name pg-practice-001 \
  --object-id YOUR_ENTRA_OBJECT_ID \
  --principal-name "Database Administrators" \
  --principal-type Group
```

Create a PostgreSQL role for an authorized Entra identity or group using the supported PostgreSQL authentication workflow.

Example:

```sql
SELECT *
FROM pgaadauth_create_principal(
    'application-managed-identity',
    false,
    false
);
```

The Entra authentication integration and database role setup must follow the current Azure PostgreSQL authentication requirements.

# 🗁 Automated Backups

Flexible Server provides automated backups to support database recovery.

The service manages backup operations without requiring administrators to schedule ordinary full backup jobs manually.

Backup capabilities include:

* Automated backups.
* Transaction log backups.
* Point-in-time restore.
* Configurable backup retention.
* Backup redundancy options.

Backup retention can generally be configured between 7 and 35 days.

Backup redundancy choices include supported locally redundant, zone-redundant, and geo-redundant configurations. Availability depends on region and server configuration.

# 🗁 Backup Retention Configuration

Inspect the server configuration:

```bash
az postgres flexible-server show \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --query backup
```

Update backup retention:

```bash
az postgres flexible-server update \
  --resource-group rg-postgresql \
  --name pg-practice-001 \
  --backup-retention 14
```

The example configures a 14-day retention period.

Backup redundancy is an important deployment decision and should be evaluated against regional recovery requirements.

# 🗁 Point-in-Time Restore

Point-in-time restore creates a new PostgreSQL server using an earlier recoverable state within the backup retention window.

Common use cases include:

* Accidental table deletion.
* Incorrect bulk updates.
* Application deployment errors.
* Data corruption caused by application logic.
* Recovery after an operational incident.

Example:

```bash
az postgres flexible-server restore \
  --resource-group rg-postgresql \
  --name pg-practice-restored \
  --source-server pg-practice-001 \
  --restore-time "2026-11-30T10:00:00Z"
```

The restore creates a separate server. The requested restore time must be within the available recovery window.

Validate the restored database before redirecting production applications to it.

# 🗁 High Availability

Flexible Server provides high availability options using primary and standby server infrastructure.

The standby helps support recovery when the primary instance experiences an eligible failure.

Depending on region and configuration, high availability can use:

* Same-zone deployment.
* Zone-redundant deployment.

```mermaid
flowchart TD
    Application["Application"]
    Endpoint["Database Endpoint"]
    Primary["Primary PostgreSQL Server"]
    Standby["Standby PostgreSQL Server"]
    Storage["Database Storage"]

    Application --> Endpoint
    Endpoint --> Primary
    Primary <-->|Replication| Standby
    Primary --> Storage
    Standby -.->|Failover support| Endpoint
```

High availability is designed to reduce downtime during eligible infrastructure failures.

It does not replace backups or disaster recovery planning.

# 🗁 Zone-Redundant High Availability

Zone-redundant high availability places primary and standby infrastructure in different availability zones where supported.

Benefits include:

* Protection against certain zone-level failures.
* Automated failover support.
* Reduced recovery time for eligible infrastructure incidents.

Same-zone high availability provides a standby within the same availability zone and offers a different failure protection scope.

The appropriate mode depends on application availability requirements and regional support.

# 🗁 Read Replicas

Flexible Server supports read replicas for eligible configurations.

A read replica receives replicated changes from a primary server and can serve read-only workloads.

Common use cases:

* Reporting.
* Analytics.
* Read-heavy APIs.
* Separating read workloads from transactional traffic.

```mermaid
flowchart TD
    Application["Application"]
    Primary["Primary PostgreSQL"]
    Replica1["Read Replica - Region A"]
    Replica2["Read Replica - Region B"]
    Write["Write Operations"]
    Read["Read Operations"]

    Application --> Write
    Application --> Read
    Write --> Primary
    Primary -->|Replication| Replica1
    Primary -->|Replication| Replica2
    Read --> Replica1
    Read --> Replica2
```

Replication is asynchronous, so read replicas may return data that is slightly behind the primary.

Applications must account for replication lag and avoid sending consistency-sensitive reads to replicas when the latest write must be immediately visible.

# 🗁 Performance Optimization

PostgreSQL performance depends on query design, indexing, configuration, and workload characteristics.

Important optimization areas include:

**Query Optimization**

* Avoid unnecessary columns.
* Filter records efficiently.
* Avoid unnecessary subqueries.
* Review execution plans.
* Use parameterized queries.
* Avoid excessive database round trips.

**Index Optimization**

* Create indexes for common query conditions.
* Use composite indexes where appropriate.
* Avoid unnecessary indexes.
* Monitor index usage.
* Consider partial indexes for selective queries.

**Resource Optimization**

* Monitor CPU utilization.
* Monitor memory pressure.
* Monitor storage and I/O.
* Review connection counts.
* Evaluate compute sizing.

# 🗁 Query Execution Plans

PostgreSQL provides `EXPLAIN` and `EXPLAIN ANALYZE` for understanding query execution.

Example:

```sql
EXPLAIN
SELECT *
FROM application.users
WHERE email = 'iqbal@example.com';
```

Analyze actual execution:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM application.users
WHERE email = 'iqbal@example.com';
```

Important execution plan information includes:

* Sequential scans.
* Index scans.
* Join strategies.
* Estimated rows.
* Actual rows.
* Execution time.
* Buffer reads and hits.

`EXPLAIN ANALYZE` executes the query. Use particular care when analyzing statements that modify data.

# 🗁 Monitoring PostgreSQL

Azure Monitor provides metrics and diagnostic capabilities for Flexible Server.

Useful monitoring areas include:

* CPU percentage.
* Memory percentage.
* Storage utilization.
* IOPS.
* Network traffic.
* Active connections.
* Transaction throughput.
* Deadlocks.
* Replication lag.
* Backup status.

PostgreSQL also provides internal monitoring views.

Example:

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    query_start,
    query
FROM pg_stat_activity
WHERE state IS DISTINCT FROM 'idle';
```

Inspect database sizes:

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS database_size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

Inspect table statistics:

```sql
SELECT
    schemaname,
    relname,
    seq_scan,
    idx_scan,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

# 🗁 Logging and Diagnostics

Flexible Server provides server logs and diagnostic settings.

Logging helps investigate:

* Slow queries.
* Authentication failures.
* Connection problems.
* Database errors.
* Configuration issues.
* Unexpected application behavior.

A useful PostgreSQL setting is:

```text
log_min_duration_statement = 1000
```

This logs statements that take at least 1000 milliseconds, subject to the supported server configuration.

Use Azure diagnostic settings to route supported logs and metrics to destinations such as Log Analytics.

Avoid collecting excessive sensitive query data in environments with strict privacy requirements.

# 🗁 Node.js Integration

Node.js applications can connect to Azure Database for PostgreSQL using the `pg` package.

Install the dependency:

```bash
npm install pg dotenv
```

Configure environment variables:

```env
DATABASE_HOST=pg-practice-001.postgres.database.azure.com
DATABASE_PORT=5432
DATABASE_NAME=ApplicationDB
DATABASE_USER=pgadmin
DATABASE_PASSWORD=YOUR_DATABASE_PASSWORD
```

Create a PostgreSQL connection pool:

```javascript
require("dotenv").config();

const { Pool } = require("pg");

const pool = new Pool({
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT || 5432),
    database: process.env.DATABASE_NAME,
    user: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    ssl: {
        rejectUnauthorized: true
    },
    max: 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});

module.exports = pool;
```

The example assumes the runtime trusts the certificate chain presented by the server. Configure the appropriate CA trust when required by your environment.

Create a query module:

```javascript
const pool = require("./database");

async function getUsers() {
    const result = await pool.query(`
        SELECT
            id,
            full_name,
            email
        FROM application.users
        ORDER BY id DESC
    `);

    return result.rows;
}

module.exports = {
    getUsers
};
```

Use parameterized queries for user-provided values:

```javascript
async function getUserByEmail(email) {
    const result = await pool.query(
        `
        SELECT
            id,
            full_name,
            email
        FROM application.users
        WHERE email = $1
        `,
        [email]
    );

    return result.rows[0] ?? null;
}
```

Close the pool during application shutdown:

```javascript
const pool = require("./database");

async function shutdown() {
    await pool.end();
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

For production applications, prefer Microsoft Entra authentication and managed identities where supported. Keep credentials outside source control and use a secure configuration provider.

# 🗁 Database Migration

Database migration moves data and database objects from an existing PostgreSQL deployment to Azure Database for PostgreSQL.

Typical migration sources include:

* On-premises PostgreSQL.
* PostgreSQL on virtual machines.
* PostgreSQL hosted by another cloud provider.
* Self-managed PostgreSQL clusters.

Migration approaches depend on database size, downtime tolerance, extensions, version compatibility, and network connectivity.

A typical migration process:

```mermaid
flowchart TD
    Source["Source PostgreSQL"]
    Assessment["Assessment"]
    Schema["Schema and Extension Validation"]
    Migration["Data Migration"]
    Validation["Data Validation"]
    Cutover["Application Cutover"]
    Target["Azure PostgreSQL Flexible Server"]

    Source --> Assessment
    Assessment --> Schema
    Schema --> Migration
    Migration --> Target
    Target --> Validation
    Validation --> Cutover
```

Before migration:

* Check PostgreSQL version compatibility.
* Review unsupported extensions.
* Validate roles and permissions.
* Estimate database size.
* Measure network throughput.
* Plan downtime or replication.
* Test application compatibility.

Azure Database Migration Service and other supported migration tools can help with eligible migration scenarios.

# 🗁 Security Best Practices

Recommended security practices include:

* Prefer private networking for production database connectivity.
* Restrict public firewall rules.
* Use Microsoft Entra authentication where appropriate.
* Apply least-privilege database roles.
* Require encrypted connections.
* Protect database credentials.
* Enable monitoring and diagnostic logging.
* Review extension permissions.
* Configure backup retention according to business requirements.
* Test restore procedures.
* Keep application dependencies updated.
* Separate application and administrative database identities.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Connection timeout | Firewall or network restriction | Check firewall rules, routing, and DNS |
| Password authentication failed | Incorrect credentials or username | Verify login details and role configuration |
| SSL connection error | TLS or certificate configuration | Check SSL mode and trusted CA certificates |
| Database does not exist | Incorrect database name | Inspect available databases |
| Permission denied | Missing role privileges | Review schema, table, and sequence grants |
| High CPU utilization | Expensive queries or insufficient compute | Inspect execution plans and CPU metrics |
| Storage capacity exhausted | Database growth or insufficient allocation | Review storage metrics and auto-grow |
| Slow queries | Missing indexes or inefficient SQL | Use EXPLAIN ANALYZE |
| Too many connections | Excessive application connections | Use connection pooling and review limits |
| Replication lag | High write activity or replication delay | Inspect replica metrics |
| Extension creation fails | Unsupported extension or missing privilege | Verify Azure extension support and permissions |
| Restore operation fails | Invalid restore time or recovery configuration | Check backup retention and restore parameters |

# 🗁 Practical Lab

**Objective:** Deploy Azure Database for PostgreSQL Flexible Server, configure connectivity, create a database, and connect using `psql` and Node.js.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-postgresql-practice \
  --location eastus
```

**Step 2: Create a PostgreSQL Flexible Server**

For this lab, use a public endpoint with an explicitly allowed client IP.

```bash
az postgres flexible-server create \
  --resource-group rg-postgresql-practice \
  --name pg-lab-practice-001 \
  --location eastus \
  --admin-user pgadmin \
  --admin-password "Use-A-Strong-Unique-Password!" \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 16 \
  --public-access YOUR_PUBLIC_IP
```

Replace the example server name and IP address with values appropriate for your environment.

**Step 3: Create a database**

```bash
az postgres flexible-server db create \
  --resource-group rg-postgresql-practice \
  --server-name pg-lab-practice-001 \
  --database-name PracticeDB
```

**Step 4: Retrieve the hostname**

```bash
az postgres flexible-server show \
  --resource-group rg-postgresql-practice \
  --name pg-lab-practice-001 \
  --query fullyQualifiedDomainName \
  --output tsv
```

**Step 5: Connect using psql**

```bash
psql \
  "host=pg-lab-practice-001.postgres.database.azure.com \
  port=5432 \
  dbname=PracticeDB \
  user=pgadmin \
  sslmode=require"
```

**Step 6: Create a schema**

```sql
CREATE SCHEMA practice;
```

**Step 7: Create a table**

```sql
CREATE TABLE practice.products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Step 8: Insert sample records**

```sql
INSERT INTO practice.products (
    product_name,
    price
)
VALUES
    ('Keyboard', 45.00),
    ('Mouse', 25.00),
    ('Monitor', 220.00);
```

**Step 9: Retrieve records**

```sql
SELECT *
FROM practice.products
ORDER BY id;
```

**Step 10: Create an index**

```sql
CREATE INDEX idx_products_product_name
ON practice.products (product_name);
```

**Step 11: Analyze query execution**

```sql
EXPLAIN ANALYZE
SELECT *
FROM practice.products
WHERE product_name = 'Keyboard';
```

**Step 12: Inspect server configuration**

```bash
az postgres flexible-server show \
  --resource-group rg-postgresql-practice \
  --name pg-lab-practice-001 \
  --output json
```

**Step 13: Clean up**

```bash
az group delete \
  --name rg-postgresql-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure Database for PostgreSQL?
2. Why is Flexible Server considered a PaaS service?
3. What are the three primary compute tiers?
4. What is the difference between public and private networking?
5. Why are firewall rules important?
6. What is the purpose of the `psql` utility?
7. What is a PostgreSQL schema?
8. What is the difference between authentication and authorization?
9. How do PostgreSQL roles control database permissions?
10. What is Microsoft Entra authentication?
11. What are PostgreSQL extensions?
12. What is the purpose of automated backups?
13. What is point-in-time restore?
14. How does high availability work in Flexible Server?
15. What is the difference between same-zone and zone-redundant high availability?
16. What is a PostgreSQL read replica?
17. Why can read replicas return slightly outdated data?
18. How does `EXPLAIN ANALYZE` help optimize SQL queries?
19. Why is connection pooling important in Node.js applications?
20. What should be evaluated before migrating an existing PostgreSQL database to Azure?

# 🗁 Official Documentation

* [Azure Database for PostgreSQL](https://learn.microsoft.com/azure/postgresql/)
* [Create a Flexible Server](https://learn.microsoft.com/azure/postgresql/flexible-server/quickstart-create-server-portal)
* [Azure CLI Flexible Server Reference](https://learn.microsoft.com/cli/azure/postgres/flexible-server)
* [Networking Overview](https://learn.microsoft.com/azure/postgresql/networking/networking-overview)
* [Configure Firewall Rules](https://learn.microsoft.com/azure/postgresql/flexible-server/how-to-manage-firewall-cli)
* [Private Networking](https://learn.microsoft.com/azure/postgresql/flexible-server/how-to-manage-virtual-network-cli)
* [Microsoft Entra Authentication](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-azure-ad-authentication)
* [Automated Backups](https://learn.microsoft.com/azure/postgresql/backup-restore/concepts-backup-restore)
* [Point-in-Time Restore](https://learn.microsoft.com/azure/postgresql/backup-restore/how-to-restore-server-portal)
* [High Availability](https://learn.microsoft.com/azure/postgresql/high-availability/overview)
* [Read Replicas](https://learn.microsoft.com/azure/postgresql/read-replica/concepts-read-replicas)
* [PostgreSQL Server Parameters](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-server-parameters)
* [Monitoring and Metrics](https://learn.microsoft.com/azure/postgresql/monitor/concepts-monitoring)
* [PostgreSQL Extensions](https://learn.microsoft.com/azure/postgresql/extensions/concepts-extensions)
