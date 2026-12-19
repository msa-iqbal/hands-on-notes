# PostgreSQL Logging

PostgreSQL logging records database server events, SQL statements, errors, warnings, and operational information.

Logging is an essential part of database administration because it helps administrators:

* Diagnose database errors.
* Investigate failed queries.
* Monitor database activity.
* Identify slow SQL statements.
* Detect authentication failures.
* Troubleshoot performance problems.
* Audit database operations.
* Investigate unexpected server behavior.
* Maintain operational visibility.

PostgreSQL provides flexible logging configuration through `postgresql.conf`, with several options for controlling log destinations, formats, severity levels, and log rotation.

# 🗁 PostgreSQL Logging Architecture

PostgreSQL generates log messages through its server processes.

Depending on the configuration, messages can be written to:

* Standard error (`stderr`).
* CSV log files.
* JSON log files.
* The system logging service through syslog.
* Windows Event Log on supported systems.

The PostgreSQL logging collector can capture server messages and write them into log files.

A simplified logging flow:

```text
Client Applications
        |
        v
PostgreSQL Server
        |
        v
Server Processes
        |
        v
Logging System
        |
        +------------------+
        |                  |
        v                  v
Logging Collector      Syslog / Event Log
        |
        v
PostgreSQL Log Files
        |
        v
Monitoring and Analysis
```

The logging collector is optional. PostgreSQL can also write messages directly to standard error, allowing the operating system or service manager to collect them.

# 🗁 Logging Configuration

Logging settings are primarily configured in `postgresql.conf`.

Inspect important logging settings:

```sql
SELECT
    name,
    setting,
    unit,
    context
FROM pg_settings
WHERE name LIKE 'log%'
ORDER BY name;
```

Inspect the current log destination:

```sql
SHOW log_destination;
```

Inspect whether the logging collector is enabled:

```sql
SHOW logging_collector;
```

Inspect the log directory:

```sql
SHOW log_directory;
```

Inspect the log filename pattern:

```sql
SHOW log_filename;
```

# 🗁 Logging Collector

The `logging_collector` parameter enables PostgreSQL's built-in logging collector.

Example:

```conf
logging_collector = on
```

When enabled, the collector captures server messages sent to standard error and writes them to configured log files.

The collector supports:

* Log file creation.
* Log rotation.
* Filename patterns.
* CSV log output.
* JSON log output where supported.

Important: `logging_collector` is a startup-only setting. Enabling or disabling it requires a server restart.

Inspect its current value:

```sql
SHOW logging_collector;
```

# 🗁 Log Destination

The `log_destination` parameter controls where PostgreSQL sends log messages.

Example:

```conf
log_destination = 'stderr'
```

Multiple destinations can be configured where supported:

```conf
log_destination = 'stderr,csvlog'
```

Common destinations:

| Destination | Description |
| --- | --- |
| `stderr` | Writes messages to standard error |
| `csvlog` | Writes structured CSV log files |
| `jsonlog` | Writes structured JSON log files where supported |
| `syslog` | Sends messages to the system logging service |
| `eventlog` | Sends messages to Windows Event Log on supported systems |

`csvlog` and `jsonlog` require the logging collector.

# 🗁 Log Directory

The `log_directory` parameter specifies where collected log files are stored.

Example:

```conf
log_directory = 'log'
```

A relative path is resolved relative to the PostgreSQL data directory.

An absolute path can also be used:

```conf
log_directory = '/var/log/postgresql'
```

The PostgreSQL server process must have the necessary filesystem permissions.

Inspect the current setting:

```sql
SHOW log_directory;
```

# 🗁 Log Filename

The `log_filename` parameter controls the filename pattern for collected logs.

Example:

```conf
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
```

Common filename pattern variables:

| Pattern | Meaning |
| --- | --- |
| `%Y` | Four-digit year |
| `%m` | Month |
| `%d` | Day of month |
| `%H` | Hour |
| `%M` | Minute |
| `%S` | Second |
| `%a` | Abbreviated weekday |
| `%A` | Full weekday |

Example daily filename:

```conf
log_filename = 'postgresql-%Y-%m-%d.log'
```

Example hourly filename:

```conf
log_filename = 'postgresql-%Y-%m-%d-%H.log'
```

Filename patterns help organize logs by date and time.

# 🗁 Log Rotation

Log rotation creates new log files periodically or when a log file reaches a configured size.

PostgreSQL supports time-based and size-based rotation.

**Time-Based Rotation**

```conf
log_rotation_age = 1d
```

This requests rotation after approximately one day.

**Size-Based Rotation**

```conf
log_rotation_size = 100MB
```

This requests rotation after the log reaches approximately 100 MB.

Disable time-based rotation:

```conf
log_rotation_age = 0
```

Disable size-based rotation:

```conf
log_rotation_size = 0
```

When both are enabled, rotation can occur when either condition is reached.

# 🗁 Retaining Log Files

The `log_truncate_on_rotation` parameter controls whether an existing log file is truncated when a rotation occurs and the generated filename already exists.

Example:

```conf
log_truncate_on_rotation = on
```

This is useful with recurring filename patterns such as daily logs.

For example:

```conf
log_filename = 'postgresql-%a.log'
log_rotation_age = 1d
log_truncate_on_rotation = on
```

With this configuration, the same weekday filename can be reused and truncated during rotation.

When truncation is disabled, PostgreSQL generally appends to an existing file with the generated filename.

This setting does not automatically delete old log files.

Log retention and archival policies must be managed separately.

# 🗁 Log Message Severity

PostgreSQL provides severity levels that determine which messages are reported.

Common levels include:

| Level | Description |
| --- | --- |
| `DEBUG5` | Most detailed debugging information |
| `DEBUG4` | Detailed debugging information |
| `DEBUG3` | Debugging information |
| `DEBUG2` | Debugging information |
| `DEBUG1` | Less detailed debugging information |
| `INFO` | Informational messages |
| `NOTICE` | Notice messages |
| `WARNING` | Warning messages |
| `ERROR` | Errors |
| `LOG` | Operational log messages |
| `FATAL` | Errors that terminate the current session |
| `PANIC` | Severe errors that can terminate server processes |

The configured logging threshold determines which messages are emitted.

# 🗁 log_min_messages

Controls the minimum severity level sent to the server log.

Example:

```conf
log_min_messages = warning
```

This records warning-level and more severe messages.

Other examples:

```conf
log_min_messages = error
```

```conf
log_min_messages = info
```

```conf
log_min_messages = debug1
```

The appropriate setting depends on the required diagnostic detail and expected log volume.

# 🗁 log_min_error_statement

Controls whether SQL statements associated with errors are included in the server log.

Example:

```conf
log_min_error_statement = error
```

This logs the failing statement for error-level and more severe events.

Another example:

```conf
log_min_error_statement = warning
```

This captures statements associated with warnings and more severe messages.

This setting is useful when investigating application errors.

# 🗁 log_statement

Controls which SQL statements PostgreSQL logs.

Supported values:

| Value | Description |
| --- | --- |
| `none` | Does not log statements through this setting |
| `ddl` | Logs data definition statements |
| `mod` | Logs data modification statements and DDL |
| `all` | Logs all SQL statements |

Example:

```conf
log_statement = 'ddl'
```

This records statements such as:

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    name TEXT
);
```

Another example:

```conf
log_statement = 'mod'
```

This records operations such as:

```sql
INSERT INTO employees
VALUES (1, 'Alice');

UPDATE employees
SET name = 'Bob'
WHERE id = 1;

DELETE FROM employees
WHERE id = 1;
```

Logging every statement can generate substantial log volume and may expose sensitive query information.

# 🗁 Slow Query Logging

PostgreSQL can log statements that exceed a specified execution duration.

Use `log_min_duration_statement`.

Example:

```conf
log_min_duration_statement = 1000
```

This logs statements that take at least 1000 milliseconds.

Log statements taking at least five seconds:

```conf
log_min_duration_statement = 5000
```

Disable duration-based logging:

```conf
log_min_duration_statement = -1
```

Log all completed statements regardless of duration:

```conf
log_min_duration_statement = 0
```

This is particularly useful for identifying slow queries in production.

# 🗁 log_min_duration_sample

PostgreSQL supports sampled slow-query logging through `log_min_duration_sample`.

Example:

```conf
log_min_duration_sample = 1000
log_statement_sample_rate = 0.1
```

This configures sampling for statements meeting the duration threshold.

The sample rate determines the fraction of qualifying statements selected for logging.

Sampling can reduce log volume in systems with frequent repeated queries.

# 🗁 log_duration

The `log_duration` setting controls whether the duration of completed statements is logged.

Example:

```conf
log_duration = on
```

This logs statement duration information.

Unlike `log_min_duration_statement`, it does not provide the same duration-threshold filtering.

Depending on other logging settings, the statement text may be recorded separately.

# 🗁 Connection Logging

PostgreSQL can log connection establishment and termination events.

Enable connection logging:

```conf
log_connections = on
```

Enable disconnection logging:

```conf
log_disconnections = on
```

These settings are useful for investigating:

* Unexpected database connections.
* Frequent connection creation.
* Application connection problems.
* Session duration.
* Connection lifecycle behavior.

For busy systems, connection logging can generate significant log volume.

# 🗁 Log Line Prefix

The `log_line_prefix` parameter controls metadata included at the beginning of each log message.

Example:

```conf
log_line_prefix = '%m [%p] %u@%d '
```

Common format variables:

| Variable | Description |
| --- | --- |
| `%m` | Timestamp with milliseconds |
| `%t` | Timestamp without milliseconds |
| `%p` | Process ID |
| `%u` | Database role |
| `%d` | Database name |
| `%r` | Remote host and port |
| `%h` | Remote host |
| `%a` | Application name |
| `%c` | Session identifier |
| `%l` | Session line number |
| `%e` | SQLSTATE error code |
| `%v` | Virtual transaction ID |
| `%x` | Transaction ID |

A more detailed prefix:

```conf
log_line_prefix = '%m [%p] user=%u db=%d app=%a client=%r sqlstate=%e '
```

This makes it easier to correlate messages with database sessions and application clients.

# 🗁 Application Name Logging

Applications can provide an application name when connecting to PostgreSQL.

Example connection string:

```text
postgresql://app_user:password@localhost:5432/company_db?application_name=backend-api
```

The application name can be logged using:

```conf
log_line_prefix = '%m [%p] app=%a user=%u db=%d '
```

Inspect application names of active connections:

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state
FROM pg_stat_activity;
```

Application names are useful for identifying which service or component generated database activity.

# 🗁 CSV Logging

CSV logging produces structured log files that are easier to import into analysis tools.

Enable CSV output:

```conf
logging_collector = on
log_destination = 'stderr,csvlog'
```

PostgreSQL generates CSV log files containing fields such as:

* Timestamp
* User name
* Database name
* Process ID
* Client address
* Session identifier
* SQLSTATE
* Error severity
* Message
* Detail
* Hint
* Query text
* Application name

The CSV format is useful for log analysis, reporting, and integration with external monitoring systems.

# 🗁 JSON Logging

Supported PostgreSQL versions can produce structured JSON logs.

Example:

```conf
logging_collector = on
log_destination = 'stderr,jsonlog'
```

JSON logs are useful when integrating PostgreSQL with centralized logging platforms.

Structured fields can be parsed and searched without relying exclusively on text-based pattern matching.

Availability depends on the PostgreSQL version.

# 🗁 Logging to Syslog

PostgreSQL can send log messages to the operating system's syslog service.

Example:

```conf
log_destination = 'syslog'
```

Additional configuration includes:

```conf
syslog_facility = 'LOCAL0'
syslog_ident = 'postgres'
```

Syslog is useful when an operating system already provides centralized logging and log management.

The exact configuration depends on the operating system's logging service.

# 🗁 Windows Event Log

On supported Windows installations, PostgreSQL can send log messages to Windows Event Log.

Example:

```conf
log_destination = 'eventlog'
```

Configure the event source identifier:

```conf
event_source = 'PostgreSQL'
```

Administrators can inspect messages using Windows Event Viewer.

# 🗁 Logging Checkpoints

PostgreSQL can log checkpoint activity.

Enable checkpoint logging:

```conf
log_checkpoints = on
```

Checkpoint messages provide information about checkpoint activity, including timing and write statistics.

These messages can help investigate:

* Excessive checkpoint activity.
* Write pressure.
* Checkpoint duration.
* WAL activity.
* Storage performance.

Checkpoint logging is particularly useful when diagnosing I/O-related performance problems.

# 🗁 Logging Lock Waits

PostgreSQL can log statements that wait longer than a configured duration to acquire a lock.

Example:

```conf
log_lock_waits = on
deadlock_timeout = '1s'
```

When lock waits exceed the configured deadlock detection threshold, PostgreSQL can emit diagnostic messages.

This helps investigate:

* Long-running transactions.
* Blocking queries.
* Lock contention.
* Potential application concurrency problems.

`deadlock_timeout` also controls when PostgreSQL checks for deadlocks. It is not a general maximum lock-wait duration.

# 🗁 Logging Temporary Files

PostgreSQL can log temporary files created by queries.

Example:

```conf
log_temp_files = 0
```

This logs all temporary files.

Set a threshold:

```conf
log_temp_files = 10240
```

The value is expressed in kilobytes.

This example logs temporary files of approximately 10 MB or larger.

Temporary files can be generated by operations such as:

* Large sorts.
* Hash joins.
* Hash aggregation.
* Other operations that exceed available memory.

Temporary-file logging can help identify queries that spill data to disk.

# 🗁 Logging Autovacuum Activity

PostgreSQL can log autovacuum activity.

Example:

```conf
log_autovacuum_min_duration = 1000
```

This logs autovacuum operations that meet or exceed the configured duration threshold.

Log all autovacuum operations:

```conf
log_autovacuum_min_duration = 0
```

Disable this logging:

```conf
log_autovacuum_min_duration = -1
```

These logs help identify maintenance operations that take a long time or process large amounts of data.

# 🗁 Logging Deadlocks

PostgreSQL automatically detects deadlocks and aborts one of the transactions involved.

Deadlock information is reported in the server log.

A useful configuration is:

```conf
log_lock_waits = on
deadlock_timeout = '1s'
```

A deadlock log can include:

* The transactions involved.
* The resources being locked.
* The lock modes.
* The statements involved.
* The transaction selected as the victim.

The SQLSTATE associated with a deadlock is:

```text
40P01
```

Application code should handle deadlock errors by retrying the complete transaction when appropriate.

# 🗁 Logging Authentication Failures

Authentication failures are reported through PostgreSQL server logging.

For example, an unsuccessful password authentication can produce a message similar to:

```text
FATAL: password authentication failed for user "app_user"
```

Connection logging can provide additional context:

```conf
log_connections = on
```

A detailed log prefix can help identify the database, role, client, and application:

```conf
log_line_prefix = '%m [%p] user=%u db=%d client=%r app=%a '
```

Authentication failures should be investigated alongside `pg_hba.conf`, role configuration, network connectivity, and client credentials.

# 🗁 Log Analysis with SQL

CSV and JSON log files can be analyzed using external tools.

PostgreSQL also provides server statistics and diagnostic views that complement log analysis.

Inspect active sessions:

```sql
SELECT
    pid,
    usename,
    datname,
    application_name,
    client_addr,
    state,
    query_start,
    query
FROM pg_stat_activity;
```

Inspect long-running queries:

```sql
SELECT
    pid,
    usename,
    datname,
    now() - query_start AS duration,
    state,
    query
FROM pg_stat_activity
WHERE state = 'active'
  AND query_start IS NOT NULL
ORDER BY duration DESC;
```

Inspect blocked sessions:

```sql
SELECT
    pid,
    usename,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid) AS blocking_pids,
    query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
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

These views provide live operational information rather than reading historical log files directly.

# 🗁 Log File Location

Inspect the logging configuration:

```sql
SHOW log_destination;
SHOW logging_collector;
SHOW log_directory;
SHOW log_filename;
```

If the logging collector is enabled, the current log file can be located using:

```sql
SELECT pg_current_logfile();
```

For CSV logging:

```sql
SELECT pg_current_logfile('csvlog');
```

For JSON logging where supported:

```sql
SELECT pg_current_logfile('jsonlog');
```

The function returns the current log filename relative to the data directory or NULL when the corresponding log file is unavailable.

# 🗁 Log Monitoring Tools

PostgreSQL logs can be integrated with external monitoring and log management systems.

Common tools include:

* **Grafana Loki:** Log aggregation and querying.
* **Elastic Stack:** Log collection, indexing, and analysis.
* **Fluent Bit:** Lightweight log collection and forwarding.
* **Promtail:** Log collection for Grafana Loki deployments.
* **Filebeat:** Log forwarding to Elasticsearch and related systems.
* **Splunk:** Enterprise log analysis and monitoring.
* **Datadog:** Infrastructure and database observability.

These tools can help centralize logs from multiple PostgreSQL servers.

# 🗁 Logging Best Practices

* Enable appropriate logging for production workloads.
* Configure log rotation to prevent uncontrolled file growth.
* Define a log retention policy.
* Use a consistent log prefix containing timestamp, process, role, database, and application information.
* Log slow queries using an appropriate duration threshold.
* Enable connection logging when investigating connection problems.
* Enable lock-wait logging when diagnosing contention.
* Monitor temporary-file generation.
* Review checkpoint and autovacuum messages when investigating performance.
* Avoid logging every statement indefinitely on high-traffic systems.
* Protect log files because they may contain SQL text and sensitive operational information.
* Restrict access to logs and centralized logging systems.
* Monitor disk space used by logs.
* Use structured CSV or JSON logs when automated analysis is required.
* Keep database logs separate from application logs while retaining correlation identifiers.
* Review logging overhead before enabling verbose diagnostics in production.

# 🗁 Practical Exercises

**Exercise: Basic Logging Configuration**

* Inspect `log_destination`.
* Inspect `logging_collector`.
* Inspect `log_directory`.
* Inspect `log_filename`.
* Locate the current log file.
* Generate a test database error and inspect the corresponding log entry.

**Exercise: Configure Slow Query Logging**

* Set `log_min_duration_statement` to 1000 milliseconds.
* Execute a query that exceeds the threshold.
* Inspect the generated log entry.
* Change the threshold.
* Compare the resulting log volume.

**Exercise: Connection Logging**

* Enable `log_connections`.
* Enable `log_disconnections`.
* Establish a database connection.
* Execute a query.
* Disconnect.
* Inspect the connection lifecycle messages.

**Exercise: Log Prefix**

* Configure a prefix containing timestamp, process ID, role, database, and application name.
* Connect using an application name.
* Generate a test query.
* Verify the prefix in the log output.

**Exercise: Lock Wait Logging**

* Enable `log_lock_waits`.
* Configure a suitable `deadlock_timeout`.
* Open two database sessions.
* Create a lock wait using a transaction.
* Inspect the server log.
* Identify the waiting and blocking sessions.

**Exercise: Temporary File Logging**

* Configure `log_temp_files`.
* Run a query that requires substantial sorting or hashing.
* Inspect the log output.
* Compare the behavior after adjusting work_mem.

**Exercise: Structured Logging**

* Enable CSV or JSON logging.
* Generate several database events.
* Inspect the resulting files.
* Identify fields useful for automated analysis.
* Evaluate how a centralized logging system could consume them.

**Exercise: Log Rotation**

* Configure time-based or size-based rotation in a test environment.
* Generate sufficient log output.
* Verify that a new log file is created.
* Inspect the filename pattern.
* Design a retention policy for older files.

# 🗁 Knowledge Check

* What is PostgreSQL logging?
* What is the purpose of the logging collector?
* What is the difference between stderr and csvlog?
* Which logging destinations support structured output?
* What does log_directory control?
* What is the purpose of log_rotation_age?
* How does log_rotation_size work?
* What is the difference between log_min_messages and log_min_error_statement?
* What does log_statement control?
* How can PostgreSQL identify slow SQL statements?
* What does log_connections record?
* What is the purpose of log_line_prefix?
* How can application names improve log analysis?
* What is the purpose of log_checkpoints?
* How does log_lock_waits help troubleshoot concurrency problems?
* What does log_temp_files reveal?
* How can autovacuum activity be logged?
* How can you identify the current PostgreSQL log file?
* Why should database logs have a retention policy?
* Why should sensitive information in log files be protected?

# 🗁 Key Takeaways

* PostgreSQL logging provides visibility into database activity and server behavior.
* The logging collector writes server messages to configured log files.
* Log destinations include stderr, CSV, JSON, syslog, and Windows Event Log where supported.
* Logging configuration controls message severity, statement logging, slow-query detection, and metadata.
* Connection, checkpoint, lock-wait, temporary-file, and autovacuum logging help diagnose operational problems.
* Log rotation and retention prevent uncontrolled storage growth.
* Structured logs make centralized monitoring and automated analysis easier.
* Database logs should be protected because they can contain sensitive operational information.

# 🗁 Further Reading

* [PostgreSQL Error Reporting and Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html)
* [PostgreSQL Logging Collector](https://www.postgresql.org/docs/current/runtime-config-logging.html#RUNTIME-CONFIG-LOGGING-JSONLOG)
* [PostgreSQL System Information Functions](https://www.postgresql.org/docs/current/functions-info.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL Configuration](https://www.postgresql.org/docs/current/runtime-config.html)
* [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
* [Elastic Stack Documentation](https://www.elastic.co/docs)
