# Database Troubleshooting

Database troubleshooting is the systematic process of identifying, diagnosing, and resolving problems that affect database connectivity, authentication, availability, performance, data integrity, and operations.

Databases are critical components of modern applications. A database failure can affect application availability, API response times, background jobs, transactions, and business operations.

This section covers common database problems across relational and other database systems, with practical diagnostic commands and resolution strategies.

The topics include:

* Database connection failures.
* Database authentication failures.
* Database startup failures.
* Slow query performance.
* Deadlocks.
* Lock waits.
* Connection pool exhaustion.
* Database migration failures.
* Backup failures.
* Restore failures.
* Replication problems.

The examples primarily use PostgreSQL and MySQL-compatible commands where appropriate. Some troubleshooting principles also apply to other database engines.

# 🗁 Database Troubleshooting Scope

Database problems can originate from different layers of an application environment.

| Layer | Common problems |
|---|---|
| Application | Incorrect connection strings, query errors |
| Database client | Missing drivers, invalid client configuration |
| Authentication | Incorrect credentials, insufficient permissions |
| Network | DNS failures, firewall restrictions, connection timeouts |
| Database service | Service stopped, startup failure, resource exhaustion |
| Storage | Disk full, filesystem problems, storage latency |
| Query execution | Slow queries, inefficient execution plans |
| Concurrency | Deadlocks, lock waits, transaction contention |
| Connection management | Connection pool exhaustion |
| Data protection | Backup and restore failures |
| High availability | Replication lag, replica failure |

Identifying the affected layer helps narrow the investigation and prevents unnecessary changes to unrelated components.

# 🗁 Common Database Symptoms

Typical database-related symptoms include:

* Applications cannot connect to the database.
* Database authentication fails.
* Database services stop unexpectedly.
* Queries take longer than expected.
* API requests become slow.
* Transactions remain blocked.
* Deadlock errors occur.
* Connection pools reach their maximum size.
* Database migrations fail.
* Backups do not complete.
* Database restoration fails.
* Replicas fall behind the primary database.
* Disk usage increases unexpectedly.
* Database CPU or memory consumption becomes unusually high.

# 🗁 Database Troubleshooting Workflow

Use a consistent diagnostic process before applying changes.

```mermaid
flowchart TD
    A["Database Problem Reported"] --> B["Identify the Database System"]
    B --> C["Collect Error Messages and Symptoms"]
    C --> D["Check Database Service Status"]
    D --> E{"Database Running?"}
    E -->|No| F["Investigate Startup Failure"]
    E -->|Yes| G["Test Network Connectivity"]
    G --> H{"Connection Available?"}
    H -->|No| I["Check DNS, Ports and Firewall"]
    H -->|Yes| J["Verify Authentication and Permissions"]
    J --> K{"Login Successful?"}
    K -->|No| L["Correct Credentials or Access Rules"]
    K -->|Yes| M["Inspect Queries and Database Resources"]
    M --> N["Identify Root Cause"]
    N --> O["Apply Controlled Fix"]
    O --> P["Verify Application and Database"]
    P --> Q["Document Resolution"]
```

# 🗁 Initial Diagnostic Commands

Start by identifying the database software and its version.

For PostgreSQL:

```bash
psql --version
```

For MySQL:

```bash
mysql --version
```

For MariaDB:

```bash
mariadb --version
```

Check running database processes:

```bash
ps aux | grep -E 'postgres|mysqld|mariadbd'
```

Check listening database ports:

```bash
sudo ss -tulnp | grep -E '5432|3306'
```

Common default ports:

| Database | Default port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| Microsoft SQL Server | 1433 |
| MongoDB | 27017 |
| Redis | 6379 |

Check available disk space:

```bash
df -h
```

Check memory:

```bash
free -h
```

Check CPU utilization:

```bash
top
```

These commands provide an initial overview of database availability and host resource conditions.

# 🗁 PostgreSQL Diagnostic Commands

Connect to PostgreSQL:

```bash
psql -U postgres
```

Connect to a specific database:

```bash
psql -h localhost -p 5432 -U appuser -d appdb
```

Display database version:

```sql
SELECT version();
```

List databases:

```sql
\l
```

List database connections:

```sql
SELECT
    pid,
    usename,
    datname,
    client_addr,
    state,
    wait_event_type,
    wait_event
FROM pg_stat_activity;
```

Inspect active queries:

```sql
SELECT
    pid,
    usename,
    state,
    query_start,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY query_start;
```

Inspect database sizes:

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

Exit the PostgreSQL client:

```sql
\q
```

# 🗁 MySQL and MariaDB Diagnostic Commands

Connect to MySQL:

```bash
mysql -u root -p
```

Connect to a specific database:

```bash
mysql -h localhost -P 3306 -u appuser -p appdb
```

Display database version:

```sql
SELECT VERSION();
```

List databases:

```sql
SHOW DATABASES;
```

Inspect active connections:

```sql
SHOW PROCESSLIST;
```

Inspect detailed process information:

```sql
SHOW FULL PROCESSLIST;
```

Inspect server status:

```sql
SHOW GLOBAL STATUS;
```

Inspect configured connection limit:

```sql
SHOW VARIABLES LIKE 'max_connections';
```

Inspect database sizes:

```sql
SELECT
    table_schema,
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS size_mb
FROM information_schema.tables
GROUP BY table_schema
ORDER BY size_mb DESC;
```

Exit:

```sql
EXIT;
```

# 🗁 Check Database Service Status

On Linux systems using systemd, database services can be inspected through `systemctl`.

PostgreSQL:

```bash
sudo systemctl status postgresql
```

MySQL:

```bash
sudo systemctl status mysql
```

MariaDB:

```bash
sudo systemctl status mariadb
```

Start a service:

```bash
sudo systemctl start postgresql
```

Restart a service:

```bash
sudo systemctl restart postgresql
```

Enable automatic startup:

```bash
sudo systemctl enable postgresql
```

Inspect recent service logs:

```bash
sudo journalctl -u postgresql -n 100 --no-pager
```

Follow service logs:

```bash
sudo journalctl -u postgresql -f
```

Replace the service name with the appropriate database service.

# 🗁 Check Database Network Connectivity

Test whether the database port is reachable.

PostgreSQL:

```bash
nc -zv localhost 5432
```

MySQL:

```bash
nc -zv localhost 3306
```

Test a remote database:

```bash
nc -zv db.example.com 5432
```

Check DNS resolution:

```bash
getent hosts db.example.com
```

Inspect the routing table:

```bash
ip route
```

Check listening sockets:

```bash
sudo ss -tulnp
```

A successful TCP connection only confirms that the port is reachable. It does not prove that authentication, authorization, or SQL operations will succeed.

# 🗁 Inspect Database Logs

Database logs provide important information about startup failures, connection errors, query problems, authentication failures, and resource constraints.

PostgreSQL service logs:

```bash
sudo journalctl -u postgresql -n 100 --no-pager
```

MySQL service logs:

```bash
sudo journalctl -u mysql -n 100 --no-pager
```

MariaDB service logs:

```bash
sudo journalctl -u mariadb -n 100 --no-pager
```

Common log messages include:

* Connection refused.
* Authentication failed.
* Too many connections.
* Database does not exist.
* Permission denied.
* Disk is full.
* Deadlock detected.
* Lock wait timeout exceeded.
* Recovery in progress.
* Replication connection failure.

For application-side database problems, inspect application logs as well. The database may be operating normally while the application uses an incorrect connection configuration.

# 🗁 Common Database Error Categories

| Error category | Typical symptom | Troubleshooting direction |
|---|---|---|
| Connection failure | Application cannot connect | Check service, network and port |
| Authentication failure | Login rejected | Verify credentials and authentication rules |
| Startup failure | Database service will not start | Inspect service logs and configuration |
| Query performance | Slow SQL execution | Examine execution plans and indexes |
| Deadlock | Transaction aborted | Inspect transaction dependencies |
| Lock wait | Queries remain blocked | Identify blocking transactions |
| Connection pool exhaustion | No available application connections | Inspect pool usage and connection lifecycle |
| Migration failure | Schema changes do not complete | Inspect migration state and permissions |
| Backup failure | Backup operation exits unsuccessfully | Check storage, permissions and database access |
| Restore failure | Backup cannot be restored | Validate backup, format and target database |
| Replication problem | Replica is delayed or disconnected | Inspect replication status and network connectivity |

# 🗁 Database Monitoring Fundamentals

Monitoring helps detect database problems before they cause major application failures.

Important monitoring metrics include:

| Metric | What it indicates |
|---|---|
| Active connections | Current database workload |
| Connection utilization | How close the system is to its connection limit |
| Query execution time | SQL performance |
| Slow query count | Frequency of expensive queries |
| CPU utilization | Processing demand |
| Memory utilization | Memory pressure |
| Disk utilization | Storage consumption |
| Disk I/O latency | Storage performance |
| Transaction rate | Database activity |
| Lock waits | Concurrency contention |
| Deadlock count | Transaction conflicts |
| Replication lag | Delay between primary and replica |
| Cache hit ratio | Effectiveness of database caching |
| Backup status | Data protection health |

Monitoring should include both database-level and application-level metrics.

# 🗁 Database Troubleshooting Best Practices

* Collect the exact error message before making changes.
* Identify the database engine and version.
* Verify database service availability.
* Check DNS and network connectivity.
* Confirm credentials and permissions.
* Inspect database and application logs.
* Monitor CPU, memory, disk space, and I/O.
* Use execution plans to investigate slow queries.
* Avoid terminating sessions without understanding their transactions.
* Avoid changing database configuration without measuring the impact.
* Keep database backups and test restoration procedures.
* Use transactions for related data modifications.
* Monitor connection pools.
* Document database changes and incident resolutions.
* Test changes in a non-production environment when possible.
* Preserve evidence before restarting or modifying a failing production database.

# 🗁 Database Incident Documentation

Record database incidents consistently so that recurring problems can be identified and prevented.

Recommended incident fields:

| Field | Description |
|---|---|
| Incident ID | Unique incident reference |
| Detection date | When the problem was identified |
| Database system | PostgreSQL, MySQL, MariaDB, or another engine |
| Environment | Development, staging, or production |
| Affected database | Database name or service |
| Application | Affected application or service |
| Error message | Exact error or symptom |
| Root cause | Confirmed underlying cause |
| Resolution | Corrective action |
| Verification | Tests performed after resolution |
| Follow-up | Preventive or monitoring improvements |

Do not include database passwords, access tokens, private keys, or other sensitive credentials in incident records.

# 🗁 Section Contents

The Database Troubleshooting section contains the following documents:

* `01-connection-failure.md` — Diagnose database connection errors, unavailable services, network failures, and connection timeouts.
* `02-authentication-failure.md` — Investigate invalid credentials, authentication configuration, and database access restrictions.
* `03-database-not-starting.md` — Troubleshoot database service startup failures, configuration problems, and recovery errors.
* `04-query-performance.md` — Diagnose slow SQL queries, inefficient execution plans, indexing problems, and resource bottlenecks.
* `05-deadlock.md` — Understand database deadlocks, identify conflicting transactions, and reduce recurring deadlocks.
* `06-lock-wait.md` — Investigate blocked queries, long-running transactions, and lock contention.
* `07-connection-pool-exhausted.md` — Diagnose exhausted application connection pools and improve connection lifecycle management.
* `08-migration-failure.md` — Troubleshoot failed schema migrations, migration conflicts, and database versioning problems.
* `09-backup-failure.md` — Investigate failed database backups, storage problems, and backup validation.
* `10-restore-failure.md` — Diagnose database restoration failures and recover databases from valid backups.
* `11-replication-problem.md` — Troubleshoot database replication failures, connection issues, and replication lag.

# 🗁 Summary

Effective database troubleshooting requires investigating the application, database client, authentication, network, database service, storage, query execution, and concurrency layers.

A structured process helps isolate the root cause while reducing unnecessary production changes.

The following documents provide focused procedures for diagnosing and resolving individual database problems.
