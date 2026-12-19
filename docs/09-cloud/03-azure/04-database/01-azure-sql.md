# Azure SQL Database

Azure SQL Database is a fully managed relational database service provided by Microsoft Azure. It is built on the Microsoft SQL Server database engine and provides SQL-based data storage without requiring users to manage the underlying database infrastructure.

Azure SQL Database is part of the Azure SQL family of services and is commonly used for web applications, enterprise systems, SaaS platforms, APIs, and data-driven applications.

# 🗁 What Is Azure SQL Database?

Azure SQL Database is a Platform as a Service (PaaS) relational database offering.

Microsoft manages infrastructure-level responsibilities such as:

* Database engine maintenance.
* Infrastructure provisioning.
* Software patching.
* Automated backups.
* High availability.
* Infrastructure monitoring.
* Database service updates.

Developers and database administrators focus primarily on database design, SQL queries, security, performance, and application integration.

```mermaid
flowchart TD
    Application["Application / API"]
    Driver["SQL Client Driver"]
    Azure["Azure SQL Database"]
    Engine["SQL Server Database Engine"]
    Data["Tables, Indexes and Data"]

    Application --> Driver
    Driver --> Azure
    Azure --> Engine
    Engine --> Data
```

# 🗁 Azure SQL Family

Azure provides multiple SQL Server-based deployment options.

| Service | Description | Management model |
|---|---|---|
| Azure SQL Database | Managed relational database | PaaS |
| Azure SQL Managed Instance | Managed SQL Server instance with broad compatibility | PaaS |
| SQL Server on Azure Virtual Machines | SQL Server running on an Azure VM | IaaS |

**Azure SQL Database**

Designed for modern cloud applications that need a managed relational database.

**Azure SQL Managed Instance**

Designed for workloads that require instance-level SQL Server features and greater compatibility with existing SQL Server applications.

**SQL Server on Azure Virtual Machines**

Provides control over the operating system and SQL Server installation, similar to running SQL Server on a traditional server.

# 🗁 Azure SQL Database Architecture

Azure SQL Database separates the logical database service from the underlying infrastructure.

A logical SQL server provides a management and connectivity boundary for one or more databases.

```mermaid
flowchart TD
    Subscription["Azure Subscription"]
    ResourceGroup["Resource Group"]
    LogicalServer["Logical SQL Server"]
    Database1["Application Database"]
    Database2["Reporting Database"]
    Database3["Development Database"]
    Client["Application / SQL Client"]

    Subscription --> ResourceGroup
    ResourceGroup --> LogicalServer
    LogicalServer --> Database1
    LogicalServer --> Database2
    LogicalServer --> Database3

    Client --> LogicalServer
```

A logical server is not a conventional SQL Server virtual machine. It is a logical management construct that provides server-level configuration, authentication, firewall rules, and database organization.

# 🗁 Logical SQL Server

An Azure SQL logical server is the administrative boundary for Azure SQL Database resources.

It provides:

* Server-level authentication configuration.
* Firewall rules.
* Private endpoint configuration.
* Database management.
* Auditing configuration.
* Microsoft Entra authentication integration.
* Server-level security settings.

A logical server has a fully qualified DNS name.

Example:

```text
my-sql-server.database.windows.net
```

Applications use this hostname to connect to databases hosted on the logical server.

# 🗁 Azure SQL Database Deployment Models

Azure SQL Database provides different deployment models.

**Single Database**

A single database is an independently managed database with its own compute and storage configuration.

Suitable for:

* Individual applications.
* SaaS customer databases.
* Development environments.
* Independent business systems.

**Elastic Pool**

An elastic pool allows multiple databases to share a pool of compute resources.

Suitable for:

* Multi-tenant applications.
* Applications with variable database workloads.
* SaaS platforms with many small databases.
* Workloads where databases have different peak usage periods.

```mermaid
flowchart TD
    Pool["Azure SQL Elastic Pool"]
    Compute["Shared Compute Resources"]
    DB1["Tenant Database A"]
    DB2["Tenant Database B"]
    DB3["Tenant Database C"]
    DB4["Tenant Database D"]

    Pool --> Compute
    Compute --> DB1
    Compute --> DB2
    Compute --> DB3
    Compute --> DB4
```

Elastic pools help reduce the need to provision maximum capacity independently for every database.

# 🗁 Compute and Purchasing Models

Azure SQL Database provides different purchasing models.

**DTU-Based Purchasing Model**

The Database Transaction Unit model combines CPU, memory, and data I/O resources into a single performance measure.

DTU tiers include:

* Basic.
* Standard.
* Premium.

This model simplifies resource selection through predefined performance levels.

**vCore-Based Purchasing Model**

The virtual core model allows compute and storage resources to be configured more independently.

It provides greater control over:

* Virtual CPU capacity.
* Memory characteristics.
* Storage configuration.
* Hardware generation.
* Compute provisioning options.

The vCore model includes General Purpose, Business Critical, and Hyperscale service tiers.

# 🗁 Azure SQL Service Tiers

Azure SQL Database provides service tiers designed for different workload requirements.

| Service tier | Primary purpose |
|---|---|
| General Purpose | General application workloads |
| Business Critical | High-performance and low-latency workloads |
| Hyperscale | Large databases and scalable storage workloads |

**General Purpose**

Designed for common business applications that need balanced compute, storage, and availability.

**Business Critical**

Designed for workloads that require high performance, low-latency data access, and higher availability characteristics.

**Hyperscale**

Designed for large databases and workloads requiring scalable storage architecture and flexible compute scaling.

# 🗁 Serverless Compute

Azure SQL Database serverless is a compute option available for eligible databases using the vCore purchasing model.

It can automatically scale compute resources according to workload demand.

Depending on configuration and workload conditions, it can also automatically pause and resume database compute.

Common use cases:

* Development databases.
* Intermittent workloads.
* Infrequently used applications.
* Test environments.
* Applications with unpredictable demand.

```mermaid
flowchart TD
    Request["Application Request"]
    Activity{"Database Activity?"}
    Resume["Resume Compute"]
    Active["Process Database Workload"]
    Idle["Automatic Pause When Eligible"]

    Request --> Activity
    Activity -->|Active| Active
    Activity -->|Paused| Resume
    Resume --> Active
    Active --> Idle
```

Serverless availability and behavior depend on the selected configuration and service limitations.

# 🗁 Creating an Azure SQL Database

An Azure SQL Database can be created through the Azure Portal, Azure CLI, PowerShell, ARM templates, or Bicep.

The following example uses Azure CLI.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-azure-sql \
  --location eastus
```

**Step 2: Create a logical SQL server**

```bash
az sql server create \
  --name my-sql-server-001 \
  --resource-group rg-azure-sql \
  --location eastus \
  --admin-user sqladminuser \
  --admin-password "Use-A-Strong-Unique-Password!"
```

The server name must be globally unique.

**Step 3: Create a database**

```bash
az sql db create \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --name ApplicationDB \
  --service-objective S0
```

This example uses the DTU-based Standard S0 performance objective.

**Step 4: Inspect the database**

```bash
az sql db show \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --name ApplicationDB \
  --output table
```

**Step 5: Retrieve the server hostname**

```bash
az sql server show \
  --resource-group rg-azure-sql \
  --name my-sql-server-001 \
  --query fullyQualifiedDomainName \
  --output tsv
```

# 🗁 Configuring Firewall Rules

Azure SQL Database uses firewall rules to control which network clients can connect through the public endpoint.

A server-level firewall rule can allow a specific IP address or IP range.

Example:

```bash
az sql server firewall-rule create \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --name AllowDeveloperIP \
  --start-ip-address 203.0.113.10 \
  --end-ip-address 203.0.113.10
```

Replace the example IP address with the actual client public IP address.

List firewall rules:

```bash
az sql server firewall-rule list \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --output table
```

Remove a firewall rule:

```bash
az sql server firewall-rule delete \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --name AllowDeveloperIP
```

The option to allow Azure services and resources to access the server is broader than allowing one application. Enable it only when the access model requires it.

# 🗁 Connecting to Azure SQL Database

Applications can connect to Azure SQL Database using SQL Server-compatible drivers.

Common connection tools include:

* SQL Server Management Studio (SSMS).
* Visual Studio Code with SQL extensions.
* Azure Data Studio, where available in existing environments.
* `sqlcmd`.
* Microsoft.Data.SqlClient.
* Entity Framework Core.
* Node.js SQL Server drivers.

A typical connection string using SQL authentication:

```text
Server=tcp:my-sql-server-001.database.windows.net,1433;
Initial Catalog=ApplicationDB;
Persist Security Info=False;
User ID=sqladminuser;
Password=YOUR_PASSWORD;
MultipleActiveResultSets=False;
Encrypt=True;
TrustServerCertificate=False;
Connection Timeout=30;
```

For production applications, prefer Microsoft Entra authentication or managed identities where supported instead of embedding database passwords in application configuration.

# 🗁 Connecting with sqlcmd

The `sqlcmd` utility allows developers and administrators to execute SQL statements from a terminal.

Example:

```bash
sqlcmd \
  -S tcp:my-sql-server-001.database.windows.net,1433 \
  -d ApplicationDB \
  -U sqladminuser \
  -N
```

The utility prompts for the password when required by the selected authentication mode.

Execute a SQL query:

```sql
SELECT
    DB_NAME() AS CurrentDatabase,
    @@VERSION AS SQLServerVersion;
GO
```

# 🗁 Creating Database Objects

Azure SQL Database supports familiar T-SQL database development features.

Create a table:

```sql
CREATE TABLE dbo.Users (
    UserId INT IDENTITY(1, 1) PRIMARY KEY,
    FullName NVARCHAR(150) NOT NULL,
    Email NVARCHAR(255) NOT NULL UNIQUE,
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);
GO
```

Insert a record:

```sql
INSERT INTO dbo.Users (
    FullName,
    Email
)
VALUES (
    'Muhammad Iqbal',
    'iqbal@example.com'
);
GO
```

Retrieve records:

```sql
SELECT
    UserId,
    FullName,
    Email,
    CreatedAt
FROM dbo.Users;
GO
```

Update a record:

```sql
UPDATE dbo.Users
SET FullName = 'Muhammad S. A. Iqbal'
WHERE UserId = 1;
GO
```

Delete a record:

```sql
DELETE FROM dbo.Users
WHERE UserId = 1;
GO
```

# 🗁 Authentication Methods

Azure SQL Database supports multiple authentication approaches.

**SQL Authentication**

Uses a SQL login and password.

**Microsoft Entra Authentication**

Uses Microsoft Entra identities to authenticate users and applications.

**Managed Identity**

Allows supported Azure services to authenticate to Azure SQL without managing application passwords.

Managed identities are particularly useful for applications hosted on:

* Azure App Service.
* Azure Functions.
* Azure Virtual Machines.
* Azure Container Apps.
* Other supported Azure services.

# 🗁 Configuring Microsoft Entra Authentication

A Microsoft Entra administrator can be configured for an Azure SQL logical server.

This enables Microsoft Entra users and groups to authenticate to the database.

Example Azure CLI command:

```bash
az sql server ad-admin create \
  --resource-group rg-azure-sql \
  --server-name my-sql-server-001 \
  --display-name "Database Administrators" \
  --object-id "<ENTRA-OBJECT-ID>"
```

After configuring the administrator, connect using a supported Microsoft Entra authentication method.

Inside the database, a Microsoft Entra user can be created:

```sql
CREATE USER [developer@example.com]
FROM EXTERNAL PROVIDER;
GO
```

Grant database permissions:

```sql
ALTER ROLE db_datareader
ADD MEMBER [developer@example.com];
GO

ALTER ROLE db_datawriter
ADD MEMBER [developer@example.com];
GO
```

Grant only the permissions required by the application or user.

# 🗁 Managed Identity Integration

A managed identity removes the need to store database credentials in application settings.

A typical authentication flow:

```mermaid
sequenceDiagram
    participant App as Azure Application
    participant Entra as Microsoft Entra ID
    participant SQL as Azure SQL Database

    App->>Entra: Request access token
    Entra-->>App: Return SQL access token
    App->>SQL: Connect using access token
    SQL->>Entra: Validate identity and token
    Entra-->>SQL: Authentication validation
    SQL-->>App: Database connection established
```

Example SQL command to create a user for an application's managed identity:

```sql
CREATE USER [my-app-identity]
FROM EXTERNAL PROVIDER;
GO

ALTER ROLE db_datareader
ADD MEMBER [my-app-identity];
GO

ALTER ROLE db_datawriter
ADD MEMBER [my-app-identity];
GO
```

The identity must be configured in Azure and granted the appropriate database permissions.

# 🗁 Network Connectivity

Azure SQL Database supports public endpoint connectivity and private network access.

**Public Endpoint**

Applications connect using the logical server's public DNS hostname and port 1433, subject to firewall and network configuration.

**Private Endpoint**

A private endpoint provides a private IP address in an Azure virtual network for accessing the SQL service through Azure Private Link.

```mermaid
flowchart TD
    VNet["Azure Virtual Network"]
    Subnet["Application Subnet"]
    App["Application"]
    PrivateEndpoint["Private Endpoint"]
    SQL["Azure SQL Database"]

    VNet --> Subnet
    Subnet --> App
    App --> PrivateEndpoint
    PrivateEndpoint --> SQL
```

Private endpoints require appropriate DNS configuration so clients resolve the SQL server hostname to the private endpoint address.

# 🗁 Automated Backups

Azure SQL Database provides automated backups to support database recovery.

The service manages backup operations without requiring administrators to run manual backup jobs for routine platform backups.

Backup capabilities include:

* Full backups.
* Differential backups.
* Transaction log backups.
* Point-in-time restore.
* Long-term retention, when configured.

Backup retention and long-term retention capabilities depend on the service configuration and applicable Azure policies.

# 🗁 Point-in-Time Restore

Point-in-time restore creates a new database using an earlier recoverable state within the configured backup retention window.

Common use cases:

* Accidental data deletion.
* Incorrect database updates.
* Application deployment errors.
* Database corruption caused by application operations.

Example:

```bash
az sql db restore \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --name ApplicationDB-Restored \
  --source-database ApplicationDB \
  --time "2026-11-30T10:00:00Z"
```

The requested restore time must fall within the available recovery window.

A restore creates a separate database. Validate the restored data before redirecting production applications to it.

# 🗁 High Availability and Disaster Recovery

Azure SQL Database provides built-in availability capabilities.

Depending on the selected service tier and configuration, the platform uses different architectures to maintain database availability.

Disaster recovery options can include:

* Active geo-replication.
* Auto-failover groups.
* Geo-restore.
* Point-in-time restore.

**Active Geo-Replication**

Creates readable secondary databases in supported regions.

**Auto-Failover Groups**

Provide database-level failover coordination and listener endpoints for supported disaster recovery scenarios.

**Geo-Restore**

Restores a database using geo-replicated backups when regional recovery is required.

```mermaid
flowchart TD
    Application["Application"]
    Listener["SQL Connection Endpoint"]
    Primary["Primary Region"]
    Secondary["Secondary Region"]
    PrimaryDB["Primary Database"]
    SecondaryDB["Secondary Database"]

    Application --> Listener
    Listener --> Primary
    Listener -.-> Secondary
    Primary --> PrimaryDB
    PrimaryDB -->|Replication| SecondaryDB
```

Recovery Point Objective (RPO) and Recovery Time Objective (RTO) depend on the selected recovery architecture and service conditions.

# 🗁 Performance Optimization

Azure SQL Database provides performance monitoring and tuning capabilities.

Important optimization areas include:

**Query Optimization**

* Avoid unnecessary columns in SELECT statements.
* Use appropriate filtering conditions.
* Avoid unnecessary table scans.
* Review execution plans.
* Use parameterized queries.

**Index Optimization**

* Create indexes for frequently queried columns.
* Avoid unnecessary indexes.
* Review index fragmentation and usage.
* Consider covering indexes for important queries.

**Resource Optimization**

* Monitor CPU utilization.
* Monitor data I/O.
* Monitor memory-related pressure through available metrics.
* Review database sizing.
* Scale compute when workload requirements increase.

Example query:

```sql
SELECT
    UserId,
    FullName,
    Email
FROM dbo.Users
WHERE Email = 'iqbal@example.com';
GO
```

A suitable index can improve lookup performance:

```sql
CREATE INDEX IX_Users_Email
ON dbo.Users (Email);
GO
```

The `Email` column in the example table is already protected by a unique constraint, which normally creates a corresponding unique index. In a real application, do not create a duplicate index for the same access pattern.

# 🗁 Query Performance Monitoring

Azure SQL Database provides tools for monitoring query execution and resource usage.

Useful capabilities include:

* Query Store.
* Automatic tuning.
* Execution plans.
* Query performance insights.
* Azure Monitor metrics.
* Diagnostic settings.

Query Store captures query performance information and helps identify changes in query behavior over time.

Example query to inspect currently executing requests:

```sql
SELECT
    session_id,
    status,
    command,
    cpu_time,
    total_elapsed_time
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID;
GO
```

Database monitoring permissions determine which diagnostic information a user can access.

# 🗁 Automatic Tuning

Azure SQL Database provides automatic tuning capabilities that can help improve query performance.

Depending on configuration and workload support, automatic tuning can perform or recommend actions such as:

* Creating beneficial indexes.
* Dropping unused or redundant indexes.
* Forcing a previously successful execution plan.

Automatic tuning should be monitored to ensure that automated changes remain appropriate for application workloads.

# 🗁 Security Best Practices

Recommended security practices include:

* Prefer Microsoft Entra authentication.
* Use managed identities for supported Azure applications.
* Apply least-privilege database permissions.
* Restrict network access.
* Prefer private endpoints for private application connectivity.
* Enable auditing.
* Use Transparent Data Encryption.
* Protect sensitive data.
* Avoid storing credentials in source code.
* Rotate credentials when SQL authentication is required.
* Monitor authentication and access activity.

**Transparent Data Encryption (TDE)** protects database files and backups at rest.

**Auditing** records selected database events to supported destinations for security and compliance analysis.

# 🗁 Database Scaling

Azure SQL Database supports scaling compute and storage according to workload requirements.

Scaling can help when:

* Application traffic increases.
* Query execution becomes slower.
* CPU utilization remains high.
* Database workloads grow.
* Reporting workloads become more demanding.

Example:

```bash
az sql db update \
  --resource-group rg-azure-sql \
  --server my-sql-server-001 \
  --name ApplicationDB \
  --service-objective S3
```

This example changes the database to the Standard S3 DTU performance objective.

Before scaling, review query performance, indexing, and workload behavior. Increasing database capacity does not automatically correct inefficient queries.

# 🗁 Monitoring with Azure Monitor

Azure Monitor provides metrics and diagnostic capabilities for Azure SQL Database.

Useful metrics include:

* CPU percentage.
* Data I/O percentage.
* Log I/O percentage.
* Storage utilization.
* Sessions percentage.
* Workers percentage.
* Deadlocks.
* Successful and failed connections, where available through supported diagnostic data.

Monitoring helps identify capacity constraints and operational issues.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Cannot connect to SQL server | Firewall or network configuration | Check firewall rules and endpoint access |
| Login failed | Invalid credentials or authentication configuration | Verify identity and authentication method |
| Database unavailable | Service or connectivity issue | Inspect Azure resource health and service status |
| Query is slow | Missing indexes or inefficient SQL | Inspect execution plans and Query Store |
| Connection timeout | Network latency or resource pressure | Review connectivity and database metrics |
| Permission denied | Missing database permissions | Inspect users and database roles |
| Database storage full | Insufficient allocated storage | Review storage utilization and configuration |
| Application authentication fails | Managed identity or Entra configuration issue | Verify identity, token acquisition, and database user |
| Unexpected failover | Availability or regional event | Inspect failover configuration and activity logs |

# 🗁 Practical Lab

**Objective:** Deploy an Azure SQL Database, configure connectivity, create database objects, and test SQL queries.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-sql-practice \
  --location eastus
```

**Step 2: Create a logical SQL server**

```bash
az sql server create \
  --name sqlpractice001 \
  --resource-group rg-sql-practice \
  --location eastus \
  --admin-user sqladminuser \
  --admin-password "Use-A-Strong-Unique-Password!"
```

Use a globally unique server name and a strong password.

**Step 3: Configure your client IP**

```bash
az sql server firewall-rule create \
  --resource-group rg-sql-practice \
  --server sqlpractice001 \
  --name DeveloperAccess \
  --start-ip-address YOUR_PUBLIC_IP \
  --end-ip-address YOUR_PUBLIC_IP
```

Replace `YOUR_PUBLIC_IP` with your actual public IPv4 address.

**Step 4: Create a database**

```bash
az sql db create \
  --resource-group rg-sql-practice \
  --server sqlpractice001 \
  --name PracticeDB \
  --service-objective S0
```

**Step 5: Connect to the database**

Use SSMS, Visual Studio Code with an SQL extension, or `sqlcmd`.

Server:

```text
sqlpractice001.database.windows.net
```

Database:

```text
PracticeDB
```

**Step 6: Create a table**

```sql
CREATE TABLE dbo.Products (
    ProductId INT IDENTITY(1, 1) PRIMARY KEY,
    ProductName NVARCHAR(150) NOT NULL,
    Price DECIMAL(10, 2) NOT NULL,
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);
GO
```

**Step 7: Insert sample data**

```sql
INSERT INTO dbo.Products (
    ProductName,
    Price
)
VALUES
    ('Keyboard', 45.00),
    ('Mouse', 25.00),
    ('Monitor', 220.00);
GO
```

**Step 8: Retrieve data**

```sql
SELECT *
FROM dbo.Products;
GO
```

**Step 9: Create an index**

```sql
CREATE INDEX IX_Products_ProductName
ON dbo.Products (ProductName);
GO
```

**Step 10: Test filtering**

```sql
SELECT
    ProductId,
    ProductName,
    Price
FROM dbo.Products
WHERE ProductName = 'Keyboard';
GO
```

**Step 11: Inspect the database**

```bash
az sql db show \
  --resource-group rg-sql-practice \
  --server sqlpractice001 \
  --name PracticeDB \
  --output table
```

**Step 12: Clean up**

```bash
az group delete \
  --name rg-sql-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure SQL Database?
2. Why is Azure SQL Database considered a PaaS service?
3. What is the difference between Azure SQL Database and SQL Server on Azure Virtual Machines?
4. What is an Azure SQL logical server?
5. What is the difference between a single database and an elastic pool?
6. What are DTU and vCore purchasing models?
7. What are the General Purpose, Business Critical, and Hyperscale service tiers?
8. What is serverless compute?
9. How do Azure SQL firewall rules work?
10. What is the purpose of a private endpoint?
11. How does Microsoft Entra authentication work with Azure SQL?
12. Why are managed identities useful for application authentication?
13. What is point-in-time restore?
14. What is the difference between active geo-replication and geo-restore?
15. What is Query Store?
16. How does Transparent Data Encryption protect database data?
17. Why should database permissions follow the principle of least privilege?
18. What metrics can help identify database performance problems?
19. Why should query optimization be considered before scaling compute?
20. When would an elastic pool be appropriate for a SaaS application?

# 🗁 Official Documentation

* [What Is Azure SQL Database?](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview)
* [Azure SQL Database Service Tiers](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-sql-database-vcore)
* [Azure SQL Database Purchasing Models](https://learn.microsoft.com/azure/azure-sql/database/purchasing-models)
* [Create and Manage Azure SQL Databases](https://learn.microsoft.com/azure/azure-sql/database/single-database-create-quickstart)
* [Azure SQL Connectivity Architecture](https://learn.microsoft.com/azure/azure-sql/database/connectivity-architecture)
* [Microsoft Entra Authentication](https://learn.microsoft.com/azure/azure-sql/database/authentication-aad-overview)
* [Managed Identity Authentication](https://learn.microsoft.com/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity)
* [Automated Backups](https://learn.microsoft.com/azure/azure-sql/database/automated-backups-overview)
* [Point-in-Time Restore](https://learn.microsoft.com/azure/azure-sql/database/recovery-using-backups)
* [Azure SQL High Availability](https://learn.microsoft.com/azure/azure-sql/database/high-availability-sla-local-zone-redundancy)
* [Query Store](https://learn.microsoft.com/azure/azure-sql/database/query-store)
* [Azure SQL Automatic Tuning](https://learn.microsoft.com/azure/azure-sql/database/automatic-tuning-overview)
