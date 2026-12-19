# PostgreSQL Locking

**Locking** is a concurrency-control mechanism that PostgreSQL uses to coordinate access to database objects and rows when multiple transactions execute simultaneously.

Locks help prevent conflicting operations from interfering with one another.

For example:

* One transaction updates an account balance.
* Another transaction attempts to update the same account.
* A third transaction reads the account.
* Another transaction attempts to delete the account.

PostgreSQL uses different lock types to control these operations while allowing as much concurrency as possible.

Understanding locking is essential for designing reliable database applications, troubleshooting blocked queries, and preventing performance problems.

# 🗁 What Is Locking?

A lock is a mechanism that restricts certain operations on a database resource while another transaction is using it.

Consider an account:

```text
Account ID: 1
Balance:    1000.00
```

Transaction A:

```sql
BEGIN;

UPDATE accounts
SET balance = 900
WHERE id = 1;
```

Transaction A modifies the account but has not committed.

Transaction B:

```sql
BEGIN;

UPDATE accounts
SET balance = 800
WHERE id = 1;
```

Transaction B must wait because Transaction A is currently modifying the same row.

When Transaction A commits or rolls back, Transaction B can continue.

This prevents conflicting updates from executing as though they were independent.

# 🗁 Why PostgreSQL Uses Locks

PostgreSQL uses locks for several purposes:

* Protecting rows during updates and deletes.
* Coordinating concurrent transactions.
* Protecting table structures during schema changes.
* Preventing conflicting operations.
* Maintaining referential integrity.
* Coordinating maintenance operations.
* Supporting explicit application-level synchronization.

Locks do not mean that every query must wait for every other query.

PostgreSQL uses multiple lock modes with different compatibility rules to maximize concurrency.

# 🗁 MVCC and Locking

PostgreSQL combines MVCC with locking.

These mechanisms solve different problems.

**MVCC**

* Maintains multiple row versions.
* Allows readers to access appropriate snapshots.
* Reduces conflicts between ordinary reads and writes.
* Provides consistent visibility according to transaction isolation.

**Locking**

* Coordinates conflicting modifications.
* Protects database structures.
* Prevents incompatible operations from executing simultaneously.
* Supports explicit synchronization.

For example, an ordinary SELECT generally does not block an UPDATE, and an UPDATE generally does not block an ordinary SELECT.

This is possible because readers can access an older visible row version while a writer creates a newer version.

However, locking still occurs internally during many database operations.

# 🗁 PostgreSQL Lock Categories

PostgreSQL uses several categories of locks.

Important categories include:

* Table-level locks.
* Row-level locks.
* Page-level locks.
* Advisory locks.
* Predicate locks.

Each category protects different resources and supports different concurrency requirements.

# 🗁 Table-Level Locks

Table-level locks protect relations such as tables.

PostgreSQL automatically acquires table locks when executing SQL statements.

For example:

```sql
SELECT *
FROM users;
```

An ordinary SELECT acquires an `ACCESS SHARE` lock.

An UPDATE acquires a `ROW EXCLUSIVE` table lock.

These locks usually coexist, allowing ordinary reads and writes to run concurrently.

# 🗁 Common Table Lock Modes

PostgreSQL provides several table-level lock modes.

| Lock Mode | Typical Usage |
| --- | --- |
| ACCESS SHARE | Ordinary SELECT |
| ROW SHARE | SELECT FOR UPDATE and SELECT FOR SHARE |
| ROW EXCLUSIVE | INSERT, UPDATE, DELETE, MERGE |
| SHARE UPDATE EXCLUSIVE | VACUUM, ANALYZE, certain maintenance operations |
| SHARE | Some index-building and explicit locking operations |
| SHARE ROW EXCLUSIVE | Certain maintenance and explicit locking operations |
| EXCLUSIVE | Explicit exclusive table locking |
| ACCESS EXCLUSIVE | DROP TABLE, TRUNCATE, and many ALTER TABLE operations |

These modes have different compatibility rules.

For example:

* ACCESS SHARE is compatible with most table lock modes.
* ROW EXCLUSIVE is compatible with ordinary SELECT operations.
* ACCESS EXCLUSIVE conflicts with every other table lock mode.

# 🗁 Understanding Table Lock Compatibility

Consider two transactions.

Transaction A:

```sql
BEGIN;

SELECT *
FROM users;
```

Transaction A holds an ACCESS SHARE lock on `users`.

Transaction B:

```sql
BEGIN;

UPDATE users
SET name = 'Updated User'
WHERE id = 1;
```

Transaction B can execute without waiting for Transaction A's ordinary SELECT lock.

However, consider:

Transaction A:

```sql
BEGIN;

SELECT *
FROM users;
```

Transaction B:

```sql
BEGIN;

TRUNCATE TABLE users;
```

TRUNCATE requires an ACCESS EXCLUSIVE lock.

It conflicts with Transaction A's ACCESS SHARE lock, so Transaction B must wait until Transaction A releases its lock.

Finish Transaction A:

```sql
COMMIT;
```

Transaction B can now continue.

# 🗁 Explicit Table Locks

You can explicitly acquire a table lock using `LOCK TABLE`.

Syntax:

```sql
LOCK TABLE table_name
IN lock_mode MODE;
```

Example:

```sql
BEGIN;

LOCK TABLE accounts
IN SHARE MODE;

SELECT *
FROM accounts;

COMMIT;
```

This acquires a SHARE lock on the table until the transaction ends.

Another example:

```sql
BEGIN;

LOCK TABLE accounts
IN ACCESS EXCLUSIVE MODE;

UPDATE accounts
SET balance = balance + 100
WHERE id = 1;

COMMIT;
```

ACCESS EXCLUSIVE is highly restrictive because it conflicts with all other table lock modes.

Use explicit table locks only when the required synchronization cannot be achieved through ordinary statements or more targeted locking.

# 🗁 Row-Level Locks

Row-level locks protect individual rows rather than entire tables.

PostgreSQL automatically acquires row-level locks when modifying rows.

For example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

The modified row is locked against conflicting operations until the transaction finishes.

Other transactions can continue working with unrelated rows.

Example:

Transaction A:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

Transaction B:

```sql
BEGIN;

UPDATE accounts
SET balance = balance + 200
WHERE id = 2;

COMMIT;
```

Because the transactions modify different rows, they can generally proceed concurrently.

# 🗁 PostgreSQL Row Lock Modes

PostgreSQL provides four principal row-level lock modes.

| Row Lock Mode | Purpose |
| --- | --- |
| FOR KEY SHARE | Protects key values from conflicting changes |
| FOR SHARE | Prevents conflicting updates and deletes |
| FOR NO KEY UPDATE | Prevents other conflicting modifications without taking the strongest row lock |
| FOR UPDATE | Acquires the strongest ordinary row-level lock |

These modes are acquired through SQL locking clauses and internally by modification operations.

A row-level lock is held until the transaction ends.

# 🗁 SELECT FOR UPDATE

`SELECT FOR UPDATE` explicitly locks selected rows for subsequent modification.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Other transactions attempting conflicting modifications or row-locking operations on that row must wait.

This is useful when an application must:

* Read a row.
* Make a decision based on its current values.
* Modify that row safely.
* Prevent another transaction from modifying it in between.

# 🗁 SELECT FOR NO KEY UPDATE

`FOR NO KEY UPDATE` acquires a weaker row-level lock than `FOR UPDATE`.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR NO KEY UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

This is useful when modifying non-key columns without requiring the stronger protection associated with key-changing updates.

PostgreSQL frequently uses this lock mode internally for updates that do not modify columns covered by a suitable unique index usable as a foreign-key target.

# 🗁 SELECT FOR SHARE

`FOR SHARE` allows multiple transactions to acquire compatible share locks on the same rows.

However, it prevents conflicting updates and deletes.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE id = 10
FOR SHARE;

COMMIT;
```

This can be useful when multiple transactions need to protect a row from modification while performing related operations.

# 🗁 SELECT FOR KEY SHARE

`FOR KEY SHARE` is the weakest of the four principal row-level locking modes.

It protects key values from changes that could affect references to the row.

Example:

```sql
BEGIN;

SELECT *
FROM users
WHERE id = 10
FOR KEY SHARE;

COMMIT;
```

This mode is particularly relevant to foreign-key relationships.

For example, PostgreSQL can use key-share locking when checking that a referenced row exists during a foreign-key operation.

# 🗁 NOWAIT

Normally, a locking query waits if another transaction holds a conflicting lock.

`NOWAIT` changes this behavior.

Instead of waiting, PostgreSQL immediately reports an error when the requested row lock cannot be acquired.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE NOWAIT;

COMMIT;
```

If another transaction already holds a conflicting row lock, PostgreSQL reports an error similar to:

```text
ERROR: could not obtain lock on row in relation "accounts"
```

This is useful when an application prefers to fail quickly rather than wait for a resource.

# 🗁 SKIP LOCKED

`SKIP LOCKED` tells PostgreSQL to skip rows that cannot be locked immediately.

Example:

```sql
BEGIN;

SELECT *
FROM jobs
WHERE status = 'pending'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 5;

COMMIT;
```

Instead of waiting for locked rows, PostgreSQL returns other available matching rows.

This is especially useful for concurrent job-processing systems.

**Important:** SKIP LOCKED intentionally provides an inconsistent view of the selected rows. It is appropriate for queue-like workloads, not general-purpose reporting.

# 🗁 Job Queue Example

Create a job queue:

```sql
CREATE TABLE jobs (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload JSONB NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert sample jobs:

```sql
INSERT INTO jobs (payload)
VALUES
    ('{"task": "send-email"}'),
    ('{"task": "generate-report"}'),
    ('{"task": "process-payment"}');
```

A worker can claim a job atomically:

```sql
BEGIN;

WITH selected_job AS (
    SELECT id
    FROM jobs
    WHERE status = 'pending'
    ORDER BY created_at, id
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE jobs
SET status = 'processing'
WHERE id = (SELECT id FROM selected_job)
RETURNING *;

COMMIT;
```

Multiple workers can execute this query concurrently.

Each worker attempts to claim an available job.

Because locked rows are skipped, workers can claim different jobs without waiting for one another.

A production queue should also consider:

* Job ownership.
* Processing timestamps.
* Retry counts.
* Lease expiration.
* Failed-job handling.
* Idempotent processing.
* Recovery of abandoned jobs.

# 🗁 Locking and Foreign Keys

PostgreSQL uses row-level locking to maintain referential integrity.

Consider:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id)
);
```

When inserting an order, PostgreSQL must verify that the referenced customer exists.

Foreign-key checks can acquire a KEY SHARE lock on the referenced row.

This prevents another transaction from deleting that customer or changing the referenced key in a conflicting way while the foreign-key check is being protected.

Foreign-key relationships therefore participate in concurrency control even when application code does not explicitly request locks.

# 🗁 Page-Level Locks

Page-level locks protect individual pages of database storage during certain operations.

A page is a fixed-size block of database storage containing multiple rows or index entries.

PostgreSQL uses page-level locking internally in situations such as index access and maintenance.

Unlike row-level locks, page-level locks are generally held only for short periods while a database operation accesses or modifies a page.

They are not normally managed directly by application SQL.

# 🗁 Advisory Locks

Advisory locks are application-defined locks.

Unlike ordinary row and table locks, advisory locks are not automatically associated with a particular table row or database object.

Applications decide what a lock identifier represents.

For example, an application might use an advisory lock to ensure that only one process performs a scheduled task at a time.

PostgreSQL provides two common advisory-lock identifier forms:

* A single 64-bit key.
* Two 32-bit keys.

Example using a transaction-level advisory lock:

```sql
BEGIN;

SELECT pg_advisory_xact_lock(1001);

-- Perform a protected operation.

COMMIT;
```

The lock is automatically released when the transaction ends.

Try to acquire a transaction-level advisory lock without waiting:

```sql
SELECT pg_try_advisory_xact_lock(1001);
```

The function returns:

```text
true
```

if the lock was acquired, or:

```text
false
```

if it could not be acquired immediately.

# 🗁 Session-Level Advisory Locks

PostgreSQL also provides session-level advisory locks.

Example:

```sql
SELECT pg_advisory_lock(2001);
```

Release the lock:

```sql
SELECT pg_advisory_unlock(2001);
```

Session-level locks remain held until explicitly released or the database session ends.

They are not automatically released by transaction rollback.

This distinction is important when using connection pools because a database session may be reused by another application request.

Always design session-level advisory locking carefully to avoid accidentally retaining locks across unrelated requests.

# 🗁 Predicate Locks

Predicate locks are used by PostgreSQL's Serializable Snapshot Isolation implementation.

They help detect read/write dependencies between concurrent transactions.

Unlike ordinary row locks, predicate locks do not necessarily block another transaction from modifying the matching data.

Instead, PostgreSQL uses them to identify dependencies that could create a serialization anomaly.

When a dangerous dependency structure is detected, PostgreSQL may abort a transaction with a serialization failure.

Predicate locks can be observed in PostgreSQL's lock monitoring views.

They are represented by the `SIReadLock` mode in `pg_locks`.

# 🗁 Lock Duration

Most transaction-level locks remain held until the transaction ends.

For example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;

-- The row lock remains held here.

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

The row lock is released when the transaction commits.

It is also released when the transaction rolls back.

This is why long-running transactions can create significant contention.

A transaction that performs lengthy application processing while holding locks can prevent other sessions from making progress.

Keep transactions focused and short.

# 🗁 Lock Timeouts

PostgreSQL provides settings that control how long operations wait for locks.

**lock_timeout**

Specifies the maximum time an operation may wait to acquire a lock.

Example:

```sql
SET lock_timeout = '5s';
```

If the required lock cannot be acquired within the configured duration, PostgreSQL cancels the statement with a lock timeout error.

**statement_timeout**

Limits the total execution time of a statement:

```sql
SET statement_timeout = '30s';
```

**deadlock_timeout**

Controls how long PostgreSQL waits before checking whether a lock wait has formed a deadlock.

Example:

```sql
SHOW deadlock_timeout;
```

These settings have different purposes:

| Setting | Purpose |
| --- | --- |
| lock_timeout | Limits lock-acquisition waiting time |
| statement_timeout | Limits total statement execution time |
| deadlock_timeout | Controls when deadlock detection is triggered |

A lock timeout is not the same as a deadlock.

A timeout means the configured waiting period expired. A deadlock means PostgreSQL detected a circular dependency between transactions.

# 🗁 Inspect Active Locks

PostgreSQL exposes lock information through the `pg_locks` system view.

Example:

```sql
SELECT
    locktype,
    relation::regclass AS relation,
    mode,
    granted,
    pid
FROM pg_locks
ORDER BY pid, relation;
```

Important columns:

| Column | Description |
| --- | --- |
| locktype | Type of lock |
| relation | Related database relation, when applicable |
| mode | Lock mode |
| granted | Whether the lock has been acquired |
| pid | Process ID of the PostgreSQL backend |

A lock with `granted = false` indicates that a process is waiting to acquire that lock.

Not every lock has a relation value. Some locks protect transaction IDs, virtual transactions, pages, tuples, or other resources.

# 🗁 Find Blocked Queries

The `pg_stat_activity` view provides information about active database sessions.

Example:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

This identifies sessions waiting on locks.

To investigate which sessions are blocking others, use `pg_blocking_pids()`:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    blocker.pid AS blocker_pid,
    blocker.query AS blocker_query
FROM pg_stat_activity AS blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid)) AS blocking_pid(pid)
JOIN pg_stat_activity AS blocker
    ON blocker.pid = blocking_pid.pid;
```

This helps identify the relationship between blocked sessions and their blockers.

# 🗁 Cancel or Terminate a Blocking Query

PostgreSQL provides functions for managing backend processes.

Cancel the currently executing statement:

```sql
SELECT pg_cancel_backend(12345);
```

Terminate a backend session:

```sql
SELECT pg_terminate_backend(12345);
```

The difference:

* `pg_cancel_backend()` requests cancellation of the current query.
* `pg_terminate_backend()` terminates the database session.

Terminating a session also causes its active transaction to be rolled back.

Use these operations only after identifying the affected session and understanding its workload.

# 🗁 Common Locking Problems

**Lock Contention**

Lock contention occurs when multiple transactions compete for the same resource.

Example:

* Many workers update the same inventory row.
* Each worker waits for the previous transaction.
* Throughput decreases.

Possible solutions:

* Reduce transaction duration.
* Avoid unnecessary updates.
* Use smaller transactions.
* Distribute workloads across independent rows.
* Review the application data model.

**Long-Running Transactions**

A transaction that remains open for a long time can retain locks and delay other operations.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance + 100
WHERE id = 1;

-- Application performs lengthy external processing.

COMMIT;
```

Avoid keeping transactions open while waiting for external services, user input, or lengthy application processing.

**Unexpected Table Locking**

Some DDL operations require restrictive table locks.

For example:

```sql
ALTER TABLE users
ADD COLUMN status TEXT;
```

Depending on the operation, PostgreSQL may require an ACCESS EXCLUSIVE lock.

Such operations can wait behind active transactions and block new queries that need conflicting locks.

Plan schema changes carefully, especially on heavily used tables.

# 🗁 Best Practices

* Keep transactions short.
* Access shared resources in a consistent order.
* Avoid unnecessary explicit locks.
* Prefer row-level locking when table-level locking is unnecessary.
* Use `NOWAIT` when waiting is undesirable.
* Use `SKIP LOCKED` for appropriate queue-processing workloads.
* Use advisory locks only when application-level synchronization is required.
* Configure lock timeouts according to application requirements.
* Monitor `pg_locks` and `pg_stat_activity`.
* Investigate blocking sessions before terminating them.
* Avoid holding locks while performing external API calls.
* Use database constraints to enforce data integrity.
* Handle deadlock and serialization failures in application code.

# 🗁 Practical Exercises

**Exercise: Table-Level Locking**

* Create a test table.
* Start a transaction in Session A.
* Execute a SELECT statement.
* Start a transaction in Session B.
* Execute TRUNCATE on the same table.
* Observe the waiting behavior.
* Commit Session A and observe Session B.

**Exercise: Row-Level Locking**

* Create an accounts table.
* Lock one row using `FOR UPDATE`.
* Attempt to update that row from another session.
* Observe how the second session waits.
* Commit the first transaction.
* Observe the second transaction continuing.

**Exercise: NOWAIT**

* Lock a row in Session A.
* Execute `SELECT FOR UPDATE NOWAIT` in Session B.
* Observe the immediate error.
* Release the first transaction's lock.

**Exercise: SKIP LOCKED**

* Create a jobs table.
* Insert multiple pending jobs.
* Lock one job in Session A.
* Execute a queue-selection query using `FOR UPDATE SKIP LOCKED` in Session B.
* Observe that the locked job is skipped.

**Exercise: Advisory Locks**

* Acquire an advisory transaction lock.
* Attempt to acquire the same lock in another session.
* Observe the waiting behavior.
* Commit the first transaction.
* Observe the second session acquiring the lock.

**Exercise: Lock Monitoring**

* Create two sessions with conflicting operations.
* Inspect `pg_locks`.
* Query `pg_stat_activity`.
* Use `pg_blocking_pids()` to identify blockers.
* Cancel or terminate a test session and observe the result.

# 🗁 Knowledge Check

* What is database locking?
* Why does PostgreSQL use both MVCC and locks?
* What is a table-level lock?
* What is a row-level lock?
* Which table lock mode does an ordinary SELECT acquire?
* Which table lock mode is required by TRUNCATE?
* What is the difference between FOR UPDATE and FOR NO KEY UPDATE?
* What does FOR SHARE do?
* What is FOR KEY SHARE used for?
* What is the purpose of NOWAIT?
* How does SKIP LOCKED work?
* Why is SKIP LOCKED useful for job queues?
* What are advisory locks?
* What is the difference between transaction-level and session-level advisory locks?
* What are predicate locks?
* What is lock contention?
* What is the difference between lock_timeout and statement_timeout?
* How can you identify blocked PostgreSQL sessions?
* What does `pg_blocking_pids()` return?
* When should you use `pg_cancel_backend()`?
* Why should transactions remain short?

# 🗁 Key Takeaways

* PostgreSQL uses locking to coordinate concurrent database operations.
* MVCC and locking work together but solve different problems.
* Table-level locks protect database relations.
* Row-level locks protect individual rows.
* PostgreSQL provides four principal row-level locking modes.
* `SELECT FOR UPDATE` is useful for safely reading and modifying selected rows.
* `NOWAIT` avoids waiting for conflicting locks.
* `SKIP LOCKED` is useful for concurrent queue processing.
* Advisory locks support application-defined synchronization.
* Predicate locks help Serializable Snapshot Isolation detect dangerous dependencies.
* Long-running transactions can create lock contention.
* `pg_locks`, `pg_stat_activity`, and `pg_blocking_pids()` are essential diagnostic tools.

# 🗁 Further Reading

* [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Locking Clauses](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
* [PostgreSQL LOCK](https://www.postgresql.org/docs/current/sql-lock.html)
* [PostgreSQL Advisory Lock Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
* [PostgreSQL System View: pg_locks](https://www.postgresql.org/docs/current/view-pg-locks.html)
* [PostgreSQL System View: pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY)
