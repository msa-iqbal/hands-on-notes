# Useful PSQL Commands

PSQL provides many useful commands that make PostgreSQL database development, administration, troubleshooting, and automation easier.

Beyond basic database connections and meta-commands, developers frequently use PSQL to inspect database information, execute scripts, analyze queries, manage output, and troubleshoot database connections.

This document covers practical PSQL commands and workflows that are useful in everyday PostgreSQL development.

# 🗁 Display PostgreSQL Version

Use `SELECT version()` to retrieve detailed PostgreSQL server version information.

```sql
SELECT version();
```

Example output:

```text
PostgreSQL 18.x on x86_64-pc-linux-gnu,
compiled by gcc, 64-bit
```

To retrieve only the server version number:

```sql
SHOW server_version;
```

To inspect the server version as a structured value:

```sql
SELECT
    current_setting('server_version') AS version;
```

Check the PSQL client version from the operating-system terminal:

```bash
psql --version
```

**Important distinction:**

* `psql --version` displays the installed client version.
* `SELECT version()` displays the connected PostgreSQL server's version.

# 🗁 Inspect Current Database Information

PostgreSQL provides built-in functions for inspecting the current connection.

**Current database:**

```sql
SELECT current_database();
```

**Current user:**

```sql
SELECT current_user;
```

**Session user:**

```sql
SELECT session_user;
```

**Current schema:**

```sql
SELECT current_schema();
```

**Current schemas in the search path:**

```sql
SHOW search_path;
```

**Current connection information:**

```sql
\conninfo
```

These commands help identify which database, role, and schema are being used.

# 🗁 Inspect Database Sizes

Database size inspection is useful when monitoring storage consumption.

**Size of the current database:**

```sql
SELECT
    pg_size_pretty(
        pg_database_size(current_database())
    ) AS database_size;
```

**List all databases with their sizes:**

```sql
SELECT
    datname AS database_name,
    pg_size_pretty(
        pg_database_size(datname)
    ) AS database_size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

**Check the size of a specific database:**

```sql
SELECT
    pg_size_pretty(
        pg_database_size('company_db')
    );
```

`pg_size_pretty()` converts byte counts into human-readable units.

# 🗁 Inspect Table Sizes

PostgreSQL provides functions for inspecting table storage.

**Total size of a table, including indexes and associated storage:**

```sql
SELECT
    pg_size_pretty(
        pg_total_relation_size('employees')
    ) AS total_size;
```

**Table data and associated storage without indexes:**

```sql
SELECT
    pg_size_pretty(
        pg_table_size('employees')
    ) AS table_size;
```

**Index size:**

```sql
SELECT
    pg_size_pretty(
        pg_indexes_size('employees')
    ) AS index_size;
```

**List table sizes in the current database:**

```sql
SELECT
    schemaname,
    tablename,
    pg_size_pretty(
        pg_total_relation_size(
            format('%I.%I', schemaname, tablename)
        )
    ) AS total_size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(
    format('%I.%I', schemaname, tablename)
) DESC;
```

These functions are useful for identifying tables that consume significant storage.

# 🗁 List Database Objects

PSQL provides several commands for inspecting database objects.

**List databases:**

```sql
\l
```

**List schemas:**

```sql
\dn
```

**List tables:**

```sql
\dt
```

**List tables across all schemas:**

```sql
\dt *.*
```

**List views:**

```sql
\dv
```

**List materialized views:**

```sql
\dm
```

**List indexes:**

```sql
\di
```

**List sequences:**

```sql
\ds
```

**List functions:**

```sql
\df
```

**List roles:**

```sql
\du
```

These commands are useful when exploring an unfamiliar database.

# 🗁 Inspect Table Structure

Use `\d` to inspect a table's structure.

```sql
\d employees
```

For additional details:

```sql
\d+ employees
```

You can also inspect column information using SQL.

```sql
SELECT
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_name = 'employees'
ORDER BY ordinal_position;
```

For a particular schema:

```sql
SELECT
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'employees'
ORDER BY ordinal_position;
```

This is useful when you need to inspect table metadata through SQL rather than PSQL meta-commands.

# 🗁 Inspect Active Database Connections

PostgreSQL provides the `pg_stat_activity` system view for inspecting server processes and database sessions.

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
FROM pg_stat_activity
ORDER BY query_start DESC NULLS LAST;
```

Important columns:

| Column | Description |
| --- | --- |
| `pid` | Process ID of the backend |
| `usename` | Connected database role |
| `datname` | Connected database |
| `application_name` | Client application name |
| `client_addr` | Client IP address |
| `state` | Connection state |
| `query_start` | Time the current query started |
| `query` | Current or most recent query |

Common connection states include:

* `active`
* `idle`
* `idle in transaction`
* `idle in transaction (aborted)`

To count connections by database:

```sql
SELECT
    datname,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY datname
ORDER BY connection_count DESC;
```

This information is useful for investigating connection usage and identifying sessions that may require attention.

# 🗁 Check Server Readiness

`pg_isready` checks whether a PostgreSQL server is accepting connection attempts.

Run it from the operating-system terminal:

```bash
pg_isready
```

Specify a host and port:

```bash
pg_isready -h localhost -p 5432
```

Specify a database and user:

```bash
pg_isready -h localhost -p 5432 -U postgres -d postgres
```

Possible output:

```text
localhost:5432 - accepting connections
```

A successful readiness check does not verify that the supplied credentials can authenticate or that the requested role has database permissions.

# 🗁 Execute SQL Commands from the Terminal

The `-c` option allows you to execute SQL without entering interactive PSQL mode.

**Execute a simple query:**

```bash
psql -U postgres -d company_db -c "SELECT version();"
```

**Execute multiple queries:**

```bash
psql -U postgres -d company_db \
-c "SELECT current_database();" \
-c "SELECT current_user;"
```

**Execute a SQL file:**

```bash
psql -U postgres -d company_db -f setup.sql
```

**Stop script execution after an SQL error:**

```bash
psql -v ON_ERROR_STOP=1 -U postgres -d company_db -f setup.sql
```

The `ON_ERROR_STOP` variable instructs PSQL to stop processing a script when an SQL error occurs.

This is particularly useful in deployment scripts and automated database setup.

# 🗁 Use PSQL Variables

PSQL variables allow you to reuse values in commands and scripts.

Create a variable:

```sql
\set database_name 'company_db'
```

Display it:

```sql
\echo :database_name
```

Use it as an SQL literal:

```sql
SELECT :'database_name' AS selected_database;
```

Use it as an SQL identifier:

```sql
SELECT * FROM :"table_name";
```

For example:

```sql
\set table_name employees

SELECT * FROM :"table_name";
```

The distinction is important:

* `:variable` performs ordinary variable substitution.
* `:'variable'` quotes the value as an SQL literal.
* `:"variable"` quotes the value as an SQL identifier.

PSQL variables are useful in reusable scripts, but they should not be treated as a replacement for parameterized queries in application code.

# 🗁 Export Query Results

PSQL supports several ways to export query results.

**Export using `\copy`:**

```sql
\copy employees TO 'employees.csv' WITH (FORMAT CSV, HEADER);
```

**Export a filtered query:**

```sql
\copy (
    SELECT id, name, salary
    FROM employees
    WHERE salary > 5000
) TO 'high_salary_employees.csv'
WITH (FORMAT CSV, HEADER);
```

**Export using SQL COPY:**

```sql
COPY employees
TO '/tmp/employees.csv'
WITH (FORMAT CSV, HEADER);
```

The distinction:

| Command | File Access |
| --- | --- |
| `\copy` | Client machine |
| `COPY` | PostgreSQL server machine |

Server-side `COPY` requires appropriate server-side file permissions and privileges.

# 🗁 Import CSV Data

Use `\copy` to import a CSV file from the client machine.

```sql
\copy employees(name, email, salary)
FROM 'employees.csv'
WITH (FORMAT CSV, HEADER);
```

For more control over CSV handling:

```sql
\copy employees(name, email, salary)
FROM 'employees.csv'
WITH (
    FORMAT CSV,
    HEADER TRUE,
    DELIMITER ',',
    QUOTE '"',
    ESCAPE '"'
);
```

This is useful for importing application data, test datasets, and externally prepared records.

# 🗁 Measure Query Execution Time

PSQL provides a built-in timing feature.

Enable it:

```sql
\timing on
```

Execute a query:

```sql
SELECT *
FROM employees;
```

PSQL displays the execution duration after the result.

Disable timing:

```sql
\timing off
```

For more detailed execution analysis, use:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees;
```

`EXPLAIN ANALYZE` executes the query and reports its actual execution behavior.

# 🗁 Use Expanded Output

Expanded output is useful when querying tables with many columns.

Enable expanded output:

```sql
\x on
```

Execute:

```sql
SELECT *
FROM employees;
```

Example:

```text
-[ RECORD 1 ]-----------------
id         | 1
name       | Alice
email      | alice@example.com
salary     | 5000.00
```

Return to normal output:

```sql
\x off
```

Automatically select an output mode:

```sql
\x auto
```

# 🗁 Repeat Queries Automatically

The `\watch` command repeatedly executes the current query buffer.

Example:

```sql
SELECT
    COUNT(*) AS active_connections
FROM pg_stat_activity
\watch 5
```

The query executes every five seconds.

Stop the repeated execution using:

```text
Ctrl + C
```

This is useful for observing changing database statistics during troubleshooting.

# 🗁 Cancel a Running Query

You can cancel a running query from the PSQL terminal using:

```text
Ctrl + C
```

This sends a cancellation request for the current operation.

You can also cancel a backend query from another authorized database session:

```sql
SELECT pg_cancel_backend(12345);
```

Replace `12345` with the target backend process ID.

This requests cancellation of the current query without terminating the connection.

# 🗁 Terminate a Database Connection

Sometimes a database session must be disconnected.

Use:

```sql
SELECT pg_terminate_backend(12345);
```

This requests termination of the backend process.

**Difference between cancellation and termination:**

| Function | Behavior |
| --- | --- |
| `pg_cancel_backend()` | Cancels the currently executing query |
| `pg_terminate_backend()` | Terminates the database session |

These operations require appropriate privileges and should be used carefully, especially when the target session is executing a transaction.

# 🗁 Inspect PostgreSQL Configuration

Use `SHOW` to inspect server settings.

```sql
SHOW port;
SHOW max_connections;
SHOW shared_buffers;
SHOW work_mem;
SHOW listen_addresses;
```

Display all settings:

```sql
SHOW ALL;
```

Query configuration metadata:

```sql
SELECT
    name,
    setting,
    unit,
    source
FROM pg_settings
ORDER BY name;
```

Inspect settings requiring a restart:

```sql
SELECT
    name,
    setting,
    pending_restart
FROM pg_settings
WHERE pending_restart = true;
```

# 🗁 Inspect Table Statistics

PostgreSQL provides statistical views for monitoring table activity.

```sql
SELECT
    relname AS table_name,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

Important columns:

| Column | Description |
| --- | --- |
| `seq_scan` | Number of sequential scans |
| `seq_tup_read` | Rows read through sequential scans |
| `idx_scan` | Number of index scans |
| `idx_tup_fetch` | Rows fetched through index scans |
| `n_live_tup` | Estimated live rows |
| `n_dead_tup` | Estimated dead rows |

These statistics are useful for investigating table access patterns and maintenance requirements.

Statistics are cumulative since the relevant statistics reset and may be estimates rather than exact row counts.

# 🗁 Inspect Indexes

Use PSQL to list indexes:

```sql
\di
```

Display indexes across schemas:

```sql
\di *.*
```

Inspect index definitions through SQL:

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;
```

Inspect index sizes:

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

These queries help identify indexes, inspect their definitions, and understand their storage usage.

# 🗁 Useful Terminal Commands

Some useful commands are executed directly from the operating-system terminal rather than inside PSQL.

**Connect to PostgreSQL:**

```bash
psql -U postgres -h localhost -p 5432
```

**Connect to a specific database:**

```bash
psql -U postgres -d company_db
```

**Execute a query:**

```bash
psql -U postgres -d company_db -c "SELECT COUNT(*) FROM employees;"
```

**List databases:**

```bash
psql -U postgres -c "\l"
```

**List tables:**

```bash
psql -U postgres -d company_db -c "\dt"
```

**Export a database:**

```bash
pg_dump -U postgres -d company_db -f company_db.sql
```

**Restore a plain SQL backup:**

```bash
psql -U postgres -d company_db -f company_db.sql
```

# 🗁 Useful PSQL Settings

You can configure PSQL behavior using meta-commands.

**Enable query timing:**

```sql
\timing on
```

**Enable expanded output automatically:**

```sql
\x auto
```

**Set the output format:**

```sql
\pset format aligned
```

**Set the number of rows displayed per page:**

```sql
\pset pager on
```

**Display the current working directory:**

```sql
\! pwd
```

**Display the current PSQL variables:**

```sql
\set
```

**Display connection information:**

```sql
\conninfo
```

# 🗁 Practical Exercises

**Exercise: Database Inspection**

Connect to PostgreSQL and execute:

```sql
SELECT version();

SELECT current_database();

SELECT current_user;

SHOW server_version;

SHOW port;
```

Identify the server version, current database, current role, and connection port.

**Exercise: Storage Inspection**

Execute:

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname))
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

Find the largest database.

Then inspect individual table sizes:

```sql
SELECT
    relname,
    pg_size_pretty(
        pg_total_relation_size(relid)
    )
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

**Exercise: Connection Monitoring**

Execute:

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    query
FROM pg_stat_activity;
```

Identify active and idle connections.

**Exercise: Query Export**

Export employee records:

```sql
\copy employees TO 'employees.csv' WITH (FORMAT CSV, HEADER);
```

Open the generated CSV file and inspect its contents.

**Exercise: Query Monitoring**

Execute:

```sql
\timing on

SELECT *
FROM employees
WHERE salary > 5000;

EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE salary > 5000;
```

Compare the timing output and execution plan.

# 🗁 Knowledge Check

* How do you check the PostgreSQL server version?
* What is the difference between `psql --version` and `SELECT version()`?
* How do you check the size of a database?
* Which system view provides information about active connections?
* What is the purpose of `pg_isready`?
* How do you execute SQL directly from the terminal?
* What is the difference between `\copy` and `COPY`?
* How can you cancel a running query?
* What is the difference between `pg_cancel_backend()` and `pg_terminate_backend()`?
* How do you inspect PostgreSQL configuration settings?
* Which system view provides table activity statistics?
* How can you inspect index definitions and sizes?

# 🗁 Key Takeaways

* PSQL provides useful commands for everyday database development and administration.
* `SELECT version()` displays server version information.
* `pg_database_size()` and `pg_total_relation_size()` help inspect storage consumption.
* `pg_stat_activity` provides information about database sessions.
* `pg_isready` checks server readiness.
* The `-c` option executes SQL directly from the terminal.
* `\copy` handles client-side CSV imports and exports.
* `\timing` measures query execution duration.
* `\watch` repeatedly executes a query.
* `pg_cancel_backend()` cancels a query, while `pg_terminate_backend()` terminates a session.
* PostgreSQL system views provide valuable information for monitoring and troubleshooting.

# 🗁 Further Reading

* [PostgreSQL PSQL Documentation](https://www.postgresql.org/docs/current/app-psql.html)
* [PostgreSQL System Information Functions](https://www.postgresql.org/docs/current/functions-info.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL Database Object Size Functions](https://www.postgresql.org/docs/current/functions-admin.html)
* [PostgreSQL EXPLAIN Documentation](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL COPY Documentation](https://www.postgresql.org/docs/current/sql-copy.html)
