# Azure Database for MySQL

Azure Database for MySQL is a fully managed relational database service provided by Microsoft Azure. It runs the MySQL database engine and allows applications to store, retrieve, and manage relational data without requiring administrators to maintain the underlying database infrastructure.

Azure Database for MySQL Flexible Server is the current deployment option. It provides configurable compute, storage, networking, backups, high availability, and database administration capabilities.

It is commonly used for:

* Web applications.
* E-commerce platforms.
* Content management systems.
* SaaS applications.
* REST APIs.
* Business applications.
* WordPress hosting.
* Applications built with Node.js, PHP, Python, Java, and .NET.

# 🗁 What Is Azure Database for MySQL?

Azure Database for MySQL Flexible Server is a Platform as a Service (PaaS) offering.

Microsoft manages the database infrastructure and supported service operations, while developers and database administrators manage application data, schemas, queries, access permissions, and database performance.

Responsibilities managed by Azure include:

* Database server provisioning.
* Infrastructure maintenance.
* Operating system maintenance.
* Database engine maintenance.
* Automated backups.
* Infrastructure monitoring.
* High availability infrastructure.
* Managed service operations.

Application and database responsibilities include:

* Schema design.
* SQL queries.
* Index optimization.
* User and role management.
* Application connectivity.
* Query performance.
* Data retention requirements.
* Recovery planning.

```mermaid
flowchart TD
    Application["Application"]
    Driver["MySQL Driver"]
    Azure["Azure Database for MySQL"]
    Engine["MySQL Database Engine"]
    Storage["Managed Database Storage"]

    Application --> Driver
    Driver --> Azure
    Azure --> Engine
    Engine --> Storage
```

# 🗁 Flexible Server

Flexible Server is the recommended deployment model for Azure Database for MySQL.

It provides configurable database resources and operational controls.

Important capabilities include:

* Burstable, General Purpose, and Memory Optimized compute tiers.
* Configurable storage.
* Storage auto-grow.
* Automated backups.
* Point-in-time restore.
* High availability options.
* Private networking.
* Public networking with firewall rules.
* Microsoft Entra authentication.
* Read replicas.
* Configurable server parameters.
* Supported MySQL plugins and features.

# 🗁 Azure MySQL Architecture

An Azure Database for MySQL Flexible Server is an Azure resource that hosts MySQL databases.

```mermaid
flowchart TD
    Subscription["Azure Subscription"]
    ResourceGroup["Resource Group"]
    Server["MySQL Flexible Server"]
    Engine["MySQL Database Engine"]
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

A server can host multiple databases.

Each database contains its own tables, views, indexes, stored procedures, triggers, and other database objects.

# 🗁 Compute Tiers

Flexible Server provides three primary compute tiers.

| Tier | Characteristics | Typical workloads |
|---|---|---|
| Burstable | Cost-effective compute for variable workloads | Development and intermittent applications |
| General Purpose | Balanced CPU and memory | Production web applications |
| Memory Optimized | Higher memory-to-CPU ratio | Memory-intensive database workloads |

**Burstable**

Suitable for workloads that do not continuously require high CPU utilization.

Examples:

* Development environments.
* Testing databases.
* Small applications.
* Intermittent workloads.

**General Purpose**

Suitable for typical production workloads.

Examples:

* Business applications.
* E-commerce systems.
* SaaS platforms.
* Application databases.

**Memory Optimized**

Suitable for workloads that require substantial memory capacity.

Examples:

* Large working sets.
* Memory-intensive queries.
* High-concurrency applications.
* Workloads requiring substantial database caching.

# 🗁 Storage Configuration

Flexible Server provides configurable storage for MySQL database workloads.

Important storage settings include:

* Allocated storage capacity.
* Storage performance.
* IOPS.
* Storage auto-grow.
* Backup storage configuration.

Storage auto-grow can increase allocated storage when the server approaches its configured capacity, subject to service limits.

Monitor storage utilization to prevent interruptions caused by insufficient capacity.

# 🗁 MySQL Versions

Azure Database for MySQL supports selected MySQL versions.

Version selection should consider:

* Application compatibility.
* SQL feature requirements.
* Driver compatibility.
* Plugin availability.
* Migration requirements.
* MySQL support lifecycle.

Verify the currently supported versions in the Azure Portal or Microsoft documentation before deploying a server.

# 🗁 Creating a MySQL Flexible Server

Azure CLI provides commands for creating and managing MySQL Flexible Server resources.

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
  --name rg-mysql \
  --location eastus
```

**Step 4: Create a MySQL Flexible Server**

```bash
az mysql flexible-server create \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --location eastus \
  --admin-user mysqladmin \
  --admin-password "Use-A-Strong-Unique-Password!" \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 8.0.21 \
  --public-access None
```

The server name must be globally unique. The SKU and MySQL version must be available in the selected region.

This example disables public access. Configure private networking or enable public access with specific firewall rules according to the deployment requirements.

**Step 5: Inspect the server**

```bash
az mysql flexible-server show \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --output table
```

**Step 6: Retrieve the server hostname**

```bash
az mysql flexible-server show \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --query fullyQualifiedDomainName \
  --output tsv
```

# 🗁 Creating a Database

Create an application database:

```bash
az mysql flexible-server db create \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --database-name ApplicationDB
```

List databases:

```bash
az mysql flexible-server db list \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --output table
```

A database provides a logical namespace for application tables and other database objects.

# 🗁 Networking Options

Flexible Server supports public and private networking configurations.

**Public Access**

The server exposes a public endpoint. Firewall rules determine which client IP addresses can connect.

**Private Access**

The server uses private networking through an Azure Virtual Network.

```mermaid
flowchart TD
    Application["Application"]
    Choice{"Networking Model"}
    Public["Public Access"]
    Private["Private Access"]
    Firewall["Firewall Rules"]
    VNet["Azure Virtual Network"]
    MySQL["MySQL Flexible Server"]

    Application --> Choice
    Choice --> Public
    Choice --> Private
    Public --> Firewall
    Private --> VNet
    Firewall --> MySQL
    VNet --> MySQL
```

The networking model is an important deployment decision. Review the server's networking configuration before creating production resources.

# 🗁 Configuring Public Access

Public access allows clients to connect through the server's public hostname.

Firewall rules restrict access to approved IP addresses.

Create a firewall rule:

```bash
az mysql flexible-server firewall-rule create \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --rule-name AllowDeveloperIP \
  --start-ip-address YOUR_PUBLIC_IP \
  --end-ip-address YOUR_PUBLIC_IP
```

Replace `YOUR_PUBLIC_IP` with the actual public IPv4 address of the client.

List firewall rules:

```bash
az mysql flexible-server firewall-rule list \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --output table
```

Delete a firewall rule:

```bash
az mysql flexible-server firewall-rule delete \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --rule-name AllowDeveloperIP
```

Avoid broad firewall rules that expose the database to unnecessary network sources.

# 🗁 Private Networking

Private networking allows applications to connect to MySQL through an Azure Virtual Network.

Benefits include:

* Reduced public network exposure.
* Private IP-based connectivity.
* Network segmentation.
* Integration with private application infrastructure.
* Centralized network security controls.

A typical architecture:

```mermaid
flowchart TD
    VNet["Azure Virtual Network"]
    AppSubnet["Application Subnet"]
    DBSubnet["Delegated MySQL Subnet"]
    App["Application Service"]
    MySQL["MySQL Flexible Server"]
    DNS["Private DNS Zone"]

    VNet --> AppSubnet
    VNet --> DBSubnet
    AppSubnet --> App
    DBSubnet --> MySQL
    DNS -.-> MySQL
    App -->|Private connection| MySQL
```

Private networking requires appropriate subnet delegation, address planning, and DNS configuration.

Applications outside the virtual network require a suitable connectivity path, such as VPN or ExpressRoute.

# 🗁 Connecting with MySQL Client

The MySQL command-line client can connect to Azure Database for MySQL.

Install the MySQL client tools on the local machine.

Connect to the server:

```bash
mysql \
  --host=mysql-practice-001.mysql.database.azure.com \
  --port=3306 \
  --user=mysqladmin \
  --password \
  --ssl-mode=REQUIRED
```

Enter the administrator password when prompted.

Select the application database:

```sql
USE ApplicationDB;
```

Verify the connection:

```sql
SELECT
    DATABASE(),
    CURRENT_USER(),
    VERSION();
```

Azure Database for MySQL requires encrypted connections. Use TLS-enabled clients and validate certificates according to the client and deployment configuration.

# 🗁 MySQL Client Commands

Useful MySQL command-line operations include:

| Command | Purpose |
|---|---|
| `SHOW DATABASES;` | List databases |
| `USE database_name;` | Select a database |
| `SHOW TABLES;` | List tables |
| `DESCRIBE table_name;` | Describe a table |
| `SHOW CREATE TABLE table_name;` | Display table definition |
| `SHOW PROCESSLIST;` | Inspect active connections and queries |
| `SELECT VERSION();` | Display MySQL version |
| `EXIT;` | Exit the client |

Example:

```sql
SHOW DATABASES;

USE ApplicationDB;

SHOW TABLES;
```

# 🗁 Creating Tables

MySQL supports relational tables with columns, constraints, indexes, and relationships.

Create a schema and table:

```sql
CREATE DATABASE IF NOT EXISTS ApplicationDB;

USE ApplicationDB;

CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert records:

```sql
INSERT INTO users (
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
FROM users;
```

Create an index:

```sql
CREATE INDEX idx_users_full_name
ON users (full_name);
```

# 🗁 Database Users and Privileges

MySQL uses accounts and privileges to control database access.

Create an application account:

```sql
CREATE USER 'app_user'@'%'
IDENTIFIED BY 'Use-A-Strong-Unique-Password!';
```

Grant database privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ApplicationDB.*
TO 'app_user'@'%';
```

Inspect grants:

```sql
SHOW GRANTS FOR 'app_user'@'%';
```

Revoke privileges:

```sql
REVOKE DELETE
ON ApplicationDB.*
FROM 'app_user'@'%';
```

The host component of a MySQL account determines which client hosts can authenticate using that account. Use the narrowest appropriate host scope and follow the managed service's account restrictions.

Avoid granting administrative privileges to application accounts.

# 🗁 Microsoft Entra Authentication

Azure Database for MySQL Flexible Server supports Microsoft Entra authentication.

It allows supported identities to authenticate without relying exclusively on native MySQL passwords.

Supported identity scenarios include:

* Microsoft Entra users.
* Microsoft Entra groups.
* Service principals.
* Managed identities.

The server must be configured with a Microsoft Entra administrator, and the identity must be provisioned and granted the required database permissions.

Example Azure CLI configuration:

```bash
az mysql flexible-server microsoft-entra-admin create \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --object-id YOUR_ENTRA_OBJECT_ID \
  --principal-name "Database Administrators" \
  --principal-type Group
```

The exact identity provisioning and connection workflow depends on the identity type and current service requirements.

# 🗁 Server Parameters

Flexible Server provides configurable MySQL server parameters.

Examples include:

* `max_connections`
* `wait_timeout`
* `interactive_timeout`
* `slow_query_log`
* `long_query_time`
* `innodb_buffer_pool_size`

Some parameters are managed or restricted by Azure.

Inspect a parameter:

```bash
az mysql flexible-server parameter show \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --name slow_query_log
```

Update a parameter:

```bash
az mysql flexible-server parameter set \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --name slow_query_log \
  --value ON
```

Some changes take effect immediately, while others require a server restart.

Review the parameter metadata before applying configuration changes.

# 🗁 Automated Backups

Flexible Server provides automated backups for database recovery.

Backup capabilities include:

* Automated backups.
* Transaction log backups.
* Point-in-time restore.
* Configurable backup retention.
* Backup redundancy options.

Backup retention can generally be configured between 1 and 35 days.

Backup redundancy options depend on region and server configuration.

# 🗁 Backup Retention Configuration

Inspect backup settings:

```bash
az mysql flexible-server show \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --query backup
```

Update backup retention:

```bash
az mysql flexible-server update \
  --resource-group rg-mysql \
  --name mysql-practice-001 \
  --backup-retention 14
```

The example configures a 14-day backup retention period.

Choose retention and redundancy settings according to business recovery requirements.

# 🗁 Point-in-Time Restore

Point-in-time restore creates a new MySQL Flexible Server using an earlier recoverable state within the backup retention window.

Common use cases include:

* Accidental table deletion.
* Incorrect bulk updates.
* Application deployment errors.
* Data corruption.
* Operational recovery.

Example:

```bash
az mysql flexible-server restore \
  --resource-group rg-mysql \
  --name mysql-practice-restored \
  --source-server mysql-practice-001 \
  --restore-time "2026-11-30T10:00:00Z"
```

The restore operation creates a separate server.

The requested restore time must be within the available recovery window.

Validate the restored database before redirecting production applications.

# 🗁 High Availability

Flexible Server provides high availability options using primary and standby infrastructure.

The standby server helps support recovery when the primary instance experiences an eligible failure.

Depending on regional availability and configuration, high availability can use:

* Same-zone deployment.
* Zone-redundant deployment.

```mermaid
flowchart TD
    Application["Application"]
    Endpoint["Database Endpoint"]
    Primary["Primary MySQL Server"]
    Standby["Standby MySQL Server"]
    Storage["Database Storage"]

    Application --> Endpoint
    Endpoint --> Primary
    Primary <-->|Replication| Standby
    Primary --> Storage
    Standby -.->|Failover support| Endpoint
```

High availability reduces downtime during eligible infrastructure failures.

It does not replace backups or disaster recovery planning.

# 🗁 Zone-Redundant High Availability

Zone-redundant high availability places primary and standby infrastructure in different availability zones where supported.

Benefits include:

* Protection against certain zone-level failures.
* Automated failover support.
* Improved infrastructure resilience.

Same-zone high availability places primary and standby infrastructure in the same availability zone and protects against a different set of failures.

Select the configuration according to application availability requirements and regional support.

# 🗁 Read Replicas

Flexible Server supports read replicas for eligible configurations.

A read replica receives replicated changes from a primary server and can serve read-only workloads.

Common use cases include:

* Reporting.
* Analytics.
* Read-heavy APIs.
* Separating read workloads from transactional traffic.

```mermaid
flowchart TD
    Application["Application"]
    Primary["Primary MySQL Server"]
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

Replication is asynchronous, so replicas may return data that is slightly behind the primary.

Applications should account for replication lag and direct consistency-sensitive reads to the primary when necessary.

# 🗁 Performance Optimization

MySQL performance depends on query design, indexing, database configuration, and workload characteristics.

Important optimization areas include:

**Query Optimization**

* Avoid unnecessary columns.
* Filter records efficiently.
* Use suitable joins.
* Review execution plans.
* Use parameterized queries.
* Reduce unnecessary database round trips.

**Index Optimization**

* Create indexes for common query conditions.
* Use composite indexes where appropriate.
* Avoid excessive indexes.
* Monitor index usage.
* Consider covering indexes for frequently executed queries.

**Resource Optimization**

* Monitor CPU utilization.
* Monitor memory utilization.
* Monitor storage and I/O.
* Review active connections.
* Evaluate compute sizing.

# 🗁 Query Execution Plans

MySQL provides `EXPLAIN` for understanding query execution.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'iqbal@example.com';
```

For supported MySQL versions, `EXPLAIN ANALYZE` executes the statement and reports actual execution information:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'iqbal@example.com';
```

Important execution plan information includes:

* Table access methods.
* Index usage.
* Join strategies.
* Estimated rows.
* Actual execution timing.
* Iterator operations.

`EXPLAIN ANALYZE` executes the query. Use care when analyzing statements that modify data.

# 🗁 Slow Query Log

The slow query log records statements that exceed a configured execution-time threshold.

Enable slow query logging:

```bash
az mysql flexible-server parameter set \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --name slow_query_log \
  --value ON
```

Configure the threshold:

```bash
az mysql flexible-server parameter set \
  --resource-group rg-mysql \
  --server-name mysql-practice-001 \
  --name long_query_time \
  --value 2
```

The example uses a two-second threshold.

Review the available log retrieval and diagnostic options for the server.

# 🗁 Monitoring MySQL

Azure Monitor provides metrics and monitoring capabilities for Flexible Server.

Important monitoring areas include:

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

MySQL also provides internal status information.

Inspect active connections:

```sql
SHOW PROCESSLIST;
```

Inspect server status:

```sql
SHOW GLOBAL STATUS;
```

Inspect database sizes:

```sql
SELECT
    table_schema,
    ROUND(
        SUM(data_length + index_length) / 1024 / 1024,
        2
    ) AS size_mb
FROM information_schema.tables
GROUP BY table_schema
ORDER BY size_mb DESC;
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

Azure diagnostic settings can route supported logs and metrics to destinations such as Log Analytics.

Avoid collecting excessive sensitive query data in environments with strict privacy requirements.

# 🗁 Node.js Integration

Node.js applications can connect to Azure Database for MySQL using the `mysql2` package.

Install dependencies:

```bash
npm install mysql2 dotenv
```

Configure environment variables:

```env
DATABASE_HOST=mysql-practice-001.mysql.database.azure.com
DATABASE_PORT=3306
DATABASE_NAME=ApplicationDB
DATABASE_USER=mysqladmin
DATABASE_PASSWORD=YOUR_DATABASE_PASSWORD
```

Create a connection pool:

```javascript
require("dotenv").config();

const mysql = require("mysql2/promise");

const pool = mysql.createPool({
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT || 3306),
    user: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    database: process.env.DATABASE_NAME,
    ssl: {
        rejectUnauthorized: true
    },
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

module.exports = pool;
```

The example assumes the runtime trusts the server's certificate chain. Configure the appropriate CA trust when required by your environment.

Create a query module:

```javascript
const pool = require("./database");

async function getUsers() {
    const [rows] = await pool.execute(`
        SELECT
            id,
            full_name,
            email
        FROM users
        ORDER BY id DESC
    `);

    return rows;
}

module.exports = {
    getUsers
};
```

Use parameterized queries for user-provided values:

```javascript
async function getUserByEmail(email) {
    const [rows] = await pool.execute(
        `
        SELECT
            id,
            full_name,
            email
        FROM users
        WHERE email = ?
        `,
        [email]
    );

    return rows[0] ?? null;
}
```

Close the connection pool during application shutdown:

```javascript
const pool = require("./database");

async function shutdown() {
    await pool.end();
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

For production applications, use a secure credential provider and Microsoft Entra authentication where appropriate and supported.

# 🗁 Database Migration

Database migration moves data and database objects from an existing MySQL deployment to Azure Database for MySQL.

Typical migration sources include:

* On-premises MySQL.
* MySQL hosted on virtual machines.
* MySQL hosted by another cloud provider.
* Self-managed MySQL clusters.

Migration approaches depend on:

* Database size.
* Downtime tolerance.
* MySQL version compatibility.
* SQL modes.
* Storage engines.
* Plugins and features.
* Network connectivity.

A typical migration process:

```mermaid
flowchart TD
    Source["Source MySQL"]
    Assessment["Migration Assessment"]
    Schema["Schema and Compatibility Validation"]
    Migration["Data Migration"]
    Validation["Data Validation"]
    Cutover["Application Cutover"]
    Target["Azure MySQL Flexible Server"]

    Source --> Assessment
    Assessment --> Schema
    Schema --> Migration
    Migration --> Target
    Target --> Validation
    Validation --> Cutover
```

Before migration:

* Check MySQL version compatibility.
* Review unsupported features and plugins.
* Validate users and privileges.
* Estimate database size.
* Measure network throughput.
* Plan downtime or replication.
* Test application compatibility.
* Verify character sets and collations.

Azure Database Migration Service and other supported tools can help with eligible migration scenarios.

# 🗁 Security Best Practices

Recommended security practices include:

* Prefer private networking for production database connectivity.
* Restrict public firewall rules.
* Use Microsoft Entra authentication where appropriate.
* Apply least-privilege database permissions.
* Require encrypted connections.
* Protect database credentials.
* Enable monitoring and diagnostic logging.
* Review user account host restrictions.
* Configure backup retention according to business requirements.
* Test restore procedures.
* Keep application dependencies updated.
* Separate application and administrative database identities.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Connection timeout | Firewall or network restriction | Check firewall rules, routing, and DNS |
| Access denied | Incorrect credentials or missing privileges | Verify account and grants |
| SSL connection error | TLS or certificate configuration | Check SSL mode and trusted CA certificates |
| Database does not exist | Incorrect database name | Inspect available databases |
| Permission denied | Missing database privileges | Review user grants |
| High CPU utilization | Expensive queries or insufficient compute | Inspect execution plans and CPU metrics |
| Storage capacity exhausted | Database growth or insufficient allocation | Review storage metrics and auto-grow |
| Slow queries | Missing indexes or inefficient SQL | Use EXPLAIN |
| Too many connections | Excessive application connections | Use connection pooling |
| Replication lag | High write activity or replication delay | Inspect replica metrics |
| Parameter update fails | Unsupported or restricted parameter | Review parameter metadata |
| Restore operation fails | Invalid restore time or recovery configuration | Check backup retention and restore parameters |

# 🗁 Practical Lab

**Objective:** Deploy Azure Database for MySQL Flexible Server, configure connectivity, create a database, and connect using the MySQL client and Node.js.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-mysql-practice \
  --location eastus
```

**Step 2: Create a MySQL Flexible Server**

For this lab, use a public endpoint with an explicitly allowed client IP.

```bash
az mysql flexible-server create \
  --resource-group rg-mysql-practice \
  --name mysql-lab-practice-001 \
  --location eastus \
  --admin-user mysqladmin \
  --admin-password "Use-A-Strong-Unique-Password!" \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 8.0.21 \
  --public-access YOUR_PUBLIC_IP
```

Replace the example server name and IP address with values appropriate for your environment. Confirm the requested MySQL version is available in the selected region.

**Step 3: Create a database**

```bash
az mysql flexible-server db create \
  --resource-group rg-mysql-practice \
  --server-name mysql-lab-practice-001 \
  --database-name PracticeDB
```

**Step 4: Retrieve the hostname**

```bash
az mysql flexible-server show \
  --resource-group rg-mysql-practice \
  --name mysql-lab-practice-001 \
  --query fullyQualifiedDomainName \
  --output tsv
```

**Step 5: Connect using the MySQL client**

```bash
mysql \
  --host=mysql-lab-practice-001.mysql.database.azure.com \
  --port=3306 \
  --user=mysqladmin \
  --password \
  --ssl-mode=REQUIRED
```

**Step 6: Select the database**

```sql
USE PracticeDB;
```

**Step 7: Create a table**

```sql
CREATE TABLE products (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Step 8: Insert sample records**

```sql
INSERT INTO products (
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
FROM products
ORDER BY id;
```

**Step 10: Create an index**

```sql
CREATE INDEX idx_products_product_name
ON products (product_name);
```

**Step 11: Analyze query execution**

```sql
EXPLAIN
SELECT *
FROM products
WHERE product_name = 'Keyboard';
```

**Step 12: Inspect server configuration**

```bash
az mysql flexible-server show \
  --resource-group rg-mysql-practice \
  --name mysql-lab-practice-001 \
  --output json
```

**Step 13: Clean up**

```bash
az group delete \
  --name rg-mysql-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure Database for MySQL?
2. Why is Flexible Server considered a PaaS service?
3. What are the three primary compute tiers?
4. What is the difference between public and private networking?
5. Why are firewall rules important?
6. What is the purpose of the MySQL command-line client?
7. What is the difference between a MySQL server and a database?
8. How do MySQL users and privileges control database access?
9. What is Microsoft Entra authentication?
10. What are MySQL server parameters?
11. What is the purpose of automated backups?
12. What is point-in-time restore?
13. How does high availability work in Flexible Server?
14. What is the difference between same-zone and zone-redundant high availability?
15. What is a MySQL read replica?
16. Why can read replicas return slightly outdated data?
17. How does `EXPLAIN` help optimize SQL queries?
18. Why is connection pooling important in Node.js applications?
19. What should be evaluated before migrating an existing MySQL database to Azure?
20. Why should application database accounts use least-privilege permissions?

# 🗁 Official Documentation

* [Azure Database for MySQL](https://learn.microsoft.com/azure/mysql/)
* [Flexible Server Overview](https://learn.microsoft.com/azure/mysql/flexible-server/overview)
* [Create a Flexible Server](https://learn.microsoft.com/azure/mysql/flexible-server/quickstart-create-server-portal)
* [Azure CLI Flexible Server Reference](https://learn.microsoft.com/cli/azure/mysql/flexible-server)
* [Networking Overview](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-networking)
* [Configure Firewall Rules](https://learn.microsoft.com/azure/mysql/flexible-server/how-to-manage-firewall-portal)
* [Private Networking](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-networking-private)
* [Microsoft Entra Authentication](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-azure-ad-authentication)
* [Automated Backups](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-backup-restore)
* [Point-in-Time Restore](https://learn.microsoft.com/azure/mysql/flexible-server/how-to-restore-server-portal)
* [High Availability](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-high-availability)
* [Read Replicas](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-read-replicas)
* [Server Parameters](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-server-parameters)
* [Monitoring](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-monitoring)
* [MySQL Migration](https://learn.microsoft.com/azure/mysql/migrate/overview)
