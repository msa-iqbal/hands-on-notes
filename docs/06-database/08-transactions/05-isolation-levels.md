# Transaction Isolation Levels

Transaction isolation levels define how database transactions interact when multiple transactions execute concurrently.

They determine which changes made by one transaction can be observed by another transaction and which concurrency anomalies are prevented.

Isolation is one of the four ACID properties.

In relational database systems, multiple users and application processes frequently access and modify the same records. Without appropriate concurrency control, these operations can produce incorrect or inconsistent results.

Isolation levels provide different guarantees for managing concurrent database operations.

# 🗁 Why Transaction Isolation Matters

Consider an online banking application.

An account has a balance of $1,000.

Two transactions attempt to withdraw money:

* Transaction A withdraws $700.
* Transaction B withdraws $500.

If both transactions read the original balance before either update is committed, they may make decisions based on outdated information.

The database must coordinate these operations to prevent invalid financial results.

Isolation mechanisms help control how concurrent transactions read and modify shared data.

# 🗁 What Is a Transaction Isolation Level?

An isolation level specifies the visibility and concurrency guarantees provided to a transaction.

The SQL standard defines four isolation levels:

* READ UNCOMMITTED
* READ COMMITTED
* REPEATABLE READ
* SERIALIZABLE

Each level provides different guarantees.

Generally, stronger isolation prevents more concurrency anomalies but can increase contention, transaction retries, or execution latency.

| Isolation level | General guarantee |
| --- | --- |
| READ UNCOMMITTED | Weakest standard isolation; dirty reads are permitted by the SQL standard. |
| READ COMMITTED | A transaction reads only committed data. |
| REPEATABLE READ | Repeated reads of the same data remain stable according to the implementation's snapshot rules. |
| SERIALIZABLE | Concurrent transactions behave as though they executed in some serial order. |

Database implementations can differ in their exact behavior, so isolation levels must be understood in the context of the specific database system.

# 🗁 Common Concurrency Anomalies

Understanding concurrency anomalies is essential before studying isolation levels.

# 🗁 Dirty Read

A dirty read occurs when one transaction reads changes made by another transaction before those changes are committed.

Example:

```text
Initial balance: 1,000

Transaction A:
    BEGIN
    UPDATE accounts
    SET balance = 500
    WHERE account_id = 101

Transaction B:
    SELECT balance
    FROM accounts
    WHERE account_id = 101

Transaction A:
    ROLLBACK
```

If Transaction B reads the uncommitted value of 500, it has performed a dirty read.

The value was never committed and was subsequently discarded.

Dirty reads can cause applications to make decisions using data that never becomes permanent.

**PostgreSQL behavior:** PostgreSQL does not permit dirty reads. Its `READ UNCOMMITTED` isolation level behaves like `READ COMMITTED`.

# 🗁 Non-Repeatable Read

A non-repeatable read occurs when a transaction reads the same row more than once and obtains different values because another transaction committed an update between the reads.

Example:

```text
Initial balance: 1,000

Transaction A:
    BEGIN
    SELECT balance FROM accounts
    WHERE account_id = 101;

    Result: 1,000

Transaction B:
    UPDATE accounts
    SET balance = 800
    WHERE account_id = 101;

    COMMIT

Transaction A:
    SELECT balance FROM accounts
    WHERE account_id = 101;

    Result: 800
```

Transaction A receives different results for the same row.

This behavior is permitted under PostgreSQL `READ COMMITTED`, because each statement obtains a new snapshot.

# 🗁 Phantom Read

A phantom read occurs when a transaction repeats a query and finds a different set of rows because another transaction committed changes affecting the query's search condition.

Suppose Transaction A executes:

```sql
SELECT *
FROM orders
WHERE total_amount > 1000;
```

Another transaction inserts an order:

```sql
INSERT INTO orders (
    order_id,
    total_amount
)
VALUES (
    1001,
    1500
);

COMMIT;
```

When Transaction A executes the original query again, it may see the newly inserted order.

The additional matching row is called a phantom row.

Phantom reads involve changes to the result set, not simply changes to values in rows that were already returned.

# 🗁 Lost Update

A lost update occurs when concurrent transactions overwrite one another's changes.

Suppose an account balance is $1,000.

Two transactions perform read-modify-write operations:

```text
Transaction A reads: 1,000
Transaction B reads: 1,000

Transaction A calculates: 1,000 - 200 = 800
Transaction B calculates: 1,000 - 300 = 700

Transaction A writes: 800
Transaction B writes: 700

Final balance: 700
```

The expected balance after both withdrawals would be $500.

Transaction A's update was overwritten by Transaction B.

The exact behavior depends on the database isolation model and how updates are implemented.

A safer approach is often to perform an atomic database-side update:

```sql
UPDATE accounts
SET balance = balance - 200
WHERE account_id = 101
  AND balance >= 200;
```

This avoids calculating the new balance from a value previously read by the application.

# 🗁 Write Skew

Write skew occurs when concurrent transactions read overlapping data and modify different rows, producing a combined state that violates a business rule.

Consider an on-call schedule.

The rule is:

**At least one doctor must remain on call.**

Initially:

| Doctor | On call |
| --- | --- |
| Alice | TRUE |
| Bob | TRUE |

Transaction A reads both records and decides to take Alice off call.

Transaction B reads both records and decides to take Bob off call.

The transactions update different rows:

```sql
-- Transaction A
UPDATE doctors
SET on_call = FALSE
WHERE doctor_id = 1;
```

```sql
-- Transaction B
UPDATE doctors
SET on_call = FALSE
WHERE doctor_id = 2;
```

Under an isolation model that permits this write skew, both transactions may commit.

The final state violates the rule because neither doctor is on call.

This anomaly demonstrates why protecting individual rows is not always sufficient to preserve rules involving multiple rows.

# 🗁 Read Skew

Read skew occurs when a transaction observes related values from different points in time.

For example, a banking system stores money in two accounts:

* Account A: $1,000
* Account B: $1,000

A transfer moves $300 from A to B.

The transaction updates both accounts.

If a reporting transaction reads Account A before the transfer and Account B after the transfer, it may observe:

```text
Account A: 1,000
Account B: 1,300

Total: 2,300
```

The actual combined balance is $2,000.

A consistent snapshot prevents this type of inconsistent observation.

# 🗁 Comparison of Concurrency Anomalies

| Anomaly | Description |
| --- | --- |
| Dirty read | Reading another transaction's uncommitted changes. |
| Non-repeatable read | Reading the same row twice and receiving different committed values. |
| Phantom read | Repeating a query and receiving a different matching row set. |
| Lost update | One transaction overwrites another transaction's update. |
| Write skew | Concurrent updates to different rows collectively violate a business rule. |
| Read skew | Related values are observed from inconsistent points in time. |

Not every database exposes every anomaly at every isolation level. Implementation details matter.

# 🗁 READ UNCOMMITTED

`READ UNCOMMITTED` is the weakest isolation level defined by the SQL standard.

It permits dirty reads according to the standard's model.

Example:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL READ UNCOMMITTED;

SELECT *
FROM accounts;

COMMIT;
```

Potential characteristics in database systems implementing the standard behavior:

* Dirty reads may occur.
* Non-repeatable reads may occur.
* Phantom reads may occur.
* Concurrent modifications may require coordination.
* The isolation guarantees are weaker than higher levels.

**PostgreSQL behavior**

PostgreSQL accepts the isolation-level name:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL READ UNCOMMITTED;
```

However, PostgreSQL treats it as `READ COMMITTED`.

Dirty reads are not allowed.

# 🗁 READ COMMITTED

`READ COMMITTED` ensures that a transaction only reads data committed before the snapshot used by each statement.

It is the default isolation level in PostgreSQL.

Example:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL READ COMMITTED;

SELECT balance
FROM accounts
WHERE account_id = 101;

COMMIT;
```

In PostgreSQL, each command within a `READ COMMITTED` transaction obtains a new snapshot.

This means that two consecutive `SELECT` statements can return different committed values if another transaction commits an update between them.

Characteristics:

* Dirty reads are prevented.
* Non-repeatable reads are possible.
* Phantom reads are possible.
* Write skew can be possible.
* Concurrent updates are coordinated through locking and MVCC.

# 🗁 READ COMMITTED Example

Open two PostgreSQL sessions.

**Session A**

```sql
BEGIN TRANSACTION
ISOLATION LEVEL READ COMMITTED;

SELECT balance
FROM accounts
WHERE account_id = 101;
```

Suppose the result is:

```text
balance
-------
1000
```

**Session B**

```sql
BEGIN;

UPDATE accounts
SET balance = 800
WHERE account_id = 101;

COMMIT;
```

Return to Session A:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;
```

The result can now be:

```text
balance
-------
800
```

Session A sees the newly committed value because its second statement receives a new snapshot.

Finish Session A:

```sql
COMMIT;
```

# 🗁 REPEATABLE READ

`REPEATABLE READ` provides a stable transaction snapshot in PostgreSQL.

A transaction continues to see a consistent snapshot of committed data established by its first non-transaction-control statement.

Example:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL REPEATABLE READ;

SELECT balance
FROM accounts
WHERE account_id = 101;

COMMIT;
```

Characteristics in PostgreSQL:

* Dirty reads are prevented.
* Non-repeatable reads are prevented.
* Ordinary phantom reads are prevented through snapshot visibility.
* Write skew can still occur.
* Conflicting concurrent updates can produce serialization-style errors.

PostgreSQL's `REPEATABLE READ` is stronger than the minimum behavior required by the SQL standard.

# 🗁 REPEATABLE READ Example

Open two PostgreSQL sessions.

**Session A**

```sql
BEGIN TRANSACTION
ISOLATION LEVEL REPEATABLE READ;

SELECT balance
FROM accounts
WHERE account_id = 101;
```

Suppose the result is:

```text
balance
-------
1000
```

**Session B**

```sql
BEGIN;

UPDATE accounts
SET balance = 800
WHERE account_id = 101;

COMMIT;
```

Return to Session A:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;
```

The result remains:

```text
balance
-------
1000
```

Session A continues to use its original transaction snapshot.

Finish Session A:

```sql
COMMIT;
```

If Session A attempts to update a row that was concurrently changed after its snapshot, PostgreSQL may abort the transaction with a serialization failure.

# 🗁 SERIALIZABLE

`SERIALIZABLE` is the strongest standard isolation level.

It ensures that successfully committed concurrent transactions produce results equivalent to some serial execution order.

A serial execution means that transactions behave as if they had run one after another, even though the database may execute them concurrently.

Example:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;

SELECT *
FROM accounts
WHERE account_id = 101;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 101;

COMMIT;
```

Characteristics:

* Dirty reads are prevented.
* Non-repeatable reads are prevented.
* Phantom reads are prevented.
* Serialization anomalies are prevented.
* Transactions may be aborted when concurrent operations cannot be safely serialized.

Applications must handle serialization failures and retry the entire transaction when appropriate.

# 🗁 SERIALIZABLE in PostgreSQL

PostgreSQL implements serializable isolation using Serializable Snapshot Isolation (SSI).

SSI monitors read-write dependencies between concurrent transactions.

When the database detects a dangerous dependency structure that could produce a non-serializable result, it aborts one of the transactions.

This allows PostgreSQL to preserve serializable behavior without requiring every transaction to execute strictly one at a time.

Example:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*)
FROM doctors
WHERE on_call = TRUE;

UPDATE doctors
SET on_call = FALSE
WHERE doctor_id = 1;

COMMIT;
```

If concurrent transactions create a serialization conflict, PostgreSQL may reject one transaction.

The application should catch the serialization error, typically SQLSTATE `40001`, and retry the entire transaction.

# 🗁 PostgreSQL Isolation-Level Comparison

The following table describes PostgreSQL's behavior.

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads | Serialization anomalies |
| --- | --- | --- | --- | --- |
| READ UNCOMMITTED | Not possible | Possible | Possible | Possible |
| READ COMMITTED | Not possible | Possible | Possible | Possible |
| REPEATABLE READ | Not possible | Not possible | Not possible in PostgreSQL's implementation | Possible |
| SERIALIZABLE | Not possible | Not possible | Not possible | Prevented |

The term *serialization anomaly* refers to behavior that cannot be explained by any serial ordering of the transactions.

# 🗁 Setting Isolation Levels in PostgreSQL

PostgreSQL allows an isolation level to be specified when beginning a transaction.

```sql
BEGIN TRANSACTION
ISOLATION LEVEL READ COMMITTED;
```

```sql
BEGIN TRANSACTION
ISOLATION LEVEL REPEATABLE READ;
```

```sql
BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;
```

The isolation level can also be changed for an existing transaction before its first query or data-modification statement:

```sql
BEGIN;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT *
FROM accounts;

COMMIT;
```

To inspect the current session's default:

```sql
SHOW transaction_isolation;
```

To set the default for the current session:

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION
ISOLATION LEVEL REPEATABLE READ;
```

To configure a database default:

```sql
ALTER DATABASE my_database
SET default_transaction_isolation = 'read committed';
```

A session-level setting and a database-level default are not the same as changing the isolation level of an already-running transaction.

# 🗁 Isolation Levels and MVCC

Multi-Version Concurrency Control (MVCC) is a database concurrency-control mechanism that allows transactions to work with different versions of rows.

PostgreSQL uses MVCC to reduce conflicts between readers and writers.

Instead of requiring every reader to wait for a writer, PostgreSQL can provide a snapshot containing the appropriate committed row versions.

For example:

```text
Transaction A:
    Reads account balance = 1,000

Transaction B:
    Updates account balance = 800
    COMMIT

Transaction A:
    Continues reading its snapshot
```

The value visible to Transaction A depends on its isolation level.

* Under `READ COMMITTED`, a later statement can see 800.
* Under `REPEATABLE READ`, the transaction continues to see its earlier snapshot value of 1,000.

MVCC does not eliminate all locking. PostgreSQL still uses locks to coordinate conflicting updates, schema changes, and other operations.

# 🗁 Isolation Levels and Locking

Isolation levels and locking are related but different concepts.

**Isolation level**

Defines the transaction's visibility and consistency guarantees.

**Locking**

Coordinates access to shared database resources and prevents conflicting operations.

For example:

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

`FOR UPDATE` locks the selected row against conflicting updates and row-locking operations until the transaction ends.

This can be useful for read-modify-write workflows that require explicit coordination.

A higher isolation level does not mean that applications never need to understand locks.

# 🗁 Isolation Levels and Application Design

The appropriate isolation level depends on the business requirements.

**READ COMMITTED**

Suitable for many general-purpose applications:

* Web applications.
* CRUD operations.
* Administrative dashboards.
* Ordinary order management.
* Most routine database operations.

**REPEATABLE READ**

Useful when a transaction needs a stable snapshot:

* Multi-query reports.
* Consistent calculations across several reads.
* Processing workflows that need stable transaction visibility.
* Operations where non-repeatable reads would cause problems.

**SERIALIZABLE**

Useful when complex concurrent operations must preserve invariants:

* Financial calculations.
* Resource allocation.
* Inventory coordination.
* Scheduling systems.
* Workflows involving cross-row business rules.

The strongest isolation level is not automatically the best choice for every query.

A system should choose isolation based on correctness requirements, measured contention, and retry behavior.

# 🗁 Handling Serialization Failures

Under PostgreSQL `SERIALIZABLE`, the database can abort a transaction when it detects a serialization conflict.

Example:

```text
Transaction A:
    BEGIN SERIALIZABLE
    Read shared data

Transaction B:
    BEGIN SERIALIZABLE
    Read shared data
    Modify records
    COMMIT

Transaction A:
    Modify records
    COMMIT

PostgreSQL:
    May abort Transaction A
    with SQLSTATE 40001
```

The application should retry the complete transaction rather than retrying only the final failed statement.

A simplified Node.js retry pattern using `pg`:

```javascript
async function runSerializableTransaction(
  pool,
  operation,
  maxRetries = 3
) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const client = await pool.connect();

    try {
      await client.query(
        "BEGIN ISOLATION LEVEL SERIALIZABLE"
      );

      const result = await operation(client);

      await client.query("COMMIT");

      return result;
    } catch (error) {
      try {
        await client.query("ROLLBACK");
      } catch {
        // The connection may already be unusable.
      }

      const isSerializationFailure =
        error.code === "40001";

      if (
        !isSerializationFailure ||
        attempt === maxRetries
      ) {
        throw error;
      }
    } finally {
      client.release();
    }
  }
}
```

This is a simplified example. Production implementations should also consider:

* Bounded exponential backoff with jitter.
* Connection health and disposal.
* Transaction duration.
* Idempotent business operations.
* External side effects.
* Logging and monitoring retry frequency.

External operations such as payment requests should not be repeated blindly inside a transaction retry loop.

# 🗁 Choosing the Right Isolation Level

Use the following decision process:

```text
Does the operation require a consistent
snapshot across multiple statements?
              |
       +------+------+
       |             |
      No            Yes
       |             |
       v             v
READ COMMITTED   Consider REPEATABLE READ
                     |
                     v
Does the operation enforce a complex
cross-row or cross-record invariant?
                     |
              +------+------+
              |             |
             No            Yes
              |             |
              v             v
        REPEATABLE READ  Consider SERIALIZABLE
                             |
                             v
                    Implement transaction retries
```

This is a starting point rather than a universal rule. Conditional updates, constraints, unique indexes, and explicit locks may provide simpler solutions for specific business operations.

# 🗁 Common Isolation-Level Mistakes

**Assuming READ COMMITTED provides a stable transaction snapshot**

In PostgreSQL, each statement receives a new snapshot under `READ COMMITTED`.

**Assuming REPEATABLE READ prevents every concurrency anomaly**

PostgreSQL's `REPEATABLE READ` prevents several common anomalies but still permits serialization anomalies such as write skew.

**Assuming SERIALIZABLE means transactions cannot run concurrently**

Serializable transactions can execute concurrently. PostgreSQL uses SSI to detect unsafe dependency patterns.

**Retrying only the failed statement**

A serialization failure requires retrying the complete transaction so that all reads and decisions are based on a new consistent attempt.

**Choosing SERIALIZABLE for every transaction**

Stronger isolation may increase transaction aborts and retry overhead. Select it when its guarantees are required.

**Ignoring conditional updates**

An atomic conditional update can often enforce a business rule more simply than reading a value into application memory and later writing a calculated result.

**Assuming MVCC removes all locks**

MVCC reduces reader-writer blocking, but conflicting writes and other operations still require locks.

**Assuming all databases implement isolation levels identically**

The SQL standard defines isolation behavior, but database engines can provide stronger guarantees or implement concurrency control differently.

# 🗁 Practical Exercises

**Exercise: Dirty Read**

Open two PostgreSQL sessions.

Start a transaction in Session A and update an account balance without committing.

Try to read the value from Session B.

Verify that PostgreSQL does not expose the uncommitted change.

**Exercise: Non-Repeatable Read**

Run a transaction using `READ COMMITTED`.

Read an account balance, update it from another session, commit the second session, and read again.

Observe the difference.

**Exercise: Repeatable Read**

Repeat the previous exercise using `REPEATABLE READ`.

Observe how the original transaction snapshot affects the second read.

**Exercise: Phantom Read**

Create a transaction that queries all orders above a particular amount.

Insert a matching order from another session and commit.

Compare the results under `READ COMMITTED` and `REPEATABLE READ`.

**Exercise: Write Skew**

Create a doctors table with two doctors initially marked as on call.

Run two concurrent transactions under `REPEATABLE READ`.

Have each transaction read the number of doctors on call and disable a different doctor.

Observe whether both transactions can commit.

Repeat under `SERIALIZABLE` and handle the serialization failure.

**Exercise: Serialization Retry**

Implement a Node.js transaction using the `pg` package.

Set its isolation level to `SERIALIZABLE`, detect SQLSTATE `40001`, and retry the entire transaction.

**Exercise: Isolation Selection**

Design an inventory reservation workflow.

Compare three approaches:

* Conditional updates.
* `SELECT FOR UPDATE`.
* `SERIALIZABLE` isolation.

Explain the correctness and performance tradeoffs of each approach.

# 🗁 Knowledge Check

1. What is a transaction isolation level?
2. What are the four standard SQL isolation levels?
3. What is a dirty read?
4. How does a non-repeatable read differ from a phantom read?
5. What is a lost update?
6. What is write skew?
7. What isolation level does PostgreSQL use by default?
8. How does PostgreSQL handle `READ UNCOMMITTED`?
9. How does PostgreSQL `REPEATABLE READ` differ from `READ COMMITTED`?
10. What is Serializable Snapshot Isolation?
11. Why can PostgreSQL abort a serializable transaction?
12. What does SQLSTATE `40001` indicate?
13. Why should an application retry the entire transaction?
14. How does MVCC support transaction isolation?
15. When should an application consider explicit row locking?

# 🗁 Key Takeaways

* Isolation levels define how concurrent transactions observe and modify database data.
* The SQL standard defines READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, and SERIALIZABLE.
* PostgreSQL uses READ COMMITTED by default.
* PostgreSQL does not permit dirty reads.
* PostgreSQL REPEATABLE READ provides a stable transaction snapshot and prevents ordinary phantom reads.
* REPEATABLE READ can still permit write skew and other serialization anomalies.
* SERIALIZABLE provides behavior equivalent to some serial execution order.
* PostgreSQL uses Serializable Snapshot Isolation to detect unsafe concurrent execution.
* Serialization failures require retrying the complete transaction.
* MVCC reduces unnecessary reader-writer blocking but does not eliminate locks.
* Conditional updates, constraints, and explicit row locking can enforce many business rules efficiently.
* The appropriate isolation level depends on correctness requirements and measured application workload.

# 🗁 Further Reading

* [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Documentation — SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
* [PostgreSQL Documentation — MVCC Introduction](https://www.postgresql.org/docs/current/mvcc-intro.html)
* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Documentation — Transaction Processing](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Documentation — Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
