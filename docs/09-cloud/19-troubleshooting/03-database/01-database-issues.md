# Cloud Database Troubleshooting

Cloud database troubleshooting is the systematic process of identifying, diagnosing, and resolving problems affecting managed database services and self-managed databases deployed in cloud environments.

Database problems can affect application availability, transaction processing, data consistency, query performance, replication, backups, and business continuity.

Cloud database troubleshooting requires understanding both database-engine behavior and the underlying cloud infrastructure, including compute resources, storage, networking, identity, monitoring, and managed-service configuration.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand common cloud database failure scenarios.
* Diagnose database connectivity problems.
* Troubleshoot authentication and authorization failures.
* Investigate database performance bottlenecks.
* Diagnose connection exhaustion.
* Troubleshoot transaction locks and deadlocks.
* Investigate replication and consistency problems.
* Diagnose storage and capacity issues.
* Troubleshoot database backup and recovery failures.
* Use cloud-provider database diagnostic tools.
* Develop practical database incident response procedures.

# 🗁 Cloud Database Architecture

### 🖆 Managed Database Architecture

Cloud providers offer managed relational and NoSQL database services.

Examples include:

| Provider | Relational Database | NoSQL Database |
|---|---|---|
| AWS | RDS, Aurora | DynamoDB |
| Azure | Azure SQL Database, Azure Database for PostgreSQL | Cosmos DB |
| Google Cloud | Cloud SQL, AlloyDB, Spanner | Firestore, Bigtable |

Managed services typically handle some infrastructure responsibilities, such as automated backups, patching, monitoring, and high availability. The exact responsibilities depend on the service and configuration.

### 🖆 Database Request Architecture

```mermaid
flowchart TD
    USER[Application User]
    APP[Application]
    DNS[Database DNS Endpoint]
    NETWORK[Private Network]
    SECURITY[Firewall and Security Rules]
    DB[Managed Database]
    STORAGE[(Database Storage)]
    BACKUP[Automated Backups]
    MONITOR[Database Monitoring]

    USER --> APP
    APP --> DNS
    DNS --> NETWORK
    NETWORK --> SECURITY
    SECURITY --> DB
    DB --> STORAGE
    DB --> BACKUP
    DB --> MONITOR
```

### 🖆 Common Database Problems

| Problem | Possible Cause |
|---|---|
| Database unavailable | Service outage or failed instance |
| Connection timeout | Network or firewall restrictions |
| Authentication failure | Invalid credentials |
| Permission denied | Insufficient database privileges |
| Slow queries | Missing indexes or inefficient execution plans |
| High CPU | Expensive queries or workload saturation |
| High memory usage | Memory pressure or inefficient queries |
| Too many connections | Connection pool misconfiguration |
| Deadlocks | Conflicting transaction locks |
| Replication lag | Replica processing delay |
| Disk full | Database storage exhaustion |
| Backup failure | Policy, permission, or storage issue |
| Failover problems | Health checks or replication issues |

### 🖆 Initial Database Investigation

Collect the following information:

* Database service and engine.
* Database identifier.
* Cloud provider and region.
* Database endpoint and port.
* Database status.
* Application and database error messages.
* Time of failure.
* Recent deployments and configuration changes.
* CPU and memory utilization.
* Connection count.
* Storage utilization.
* Query latency.
* Replication status.
* Backup status.
* Relevant database and cloud audit logs.

# 🗁 Database Availability Problems

### 🖆 Database Service Unavailable

A database may become unavailable because of:

* Database process failure.
* Cloud infrastructure maintenance.
* Instance reboot.
* Resource exhaustion.
* Storage failure.
* Configuration changes.
* Network isolation.
* Managed-service outage.
* Failed high-availability transition.

Start by checking the cloud provider's database resource status.

Then investigate:

1. Database instance state.
2. Provider service health.
3. Recent maintenance events.
4. Database logs.
5. CPU and memory metrics.
6. Storage health.
7. Network connectivity.
8. Application connection behavior.

### 🖆 AWS RDS Availability

List database instances:

```bash
aws rds describe-db-instances \
  --query 'DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus,Engine,Endpoint.Address]' \
  --output table
```

Inspect a database instance:

```bash
aws rds describe-db-instances \
  --db-instance-identifier my-database
```

Inspect recent events:

```bash
aws rds describe-events \
  --source-type db-instance \
  --source-identifier my-database
```

Inspect pending maintenance:

```bash
aws rds describe-pending-maintenance-actions
```

### 🖆 Azure Database Availability

List PostgreSQL Flexible Server instances:

```bash
az postgres flexible-server list \
  --resource-group my-resource-group \
  --output table
```

Inspect a PostgreSQL server:

```bash
az postgres flexible-server show \
  --resource-group my-resource-group \
  --name my-postgres-server
```

For Azure SQL Database:

```bash
az sql db show \
  --resource-group my-resource-group \
  --server my-sql-server \
  --name my-database
```

### 🖆 Google Cloud SQL Availability

List instances:

```bash
gcloud sql instances list
```

Inspect an instance:

```bash
gcloud sql instances describe my-database
```

Inspect operations:

```bash
gcloud sql operations list \
  --instance=my-database
```

### 🖆 Database Availability Workflow

```mermaid
flowchart TD
    START[Database Unavailable]
    STATUS[Inspect Database Status]
    PROVIDER[Check Provider Service Health]
    EVENTS[Inspect Recent Events]
    LOGS[Review Database Logs]
    RESOURCE[Check CPU Memory and Storage]
    NETWORK[Verify Network Connectivity]
    RECOVERY{Database Recoverable?}
    RESTORE[Perform Approved Recovery]
    VERIFY[Verify Database Availability]
    ESCALATE[Escalate Infrastructure Incident]

    START --> STATUS
    STATUS --> PROVIDER
    PROVIDER --> EVENTS
    EVENTS --> LOGS
    LOGS --> RESOURCE
    RESOURCE --> NETWORK
    NETWORK --> RECOVERY
    RECOVERY -->|Yes| RESTORE
    RECOVERY -->|No| ESCALATE
    RESTORE --> VERIFY
```

# 🗁 Database Connectivity Problems

### 🖆 Connection Timeout

A connection timeout occurs when a client cannot establish a connection within the configured time.

Possible causes:

* Incorrect database endpoint.
* Incorrect port.
* DNS resolution failure.
* Firewall restrictions.
* Security group restrictions.
* Network routing problems.
* Private endpoint configuration.
* Database overload.
* Database connection limits.

### 🖆 Verify Database DNS

Linux:

```bash
nslookup db.example.com
```

Alternatively:

```bash
dig db.example.com
```

Windows:

```powershell
Resolve-DnsName db.example.com
```

Confirm that the hostname resolves to the expected address.

### 🖆 Test Database Port Connectivity

PostgreSQL:

```bash
nc -vz db.example.com 5432
```

MySQL:

```bash
nc -vz db.example.com 3306
```

Microsoft SQL Server:

```powershell
Test-NetConnection db.example.com -Port 1433
```

A successful TCP connection confirms network-level reachability to the port, but does not prove that database authentication or SQL execution will succeed.

### 🖆 Test PostgreSQL Connectivity

```bash
pg_isready \
  -h db.example.com \
  -p 5432 \
  -U appuser
```

Connect to the database:

```bash
psql \
  -h db.example.com \
  -p 5432 \
  -U appuser \
  -d application_db
```

### 🖆 Test MySQL Connectivity

```bash
mysqladmin ping \
  -h db.example.com \
  -P 3306 \
  -u appuser \
  -p
```

Connect:

```bash
mysql \
  -h db.example.com \
  -P 3306 \
  -u appuser \
  -p \
  application_db
```

### 🖆 Database Connectivity Workflow

```mermaid
flowchart TD
    START[Application Cannot Connect]
    ENDPOINT[Verify Database Endpoint]
    DNS[Resolve Database DNS]
    PORT[Test Database Port]
    ROUTE[Inspect Routing]
    FIREWALL[Inspect Firewall and Security Rules]
    DBSTATUS[Check Database Status]
    AUTH[Attempt Database Authentication]
    SUCCESS{Connection Successful?}
    FIX[Correct Identified Problem]
    VERIFY[Verify Application Connectivity]

    START --> ENDPOINT
    ENDPOINT --> DNS
    DNS --> PORT
    PORT --> ROUTE
    ROUTE --> FIREWALL
    FIREWALL --> DBSTATUS
    DBSTATUS --> AUTH
    AUTH --> SUCCESS
    SUCCESS -->|No| FIX
    SUCCESS -->|Yes| VERIFY
    FIX --> VERIFY
```

# 🗁 Database Authentication Problems

### 🖆 Common Authentication Failures

Authentication problems can result from:

* Incorrect username.
* Incorrect password.
* Expired credentials.
* Disabled database account.
* Authentication method mismatch.
* Incorrect authentication plugin.
* Invalid certificate.
* Managed identity configuration errors.
* Secret rotation without application updates.

### 🖆 PostgreSQL Authentication Investigation

Connect using the intended database identity:

```bash
psql \
  -h db.example.com \
  -U appuser \
  -d application_db
```

Inspect database roles using an authorized administrative session:

```sql
SELECT
    rolname,
    rolsuper,
    rolcanlogin,
    rolvaliduntil
FROM pg_roles;
```

Inspect database connection settings:

```sql
SHOW password_encryption;
SHOW ssl;
```

Check authentication-related database logs for rejected login attempts and connection details.

### 🖆 MySQL Authentication Investigation

Inspect users:

```sql
SELECT
    user,
    host,
    account_locked,
    password_expired
FROM mysql.user;
```

Inspect account grants:

```sql
SHOW GRANTS FOR 'appuser'@'%';
```

MySQL account identity includes both username and host. An account defined for one host pattern may not match a connection originating from another location.

### 🖆 Microsoft SQL Server Authentication

Inspect server logins:

```sql
SELECT
    name,
    type_desc,
    is_disabled
FROM sys.server_principals
WHERE type IN ('S', 'U', 'E');
```

Inspect database users:

```sql
SELECT
    name,
    type_desc,
    authentication_type_desc
FROM sys.database_principals;
```

Check whether the application is configured for SQL authentication or Microsoft Entra authentication as required.

# 🗁 Database Authorization Problems

### 🖆 Authentication vs Authorization

Authentication confirms that a database identity is valid.

Authorization determines what that identity can do.

A user may successfully connect but still receive errors when executing queries because the required privileges are missing.

Common authorization failures include:

* Cannot connect to a database.
* Permission denied for a table.
* Cannot execute a stored procedure.
* Cannot create an index.
* Cannot create a schema.
* Cannot modify records.
* Cannot access a database object.

### 🖆 PostgreSQL Permission Investigation

Inspect role membership:

```sql
SELECT
    member.rolname AS member,
    role.rolname AS granted_role
FROM pg_auth_members AS m
JOIN pg_roles AS member
    ON member.oid = m.member
JOIN pg_roles AS role
    ON role.oid = m.roleid;
```

Inspect database privileges:

```sql
SELECT
    grantee,
    privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'users';
```

Inspect schema privileges:

```sql
SELECT
    grantee,
    privilege_type
FROM information_schema.schema_privileges
WHERE schema_name = 'public';
```

### 🖆 MySQL Permission Investigation

Inspect grants:

```sql
SHOW GRANTS FOR 'appuser'@'%';
```

Inspect database privileges:

```sql
SELECT
    GRANTEE,
    TABLE_SCHEMA,
    PRIVILEGE_TYPE
FROM information_schema.SCHEMA_PRIVILEGES
WHERE TABLE_SCHEMA = 'application_db';
```

### 🖆 SQL Server Permission Investigation

Inspect database permissions:

```sql
SELECT
    USER_NAME(grantee_principal_id) AS principal,
    permission_name,
    state_desc
FROM sys.database_permissions;
```

Inspect role membership:

```sql
SELECT
    member.name AS member_name,
    role.name AS role_name
FROM sys.database_role_members AS drm
JOIN sys.database_principals AS member
    ON drm.member_principal_id = member.principal_id
JOIN sys.database_principals AS role
    ON drm.role_principal_id = role.principal_id;
```

# 🗁 Database Performance Problems

### 🖆 Slow Query Performance

Slow queries can result from:

* Missing indexes.
* Inefficient joins.
* Full table scans.
* Excessive data retrieval.
* Poor query plans.
* Outdated statistics.
* Lock contention.
* Resource saturation.
* Network latency.
* Storage performance limitations.

Start with the query execution plan rather than immediately increasing database capacity.

### 🖆 PostgreSQL Query Investigation

Inspect an execution plan:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Analyze actual execution:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Inspect active queries:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query_start,
    query
FROM pg_stat_activity
WHERE state <> 'idle';
```

Inspect database statistics:

```sql
SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_read,
    blks_hit
FROM pg_stat_database;
```

### 🖆 MySQL Query Investigation

Inspect active processes:

```sql
SHOW FULL PROCESSLIST;
```

Inspect execution plan:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Inspect available statement history through Performance Schema:

```sql
SELECT
    DIGEST_TEXT,
    COUNT_STAR,
    AVG_TIMER_WAIT
FROM performance_schema.events_statements_summary_by_digest
ORDER BY AVG_TIMER_WAIT DESC
LIMIT 10;
```

### 🖆 SQL Server Query Investigation

Inspect active requests:

```sql
SELECT
    session_id,
    status,
    command,
    wait_type,
    blocking_session_id,
    cpu_time,
    total_elapsed_time
FROM sys.dm_exec_requests;
```

Inspect expensive query statistics:

```sql
SELECT TOP 10
    execution_count,
    total_worker_time,
    total_elapsed_time,
    total_logical_reads
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

### 🖆 Query Performance Troubleshooting Workflow

```mermaid
flowchart TD
    START[Slow Database Query]
    METRICS[Collect Query Performance Metrics]
    PLAN[Inspect Execution Plan]
    INDEX[Review Index Usage]
    LOCKS[Check Lock Contention]
    RESOURCE[Inspect CPU Memory and Storage]
    NETWORK[Evaluate Network Latency]
    CAUSE[Identify Main Bottleneck]
    OPTIMIZE[Optimize Query or Configuration]
    TEST[Retest Query Performance]

    START --> METRICS
    METRICS --> PLAN
    PLAN --> INDEX
    INDEX --> LOCKS
    LOCKS --> RESOURCE
    RESOURCE --> NETWORK
    NETWORK --> CAUSE
    CAUSE --> OPTIMIZE
    OPTIMIZE --> TEST
```

# 🗁 Database Resource Exhaustion

### 🖆 High CPU Usage

High CPU utilization may indicate:

* Expensive queries.
* Excessive concurrent workloads.
* Inefficient joins.
* Large sorting operations.
* Missing indexes.
* Background maintenance activity.
* Connection overload.

Investigate top SQL statements and correlate query execution times with CPU metrics.

### 🖆 High Memory Usage

Memory pressure can result from:

* Large working sets.
* Excessive concurrent queries.
* Large sorting and hashing operations.
* Inefficient caching.
* Too many connections.
* Database configuration problems.

Monitor memory consumption, cache hit ratios, temporary operations, and workload concurrency.

### 🖆 Connection Exhaustion

A database connection limit can prevent new application sessions from being established.

Common causes:

* Connection leaks.
* Excessive application instances.
* Incorrect pool configuration.
* Long-running queries.
* Idle sessions.
* Sudden traffic spikes.

Inspect PostgreSQL connections:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

Inspect maximum connections:

```sql
SHOW max_connections;
```

Inspect MySQL connections:

```sql
SHOW STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'max_connections';
```

Inspect SQL Server sessions:

```sql
SELECT
    status,
    COUNT(*) AS session_count
FROM sys.dm_exec_sessions
GROUP BY status;
```

### 🖆 Connection Pooling

Connection pooling reduces the overhead of creating database connections.

Common connection pooling technologies include:

* PgBouncer for PostgreSQL.
* ProxySQL for MySQL.
* Application-managed connection pools.
* Cloud-provider managed database proxies.

A good connection pool configuration considers:

* Maximum pool size.
* Minimum idle connections.
* Connection timeout.
* Idle timeout.
* Maximum connection lifetime.
* Application concurrency.
* Database connection limits.

Increasing the database connection limit without addressing connection leaks or excessive concurrency may only delay the next failure.

# 🗁 Transaction and Locking Problems

### 🖆 Lock Contention

Lock contention occurs when transactions compete for database resources.

Symptoms include:

* Queries waiting for locks.
* Slow transaction completion.
* Increased application latency.
* Blocked updates.
* Transaction timeouts.

PostgreSQL lock investigation:

```sql
SELECT
    locktype,
    relation::regclass,
    mode,
    granted,
    pid
FROM pg_locks;
```

Inspect blocking sessions:

```sql
SELECT
    pid,
    pg_blocking_pids(pid) AS blocked_by,
    query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

### 🖆 Deadlocks

A deadlock occurs when two or more transactions wait indefinitely for locks held by each other.

Example:

```mermaid
flowchart TD
    A[Transaction A]
    B[Transaction B]
    R1[(Resource 1)]
    R2[(Resource 2)]

    A -->|Locks| R1
    B -->|Locks| R2
    A -->|Waits for| R2
    B -->|Waits for| R1
```

Common causes:

* Inconsistent lock acquisition order.
* Long-running transactions.
* Concurrent updates.
* Application transaction design.
* Missing transaction boundaries.

Prevention strategies:

* Acquire locks in a consistent order.
* Keep transactions short.
* Avoid unnecessary user interaction inside transactions.
* Use appropriate isolation levels.
* Implement deadlock retries in applications.
* Investigate frequently occurring deadlocks.

### 🖆 PostgreSQL Deadlock Investigation

Inspect deadlock-related settings:

```sql
SHOW deadlock_timeout;
SHOW log_lock_waits;
```

Inspect database logs for deadlock reports.

### 🖆 MySQL Deadlock Investigation

Inspect the most recent InnoDB deadlock:

```sql
SHOW ENGINE INNODB STATUS;
```

Look for the `LATEST DETECTED DEADLOCK` section.

# 🗁 Database Replication Problems

### 🖆 Replication Lag

Replication lag occurs when a replica has not yet applied all changes generated by the primary database.

Possible causes:

* High write workload.
* Slow replica resources.
* Network latency.
* Long-running transactions.
* Replication conflicts.
* Insufficient replication throughput.
* Replica maintenance operations.

### 🖆 PostgreSQL Replication Investigation

On the primary database:

```sql
SELECT
    application_name,
    client_addr,
    state,
    sync_state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

On a standby database:

```sql
SELECT
    pg_is_in_recovery(),
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn();
```

### 🖆 MySQL Replication Investigation

For supported MySQL replication configurations:

```sql
SHOW REPLICA STATUS\G
```

Inspect:

* Replica I/O thread status.
* Replica SQL thread status.
* Source connection information.
* Replication errors.
* Replication delay.

The exact command and available fields depend on the MySQL version and replication architecture.

### 🖆 Replication Architecture

```mermaid
flowchart TD
    APP[Application]
    PRIMARY[(Primary Database)]
    LOG[Transaction Log]
    REPLICATION[Replication Channel]
    REPLICA1[(Read Replica 1)]
    REPLICA2[(Read Replica 2)]
    READAPP[Read Workloads]

    APP --> PRIMARY
    PRIMARY --> LOG
    LOG --> REPLICATION
    REPLICATION --> REPLICA1
    REPLICATION --> REPLICA2
    READAPP --> REPLICA1
    READAPP --> REPLICA2
```

### 🖆 Replication Troubleshooting Workflow

```mermaid
flowchart TD
    START[Replication Lag Alert]
    STATUS[Check Replication Status]
    ERRORS[Inspect Replication Errors]
    NETWORK[Check Network Connectivity]
    PRIMARY[Inspect Primary Write Workload]
    REPLICA[Inspect Replica Resources]
    TRANSACTION[Identify Long-Running Transactions]
    CAUSE[Identify Bottleneck]
    FIX[Apply Corrective Action]
    VERIFY[Verify Replication Recovery]

    START --> STATUS
    STATUS --> ERRORS
    ERRORS --> NETWORK
    NETWORK --> PRIMARY
    PRIMARY --> REPLICA
    REPLICA --> TRANSACTION
    TRANSACTION --> CAUSE
    CAUSE --> FIX
    FIX --> VERIFY
```

# 🗁 Database Storage and Capacity Problems

### 🖆 Database Disk Full

Database storage exhaustion can prevent:

* Transaction commits.
* New table creation.
* Index creation.
* Log generation.
* Temporary query operations.
* Backup operations.

Investigate:

* Allocated storage.
* Free storage.
* Transaction log growth.
* Temporary storage.
* Database table growth.
* Index growth.
* Backup retention.
* Storage autoscaling configuration.

### 🖆 PostgreSQL Storage Investigation

Inspect database sizes:

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS database_size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

Inspect table sizes:

```sql
SELECT
    schemaname,
    tablename,
    pg_size_pretty(
        pg_total_relation_size(
            schemaname || '.' || tablename
        )
    ) AS total_size
FROM pg_tables
ORDER BY pg_total_relation_size(
    schemaname || '.' || tablename
) DESC
LIMIT 20;
```

### 🖆 MySQL Storage Investigation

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

Inspect table sizes:

```sql
SELECT
    table_name,
    ROUND(
        (data_length + index_length) / 1024 / 1024,
        2
    ) AS size_mb
FROM information_schema.tables
WHERE table_schema = 'application_db'
ORDER BY size_mb DESC;
```

### 🖆 Storage Expansion

When database storage is approaching capacity:

1. Verify current storage consumption.
2. Identify growth patterns.
3. Check available cloud storage limits.
4. Review storage autoscaling configuration.
5. Increase allocated capacity where appropriate.
6. Verify the database recognizes the additional capacity.
7. Monitor storage growth after the change.

Storage expansion behavior varies by provider and database engine. Some services have minimum size increments, cooldown periods, or limitations on shrinking allocated storage.

# 🗁 Database Backup and Recovery Problems

### 🖆 Backup Failures

Common causes include:

* Incorrect backup configuration.
* Insufficient permissions.
* Storage capacity limitations.
* Backup service failure.
* Encryption key access problems.
* Network interruptions.
* Long-running transactions.
* Retention policy conflicts.
* Backup window conflicts.

Inspect backup status and provider operation logs.

### 🖆 AWS RDS Backup Investigation

Inspect automated backup configuration:

```bash
aws rds describe-db-instances \
  --db-instance-identifier my-database \
  --query 'DBInstances[0].[BackupRetentionPeriod,PreferredBackupWindow]'
```

List automated backups:

```bash
aws rds describe-db-instance-automated-backups \
  --db-instance-identifier my-database
```

List manual snapshots:

```bash
aws rds describe-db-snapshots \
  --db-instance-identifier my-database
```

### 🖆 Azure Database Backup Investigation

Inspect PostgreSQL server configuration:

```bash
az postgres flexible-server show \
  --resource-group my-resource-group \
  --name my-postgres-server
```

Review backup retention and geo-redundancy configuration in the service settings.

For Azure SQL Database, inspect the database's backup and restore capabilities through the Azure portal and supported management interfaces.

### 🖆 Google Cloud SQL Backup Investigation

List backups:

```bash
gcloud sql backups list \
  --instance=my-database
```

Inspect an individual backup:

```bash
gcloud sql backups describe BACKUP_ID \
  --instance=my-database
```

### 🖆 Recovery Point and Recovery Time

Two important concepts determine database recovery requirements:

* **Recovery Point Objective (RPO):** Maximum acceptable data loss measured in time.
* **Recovery Time Objective (RTO):** Maximum acceptable time required to restore service.

For example:

* An RPO of 15 minutes means the recovery strategy should limit data loss to approximately 15 minutes or less.
* An RTO of 60 minutes means the database service should be restored within approximately one hour.

Actual recovery capability depends on backup frequency, transaction log retention, replication, restore duration, and operational readiness.

### 🖆 Database Recovery Workflow

```mermaid
flowchart TD
    FAILURE[Database Failure]
    ASSESS[Assess Data and Service Impact]
    RECOVERY[Select Recovery Strategy]
    BACKUP[Identify Valid Backup]
    POINT[Determine Recovery Point]
    RESTORE[Restore Database]
    VALIDATE[Validate Database Integrity]
    APP[Validate Application Connectivity]
    RELEASE[Return Service to Production]
    REVIEW[Document Recovery and Root Cause]

    FAILURE --> ASSESS
    ASSESS --> RECOVERY
    RECOVERY --> BACKUP
    BACKUP --> POINT
    POINT --> RESTORE
    RESTORE --> VALIDATE
    VALIDATE --> APP
    APP --> RELEASE
    RELEASE --> REVIEW
```

# 🗁 Database High Availability and Failover Problems

### 🖆 High Availability Components

Cloud database high availability may include:

* Multi-zone deployment.
* Synchronous replication.
* Asynchronous replication.
* Standby instances.
* Automated health checks.
* Managed failover.
* Read replicas.
* Database proxies.
* Connection endpoint management.

### 🖆 Failover Problems

Common causes:

* Primary database failure.
* Unhealthy standby instance.
* Replication lag.
* Network partition.
* Failed health checks.
* Database resource exhaustion.
* Misconfigured failover policies.

### 🖆 Diagnose Failover

Investigate:

1. Primary instance status.
2. Standby instance status.
3. Replication health.
4. Failover event history.
5. Database endpoint changes.
6. Application connection retry behavior.
7. DNS caching.
8. Connection pool recovery.

Applications should reconnect using the supported database endpoint rather than relying on a fixed IP address.

### 🖆 High Availability Architecture

```mermaid
flowchart TD
    APP[Application]
    ENDPOINT[Managed Database Endpoint]
    PRIMARY[(Primary Database)]
    STANDBY[(Standby Database)]
    REPLICATION[Replication]
    HEALTH[Health Monitoring]
    FAILOVER[Managed Failover]

    APP --> ENDPOINT
    ENDPOINT --> PRIMARY
    PRIMARY --> REPLICATION
    REPLICATION --> STANDBY
    HEALTH --> PRIMARY
    HEALTH --> STANDBY
    HEALTH --> FAILOVER
    FAILOVER --> ENDPOINT
    FAILOVER --> STANDBY
```

# 🗁 Database Security and Encryption Problems

### 🖆 TLS Connection Failures

Database connections may require TLS encryption.

Common problems:

* Certificate expiration.
* Incorrect certificate authority.
* Hostname mismatch.
* Unsupported TLS version.
* Client certificate problems.
* Incorrect SSL mode.
* Missing certificate files.

PostgreSQL connection example:

```bash
psql "host=db.example.com \
port=5432 \
dbname=application_db \
user=appuser \
sslmode=verify-full"
```

MySQL connection example:

```bash
mysql \
  --host=db.example.com \
  --user=appuser \
  --ssl-mode=VERIFY_IDENTITY \
  --ssl-ca=ca.pem \
  -p
```

Use the certificate and TLS configuration provided by the cloud database service.

### 🖆 Encryption at Rest

Managed databases commonly support encryption at rest.

Possible problems:

* Encryption key disabled.
* Key deleted.
* Missing key permissions.
* Key rotation issues.
* Cross-account key access failures.
* Incorrect encryption configuration.

Investigate:

* Database encryption status.
* Encryption key identifier.
* Key lifecycle state.
* Key policy.
* Service identity permissions.
* Provider encryption events.

### 🖆 Database Audit Logs

Audit logs can help identify:

* Failed login attempts.
* Privilege changes.
* Administrative operations.
* Schema modifications.
* Unexpected data access.
* Suspicious query activity.
* Configuration changes.

Use database audit facilities and cloud audit services together to build a complete picture of database activity.

# 🗁 Cloud Provider Database Monitoring

### 🖆 AWS RDS Monitoring

Important metrics include:

* CPUUtilization.
* FreeableMemory.
* FreeStorageSpace.
* DatabaseConnections.
* ReadLatency.
* WriteLatency.
* ReadIOPS.
* WriteIOPS.
* ReadThroughput.
* WriteThroughput.
* ReplicaLag.

Retrieve available CloudWatch metrics using the AWS CLI:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/RDS \
  --dimensions Name=DBInstanceIdentifier,Value=my-database
```

### 🖆 Azure Database Monitoring

Important monitoring areas include:

* CPU percentage.
* Memory utilization.
* Active connections.
* Storage percentage.
* IOPS.
* Read and write latency.
* Transaction activity.
* Replication health.
* Query performance.

Use Azure Monitor metrics, diagnostic settings, database logs, and Query Performance Insight where supported.

### 🖆 Google Cloud SQL Monitoring

Important monitoring areas include:

* CPU utilization.
* Memory utilization.
* Storage utilization.
* Database connections.
* Disk read and write operations.
* Replication lag.
* Query latency.
* Database availability.

Use Cloud Monitoring dashboards, alerting policies, Cloud SQL logs, and database engine statistics.

### 🖆 Database Monitoring Dashboard

A useful dashboard should display:

| Category | Metric |
|---|---|
| Availability | Database status |
| Performance | Query latency |
| Compute | CPU utilization |
| Memory | Available memory |
| Connections | Active connections |
| Storage | Free storage |
| Storage | Read and write latency |
| Replication | Replica lag |
| Backup | Last successful backup |
| Recovery | Restore test status |

# 🗁 Database Incident Response

### 🖆 Database Troubleshooting Process

Follow a consistent incident response sequence:

1. Identify the affected database.
2. Determine the impact and severity.
3. Confirm whether the problem is widespread or isolated.
4. Collect logs, metrics, and recent events.
5. Identify the failing layer.
6. Form a testable hypothesis.
7. Apply the smallest safe corrective action.
8. Validate database health.
9. Validate application behavior.
10. Document the incident and root cause.

### 🖆 Database Incident Classification

| Severity | Example | Response Priority |
|---|---|---|
| Critical | Production database unavailable | Immediate |
| High | Severe query degradation | Urgent |
| Medium | Replication lag affecting reporting | Prioritized |
| Low | Noncritical query warning | Scheduled |

Severity should reflect business impact, affected systems, data risk, and service-level objectives.

### 🖆 Root Cause Analysis

A database incident report should contain:

* Incident summary.
* Affected database.
* Start and end time.
* Business impact.
* Technical symptoms.
* Relevant logs and metrics.
* Root cause.
* Contributing factors.
* Corrective action.
* Recovery verification.
* Preventive actions.

# 🗁 Practical Labs

### 🖆 Lab: Diagnose Database Connectivity

Tasks:

* Deploy a managed PostgreSQL database.
* Configure a client VM.
* Verify endpoint resolution.
* Test TCP connectivity.
* Inspect security group or firewall rules.
* Attempt database authentication.
* Diagnose an intentional connectivity problem.
* Correct the configuration.
* Verify application connectivity.

Deliverables:

* Database endpoint.
* DNS output.
* TCP test results.
* Network configuration.
* Root cause.
* Verification evidence.

### 🖆 Lab: Investigate Slow SQL Queries

Tasks:

* Create a test database.
* Generate sample records.
* Execute a query without a suitable index.
* Inspect its execution plan.
* Identify expensive operations.
* Create an appropriate index.
* Execute the query again.
* Compare execution plans and performance.

Deliverables:

* Original query.
* Initial execution plan.
* Index definition.
* Improved execution plan.
* Performance comparison.

### 🖆 Lab: Diagnose Connection Exhaustion

Tasks:

* Configure a database connection limit in a controlled environment.
* Generate concurrent connections.
* Observe connection failures.
* Inspect active sessions.
* Identify idle or long-running sessions.
* Configure connection pooling.
* Repeat the test.
* Compare resource utilization.

Deliverables:

* Connection statistics.
* Database configuration.
* Connection pool settings.
* Before-and-after results.

### 🖆 Lab: Investigate Database Replication Lag

Tasks:

* Configure a primary database and replica.
* Generate a controlled write workload.
* Monitor replication status.
* Observe replication delay.
* Inspect database resources.
* Investigate long-running transactions.
* Identify the bottleneck.
* Verify replication recovery.

Deliverables:

* Replication configuration.
* Lag metrics.
* Diagnostic output.
* Root cause.
* Corrective action.

### 🖆 Lab: Restore a Database from Backup

Tasks:

* Create a test database.
* Insert sample data.
* Create a backup or snapshot.
* Modify or remove test records.
* Restore the database to a separate target where supported.
* Validate restored records.
* Compare data checksums or row counts.
* Measure recovery time.

Deliverables:

* Backup configuration.
* Recovery procedure.
* Data verification.
* Recovery duration.
* RPO and RTO assessment.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is cloud database troubleshooting?
2. What is the difference between managed and self-managed databases?
3. What can cause a managed database to become unavailable?
4. How can you test database port connectivity?
5. What is the difference between a connection timeout and an authentication failure?
6. Why can a database user authenticate successfully but still receive permission errors?
7. What is an execution plan?
8. How does an index improve query performance?
9. What is the difference between CPU pressure and storage latency?
10. What causes database connection exhaustion?
11. What is connection pooling?
12. What is lock contention?
13. How does a database deadlock occur?
14. What is replication lag?
15. How can PostgreSQL replication status be investigated?
16. What happens when database storage becomes full?
17. What is the difference between a database snapshot and a backup?
18. What are RPO and RTO?
19. Why is database failover testing important?
20. What is the purpose of database audit logging?

### 🖆 Practical Assignment

Create a cloud database troubleshooting runbook for an organization operating PostgreSQL, MySQL, or Microsoft SQL Server.

Include:

* Database availability checks.
* Connectivity diagnostics.
* DNS and network troubleshooting.
* Authentication and authorization investigation.
* Query performance analysis.
* CPU and memory monitoring.
* Connection pool diagnostics.
* Lock and deadlock investigation.
* Replication troubleshooting.
* Storage capacity investigation.
* Backup and recovery procedures.
* High-availability failover checks.
* TLS and encryption diagnostics.
* Cloud-provider monitoring.
* Incident documentation.

For every scenario, document:

* Symptoms.
* Affected database.
* Diagnostic commands.
* Logs and metrics.
* Root cause.
* Corrective action.
* Recovery verification.
* Preventive measures.

# 🗁 Summary

Cloud database troubleshooting involves diagnosing problems across database engines, cloud infrastructure, networking, security, storage, and application workloads.

Start with database availability and connectivity, then investigate authentication, authorization, query performance, resource utilization, transactions, replication, and backup configuration.

Use database-native diagnostic tools alongside cloud monitoring and audit logs. Apply controlled corrective actions, verify application behavior, and regularly test database recovery and failover procedures.
