# PostgreSQL Monitoring

PostgreSQL monitoring is the process of observing database activity, resource consumption, query performance, server health, and operational behavior.

Monitoring helps database administrators understand how a PostgreSQL server performs and identify problems before they affect applications.

It provides visibility into:

* Active database connections.
* Running and waiting queries.
* Transaction activity.
* Lock contention and deadlocks.
* Database size and growth.
* Cache utilization.
* Table and index activity.
* Vacuum and analyze operations.
* Replication health.
* CPU, memory, disk, and network utilization.
* Server availability and uptime.

PostgreSQL provides built-in monitoring views, statistics functions, progress reporting views, and extensions that can be integrated with external monitoring platforms.

# 🗁 PostgreSQL Monitoring Architecture

PostgreSQL monitoring combines database-level statistics with operating-system and infrastructure metrics.

A typical monitoring architecture looks like this:

```text
                 Applications
                      |
                      v
               PostgreSQL Server
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Statistics   Activity    Progress
        Views       Views       Views
          |           |           |
          +-----------+-----------+
                      |
                      v
              Monitoring Agent
                      |
                      v
             Monitoring Platform
                      |
             +--------+--------+
             |                 |
             v                 v
          Dashboard          Alerts
```

Database statistics explain what happens inside PostgreSQL, while operating-system metrics explain how the underlying infrastructure behaves.

Both perspectives are necessary for effective monitoring.

# 🗁 PostgreSQL Monitoring Views

PostgreSQL provides several system views for monitoring server activity.

Important views include:

| View | Purpose |
| --- | --- |
| `pg_stat_activity` | Active and recent database sessions |
| `pg_stat_database` | Database-level statistics |
| `pg_stat_user_tables` | User table activity |
| `pg_stat_user_indexes` | User index activity |
| `pg_stat_database_conflicts` | Recovery conflicts |
| `pg_stat_replication` | Connected replication standbys |
| `pg_stat_wal` | WAL generation statistics |
| `pg_locks` | Current locks |
| `pg_stat_bgwriter` | Background writer statistics |
| `pg_stat_io` | I/O statistics |
| `pg_stat_progress_vacuum` | VACUUM progress |
| `pg_stat_progress_create_index` | Index creation progress |

The availability and exact columns of some views depend on the PostgreSQL version.

# 🗁 Monitor Active Connections

The `pg_stat_activity` view provides information about database sessions and their current activity.

Example:

```sql
SELECT
    pid,
    usename,
    datname,
    application_name,
    client_addr,
    state,
    backend_start,
    query_start,
    state_change
FROM pg_stat_activity
ORDER BY backend_start;
```

Important columns:

| Column | Description |
| --- | --- |
| `pid` | Server process ID |
| `usename` | Connected role |
| `datname` | Connected database |
| `application_name` | Client application name |
| `client_addr` | Client IP address |
| `state` | Session state |
| `backend_start` | Session start time |
| `query_start` | Current query start time |
| `state_change` | Last state change time |

Common session states:

* `active`: Executing a query.
* `idle`: Waiting for a new client command.
* `idle in transaction`: Waiting while a transaction remains open.
* `idle in transaction (aborted)`: An aborted transaction remains open.
* `fastpath function call`: Executing a fast-path function.
* `disabled`: Activity tracking is disabled for the backend.

Monitoring idle-in-transaction sessions is particularly important because they can retain locks and prevent dead tuple cleanup.

# 🗁 Monitor Connection Counts

Inspect connection counts grouped by database and state:

```sql
SELECT
    datname,
    state,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY datname, state
ORDER BY datname, state;
```

Count connections by role:

```sql
SELECT
    usename,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY usename
ORDER BY connection_count DESC;
```

Count all sessions:

```sql
SELECT COUNT(*)
FROM pg_stat_activity;
```

Inspect the configured connection limit:

```sql
SHOW max_connections;
```

Inspect reserved superuser connection slots:

```sql
SHOW superuser_reserved_connections;
```

A high connection count can indicate:

* Application connection leaks.
* Missing connection pooling.
* Excessive application concurrency.
* Idle sessions that are not being reused efficiently.

# 🗁 Monitor Long-Running Queries

Long-running queries can consume resources and affect application responsiveness.

Example:

```sql
SELECT
    pid,
    usename,
    datname,
    now() - query_start AS duration,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state = 'active'
  AND query_start IS NOT NULL
ORDER BY duration DESC;
```

Filter queries running longer than one minute:

```sql
SELECT
    pid,
    now() - query_start AS duration,
    query
FROM pg_stat_activity
WHERE state = 'active'
  AND now() - query_start > INTERVAL '1 minute';
```

Long-running queries are not automatically problematic.

For example, analytical queries and reporting jobs may legitimately run for several minutes.

Investigate query duration alongside execution plans, resource consumption, and application requirements.

# 🗁 Monitor Idle Transactions

Idle transactions can cause serious database maintenance and concurrency problems.

Inspect sessions idle inside transactions:

```sql
SELECT
    pid,
    usename,
    datname,
    now() - xact_start AS transaction_duration,
    state,
    state_change,
    query
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%'
ORDER BY xact_start;
```

Potential consequences include:

* Retained locks.
* Delayed vacuum cleanup.
* Increased table bloat.
* Long-running snapshots.
* Transaction ID wraparound pressure.

Applications should keep transactions short and avoid waiting for user interaction while a transaction remains open.

# 🗁 Cancel and Terminate Sessions

PostgreSQL provides functions for controlling backend processes.

Cancel the current query:

```sql
SELECT pg_cancel_backend(12345);
```

Terminate a backend session:

```sql
SELECT pg_terminate_backend(12345);
```

The PID must identify the intended backend.

Difference:

| Function | Behavior |
| --- | --- |
| `pg_cancel_backend()` | Requests cancellation of the current query |
| `pg_terminate_backend()` | Terminates the backend session |

Use these functions carefully because terminating a session can abort its active transaction.

Sufficient privileges are required to control other users' sessions.

# 🗁 Monitor Database Statistics

The `pg_stat_database` view provides database-level statistics.

Example:

```sql
SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_read,
    blks_hit,
    tup_returned,
    tup_fetched,
    tup_inserted,
    tup_updated,
    tup_deleted
FROM pg_stat_database
ORDER BY datname;
```

Important columns:

| Column | Description |
| --- | --- |
| `numbackends` | Current connected backends for the database |
| `xact_commit` | Committed transactions |
| `xact_rollback` | Rolled-back transactions |
| `blks_read` | Disk blocks read by the database |
| `blks_hit` | Blocks found in PostgreSQL shared buffers |
| `tup_returned` | Rows returned by sequential scans |
| `tup_fetched` | Rows fetched through index scans |
| `tup_inserted` | Inserted rows |
| `tup_updated` | Updated rows |
| `tup_deleted` | Deleted rows |

These counters are useful for understanding workload behavior.

# 🗁 Cache Hit Ratio

PostgreSQL tracks blocks found in shared buffers and blocks that required reading into shared buffers.

A commonly used database-level cache hit ratio is:

```sql
SELECT
    datname,
    ROUND(
        100.0 * blks_hit /
        NULLIF(blks_hit + blks_read, 0),
        2
    ) AS cache_hit_ratio
FROM pg_stat_database
WHERE datname IS NOT NULL;
```

A higher ratio can indicate effective caching.

However, `blks_read` does not necessarily mean a physical disk read because the operating-system cache may satisfy the read.

A cache hit ratio should not be treated as a complete measure of database performance.

Investigate it alongside query latency, workload characteristics, memory pressure, and actual I/O metrics.

# 🗁 Monitor Table Statistics

The `pg_stat_user_tables` view provides table-level activity statistics.

Example:

```sql
SELECT
    schemaname,
    relname,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_tup_ins,
    n_tup_upd,
    n_tup_del,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

Important columns:

| Column | Description |
| --- | --- |
| `seq_scan` | Sequential scans |
| `seq_tup_read` | Rows examined through sequential scans |
| `idx_scan` | Index scans |
| `idx_tup_fetch` | Live rows fetched through index scans |
| `n_tup_ins` | Inserted rows |
| `n_tup_upd` | Updated rows |
| `n_tup_del` | Deleted rows |
| `n_live_tup` | Estimated live rows |
| `n_dead_tup` | Estimated dead rows |

These statistics can help identify tables with heavy sequential scanning, frequent updates, or significant dead tuple accumulation.

# 🗁 Monitor Index Statistics

PostgreSQL provides index activity through `pg_stat_user_indexes`.

Example:

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

Important columns:

| Column | Description |
| --- | --- |
| `idx_scan` | Number of index scans |
| `idx_tup_read` | Index entries returned |
| `idx_tup_fetch` | Live table rows fetched through the index |

Indexes with low scan counts may deserve investigation.

However, a low scan count does not automatically mean an index is unnecessary.

An index might support:

* Unique constraints.
* Primary keys.
* Foreign keys.
* Rare but important queries.
* Operational maintenance.

Consider query plans and application requirements before removing indexes.

# 🗁 Monitor Table and Index Sizes

Use PostgreSQL size functions to inspect database storage.

Inspect database sizes:

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

Inspect table sizes:

```sql
SELECT
    schemaname,
    relname,
    pg_size_pretty(
        pg_total_relation_size(
            schemaname || '.' || relname
        )
    ) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(
    schemaname || '.' || relname
) DESC;
```

Inspect table, index, and total relation sizes:

```sql
SELECT
    schemaname,
    relname,
    pg_size_pretty(pg_relation_size(relid)) AS table_size,
    pg_size_pretty(pg_indexes_size(relid)) AS indexes_size,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

These measurements help identify large relations and track storage growth.

# 🗁 Monitor Locks

PostgreSQL uses locks to coordinate concurrent database operations.

Inspect current locks:

```sql
SELECT
    locktype,
    database,
    relation,
    pid,
    mode,
    granted
FROM pg_locks
ORDER BY pid;
```

Important columns:

* `locktype`: Type of locked resource.
* `database`: Database object identifier.
* `relation`: Relation object identifier where applicable.
* `pid`: Backend process ID.
* `mode`: Requested lock mode.
* `granted`: Whether the lock has been acquired.

A lock with `granted = false` indicates that the process is waiting for that lock.

# 🗁 Identify Blocking Sessions

Use `pg_blocking_pids()` to identify sessions blocking another backend.

Example:

```sql
SELECT
    waiting.pid AS waiting_pid,
    waiting.usename AS waiting_user,
    blocking.pid AS blocking_pid,
    blocking.usename AS blocking_user,
    waiting.query AS waiting_query,
    blocking.query AS blocking_query
FROM pg_stat_activity AS waiting
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(waiting.pid)) AS blocker(pid)
JOIN pg_stat_activity AS blocking
    ON blocking.pid = blocker.pid;
```

This query helps identify:

* Waiting sessions.
* Blocking sessions.
* Queries involved in lock contention.

For complex locking problems, inspect `pg_locks` alongside `pg_stat_activity`.

# 🗁 Monitor Deadlocks

Inspect deadlock-related database statistics:

```sql
SELECT
    datname,
    deadlocks,
    conflicts
FROM pg_stat_database
WHERE datname IS NOT NULL;
```

The `deadlocks` counter records detected deadlocks.

The `conflicts` counter records recovery conflicts on standby servers, not ordinary primary-server lock contention.

Deadlock events should also be investigated through server logs.

The SQLSTATE associated with a deadlock is `40P01`.

# 🗁 Monitor Vacuum Activity

PostgreSQL uses VACUUM to reclaim dead tuple space for reuse and maintain transaction visibility.

Inspect table maintenance statistics:

```sql
SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

Inspect active VACUUM operations:

```sql
SELECT
    pid,
    datname,
    relid::regclass AS table_name,
    phase,
    heap_blks_total,
    heap_blks_scanned,
    heap_blks_vacuumed,
    index_vacuum_count
FROM pg_stat_progress_vacuum;
```

These views help identify tables that may require maintenance investigation.

A high dead tuple estimate does not automatically indicate a problem. Consider table activity, autovacuum settings, relation size, and the duration of old transactions.

# 🗁 Monitor ANALYZE Activity

ANALYZE collects table statistics used by the query planner.

Inspect analyze statistics:

```sql
SELECT
    schemaname,
    relname,
    last_analyze,
    last_autoanalyze,
    analyze_count,
    autoanalyze_count,
    n_mod_since_analyze
FROM pg_stat_user_tables
ORDER BY n_mod_since_analyze DESC;
```

The `n_mod_since_analyze` column estimates modifications since the last analyze operation.

This information helps identify tables whose planner statistics may be outdated.

# 🗁 Monitor Index Creation Progress

PostgreSQL provides `pg_stat_progress_create_index` for monitoring index creation operations.

Example:

```sql
SELECT
    pid,
    datname,
    relid::regclass AS table_name,
    index_relid::regclass AS index_name,
    command,
    phase,
    lockers_total,
    lockers_done,
    blocks_total,
    blocks_done,
    tuples_total,
    tuples_done
FROM pg_stat_progress_create_index;
```

This is particularly useful for large index creation operations.

The reported progress depends on the current phase and operation type.

Not every progress column is meaningful during every phase.

# 🗁 Monitor Replication

PostgreSQL supports streaming replication between primary and standby servers.

On a primary server, inspect connected replication clients:

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    sync_state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn
FROM pg_stat_replication;
```

Important fields:

| Field | Description |
| --- | --- |
| `state` | Replication connection state |
| `sync_state` | Synchronous replication status |
| `sent_lsn` | WAL position sent |
| `write_lsn` | WAL position written by standby |
| `flush_lsn` | WAL position flushed by standby |
| `replay_lsn` | WAL position replayed by standby |

Inspect replication lag estimates:

```sql
SELECT
    application_name,
    state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

These lag fields are useful for recent replication activity but can become NULL when no recent measurable activity exists.

# 🗁 Monitor WAL Statistics

Write-Ahead Logging records database changes before they are applied to the main data files.

Inspect WAL statistics:

```sql
SELECT *
FROM pg_stat_wal;
```

Important fields include:

* `wal_records`: WAL records generated.
* `wal_fpi`: Full-page images generated.
* `wal_bytes`: Total WAL bytes generated.
* `wal_buffers_full`: Number of times WAL buffers became full.
* `wal_write`: WAL write operations.
* `wal_sync`: WAL synchronization operations.

Inspect WAL configuration:

```sql
SHOW wal_level;
SHOW max_wal_size;
SHOW min_wal_size;
SHOW checkpoint_timeout;
SHOW checkpoint_completion_target;
```

WAL statistics are useful for investigating write activity, checkpoint behavior, and replication-related workloads.

# 🗁 Monitor I/O Activity

PostgreSQL provides `pg_stat_io` in PostgreSQL 16 and later.

Example:

```sql
SELECT *
FROM pg_stat_io;
```

This view provides I/O statistics grouped by backend type, object, and context.

It can help investigate:

* Read operations.
* Write operations.
* Extends.
* Cache evictions.
* I/O timing.
* Relation and temporary-file activity.

Inspect the available columns:

```sql
SELECT column_name
FROM information_schema.columns
WHERE table_name = 'pg_stat_io'
ORDER BY ordinal_position;
```

I/O timing collection depends on the relevant tracking configuration.

# 🗁 Monitor Background Writer Activity

PostgreSQL uses background processes to manage dirty buffers and database writes.

Inspect background writer statistics:

```sql
SELECT *
FROM pg_stat_bgwriter;
```

In PostgreSQL 17 and later, checkpoint statistics are exposed separately through `pg_stat_checkpointer`.

Example:

```sql
SELECT *
FROM pg_stat_checkpointer;
```

The exact monitoring views depend on the PostgreSQL version.

These statistics help investigate checkpoint activity, background writes, and buffer management.

# 🗁 Monitor Database Availability

PostgreSQL provides `pg_isready` to check whether a server is accepting connections.

Example:

```bash
pg_isready
```

Specify a host and port:

```bash
pg_isready -h localhost -p 5432
```

Specify a database and user:

```bash
pg_isready -h localhost -p 5432 -d company_db -U app_user
```

Typical output:

```text
localhost:5432 - accepting connections
```

`pg_isready` checks connection status. It does not verify that a particular role has permission to access a database or execute queries.

# 🗁 Monitor Server Uptime

PostgreSQL provides `pg_postmaster_start_time()`.

Example:

```sql
SELECT
    pg_postmaster_start_time() AS server_started_at,
    now() - pg_postmaster_start_time() AS server_uptime;
```

This helps identify the last server startup time and approximate uptime.

A restart may indicate planned maintenance, configuration changes, a crash, or failover activity.

# 🗁 Statistics Reset and Interpretation

PostgreSQL statistics are generally cumulative counters.

Inspect the statistics reset timestamp:

```sql
SELECT
    datname,
    stats_reset
FROM pg_stat_database;
```

Statistics can be reset through administrative functions such as:

```sql
SELECT pg_stat_reset();
```

Database-specific statistics can also be reset using appropriate reset functions.

Resetting statistics affects monitoring baselines and historical comparisons.

Important considerations:

* Statistics counters are not necessarily lifetime totals.
* Some statistics are estimates.
* Statistics can be reset.
* Monitoring should compare values over time.
* A counter's absolute value is often less useful than its rate of change.
* PostgreSQL statistics collection and snapshot behavior depend on the view and server version.

Avoid resetting production statistics merely to make dashboards appear cleaner.

# 🗁 Monitoring Extensions

PostgreSQL extensions can provide additional monitoring capabilities.

**pg_stat_statements**

Tracks planning and execution statistics for SQL statements.

Enable it through the server configuration where required:

```conf
shared_preload_libraries = 'pg_stat_statements'
```

After the required restart, install the extension in the target database:

```sql
CREATE EXTENSION pg_stat_statements;
```

Inspect frequently executed queries:

```sql
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

The available columns depend on the PostgreSQL version.

**auto_explain**

Can automatically log execution plans for statements that exceed configured thresholds.

Example configuration:

```conf
session_preload_libraries = 'auto_explain'
```

Example settings:

```sql
LOAD 'auto_explain';

SET auto_explain.log_min_duration = '1s';
SET auto_explain.log_analyze = on;
```

Using execution analysis can add overhead. Choose settings carefully for production workloads.

**pgstattuple**

Provides information about tuple-level storage and relation bloat.

Example:

```sql
CREATE EXTENSION pgstattuple;
```

Inspect a table:

```sql
SELECT *
FROM pgstattuple('employees');
```

This extension provides deeper storage diagnostics than ordinary table statistics.

# 🗁 External Monitoring Platforms

PostgreSQL can be integrated with external monitoring platforms.

Common options include:

| Tool | Purpose |
| --- | --- |
| Prometheus | Time-series metrics collection |
| Grafana | Dashboards and visualization |
| postgres_exporter | Exposes PostgreSQL metrics to Prometheus |
| pgwatch | PostgreSQL monitoring and performance analysis |
| Datadog | Database and infrastructure monitoring |
| Zabbix | Infrastructure and database monitoring |
| Percona Monitoring and Management | Database monitoring and analysis |

A common monitoring stack is:

```text
PostgreSQL
    |
    v
postgres_exporter
    |
    v
Prometheus
    |
    v
Grafana
```

This architecture allows PostgreSQL metrics to be collected, stored, visualized, and used for alerting.

# 🗁 Important Monitoring Metrics

A practical PostgreSQL monitoring system should track several categories.

| Category | Metrics |
| --- | --- |
| Availability | Server status, uptime |
| Connections | Active sessions, idle sessions, connection saturation |
| Queries | Query duration, execution count, slow queries |
| Transactions | Commits, rollbacks, transaction age |
| Locks | Waiting sessions, blocking sessions, deadlocks |
| Storage | Database size, table growth, free disk space |
| Cache | Shared buffer activity, cache hit ratio |
| I/O | Reads, writes, I/O timing |
| Maintenance | Dead tuples, autovacuum, analyze activity |
| Replication | WAL lag, replay lag, standby state |
| WAL | WAL generation, checkpoints |
| Resources | CPU, memory, disk utilization, network activity |

Database-level metrics should be correlated with operating-system and application-level measurements.

# 🗁 Monitoring Best Practices

* Monitor availability continuously.
* Track connection counts and connection saturation.
* Identify long-running queries and idle transactions.
* Monitor lock waits and deadlocks.
* Track database, table, and index growth.
* Monitor dead tuples and autovacuum activity.
* Inspect query statistics using pg_stat_statements.
* Monitor replication health and standby lag.
* Track WAL generation and checkpoint behavior.
* Monitor disk space before it becomes critical.
* Use dashboards to identify trends.
* Configure alerts around meaningful thresholds.
* Compare statistics over time instead of relying only on absolute counters.
* Use a dedicated monitoring role with limited privileges.
* Keep monitoring overhead under control.
* Test alerting and recovery procedures regularly.
* Correlate database metrics with application and infrastructure metrics.

# 🗁 Practical Exercises

**Exercise: Connection Monitoring**

* Query `pg_stat_activity`.
* Count active and idle sessions.
* Group connections by role.
* Identify idle-in-transaction sessions.
* Compare current connections with max_connections.

**Exercise: Query Monitoring**

* Identify long-running queries.
* Inspect their execution states.
* Identify waiting events.
* Find queries that are blocked by other sessions.
* Test query cancellation in a development environment.

**Exercise: Database Statistics**

* Query `pg_stat_database`.
* Inspect commits and rollbacks.
* Calculate cache hit ratios.
* Monitor changes over time.
* Explain why a high cache hit ratio is not sufficient evidence of good performance.

**Exercise: Table and Index Monitoring**

* Inspect `pg_stat_user_tables`.
* Identify tables with frequent sequential scans.
* Inspect index usage statistics.
* Compare table and index sizes.
* Investigate potentially unused indexes.

**Exercise: Maintenance Monitoring**

* Inspect dead tuple estimates.
* Inspect the last vacuum and analyze timestamps.
* Monitor an active VACUUM operation.
* Inspect autovacuum activity.
* Investigate a table with outdated statistics.

**Exercise: Lock Monitoring**

* Open two database sessions.
* Create a lock conflict.
* Identify the waiting backend.
* Find the blocking backend.
* Cancel or terminate the appropriate session in a test environment.

**Exercise: Replication Monitoring**

* Configure a test primary and standby.
* Inspect `pg_stat_replication`.
* Generate database writes.
* Observe replication progress.
* Investigate lag metrics.

**Exercise: External Monitoring**

* Install a PostgreSQL metrics exporter in a test environment.
* Configure Prometheus to scrape metrics.
* Connect Grafana to Prometheus.
* Create a dashboard for connections and database activity.
* Configure an alert for connection saturation.

# 🗁 Knowledge Check

* What is PostgreSQL monitoring?
* Which view provides information about active sessions?
* How can you identify idle-in-transaction sessions?
* What is the difference between canceling and terminating a backend?
* What does pg_stat_database provide?
* How is the shared buffer cache hit ratio calculated?
* Why should cache hit ratio not be used as the only performance metric?
* What is the purpose of pg_stat_user_tables?
* How can you identify potentially unused indexes?
* How can you inspect table and index sizes?
* What is pg_locks?
* How does pg_blocking_pids() help identify blocking sessions?
* How can deadlocks be monitored?
* What does pg_stat_progress_vacuum provide?
* How can index creation progress be monitored?
* What information is available through pg_stat_replication?
* What does pg_stat_wal provide?
* Which PostgreSQL version introduced pg_stat_io?
* What is the purpose of pg_isready?
* How can PostgreSQL uptime be inspected?
* Why should statistics be compared over time?
* What does pg_stat_statements track?
* How can PostgreSQL metrics be integrated with Prometheus and Grafana?

# 🗁 Key Takeaways

* PostgreSQL provides built-in statistics and monitoring views.
* `pg_stat_activity` is essential for session and query monitoring.
* `pg_stat_database` provides database-level workload statistics.
* Table and index statistics help identify workload patterns.
* `pg_locks` and `pg_blocking_pids()` help diagnose concurrency problems.
* Progress views expose maintenance and index-building activity.
* Replication and WAL statistics help monitor standby health.
* `pg_isready` checks server connection readiness.
* Extensions such as pg_stat_statements provide deeper query insights.
* External platforms such as Prometheus and Grafana provide centralized monitoring and visualization.
* Effective monitoring combines database, operating-system, and application metrics.

# 🗁 Further Reading

* [PostgreSQL Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL Progress Reporting](https://www.postgresql.org/docs/current/progress-reporting.html)
* [PostgreSQL System Information Functions](https://www.postgresql.org/docs/current/functions-info.html)
* [PostgreSQL pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
* [PostgreSQL pg_isready](https://www.postgresql.org/docs/current/app-pg-isready.html)
* [Prometheus Documentation](https://prometheus.io/docs/)
* [Grafana Documentation](https://grafana.com/docs/)
* [postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
