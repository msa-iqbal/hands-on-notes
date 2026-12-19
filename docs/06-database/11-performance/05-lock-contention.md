# Lock Contention

Lock contention occurs when multiple database transactions compete for access to the same resources and some transactions must wait for others to release their locks.

Database locks protect data consistency and coordinate concurrent operations. However, excessive locking, long-running transactions, and conflicting access patterns can reduce throughput and increase query latency.

Understanding lock contention is essential for building reliable, high-performance database applications.

# 🗁 What Is a Database Lock?

A database lock is a concurrency-control mechanism that restricts access to a database resource while a transaction performs an operation.

Locks help prevent conflicting operations from modifying or reading data in ways that violate database consistency.

For example, consider two transactions updating the same account:

```sql
-- Transaction A
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

Another transaction attempts to update the same account:

```sql
-- Transaction B
BEGIN;

UPDATE accounts
SET balance = balance + 50
WHERE id = 1;
```

Transaction B may need to wait until Transaction A completes.

This prevents conflicting updates from proceeding without coordination.

# 🗁 What Is Lock Contention?

Lock contention happens when a transaction cannot immediately acquire a required lock because another transaction holds a conflicting lock.

Example:

```text
Transaction A
      |
      v
Acquire Lock
      |
      v
Update Account
      |
      v
Hold Lock
      |
      +----------------------+
                             |
                             v
                       Transaction B
                             |
                             v
                       Request Lock
                             |
                             v
                        Waiting...
                             |
                             v
                    Transaction A Commits
                             |
                             v
                    Transaction B Continues
```

The waiting transaction consumes time without making progress on the blocked operation.

When contention becomes frequent, application response times can increase significantly.

# 🗁 Why Database Locks Are Necessary

Locks provide coordination between concurrent transactions.

They help protect:

* Data integrity.
* Transaction isolation.
* Referential consistency.
* Concurrent updates.
* Structural changes.
* Database metadata.
* Shared resources.

Without appropriate concurrency control, simultaneous operations could overwrite each other's changes or observe inconsistent states.

The objective is not to eliminate locking. It is to use locking efficiently.

# 🗁 Types of Database Locks

Different database engines implement different locking mechanisms.

Common concepts include:

| Lock type | Purpose |
| --- | --- |
| Shared lock | Allows compatible reading access |
| Exclusive lock | Restricts conflicting access |
| Row-level lock | Protects individual rows |
| Table-level lock | Protects an entire table |
| Page-level lock | Protects a storage page |
| Advisory lock | Coordinates application-defined operations |
| Metadata lock | Protects database object definitions and metadata |

Not every database engine uses these lock types in exactly the same way.

# 🗁 Shared Locks

A shared lock allows compatible transactions to read a resource.

Multiple transactions may hold shared locks simultaneously.

Conceptually:

```text
Transaction A ---- Shared Lock ----+
                                   |
Transaction B ---- Shared Lock ----+---- Resource
                                   |
Transaction C ---- Shared Lock ----+
```

A conflicting exclusive lock may need to wait until the shared locks are released.

# 🗁 Exclusive Locks

An exclusive lock restricts conflicting access to a resource.

For example:

```sql
BEGIN;

UPDATE accounts
SET balance = 500
WHERE id = 1;
```

The database acquires the required locks to protect the update.

Another transaction attempting a conflicting update may need to wait.

The exact compatibility rules depend on the database engine and lock mode.

# 🗁 Row-Level Locks

Row-level locks protect individual rows rather than requiring an exclusive lock on an entire table.

In PostgreSQL:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;
```

This locks the selected row against conflicting row-level updates and locking operations until the transaction ends.

Another transaction trying to acquire a conflicting row lock must wait.

Row-level locking is useful for operations such as:

* Financial transactions.
* Inventory reservation.
* Job claiming.
* Order processing.
* Concurrent state transitions.

# 🗁 Table-Level Locks

Table-level locks protect database tables against certain operations.

PostgreSQL provides several table lock modes, including:

* `ACCESS SHARE`
* `ROW SHARE`
* `ROW EXCLUSIVE`
* `SHARE UPDATE EXCLUSIVE`
* `SHARE`
* `SHARE ROW EXCLUSIVE`
* `EXCLUSIVE`
* `ACCESS EXCLUSIVE`

Different modes have different compatibility rules.

For example, ordinary `SELECT` statements acquire an `ACCESS SHARE` lock.

An `ALTER TABLE` operation commonly requires a strong table lock, often `ACCESS EXCLUSIVE`.

Long-running transactions can therefore interfere with schema changes.

# 🗁 PostgreSQL MVCC and Locking

PostgreSQL uses Multi-Version Concurrency Control (MVCC).

MVCC allows transactions to observe appropriate versions of rows without requiring ordinary readers to block ordinary writers in most cases.

For example:

```text
Transaction A                  Transaction B
     |                              |
     v                              v
Read Row Version 1              Update Row
     |                              |
     v                              v
Continue Reading                Create New Version
     |                              |
     v                              v
Read Consistent Snapshot        Commit
```

A reader can often continue reading an older visible row version while another transaction updates the row.

This reduces reader-writer blocking.

However, MVCC does not eliminate all locking.

PostgreSQL still uses locks for:

* Conflicting row updates.
* Table-level operations.
* DDL coordination.
* Explicit locking.
* Transaction-level coordination.
* Certain internal operations.

# 🗁 Row Locking with SELECT FOR UPDATE

`SELECT FOR UPDATE` locks selected rows for subsequent modification.

Example:

```sql
BEGIN;

SELECT id, balance
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

The lock prevents another transaction from acquiring a conflicting row lock or modifying the same row before the transaction completes.

Use this pattern when an application must inspect a row and then make a decision based on its current state.

# 🗁 Other PostgreSQL Row Locking Modes

PostgreSQL supports several row-level locking clauses.

| Clause | Purpose |
| --- | --- |
| `FOR UPDATE` | Strongest common row lock |
| `FOR NO KEY UPDATE` | Weaker lock for updates that do not change key values |
| `FOR SHARE` | Shared row lock |
| `FOR KEY SHARE` | Protects key values against conflicting changes |

Example:

```sql
SELECT *
FROM products
WHERE id = 100
FOR NO KEY UPDATE;
```

The locking mode should match the operation's requirements.

# 🗁 NOWAIT

`NOWAIT` tells PostgreSQL to fail immediately if a required row lock cannot be acquired.

Example:

```sql
SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE NOWAIT;
```

If another transaction holds a conflicting lock, PostgreSQL returns an error rather than waiting.

This is useful when the application prefers to retry or report temporary unavailability instead of blocking.

# 🗁 SKIP LOCKED

`SKIP LOCKED` skips rows that cannot be locked immediately.

It is useful for distributing work among multiple workers.

Example:

```sql
BEGIN;

SELECT id
FROM jobs
WHERE status = 'pending'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 10;
```

Two workers can claim different available jobs without waiting for each other on already locked rows.

A typical worker workflow:

```sql
BEGIN;

WITH selected_jobs AS (
    SELECT id
    FROM jobs
    WHERE status = 'pending'
    ORDER BY created_at
    FOR UPDATE SKIP LOCKED
    LIMIT 10
)
UPDATE jobs
SET status = 'processing'
WHERE id IN (
    SELECT id
    FROM selected_jobs
)
RETURNING *;

COMMIT;
```

`SKIP LOCKED` intentionally provides an inconsistent view of the data and is suitable for queue-like workloads, not general-purpose consistent reporting.

# 🗁 Lock Contention Causes

Several application and database design problems can cause excessive contention.

**Long-running transactions**

Transactions hold locks longer than necessary.

**Hot rows**

Many transactions repeatedly update the same row.

**Large batch updates**

A single transaction locks thousands of rows.

**Unindexed queries**

Queries may examine and lock more rows than expected, particularly when locking clauses are involved.

**Inconsistent lock ordering**

Transactions acquire multiple locks in different orders and may deadlock.

**Long-running user operations**

Applications keep transactions open while waiting for external operations.

**Excessive concurrency**

Too many simultaneous transactions compete for the same resources.

**DDL operations**

Schema changes may require strong locks that conflict with ordinary activity.

# 🗁 Long-Running Transactions

A long-running transaction can retain locks and old row versions for an extended period.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

-- Application performs unrelated work.

-- Transaction remains open.

COMMIT;
```

If the application waits several seconds before committing, other transactions may remain blocked.

Better:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Perform unrelated work outside the transaction whenever possible.

Avoid holding database transactions open while:

* Calling external APIs.
* Uploading files.
* Sending emails.
* Waiting for user input.
* Performing lengthy calculations.

# 🗁 Hot Row Contention

A hot row is a database row that receives frequent concurrent access.

Example:

```sql
UPDATE counters
SET value = value + 1
WHERE id = 1;
```

If thousands of transactions update the same counter, they must coordinate around the same row.

Potential solutions include:

* Partitioning counters across multiple rows.
* Using application-side aggregation where appropriate.
* Batching updates.
* Using specialized atomic operations.
* Redesigning the data model to distribute writes.
* Using asynchronous event processing.

For example, separate counters:

```sql
CREATE TABLE counter_shards (
    shard_id INTEGER PRIMARY KEY,
    value BIGINT NOT NULL DEFAULT 0
);
```

Different workers can update different shards, reducing contention on one record.

The total can be calculated with:

```sql
SELECT SUM(value)
FROM counter_shards;
```

This introduces additional complexity and should be justified by measured contention.

# 🗁 Lock Contention and Indexes

Indexes can reduce the amount of data a query must examine.

Consider:

```sql
UPDATE orders
SET status = 'processing'
WHERE customer_id = 1001;
```

If `customer_id` is not indexed, the database may need to examine many rows to identify matches.

A suitable index may reduce unnecessary scanning:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

However, indexes do not eliminate row-lock contention when many transactions modify the same records.

Indexes also introduce write-maintenance overhead and should be designed around actual access patterns.

# 🗁 Deadlocks

A deadlock occurs when transactions wait for resources held by each other, creating a cycle in the wait-for relationship.

Example:

```text
Transaction A              Transaction B
     |                           |
     v                           v
Lock Row 1                  Lock Row 2
     |                           |
     v                           v
Request Row 2               Request Row 1
     |                           |
     v                           v
Wait for B                  Wait for A
     |                           |
     +------------+--------------+
                  |
                  v
              DEADLOCK
```

Neither transaction can proceed without the other releasing its lock.

Database engines detect deadlocks and abort one transaction to break the cycle.

# 🗁 Preventing Deadlocks

Use consistent lock acquisition order.

For example, always update accounts in ascending ID order:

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

Additional practices:

* Keep transactions short.
* Access shared resources in a consistent order.
* Avoid unnecessary locks.
* Use suitable indexes.
* Handle deadlock errors with bounded retries.
* Avoid unnecessary operations inside transactions.

Consistent ordering reduces deadlock risk but cannot guarantee that deadlocks never occur.

# 🗁 Lock Timeout

A lock timeout limits how long a transaction waits for a lock.

PostgreSQL example:

```sql
SET lock_timeout = '5s';
```

A transaction that cannot obtain a required lock within the configured period receives an error.

For a transaction-specific setting:

```sql
BEGIN;

SET LOCAL lock_timeout = '3s';

UPDATE accounts
SET balance = balance + 100
WHERE id = 1;

COMMIT;
```

`SET LOCAL` applies the setting only for the current transaction.

A lock timeout is different from a statement timeout.

# 🗁 Statement Timeout

PostgreSQL's `statement_timeout` limits the total time a statement can run.

Example:

```sql
SET statement_timeout = '10s';
```

The setting applies to statement execution, including time spent waiting for locks.

Comparison:

| Setting | Purpose |
| --- | --- |
| `lock_timeout` | Limits lock acquisition waiting time |
| `statement_timeout` | Limits total statement execution time |
| `idle_in_transaction_session_timeout` | Terminates sessions idle inside an open transaction |

Use timeouts to prevent requests and transactions from waiting indefinitely.

# 🗁 Monitoring Locks in PostgreSQL

PostgreSQL provides `pg_locks` for inspecting lock information.

Example:

```sql
SELECT
    locktype,
    relation::regclass AS relation,
    mode,
    granted,
    pid
FROM pg_locks
ORDER BY granted, pid;
```

Important columns:

| Column | Description |
| --- | --- |
| `locktype` | Type of lock |
| `relation` | Related database object, when applicable |
| `mode` | Requested lock mode |
| `granted` | Whether the lock was acquired |
| `pid` | Process ID requesting or holding the lock |

A `granted = false` row indicates a lock request that is currently waiting.

Not all locks refer to table or row resources. PostgreSQL also uses transaction ID, virtual transaction, advisory, and other lock types.

# 🗁 Identify Blocking Sessions

PostgreSQL provides `pg_blocking_pids()` to identify sessions blocking another session.

Example:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.usename AS blocked_user,
    blocked.query AS blocked_query,
    blocker.pid AS blocker_pid,
    blocker.usename AS blocker_user,
    blocker.query AS blocker_query
FROM pg_stat_activity AS blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid)) AS blocking_pid
JOIN pg_stat_activity AS blocker
    ON blocker.pid = blocking_pid;
```

This query helps identify:

* Waiting sessions.
* Blocking sessions.
* The SQL statements involved.
* The relationship between blocked and blocking transactions.

A blocking session may be idle while still holding locks because its transaction has not completed.

# 🗁 Find Long-Running Transactions

Use `pg_stat_activity`:

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    NOW() - xact_start AS transaction_duration,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Look for:

* Old transaction start times.
* `idle in transaction` states.
* Sessions waiting on locks.
* Unexpectedly long-running statements.

Long-running transactions deserve investigation because they can retain locks and delay cleanup of obsolete row versions.

# 🗁 PostgreSQL Lock Modes

PostgreSQL table locks include the following modes:

| Lock mode | General purpose |
| --- | --- |
| `ACCESS SHARE` | Ordinary reads |
| `ROW SHARE` | Locking reads |
| `ROW EXCLUSIVE` | Common data modification |
| `SHARE UPDATE EXCLUSIVE` | Certain maintenance operations |
| `SHARE` | Stronger read-oriented table locking |
| `SHARE ROW EXCLUSIVE` | Restrictive table operations |
| `EXCLUSIVE` | Strong table-level restriction |
| `ACCESS EXCLUSIVE` | Strongest table lock |

The names describe table-level lock modes.

PostgreSQL row-level lock modes are separate and have their own compatibility rules.

# 🗁 Advisory Locks

Advisory locks are application-defined locks.

They coordinate operations that do not necessarily correspond to a specific database row.

PostgreSQL supports session-level and transaction-level advisory locks.

Example using a transaction-level lock:

```sql
BEGIN;

SELECT pg_advisory_xact_lock(1001);

-- Perform protected application operation.

COMMIT;
```

The lock is released automatically when the transaction ends.

A non-blocking variant:

```sql
SELECT pg_try_advisory_xact_lock(1001);
```

It returns `true` if the lock is acquired and `false` otherwise.

Advisory locks require application-level coordination. PostgreSQL does not automatically enforce a business rule merely because an advisory lock exists.

# 🗁 Lock Contention in MySQL

MySQL's InnoDB storage engine uses row-level locking and multiversion concurrency control.

Inspect active transactions:

```sql
SELECT *
FROM information_schema.innodb_trx;
```

Inspect data locks:

```sql
SELECT *
FROM performance_schema.data_locks;
```

Inspect lock waits:

```sql
SELECT *
FROM performance_schema.data_lock_waits;
```

MySQL also provides:

```sql
SHOW ENGINE INNODB STATUS;
```

This output includes information about transactions, locks, and recent deadlock details.

For lock contention investigation, examine:

* Blocking transactions.
* Lock wait duration.
* Transaction age.
* Index usage.
* Deadlock reports.
* Isolation level.
* Long-running statements.

# 🗁 Lock Contention in MongoDB

MongoDB uses a concurrency-control architecture that includes multigranularity locking and WiredTiger document-level concurrency control.

Modern MongoDB operations commonly allow concurrent modifications to different documents.

However, contention can still occur because of:

* Concurrent updates to the same document.
* Hot documents.
* Long-running transactions.
* Resource contention.
* Storage-engine conflicts.
* Database and collection-level operations.

MongoDB may automatically retry certain write conflicts internally.

Applications using multi-document transactions must still handle transient transaction errors and appropriate retry behavior.

# 🗁 Application-Level Locking Patterns

Some business operations require explicit coordination.

**Inventory reservation**

```sql
BEGIN;

UPDATE products
SET stock = stock - 1
WHERE id = 100
  AND stock > 0
RETURNING stock;

COMMIT;
```

The conditional update ensures stock is not decremented below zero by concurrent requests.

**Job claiming**

```sql
BEGIN;

SELECT id
FROM jobs
WHERE status = 'pending'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;

-- Update the selected job to processing.

COMMIT;
```

**Account transfer**

```sql
BEGIN;

SELECT id, balance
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

These examples illustrate how transactions and locking can protect business invariants.

# 🗁 Retry Strategies

Some concurrency errors are temporary and can be handled by retrying a transaction.

A robust retry strategy should include:

* A limited number of attempts.
* Exponential backoff.
* Random jitter.
* Error classification.
* Idempotent transaction design where possible.
* Logging and monitoring.

Conceptual example:

```javascript
async function retryTransaction(operation, maxAttempts = 3) {
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return await operation();
        } catch (error) {
            if (!isRetryableDatabaseError(error)) {
                throw error;
            }

            if (attempt === maxAttempts) {
                throw error;
            }

            const baseDelay = 100 * 2 ** (attempt - 1);
            const jitter = Math.random() * 100;

            await new Promise(resolve =>
                setTimeout(resolve, baseDelay + jitter)
            );
        }
    }
}
```

The `isRetryableDatabaseError` function must classify errors according to the database driver and transaction semantics.

Retry the entire transaction when required, not just the failed statement.

# 🗁 Lock Contention Optimization Checklist

When investigating contention:

* Identify blocked sessions.
* Identify blocking sessions.
* Inspect transaction duration.
* Find long-running transactions.
* Check for idle-in-transaction sessions.
* Inspect SQL statements involved.
* Examine indexes and query plans.
* Check whether many requests update the same rows.
* Review lock acquisition order.
* Reduce unnecessary transaction work.
* Use suitable lock timeouts.
* Consider batching large updates.
* Review transaction isolation requirements.
* Add bounded retries for retryable errors.
* Test under realistic concurrent workloads.

# 🗁 Practical Exercise

Create an accounts table:

```sql
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY,
    owner VARCHAR(100) NOT NULL,
    balance NUMERIC(12, 2) NOT NULL
);

INSERT INTO accounts (id, owner, balance)
VALUES
    (1, 'Alice', 1000),
    (2, 'Bob', 1500);
```

Open two database sessions.

**Session A**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

Keep the transaction open.

**Session B**

```sql
BEGIN;

UPDATE accounts
SET balance = balance + 50
WHERE id = 1;
```

Observe that Session B waits for Session A.

In Session A:

```sql
COMMIT;
```

Observe Session B continuing.

Then complete these tasks:

* Inspect the blocked session using `pg_stat_activity`.
* Identify blocking processes using `pg_blocking_pids()`.
* Inspect relevant entries in `pg_locks`.
* Configure a lock timeout.
* Repeat the test.
* Create a deadlock using two sessions and two rows.
* Observe PostgreSQL's deadlock detection.
* Repeat the operation using consistent lock ordering.
* Test `FOR UPDATE NOWAIT`.
* Test `FOR UPDATE SKIP LOCKED`.
* Document the observed behavior.

# 🗁 Knowledge Check

* What is a database lock?
* What is lock contention?
* Why are locks necessary?
* What is the difference between shared and exclusive locks?
* What is a row-level lock?
* How does PostgreSQL MVCC reduce reader-writer blocking?
* What does `SELECT FOR UPDATE` do?
* What is the difference between `NOWAIT` and `SKIP LOCKED`?
* What is a hot row?
* How can long-running transactions cause contention?
* What is a deadlock?
* How does consistent lock ordering reduce deadlock risk?
* What is the difference between `lock_timeout` and `statement_timeout`?
* How can PostgreSQL identify blocking sessions?
* What is an advisory lock?
* How can an application safely retry a failed transaction?

# 🗁 Key Takeaways

* Locks coordinate concurrent database operations and protect consistency.
* Lock contention occurs when transactions wait for conflicting locks.
* PostgreSQL MVCC reduces ordinary reader-writer blocking but does not eliminate locking.
* Long-running transactions can retain locks and increase latency.
* Hot rows can become major concurrency bottlenecks.
* Deadlocks occur when transactions form circular lock dependencies.
* Consistent lock acquisition order reduces deadlock risk.
* `NOWAIT` fails immediately when a conflicting lock prevents acquisition.
* `SKIP LOCKED` is useful for queue-like workloads.
* PostgreSQL provides `pg_locks`, `pg_stat_activity`, and `pg_blocking_pids()` for diagnosis.
* Short transactions and bounded retries improve concurrency management.
* Optimize contention based on observed workload behavior.

# 🗁 Further Reading

* PostgreSQL Explicit Locking: <https://www.postgresql.org/docs/current/explicit-locking.html>
* PostgreSQL Lock Monitoring: <https://www.postgresql.org/docs/current/monitoring-locks.html>
* PostgreSQL Transaction Isolation: <https://www.postgresql.org/docs/current/transaction-iso.html>
* PostgreSQL Runtime Configuration: <https://www.postgresql.org/docs/current/runtime-config-client.html>
* MySQL InnoDB Locking: <https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html>
* MongoDB Concurrency Control: <https://www.mongodb.com/docs/manual/faq/concurrency/>
