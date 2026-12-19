# COMMIT in Database Transactions

`COMMIT` is a transaction control command (TCL) used to permanently apply the changes made during the current transaction.

When a transaction executes successfully and reaches the `COMMIT` statement, the database confirms the transaction according to its durability configuration and makes its changes visible to other transactions according to the isolation rules.

In simple terms:

* `BEGIN` starts an explicit transaction.
* SQL statements perform database operations.
* `COMMIT` successfully completes the transaction.
* `ROLLBACK` cancels uncommitted changes.

# 🗁 What Does COMMIT Do?

Consider a banking application that transfers money between two accounts.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 202;

COMMIT;
```

The `COMMIT` statement tells the database to complete the transaction.

If the transaction succeeds:

* The sender's balance is reduced.
* The receiver's balance is increased.
* Both changes become committed together.
* The transaction is no longer active.

The database treats the two updates as one logical transaction rather than independent permanent operations.

# 🗁 Basic COMMIT Syntax

```sql
COMMIT;
```

The SQL standard also supports:

```sql
COMMIT WORK;
```

`WORK` is optional in PostgreSQL.

# 🗁 Transaction Lifecycle

A typical explicit transaction follows this sequence:

```text
BEGIN
  |
  v
Execute SQL statements
  |
  v
Validate operation results
  |
  v
COMMIT
  |
  v
Transaction completed
```

If an operation fails or a business rule is not satisfied:

```text
BEGIN
  |
  v
Execute SQL statements
  |
  v
Error or validation failure
  |
  v
ROLLBACK
  |
  v
Transaction aborted
```

A transaction should only be committed after the application has verified that all required operations succeeded.

# 🗁 COMMIT in PostgreSQL

PostgreSQL supports explicit transactions through `BEGIN`, `COMMIT`, and `ROLLBACK`.

Example:

```sql
BEGIN;

INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    10,
    'Engineering'
);

INSERT INTO employees (
    employee_id,
    employee_name,
    department_id
)
VALUES (
    101,
    'John Smith',
    10
);

COMMIT;
```

Both records are committed together.

If the employee insertion fails because of a constraint violation, the transaction enters an aborted state. A normal `COMMIT` will not preserve the earlier insert as a successful transaction; the application should execute `ROLLBACK` or recover through an appropriate savepoint.

# 🗁 COMMIT and Autocommit

Many database clients operate with autocommit enabled.

In autocommit mode, each successful SQL statement outside an explicit transaction is committed automatically.

For example:

```sql
INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    20,
    'Marketing'
);
```

When executed in a normal PostgreSQL session without an explicit transaction block, this statement runs as its own transaction and is committed when it succeeds.

By contrast:

```sql
BEGIN;

INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    30,
    'Finance'
);

INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    40,
    'Operations'
);

COMMIT;
```

Both inserts belong to one explicit transaction.

Autocommit behavior can differ between database clients and drivers. Application code should understand whether its connection or transaction API automatically starts, commits, or rolls back transactions.

# 🗁 COMMIT with Multiple Statements

A transaction can contain multiple SQL statements.

```sql
BEGIN;

INSERT INTO customers (
    customer_id,
    customer_name
)
VALUES (
    1,
    'Alice'
);

INSERT INTO orders (
    order_id,
    customer_id,
    total_amount
)
VALUES (
    1001,
    1,
    250.00
);

INSERT INTO order_items (
    order_item_id,
    order_id,
    product_id,
    quantity,
    unit_price
)
VALUES (
    1,
    1001,
    10,
    2,
    125.00
);

COMMIT;
```

The database commits all successful changes as one transaction.

This is useful when several operations must remain consistent.

For example, an order should not be committed without its required order items.

# 🗁 COMMIT and Constraints

Database constraints are checked according to their enforcement rules.

Some constraints are checked immediately when a statement executes.

Others can be declared deferrable and checked later, including at transaction commit.

Consider a deferrable foreign key:

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    department_id BIGINT NOT NULL,
    CONSTRAINT employees_department_fk
        FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        DEFERRABLE INITIALLY DEFERRED
);
```

The foreign key check is deferred until the transaction commits.

```sql
BEGIN;

INSERT INTO employees (
    employee_id,
    employee_name,
    department_id
)
VALUES (
    101,
    'Alice',
    10
);

INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    10,
    'Engineering'
);

COMMIT;
```

Although the employee is inserted before the department, the transaction can succeed because the foreign key check is deferred.

If the referenced department does not exist when the constraint is checked, the commit fails.

**Important:** PostgreSQL does not support deferrable `CHECK` or `NOT NULL` constraints. Foreign keys, unique constraints, primary keys, and exclusion constraints can be declared deferrable.

# 🗁 SET CONSTRAINTS

PostgreSQL provides `SET CONSTRAINTS` to change the checking behavior of deferrable constraints within a transaction.

Syntax:

```sql
SET CONSTRAINTS constraint_name DEFERRED;
```

To force immediate checking:

```sql
SET CONSTRAINTS constraint_name IMMEDIATE;
```

Example:

```sql
BEGIN;

SET CONSTRAINTS employees_department_fk DEFERRED;

-- Perform related operations.

SET CONSTRAINTS employees_department_fk IMMEDIATE;

COMMIT;
```

Changing a constraint to `IMMEDIATE` causes outstanding deferred checks to be performed at that point.

Only constraints declared `DEFERRABLE` can have their timing changed this way.

# 🗁 COMMIT and Savepoints

Savepoints allow an application to establish intermediate recovery points inside a transaction.

A savepoint does not independently commit data.

Example:

```sql
BEGIN;

INSERT INTO customers (
    customer_id,
    customer_name
)
VALUES (
    1,
    'Alice'
);

SAVEPOINT before_order;

INSERT INTO orders (
    order_id,
    customer_id,
    total_amount
)
VALUES (
    1001,
    1,
    500.00
);

-- If necessary, undo work after the savepoint.
ROLLBACK TO SAVEPOINT before_order;

-- The customer insert remains part of the transaction.

COMMIT;
```

The customer insert is committed, while the order insert is discarded.

A savepoint only provides partial rollback within the active transaction. It does not provide independent durability.

# 🗁 COMMIT and Transaction Visibility

After a transaction commits, its changes become available to other transactions according to the database's isolation rules.

Consider two PostgreSQL sessions.

**Session A**

```sql
BEGIN;

UPDATE accounts
SET balance = 900
WHERE account_id = 101;

COMMIT;
```

**Session B**

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;
```

After Session A commits, Session B can observe the committed balance when its query snapshot permits it.

Under PostgreSQL `READ COMMITTED`, each statement obtains a new snapshot, so a later statement can see changes committed by other transactions.

Under `REPEATABLE READ`, a transaction generally continues using the snapshot established by its first non-transaction-control statement, so it may not see a transaction committed afterward.

# 🗁 COMMIT and Write-Ahead Logging

PostgreSQL uses Write-Ahead Logging (WAL) to support crash recovery and durability.

A simplified commit process is:

1. A transaction modifies database records.
2. PostgreSQL generates WAL records describing the changes.
3. The transaction executes `COMMIT`.
4. PostgreSQL records the commit in WAL.
5. WAL is flushed according to the configured durability behavior.
6. PostgreSQL acknowledges the commit.

The database does not need to write every modified table page to its final data-file location before acknowledging the transaction. WAL allows those pages to be written later while preserving crash recovery.

Useful PostgreSQL commands:

```sql
SHOW wal_level;

SHOW synchronous_commit;

SHOW fsync;
```

These settings influence WAL generation, commit acknowledgment, and storage synchronization behavior.

# 🗁 COMMIT and Synchronous Replication

PostgreSQL can use synchronous replication to wait for one or more standby servers before acknowledging a commit.

The `synchronous_commit` setting controls the level of waiting.

Common values include:

| Setting | General behavior |
| --- | --- |
| `off` | Does not wait for local WAL flush before acknowledging the commit. |
| `local` | Waits for local WAL flush, but not synchronous standby confirmation. |
| `remote_write` | Waits for synchronous standby WAL to be written to its operating system, according to synchronous replication configuration. |
| `on` | Waits for local WAL flush and the configured synchronous standby flush acknowledgment. |
| `remote_apply` | Waits for the configured synchronous standby to replay the transaction. |

The exact behavior depends on synchronous replication configuration.

For example:

```sql
BEGIN;

SET LOCAL synchronous_commit = 'remote_apply';

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

COMMIT;
```

`SET LOCAL` applies the setting only for the current transaction.

Synchronous replication can increase commit latency because the primary may need to wait for a standby server.

# 🗁 COMMIT in Node.js Applications

Backend applications commonly use a database driver or connection pool.

A transaction must use the same database connection for all its statements.

Example using the PostgreSQL `pg` package:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function createOrder(order) {
  const client = await pool.connect();

  try {
    await client.query("BEGIN");

    await client.query(
      `
      INSERT INTO orders (
        order_id,
        user_id,
        total_amount
      )
      VALUES ($1, $2, $3)
      `,
      [
        order.orderId,
        order.userId,
        order.totalAmount,
      ]
    );

    await client.query(
      `
      UPDATE products
      SET stock_quantity = stock_quantity - $1
      WHERE product_id = $2
        AND stock_quantity >= $1
      `,
      [
        order.quantity,
        order.productId,
      ]
    );

    await client.query("COMMIT");

    return {
      success: true,
      message: "Order created successfully",
    };
  } catch (error) {
    try {
      await client.query("ROLLBACK");
    } catch (rollbackError) {
      // Handle rollback failure and connection health.
    }

    throw error;
  } finally {
    client.release();
  }
}
```

This is a simplified example. Production code must inspect the inventory update's affected-row count and roll back if it is not exactly one. It should also validate the order, handle duplicate requests, and avoid returning success until the commit has been confirmed.

**Important practices:**

* Acquire one client from the pool.
* Execute `BEGIN` using that client.
* Execute every transaction statement using that same client.
* Commit only after all required validations succeed.
* Roll back when an operation fails.
* Release the client in a `finally` block.
* Handle connection failures where the commit outcome may be uncertain.

# 🗁 Handling an Uncertain COMMIT Result

A network failure can occur after the database commits but before the application receives the commit response.

For example:

```text
Application sends COMMIT
        |
        v
Database commits transaction
        |
        v
Network connection fails
        |
        v
Application receives no response
```

The application cannot safely conclude that the transaction failed.

The commit may have succeeded even though the client did not receive confirmation.

Blindly repeating the operation can create duplicate orders or payments.

Common solutions include:

* Idempotency keys.
* Unique request identifiers.
* Unique database constraints.
* Transaction status records.
* Reconciliation processes.

For example:

```sql
CREATE TABLE processed_requests (
    request_id UUID PRIMARY KEY,
    result JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The application can associate a business operation with a unique request ID and use that identifier to detect repeated requests.

# 🗁 COMMIT in Different Database Systems

The basic concept is shared across relational database systems, although syntax, defaults, and behavior differ.

| Database | Transaction completion |
| --- | --- |
| PostgreSQL | `COMMIT;` |
| MySQL | `COMMIT;` |
| SQL Server | `COMMIT TRANSACTION;` |
| Oracle Database | `COMMIT;` |

MySQL example:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 202;

COMMIT;
```

SQL Server example:

```sql
BEGIN TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 202;

COMMIT TRANSACTION;
```

Transaction support depends on the database engine and storage configuration. For example, MySQL transactions require a transactional storage engine such as InnoDB.

# 🗁 Common COMMIT Mistakes

**Committing before validating affected rows**

A transaction may commit even when an update affects zero rows.

Always inspect affected-row counts when the business operation requires a specific record to be updated.

**Using different connections inside one transaction**

A connection pool may return different connections for separate queries.

All statements in an explicit transaction must use the same connection.

**Assuming COMMIT can be undone with ROLLBACK**

After a successful commit, a subsequent rollback cannot reverse the committed transaction.

A new compensating transaction is needed to reverse its business effect.

**Performing external requests inside a long transaction**

Calling payment gateways, email services, or other APIs while holding database locks can increase transaction duration and contention.

Prefer short database transactions and reliable asynchronous coordination.

**Ignoring uncertain commit outcomes**

A lost network response does not prove that the transaction failed.

Use idempotency and reconciliation mechanisms.

**Treating COMMIT as a backup**

Commit protects transaction changes according to database durability settings. It does not replace backup and recovery procedures.

# 🗁 Practical Exercises

**Exercise: Basic Commit**

Create a `departments` table and insert two records inside an explicit transaction.

Commit the transaction and verify that both records exist.

**Exercise: Commit After Validation**

Create an `accounts` table with a non-negative balance constraint.

Write a transfer transaction that checks whether the sender has sufficient funds before committing.

**Exercise: Deferred Constraints**

Create two related tables with a deferrable foreign key.

Insert the referencing record before the referenced record, then commit.

Observe what happens when the referenced record is missing.

**Exercise: Savepoint and Commit**

Create a transaction with two inserts and a savepoint between them.

Roll back to the savepoint and commit.

Verify which record remains.

**Exercise: Node.js Transaction**

Implement a transaction using the `pg` package.

Use one pooled client, execute multiple queries, commit on success, roll back on failure, and release the client.

**Exercise: Uncertain Commit**

Design an idempotency strategy for an order API that may receive the same client request multiple times.

Explain how the application can avoid creating duplicate orders.

# 🗁 Knowledge Check

1. What does the `COMMIT` statement do?
2. What happens to uncommitted changes when a transaction is rolled back?
3. What is the difference between autocommit and an explicit transaction?
4. Can a transaction contain multiple SQL statements?
5. What happens when a deferred constraint fails during commit?
6. What is the purpose of a savepoint?
7. How does PostgreSQL use WAL during transaction commit?
8. What is the difference between `synchronous_commit = on` and `remote_apply`?
9. Why must Node.js applications use the same connection throughout a transaction?
10. Why can a network failure during commit produce an uncertain outcome?
11. Can `ROLLBACK` undo a transaction after a successful commit?
12. How can idempotency prevent duplicate business operations?

# 🗁 Key Takeaways

* `COMMIT` permanently applies the current transaction's changes.
* A transaction can contain multiple SQL statements.
* All successful changes within the transaction are committed together.
* PostgreSQL checks constraints according to their immediate or deferred enforcement rules.
* Savepoints allow partial rollback but do not independently commit data.
* Transaction visibility depends on the isolation level and snapshot behavior.
* PostgreSQL uses WAL to support crash recovery and durability.
* Synchronous replication can extend commit acknowledgment requirements to standby servers.
* Backend applications must execute all transaction statements on the same connection.
* An uncertain commit outcome requires careful handling through idempotency and reconciliation.
* A successful commit is not a substitute for backups.

# 🗁 Further Reading

* [PostgreSQL Documentation — COMMIT](https://www.postgresql.org/docs/current/sql-commit.html)
* [PostgreSQL Documentation — BEGIN](https://www.postgresql.org/docs/current/sql-begin.html)
* [PostgreSQL Documentation — ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html)
* [PostgreSQL Documentation — SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
* [PostgreSQL Documentation — SET CONSTRAINTS](https://www.postgresql.org/docs/current/sql-set-constraints.html)
* [PostgreSQL Documentation — WAL Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
* [node-postgres Documentation — Transactions](https://node-postgres.com/features/transactions)
