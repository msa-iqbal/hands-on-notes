# Database Deadlock

A database deadlock occurs when two or more transactions wait indefinitely for resources locked by one another, creating a circular dependency.

Each transaction holds a lock that another transaction needs. Because none of the transactions can proceed, the database detects the deadlock and aborts one transaction to break the cycle.

Deadlocks commonly occur in applications that perform concurrent updates, transfers, inventory operations, order processing, and other transactional workloads.

Common symptoms include:

* Transactions fail with deadlock errors.
* Applications receive transaction rollback exceptions.
* Database logs report deadlock detection.
* Some operations fail intermittently under concurrent load.
* Transaction retries increase.
* Multiple transactions compete for the same records.
* Application users experience occasional update failures.
* Batch jobs fail when processing overlapping records.

Common causes include:

* Transactions acquire locks in different orders.
* Multiple rows are updated concurrently.
* Transactions remain open for too long.
* Application operations update related tables in inconsistent sequences.
* Large transactions lock many records.
* Foreign-key checks introduce additional locking.
* Index selection causes unexpectedly broad row locking.
* Concurrent batch jobs process overlapping records.
* Explicit table or row locks are used unnecessarily.
* Application transaction boundaries are poorly designed.

A deadlock is different from an ordinary lock wait. A lock wait can eventually finish when the blocking transaction releases its lock. A deadlock involves a circular dependency that prevents all participating transactions from progressing.

# 🗁 Understand Database Locks

Databases use locks to coordinate concurrent operations and maintain data consistency.

For example, when a transaction updates a row, the database may acquire a row-level lock to prevent conflicting operations from modifying that row simultaneously.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

The database protects the affected row while the transaction is active.

Other transactions may need to wait before accessing the same resource in a conflicting way.

Common lock categories include:

| Lock category | Purpose |
|---|---|
| Shared lock | Allows compatible read operations |
| Exclusive lock | Protects resources from conflicting operations |
| Row-level lock | Coordinates access to individual rows |
| Table-level lock | Coordinates access to a table |
| Transaction lock | Represents transaction-related coordination |
| Advisory lock | Application-defined coordination mechanism |

Lock behavior differs between database engines and isolation levels.

# 🗁 Understand How a Deadlock Occurs

Consider two transactions updating two accounts.

Transaction A:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Transaction B:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 50
WHERE id = 2;

UPDATE accounts
SET balance = balance + 50
WHERE id = 1;

COMMIT;
```

A possible execution sequence:

1. Transaction A locks account 1.
2. Transaction B locks account 2.
3. Transaction A requests account 2 and waits.
4. Transaction B requests account 1 and waits.
5. Transaction A waits for B.
6. Transaction B waits for A.
7. The database detects the circular dependency.
8. One transaction is selected as the deadlock victim and rolled back.

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant DB as Database
    participant B as Transaction B

    A->>DB: Lock account 1
    DB-->>A: Lock acquired

    B->>DB: Lock account 2
    DB-->>B: Lock acquired

    A->>DB: Request account 2
    DB-->>A: Waiting for B

    B->>DB: Request account 1
    DB-->>B: Waiting for A

    DB->>DB: Detect circular dependency
    DB-->>B: Abort transaction
    DB-->>A: Lock released, continue
```

The database chooses a transaction to abort so that the other transaction can continue.

The victim is not necessarily the transaction that started last. Selection depends on the database engine and its deadlock-handling algorithm.

# 🗁 Deadlock Versus Lock Wait

Deadlocks and lock waits are related but different problems.

| Characteristic | Lock wait | Deadlock |
|---|---|---|
| Dependency | One transaction waits for another | Transactions form a circular dependency |
| Progress | May continue when the lock is released | Cannot resolve without breaking the cycle |
| Detection | Often visible as a waiting lock | Database deadlock detector identifies the cycle |
| Result | Transaction may eventually continue | One transaction is normally aborted |
| Typical error | Lock timeout | Deadlock detected |
| Resolution | Investigate blocking transaction | Identify and remove circular lock dependencies |

A long-running lock wait does not automatically mean a deadlock exists.

# 🗁 Identify Deadlock Errors

The exact error depends on the database engine.

PostgreSQL:

```text
ERROR: deadlock detected
DETAIL: Process 12345 waits for ShareLock on transaction 67890;
blocked by process 12346.
```

MySQL:

```text
ERROR 1213 (40001):
Deadlock found when trying to get lock;
try restarting transaction
```

MariaDB:

```text
ERROR 1213 (40001):
Deadlock found when trying to get lock;
try restarting transaction
```

SQL Server:

```text
Transaction was deadlocked on lock resources
with another process and has been chosen as the deadlock victim.
```

Applications may expose these errors through:

* ORM transaction exceptions.
* Database driver exceptions.
* API error responses.
* Background job failures.
* Transaction rollback messages.

Collect the complete error, transaction context, timestamp, and affected application operation.

# 🗁 Troubleshoot PostgreSQL Deadlocks

PostgreSQL detects deadlocks automatically and aborts one participating transaction.

# 🗁 Inspect PostgreSQL Database Logs

Inspect recent PostgreSQL logs:

```bash
sudo journalctl -u postgresql -n 300 --no-pager
```

Search for deadlock messages:

```bash
sudo journalctl -u postgresql --no-pager | grep -i deadlock
```

A PostgreSQL deadlock report may include:

* Process identifiers.
* Transaction identifiers.
* Lock types.
* Requested lock modes.
* Statements involved.
* The process holding the conflicting lock.
* The process waiting for the lock.

Example log:

```text
ERROR: deadlock detected
DETAIL: Process 12345 waits for ShareLock on transaction 67890;
blocked by process 12346.

Process 12346 waits for ShareLock on transaction 67891;
blocked by process 12345.
```

Inspect the complete log entry because the accompanying details help identify the conflicting operations.

# 🗁 Enable PostgreSQL Deadlock Logging

PostgreSQL reports detected deadlocks in its server logs.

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

Set a suitable deadlock detection interval:

```sql
ALTER SYSTEM SET deadlock_timeout = '1s';
```

Reload configuration:

```sql
SELECT pg_reload_conf();
```

`deadlock_timeout` controls how long PostgreSQL waits before checking for a possible deadlock when a lock wait occurs. It is not a general query timeout.

`log_lock_waits` helps identify longer lock waits and can provide useful context for diagnosing contention.

Avoid setting excessively low values in production without evaluating the additional logging and detection overhead.

# 🗁 Inspect PostgreSQL Active Transactions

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

Look for:

* Transactions open for a long time.
* Sessions waiting on locks.
* Queries updating the same tables.
* Idle transactions that have not committed.
* Repeated operations affecting the same records.

A long-running transaction may contribute to deadlocks even when its current statement is not actively executing.

# 🗁 Identify PostgreSQL Blocking Transactions

Use `pg_blocking_pids()` to identify sessions blocking other sessions.

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.usename AS blocked_user,
    blocked.query AS blocked_query,
    blocked.wait_event_type,
    blocked.wait_event,
    blocking.pid AS blocking_pid,
    blocking.usename AS blocking_user,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid)) AS blocker_pid
JOIN pg_stat_activity blocking
    ON blocking.pid = blocker_pid;
```

This query identifies current blocking relationships.

Important: a deadlock is usually detected and resolved quickly. By the time you inspect active sessions, the deadlock victim may already have been terminated.

Use database logs to investigate historical deadlocks.

# 🗁 Inspect PostgreSQL Lock Information

Inspect current locks:

```sql
SELECT
    pid,
    locktype,
    mode,
    granted,
    relation::regclass AS relation,
    transactionid
FROM pg_locks
ORDER BY pid, granted;
```

Important columns:

* `pid`: Backend process identifier.
* `locktype`: Type of lock.
* `mode`: Requested or held lock mode.
* `granted`: Whether the lock has been granted.
* `relation`: Related database object when applicable.
* `transactionid`: Transaction identifier associated with the lock.

A lock with `granted = false` indicates that the backend is waiting for the requested lock.

Do not interpret every waiting lock as a deadlock. Examine the complete dependency relationship and database logs.

# 🗁 Configure PostgreSQL Deadlock Timeout

PostgreSQL uses `deadlock_timeout` to determine when to perform deadlock detection during a lock wait.

Inspect the current value:

```sql
SHOW deadlock_timeout;
```

Example configuration:

```sql
ALTER SYSTEM SET deadlock_timeout = '1s';
```

Reload:

```sql
SELECT pg_reload_conf();
```

Lowering the timeout can make deadlock detection occur sooner, but it does not eliminate the underlying circular dependency.

Do not use timeout changes as a replacement for correcting transaction ordering.

# 🗁 Fix PostgreSQL Deadlocks by Standardizing Lock Order

The most effective way to prevent many deadlocks is to ensure that transactions acquire locks in a consistent order.

Problematic example:

Transaction A:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Transaction B:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 50
WHERE id = 2;

UPDATE accounts
SET balance = balance + 50
WHERE id = 1;

COMMIT;
```

Both transactions access the same accounts in different orders.

A consistent approach is to lock the accounts in ascending ID order.

```sql
BEGIN;

SELECT id
FROM accounts
WHERE id IN (1, 2)
ORDER BY id
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Apply the same locking order in every transaction that accesses these records.

This reduces the possibility of circular lock dependencies.

# 🗁 Use PostgreSQL Row-Level Locking Carefully

PostgreSQL provides explicit row-level locking through `SELECT ... FOR UPDATE`.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1001
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1001;

COMMIT;
```

The selected row remains locked until the transaction finishes.

Use explicit locking when the application needs to coordinate concurrent updates.

Avoid:

* Locking more rows than necessary.
* Performing slow external operations while holding locks.
* Waiting for user input inside a transaction.
* Opening transactions before performing unrelated work.
* Acquiring locks in inconsistent orders.

For operations that can tolerate skipping currently locked rows, PostgreSQL also supports:

```sql
SELECT *
FROM jobs
WHERE status = 'pending'
ORDER BY id
FOR UPDATE SKIP LOCKED
LIMIT 10;
```

This pattern is useful for concurrent worker queues.

`SKIP LOCKED` deliberately ignores rows locked by other transactions. It is not appropriate when every matching row must be processed immediately.

# 🗁 Reduce PostgreSQL Transaction Duration

Long-running transactions increase the time locks remain held.

Problematic application pattern:

```text
BEGIN TRANSACTION

Read database records

Call external payment API

Wait for external response

Perform additional validation

Update database records

COMMIT
```

The external API call unnecessarily extends the transaction lifetime.

A better approach is to perform independent validation and external operations outside the database transaction where application consistency permits.

Then open a short transaction for the required database updates.

```sql
BEGIN;

UPDATE orders
SET status = 'paid'
WHERE id = 1001;

INSERT INTO payment_events (
    order_id,
    event_type
)
VALUES (
    1001,
    'payment_confirmed'
);

COMMIT;
```

For workflows spanning external services and databases, use appropriate distributed transaction patterns, such as the transactional outbox or saga pattern, instead of holding database locks during network requests.

# 🗁 Troubleshoot MySQL Deadlocks

MySQL InnoDB automatically detects deadlocks and rolls back one transaction.

# 🗁 Inspect the Latest MySQL Deadlock

Use:

```sql
SHOW ENGINE INNODB STATUS;
```

Inspect the output under:

```text
LATEST DETECTED DEADLOCK
```

The section may include:

* Transaction identifiers.
* Transaction state.
* SQL statements.
* Lock modes.
* Records involved.
* Index names.
* The transaction selected for rollback.

This information is essential for understanding the conflicting operations.

The output also includes other InnoDB diagnostic information. Focus on the latest deadlock section.

# 🗁 Enable MySQL Deadlock Logging

MySQL can write detailed deadlock information to the server error log.

Enable the setting:

```sql
SET GLOBAL innodb_print_all_deadlocks = ON;
```

Inspect the current value:

```sql
SHOW VARIABLES LIKE 'innodb_print_all_deadlocks';
```

For persistent configuration:

```ini
[mysqld]
innodb_print_all_deadlocks = ON
```

Restart or reload the server as required by the installed version and configuration.

Inspect the error log:

```bash
sudo journalctl -u mysql -n 300 --no-pager
```

Or inspect the configured MySQL error log file.

This setting can generate additional log entries during repeated deadlocks. Monitor log volume and retention.

# 🗁 Inspect MySQL Lock Waits

Inspect InnoDB transactions:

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

Inspect current lock waits:

```sql
SELECT *
FROM performance_schema.data_lock_waits;
```

Inspect lock information:

```sql
SELECT *
FROM performance_schema.data_locks;
```

These Performance Schema tables are available in modern MySQL versions. Availability and column details depend on the installed release.

Inspect the process list:

```sql
SHOW FULL PROCESSLIST;
```

Look for:

* Long-running transactions.
* Statements waiting for locks.
* Repeated updates against the same records.
* Transactions that remain open.
* Unexpectedly broad locking operations.

# 🗁 Fix MySQL Deadlocks by Standardizing Lock Order

Consider two transactions that update account records in different orders.

Transaction A:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Transaction B:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 50
WHERE id = 2;

UPDATE accounts
SET balance = balance + 50
WHERE id = 1;

COMMIT;
```

Use a consistent record-access order.

For example:

```sql
START TRANSACTION;

SELECT id
FROM accounts
WHERE id IN (1, 2)
ORDER BY id
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Ensure every application operation that locks these accounts follows the same ordering rule.

# 🗁 Understand MySQL Isolation Levels

Transaction isolation affects how concurrent transactions interact.

Inspect the configured isolation level:

```sql
SELECT @@transaction_isolation;
```

Common isolation levels include:

| Isolation level | Description |
|---|---|
| READ UNCOMMITTED | Allows reading uncommitted changes |
| READ COMMITTED | Reads only committed data |
| REPEATABLE READ | Provides consistent reads within a transaction |
| SERIALIZABLE | Applies stricter concurrency control |

InnoDB uses `REPEATABLE READ` by default in many MySQL configurations.

The isolation level can influence locking behavior, gap locks, and transaction interactions.

Changing isolation levels may reduce some forms of contention but can also change application consistency behavior.

Do not lower transaction isolation merely to eliminate deadlocks. Review the application's correctness requirements first.

# 🗁 Understand InnoDB Gap Locks and Next-Key Locks

InnoDB may use gap locks and next-key locks to protect index ranges under certain isolation levels and query conditions.

These locks can cause transactions to conflict even when they update different existing rows.

Investigate:

* Range-based queries.
* Index availability.
* Isolation level.
* Concurrent inserts.
* Foreign-key checks.
* Locking reads.
* Index range scans.

An appropriate index can sometimes reduce the range of records examined and locked.

However, index changes must be validated against actual execution plans and lock behavior.

# 🗁 Troubleshoot SQL Server Deadlocks

Microsoft SQL Server detects deadlocks using its deadlock monitor and selects a victim transaction.

# 🗁 Inspect SQL Server Deadlock Reports

SQL Server provides deadlock information through Extended Events.

The built-in `system_health` session captures deadlock reports in many installations.

Inspect available events:

```sql
SELECT
    event_data.value(
        '(event/@timestamp)[1]',
        'datetime2'
    ) AS event_time,
    event_data.query(
        '(event/data/value/deadlock)[1]'
    ) AS deadlock_graph
FROM (
    SELECT
        CAST(event_data AS XML) AS event_data
    FROM sys.fn_xe_file_target_read_file(
        'system_health*.xel',
        NULL,
        NULL,
        NULL
    )
) AS deadlock_events
WHERE event_data.value(
    '(event/@name)[1]',
    'varchar(100)'
) = 'xml_deadlock_report';
```

The exact file path and access requirements depend on the SQL Server installation and permissions.

Deadlock graphs contain:

* Victim process.
* Participating processes.
* SQL statements.
* Locked resources.
* Requested lock modes.
* Resource ownership.
* Waiting relationships.

Use the graph to identify the statements and resources responsible for the deadlock.

# 🗁 Understand SQL Server Deadlock Victims

SQL Server selects a transaction to terminate when it detects a deadlock.

Applications commonly receive:

```text
Error 1205:
Transaction (Process ID ...) was deadlocked on lock resources
with another process and has been chosen as the deadlock victim.
Rerun the transaction.
```

The application should handle this error and retry the complete transaction when appropriate.

Do not retry only the final failed SQL statement if earlier statements in the transaction were rolled back.

# 🗁 Fix SQL Server Deadlocks with Consistent Access Ordering

Ensure that application transactions access tables and records in a consistent order.

Problematic pattern:

```text
Transaction A:
Update Customers
Update Orders

Transaction B:
Update Orders
Update Customers
```

Improved pattern:

```text
Transaction A:
Update Customers
Update Orders

Transaction B:
Update Customers
Update Orders
```

Consistent ordering reduces circular lock dependencies.

Also consider:

* Shorter transactions.
* Appropriate indexes.
* Narrower update conditions.
* Avoiding unnecessary lock hints.
* Reducing application work inside transactions.
* Reviewing isolation requirements.

# 🗁 Implement Application-Level Deadlock Retries

Deadlocks are sometimes unavoidable in high-concurrency systems.

Applications should implement controlled retries for known transient deadlock errors.

A retry strategy should:

1. Identify the database-specific deadlock error.
2. Roll back or discard the failed transaction.
3. Wait for a short randomized interval.
4. Start a completely new transaction.
5. Retry the entire logical operation.
6. Stop after a limited number of attempts.
7. Return a controlled error if retries are exhausted.

Example pseudocode:

```javascript
async function executeWithRetry(operation, maxAttempts = 3) {
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return await operation();
        } catch (error) {
            if (!isDeadlockError(error)) {
                throw error;
            }

            if (attempt === maxAttempts) {
                throw error;
            }

            const delay =
                50 * attempt + Math.random() * 100;

            await new Promise(resolve =>
                setTimeout(resolve, delay)
            );
        }
    }
}
```

`isDeadlockError()` must identify the correct error code for the database driver.

The transaction must be recreated inside the retried operation. Do not reuse a failed transaction object.

# 🗁 Use Database-Specific Deadlock Error Codes

Applications should identify deadlocks using database-specific error information.

| Database | Error code |
|---|---|
| PostgreSQL | `40P01` |
| MySQL | `1213` |
| MariaDB | `1213` |
| SQL Server | `1205` |

PostgreSQL uses SQLSTATE `40P01` for deadlock detection.

MySQL and MariaDB commonly report error number `1213` and SQLSTATE `40001`.

SQL Server reports error number `1205`.

Do not treat every transaction rollback or lock timeout as a deadlock.

A lock timeout and a deadlock are different conditions and may require different retry policies.

# 🗁 Design Safe Transaction Retries

Retrying transactions can create duplicate operations if application logic is not designed carefully.

For example, a payment operation may successfully call an external payment provider before the database transaction fails.

Blindly retrying the entire operation could submit another payment.

Use:

* Idempotency keys.
* Unique transaction references.
* Database uniqueness constraints.
* Transactional outbox patterns.
* Deduplication logic.
* Explicit operation states.

A retry should safely repeat the intended logical operation without creating duplicate side effects.

# 🗁 Reduce Deadlocks Through Database Design

Good database and application design reduces lock contention.

Recommended practices:

* Access records in a consistent order.
* Keep transactions short.
* Update only required rows.
* Use selective `WHERE` conditions.
* Create indexes for frequently used predicates.
* Avoid unnecessary table-level locks.
* Avoid external network calls inside transactions.
* Process batch updates in predictable order.
* Keep transaction boundaries small.
* Use appropriate isolation levels.
* Avoid unnecessary explicit locking.
* Review foreign-key relationships.
* Use queue-based processing for highly contended resources when suitable.

# 🗁 Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Application Reports Database Deadlock"] --> B["Collect Error and Timestamp"]
    B --> C["Inspect Database Deadlock Logs"]
    C --> D["Identify Participating Transactions"]
    D --> E{"Transactions Lock Resources in Different Orders?"}
    E -->|Yes| F["Standardize Lock Acquisition Order"]
    E -->|No| G{"Transactions Remain Open Too Long?"}
    G -->|Yes| H["Shorten Transaction Duration"]
    G -->|No| I{"Queries Lock Too Many Rows?"}
    I -->|Yes| J["Improve Indexes and Query Conditions"]
    I -->|No| K["Review Isolation and Locking Behavior"]
    F --> L["Test Concurrent Workload"]
    H --> L
    J --> L
    K --> L
    L --> M{"Deadlocks Reduced?"}
    M -->|Yes| N["Deploy and Monitor"]
    M -->|No| C
```

# 🗁 Verification Checklist

After resolving a database deadlock problem, verify:

* [ ] Deadlock errors have been identified.
* [ ] Database deadlock logs have been inspected.
* [ ] Participating transactions have been identified.
* [ ] Conflicting SQL statements have been reviewed.
* [ ] Lock acquisition order is consistent.
* [ ] Transaction duration has been reduced where possible.
* [ ] Unnecessary locks have been removed.
* [ ] Query indexes have been reviewed.
* [ ] Isolation-level requirements have been evaluated.
* [ ] Application deadlock retries are implemented where appropriate.
* [ ] Retry logic creates a new transaction.
* [ ] External side effects are protected against duplicate execution.
* [ ] Concurrent workload tests have been performed.
* [ ] Deadlock frequency has been measured.
* [ ] Application operations complete successfully.
* [ ] Database logs and monitoring show acceptable behavior.

# 🗁 Summary

Database deadlocks occur when concurrent transactions create circular lock dependencies.

The database resolves a detected deadlock by aborting one transaction, but repeated deadlocks can cause application failures and reduce system throughput.

The most effective troubleshooting process is to:

1. Identify the database deadlock error.
2. Inspect database logs and deadlock reports.
3. Identify the participating transactions.
4. Determine which resources and statements conflict.
5. Standardize lock acquisition order.
6. Reduce transaction duration.
7. Improve query conditions and indexes.
8. Review isolation and locking behavior.
9. Implement safe application-level retries.
10. Monitor deadlock frequency under concurrent workloads.

Deadlock prevention should primarily focus on transaction design and consistent resource access. Retry logic provides resilience, but it should not replace fixing recurring locking problems.
