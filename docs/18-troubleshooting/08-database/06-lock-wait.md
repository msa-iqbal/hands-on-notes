# Database Lock Wait

A database lock wait occurs when a transaction requests access to a database resource that is currently locked by another transaction. The requesting transaction must wait until the conflicting lock is released or the database terminates the waiting operation.

Lock waits are a normal part of concurrent database processing. They become a problem when transactions wait for excessive periods, block important application operations, or cause application timeouts.

Common symptoms include:

* Database queries take longer than expected.
* Application requests remain pending.
* Transactions wait for locks before completing.
* API requests experience intermittent timeouts.
* Background jobs stop making progress.
* Connection pools become exhausted.
* Database sessions accumulate in a waiting state.
* Users experience slow updates or failed submissions.
* Lock timeout errors appear in application logs.

Common causes include:

* Long-running transactions.
* Transactions that remain open without committing.
* Concurrent updates to the same records.
* Queries that lock too many rows.
* Missing or inefficient indexes.
* Large batch operations.
* Application processes waiting for external services inside transactions.
* Excessive explicit locking.
* Poor transaction boundaries.
* Uncommitted changes from application sessions.

A lock wait is different from a deadlock. A lock wait has a blocking dependency that may eventually be released. A deadlock contains a circular dependency that prevents participating transactions from progressing until the database breaks the cycle.

# 🗁 Understand Database Locking

Databases use locks to coordinate concurrent transactions and preserve data consistency.

For example, when one transaction updates a record, another transaction attempting a conflicting update may need to wait.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1001;

COMMIT;
```

The database holds the required locks until the transaction completes.

Another transaction attempting to modify the same record may be blocked until the first transaction commits or rolls back.

# 🗁 Lock Wait Execution Flow

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant DB as Database
    participant B as Transaction B

    A->>DB: Update account 1001
    DB-->>A: Lock acquired

    B->>DB: Update account 1001
    DB-->>B: Waiting for lock

    A->>DB: COMMIT
    DB-->>A: Transaction completed

    DB-->>B: Lock granted
    B->>DB: Continue update
    B->>DB: COMMIT
    DB-->>B: Transaction completed
```

A lock wait is resolved when the blocking transaction releases the conflicting lock, the waiting transaction is canceled, or a database timeout terminates the operation.

# 🗁 Common Lock Types

Lock types and their exact behavior depend on the database engine.

| Lock type | Purpose |
|---|---|
| Shared lock | Allows compatible read operations |
| Exclusive lock | Prevents conflicting access to a resource |
| Row-level lock | Coordinates access to individual rows |
| Table-level lock | Coordinates access to a table |
| Intent lock | Indicates an intention to acquire lower-level locks |
| Advisory lock | Application-defined coordination mechanism |

Not every database uses the same lock modes or locking implementation.

# 🗁 Distinguish Lock Wait, Deadlock, and Lock Timeout

| Condition | Meaning | Typical outcome |
|---|---|---|
| Lock wait | A transaction waits for a conflicting lock | May continue when the lock is released |
| Deadlock | Transactions form a circular lock dependency | Database aborts a transaction |
| Lock timeout | A transaction waits longer than an allowed duration | Waiting operation or transaction fails |
| Query timeout | A query exceeds its execution time limit | Query is canceled or terminated |

A lock timeout does not necessarily indicate a deadlock.

Investigate the blocking transaction before changing timeout settings.

# 🗁 Troubleshoot PostgreSQL Lock Waits

PostgreSQL exposes transaction activity and lock information through system views.

# 🗁 Inspect Active PostgreSQL Transactions

Connect to the database:

```bash
psql -U postgres -d appdb
```

Inspect active sessions:

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    wait_event_type,
    wait_event,
    xact_start,
    query_start,
    now() - xact_start AS transaction_duration,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Important columns:

* `pid`: Backend process identifier.
* `state`: Current session state.
* `wait_event_type`: Category of the current wait event.
* `wait_event`: Specific event being waited on.
* `xact_start`: Transaction start time.
* `query_start`: Current query start time.
* `transaction_duration`: Duration since transaction start.
* `query`: Current or most recent query text.

A session with `wait_event_type = 'Lock'` is waiting for a database lock.

A session in `idle in transaction` state may indicate an application transaction that has not been committed or rolled back.

# 🗁 Identify Blocking PostgreSQL Sessions

Use `pg_blocking_pids()` to identify the sessions blocking other sessions.

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.usename AS blocked_user,
    blocked.state AS blocked_state,
    blocked.wait_event_type,
    blocked.wait_event,
    blocked.query AS blocked_query,
    blocking.pid AS blocking_pid,
    blocking.usename AS blocking_user,
    blocking.state AS blocking_state,
    blocking.xact_start AS blocking_transaction_start,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid)) AS blocker_pid
JOIN pg_stat_activity blocking
    ON blocking.pid = blocker_pid;
```

This query identifies current blocking relationships.

Investigate the blocking session rather than focusing only on the waiting query.

# 🗁 Inspect PostgreSQL Lock Information

Use `pg_locks` to inspect granted and waiting locks.

```sql
SELECT
    pid,
    locktype,
    mode,
    granted,
    relation::regclass AS relation,
    transactionid,
    virtualtransaction
FROM pg_locks
ORDER BY pid, granted;
```

Important columns:

| Column | Description |
|---|---|
| `pid` | Backend process identifier |
| `locktype` | Type of lock |
| `mode` | Requested or held lock mode |
| `granted` | Whether the lock has been granted |
| `relation` | Related database object, when applicable |
| `transactionid` | Associated transaction identifier |
| `virtualtransaction` | Virtual transaction identifier |

A lock with `granted = false` indicates a lock request that has not been granted.

Use `pg_stat_activity` and `pg_blocking_pids()` together with `pg_locks` to understand the complete blocking relationship.

# 🗁 Find Long-Running PostgreSQL Transactions

Long-running transactions can retain locks and delay other sessions.

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    now() - xact_start AS transaction_age,
    now() - query_start AS query_age,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Investigate:

* Transactions running for unexpectedly long periods.
* Sessions idle inside transactions.
* Application connections that were not properly closed.
* Queries waiting on external operations.
* Sessions holding locks without performing useful work.

# 🗁 Configure PostgreSQL Lock Timeout

PostgreSQL provides `lock_timeout` to limit how long a statement waits to acquire a lock.

Inspect the current value:

```sql
SHOW lock_timeout;
```

Set a timeout for the current session:

```sql
SET lock_timeout = '5s';
```

Set a transaction-local timeout:

```sql
BEGIN;

SET LOCAL lock_timeout = '5s';

UPDATE accounts
SET balance = balance - 100
WHERE id = 1001;

COMMIT;
```

Set a database-wide default:

```sql
ALTER DATABASE appdb
SET lock_timeout = '5s';
```

New connections to the database inherit the database setting unless overridden by another configuration.

A lock timeout helps prevent requests from waiting indefinitely. It does not remove the underlying blocking condition.

Choose a value based on application latency requirements and normal transaction duration.

# 🗁 Configure PostgreSQL Idle Transaction Timeout

PostgreSQL can terminate sessions that remain idle inside an open transaction.

Inspect the current setting:

```sql
SHOW idle_in_transaction_session_timeout;
```

Set a timeout:

```sql
ALTER DATABASE appdb
SET idle_in_transaction_session_timeout = '60s';
```

This setting can help prevent abandoned transactions from retaining locks.

Use it carefully because legitimate application workflows may intentionally remain idle inside a transaction.

The preferred solution is to correct application transaction management rather than relying only on server-side termination.

# 🗁 Inspect PostgreSQL Lock Wait Logs

Inspect relevant settings:

```sql
SHOW log_lock_waits;
SHOW deadlock_timeout;
SHOW log_min_error_statement;
```

Enable lock-wait logging:

```sql
ALTER SYSTEM SET log_lock_waits = 'on';
```

Reload configuration:

```sql
SELECT pg_reload_conf();
```

PostgreSQL uses `deadlock_timeout` as the delay before checking for a possible deadlock during a lock wait. With `log_lock_waits` enabled, sufficiently long lock waits can also be reported in the logs.

Inspect logs:

```bash
sudo journalctl -u postgresql -n 300 --no-pager
```

Search for lock-related messages:

```bash
sudo journalctl -u postgresql --no-pager | grep -i lock
```

# 🗁 Troubleshoot MySQL Lock Waits

MySQL InnoDB provides transaction and lock information through Performance Schema and Information Schema.

# 🗁 Inspect MySQL Active Transactions

Connect to MySQL:

```bash
mysql -u root -p
```

Inspect active InnoDB transactions:

```sql
SELECT
    trx_id,
    trx_state,
    trx_started,
    trx_wait_started,
    trx_mysql_thread_id,
    trx_query
FROM information_schema.innodb_trx;
```

Look for:

* Long-running transactions.
* Transactions in a `LOCK WAIT` state.
* Sessions waiting for another transaction.
* Transactions with unexpectedly old start times.
* Statements that repeatedly access the same records.

# 🗁 Inspect MySQL Lock Waits

On modern MySQL versions, use Performance Schema:

```sql
SELECT *
FROM performance_schema.data_lock_waits;
```

Inspect held and requested locks:

```sql
SELECT *
FROM performance_schema.data_locks;
```

These tables provide information about lock owners, waiting transactions, and locked resources.

For a more readable view, join the lock-wait information with transaction and thread metadata.

```sql
SELECT
    waiting_engine_transaction_id AS waiting_transaction,
    blocking_engine_transaction_id AS blocking_transaction,
    waiting_thread_id,
    blocking_thread_id,
    waiting_lock_id,
    blocking_lock_id
FROM performance_schema.data_lock_waits;
```

Column availability can vary by MySQL release. Confirm the schema for the installed version.

# 🗁 Inspect MySQL Process List

```sql
SHOW FULL PROCESSLIST;
```

Look for sessions with states such as:

```text
Waiting for row lock
```

or other lock-related waiting states.

The exact process-list state depends on the database version and operation.

# 🗁 Identify MySQL Blocking Transactions

Use the following query on MySQL versions that expose these Performance Schema columns:

```sql
SELECT
    waiting_trx.trx_id AS waiting_trx_id,
    waiting_trx.trx_mysql_thread_id AS waiting_thread,
    waiting_trx.trx_query AS waiting_query,
    blocking_trx.trx_id AS blocking_trx_id,
    blocking_trx.trx_mysql_thread_id AS blocking_thread,
    blocking_trx.trx_query AS blocking_query
FROM performance_schema.data_lock_waits waits
JOIN information_schema.innodb_trx waiting_trx
    ON waiting_trx.trx_id =
       waits.requesting_engine_transaction_id
JOIN information_schema.innodb_trx blocking_trx
    ON blocking_trx.trx_id =
       waits.blocking_engine_transaction_id;
```

This identifies the waiting and blocking transactions.

If the query fails because a column or table is unavailable, inspect the Performance Schema table definition for the installed MySQL release.

# 🗁 Configure MySQL Lock Wait Timeout

MySQL InnoDB provides `innodb_lock_wait_timeout`.

Inspect the current value:

```sql
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';
```

Set a session-level timeout:

```sql
SET SESSION innodb_lock_wait_timeout = 10;
```

Set a global value:

```sql
SET GLOBAL innodb_lock_wait_timeout = 10;
```

Persistent configuration:

```ini
[mysqld]
innodb_lock_wait_timeout = 10
```

The global setting affects new sessions and does not automatically change the value already assigned to existing sessions.

MySQL lock-wait timeout behavior is different from deadlock handling. InnoDB normally detects deadlocks and resolves them by rolling back a victim transaction without waiting for this timeout.

# 🗁 Inspect MySQL InnoDB Status

```sql
SHOW ENGINE INNODB STATUS;
```

Review:

* Transaction information.
* Lock waits.
* Latest detected deadlock.
* Row-lock statistics.
* InnoDB transaction activity.

The output is useful for diagnosing both current contention and recent deadlocks.

# 🗁 Troubleshoot SQL Server Lock Waits

SQL Server exposes waiting tasks and lock information through Dynamic Management Views.

# 🗁 Identify SQL Server Waiting Sessions

```sql
SELECT
    session_id,
    blocking_session_id,
    wait_type,
    wait_time,
    wait_resource,
    status,
    command
FROM sys.dm_exec_requests
WHERE blocking_session_id <> 0;
```

Important columns:

* `session_id`: Waiting session identifier.
* `blocking_session_id`: Session holding the conflicting resource.
* `wait_type`: Type of wait.
* `wait_time`: Duration of the current wait in milliseconds.
* `wait_resource`: Resource being waited on.
* `status`: Request state.
* `command`: Current command.

A nonzero `blocking_session_id` identifies a session blocked by another session.

# 🗁 Inspect SQL Server Blocking Chains

Use a recursive query to identify blocking relationships.

```sql
WITH BlockingTree AS (
    SELECT
        session_id,
        blocking_session_id,
        0 AS blocking_level
    FROM sys.dm_exec_requests
    WHERE blocking_session_id = 0

    UNION ALL

    SELECT
        request.session_id,
        request.blocking_session_id,
        tree.blocking_level + 1
    FROM sys.dm_exec_requests request
    INNER JOIN BlockingTree tree
        ON request.blocking_session_id = tree.session_id
)
SELECT
    session_id,
    blocking_session_id,
    blocking_level
FROM BlockingTree
ORDER BY blocking_level, session_id;
```

This query shows blocking relationships beginning with requests that are not themselves blocked.

For more complex cases, inspect all waiting sessions and their blocking session identifiers, including sessions whose blockers are sleeping or have no active request.

# 🗁 Inspect SQL Server Lock Information

```sql
SELECT
    request_session_id,
    resource_type,
    resource_database_id,
    resource_associated_entity_id,
    request_mode,
    request_status
FROM sys.dm_tran_locks
ORDER BY request_session_id;
```

Common request statuses include:

* `GRANT`: Lock has been granted.
* `WAIT`: Lock request is waiting.
* `CONVERT`: Existing lock is being converted to another mode.

Use database and object metadata to identify the affected resources.

# 🗁 Inspect SQL Server Blocking Queries

```sql
SELECT
    request.session_id,
    request.blocking_session_id,
    request.wait_type,
    request.wait_time,
    sql_text.text AS query_text
FROM sys.dm_exec_requests request
CROSS APPLY sys.dm_exec_sql_text(request.sql_handle) sql_text
WHERE request.blocking_session_id <> 0;
```

Inspect the SQL statement executed by the waiting session.

To investigate the blocking session itself, inspect its current request or most recent submitted SQL statement. A blocking session may be sleeping while still holding locks from an open transaction.

# 🗁 Configure SQL Server Lock Timeout

SQL Server provides `SET LOCK_TIMEOUT`.

Set a timeout for the current session:

```sql
SET LOCK_TIMEOUT 5000;
```

This sets the lock wait limit to 5,000 milliseconds.

Inspect the current setting:

```sql
SELECT @@LOCK_TIMEOUT;
```

Restore the default behavior:

```sql
SET LOCK_TIMEOUT -1;
```

A value of `-1` means the session waits indefinitely for a lock unless another condition terminates the operation.

Lock timeout is session-specific and should be configured according to application requirements.

# 🗁 Identify the Root Cause

After identifying the waiting and blocking sessions, investigate the transaction responsible for holding the lock.

Common investigation areas:

| Area | What to investigate |
|---|---|
| Transaction duration | Transactions that remain open too long |
| Application logic | Missing commit or rollback |
| Query design | Queries affecting too many rows |
| Indexing | Missing or inefficient indexes |
| Batch processing | Large updates or deletes |
| Isolation level | Locking behavior under concurrent transactions |
| External operations | Network calls inside transactions |
| Connection handling | Sessions abandoned while transactions remain open |

Do not immediately terminate a blocking session. First determine what it is doing and whether terminating it is safe.

# 🗁 Fix Long-Running Transactions

Long-running transactions retain locks longer than necessary.

Problematic workflow:

```text
BEGIN TRANSACTION

Read database records

Call external API

Wait for response

Perform application calculations

Update database records

COMMIT
```

The external operation and application processing unnecessarily extend the transaction.

A better workflow:

```text
Perform independent validation

Call external API if required

Prepare database changes

BEGIN TRANSACTION

Apply related database updates

COMMIT
```

Keep only the operations that require transactional consistency inside the transaction.

For workflows spanning external systems, consider transactional outbox or saga patterns.

# 🗁 Fix Missing or Inefficient Indexes

Queries without suitable indexes may examine and lock more records than necessary.

Example:

```sql
UPDATE orders
SET status = 'processing'
WHERE customer_id = 5001;
```

If `customer_id` is frequently used to identify a small set of rows, an appropriate index may improve access efficiency.

PostgreSQL:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

MySQL:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

SQL Server:

```sql
CREATE INDEX idx_orders_customer_id
ON dbo.orders(customer_id);
```

Before creating an index:

* Inspect the existing indexes.
* Review the query execution plan.
* Confirm the query's filtering and join conditions.
* Evaluate write overhead.
* Consider index storage requirements.
* Test the change against representative workloads.

Indexes can reduce the number of rows examined, but they do not guarantee that lock waits disappear.

# 🗁 Reduce the Number of Locked Rows

Avoid updating more records than necessary.

Problematic:

```sql
UPDATE orders
SET status = 'completed'
WHERE customer_id = 5001;
```

If the operation is intended to update one order, include its primary key:

```sql
UPDATE orders
SET status = 'completed'
WHERE id = 9001
  AND customer_id = 5001;
```

Use precise predicates and verify that the affected row count matches expectations.

# 🗁 Process Large Updates in Batches

Large update operations can hold locks for extended periods.

Instead of updating a very large dataset in one transaction, process manageable batches.

Example for PostgreSQL:

```sql
WITH batch AS (
    SELECT id
    FROM orders
    WHERE status = 'pending'
    ORDER BY id
    LIMIT 500
    FOR UPDATE SKIP LOCKED
)
UPDATE orders
SET status = 'processing'
WHERE id IN (
    SELECT id
    FROM batch
);
```

Run the operation repeatedly until the required records have been processed.

For MySQL, a batch update can use:

```sql
UPDATE orders
SET status = 'processing'
WHERE status = 'pending'
ORDER BY id
LIMIT 500;
```

For SQL Server, a batch can be implemented using:

```sql
UPDATE TOP (500) dbo.orders
SET status = 'processing'
WHERE status = 'pending';
```

Batch processing reduces the size and duration of individual operations, but it changes transaction boundaries. Ensure the application can safely resume after partial completion.

# 🗁 Use Consistent Lock Acquisition Order

When transactions access multiple records, acquire locks in a predictable order.

For example, always access account records in ascending ID order.

```sql
BEGIN;

SELECT id
FROM accounts
WHERE id IN (1001, 1002, 1003)
ORDER BY id
FOR UPDATE;

COMMIT;
```

Apply the same ordering convention across all application operations that access those records.

This reduces lock contention and also helps prevent deadlocks.

# 🗁 Avoid Unnecessary Explicit Locks

Explicit locking is useful when required for application correctness, but excessive locking can increase contention.

Review statements such as:

```sql
SELECT *
FROM accounts
FOR UPDATE;
```

If the application only needs to read account information, a normal read may be sufficient:

```sql
SELECT *
FROM accounts
WHERE id = 1001;
```

Do not remove required locks from financial, inventory, or other consistency-sensitive operations without validating the concurrency behavior.

# 🗁 Handle Lock Timeouts in Applications

Applications should handle lock timeout errors as controlled database failures.

A suitable strategy:

1. Identify the database-specific lock timeout error.
2. Roll back the failed transaction when necessary.
3. Record the affected operation and transaction context.
4. Retry only when the operation is safe to retry.
5. Apply a bounded retry policy.
6. Return a meaningful error if the retry limit is reached.

Do not automatically retry every lock timeout indefinitely.

Repeated retries can increase database contention and make the problem worse.

# 🗁 Lock Timeout and Deadlock Error Reference

| Database | Lock wait configuration | Common error identifier |
|---|---|---|
| PostgreSQL | `lock_timeout` | SQLSTATE `55P03` |
| MySQL InnoDB | `innodb_lock_wait_timeout` | Error `1205` |
| MariaDB InnoDB | `innodb_lock_wait_timeout` | Error `1205` |
| SQL Server | `SET LOCK_TIMEOUT` | Error `1222` |

These identifiers describe common lock timeout conditions. Driver and server versions may expose additional error details.

Do not confuse these with deadlock identifiers:

* PostgreSQL: `40P01`
* MySQL/MariaDB: `1213`
* SQL Server: `1205`

SQL Server error `1205` represents a deadlock victim, while `1222` represents a lock request timeout.

# 🗁 Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Application Query Is Waiting"] --> B["Inspect Database Sessions"]
    B --> C{"Is the Session Waiting for a Lock?"}
    C -->|No| D["Investigate Other Wait Events"]
    C -->|Yes| E["Identify Blocking Session"]
    E --> F["Inspect Blocking Transaction"]
    F --> G{"Is Transaction Open Too Long?"}
    G -->|Yes| H["Fix Transaction Boundaries"]
    G -->|No| I{"Does Query Lock Too Many Rows?"}
    I -->|Yes| J["Improve Indexes and Query Conditions"]
    I -->|No| K["Review Isolation and Explicit Locks"]
    H --> L["Test Concurrent Workload"]
    J --> L
    K --> L
    L --> M{"Lock Waits Reduced?"}
    M -->|Yes| N["Monitor Production"]
    M -->|No| B
    D --> B
```

# 🗁 Verification Checklist

After resolving a database lock-wait problem, verify:

* [ ] Waiting sessions have been identified.
* [ ] Blocking sessions have been identified.
* [ ] The blocking transaction has been investigated.
* [ ] Long-running transactions have been reviewed.
* [ ] Idle transactions have been investigated.
* [ ] Missing or inefficient indexes have been evaluated.
* [ ] Queries have been checked for unnecessarily broad updates.
* [ ] Batch operations have been reviewed.
* [ ] Explicit locking has been justified.
* [ ] Transaction duration has been reduced where possible.
* [ ] Lock timeout settings match application requirements.
* [ ] Application timeout handling has been tested.
* [ ] Retry behavior is bounded and safe.
* [ ] Concurrent workload tests have been performed.
* [ ] Application response times have improved.
* [ ] Database monitoring shows acceptable lock-wait duration.

# 🗁 Summary

Database lock waits occur when a transaction requests a resource that another transaction currently holds.

They are normal in concurrent database systems, but excessive lock waits can reduce throughput, increase application latency, and exhaust connection pools.

The troubleshooting process should focus on identifying the waiting session, locating the blocking transaction, and understanding why the lock remains held.

The most effective improvements are:

1. Keep transactions short.
2. Commit or roll back transactions promptly.
3. Avoid unnecessary operations inside transactions.
4. Use suitable indexes.
5. Update only the required records.
6. Process large operations in batches.
7. Standardize lock acquisition order.
8. Avoid unnecessary explicit locks.
9. Configure appropriate lock timeouts.
10. Monitor blocking sessions and transaction duration.

Timeout settings can limit the impact of lock waits, but correcting transaction design and query behavior is the long-term solution.
