# Database Locking

Database locking is a concurrency-control mechanism that regulates simultaneous access to shared database resources.

When multiple transactions attempt to read or modify the same data, locks help prevent conflicting operations from producing incorrect results.

Locking is essential for maintaining data integrity in systems that support concurrent transactions.

Database systems use different lock types, modes, and strategies to coordinate access to:

* Rows.
* Tables.
* Indexes.
* Database metadata.
* Other shared resources.

PostgreSQL combines locking with Multi-Version Concurrency Control (MVCC) to support concurrent database operations.

# 🗁 Why Database Locking Matters

Consider an account with a balance of $1,000.

Two transactions attempt to withdraw money simultaneously:

* Transaction A withdraws $300.
* Transaction B withdraws $500.

Both transactions must coordinate their modifications to avoid overwriting one another or violating business rules.

Without appropriate concurrency control, an application could produce an incorrect final balance.

A database uses locks and other concurrency-control mechanisms to coordinate these operations.

# 🗁 What Is a Database Lock?

A database lock is a mechanism that controls whether a transaction can access or modify a particular database resource.

When a transaction acquires a lock, conflicting operations from other transactions may need to wait until that lock is released.

For example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 200
WHERE account_id = 101;

COMMIT;
```

`FOR UPDATE` acquires a row-level lock on the selected account row.

Another transaction attempting a conflicting update or row-locking operation on that row generally waits until the first transaction completes.

# 🗁 Lock Lifecycle

A typical lock lifecycle looks like this:

```text
Transaction begins
       |
       v
Requests a lock
       |
       v
Lock granted?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Access   Wait for
resource lock availability
   |       |
   v       |
Perform   |
operation |
   |       |
   v       |
COMMIT or ROLLBACK
   |
   v
Release transaction locks
```

In PostgreSQL, transaction-level locks are generally released when the transaction ends.

Some session-level advisory locks have different lifetimes and must be explicitly released or are released when the session ends.

# 🗁 Types of Database Locks

Database systems provide different lock types to support different concurrency requirements.

Common categories include:

* Shared locks.
* Exclusive locks.
* Row-level locks.
* Table-level locks.
* Page-level locks.
* Advisory locks.
* Predicate or range locks in systems that implement them.

The exact lock modes and behavior vary between database engines.

# 🗁 Shared Lock

A shared lock generally allows multiple transactions to read a resource while preventing conflicting modifications.

For example:

```text
Transaction A:
    Acquires shared lock

Transaction B:
    Acquires shared lock

Transaction C:
    Requests conflicting exclusive lock
    Must wait
```

Shared locks are useful when multiple transactions need compatible read access.

In PostgreSQL, row-level `FOR SHARE` and table-level `SHARE` are examples of locking operations with shared behavior.

However, ordinary PostgreSQL `SELECT` statements do not normally acquire row-level shared locks. MVCC allows ordinary readers to access appropriate row versions without blocking concurrent writers.

# 🗁 Exclusive Lock

An exclusive lock prevents conflicting access to a resource.

It is commonly associated with modifications that require exclusive coordination.

For example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

COMMIT;
```

PostgreSQL acquires a row-level lock on the modified row.

Another transaction attempting to update or lock the same row in a conflicting mode must wait until the first transaction finishes.

# 🗁 Shared vs Exclusive Locks

| Feature | Shared lock | Exclusive lock |
| --- | --- | --- |
| Read access | Compatible with other shared locks | Depends on lock mode and database |
| Concurrent shared locks | Generally allowed | Not compatible |
| Conflicting modifications | Blocked | Coordinated or blocked |
| Typical purpose | Coordinate read access | Protect modifications |

This is a conceptual comparison. PostgreSQL uses several specific lock modes rather than only two universal lock types.

# 🗁 Row-Level Locking

Row-level locking protects individual rows rather than locking an entire table against all modifications.

It allows unrelated records to be modified concurrently.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

COMMIT;
```

The selected row is locked for the transaction.

Another transaction can generally update a different account row without waiting for this particular row lock.

PostgreSQL provides four main row-level locking clauses:

* `FOR UPDATE`
* `FOR NO KEY UPDATE`
* `FOR SHARE`
* `FOR KEY SHARE`

# 🗁 FOR UPDATE

`FOR UPDATE` obtains the strongest ordinary row-level lock mode.

It prevents other transactions from acquiring conflicting row locks or modifying the selected row until the transaction ends.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE product_id = 10
FOR UPDATE;

UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE product_id = 10;

COMMIT;
```

Use it when an application must read a row and then make a decision based on its current state before modifying it.

# 🗁 FOR NO KEY UPDATE

`FOR NO KEY UPDATE` acquires a row-level lock weaker than `FOR UPDATE`.

It prevents conflicting updates but is compatible with `FOR KEY SHARE`.

This distinction matters when another transaction needs to protect a referenced key through a foreign-key operation.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE product_id = 10
FOR NO KEY UPDATE;

UPDATE products
SET description = 'Updated product'
WHERE product_id = 10;

COMMIT;
```

PostgreSQL may use this weaker lock mode for updates that do not modify key columns relevant to foreign-key references.

# 🗁 FOR SHARE

`FOR SHARE` acquires a shared row-level lock.

Multiple transactions can acquire compatible shared locks on the same row.

Conflicting updates and stronger row-locking operations must wait.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE product_id = 10
FOR SHARE;

COMMIT;
```

This is useful when an application needs to protect a row from modification during a transaction without intending to update it itself.

# 🗁 FOR KEY SHARE

`FOR KEY SHARE` acquires the weakest ordinary row-level lock mode.

It protects key values from changes that could affect foreign-key relationships.

It allows other transactions to acquire compatible locks and perform updates that do not conflict with the protected key.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE product_id = 10
FOR KEY SHARE;

COMMIT;
```

PostgreSQL also uses this lock mode internally in certain foreign-key checks.

# 🗁 Row-Level Lock Compatibility

PostgreSQL row-level lock modes have the following compatibility relationship:

| Requested lock | UPDATE | NO KEY UPDATE | SHARE | KEY SHARE |
| --- | ---: | ---: | ---: | ---: |
| UPDATE | No | No | No | No |
| NO KEY UPDATE | No | No | No | Yes |
| SHARE | No | No | Yes | Yes |
| KEY SHARE | No | Yes | Yes | Yes |

A `Yes` means the two lock modes are compatible.

A `No` means the requested locks conflict and cannot be held simultaneously on the same row.

# 🗁 Table-Level Locking

Table-level locks coordinate access to an entire table.

PostgreSQL uses several table-level lock modes.

Examples include:

* `ACCESS SHARE`
* `ROW SHARE`
* `ROW EXCLUSIVE`
* `SHARE UPDATE EXCLUSIVE`
* `SHARE`
* `SHARE ROW EXCLUSIVE`
* `EXCLUSIVE`
* `ACCESS EXCLUSIVE`

Example:

```sql
BEGIN;

LOCK TABLE accounts
IN SHARE MODE;

SELECT *
FROM accounts;

COMMIT;
```

The table lock coordinates access according to PostgreSQL's table-lock compatibility rules.

Table locks are acquired automatically by many SQL statements.

For example:

```sql
SELECT *
FROM accounts;
```

Normally acquires an `ACCESS SHARE` table lock.

An ordinary update:

```sql
UPDATE accounts
SET balance = balance + 100
WHERE account_id = 101;
```

Acquires a `ROW EXCLUSIVE` table lock and row-level locks on affected rows.

# 🗁 PostgreSQL Table Lock Compatibility

PostgreSQL table-level lock modes differ in their compatibility.

The following matrix shows whether two table lock modes are compatible:

| Lock mode | ACCESS SHARE | ROW SHARE | ROW EXCLUSIVE | SHARE UPDATE EXCLUSIVE | SHARE | SHARE ROW EXCLUSIVE | EXCLUSIVE | ACCESS EXCLUSIVE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ACCESS SHARE | Yes | Yes | Yes | Yes | Yes | Yes | Yes | No |
| ROW SHARE | Yes | Yes | Yes | Yes | Yes | Yes | No | No |
| ROW EXCLUSIVE | Yes | Yes | Yes | Yes | No | No | No | No |
| SHARE UPDATE EXCLUSIVE | Yes | Yes | Yes | No | No | No | No | No |
| SHARE | Yes | Yes | No | No | Yes | No | No | No |
| SHARE ROW EXCLUSIVE | Yes | Yes | No | No | No | No | No | No |
| EXCLUSIVE | Yes | No | No | No | No | No | No | No |
| ACCESS EXCLUSIVE | No | No | No | No | No | No | No | No |

This matrix describes table-level locks only. Row-level locks have a separate compatibility system.

# 🗁 Row-Level vs Table-Level Locking

| Feature | Row-level locking | Table-level locking |
| --- | --- | --- |
| Lock scope | Individual rows | Entire table |
| Concurrency | Generally higher | Depends on lock mode |
| Blocking | Usually limited to conflicting rows | Can affect many operations |
| Typical usage | Updating individual records | Schema changes and table-wide coordination |
| Example | `SELECT ... FOR UPDATE` | `LOCK TABLE ...` |

PostgreSQL often acquires both table-level and row-level locks for the same statement.

# 🗁 Page-Level Locking

Page-level locking protects a database page containing multiple records.

A page is a fixed-size unit of storage used by the database.

Page-level locks are commonly discussed in database concurrency architecture, but PostgreSQL does not use page-level locks as its primary mechanism for coordinating ordinary row updates.

PostgreSQL primarily uses row-level and table-level locks for these operations.

Page-level locking can still appear in specific internal operations and other database systems.

# 🗁 Advisory Locks

Advisory locks are application-defined locks.

Unlike ordinary row and table locks, advisory locks do not automatically protect a database row or enforce a table constraint.

Applications use them to coordinate operations around a logical resource.

For example, an application may prevent two workers from processing the same monthly report simultaneously.

PostgreSQL supports:

* Session-level advisory locks.
* Transaction-level advisory locks.

Example using a transaction-level advisory lock:

```sql
BEGIN;

SELECT pg_advisory_xact_lock(1001);

-- Perform an application-defined operation.

COMMIT;
```

The lock is automatically released when the transaction ends.

Session-level example:

```sql
SELECT pg_advisory_lock(1001);

-- Perform coordinated work.

SELECT pg_advisory_unlock(1001);
```

Session-level advisory locks remain held until explicitly released or the session ends.

# 🗁 Advisory Lock Functions

Common PostgreSQL advisory-lock functions include:

| Function | Purpose |
| --- | --- |
| `pg_advisory_lock` | Acquires a session-level exclusive advisory lock. |
| `pg_advisory_unlock` | Releases a session-level advisory lock. |
| `pg_try_advisory_lock` | Attempts to acquire a session-level lock without waiting. |
| `pg_advisory_xact_lock` | Acquires a transaction-level exclusive advisory lock. |
| `pg_try_advisory_xact_lock` | Attempts to acquire a transaction-level lock without waiting. |
| `pg_advisory_unlock_all` | Releases all session-level advisory locks held by the session. |

Advisory locks can be identified using either one 64-bit key or two 32-bit keys.

Applications must define a consistent key scheme so that different processes coordinate around the same logical resource.

# 🗁 Locking with NOWAIT

Normally, a transaction requesting a conflicting row lock waits until the lock becomes available.

PostgreSQL provides `NOWAIT` to avoid waiting.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE NOWAIT;

COMMIT;
```

If another transaction holds a conflicting row lock, PostgreSQL immediately raises an error.

This is useful when an application prefers to reject or retry an operation instead of waiting.

An error inside an explicit transaction normally places the transaction in an aborted state, so the application must roll back or recover through a savepoint.

# 🗁 Locking with SKIP LOCKED

`SKIP LOCKED` tells PostgreSQL to skip rows that cannot be locked immediately.

It is particularly useful for concurrent job-processing systems.

Example:

```sql
BEGIN;

SELECT *
FROM jobs
WHERE status = 'pending'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;

COMMIT;
```

A worker can select an available job without waiting for another worker that already locked a row.

A practical job-claiming operation:

```sql
BEGIN;

WITH next_job AS (
    SELECT job_id
    FROM jobs
    WHERE status = 'pending'
    ORDER BY created_at
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE jobs
SET
    status = 'processing',
    started_at = NOW()
WHERE job_id = (
    SELECT job_id
    FROM next_job
)
RETURNING *;

COMMIT;
```

Multiple workers can execute this pattern concurrently.

`SKIP LOCKED` provides an intentionally inconsistent view of locked rows. It is appropriate for queue-like workloads, not general-purpose reporting.

A production job queue also needs failure recovery, processing leases, retry limits, and a way to reclaim abandoned jobs.

# 🗁 Locking and MVCC

PostgreSQL uses Multi-Version Concurrency Control (MVCC) to manage visibility of row versions.

MVCC allows readers to access appropriate committed versions without normally waiting for concurrent row updates.

For example:

```text
Transaction A:
    Reads balance = 1,000

Transaction B:
    Updates balance = 800
    COMMIT

Transaction A:
    Continues reading its snapshot
```

Whether Transaction A sees the new value depends on its isolation level and statement snapshot.

MVCC reduces unnecessary blocking between readers and writers, but it does not eliminate locks.

Locks are still required for:

* Conflicting row modifications.
* Explicit row locking.
* Table-level coordination.
* Schema changes.
* Unique and foreign-key enforcement.
* Transaction coordination.
* Advisory-lock workflows.

# 🗁 Lock Waiting and Blocking

A transaction is blocked when it must wait for another transaction to release a conflicting lock.

Example:

```text
Transaction A:
    BEGIN
    SELECT * FROM accounts
    WHERE account_id = 101
    FOR UPDATE

Transaction B:
    BEGIN
    UPDATE accounts
    SET balance = balance - 100
    WHERE account_id = 101

Transaction B:
    Waits for Transaction A

Transaction A:
    COMMIT

Transaction B:
    Continues
```

Blocking is a normal part of database concurrency control.

However, long-running transactions and unnecessary locks can reduce throughput and increase application latency.

# 🗁 Lock Timeout

PostgreSQL provides `lock_timeout` to limit how long a statement waits to acquire a lock.

Example:

```sql
SET lock_timeout = '5s';
```

A transaction can also set the timeout locally:

```sql
BEGIN;

SET LOCAL lock_timeout = '3s';

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 101;

COMMIT;
```

If a required lock cannot be acquired within the configured timeout, PostgreSQL cancels the statement with an error.

Inside an explicit transaction, the application must handle the resulting aborted transaction state.

# 🗁 Statement Timeout vs Lock Timeout

These settings control different kinds of waiting and execution time.

| Setting | Purpose |
| --- | --- |
| `lock_timeout` | Limits time spent waiting to acquire a lock. |
| `statement_timeout` | Limits the total execution time of a statement. |
| `idle_in_transaction_session_timeout` | Terminates sessions that remain idle inside an open transaction beyond the configured duration. |

Example:

```sql
SET lock_timeout = '3s';

SET statement_timeout = '30s';

SET idle_in_transaction_session_timeout = '60s';
```

These settings help prevent certain forms of excessive waiting and long-lived transaction problems.

# 🗁 Inspecting Locks in PostgreSQL

PostgreSQL provides system views for investigating locks and blocked transactions.

**pg_locks**

Displays information about locks held or awaited by database processes.

```sql
SELECT
    locktype,
    database,
    relation,
    page,
    tuple,
    virtualxid,
    transactionid,
    mode,
    granted,
    pid
FROM pg_locks;
```

Important columns:

* `locktype`: Type of lock.
* `relation`: Related table or index identifier.
* `mode`: Requested lock mode.
* `granted`: Whether the lock has been granted.
* `pid`: Backend process identifier.

**pg_stat_activity**

Shows active database sessions and their current state.

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query,
    xact_start
FROM pg_stat_activity;
```

**Find blocking relationships**

PostgreSQL provides `pg_blocking_pids()` to identify processes blocking another backend.

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    blocker.pid AS blocker_pid,
    blocker.query AS blocker_query
FROM pg_stat_activity AS blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid))
    AS blocking_pid(pid)
JOIN pg_stat_activity AS blocker
    ON blocker.pid = blocking_pid.pid;
```

This query helps identify which sessions are waiting and which sessions are blocking them.

# 🗁 Common Locking Problems

**Long-Running Transactions**

Transactions that remain open for a long time can hold locks and delay other operations.

They can also prevent PostgreSQL from removing obsolete row versions needed by active snapshots.

**Lock Contention**

Many transactions compete for the same resources.

This can reduce throughput and increase latency.

**Deadlocks**

Two or more transactions wait for each other in a circular dependency.

PostgreSQL detects deadlocks and aborts one transaction to break the cycle.

Deadlocks are covered in the next document.

**Lock Escalation**

Some database systems can replace many fine-grained locks with a broader lock.

PostgreSQL does not implement traditional automatic row-to-table lock escalation in the same way as SQL Server.

**Unnecessary Explicit Locking**

Using `FOR UPDATE` for every query can create avoidable contention.

Use explicit locking only when the operation requires it.

# 🗁 Locking Best Practices

* Keep transactions short.
* Acquire locks as late as practical.
* Release locks promptly by committing or rolling back.
* Access shared resources in a consistent order.
* Use conditional updates for simple atomic business operations.
* Use `FOR UPDATE` when a read-modify-write workflow requires row protection.
* Use `NOWAIT` when waiting is not acceptable.
* Use `SKIP LOCKED` for suitable concurrent work-queue patterns.
* Avoid external network calls while holding database locks.
* Configure sensible lock and statement timeouts.
* Monitor blocking sessions and long-running transactions.
* Handle deadlocks and serialization failures with bounded retries.
* Use advisory locks only when the application defines a reliable coordination protocol.
* Do not assume that MVCC eliminates the need for locks.

# 🗁 Practical Exercises

**Exercise: Row-Level Locking**

Create an `accounts` table with several records.

Open two PostgreSQL sessions.

Lock one account using `SELECT FOR UPDATE` in Session A.

Attempt to update the same account from Session B.

Observe how the second session waits.

**Exercise: Lock Compatibility**

Use two sessions to test:

* `FOR SHARE`
* `FOR KEY SHARE`
* `FOR NO KEY UPDATE`
* `FOR UPDATE`

Observe which combinations can coexist.

**Exercise: NOWAIT**

Lock a row in Session A.

Attempt to lock the same row using `FOR UPDATE NOWAIT` in Session B.

Observe the immediate error.

**Exercise: SKIP LOCKED**

Create a jobs table containing several pending jobs.

Run the job-claiming query from two sessions.

Verify that workers can claim different unlocked jobs.

**Exercise: Advisory Locks**

Acquire a transaction-level advisory lock in Session A.

Attempt to acquire the same lock in Session B.

Observe the blocking behavior.

**Exercise: Blocking Investigation**

Create a transaction that holds a row lock.

Use `pg_stat_activity`, `pg_locks`, and `pg_blocking_pids()` to identify the blocked and blocking sessions.

**Exercise: Lock Timeout**

Configure a short `lock_timeout`.

Attempt to acquire a lock held by another session.

Observe how PostgreSQL handles the timeout.

# 🗁 Knowledge Check

1. What is a database lock?
2. Why are locks important for concurrent transactions?
3. What is the difference between shared and exclusive locking?
4. What is row-level locking?
5. What is the difference between `FOR UPDATE` and `FOR SHARE`?
6. What is the purpose of `FOR KEY SHARE`?
7. What are PostgreSQL table-level lock modes?
8. What is an advisory lock?
9. What is the difference between session-level and transaction-level advisory locks?
10. What does `NOWAIT` do?
11. How does `SKIP LOCKED` help concurrent workers?
12. How does MVCC reduce reader-writer blocking?
13. How can `pg_blocking_pids()` help investigate lock contention?
14. What is the difference between `lock_timeout` and `statement_timeout`?
15. Why should transactions remain short?

# 🗁 Key Takeaways

* Database locking coordinates concurrent access to shared resources.
* PostgreSQL provides row-level and table-level lock modes.
* `FOR UPDATE` protects selected rows against conflicting modifications and row locks.
* `FOR SHARE`, `FOR NO KEY UPDATE`, and `FOR KEY SHARE` provide different row-locking guarantees.
* Advisory locks coordinate application-defined resources.
* `NOWAIT` avoids waiting for conflicting locks.
* `SKIP LOCKED` is useful for concurrent job-processing workflows.
* PostgreSQL combines MVCC with locking to manage concurrency.
* Long-running transactions can cause blocking and operational problems.
* `pg_locks`, `pg_stat_activity`, and `pg_blocking_pids()` help investigate lock contention.
* Deadlocks require separate handling and are covered in the next document.

# 🗁 Further Reading

* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Documentation — SELECT and Locking Clauses](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — LOCK](https://www.postgresql.org/docs/current/sql-lock.html)
* [PostgreSQL Documentation — Advisory Lock Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
* [PostgreSQL Documentation — Lock Monitoring](https://www.postgresql.org/docs/current/monitoring-locks.html)
* [PostgreSQL Documentation — pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL Documentation — Runtime Configuration](https://www.postgresql.org/docs/current/runtime-config-client.html)
