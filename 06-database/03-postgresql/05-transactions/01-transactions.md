# PostgreSQL Transactions

A **Transaction** is a sequence of database operations treated as one logical unit of work.

A transaction ensures that related operations are completed together or rolled back when something goes wrong.

For example, consider transferring money between two bank accounts.

The transfer requires two operations:

* Subtract money from the sender's account.
* Add money to the receiver's account.

Both operations must succeed together. If the sender's account is debited but the receiver's account is not credited, the database becomes inconsistent.

A transaction prevents this situation by allowing both operations to be committed together or rolled back together.

Transactions are fundamental to reliable database applications because they protect data consistency during concurrent operations, failures, and complex business workflows.

# 🗁 Why Transactions Are Important

Without transactions, related database operations may execute independently.

Consider this example:

```sql
UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;
```

If the first statement succeeds but the second fails, money is deducted from one account without being credited to the other.

A transaction groups both operations:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

If both operations succeed, `COMMIT` makes the transaction permanent.

If an operation fails, the transaction can be rolled back:

```sql
ROLLBACK;
```

This restores the database to the state it had before the transaction began, subject to the transaction's database operations and isolation semantics.

# 🗁 Transaction Lifecycle

A transaction generally follows this lifecycle:

```text
Start Transaction
       |
       v
Execute SQL Statements
       |
       v
All Operations Successful?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
 COMMIT  ROLLBACK
   |       |
   v       v
Changes  Changes
Persist  Discarded
```

The main transaction commands are:

| Command | Purpose |
| --- | --- |
| `BEGIN` | Starts a transaction |
| `START TRANSACTION` | Starts a transaction |
| `COMMIT` | Commits the transaction |
| `ROLLBACK` | Aborts the transaction |
| `SAVEPOINT` | Creates a rollback point |
| `ROLLBACK TO SAVEPOINT` | Rolls back part of a transaction |
| `RELEASE SAVEPOINT` | Removes a savepoint |

# 🗁 BEGIN

`BEGIN` starts a transaction block.

Syntax:

```sql
BEGIN;
```

Example:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

COMMIT;
```

The inserted record becomes permanent when the transaction commits.

PostgreSQL also supports:

```sql
START TRANSACTION;
```

`BEGIN` and `START TRANSACTION` are equivalent ways to start a transaction.

# 🗁 COMMIT

`COMMIT` successfully completes the current transaction and makes its changes permanent.

Syntax:

```sql
COMMIT;
```

Example:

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

After the commit, both account updates are part of the committed database state.

A committed transaction cannot be undone with `ROLLBACK`.

If the application needs to reverse a committed business operation, it must execute a new compensating transaction.

# 🗁 ROLLBACK

`ROLLBACK` aborts the current transaction and discards its uncommitted changes.

Syntax:

```sql
ROLLBACK;
```

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

ROLLBACK;
```

Neither update is committed.

The database returns to the transaction's starting state with respect to those changes.

A transaction can be rolled back explicitly when:

* A business rule fails.
* A validation check fails.
* An application operation encounters an error.
* A later operation cannot be completed.
* The application decides not to continue.

# 🗁 ACID Properties

Reliable database transactions are commonly described using four ACID properties:

* Atomicity
* Consistency
* Isolation
* Durability

**Atomicity**

All operations in a transaction succeed together or are rolled back together.

**Consistency**

A transaction must preserve the database's defined integrity constraints and invariants when it commits.

**Isolation**

Concurrent transactions should not interfere in ways prohibited by the configured isolation level.

**Durability**

Once a transaction is committed, its changes are designed to survive system failures according to PostgreSQL's durability configuration and storage guarantees.

These properties are discussed in greater detail in the database design curriculum's ACID documentation.

# 🗁 Example: Bank Transfer

Create an accounts table:

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_holder TEXT NOT NULL,
    balance NUMERIC(12, 2) NOT NULL
        CHECK (balance >= 0)
);
```

Insert sample accounts:

```sql
INSERT INTO accounts (account_holder, balance)
VALUES
    ('Alice', 5000.00),
    ('Bob', 3000.00);
```

Start a transaction:

```sql
BEGIN;
```

Deduct money from Alice:

```sql
UPDATE accounts
SET balance = balance - 500
WHERE id = 1;
```

Credit Bob:

```sql
UPDATE accounts
SET balance = balance + 500
WHERE id = 2;
```

Verify the balances inside the transaction:

```sql
SELECT *
FROM accounts
ORDER BY id;
```

Commit:

```sql
COMMIT;
```

Final balances:

| Account Holder | Balance |
| --- | ---: |
| Alice | 4500.00 |
| Bob | 3500.00 |

The total amount remains unchanged.

If the transaction is rolled back instead, both account balances return to their previous values.

# 🗁 Transaction with Validation

Applications often need to validate business rules before committing.

For example, a bank transfer should not allow an account to transfer more money than its available balance.

A basic SQL transaction can use conditional updates:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1
  AND balance >= 1000;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

However, this example alone does not verify whether the first update actually affected a row.

If the sender has insufficient funds, the first update affects zero rows, but the second update can still execute.

A production application must check the affected-row count and roll back if the debit did not occur.

For example, application-side transaction logic can follow this pattern:

```text
BEGIN

Update sender balance conditionally.

If affected rows != 1:
    ROLLBACK
    Return insufficient funds.

Update receiver balance.

If affected rows != 1:
    ROLLBACK
    Return transfer failure.

COMMIT
```

For a database-side implementation, PL/pgSQL can perform the checks:

```sql
CREATE OR REPLACE PROCEDURE transfer_money(
    sender_id BIGINT,
    receiver_id BIGINT,
    transfer_amount NUMERIC
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF transfer_amount <= 0 THEN
        RAISE EXCEPTION 'Transfer amount must be positive';
    END IF;

    IF sender_id = receiver_id THEN
        RAISE EXCEPTION 'Sender and receiver must differ';
    END IF;

    UPDATE accounts
    SET balance = balance - transfer_amount
    WHERE id = sender_id
      AND balance >= transfer_amount;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Sender not found or insufficient balance';
    END IF;

    UPDATE accounts
    SET balance = balance + transfer_amount
    WHERE id = receiver_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Receiver account not found';
    END IF;
END;
$$;
```

Call the procedure inside a transaction:

```sql
BEGIN;

CALL transfer_money(1, 2, 500);

COMMIT;
```

If the procedure raises an exception, the transaction enters the failed state and must be rolled back before normal SQL operations can continue in that transaction.

```sql
ROLLBACK;
```

A production implementation should also consider locking order, concurrent transfers, and retry behavior.

# 🗁 Savepoints

A savepoint creates a named rollback point inside a transaction.

It allows part of a transaction to be undone without discarding all earlier operations.

Syntax:

```sql
SAVEPOINT savepoint_name;
```

Example:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

SAVEPOINT user_created;

INSERT INTO users (name, email)
VALUES ('Bob', 'bob@example.com');

ROLLBACK TO SAVEPOINT user_created;

COMMIT;
```

The first insert is committed.

The second insert is rolled back.

Savepoints are useful when a transaction contains multiple stages and some stages can fail independently.

# 🗁 RELEASE SAVEPOINT

`RELEASE SAVEPOINT` removes a savepoint.

Syntax:

```sql
RELEASE SAVEPOINT savepoint_name;
```

Example:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

SAVEPOINT user_created;

INSERT INTO users (name, email)
VALUES ('Bob', 'bob@example.com');

RELEASE SAVEPOINT user_created;

COMMIT;
```

Releasing a savepoint does not commit the transaction. It only removes that rollback point.

The transaction remains active until `COMMIT` or `ROLLBACK`.

# 🗁 Nested Transactions and Savepoints

PostgreSQL does not support independently committed nested transactions using repeated `BEGIN` statements.

Instead, savepoints provide partial rollback behavior.

Example:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

SAVEPOINT step_one;

INSERT INTO users (name, email)
VALUES ('Bob', 'bob@example.com');

SAVEPOINT step_two;

INSERT INTO users (name, email)
VALUES ('Charlie', 'charlie@example.com');

ROLLBACK TO SAVEPOINT step_two;

RELEASE SAVEPOINT step_one;

COMMIT;
```

The Alice and Bob inserts are committed.

The Charlie insert is rolled back.

Savepoints behave like nested recovery points, but they are not independent transactions.

# 🗁 Transaction States in PostgreSQL

A transaction can be in different states during execution.

| State | Description |
| --- | --- |
| Idle | No transaction is currently active |
| Active | A transaction is executing statements |
| In transaction | A transaction block is open |
| Failed transaction | An error has occurred and the transaction cannot continue normally |
| Committed | The transaction completed successfully |
| Rolled back | The transaction was aborted |

A common PostgreSQL behavior is that an SQL error inside an explicit transaction block places the transaction in a failed state.

For example:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

SELECT * FROM nonexistent_table;

INSERT INTO users (name, email)
VALUES ('Bob', 'bob@example.com');

COMMIT;
```

The query against `nonexistent_table` causes an error.

PostgreSQL marks the transaction as failed.

The subsequent insert cannot execute successfully, and the `COMMIT` does not commit the transaction's changes.

Recover by rolling back:

```sql
ROLLBACK;
```

Alternatively, use a savepoint before an operation that might fail:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

SAVEPOINT before_optional_operation;

-- An operation that may fail.

ROLLBACK TO SAVEPOINT before_optional_operation;

COMMIT;
```

In application code, database errors should be handled deliberately rather than ignored.

# 🗁 Implicit Transactions and Autocommit

PostgreSQL normally executes each SQL statement in its own transaction when no explicit transaction block is active.

This behavior is commonly called **autocommit**.

For example:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

The statement is automatically committed if it succeeds.

The following statements are separate transactions:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

If the insert succeeds but the update fails, the insert remains committed.

To make both operations atomic, use an explicit transaction:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Autocommit is a client behavior commonly enabled by default in database tools. PostgreSQL itself provides transaction semantics for each statement when no explicit transaction block is open.

# 🗁 Transaction Isolation

Transactions can execute concurrently.

Isolation controls what one transaction can observe while other transactions are modifying data.

PostgreSQL supports these standard isolation levels:

| Isolation Level | Description |
| --- | --- |
| Read Uncommitted | PostgreSQL treats it as Read Committed |
| Read Committed | Each statement sees a snapshot of committed data at statement start |
| Repeatable Read | A transaction sees a consistent snapshot throughout its execution |
| Serializable | PostgreSQL ensures successful concurrent transactions behave as if executed serially |

Example:

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT *
FROM accounts;

COMMIT;
```

Isolation levels determine which concurrency anomalies can occur and whether transactions may need to be retried.

They are covered in detail in the next transaction documentation.

# 🗁 Read-Only Transactions

A read-only transaction is intended for operations that do not modify database data.

Example:

```sql
BEGIN READ ONLY;

SELECT *
FROM users;

SELECT *
FROM orders;

COMMIT;
```

PostgreSQL prevents ordinary data-modifying SQL statements in a read-only transaction.

Read-only transactions can be useful for:

* Reporting.
* Analytics.
* Data inspection.
* Consistent multi-query reads.
* Applications that separate read and write workloads.

A read-only transaction does not automatically guarantee that the transaction sees one consistent snapshot under every isolation level. Snapshot behavior still depends on the isolation level.

# 🗁 Read-Write Transactions

A read-write transaction can perform both read and write operations.

Example:

```sql
BEGIN READ WRITE;

SELECT *
FROM accounts
WHERE id = 1;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Read-write is PostgreSQL's default transaction mode.

You can specify it explicitly when needed.

# 🗁 Transaction Characteristics

PostgreSQL allows transaction characteristics to be specified when starting a transaction.

Example:

```sql
BEGIN
    ISOLATION LEVEL REPEATABLE READ
    READ WRITE;

SELECT *
FROM accounts;

COMMIT;
```

You can also use:

```sql
BEGIN
    ISOLATION LEVEL SERIALIZABLE
    READ ONLY;

SELECT *
FROM reports;

COMMIT;
```

Transaction characteristics should be chosen according to the application's consistency and concurrency requirements.

# 🗁 Deferrable Transactions

PostgreSQL supports the `DEFERRABLE` transaction characteristic for read-only serializable transactions.

Example:

```sql
BEGIN TRANSACTION
    ISOLATION LEVEL SERIALIZABLE
    READ ONLY
    DEFERRABLE;

SELECT *
FROM reports;

COMMIT;
```

A deferrable serializable read-only transaction may wait before acquiring a safe snapshot.

Once it obtains that snapshot, PostgreSQL can avoid certain serialization-related overheads during the transaction.

This is particularly useful for long-running reports where consistency is important and waiting at the beginning is acceptable.

`DEFERRABLE` is relevant only to the combination of `SERIALIZABLE` and `READ ONLY`.

# 🗁 Transaction Timeouts

Long-running transactions can hold locks, retain old row versions, and interfere with database maintenance.

PostgreSQL provides settings that help control transaction duration.

**statement_timeout**

Limits the execution time of an individual statement.

```sql
SET statement_timeout = '30s';
```

**lock_timeout**

Limits how long a statement waits to acquire a lock.

```sql
SET lock_timeout = '5s';
```

**idle_in_transaction_session_timeout**

Terminates sessions that remain idle while holding an open transaction.

```sql
SET idle_in_transaction_session_timeout = '60s';
```

These settings can also be configured at appropriate database, role, session, or server levels.

Choose values according to application requirements.

# 🗁 Transaction Best Practices

**Keep transactions short**

Long-running transactions can hold locks and retain old row versions.

**Commit only after all required operations succeed**

Do not commit halfway through a logical business operation.

**Validate important conditions**

Check affected-row counts and application-level business rules.

**Use appropriate isolation levels**

Do not choose a stronger isolation level without understanding its concurrency and retry implications.

**Handle errors correctly**

When a transaction fails, roll it back or recover to a valid savepoint.

**Avoid unnecessary user interaction inside transactions**

Do not keep a transaction open while waiting for a user to fill out a form or confirm an action.

**Be careful with external services**

A PostgreSQL transaction cannot automatically roll back an email, HTTP request, payment gateway operation, or other external side effect.

Use suitable application patterns such as transactional outbox and compensating actions when coordinating database changes with external systems.

**Use connection pooling carefully**

A connection returned to a pool should not retain an unintended open transaction or session state.

**Use constraints**

Primary keys, foreign keys, unique constraints, check constraints, and exclusion constraints enforce important rules at the database level.

# 🗁 Transactions and PostgreSQL MVCC

PostgreSQL uses Multi-Version Concurrency Control (MVCC) to manage concurrent access to data.

Instead of requiring every reader to block behind every writer, PostgreSQL maintains row versions that allow transactions to see appropriate snapshots.

For example:

* A transaction can read a row while another transaction updates it.
* A reader generally does not block a writer.
* A writer generally does not block an ordinary reader.
* Conflicting writes may require waiting or produce serialization errors depending on the situation.

MVCC is an important foundation of PostgreSQL transaction isolation.

Understanding MVCC helps explain:

* Transaction snapshots.
* Row versions.
* Concurrent updates.
* Vacuum.
* Long-running transactions.
* Isolation anomalies.

# 🗁 Common Transaction Mistakes

**Forgetting COMMIT**

Changes remain uncommitted until the transaction is committed or rolled back.

**Forgetting ROLLBACK after an error**

A failed PostgreSQL transaction cannot continue normally until it is rolled back or recovered to a savepoint.

**Keeping transactions open too long**

Long transactions can cause lock contention and delay cleanup of old row versions.

**Assuming multiple statements are automatically atomic**

Without an explicit transaction block, separate statements normally commit independently.

**Ignoring affected-row counts**

An `UPDATE` statement can succeed syntactically while modifying zero rows.

**Assuming ROLLBACK reverses external operations**

Database rollback does not undo external API calls, emails, or payment gateway operations.

**Using inappropriate isolation levels**

Weak isolation can allow unwanted anomalies, while stronger isolation can require retry handling.

**Treating savepoints as nested transactions**

Savepoints provide partial rollback, not independent commit boundaries.

# 🗁 Practical Exercises

**Exercise: Basic Transaction**

* Create a users table.
* Start a transaction.
* Insert multiple records.
* Commit the transaction.
* Verify the records.

**Exercise: Rollback**

* Start a transaction.
* Insert a record.
* Update another record.
* Roll back the transaction.
* Verify that neither change was committed.

**Exercise: Bank Transfer**

* Create an accounts table.
* Insert two accounts.
* Transfer money using a transaction.
* Verify that the total balance remains unchanged.
* Test an insufficient-balance scenario.
* Confirm that the transaction rolls back correctly.

**Exercise: Savepoints**

* Start a transaction.
* Insert a record.
* Create a savepoint.
* Insert another record.
* Roll back to the savepoint.
* Commit the transaction.
* Verify which records remain.

**Exercise: Failed Transaction**

* Start a transaction.
* Execute a valid insert.
* Execute a statement referencing a nonexistent table.
* Try another insert.
* Observe the failed transaction state.
* Execute `ROLLBACK`.
* Verify the final database state.

**Exercise: Read-Only Transaction**

* Start a read-only transaction.
* Execute several SELECT statements.
* Attempt an UPDATE.
* Observe the error.
* Roll back the transaction.

**Exercise: Transaction Characteristics**

* Start transactions using Read Committed.
* Start transactions using Repeatable Read.
* Start transactions using Serializable.
* Compare their behavior using two database sessions.

# 🗁 Knowledge Check

* What is a database transaction?
* Why are transactions important?
* What does `BEGIN` do?
* What is the purpose of `COMMIT`?
* What happens when a transaction is rolled back?
* What are the four ACID properties?
* What is a savepoint?
* How does `ROLLBACK TO SAVEPOINT` work?
* Does PostgreSQL support independently committed nested transactions?
* What is autocommit?
* What happens when an SQL error occurs inside an explicit transaction?
* What is a read-only transaction?
* What is the purpose of transaction isolation?
* What is MVCC?
* Why should transactions remain short?
* Why should applications check affected-row counts?
* Can a database rollback undo an external API request?
* What is the purpose of transaction timeouts?

# 🗁 Key Takeaways

* A transaction groups related database operations into one logical unit.
* `BEGIN` starts a transaction.
* `COMMIT` makes its changes permanent.
* `ROLLBACK` discards uncommitted changes.
* Transactions help maintain data consistency and integrity.
* ACID describes the core properties of reliable transactions.
* Savepoints allow partial rollback within a transaction.
* PostgreSQL normally executes individual statements in their own transactions when no explicit transaction block is open.
* PostgreSQL uses MVCC to support concurrent database access.
* Isolation levels control how concurrent transactions interact.
* Long-running transactions can negatively affect performance and maintenance.
* Application code must handle transaction errors, validation, and retries appropriately.

# 🗁 Further Reading

* [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Transaction Management](https://www.postgresql.org/docs/current/sql-begin.html)
* [PostgreSQL COMMIT](https://www.postgresql.org/docs/current/sql-commit.html)
* [PostgreSQL ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html)
* [PostgreSQL SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
* [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL MVCC](https://www.postgresql.org/docs/current/mvcc.html)
* [PostgreSQL Runtime Configuration](https://www.postgresql.org/docs/current/runtime-config-client.html)
