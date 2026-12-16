# PostgreSQL Deadlocks

**Deadlocks** occur when two or more transactions are waiting for resources held by one another, creating a circular dependency that prevents any of them from continuing.

PostgreSQL automatically detects deadlocks and resolves them by aborting one of the involved transactions.

Deadlocks are important in database development because they can cause transaction failures, interrupt application workflows, and reduce system throughput.

Understanding how deadlocks happen and how to prevent them is essential when building applications with concurrent database operations.

# 🗁 What Is a Deadlock?

A deadlock occurs when transactions hold locks that other transactions need, while simultaneously waiting for locks held by those other transactions.

Consider two accounts:

```text
Account A: ID 1
Account B: ID 2
```

Transaction A locks Account A and attempts to lock Account B.

Transaction B locks Account B and attempts to lock Account A.

Neither transaction can proceed.

This creates a deadlock.

### 🖆 Deadlock Architecture

```mermaid
flowchart TD
    T1["Transaction T1"]
    T2["Transaction T2"]

    R1[("Resource A")]
    R2[("Resource B")]

    T1 -->|"Holds"| R1
    T1 -.->|"Waits for"| R2

    T2 -->|"Holds"| R2
    T2 -.->|"Waits for"| R1

    R1 -->|"Locked by"| T1
    R2 -->|"Locked by"| T2

    style T1 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style T2 fill:#fce7f3,stroke:#db2777,color:#831843
    style R1 fill:#dcfce7,stroke:#16a34a,color:#14532d
    style R2 fill:#fef3c7,stroke:#d97706,color:#78350f
```

### 🖆 How a Deadlock Happens

Consider two transactions updating two database records:

```mermaid
sequenceDiagram
    participant T1 as Transaction 1
    participant DB as Database
    participant T2 as Transaction 2

    T1->>DB: Lock Resource A
    T2->>DB: Lock Resource B

    T1->>DB: Request Resource B
    DB-->>T1: Waiting (locked by T2)

    T2->>DB: Request Resource A
    DB-->>T2: Waiting (locked by T1)

    Note over T1,T2: Circular wait — Deadlock detected

    DB->>T2: Abort transaction (victim)
    Note over DB: Release T2 locks
    DB-->>T1: Grant access to Resource B
    T1->>DB: Continue and commit
```

### 🖆 Four Necessary Conditions

A deadlock can occur when all four conditions exist simultaneously:

| Condition        | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| Mutual Exclusion | A resource can be held by only one transaction at a time.           |
| Hold and Wait    | A transaction holds one resource while waiting for another.         |
| No Preemption    | Resources cannot be forcibly taken away under normal locking rules. |
| Circular Wait    | Transactions form a circular chain of resource dependencies.        |

### 🖆 Example SQL Transactions

**Transaction 1**

```
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

**Transaction 2**

```
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE id = 2;

UPDATE accounts
SET balance = balance + 200
WHERE id = 1;

COMMIT;
```

If both transactions execute concurrently:

* Transaction 1 locks account `1` and waits for account `2`.
* Transaction 2 locks account `2` and waits for account `1`.
* A circular wait occurs.

### 🖆 Deadlock Prevention

* **Consistent Lock Ordering:** Always acquire resources in the same order.
* **Short Transactions:** Minimize the time locks are held.
* **Deadlock Detection:** Allow the database to detect cycles in the wait-for graph.
* **Transaction Retry:** Retry transactions aborted because of deadlocks.
* **Appropriate Isolation:** Choose an isolation level that meets application requirements without unnecessary locking.

### 🖆 Key Concept

A deadlock is not simply a slow query or a long-running transaction. It is a circular dependency in which transactions cannot proceed without another transaction releasing a resource.

Database systems such as PostgreSQL detect deadlocks and abort one transaction to break the cycle.

# 🗁 How Deadlocks Happen

Consider the following two transactions.

**Transaction A**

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

**Transaction B**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE id = 2;

UPDATE accounts
SET balance = balance + 200
WHERE id = 1;

COMMIT;
```

Both transactions update the same two rows but in opposite orders.

A possible execution sequence:

| Step | Transaction A | Transaction B |
| --- | --- | --- |
| 1 | Locks Account 1 | |
| 2 | | Locks Account 2 |
| 3 | Requests Account 2 | |
| 4 | Waits for Transaction B | |
| 5 | | Requests Account 1 |
| 6 | | Waits for Transaction A |

Now:

* Transaction A waits for Transaction B.
* Transaction B waits for Transaction A.

Neither can continue.

This is a deadlock.

# 🗁 Circular Wait

Circular wait is the defining condition of a deadlock.

A simplified dependency diagram:

```text
Transaction A
      |
      | waits for
      v
Transaction B
      |
      | waits for
      v
Transaction A
```

A transaction cannot acquire a resource because another transaction holds it, and that transaction cannot continue because it needs a resource held by the first transaction.

# 🗁 Four Necessary Conditions for Deadlocks

Computer science commonly describes four necessary conditions for a deadlock.

All four must exist for a traditional resource-allocation deadlock.

**Mutual Exclusion**

A resource cannot be used simultaneously by conflicting operations.

For example, incompatible row-level locks cannot be held by different transactions at the same time.

**Hold and Wait**

A transaction holds one resource while waiting for another.

For example, Transaction A holds a lock on Account 1 while waiting for Account 2.

**No Preemption**

A resource cannot simply be taken away from a transaction while it is using it.

In PostgreSQL, conflicting locks are generally released when the transaction ends, rather than arbitrarily removing a lock from a running transaction.

**Circular Wait**

A group of transactions forms a circular dependency.

For example:

```text
Transaction A → waits for B
Transaction B → waits for C
Transaction C → waits for A
```

Breaking any one of these conditions prevents that particular deadlock pattern.

# 🗁 PostgreSQL Deadlock Detection

PostgreSQL automatically detects deadlocks.

It does not allow transactions to wait forever when a circular lock dependency is detected.

The server periodically checks lock waits after the configured deadlock timeout.

When PostgreSQL detects a deadlock, it selects one transaction as the victim and aborts it.

Example error:

```text
ERROR: deadlock detected
DETAIL: Process 12345 waits for ShareLock on transaction 67890;
blocked by process 12346.

Process 12346 waits for ShareLock on transaction 67891;
blocked by process 12345.

HINT: See server log for query details.
SQLSTATE: 40P01
```

The exact message depends on the deadlock and the PostgreSQL version.

The selected transaction is rolled back.

The other transaction can continue once the conflicting locks are released.

# 🗁 SQLSTATE 40P01

PostgreSQL uses SQLSTATE `40P01` for deadlock detection.

Applications should recognize this error and handle it appropriately.

Important transaction-related SQLSTATE codes:

| SQLSTATE | Meaning |
| --- | --- |
| 40001 | Serialization failure |
| 40P01 | Deadlock detected |
| 55P03 | Lock not available |
| 57014 | Query canceled |

These errors represent different situations.

* `40001` indicates a serialization failure.
* `40P01` indicates a deadlock.
* `55P03` commonly occurs when a locking operation cannot acquire a lock immediately, such as with NOWAIT.
* `57014` indicates that a query was canceled, including through statement timeout or explicit cancellation.

# 🗁 Reproducing a Deadlock

You can reproduce a deadlock using two PostgreSQL sessions.

First, create a table:

```sql
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY,
    balance NUMERIC(12, 2) NOT NULL
);

INSERT INTO accounts (id, balance)
VALUES
    (1, 1000.00),
    (2, 2000.00);
```

Open two PSQL sessions connected to the same database.

**Session A**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

This locks Account 1.

**Session B**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE id = 2;
```

This locks Account 2.

**Session A**

```sql
UPDATE accounts
SET balance = balance + 100
WHERE id = 2;
```

Session A waits because Session B holds the conflicting lock on Account 2.

**Session B**

```sql
UPDATE accounts
SET balance = balance + 200
WHERE id = 1;
```

Session B requests Account 1, which is locked by Session A.

PostgreSQL now detects the circular dependency.

One transaction receives a deadlock error.

Example:

```text
ERROR: deadlock detected
SQLSTATE: 40P01
```

The transaction selected as the victim is aborted.

The other transaction can continue.

Check the final balances:

```sql
SELECT *
FROM accounts
ORDER BY id;
```

Because one transaction was rolled back, only the surviving transaction's changes are committed.

# 🗁 Deadlock Versus Lock Waiting

Not every lock wait is a deadlock.

A lock wait occurs when one transaction is waiting for another transaction to release a conflicting lock.

Example:

```text
Transaction A holds Account 1.

Transaction B requests Account 1.

Transaction B waits.
```

There is no deadlock if Transaction A can continue and eventually commit or roll back.

A deadlock requires a circular dependency.

Comparison:

| Lock Waiting | Deadlock |
| --- | --- |
| One transaction waits for another | Transactions wait in a cycle |
| Can resolve naturally | Requires deadlock resolution |
| Does not necessarily produce an error | PostgreSQL aborts a victim transaction |
| Can be caused by normal concurrency | Caused by conflicting resource dependencies |

# 🗁 Preventing Deadlocks

The most effective prevention strategy is to acquire resources in a consistent order.

Suppose multiple transactions need to update Accounts 1 and 2.

Avoid this:

```sql
-- Transaction A
UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;
```

```sql
-- Transaction B
UPDATE accounts
SET balance = balance - 200
WHERE id = 2;

UPDATE accounts
SET balance = balance + 200
WHERE id = 1;
```

Instead, make every transaction acquire locks in ascending account ID order.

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

Apply the same lock ordering throughout the application.

This reduces circular dependencies because transactions acquire shared resources in the same sequence.

**Important:** Consistent ordering must cover all resources and lock types involved in a workflow, not just one table.

# 🗁 Keep Transactions Short

Long-running transactions increase the time locks remain held.

Avoid performing lengthy operations inside a transaction.

Poor pattern:

```sql
BEGIN;

UPDATE orders
SET status = 'processing'
WHERE id = 100;

-- Call an external payment API.
-- Wait for a remote service.
-- Perform lengthy application processing.

COMMIT;
```

Better approach:

* Keep database transactions focused.
* Perform external operations outside transactions when possible.
* Use explicit state transitions.
* Use an outbox pattern when database changes must reliably trigger external events.
* Minimize the time between acquiring locks and committing.

# 🗁 Lock Only What You Need

Unnecessary locks increase contention and the possibility of deadlocks.

Avoid locking an entire table when only a few rows need protection.

Instead of:

```sql
BEGIN;

LOCK TABLE accounts
IN ACCESS EXCLUSIVE MODE;

UPDATE accounts
SET balance = balance + 100
WHERE id = 1;

COMMIT;
```

Prefer:

```sql
BEGIN;

SELECT id
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance + 100
WHERE id = 1;

COMMIT;
```

The second approach targets a specific row and allows unrelated operations to continue.

# 🗁 Avoid Unnecessary Locking Reads

A normal SELECT does not usually need an explicit row lock.

Avoid using `FOR UPDATE` indiscriminately.

Use it when the application needs to protect a row between reading it and performing a related operation.

For example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 10
FOR UPDATE;

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 10;

COMMIT;
```

This is appropriate when the application needs to inspect inventory and safely make a decision based on its current value.

# 🗁 Use Atomic Updates

Some workflows can avoid separate read-and-write operations by expressing the change as a single SQL statement.

Instead of:

```sql
SELECT balance
FROM accounts
WHERE id = 1;

-- Application calculates the new balance.

UPDATE accounts
SET balance = 900
WHERE id = 1;
```

Use:

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 1
RETURNING balance;
```

This reduces the number of application-level steps and avoids a read-modify-write race for this operation.

For stronger business-rule enforcement, add constraints where possible:

```sql
ALTER TABLE accounts
ADD CONSTRAINT accounts_balance_nonnegative
CHECK (balance >= 0);
```

Atomic updates do not eliminate all deadlocks. Transactions that update multiple shared resources can still acquire locks in conflicting orders.

# 🗁 Handle Deadlocks in Application Code

A deadlock victim transaction must be retried if the application wants the operation to succeed.

The retry must execute the complete transaction again.

General approach:

```text
for each retry attempt:
    BEGIN

    Execute all database operations

    If successful:
        COMMIT
        Return success

    If SQLSTATE is 40P01:
        ROLLBACK
        Wait briefly
        Retry the complete transaction

    Otherwise:
        ROLLBACK
        Return error
```

A production retry mechanism should include:

* A maximum retry count.
* Exponential backoff.
* Random jitter.
* Structured error logging.
* A clear failure response after retries are exhausted.

Do not retry indefinitely.

# 🗁 Deadlock Retry Example in Node.js

The following example uses a PostgreSQL client with a transaction connection.

```javascript
const sleep = (ms) =>
  new Promise((resolve) => setTimeout(resolve, ms));

async function transferMoney(
  pool,
  fromAccountId,
  toAccountId,
  amount
) {
  const maxRetries = 3;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const client = await pool.connect();

    try {
      await client.query("BEGIN");

      const accountIds = [
        fromAccountId,
        toAccountId,
      ].sort((a, b) => a - b);

      await client.query(
        `
        SELECT id
        FROM accounts
        WHERE id = ANY($1::bigint[])
        ORDER BY id
        FOR UPDATE
        `,
        [accountIds]
      );

      const debit = await client.query(
        `
        UPDATE accounts
        SET balance = balance - $1
        WHERE id = $2
          AND balance >= $1
        RETURNING id
        `,
        [amount, fromAccountId]
      );

      if (debit.rowCount !== 1) {
        throw new Error("Insufficient funds or account not found");
      }

      const credit = await client.query(
        `
        UPDATE accounts
        SET balance = balance + $1
        WHERE id = $2
        RETURNING id
        `,
        [amount, toAccountId]
      );

      if (credit.rowCount !== 1) {
        throw new Error("Destination account not found");
      }

      await client.query("COMMIT");

      return {
        success: true,
      };
    } catch (error) {
      try {
        await client.query("ROLLBACK");
      } catch {
        // Preserve the original transaction error.
      }

      if (
        error.code === "40P01" &&
        attempt < maxRetries
      ) {
        const baseDelay = 50 * 2 ** attempt;
        const jitter = Math.random() * 50;

        await sleep(baseDelay + jitter);
        continue;
      }

      throw error;
    } finally {
      client.release();
    }
  }

  throw new Error("Transaction retry limit exceeded");
}
```

This example demonstrates:

* Using one connection for the entire transaction.
* Acquiring row locks in a consistent order.
* Performing updates inside the same transaction.
* Rolling back failed transactions.
* Retrying deadlock failures.
* Releasing the connection after each attempt.

In production code, also validate positive transfer amounts, handle duplicate or invalid account IDs, and enforce relevant business constraints.

External side effects such as sending emails or calling payment services should not be repeated blindly during transaction retries.

# 🗁 Deadlock Timeout

PostgreSQL provides the `deadlock_timeout` configuration parameter.

It controls how long PostgreSQL waits on a lock before performing a deadlock check.

Inspect the current setting:

```sql
SHOW deadlock_timeout;
```

Change it for the current session:

```sql
SET deadlock_timeout = '1s';
```

This setting is not a maximum lock-wait duration.

It determines when PostgreSQL performs deadlock detection after a process begins waiting.

Deadlock detection has a computational cost, so PostgreSQL does not necessarily perform a full deadlock check after every lock-wait event.

# 🗁 Logging Deadlocks

PostgreSQL provides the `log_lock_waits` setting.

Enable it:

```sql
SET log_lock_waits = ON;
```

This causes PostgreSQL to log lock waits that exceed `deadlock_timeout`.

For server-wide configuration, use `postgresql.conf`:

```conf
log_lock_waits = on
deadlock_timeout = '1s'
```

Reload the configuration when the settings permit reload:

```sql
SELECT pg_reload_conf();
```

These settings help identify lock contention and investigate deadlock-related workloads.

The server log may contain information about the processes, statements, and resources involved.

# 🗁 Inspect Lock Waits

Use `pg_stat_activity` to find sessions waiting for locks.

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
WHERE wait_event_type = 'Lock'
ORDER BY query_start;
```

Find blocked sessions and their blockers:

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

Inspect the locks associated with database sessions:

```sql
SELECT
    pid,
    locktype,
    relation::regclass AS relation,
    mode,
    granted
FROM pg_locks
ORDER BY pid, relation;
```

These queries are useful for diagnosing blocking relationships before they escalate into operational problems.

# 🗁 Deadlock Versus Serialization Failure

Deadlocks and serialization failures are different concurrency errors.

| Feature | Deadlock | Serialization Failure |
| --- | --- | --- |
| SQLSTATE | 40P01 | 40001 |
| Cause | Circular lock dependency | Concurrent execution cannot satisfy serialization requirements |
| Detection | Lock manager deadlock detection | Serializable conflict detection or concurrent update conflict |
| Resolution | PostgreSQL aborts a victim transaction | PostgreSQL aborts a conflicting transaction |
| Retry | Often appropriate | Often appropriate |

A transaction can fail with either error even when application SQL is syntactically correct.

Both should be considered in robust transaction-handling logic.

# 🗁 Best Practices

* Acquire shared resources in a consistent order.
* Keep transactions short.
* Avoid unnecessary explicit locks.
* Lock only the rows that require protection.
* Prefer atomic SQL operations where appropriate.
* Avoid external API calls inside open transactions.
* Use appropriate database constraints.
* Monitor lock waits and deadlock errors.
* Enable lock-wait logging when investigating contention.
* Retry complete transactions after `40P01` when appropriate.
* Also handle `40001` serialization failures.
* Use bounded retries with backoff and jitter.
* Keep external side effects outside retryable transactions or use a transactional outbox.
* Test concurrent workflows using multiple database sessions.

# 🗁 Practical Exercises

**Exercise: Reproduce a Deadlock**

* Create an accounts table with two records.
* Open two PSQL sessions.
* Lock the first row in Session A.
* Lock the second row in Session B.
* Request the second row in Session A.
* Request the first row in Session B.
* Observe PostgreSQL detecting the deadlock.
* Identify the transaction that was aborted.

**Exercise: Prevent a Deadlock**

* Repeat the previous exercise.
* Change both transactions to acquire rows in ascending ID order.
* Execute them concurrently.
* Observe the difference.

**Exercise: Inspect Lock Waits**

* Create two sessions.
* Hold a row lock in one session.
* Make the second session wait for that row.
* Inspect `pg_stat_activity`.
* Inspect `pg_locks`.
* Use `pg_blocking_pids()` to identify the blocking session.

**Exercise: Deadlock Retry**

* Implement a transaction that updates two rows.
* Intentionally create a conflicting lock order.
* Catch SQLSTATE `40P01`.
* Roll back and retry the complete transaction.
* Add a maximum retry count and backoff.
* Verify that failed attempts do not produce duplicate business operations.

**Exercise: Logging**

* Enable `log_lock_waits`.
* Configure an appropriate `deadlock_timeout`.
* Create a lock wait.
* Inspect the PostgreSQL server log.
* Identify the waiting and blocking processes.

# 🗁 Knowledge Check

* What is a database deadlock?
* What is circular wait?
* What are the four necessary conditions for a traditional deadlock?
* How can two transactions create a deadlock?
* How does PostgreSQL detect deadlocks?
* What happens to a transaction selected as a deadlock victim?
* What is SQLSTATE `40P01`?
* What is the difference between a deadlock and ordinary lock waiting?
* Why does consistent lock ordering help prevent deadlocks?
* Why should transactions remain short?
* How can atomic updates reduce concurrency problems?
* What does `deadlock_timeout` control?
* What does `log_lock_waits` do?
* How can you identify blocked PostgreSQL sessions?
* What is the difference between SQLSTATE `40P01` and `40001`?
* Why should a retry repeat the entire transaction?
* Why should external side effects be handled carefully during retries?

# 🗁 Key Takeaways

* Deadlocks occur when transactions form a circular dependency over conflicting resources.
* PostgreSQL automatically detects deadlocks.
* PostgreSQL resolves a detected deadlock by aborting one transaction.
* SQLSTATE `40P01` identifies a deadlock.
* Consistent resource-locking order is one of the most effective prevention techniques.
* Short transactions reduce lock duration and contention.
* Atomic SQL updates can eliminate unnecessary read-modify-write sequences.
* `pg_stat_activity`, `pg_locks`, and `pg_blocking_pids()` help diagnose blocking.
* `deadlock_timeout` controls when deadlock detection is triggered.
* Applications should handle deadlocks and serialization failures with bounded transaction retries.

# 🗁 Further Reading

* [PostgreSQL Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
* [PostgreSQL Lock Management](https://www.postgresql.org/docs/current/locking.html)
* [PostgreSQL Lock Configuration](https://www.postgresql.org/docs/current/runtime-config-locks.html)
* [PostgreSQL Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
* [PostgreSQL System View: pg_locks](https://www.postgresql.org/docs/current/view-pg-locks.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
