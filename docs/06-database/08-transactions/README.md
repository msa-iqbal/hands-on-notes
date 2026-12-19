# Transactions

Practical, structured notes for understanding and managing **database transactions, concurrency, isolation, and locking**.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Transaction Basics|Transactions, transaction boundaries, atomic operations, and transaction lifecycle|
|02|ACID|Atomicity, Consistency, Isolation, Durability, and transaction guarantees|
|03|Commit|`COMMIT`, making changes permanent, transaction completion, and commit behavior|
|04|Rollback|`ROLLBACK`, undoing changes, transaction failure, and recovery|
|05|Isolation Levels|Read Uncommitted, Read Committed, Repeatable Read, Serializable, and isolation anomalies|
|06|Locking|Locks, shared locks, exclusive locks, row-level locking, table-level locking, and lock management|
|07|Deadlocks|Deadlock conditions, detection, prevention, resolution, and retry strategies|
|08|Optimistic Locking|Version-based concurrency control, conflict detection, retries, and application-level locking|
|09|Pessimistic Locking|Explicit locking, lock acquisition, contention, and database-level concurrency control|

# 🗁 Structure

The notes progress from **transaction fundamentals → ACID guarantees → commit and rollback → isolation levels → locking and deadlocks → optimistic and pessimistic concurrency control**.

The early topics establish how transactions work and guarantee data consistency, while later topics focus on concurrent access, locking strategies, conflict handling, and practical concurrency patterns.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 Database Transactions

A database transaction is a logical unit of work that contains one or more database operations.

A transaction groups related operations so that they can be treated as a single logical operation.

For example, transferring money between two bank accounts requires:

* Deducting money from the sender's account.
* Adding money to the receiver's account.
* Recording the transfer.

These operations are logically connected. If the sender's account is debited but the receiver's account is not credited, the database becomes inconsistent.

A transaction helps ensure that related operations are completed according to defined consistency rules.

### 🖆 What You Will Learn

This section covers database transaction concepts, behavior, concurrency, and implementation.

| File | Topic | Description |
| --- | --- | --- |
| `01-transaction-basics.md` | Transaction Basics | Transaction concepts, lifecycle, commands, and examples |
| `02-acid.md` | ACID Properties | Atomicity, consistency, isolation, and durability |
| `03-commit.md` | COMMIT | Permanently accepting transaction changes |
| `04-rollback.md` | ROLLBACK | Discarding uncommitted transaction changes |
| `05-isolation-levels.md` | Isolation Levels | Controlling concurrent transaction visibility |
| `06-locking.md` | Locking | Managing concurrent access to database resources |
| `07-deadlocks.md` | Deadlocks | Understanding and resolving transaction deadlocks |
| `08-optimistic-locking.md` | Optimistic Locking | Handling concurrent updates using version checks |
| `09-pessimistic-locking.md` | Pessimistic Locking | Preventing conflicting changes through locks |

### 🖆 Prerequisites

Before studying transactions, you should understand:

* SQL fundamentals.
* Database tables and relationships.
* INSERT, UPDATE, and DELETE operations.
* Primary keys and foreign keys.
* Database constraints.
* Basic PostgreSQL commands.
* Concurrent database access.

### 🖆 Transaction Technologies

The examples in this section primarily use PostgreSQL.

The concepts also apply to other relational database systems, although SQL syntax, isolation behavior, locking mechanisms, and implementation details can differ.

Important technologies include:

* PostgreSQL.
* MySQL and InnoDB.
* Microsoft SQL Server.
* Oracle Database.
* SQLite.

### 🖆 Recommended Learning Order

Follow the files in their original order.

Start with transaction fundamentals, then understand ACID properties before studying transaction control commands.

Next, learn isolation levels and locking mechanisms. Finally, study deadlocks and compare optimistic and pessimistic concurrency control.

# 🗁 Why Transactions Matter

### 🖆 Data Integrity

Transactions help preserve the correctness of related database operations.

For example, an e-commerce order may require:

* Creating an order.
* Creating order items.
* Recording payment information.
* Updating inventory.

If one operation fails, the application may need to cancel the entire database transaction.

### 🖆 Concurrent Access

Multiple users and application processes can access the same database simultaneously.

Transactions help coordinate these operations and control how concurrent changes interact.

### 🖆 Failure Handling

Applications can encounter:

* Network interruptions.
* Application exceptions.
* Database errors.
* Constraint violations.
* Server crashes.
* Concurrent update conflicts.

Transactions provide mechanisms for handling many of these situations while preserving database consistency.

### 🖆 Business Rule Enforcement

Consider a rule:

An account must never have a negative balance.

A transaction can combine a balance check and an update:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1
  AND balance >= 100;

COMMIT;
```

A production implementation must also verify that exactly one row was updated before committing. Otherwise, the application could incorrectly report a successful withdrawal.

# 🗁 Transaction Fundamentals

### 🖆 Basic Transaction Structure

A typical transaction follows this structure:

```sql
BEGIN;

-- Database operations

COMMIT;
```

If an error occurs and the transaction should not continue:

```sql
ROLLBACK;
```

The transaction begins, performs database operations, and then either commits or rolls back.

### 🖆 Transaction Lifecycle

```text
BEGIN
  |
  v
ACTIVE
  |
  v
Execute SQL Statements
  |
  +----------------------+
  |                      |
  v                      v
COMMIT                 ROLLBACK
  |                      |
  v                      v
Changes Accepted       Changes Discarded
  |                      |
  +----------+-----------+
             |
             v
         COMPLETED
```

PostgreSQL also has transaction states such as aborted transactions, which require rollback or rollback to a savepoint before normal transaction processing can continue.

### 🖆 Transaction Control Commands

| Command | Purpose |
| --- | --- |
| `BEGIN` | Starts a transaction block |
| `START TRANSACTION` | Alternative transaction-start syntax |
| `COMMIT` | Commits the transaction |
| `ROLLBACK` | Aborts the transaction |
| `SAVEPOINT` | Creates a rollback point |
| `ROLLBACK TO SAVEPOINT` | Reverts work after a savepoint |
| `RELEASE SAVEPOINT` | Removes a savepoint |

### 🖆 Autocommit

Many database clients use autocommit mode by default.

In autocommit mode, each successful statement outside an explicit transaction is committed automatically.

Example:

```sql
INSERT INTO users (name)
VALUES ('Alice');
```

When executed in autocommit mode, the statement is committed automatically if successful.

Explicit transactions are useful when several operations must succeed or fail together.

# 🗁 ACID Properties

### 🖆 Atomicity

All operations in a transaction are treated as one logical unit.

Either the transaction commits, or its uncommitted changes are discarded.

### 🖆 Consistency

A transaction must preserve the database's defined integrity rules when moving the database from one valid state to another.

These rules can include:

* Primary key constraints.
* Foreign key constraints.
* Unique constraints.
* Check constraints.
* Application-level business rules.

### 🖆 Isolation

Concurrent transactions should behave according to the database's configured isolation guarantees.

Isolation controls which changes one transaction can observe while other transactions are executing.

### 🖆 Durability

Once a transaction is committed successfully, its changes are expected to survive failures covered by the database's durability guarantees.

PostgreSQL uses write-ahead logging (WAL) to support crash recovery and durability.

# 🗁 Transaction Example: Bank Transfer

### 🖆 Initial Database Structure

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_name VARCHAR(100) NOT NULL,
    balance NUMERIC(12, 2) NOT NULL
        CHECK (balance >= 0)
);
```

Insert sample accounts:

```sql
INSERT INTO accounts (account_name, balance)
VALUES
    ('Alice', 1000.00),
    ('Bob', 500.00);
```

### 🖆 Execute a Transfer

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE id = 1
  AND balance >= 200;

UPDATE accounts
SET balance = balance + 200
WHERE id = 2;

COMMIT;
```

This demonstrates the basic transaction structure, but a production transfer must verify that both account updates affect exactly one row before committing.

A safer PostgreSQL implementation can use a stored function or application-controlled transaction that checks each operation's affected-row count and raises an error if either account is missing or the sender has insufficient funds.

### 🖆 Verify Account Balances

```sql
SELECT
    id,
    account_name,
    balance
FROM accounts
ORDER BY id;
```

Expected balances after a successful transfer:

| Account | Before | After |
| --- | ---: | ---: |
| Alice | 1000.00 | 800.00 |
| Bob | 500.00 | 700.00 |
| Total | 1500.00 | 1500.00 |

The total balance remains unchanged.

# 🗁 Transactions in Application Development

### 🖆 Application-Level Transactions

Backend applications often execute transactions through database drivers or ORM libraries.

For example, a Node.js application may use a PostgreSQL client:

```javascript
const client = await pool.connect();

try {
  await client.query("BEGIN");

  await client.query(
    `UPDATE accounts
     SET balance = balance - $1
     WHERE id = $2`,
    [200, 1]
  );

  await client.query(
    `UPDATE accounts
     SET balance = balance + $1
     WHERE id = $2`,
    [200, 2]
  );

  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
```

This illustrates the transaction lifecycle. A production implementation must additionally verify affected-row counts and handle rollback failures appropriately.

### 🖆 Connection Pooling and Transactions

A transaction belongs to a database session.

When using a connection pool, all statements belonging to the same transaction must execute on the same database connection.

Incorrect approach:

```javascript
await pool.query("BEGIN");
await pool.query("UPDATE accounts SET balance = 800 WHERE id = 1");
await pool.query("COMMIT");
```

Each pool query may use a different connection.

Correct approach:

```javascript
const client = await pool.connect();

try {
  await client.query("BEGIN");

  // Execute every transaction statement
  // using this client.

  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
```

### 🖆 Keep Transactions Short

Long-running transactions can:

* Hold locks for extended periods.
* Increase contention.
* Delay cleanup of obsolete row versions.
* Increase the risk of deadlocks.
* Consume database connections.
* Increase operational complexity.

Avoid performing slow external HTTP requests, sending emails, or waiting for user interaction while holding a database transaction open.

# 🗁 Transaction Use Cases

### 🖆 Banking Systems

* Money transfers.
* Account balance updates.
* Payment records.
* Ledger entries.

### 🖆 E-Commerce Systems

* Order creation.
* Inventory reservation.
* Payment state updates.
* Order item creation.

### 🖆 Authentication Systems

* User registration.
* Role assignment.
* Session creation.
* Security audit records.

### 🖆 Inventory Management

* Stock adjustments.
* Warehouse transfers.
* Reservation records.
* Purchase order updates.

### 🖆 Content Management Systems

* Publishing workflows.
* Updating related records.
* Managing content revisions.
* Recording audit history.

# 🗁 Best Practices

* Group logically related operations into transactions.
* Keep transactions as short as practical.
* Commit only after all required operations succeed.
* Roll back transactions when required operations fail.
* Use database constraints to enforce integrity.
* Use parameterized SQL queries.
* Understand the selected isolation level.
* Check affected-row counts for conditional updates.
* Avoid unnecessary locks.
* Use consistent resource-locking order where possible.
* Handle transaction failures and retries carefully.
* Use the same connection throughout a transaction.
* Avoid external network calls while holding locks.
* Monitor long-running and idle transactions.
* Design operations to be idempotent when retrying is possible.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Transaction

Create a `users` table and insert sample records.

Tasks:

* Start a transaction.
* Insert a new user.
* Update the user's information.
* Commit the transaction.
* Verify the changes.

### 🖆 Exercise: Rollback

Tasks:

* Start a transaction.
* Insert a record.
* Update another record.
* Execute `ROLLBACK`.
* Verify that the uncommitted changes were discarded.

### 🖆 Exercise: Bank Transfer

Create an accounts table.

Tasks:

* Insert two accounts.
* Transfer money between them.
* Verify the sender's balance.
* Verify the receiver's balance.
* Verify that the total balance remains unchanged.
* Test an insufficient-balance scenario.

### 🖆 Exercise: Application Transaction

Use Node.js and a PostgreSQL client.

Tasks:

* Acquire a connection from a pool.
* Begin a transaction.
* Execute multiple SQL statements.
* Commit after successful validation.
* Roll back after an error.
* Release the connection in all cases.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a database transaction?**

* A logical unit of database work.
* A database index.
* A database backup.
* A database connection pool.

**Which command starts an explicit PostgreSQL transaction block?**

* `BEGIN`
* `SELECT`
* `CREATE`
* `GRANT`

**What does COMMIT do?**

* Makes the transaction's changes permanent according to database durability guarantees.
* Deletes the database.
* Reverses all changes.
* Creates a savepoint.

**What does ROLLBACK do?**

* Aborts uncommitted transaction work.
* Creates an index.
* Starts a new database.
* Changes a user's password.

**What does ACID stand for?**

* Atomicity, Consistency, Isolation, Durability.
* Availability, Consistency, Indexing, Distribution.
* Atomicity, Caching, Isolation, Distribution.
* Access, Concurrency, Integrity, Durability.

**Why should transactions remain short?**

* To reduce lock duration, contention, and resource usage.
* To disable constraints.
* To avoid using indexes.
* To prevent all concurrent queries.

### 🖆 Answers

* A logical unit of database work.
* `BEGIN`.
* Makes the transaction's changes permanent according to database durability guarantees.
* Aborts uncommitted transaction work.
* Atomicity, Consistency, Isolation, Durability.
* To reduce lock duration, contention, and resource usage.

# 🗁 Key Takeaways

* A transaction groups related database operations into a logical unit.
* Transactions help maintain database integrity.
* PostgreSQL supports explicit transaction control.
* `BEGIN` starts a transaction block.
* `COMMIT` accepts transaction changes.
* `ROLLBACK` discards uncommitted changes.
* ACID describes important transaction guarantees.
* Concurrent transactions require appropriate isolation and locking.
* Application transactions must use the same database connection.
* Short transactions reduce contention and operational risk.
* Database constraints and application validation should work together.

# 🗁 Further Reading

* PostgreSQL Documentation — Transactions: <https://www.postgresql.org/docs/current/tutorial-transactions.html>
* PostgreSQL Documentation — Transaction Management: <https://www.postgresql.org/docs/current/transaction-iso.html>
* PostgreSQL Documentation — COMMIT: <https://www.postgresql.org/docs/current/sql-commit.html>
* PostgreSQL Documentation — ROLLBACK: <https://www.postgresql.org/docs/current/sql-rollback.html>
* PostgreSQL Documentation — SAVEPOINT: <https://www.postgresql.org/docs/current/sql-savepoint.html>
* PostgreSQL Documentation — Explicit Locking: <https://www.postgresql.org/docs/current/explicit-locking.html># 🗁 Best Practices

* Group logically related operations into transactions.
* Keep transactions as short as practical.
* Commit only after all required operations succeed.
* Roll back transactions when required operations fail.
* Use database constraints to enforce integrity.
* Use parameterized SQL queries.
* Understand the selected isolation level.
* Check affected-row counts for conditional updates.
* Avoid unnecessary locks.
* Use consistent resource-locking order where possible.
* Handle transaction failures and retries carefully.
* Use the same connection throughout a transaction.
* Avoid external network calls while holding locks.
* Monitor long-running and idle transactions.
* Design operations to be idempotent when retrying is possible.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Transaction

Create a `users` table and insert sample records.

Tasks:

* Start a transaction.
* Insert a new user.
* Update the user's information.
* Commit the transaction.
* Verify the changes.

### 🖆 Exercise: Rollback

Tasks:

* Start a transaction.
* Insert a record.
* Update another record.
* Execute `ROLLBACK`.
* Verify that the uncommitted changes were discarded.

### 🖆 Exercise: Bank Transfer

Create an accounts table.

Tasks:

* Insert two accounts.
* Transfer money between them.
* Verify the sender's balance.
* Verify the receiver's balance.
* Verify that the total balance remains unchanged.
* Test an insufficient-balance scenario.

### 🖆 Exercise: Application Transaction

Use Node.js and a PostgreSQL client.

Tasks:

* Acquire a connection from a pool.
* Begin a transaction.
* Execute multiple SQL statements.
* Commit after successful validation.
* Roll back after an error.
* Release the connection in all cases.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a database transaction?**

* A logical unit of database work.
* A database index.
* A database backup.
* A database connection pool.

**Which command starts an explicit PostgreSQL transaction block?**

* `BEGIN`
* `SELECT`
* `CREATE`
* `GRANT`

**What does COMMIT do?**

* Makes the transaction's changes permanent according to database durability guarantees.
* Deletes the database.
* Reverses all changes.
* Creates a savepoint.

**What does ROLLBACK do?**

* Aborts uncommitted transaction work.
* Creates an index.
* Starts a new database.
* Changes a user's password.

**What does ACID stand for?**

* Atomicity, Consistency, Isolation, Durability.
* Availability, Consistency, Indexing, Distribution.
* Atomicity, Caching, Isolation, Distribution.
* Access, Concurrency, Integrity, Durability.

**Why should transactions remain short?**

* To reduce lock duration, contention, and resource usage.
* To disable constraints.
* To avoid using indexes.
* To prevent all concurrent queries.

### 🖆 Answers

* A logical unit of database work.
* `BEGIN`.
* Makes the transaction's changes permanent according to database durability guarantees.
* Aborts uncommitted transaction work.
* Atomicity, Consistency, Isolation, Durability.
* To reduce lock duration, contention, and resource usage.

# 🗁 Key Takeaways

* A transaction groups related database operations into a logical unit.
* Transactions help maintain database integrity.
* PostgreSQL supports explicit transaction control.
* `BEGIN` starts a transaction block.
* `COMMIT` accepts transaction changes.
* `ROLLBACK` discards uncommitted changes.
* ACID describes important transaction guarantees.
* Concurrent transactions require appropriate isolation and locking.
* Application transactions must use the same database connection.
* Short transactions reduce contention and operational risk.
* Database constraints and application validation should work together.

# 🗁 Further Reading

* PostgreSQL Documentation — Transactions: <https://www.postgresql.org/docs/current/tutorial-transactions.html>
* PostgreSQL Documentation — Transaction Management: <https://www.postgresql.org/docs/current/transaction-iso.html>
* PostgreSQL Documentation — COMMIT: <https://www.postgresql.org/docs/current/sql-commit.html>
* PostgreSQL Documentation — ROLLBACK: <https://www.postgresql.org/docs/current/sql-rollback.html>
* PostgreSQL Documentation — SAVEPOINT: <https://www.postgresql.org/docs/current/sql-savepoint.html>
* PostgreSQL Documentation — Explicit Locking: <https://www.postgresql.org/docs/current/explicit-locking.html>
