# ROLLBACK in Database Transactions

`ROLLBACK` is a Transaction Control Language (TCL) command used to cancel an active transaction and discard its uncommitted changes.

It allows a database application to recover from errors, failed validations, and unsuccessful operations without leaving partially applied transactional changes.

In simple terms:

* `BEGIN` starts an explicit transaction.
* SQL statements perform database operations.
* `COMMIT` successfully completes the transaction.
* `ROLLBACK` cancels uncommitted changes.

# 🗁 What Does ROLLBACK Do?

Consider a banking application transferring $500 between two accounts.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 202;

ROLLBACK;
```

The transaction is canceled.

The database discards both uncommitted balance changes, restoring the previously committed state.

The sender does not permanently lose $500, and the receiver does not receive an uncommitted amount.

# 🗁 Basic ROLLBACK Syntax

```sql
ROLLBACK;
```

The SQL standard also supports:

```sql
ROLLBACK WORK;
```

`WORK` is optional in PostgreSQL.

# 🗁 Transaction Lifecycle with ROLLBACK

A typical transaction follows this sequence:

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
Are all operations successful?
  |
  +------ Yes ------> COMMIT
  |                     |
  |                     v
  |                Changes saved
  |
  +------ No -------> ROLLBACK
                        |
                        v
                  Changes discarded
```

The application should commit only when all required operations and business validations succeed.

# 🗁 Simple ROLLBACK Example

Create a sample table:

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    salary NUMERIC(12, 2) NOT NULL
);
```

Start a transaction:

```sql
BEGIN;

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    101,
    'Alice',
    50000.00
);
```

Check the inserted record inside the transaction:

```sql
SELECT *
FROM employees
WHERE employee_id = 101;
```

The current transaction can see its own uncommitted changes.

Now cancel the transaction:

```sql
ROLLBACK;
```

Verify the result:

```sql
SELECT *
FROM employees
WHERE employee_id = 101;
```

The query returns no record because the insertion was never committed.

# 🗁 ROLLBACK After an Error

Consider a table with a non-negative balance constraint:

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    balance NUMERIC(12, 2) NOT NULL
        CHECK (balance >= 0)
);
```

Insert an account:

```sql
INSERT INTO accounts (account_id, balance)
VALUES (101, 1000.00);
```

Start a transaction:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE account_id = 101;
```

Now execute an invalid update:

```sql
UPDATE accounts
SET balance = -500
WHERE account_id = 101;
```

PostgreSQL rejects the statement because it violates the CHECK constraint.

Inside an explicit PostgreSQL transaction, this error places the transaction in an aborted state.

Further ordinary SQL statements cannot proceed until the application rolls back the transaction or rolls back to a valid savepoint.

Execute:

```sql
ROLLBACK;
```

Verify the balance:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;
```

The balance is `1000.00`, because the earlier deduction was also uncommitted and was discarded.

# 🗁 PostgreSQL Aborted Transaction State

In PostgreSQL, an error inside an explicit transaction generally marks the transaction as failed.

For example:

```sql
BEGIN;

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    102,
    'Bob',
    60000
);

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    102,
    'Charlie',
    70000
);
```

The second insertion fails because `employee_id` is a primary key and cannot be duplicated.

At this point, the transaction is aborted.

A subsequent query such as:

```sql
SELECT *
FROM employees;
```

will not execute normally. PostgreSQL reports that the current transaction is aborted.

Recover by executing:

```sql
ROLLBACK;
```

The first insertion is also discarded.

**Important:** This behavior is database-specific. PostgreSQL's transaction-abort behavior should not be assumed to be identical in every database system.

# 🗁 ROLLBACK TO SAVEPOINT

A savepoint creates an intermediate recovery point within an active transaction.

Instead of canceling the entire transaction, an application can discard only the changes made after a particular savepoint.

Syntax:

```sql
ROLLBACK TO SAVEPOINT savepoint_name;
```

Example:

```sql
BEGIN;

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    101,
    'Alice',
    50000
);

SAVEPOINT before_second_employee;

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    102,
    'Bob',
    60000
);

ROLLBACK TO SAVEPOINT before_second_employee;

COMMIT;
```

Result:

* Alice's record is committed.
* Bob's record is discarded.
* The overall transaction completes successfully.

# 🗁 Multiple Savepoints

A transaction can contain multiple savepoints.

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

SAVEPOINT first_savepoint;

INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    20,
    'Marketing'
);

SAVEPOINT second_savepoint;

INSERT INTO departments (
    department_id,
    department_name
)
VALUES (
    30,
    'Finance'
);

ROLLBACK TO SAVEPOINT second_savepoint;

COMMIT;
```

The final result contains Engineering and Marketing.

Finance is discarded because it was inserted after the second savepoint.

Rolling back to a savepoint also removes savepoints created after that savepoint.

# 🗁 RELEASE SAVEPOINT

A savepoint can be removed without rolling back the transaction.

Syntax:

```sql
RELEASE SAVEPOINT savepoint_name;
```

Example:

```sql
BEGIN;

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    101,
    'Alice',
    50000
);

SAVEPOINT employee_checkpoint;

UPDATE employees
SET salary = 55000
WHERE employee_id = 101;

RELEASE SAVEPOINT employee_checkpoint;

COMMIT;
```

Releasing a savepoint does not commit any data. It only removes the named recovery point.

The transaction remains active until `COMMIT` or `ROLLBACK`.

# 🗁 ROLLBACK vs ROLLBACK TO SAVEPOINT

| Feature | ROLLBACK | ROLLBACK TO SAVEPOINT |
| --- | --- | --- |
| Scope | Entire transaction | Changes after a savepoint |
| Transaction state | Ends the transaction | Keeps the transaction active |
| Earlier changes | Discarded | Preserved within the transaction |
| Savepoints | Removed | Later savepoints are removed |
| Can commit afterward? | No active transaction remains | Yes |

# 🗁 ROLLBACK with Conditional Business Logic

An application should not commit a transaction merely because SQL statements executed without errors.

Business validation is also necessary.

Consider a bank transfer:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101
  AND balance >= 500
RETURNING account_id, balance;
```

The application must inspect the returned rows.

If no row is returned, the sender does not exist or does not have sufficient funds.

The application should execute:

```sql
ROLLBACK;
```

If the debit succeeds, credit the receiver:

```sql
UPDATE accounts
SET balance = balance + 500
WHERE account_id = 202
RETURNING account_id, balance;
```

The application must verify that exactly one receiver row was updated.

If the receiver does not exist, roll back:

```sql
ROLLBACK;
```

Otherwise:

```sql
COMMIT;
```

This approach combines database constraints, conditional updates, and application-level validation.

# 🗁 ROLLBACK and Autocommit

When PostgreSQL operates outside an explicit transaction block, each successful statement is committed automatically.

For example:

```sql
INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    103,
    'David',
    45000
);
```

After successful execution, the statement has already been committed.

A later `ROLLBACK` cannot undo it.

To make multiple operations reversible as one unit, use an explicit transaction:

```sql
BEGIN;

INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (
    104,
    'Emma',
    52000
);

UPDATE employees
SET salary = salary + 1000
WHERE employee_id = 104;

ROLLBACK;
```

Both changes are discarded.

# 🗁 ROLLBACK in Node.js Applications

Backend applications commonly need to roll back transactions when an operation fails.

Using the PostgreSQL `pg` package:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function transferMoney(fromId, toId, amount) {
  const client = await pool.connect();

  let transactionStarted = false;

  try {
    await client.query("BEGIN");
    transactionStarted = true;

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
    transactionStarted = false;

    return {
      success: true,
      message: "Transfer completed",
    };
  } catch (error) {
    if (transactionStarted) {
      try {
        await client.query("ROLLBACK");
      } catch (rollbackError) {
        // Handle rollback failure and connection health.
      }
    }

    throw error;
  } finally {
    client.release();
  }
}
```

This implementation demonstrates:

* One database connection for the complete transaction.
* Explicit transaction boundaries.
* Conditional debit validation.
* Receiver validation.
* Rollback after an unsuccessful operation.
* Connection release in a `finally` block.

Production systems should also validate that `amount` is positive, handle connection failures and uncertain commit outcomes, and ensure that a connection with an uncertain transaction state is not reused without appropriate cleanup.

# 🗁 Handling Rollback Failures

Rollback itself can fail.

Possible causes include:

* Network disconnection.
* Database server shutdown.
* Connection termination.
* Driver or connection-pool failures.

If the connection is lost, the database may already have aborted the transaction automatically.

The application should not assume that a failed rollback request means the transaction's changes were committed.

For uncertain outcomes, it should use idempotency, transaction identifiers, and reconciliation where appropriate.

A connection that may still be in an unknown transaction state should not be returned to the pool for normal reuse without driver-level cleanup or disposal.

# 🗁 ROLLBACK and External Services

A database rollback cannot reverse an operation performed by an external service.

Consider this workflow:

```text
BEGIN DATABASE TRANSACTION
        |
        v
Create order record
        |
        v
Call external payment gateway
        |
        v
Payment succeeds
        |
        v
Database operation fails
        |
        v
ROLLBACK DATABASE TRANSACTION
```

The database can discard the order changes, but it cannot automatically reverse the successful external payment.

This problem requires application-level coordination.

Common solutions include:

**Compensating Transactions**

Perform a separate operation to reverse or compensate for a completed business action.

For example, issue a refund when a later workflow step fails.

**Saga Pattern**

Coordinate a sequence of local transactions with compensating actions for failures.

**Transactional Outbox**

Store business changes and event records in one database transaction, then publish events asynchronously.

**Idempotency**

Use unique request identifiers to prevent duplicate operations when requests are retried.

# 🗁 ROLLBACK in Different Database Systems

The basic rollback concept is available in major relational database systems, but transaction behavior and syntax differ.

| Database | Example |
| --- | --- |
| PostgreSQL | `ROLLBACK;` |
| MySQL | `ROLLBACK;` |
| SQL Server | `ROLLBACK TRANSACTION;` |
| Oracle Database | `ROLLBACK;` |

SQL Server example:

```sql
BEGIN TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

ROLLBACK TRANSACTION;
```

MySQL example:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

ROLLBACK;
```

Transaction support depends on the database engine and storage configuration. For MySQL, transactional behavior requires a transactional storage engine such as InnoDB.

# 🗁 Common ROLLBACK Mistakes

**Assuming rollback reverses committed changes**

Once a transaction has successfully committed, a later rollback cannot undo it.

Use a new compensating transaction to reverse a committed business operation.

**Forgetting that PostgreSQL transactions become aborted after errors**

After an ordinary statement error inside an explicit transaction, subsequent statements generally cannot execute until recovery.

Use `ROLLBACK` or `ROLLBACK TO SAVEPOINT`.

**Using a savepoint without understanding its scope**

`ROLLBACK TO SAVEPOINT` discards changes after that savepoint, not the entire transaction.

**Assuming rollback reverses external operations**

Database rollback does not cancel external payments, sent emails, published messages, or API requests.

**Ignoring business validation**

A query can execute successfully while affecting zero rows.

Check affected-row counts before committing.

**Using different connections for transaction statements**

A transaction belongs to one database session. Use the same connection throughout the operation.

**Ignoring rollback failures**

Connection failures can prevent the client from receiving rollback confirmation. Handle connection health and uncertain outcomes appropriately.

# 🗁 Practical Exercises

**Exercise: Basic Rollback**

Create an `employees` table.

Insert a record inside a transaction and roll it back.

Verify that the record does not exist afterward.

**Exercise: Constraint Violation**

Create an `accounts` table with a non-negative balance constraint.

Attempt to update an account to a negative balance.

Observe PostgreSQL's aborted transaction state and recover using `ROLLBACK`.

**Exercise: Savepoint Recovery**

Insert three records into a table.

Create a savepoint after the first insert, perform the remaining inserts, and roll back to the savepoint.

Commit the transaction and verify which records remain.

**Exercise: Conditional Transfer**

Implement a bank transfer using conditional updates.

Roll back when the sender has insufficient funds or the receiver does not exist.

**Exercise: Node.js Error Handling**

Implement a transaction using the `pg` package.

Force a constraint violation and verify that the application:

* Executes rollback.
* Returns an appropriate error.
* Releases the database connection.
* Does not report a successful operation.

**Exercise: External Payment Failure**

Design an order workflow where a payment succeeds but the database operation later fails.

Describe how a saga or compensating transaction could handle the situation.

# 🗁 Knowledge Check

1. What is the purpose of the `ROLLBACK` command?
2. What happens to uncommitted changes after rollback?
3. What is the difference between `ROLLBACK` and `ROLLBACK TO SAVEPOINT`?
4. Does releasing a savepoint commit data?
5. What happens to a PostgreSQL transaction after an ordinary SQL statement error?
6. Can rollback undo a successfully committed transaction?
7. Why does autocommit affect rollback behavior?
8. Why should applications check affected-row counts before committing?
9. Can a database rollback reverse an external payment?
10. Why must transaction statements use the same database connection?
11. What can cause a rollback operation to fail?
12. How can the saga pattern help with distributed operations?

# 🗁 Key Takeaways

* `ROLLBACK` cancels an active transaction and discards its uncommitted changes.
* It protects database integrity when an operation fails.
* PostgreSQL marks an explicit transaction as aborted after most statement errors.
* `ROLLBACK TO SAVEPOINT` allows partial recovery while keeping the transaction active.
* `RELEASE SAVEPOINT` removes a savepoint without committing data.
* A rollback cannot reverse changes that have already been committed.
* Autocommit statements are committed individually when successful.
* Applications should validate affected-row counts and business rules before committing.
* Database rollback cannot reverse external service operations.
* Node.js applications should use one connection for the complete transaction.
* Idempotency, compensating transactions, and saga workflows help coordinate operations across systems.

# 🗁 Further Reading

* [PostgreSQL Documentation — ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html)
* [PostgreSQL Documentation — ROLLBACK TO SAVEPOINT](https://www.postgresql.org/docs/current/sql-rollback-to.html)
* [PostgreSQL Documentation — SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
* [PostgreSQL Documentation — RELEASE SAVEPOINT](https://www.postgresql.org/docs/current/sql-release-savepoint.html)
* [PostgreSQL Documentation — Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [node-postgres Documentation — Transactions](https://node-postgres.com/features/transactions)
