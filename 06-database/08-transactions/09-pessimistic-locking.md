# Pessimistic Locking

Pessimistic locking is a concurrency-control strategy that prevents conflicting transactions from modifying protected data simultaneously.

Unlike optimistic locking, which detects conflicts when an update is attempted, pessimistic locking acquires database locks before performing operations that require exclusive access.

A transaction holds the relevant locks until it commits or rolls back.

Other transactions that request incompatible locks must wait, fail immediately, or skip the locked records, depending on the locking strategy.

Pessimistic locking is particularly useful when concurrent modifications are frequent, conflicts are expensive, or a business operation requires coordinated access to shared resources.

# 🗁 What Is Pessimistic Locking?

Pessimistic locking assumes that concurrent modification conflicts are sufficiently likely or costly to justify acquiring locks in advance.

Consider two users attempting to reserve the same inventory item.

Without coordination, both users might read the same available stock and attempt to reserve it.

Pessimistic locking allows one transaction to acquire a lock before checking and modifying the inventory.

The second transaction must wait until the first transaction releases its lock.

Example:

```text
Initial inventory:
    Product ID = 101
    Stock = 5

Transaction A:
    Acquires row lock
    Reads stock = 5
    Reserves 1 item
    Updates stock = 4
    Commits

Transaction B:
    Requests the same row lock
    Waits for Transaction A
    Acquires lock after commit
    Reads stock = 4
    Reserves 1 item
    Updates stock = 3
    Commits
```

Both transactions operate on the latest committed state rather than independently proceeding with outdated information.

# 🗁 How Pessimistic Locking Works

The typical pessimistic-locking workflow is:

* Begin a database transaction.
* Acquire the required lock.
* Read the protected data.
* Validate business conditions.
* Perform the required modifications.
* Commit or roll back the transaction.
* Release the locks automatically.

<text weight="semibold" size="sm">Pessimistic locking lifecycle</text>

```text
Begin transaction
       |
       v
Acquire required lock
       |
       v
Read protected data
       |
       v
Validate business rules
       |
       v
Perform modification
       |
       v
Commit or rollback
       |
       v
Release transaction locks
```

The important characteristic is that the transaction acquires the required lock before proceeding with the protected operation.

# 🗁 PostgreSQL SELECT FOR UPDATE

PostgreSQL provides `SELECT ... FOR UPDATE` to lock selected rows.

This is one of the most common pessimistic-locking mechanisms.

Example table:

```sql
CREATE TABLE inventory (
    product_id BIGINT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    stock_quantity INTEGER NOT NULL
        CHECK (stock_quantity >= 0)
);
```

Insert sample data:

```sql
INSERT INTO inventory (
    product_id,
    product_name,
    stock_quantity
)
VALUES
    (101, 'Mechanical Keyboard', 10),
    (102, 'Wireless Mouse', 20);
```

Acquire a row lock:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 101
FOR UPDATE;
```

The selected row is locked against conflicting updates, deletes, and other row-locking operations until the transaction ends.

Another transaction attempting to acquire a conflicting lock on that row must wait.

Update the inventory:

```sql
UPDATE inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101;

COMMIT;
```

After the transaction commits, the row lock is released.

**Important:** `FOR UPDATE` locks selected rows, not the entire table. PostgreSQL also acquires an appropriate table-level lock to coordinate the statement.

# 🗁 Demonstrating Pessimistic Locking with Two Sessions

Use two PostgreSQL sessions to observe how transactions coordinate through row locks.

**Session A**

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 101
FOR UPDATE;
```

Session A acquires the row lock.

**Session B**

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 101
FOR UPDATE;
```

Session B waits because Session A holds a conflicting row lock.

Now execute in Session A:

```sql
UPDATE inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101;

COMMIT;
```

Session B can now acquire the lock and continue.

It reads the latest committed row version under PostgreSQL's default `READ COMMITTED` isolation level.

Finish Session B:

```sql
COMMIT;
```

This demonstrates how pessimistic locking serializes conflicting operations on the same row.

# 🗁 PostgreSQL Row-Level Lock Modes

PostgreSQL supports four primary row-level lock modes.

**FOR UPDATE**

The strongest ordinary row-level lock mode.

```sql
SELECT *
FROM inventory
WHERE product_id = 101
FOR UPDATE;
```

It conflicts with all other row-level lock modes.

**FOR NO KEY UPDATE**

A weaker lock than `FOR UPDATE`.

```sql
SELECT *
FROM inventory
WHERE product_id = 101
FOR NO KEY UPDATE;
```

It allows concurrent `FOR KEY SHARE` locks but conflicts with the other row-level modes.

**FOR SHARE**

Allows multiple transactions to acquire compatible shared row locks.

```sql
SELECT *
FROM inventory
WHERE product_id = 101
FOR SHARE;
```

It prevents conflicting updates and deletes while the lock is held.

**FOR KEY SHARE**

A weaker row-level lock primarily intended to protect referenced key values.

```sql
SELECT *
FROM inventory
WHERE product_id = 101
FOR KEY SHARE;
```

It prevents deletion and updates that change key values in ways that conflict with the lock, while permitting certain non-key updates.

# 🗁 Row-Level Lock Compatibility

PostgreSQL row-level lock compatibility:

| Lock mode | KEY SHARE | SHARE | NO KEY UPDATE | UPDATE |
| --- | --- | --- | --- | --- |
| KEY SHARE | Compatible | Compatible | Compatible | Conflicts |
| SHARE | Compatible | Compatible | Conflicts | Conflicts |
| NO KEY UPDATE | Compatible | Conflicts | Conflicts | Conflicts |
| UPDATE | Conflicts | Conflicts | Conflicts | Conflicts |

This matrix is useful when analyzing complex concurrent workflows.

Ordinary PostgreSQL `SELECT` statements do not normally acquire row-level shared locks. MVCC allows readers and writers to operate concurrently without requiring traditional read locks on every row.

# 🗁 FOR NO KEY UPDATE vs FOR UPDATE

These two modes are often confused.

`FOR UPDATE` is appropriate when the transaction needs the strongest row-level protection.

`FOR NO KEY UPDATE` is appropriate when modifying a row without changing key values that require the stronger lock.

For example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 101
FOR NO KEY UPDATE;

UPDATE inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101;

COMMIT;
```

The weaker lock can allow compatible foreign-key-related `KEY SHARE` operations to proceed.

PostgreSQL can also select weaker row-lock modes automatically for ordinary updates that do not modify key columns.

# 🗁 Locking Multiple Rows

A transaction may need to lock multiple records.

Example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id IN (101, 102, 103)
ORDER BY product_id
FOR UPDATE;

UPDATE inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101;

UPDATE inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 102;

COMMIT;
```

Ordering lock acquisition consistently helps reduce deadlock risk.

When multiple transactions need the same set of rows, they should follow the same ordering rule.

For more complex queries, consider the actual execution plan and ensure the locking behavior matches the intended resource-acquisition order.

# 🗁 NOWAIT

By default, PostgreSQL waits when a requested row lock conflicts with an existing lock.

`NOWAIT` changes this behavior.

If a selected row cannot be locked immediately, PostgreSQL raises an error rather than waiting.

Example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 101
FOR UPDATE NOWAIT;

COMMIT;
```

Possible error:

```text
ERROR: could not obtain lock on row in relation "inventory"
```

Useful applications include:

* Interactive operations that should not wait.
* Administrative workflows.
* Operations with strict latency requirements.
* Applications that prefer immediate conflict responses.

If `NOWAIT` raises an error inside an explicit transaction, the transaction enters the aborted state unless the error is handled using a savepoint.

# 🗁 SKIP LOCKED

`SKIP LOCKED` tells PostgreSQL to skip rows that cannot be locked immediately.

Example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id IN (101, 102, 103)
ORDER BY product_id
FOR UPDATE SKIP LOCKED;

COMMIT;
```

Instead of waiting for locked rows, PostgreSQL returns other qualifying rows that can be locked.

This is particularly useful for concurrent job-processing systems.

Example jobs table:

```sql
CREATE TABLE jobs (
    job_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    job_name VARCHAR(150) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A worker can claim one job:

```sql
BEGIN;

SELECT job_id, job_name
FROM jobs
WHERE status = 'pending'
ORDER BY created_at, job_id
FOR UPDATE SKIP LOCKED
LIMIT 1;

-- Update the selected job to processing.

COMMIT;
```

A more complete atomic claim operation is:

```sql
WITH selected_job AS (
    SELECT job_id
    FROM jobs
    WHERE status = 'pending'
    ORDER BY created_at, job_id
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE jobs AS j
SET status = 'processing'
FROM selected_job
WHERE j.job_id = selected_job.job_id
RETURNING j.*;
```

This statement selects and claims a job atomically.

Multiple workers can execute it concurrently and claim different available jobs.

**Important considerations:**

* `SKIP LOCKED` intentionally provides an inconsistent view of the data.
* It is suitable for queue-like workloads, not general-purpose reporting.
* A job claimed by a worker may remain in `processing` if that worker crashes.
* Production job systems need recovery policies, such as leases, timeouts, or abandoned-job requeuing.
* Processing should be idempotent where possible.

# 🗁 Lock Timeout

Applications may not want transactions to wait indefinitely for conflicting locks.

PostgreSQL provides `lock_timeout`.

Example:

```sql
SET lock_timeout = '3s';
```

A lock request that waits longer than the configured limit is canceled.

Inspect the current value:

```sql
SHOW lock_timeout;
```

Compare it with:

```sql
SHOW statement_timeout;

SHOW deadlock_timeout;

SHOW idle_in_transaction_session_timeout;
```

These settings have different purposes:

| Setting | Purpose |
| --- | --- |
| `lock_timeout` | Limits waiting for individual lock acquisitions. |
| `statement_timeout` | Limits total statement execution time. |
| `deadlock_timeout` | Controls when PostgreSQL performs a deadlock check after waiting for a lock. |
| `idle_in_transaction_session_timeout` | Terminates sessions idle inside an open transaction after the configured period. |

# 🗁 Pessimistic Locking with Node.js

A Node.js application using PostgreSQL's `pg` package can use explicit transactions and `SELECT FOR UPDATE`.

Example:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function reserveInventory(productId, quantity) {
  const client = await pool.connect();

  try {
    await client.query("BEGIN");

    const result = await client.query(
      `
      SELECT product_id, stock_quantity
      FROM inventory
      WHERE product_id = $1
      FOR UPDATE
      `,
      [productId]
    );

    if (result.rowCount !== 1) {
      throw new Error("Product not found");
    }

    const stock = result.rows[0].stock_quantity;

    if (stock < quantity) {
      throw new Error("Insufficient inventory");
    }

    const updated = await client.query(
      `
      UPDATE inventory
      SET stock_quantity = stock_quantity - $1
      WHERE product_id = $2
      RETURNING product_id, stock_quantity
      `,
      [quantity, productId]
    );

    await client.query("COMMIT");

    return {
      success: true,
      inventory: updated.rows[0],
    };
  } catch (error) {
    try {
      await client.query("ROLLBACK");
    } catch {
      // Handle a failed or unusable connection.
    }

    throw error;
  } finally {
    client.release();
  }
}
```

This example:

* Starts a transaction.
* Acquires a row-level lock.
* Reads the protected inventory.
* Validates available stock.
* Updates inventory.
* Commits or rolls back.
* Releases the database connection.

The application should validate that `quantity` is a positive integer before executing the transaction.

# 🗁 Pessimistic Locking in ORM Tools

ORM libraries provide different ways to express pessimistic locking.

**Prisma**

Prisma supports transactions, but its standard CRUD API does not expose every PostgreSQL row-locking clause as a dedicated universal option.

Raw SQL can be used inside an interactive transaction:

```javascript
const result = await prisma.$transaction(async (tx) => {
  const rows = await tx.$queryRaw`
    SELECT product_id, stock_quantity
    FROM inventory
    WHERE product_id = ${101}
    FOR UPDATE
  `;

  if (rows.length !== 1) {
    throw new Error("Product not found");
  }

  const updated = await tx.inventory.update({
    where: {
      product_id: 101,
    },
    data: {
      stock_quantity: {
        decrement: 1,
      },
    },
  });

  return updated;
});
```

The lock is held until the transaction completes.

**TypeORM**

TypeORM supports pessimistic locking in supported database drivers.

```typescript
const result = await dataSource.transaction(
  async (manager) => {
    const product = await manager
      .getRepository(Product)
      .createQueryBuilder("product")
      .setLock("pessimistic_write")
      .where("product.id = :id", { id: 101 })
      .getOne();

    if (!product) {
      throw new Error("Product not found");
    }

    product.stockQuantity -= 1;

    return manager.save(product);
  }
);
```

**Sequelize**

Sequelize supports transaction locking options.

```javascript
const result = await sequelize.transaction(
  async (transaction) => {
    const product = await Product.findOne({
      where: {
        id: 101,
      },
      transaction,
      lock: transaction.LOCK.UPDATE,
    });

    if (!product) {
      throw new Error("Product not found");
    }

    product.stockQuantity -= 1;

    await product.save({
      transaction,
    });

    return product;
  }
);
```

Locking APIs and supported modes vary by ORM version and database dialect. Verify generated SQL and transaction behavior for the target database.

# 🗁 Pessimistic Locking vs Optimistic Locking

Both approaches protect data from conflicting concurrent modifications, but their strategies differ.

| Feature | Pessimistic locking | Optimistic locking |
| --- | --- | --- |
| Main strategy | Acquire locks before modification | Detect stale updates |
| Typical mechanism | `SELECT FOR UPDATE` | Version column |
| Conflict behavior | Wait, fail, or skip | Reject or retry |
| Lock duration | Until transaction ends for transaction-level locks | Usually limited to the update statement |
| Long user editing sessions | Poor fit | Good fit |
| High-contention workloads | Can be appropriate | May cause excessive conflicts |
| Implementation | Explicit lock management | Version validation |

Choose the strategy based on workload characteristics, contention, latency requirements, and business invariants.

# 🗁 Pessimistic Locking and MVCC

PostgreSQL uses Multi-Version Concurrency Control (MVCC).

MVCC allows readers to access appropriate row versions without waiting for ordinary row modifications in many situations.

Pessimistic locking adds explicit coordination when a transaction needs to protect rows against conflicting operations.

For example:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 101
FOR UPDATE;
```

Another transaction performing an ordinary `SELECT` can generally read a visible row version without waiting for this row lock.

However, another transaction attempting a conflicting update or row-locking operation must wait or fail according to its locking options.

MVCC and explicit locking therefore work together rather than replacing each other.

# 🗁 Locking and Foreign Keys

Foreign-key enforcement can acquire row-level locks on referenced records.

For example:

```sql
CREATE TABLE customers (
    customer_id BIGINT PRIMARY KEY,
    customer_name VARCHAR(150) NOT NULL
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customers(customer_id)
);
```

When inserting an order, PostgreSQL checks that the referenced customer exists.

The foreign-key check can acquire a `KEY SHARE` row lock on the referenced customer row.

This helps prevent conflicting changes that would invalidate the foreign-key reference.

Because foreign-key checks participate in locking behavior, complex operations involving multiple related tables should use consistent resource ordering.

# 🗁 Common Pessimistic Locking Mistakes

**Holding Locks Too Long**

Keeping transactions open unnecessarily increases blocking and contention.

**Performing External Requests While Holding Locks**

HTTP requests and external services can be slow or unpredictable.

Avoid waiting for external systems while database locks are held.

**Locking Too Many Rows**

Broad locking queries can unnecessarily reduce concurrency.

Lock only the records required by the business operation.

**Ignoring Lock Ordering**

Different transactions acquiring resources in inconsistent orders can produce deadlocks.

**Using SKIP LOCKED for General Queries**

Skipping locked records can produce incomplete or inconsistent results.

Use it for suitable queue-processing workflows.

**Assuming SELECT FOR UPDATE Locks the Entire Table**

It locks selected rows and also acquires an appropriate table-level lock. It does not normally prevent all other transactions from accessing unrelated rows.

**Ignoring Transaction Boundaries**

Locks acquired by a transaction remain held until the transaction ends.

A missing `COMMIT` or `ROLLBACK` can keep locks active.

**Using Pessimistic Locking for Every Read**

Ordinary reads generally do not need explicit row locks in PostgreSQL.

Use explicit locking when the business operation requires it.

# 🗁 Monitoring Pessimistic Locks

PostgreSQL provides system views for investigating active locks and blocked transactions.

**Inspect Active Sessions**

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    xact_start,
    query
FROM pg_stat_activity
WHERE state <> 'idle';
```

**Find Blocking Relationships**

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

**Inspect Locks**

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

These views help identify lock contention, long-running transactions, and blocking sessions.

Remember that PostgreSQL row locks are not always represented as straightforward tuple-lock rows in `pg_locks`; transaction-ID waits can also be involved.

# 🗁 Best Practices

* Keep transactions short and focused.
* Lock only the rows required by the operation.
* Use consistent resource-acquisition ordering.
* Prefer atomic conditional updates for simple operations.
* Use `NOWAIT` when immediate failure is preferable to waiting.
* Use `SKIP LOCKED` for appropriate concurrent queue workers.
* Configure sensible lock and statement timeouts.
* Avoid external API calls inside locked transactions.
* Monitor long-running transactions and lock waits.
* Handle deadlock and serialization errors appropriately.
* Test concurrency with multiple independent database sessions.
* Use database constraints to enforce important business invariants.

# 🗁 Practical Exercises

**Exercise: Basic Row Lock**

Create an inventory table.

Open two PostgreSQL sessions and acquire `FOR UPDATE` locks on the same row.

Observe how the second session waits.

**Exercise: NOWAIT**

Repeat the previous test using `FOR UPDATE NOWAIT`.

Observe the immediate lock error.

**Exercise: SKIP LOCKED**

Lock one job record in Session A.

In Session B, select pending jobs using `FOR UPDATE SKIP LOCKED`.

Verify that the locked record is skipped.

**Exercise: Inventory Reservation**

Implement a transaction that locks a product row, checks available stock, and reserves a quantity.

Test with concurrent requests.

**Exercise: Deadlock Prevention**

Create two transactions that update multiple accounts.

First, use inconsistent lock ordering and observe a deadlock.

Then apply consistent lock ordering and verify the improvement.

**Exercise: Node.js Implementation**

Build an Express endpoint that reserves inventory using the `pg` package.

Ensure the transaction commits on success and rolls back on failure.

**Exercise: Queue Workers**

Implement two concurrent workers that claim jobs using `SKIP LOCKED`.

Ensure that each job is claimed by only one worker at a time.

**Exercise: Lock Monitoring**

Use `pg_stat_activity`, `pg_locks`, and `pg_blocking_pids()` to investigate blocking sessions.

# 🗁 Knowledge Check

1. What is pessimistic locking?
2. How does it differ from optimistic locking?
3. What does PostgreSQL `SELECT FOR UPDATE` do?
4. When are row-level locks released?
5. What are PostgreSQL's four primary row-level lock modes?
6. What is the difference between `FOR UPDATE` and `FOR NO KEY UPDATE`?
7. What does `NOWAIT` do?
8. How does `SKIP LOCKED` behave?
9. Why is `SKIP LOCKED` useful for job queues?
10. Why should transactions remain short?
11. How can inconsistent lock ordering cause deadlocks?
12. How does MVCC work alongside pessimistic locking?
13. Why do foreign-key checks participate in locking?
14. What is the purpose of `lock_timeout`?
15. When should an application prefer optimistic locking instead?

# 🗁 Key Takeaways

* Pessimistic locking acquires locks before performing protected modifications.
* PostgreSQL provides `SELECT FOR UPDATE` for explicit row locking.
* Row-level locks remain active until the transaction ends.
* PostgreSQL supports `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, and `FOR KEY SHARE`.
* `NOWAIT` fails immediately when a conflicting row lock cannot be acquired.
* `SKIP LOCKED` skips locked rows and is useful for concurrent job processing.
* Consistent lock ordering reduces deadlock risk.
* Long-running transactions increase blocking and lock contention.
* MVCC allows ordinary readers and writers to operate concurrently in many situations.
* Pessimistic locking is useful when conflicts are frequent or exclusive coordination is required.
* Lock monitoring and sensible timeouts are important for production systems.

# 🗁 Further Reading

* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Documentation — Lock Monitoring](https://www.postgresql.org/docs/current/monitoring-locks.html)
* [Prisma Documentation — Transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions)
* [TypeORM Documentation — Select Query Builder](https://typeorm.io/select-query-builder)
* [Sequelize Documentation — Transactions](https://sequelize.org/docs/v6/other-topics/transactions/)
