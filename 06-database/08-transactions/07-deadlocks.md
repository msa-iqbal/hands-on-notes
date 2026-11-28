# Database Deadlocks

A database deadlock occurs when two or more transactions are waiting for resources held by one another, creating a circular dependency that prevents any of them from proceeding.

Deadlocks are concurrency problems that can occur in relational database systems when multiple transactions acquire locks in conflicting orders.

A database cannot resolve a circular waiting dependency simply by allowing one transaction to continue. It must detect the deadlock and break the cycle.

PostgreSQL includes an automatic deadlock detection mechanism that identifies deadlocks and aborts one of the participating transactions.

# 🗁 What Is a Deadlock?

Consider two transactions operating on two bank accounts:

* Transaction A locks Account 101 and then requests Account 202.
* Transaction B locks Account 202 and then requests Account 101.

Each transaction holds a resource required by the other.

Neither transaction can continue.

This creates a deadlock.

<text weight="semibold" size="sm">Deadlock scenario</text>

```text
Transaction A                  Transaction B
      |                              |
      v                              v
Locks Account 101             Locks Account 202
      |                              |
      v                              v
Requests Account 202          Requests Account 101
      |                              |
      +---------- Waiting -----------+
      |                              |
      +---------- Waiting -----------+

          Circular dependency
```

# 🗁 Conditions Required for a Deadlock

Four conditions are traditionally associated with deadlocks.

All four must be present for a deadlock to occur.

**Mutual Exclusion**

A resource cannot be simultaneously held in incompatible lock modes by multiple transactions.

**Hold and Wait**

A transaction holds one resource while waiting to acquire another.

**No Preemption**

A resource cannot simply be forcibly taken away from a transaction while it is using it. The database generally resolves the situation by aborting a transaction.

**Circular Wait**

A cycle exists in which each transaction waits for a resource held by another transaction in the cycle.

These conditions explain why deadlocks occur and help developers design workflows that avoid them.

# 🗁 How Deadlocks Occur in PostgreSQL

Create a sample table:

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    account_name VARCHAR(100),
    balance NUMERIC(12, 2) NOT NULL
);

INSERT INTO accounts (
    account_id,
    account_name,
    balance
)
VALUES
    (101, 'Alice', 1000),
    (202, 'Bob', 1500);
```

Now open two PostgreSQL sessions.

**Session A**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;
```

Session A locks Account 101.

**Session B**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE account_id = 202;
```

Session B locks Account 202.

Now execute the following in Session A:

```sql
UPDATE accounts
SET balance = balance + 100
WHERE account_id = 202;
```

Session A waits because Session B holds a conflicting lock on Account 202.

Now execute the following in Session B:

```sql
UPDATE accounts
SET balance = balance + 200
WHERE account_id = 101;
```

Session B waits because Session A holds a conflicting lock on Account 101.

A circular dependency now exists.

PostgreSQL detects the deadlock and aborts one of the transactions.

The error commonly resembles:

```text
ERROR: deadlock detected
DETAIL: Process 12345 waits for ShareLock on transaction 67890;
blocked by process 12346.
Process 12346 waits for ShareLock on transaction 67891;
blocked by process 12345.
HINT: See server log for query details.
```

The actual process IDs, transaction IDs, and wording depend on the situation.

# 🗁 PostgreSQL Deadlock Detection

PostgreSQL automatically detects deadlocks.

The `deadlock_timeout` configuration parameter controls how long a process waits for a lock before performing a deadlock check.

Default:

```sql
SHOW deadlock_timeout;
```

A typical default is:

```text
1s
```

The database does not continuously perform expensive deadlock checks for every lock wait. It waits for the configured interval before checking whether a circular dependency exists.

Example configuration:

```sql
SET deadlock_timeout = '500ms';
```

This changes the setting for the current session.

Reducing this value may detect deadlocks sooner, but it can increase the frequency of deadlock checks.

It is not a substitute for designing transactions correctly.

# 🗁 Deadlock Victim Selection

When PostgreSQL detects a deadlock, it aborts one transaction to break the cycle.

The selected transaction is called the deadlock victim.

The other transaction can then continue once the conflicting locks are released.

PostgreSQL does not guarantee that the transaction with the fewest changes or the lowest business importance will always be selected.

Applications should treat deadlock errors as retryable transaction failures when the operation is safe to retry.

The SQLSTATE associated with a PostgreSQL deadlock error is:

```text
40P01
```

# 🗁 Deadlock vs Blocking

Deadlocks and blocking are related but different.

**Blocking**

One transaction waits for another transaction to release a conflicting lock.

Blocking does not necessarily indicate a problem. It is a normal part of database concurrency control.

**Deadlock**

Two or more transactions form a circular waiting dependency.

The transactions cannot proceed without intervention.

| Feature | Blocking | Deadlock |
| --- | --- | --- |
| Waiting | Yes | Yes |
| Circular dependency | Not required | Required |
| Can resolve naturally? | Often | Not while the cycle remains |
| Automatic detection | Not generally required | Deadlock detection is used |
| Typical outcome | Wait for lock release | One transaction is aborted |

# 🗁 Deadlock vs Lock Timeout

A lock timeout occurs when a transaction waits longer than its configured lock-wait limit.

A deadlock occurs when the database detects a circular dependency.

Example lock timeout:

```sql
SET lock_timeout = '3s';
```

A statement waiting longer than the configured limit is canceled.

A deadlock is detected through PostgreSQL's deadlock detection mechanism, which uses `deadlock_timeout`.

| Feature | Lock timeout | Deadlock |
| --- | --- | --- |
| Cause | Lock wait exceeds configured duration | Circular lock dependency |
| Configuration | `lock_timeout` | `deadlock_timeout` |
| Error SQLSTATE | `55P03` | `40P01` |
| Resolution | Statement canceled | A transaction is aborted |

A lock timeout does not prove that a deadlock exists.

# 🗁 Common Causes of Deadlocks

**Inconsistent Lock Ordering**

Transactions acquire locks in different orders.

For example:

```text
Transaction A:
    Lock Account 101
    Lock Account 202

Transaction B:
    Lock Account 202
    Lock Account 101
```

This is one of the most common causes of application-level deadlocks.

**Multiple Row Updates**

Transactions update multiple records without following a consistent order.

**Complex Business Operations**

A workflow modifies several related tables in different sequences.

**Foreign-Key Relationships**

Foreign-key checks can acquire locks on related records. Complex concurrent updates and deletes can therefore participate in deadlocks.

**Explicit Row Locking**

Using `SELECT FOR UPDATE` on multiple rows in inconsistent orders can create deadlocks.

**Long-Running Transactions**

Long transactions hold locks for longer periods, increasing the opportunity for conflicting operations and deadlocks.

# 🗁 Preventing Deadlocks with Consistent Lock Ordering

The most effective general strategy is to acquire resources in a consistent order.

Suppose two transactions need to update Account 101 and Account 202.

Both transactions should lock the accounts in ascending account ID order.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id IN (101, 202)
ORDER BY account_id
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 202;

COMMIT;
```

Another transaction performing the same operation should follow the same lock-ordering rule.

**Important:** An `ORDER BY` clause is a useful way to request a consistent row order, but complex query plans and operations may acquire other locks as well. For critical workflows, inspect actual behavior and keep the complete resource-acquisition order consistent.

# 🗁 Preventing Deadlocks with Short Transactions

Long-running transactions hold locks longer than necessary.

Keep database transactions focused:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 202;

COMMIT;
```

Avoid performing unrelated work inside the transaction.

For example, do not unnecessarily perform:

* HTTP requests.
* External API calls.
* Email delivery.
* Large file processing.
* Long-running calculations.
* User interaction or manual approval.

External operations should generally happen outside the database transaction, with appropriate coordination patterns when required.

# 🗁 Preventing Deadlocks with Atomic Updates

For simple business operations, atomic database updates can reduce the need for separate read and write steps.

Example:

```sql
UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101
  AND balance >= 100
RETURNING account_id, balance;
```

The database performs the condition check and modification as one statement.

This reduces the opportunity for application-level read-modify-write races.

However, an atomic update does not automatically eliminate deadlocks when a workflow modifies multiple resources.

# 🗁 Preventing Deadlocks with SELECT FOR UPDATE

Explicit row locking can help coordinate concurrent workflows.

Example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 10
FOR UPDATE;

UPDATE inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 10
  AND stock_quantity > 0;

COMMIT;
```

This protects the selected inventory row during the transaction.

When multiple products are involved, acquire their locks in a consistent order.

# 🗁 Handling Deadlocks in Node.js

A PostgreSQL application using the `pg` package should handle deadlock errors and retry the complete transaction when appropriate.

Example:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

function sleep(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function transferMoney(fromId, toId, amount) {
  const maxRetries = 3;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const client = await pool.connect();

    try {
      await client.query("BEGIN");

      const debit = await client.query(
        `
        UPDATE accounts
        SET balance = balance - $1
        WHERE account_id = $2
          AND balance >= $1
        RETURNING account_id
        `,
        [amount, fromId]
      );

      if (debit.rowCount !== 1) {
        throw new Error(
          "Sender not found or insufficient funds"
        );
      }

      const credit = await client.query(
        `
        UPDATE accounts
        SET balance = balance + $1
        WHERE account_id = $2
        RETURNING account_id
        `,
        [amount, toId]
      );

      if (credit.rowCount !== 1) {
        throw new Error("Receiver account not found");
      }

      await client.query("COMMIT");

      return {
        success: true,
        message: "Transfer completed",
      };
    } catch (error) {
      try {
        await client.query("ROLLBACK");
      } catch {
        // Handle an unusable or disconnected connection.
      }

      const retryable =
        error.code === "40P01" ||
        error.code === "40001";

      if (!retryable || attempt === maxRetries) {
        throw error;
      }

      const backoff =
        100 * 2 ** attempt + Math.random() * 100;

      await sleep(backoff);
    } finally {
      client.release();
    }
  }
}
```

This example demonstrates:

* Explicit transaction boundaries.
* Error detection using SQLSTATE.
* Complete transaction retries.
* Exponential backoff with jitter.
* Connection release.

Production implementations should also validate positive transfer amounts, use appropriate idempotency mechanisms, and handle uncertain commit outcomes.

A connection with an unknown transaction state should not be returned to normal pool usage without appropriate cleanup or disposal.

# 🗁 Which Errors Should Be Retried?

PostgreSQL provides SQLSTATE codes that help applications distinguish retryable concurrency failures from other database errors.

| SQLSTATE | Meaning | Typical handling |
| --- | --- | --- |
| `40P01` | Deadlock detected | Retry the complete transaction when safe. |
| `40001` | Serialization failure | Retry the complete transaction when safe. |
| `55P03` | Lock not available | Depends on application policy. |
| `23505` | Unique violation | Usually a business or data conflict; do not blindly retry. |
| `23503` | Foreign-key violation | Usually requires correcting the operation or data. |

Retry policies should be based on the specific failure and business operation.

Not every database error is transient.

# 🗁 Monitoring Deadlocks in PostgreSQL

PostgreSQL provides several tools for investigating deadlocks.

**Inspect Database Activity**

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query,
    xact_start
FROM pg_stat_activity
WHERE state <> 'idle';
```

**Inspect Blocking Processes**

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

This identifies current blocking relationships.

**Inspect Lock Information**

```sql
SELECT
    pid,
    locktype,
    relation,
    transactionid,
    mode,
    granted
FROM pg_locks
ORDER BY pid;
```

**Inspect Server Logs**

PostgreSQL can log deadlock details.

Relevant configuration:

```sql
SHOW log_lock_waits;

SHOW deadlock_timeout;

SHOW log_min_error_statement;
```

Example configuration:

```conf
log_lock_waits = on
deadlock_timeout = '1s'
log_min_error_statement = error
```

When `log_lock_waits` is enabled, PostgreSQL logs lock waits that exceed `deadlock_timeout`.

Deadlock errors are also reported through PostgreSQL's server logging system according to the configured logging settings.

# 🗁 Deadlock Investigation Workflow

When a deadlock occurs, follow a structured investigation process.

```text
Deadlock detected
       |
       v
Identify affected transactions
       |
       v
Inspect PostgreSQL error details
       |
       v
Identify resources and lock modes
       |
       v
Determine inconsistent lock ordering
       |
       v
Review application transaction boundaries
       |
       v
Apply a prevention strategy
       |
       v
Test concurrent execution
       |
       v
Monitor deadlock frequency
```

Useful evidence includes:

* PostgreSQL deadlock log entries.
* Application transaction logs.
* SQL statements involved.
* Transaction start times.
* Lock modes.
* Affected table and row information.
* Retry counts and request identifiers.

# 🗁 Deadlock Prevention Strategies

| Strategy | Benefit |
| --- | --- |
| Consistent lock ordering | Reduces circular dependencies. |
| Short transactions | Reduces lock holding time. |
| Atomic updates | Reduces separate read-modify-write steps. |
| Appropriate indexes | Can reduce the number of rows and time involved in operations. |
| Conditional updates | Enforces simple business rules atomically. |
| Bounded retries | Recovers from transient concurrency conflicts. |
| Avoid external calls in transactions | Prevents unnecessary lock retention. |
| Monitor lock activity | Helps identify recurring contention patterns. |

Indexes can improve query performance and reduce the duration of some operations, but they do not guarantee that deadlocks will disappear.

# 🗁 Deadlocks in Other Database Systems

Deadlock detection and resolution are available in several relational database systems, although their locking architectures differ.

| Database | Deadlock handling |
| --- | --- |
| PostgreSQL | Detects deadlocks and aborts one transaction. |
| MySQL InnoDB | Detects deadlocks and rolls back a victim transaction. |
| SQL Server | Detects deadlocks and selects a victim based on deadlock priority and rollback cost. |
| Oracle Database | Detects deadlocks and raises an error for a statement involved in the deadlock; transaction handling differs. |

The application must understand the behavior of its specific database engine.

# 🗁 Practical Exercises

**Exercise: Create a Deadlock**

Create an `accounts` table with two records.

Open two PostgreSQL sessions.

In Session A, update Account 101.

In Session B, update Account 202.

Then make each session update the other account.

Observe PostgreSQL's deadlock detection.

**Exercise: Consistent Lock Ordering**

Repeat the previous exercise, but make both transactions lock account IDs in ascending order.

Verify that the circular dependency is avoided.

**Exercise: Deadlock Retry**

Implement a Node.js transaction that catches SQLSTATE `40P01`.

Retry the complete transaction with bounded exponential backoff.

**Exercise: Lock Monitoring**

Use `pg_stat_activity`, `pg_locks`, and `pg_blocking_pids()` to investigate blocked transactions.

**Exercise: Deadlock Logging**

Enable `log_lock_waits`.

Reproduce a deadlock and inspect the PostgreSQL server logs.

**Exercise: Concurrent Inventory Updates**

Create an inventory reservation workflow involving multiple products.

Design a consistent lock-ordering strategy and test it with concurrent workers.

# 🗁 Knowledge Check

1. What is a database deadlock?
2. What are the four conditions required for a deadlock?
3. How does circular waiting occur?
4. How does PostgreSQL detect deadlocks?
5. What does `deadlock_timeout` control?
6. What is a deadlock victim?
7. What is the difference between blocking and deadlocking?
8. What is the difference between a deadlock and a lock timeout?
9. Which SQLSTATE identifies a PostgreSQL deadlock?
10. Why does consistent lock ordering reduce deadlocks?
11. Why should transactions remain short?
12. How can atomic updates reduce concurrency problems?
13. Why should a complete transaction be retried after a deadlock?
14. How can `pg_blocking_pids()` help investigate lock contention?
15. Why should external API calls generally happen outside database transactions?

# 🗁 Key Takeaways

* A deadlock occurs when transactions form a circular dependency while waiting for resources.
* Four conditions are associated with deadlocks: mutual exclusion, hold and wait, no preemption, and circular wait.
* PostgreSQL automatically detects deadlocks and aborts one transaction.
* SQLSTATE `40P01` identifies a deadlock.
* `deadlock_timeout` controls when PostgreSQL performs a deadlock check after a lock wait begins.
* Consistent lock ordering is one of the most effective prevention strategies.
* Short transactions reduce unnecessary lock retention.
* Atomic updates can simplify concurrency-sensitive business operations.
* Applications should retry the complete transaction when a deadlock is safely retryable.
* PostgreSQL logs and monitoring views help identify recurring deadlock patterns.
* Deadlock prevention requires both database-level understanding and application-level transaction design.

# 🗁 Further Reading

* [PostgreSQL Documentation — Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Documentation — Lock Monitoring](https://www.postgresql.org/docs/current/monitoring-locks.html)
* [PostgreSQL Documentation — Runtime Configuration: Lock Management](https://www.postgresql.org/docs/current/runtime-config-locks.html)
* [PostgreSQL Documentation — Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
* [PostgreSQL Documentation — pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html)
