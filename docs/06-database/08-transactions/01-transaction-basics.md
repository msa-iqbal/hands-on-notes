# Transaction Basics

### 🖆 What Is a Database Transaction?

A database transaction is a sequence of one or more database operations executed as a single logical unit of work.

A transaction groups related operations so that they can be committed together or rolled back when necessary.

For example, transferring money between two bank accounts requires:

* Deducting money from the sender's account.
* Adding money to the receiver's account.
* Recording the transaction.

These operations must work together to preserve the application's business rules.

If one required operation fails, the application should not commit an incomplete transfer.

### 🖆 Real-World Example

Imagine Alice transfers $200 to Bob.

Initial balances:

| Account | Balance |
| --- | ---: |
| Alice | $1,000 |
| Bob | $500 |
| Total | $1,500 |

After a successful transfer:

| Account | Balance |
| --- | ---: |
| Alice | $800 |
| Bob | $700 |
| Total | $1,500 |

The total balance remains unchanged.

Without transaction management, the database could record a deduction from Alice without recording the corresponding deposit to Bob.

Transactions help prevent this partial completion.

# 🗁 Transaction Characteristics

### 🖆 Logical Unit of Work

A transaction represents one logical operation, even when it contains several SQL statements.

Example:

```sql
BEGIN;

INSERT INTO orders (
    customer_id,
    status,
    total
)
VALUES (
    10,
    'pending',
    250.00
);

INSERT INTO order_items (
    order_id,
    product_id,
    quantity,
    unit_price
)
VALUES (
    1,
    5,
    2,
    125.00
);

COMMIT;
```

The statements belong to one logical order-creation operation.

The example assumes the generated order ID is `1`; production code should retrieve the generated ID using `RETURNING id` rather than assuming a particular value.

### 🖆 All-or-Nothing Execution

A transaction should not leave partially committed work when a required operation fails.

For example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE id = 1;

UPDATE accounts
SET balance = balance + 200
WHERE id = 2;

ROLLBACK;
```

The rollback discards both uncommitted updates.

### 🖆 Transaction Boundaries

A transaction begins at a defined point and ends with a successful commit or an abort.

Example:

```sql
BEGIN;

INSERT INTO users (name)
VALUES ('Alice');

UPDATE users
SET name = 'Alice Smith'
WHERE name = 'Alice';

COMMIT;
```

The transaction boundary determines which operations belong together.

### 🖆 Transaction Scope

A transaction can contain:

* INSERT statements.
* UPDATE statements.
* DELETE statements.
* SELECT statements.
* Data definition operations, subject to database-specific transaction behavior.
* Savepoints.
* Other supported SQL commands.

PostgreSQL supports transactional execution for many schema changes, unlike systems that implicitly commit certain DDL statements.

# 🗁 Transaction Control Language

### 🖆 BEGIN

`BEGIN` starts an explicit transaction block.

```sql
BEGIN;
```

Alternative syntax:

```sql
START TRANSACTION;
```

PostgreSQL supports both forms.

### 🖆 COMMIT

`COMMIT` successfully completes the transaction.

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES (
    'Alice',
    'alice@example.com'
);

COMMIT;
```

The changes become committed.

### 🖆 ROLLBACK

`ROLLBACK` aborts the current transaction.

```sql
BEGIN;

DELETE FROM users
WHERE id = 10;

ROLLBACK;
```

The uncommitted deletion is discarded.

### 🖆 SAVEPOINT

A savepoint creates a point within a transaction to which execution can be rolled back.

```sql
BEGIN;

INSERT INTO users (name)
VALUES ('Alice');

SAVEPOINT user_checkpoint;

INSERT INTO users (name)
VALUES ('Bob');

ROLLBACK TO SAVEPOINT user_checkpoint;

COMMIT;
```

The insertion of Alice is committed, while the insertion of Bob is discarded.

### 🖆 RELEASE SAVEPOINT

`RELEASE SAVEPOINT` removes a savepoint.

```sql
BEGIN;

SAVEPOINT checkpoint_one;

INSERT INTO users (name)
VALUES ('Charlie');

RELEASE SAVEPOINT checkpoint_one;

COMMIT;
```

Releasing a savepoint does not commit the transaction.

# 🗁 Transaction Lifecycle

### 🖆 Transaction States

A transaction commonly passes through these conceptual states:

| State | Description |
| --- | --- |
| Active | Transaction is executing statements |
| Partially committed | Final statement has executed, but commit processing is not complete |
| Committed | Transaction has successfully committed |
| Failed | An error prevents normal transaction execution |
| Aborted | Transaction changes have been discarded |
| Terminated | Transaction has completed and its resources can be released |

These are conceptual lifecycle states. PostgreSQL exposes transaction status through its own internal mechanisms and monitoring views.

### 🖆 Successful Transaction Flow

```text
BEGIN
  |
  v
ACTIVE
  |
  v
Execute SQL Statements
  |
  v
COMMIT
  |
  v
COMMITTED
```

### 🖆 Failed Transaction Flow

```text
BEGIN
  |
  v
ACTIVE
  |
  v
Execute SQL Statements
  |
  v
ERROR
  |
  v
FAILED / ABORTED
  |
  v
ROLLBACK
  |
  v
COMPLETED
```

In PostgreSQL, an error inside an explicit transaction generally places the transaction in an aborted state. Further ordinary statements fail until the transaction is rolled back or rolled back to a savepoint.

# 🗁 PostgreSQL Transaction Behavior

### 🖆 Autocommit Mode

PostgreSQL applications commonly operate in autocommit mode.

When a statement runs outside an explicit transaction block, PostgreSQL executes it as its own transaction.

Example:

```sql
INSERT INTO users (name)
VALUES ('Alice');
```

If the statement succeeds, it is committed automatically.

Autocommit is convenient for independent operations.

Explicit transactions are needed when multiple statements must be coordinated.

### 🖆 Explicit Transaction Blocks

Example:

```sql
BEGIN;

INSERT INTO users (name)
VALUES ('Alice');

INSERT INTO users (name)
VALUES ('Bob');

UPDATE users
SET name = 'Alice Smith'
WHERE name = 'Alice';

COMMIT;
```

All successful operations are committed together.

If the transaction is rolled back, the uncommitted changes are discarded.

### 🖆 Transaction Failure

Consider:

```sql
BEGIN;

INSERT INTO users (name)
VALUES ('Alice');

INSERT INTO users (name)
VALUES (NULL);

COMMIT;
```

If `name` has a `NOT NULL` constraint, the second statement fails.

PostgreSQL marks the transaction as aborted.

The subsequent `COMMIT` does not commit the earlier insertion. The transaction must be rolled back.

Correct recovery:

```sql
ROLLBACK;
```

### 🖆 Savepoint-Based Error Recovery

Savepoints allow partial recovery without abandoning the entire transaction.

```sql
BEGIN;

INSERT INTO users (name)
VALUES ('Alice');

SAVEPOINT before_optional_insert;

INSERT INTO users (name)
VALUES (NULL);

ROLLBACK TO SAVEPOINT before_optional_insert;

INSERT INTO users (name)
VALUES ('Bob');

COMMIT;
```

The invalid insertion is rolled back, while Alice and Bob are committed.

# 🗁 Transaction Isolation Overview

### 🖆 Why Isolation Matters

Multiple transactions may execute simultaneously.

For example:

* Transaction A reads an account balance.
* Transaction B updates the same account.
* Transaction A reads the account again.

The result depends on the isolation level and the database's concurrency-control implementation.

Isolation defines which concurrent changes a transaction can observe.

### 🖆 Common Concurrency Problems

| Problem | Description |
| --- | --- |
| Dirty Read | Reading uncommitted changes from another transaction |
| Non-Repeatable Read | Reading the same row twice and receiving different committed values |
| Phantom Read | Repeating a predicate query and seeing a different set of matching rows |
| Serialization Anomaly | Concurrent transactions produce a result inconsistent with any serial execution |

PostgreSQL's MVCC implementation provides transaction snapshots and row-level concurrency behavior.

PostgreSQL does not allow dirty reads, even when `READ UNCOMMITTED` is requested; it behaves as `READ COMMITTED`.

Detailed isolation behavior is covered in `05-isolation-levels.md`.

# 🗁 Transactions and MVCC

### 🖆 What Is MVCC?

Multiversion Concurrency Control (MVCC) is PostgreSQL's concurrency-control mechanism.

Instead of overwriting a row in place for every update, PostgreSQL generally creates a new row version.

This allows concurrent transactions to observe data according to their snapshots.

### 🖆 Example

Suppose a row contains:

```text
id | balance
---|--------
1  | 1000
```

Transaction A reads the row while Transaction B updates it.

```sql
-- Transaction A
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1;
```

```sql
-- Transaction B
BEGIN;

UPDATE accounts
SET balance = 900
WHERE id = 1;

COMMIT;
```

Transaction A's subsequent reads depend on its isolation level.

At PostgreSQL's default `READ COMMITTED` isolation level, each statement obtains a new snapshot. At `REPEATABLE READ`, the transaction continues using its transaction snapshot.

### 🖆 MVCC Benefits

* Readers generally do not block writers.
* Writers generally do not block ordinary readers.
* Transactions can work with consistent snapshots.
* Concurrent database access can be efficient.

MVCC does not eliminate all locking. PostgreSQL still uses locks to coordinate conflicting operations and protect database structures.

# 🗁 Transaction Locks

### 🖆 What Is a Transaction Lock?

A lock coordinates access to database resources when concurrent operations could conflict.

For example, two transactions may attempt to update the same account simultaneously.

PostgreSQL uses several lock types, including:

* Table-level locks.
* Row-level locks.
* Advisory locks.
* Predicate locks used for serializable transaction processing.

### 🖆 Example: Row-Level Locking

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;
```

`FOR UPDATE` acquires row-level locks on the selected rows.

Other transactions attempting conflicting updates or row-locking operations must wait until the lock is released or the transaction ends.

### 🖆 Lock Duration

Locks acquired by a transaction are generally held until the transaction ends.

Some lock types and operations have different lifetime rules, but transaction-scoped locks are commonly released by `COMMIT` or `ROLLBACK`.

Long-running transactions can increase contention and reduce throughput.

Detailed locking behavior is covered in `06-locking.md`.

# 🗁 Transaction Design Patterns

### 🖆 Read-Modify-Write

A transaction reads data, calculates a change, and writes the result.

Example:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

The row lock prevents conflicting updates from proceeding while the transaction holds the lock.

The application must still validate business rules such as sufficient funds.

### 🖆 Conditional Update

A conditional update can enforce a rule atomically.

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 1
  AND balance >= 100
RETURNING id, balance;
```

The application should check whether a row was returned.

This approach avoids a separate read followed by an unprotected update.

### 🖆 Idempotent Operations

An idempotent operation can be safely repeated without producing an unintended additional effect.

For example, a payment request may use a unique idempotency key.

```sql
CREATE TABLE payment_requests (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    idempotency_key UUID NOT NULL UNIQUE,
    amount NUMERIC(12, 2) NOT NULL,
    status VARCHAR(30) NOT NULL
);
```

The unique constraint prevents duplicate records with the same idempotency key.

A complete payment workflow also needs to coordinate request validation, payment state transitions, and external payment-provider behavior.

### 🖆 Retryable Transactions

Some transaction failures can be retried.

Examples include:

* Serialization failures.
* Deadlocks.

Retries should be limited and implemented carefully.

A retry must repeat the complete logical transaction, not merely the last SQL statement.

Operations with external side effects should use idempotency or an appropriate coordination pattern.

# 🗁 Transactions and Database Constraints

### 🖆 Constraints Preserve Integrity

Transactions and constraints work together.

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(12, 2) NOT NULL
        CHECK (price >= 0),
    stock INTEGER NOT NULL
        CHECK (stock >= 0)
);
```

A transaction cannot successfully commit a row that violates an enforced constraint.

### 🖆 Foreign Key Constraints

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customers(id),
    total NUMERIC(12, 2) NOT NULL
);
```

The foreign key prevents an order from referencing a nonexistent customer.

### 🖆 Deferred Constraints

PostgreSQL supports deferrable constraints.

A deferrable constraint can be checked at transaction commit rather than after each individual statement.

Example:

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    manager_id BIGINT,
    CONSTRAINT fk_employee_manager
        FOREIGN KEY (manager_id)
        REFERENCES employees(id)
        DEFERRABLE INITIALLY DEFERRED
);
```

This can be useful when related changes temporarily violate a constraint during a transaction but satisfy it by commit time.

Not all constraint types support deferral. PostgreSQL foreign keys, unique constraints, primary keys, and exclusion constraints can be declared deferrable; `CHECK` and `NOT NULL` constraints are not deferrable.

# 🗁 Transaction Monitoring

### 🖆 Inspect Active Transactions

PostgreSQL provides `pg_stat_activity` for inspecting database sessions and their current activity.

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    xact_start,
    query_start,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Useful fields include:

| Field | Meaning |
| --- | --- |
| `pid` | Backend process ID |
| `usename` | Database user |
| `state` | Session state |
| `xact_start` | Transaction start time |
| `query_start` | Current query start time |
| `wait_event_type` | Type of wait event |
| `wait_event` | Specific wait event |
| `query` | Current or most recent query text |

### 🖆 Identify Idle Transactions

```sql
SELECT
    pid,
    usename,
    state,
    xact_start,
    now() - xact_start AS transaction_duration,
    query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY xact_start;
```

Idle transactions can retain locks and prevent cleanup of obsolete row versions.

Applications should avoid leaving transactions open while waiting for user input or external services.

# 🗁 Common Transaction Mistakes

### 🖆 Forgetting COMMIT

**Problem:** Changes remain uncommitted and are not visible as committed data to other transactions.

**Solution:** Commit successful transactions explicitly.

### 🖆 Forgetting ROLLBACK After an Error

**Problem:** PostgreSQL remains in an aborted transaction state.

**Solution:** Roll back the transaction or roll back to a suitable savepoint.

### 🖆 Using Different Connections

**Problem:** Statements belonging to one transaction execute on different database connections.

**Solution:** Acquire one connection and use it for the entire transaction.

### 🖆 Keeping Transactions Open Too Long

**Problem:** Locks remain held, cleanup is delayed, and contention increases.

**Solution:** Keep transactions short and avoid external waiting inside them.

### 🖆 Ignoring Affected-Row Counts

**Problem:** An update affects zero rows, but the application assumes the operation succeeded.

**Solution:** Check affected-row counts and enforce expected business conditions before committing.

### 🖆 Retrying Without Idempotency

**Problem:** A retried operation creates duplicate payments, orders, or other side effects.

**Solution:** Use idempotency keys, unique constraints, and carefully designed retry logic.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Transaction Lifecycle

Create a table:

```sql
CREATE TABLE transaction_demo (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    description VARCHAR(150) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL
);
```

Tasks:

* Begin a transaction.
* Insert two records.
* Commit the transaction.
* Verify the records.
* Start another transaction.
* Insert a third record.
* Roll back the transaction.
* Verify that the third record was not committed.

### 🖆 Exercise: Savepoints

Tasks:

* Start a transaction.
* Insert one valid record.
* Create a savepoint.
* Execute another operation.
* Roll back to the savepoint.
* Insert another valid record.
* Commit.
* Inspect the final table contents.

### 🖆 Exercise: Conditional Updates

Create an accounts table.

Tasks:

* Insert two accounts.
* Implement a conditional withdrawal.
* Use `RETURNING` to determine whether the withdrawal succeeded.
* Test an insufficient-balance scenario.
* Ensure unsuccessful withdrawals do not change balances.

### 🖆 Exercise: Transaction Monitoring

Tasks:

* Open two PostgreSQL sessions.
* Start a transaction in the first session.
* Keep it open temporarily.
* Inspect `pg_stat_activity` from the second session.
* Identify the active transaction.
* Commit or roll back the first transaction.
* Observe the updated session state.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a database transaction?**

* A logical unit of database work.
* A database index.
* A backup file.
* A database schema.

**Which command begins an explicit transaction?**

* `BEGIN`
* `DROP`
* `ALTER`
* `GRANT`

**What happens when PostgreSQL encounters an error inside an explicit transaction?**

* The transaction generally enters an aborted state.
* All previous changes are automatically committed.
* The database server shuts down.
* The transaction automatically starts again.

**What does a savepoint provide?**

* A point within a transaction to which execution can be rolled back.
* A permanent database backup.
* A new database connection.
* An index optimization.

**Why should transaction statements use the same connection?**

* Transaction state belongs to the database session.
* Every connection automatically shares transaction state.
* Different connections always use the same snapshot.
* PostgreSQL does not support connection pooling.

**What is MVCC?**

* Multiversion Concurrency Control.
* Multiple Value Cache Configuration.
* Managed Virtual Connection Control.
* Multi-Version Column Creation.

**What can an idle transaction cause?**

* Long-held locks and delayed cleanup of obsolete row versions.
* Automatic index deletion.
* Automatic database backups.
* Immediate server shutdown.

### 🖆 Answers

* A logical unit of database work.
* `BEGIN`.
* The transaction generally enters an aborted state.
* A point within a transaction to which execution can be rolled back.
* Transaction state belongs to the database session.
* Multiversion Concurrency Control.
* Long-held locks and delayed cleanup of obsolete row versions.

# 🗁 Key Takeaways

* A transaction groups related database operations.
* Transaction boundaries define which operations commit or roll back together.
* PostgreSQL supports `BEGIN`, `COMMIT`, `ROLLBACK`, and savepoints.
* Autocommit treats each independent statement as its own transaction.
* An error inside an explicit transaction generally requires rollback or savepoint recovery.
* MVCC allows concurrent transactions to work with database snapshots.
* Locks coordinate conflicting database operations.
* Constraints protect database integrity.
* Application transactions must use the same database connection.
* Conditional updates can enforce business rules atomically.
* Idempotency is important for safe retries.
* Monitoring long-running and idle transactions helps maintain database health.

# 🗁 Further Reading

* PostgreSQL Documentation — Transactions: <https://www.postgresql.org/docs/current/tutorial-transactions.html>
* PostgreSQL Documentation — Transaction Isolation: <https://www.postgresql.org/docs/current/transaction-iso.html>
* PostgreSQL Documentation — SAVEPOINT: <https://www.postgresql.org/docs/current/sql-savepoint.html>
* PostgreSQL Documentation — MVCC Introduction: <https://www.postgresql.org/docs/current/mvcc-intro.html>
* PostgreSQL Documentation — Explicit Locking: <https://www.postgresql.org/docs/current/explicit-locking.html>
* PostgreSQL Documentation — Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
