# Database Transactions

A database transaction is a logical unit of work consisting of one or more database operations that are treated as a single operation.

A transaction ensures that related database changes are completed successfully together or rolled back when an operation fails.

Transactions are essential when multiple operations must maintain data consistency.

For example, consider transferring money between two bank accounts.

If account A transfers $100 to account B, the application must:

* Subtract $100 from account A.
* Add $100 to account B.

Both operations must succeed together.

If the first operation succeeds but the second fails, the database would contain an incorrect financial state.

A transaction prevents this partial update.

# 🗁 Why Transactions Are Important

Transactions help backend applications maintain reliable data.

They provide several important capabilities:

* **Atomicity:** Related operations succeed or fail as a unit.
* **Consistency:** Database constraints and application invariants remain satisfied.
* **Isolation:** Concurrent transactions are controlled to prevent unwanted interference.
* **Durability:** Committed changes survive failures according to the database's durability guarantees and configuration.

These properties are commonly known as ACID.

Transactions are especially important for:

* Banking systems.
* Payment processing.
* Order management.
* Inventory management.
* Account transfers.
* Reservation systems.
* Financial records.
* Multi-table updates.

# 🗁 ACID Properties

ACID describes four important properties of reliable database transactions.

# 🗁 Atomicity

Atomicity means that all operations inside a transaction are treated as one logical unit.

Either all operations succeed, or the transaction is rolled back.

Example:

```text
Transfer $100 from Account A to Account B

Operation 1:
Subtract $100 from Account A

Operation 2:
Add $100 to Account B

If both succeed:
    COMMIT

If either fails:
    ROLLBACK
```

Without atomicity, one account could lose money without the other account receiving it.

# 🗁 Consistency

Consistency means a transaction must preserve the database's defined integrity constraints and application invariants.

For example, suppose an account balance must never become negative.

A database constraint can enforce this:

```sql
CREATE TABLE accounts (
    id BIGSERIAL PRIMARY KEY,
    balance NUMERIC(12, 2) NOT NULL,
    CHECK (balance >= 0)
);
```

A transaction that violates the constraint will fail.

Consistency depends on correctly designed constraints, transaction logic, and application rules. A database cannot automatically enforce every business invariant unless that invariant is represented through suitable database mechanisms.

# 🗁 Isolation

Isolation controls how concurrent transactions interact with one another.

Suppose two transactions attempt to modify the same account simultaneously.

Without appropriate concurrency control, one operation could overwrite another operation's changes.

Isolation mechanisms help prevent unwanted interference.

Databases provide different isolation levels that determine which concurrent behaviors are allowed.

# 🗁 Durability

Durability means that once a transaction is committed, its changes are preserved according to the database's durability guarantees.

For example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

After a successful commit, the database is responsible for preserving the committed change.

Durability depends on database configuration and infrastructure, including write-ahead logging, storage reliability, replication, and recovery mechanisms.

# 🗁 Transaction Lifecycle

A typical transaction follows this lifecycle:

```text
Transaction Begins
        |
        v
Execute Database Operations
        |
        v
Check Constraints and Results
        |
        v
     All Valid?
       /   \
     Yes    No
      |      |
      v      v
   COMMIT  ROLLBACK
      |      |
      v      v
  Changes  Changes
  Persist  Reverted
```

Common transaction commands include:

| Command | Purpose |
| --- | --- |
| `BEGIN` | Starts a transaction |
| `COMMIT` | Makes transaction changes permanent |
| `ROLLBACK` | Cancels uncommitted changes |
| `SAVEPOINT` | Creates a point for partial rollback |
| `ROLLBACK TO SAVEPOINT` | Reverts to a savepoint |
| `RELEASE SAVEPOINT` | Removes a savepoint |

Exact syntax and behavior can vary between database systems.

# 🗁 Starting a Transaction in PostgreSQL

PostgreSQL supports explicit transaction control using SQL commands.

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

The transaction contains two update operations.

If both execute successfully, `COMMIT` makes the changes permanent.

If an operation fails, the application should issue `ROLLBACK` instead.

# 🗁 Rolling Back a Transaction

A rollback cancels changes made by an uncommitted transaction.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

ROLLBACK;
```

The account balance remains unchanged because the update was not committed.

Rollback is useful when:

* A database operation fails.
* A constraint is violated.
* A business condition is not satisfied.
* An application detects an invalid intermediate result.
* A transaction cannot safely continue.

A rollback cannot generally undo changes that were already committed.

# 🗁 Transactions with Node.js and PostgreSQL

The `pg` package provides transaction support through a dedicated database client.

Create a transaction:

```typescript
import { pool } from "./database.js";

async function transferMoney(
  fromAccountId: number,
  toAccountId: number,
  amount: number
) {
  const client = await pool.connect();

  try {
    await client.query("BEGIN");

    await client.query(
      `
        UPDATE accounts
        SET balance = balance - $1
        WHERE id = $2
          AND balance >= $1
      `,
      [amount, fromAccountId]
    );

    await client.query(
      `
        UPDATE accounts
        SET balance = balance + $1
        WHERE id = $2
      `,
      [amount, toAccountId]
    );

    await client.query("COMMIT");
  } catch (error) {
    await client.query("ROLLBACK");

    throw error;
  } finally {
    client.release();
  }
}
```

This illustrates the transaction structure, but production code must also verify that:

* The amount is positive.
* Both accounts exist.
* The source account has sufficient funds.
* The destination account is valid.
* Both update operations affect the expected number of rows.

The source and destination accounts should also be locked or updated using a concurrency-safe strategy.

A robust implementation should preserve the original error if rollback fails and discard a connection that is no longer safe to reuse.

# 🗁 A Safer Account Transfer Pattern

A better transfer implementation validates the input and locks the affected account rows.

Example for PostgreSQL:

```typescript
import { pool } from "./database.js";

async function transferMoney(
  fromId: number,
  toId: number,
  amount: number
) {
  if (
    !Number.isFinite(amount) ||
    amount <= 0 ||
    fromId === toId
  ) {
    throw new Error("Invalid transfer");
  }

  const client = await pool.connect();

  let discardClient = false;

  try {
    await client.query("BEGIN");

    const result = await client.query(
      `
        SELECT id, balance
        FROM accounts
        WHERE id = ANY($1::bigint[])
        ORDER BY id
        FOR UPDATE
      `,
      [[fromId, toId]]
    );

    if (result.rowCount !== 2) {
      throw new Error("Account not found");
    }

    const accounts = new Map(
      result.rows.map((account) => [
        String(account.id),
        account,
      ])
    );

    const source = accounts.get(String(fromId));

    if (Number(source.balance) < amount) {
      throw new Error("Insufficient balance");
    }

    await client.query(
      `
        UPDATE accounts
        SET balance = balance - $1
        WHERE id = $2
      `,
      [amount, fromId]
    );

    await client.query(
      `
        UPDATE accounts
        SET balance = balance + $1
        WHERE id = $2
      `,
      [amount, toId]
    );

    await client.query("COMMIT");
  } catch (error) {
    try {
      await client.query("ROLLBACK");
    } catch {
      discardClient = true;
    }

    throw error;
  } finally {
    client.release(discardClient);
  }
}
```

The example uses row-level locks and a consistent lock ordering to reduce the risk of conflicting transfers and deadlocks.

For financial applications, additional requirements include currency precision, ledger records, transaction references, idempotency, audit trails, and reconciliation.

PostgreSQL `NUMERIC` values are commonly returned as strings by `pg`. Production financial calculations should use decimal-safe arithmetic rather than relying on JavaScript floating-point numbers.

# 🗁 Transactions and Connection Pooling

A transaction must use the same database connection from beginning to end.

This is important because transaction state is maintained by the database connection.

Incorrect approach:

```typescript
await pool.query("BEGIN");

await pool.query(
  "UPDATE accounts SET balance = balance - 100 WHERE id = 1"
);

await pool.query(
  "UPDATE accounts SET balance = balance + 100 WHERE id = 2"
);

await pool.query("COMMIT");
```

Each `pool.query()` can acquire a different connection.

Consequently, these operations are not guaranteed to belong to the same transaction.

Correct approach:

```typescript
const client = await pool.connect();

try {
  await client.query("BEGIN");

  await client.query(
    "UPDATE accounts SET balance = balance - 100 WHERE id = 1"
  );

  await client.query(
    "UPDATE accounts SET balance = balance + 100 WHERE id = 2"
  );

  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
```

Use one acquired client for all statements in a transaction.

# 🗁 Isolation Levels

Transaction isolation levels define how much one transaction is isolated from concurrent transactions.

SQL defines four commonly discussed isolation levels:

* Read Uncommitted.
* Read Committed.
* Repeatable Read.
* Serializable.

Database implementations can differ in their exact behavior.

PostgreSQL supports Read Committed, Repeatable Read, and Serializable. Its Read Uncommitted level behaves like Read Committed.

# 🗁 Read Uncommitted

Read Uncommitted is the weakest standard isolation level.

It theoretically allows a transaction to read changes made by another transaction before those changes are committed.

This is known as a dirty read.

Example:

```text
Transaction A:
    UPDATE account balance to 500

Transaction B:
    READ account balance

Transaction A:
    ROLLBACK
```

Transaction B may have observed a value that never became permanent.

PostgreSQL does not allow dirty reads, even when Read Uncommitted is requested.

# 🗁 Read Committed

Read Committed ensures that a transaction reads only committed data.

It is PostgreSQL's default isolation level.

However, repeated queries within the same transaction can return different results if another transaction commits changes between them.

Example:

```text
Transaction A:
    READ balance = 1000

Transaction B:
    UPDATE balance = 800
    COMMIT

Transaction A:
    READ balance = 800
```

The two reads can return different committed values.

This behavior is called a non-repeatable read.

# 🗁 Repeatable Read

Repeatable Read provides a stable snapshot for the transaction.

In PostgreSQL, the transaction generally sees data as it existed when the transaction's first relevant statement established its snapshot.

Example:

```text
Transaction A:
    READ balance = 1000

Transaction B:
    UPDATE balance = 800
    COMMIT

Transaction A:
    READ balance = 1000
```

Transaction A continues seeing its original snapshot.

PostgreSQL's Repeatable Read implementation also prevents phantom reads, which is stronger than the minimum behavior required by the SQL standard.

However, serialization anomalies can still occur under certain concurrent write patterns.

# 🗁 Serializable

Serializable provides the strongest standard isolation level.

It ensures that successfully committed concurrent transactions behave as if they had executed in some serial order.

This helps protect complex business operations from subtle concurrency anomalies.

However, Serializable transactions can fail with serialization errors when the database detects conflicting execution patterns.

Applications must be prepared to retry the entire transaction when a retry is safe.

Example:

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT balance
FROM accounts
WHERE id = 1;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Serializable isolation can increase transaction retries and reduce concurrency for some workloads.

Use it when the correctness requirements justify its additional cost.

# 🗁 Isolation Level Comparison

| Isolation Level | Dirty Reads | Non-repeatable Reads | Phantom Reads |
| --- | --- | --- | --- |
| Read Uncommitted | Possible by standard | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible by standard |
| Serializable | Prevented | Prevented | Prevented |

This table describes the SQL standard's minimum guarantees. Individual databases may provide stronger behavior at a given level. PostgreSQL's Repeatable Read, for example, also prevents phantom reads.

# 🗁 Common Concurrency Problems

Concurrent transactions can create different types of anomalies.

Understanding these problems helps developers choose appropriate isolation and locking strategies.

# 🗁 Dirty Read

A dirty read occurs when a transaction reads data modified by another transaction that has not yet committed.

Example:

```text
Transaction A:
    UPDATE balance = 500

Transaction B:
    READ balance = 500

Transaction A:
    ROLLBACK
```

Transaction B read a value that was later reverted.

This behavior is prevented by PostgreSQL's supported isolation levels.

# 🗁 Non-Repeatable Read

A non-repeatable read occurs when the same row is read twice within a transaction and returns different committed values.

Example:

```text
Transaction A:
    READ balance = 1000

Transaction B:
    UPDATE balance = 800
    COMMIT

Transaction A:
    READ balance = 800
```

This can occur under Read Committed.

# 🗁 Phantom Read

A phantom read occurs when repeating a query returns a different set of rows because another transaction inserted, deleted, or modified records matching the query condition.

Example:

```text
Transaction A:
    SELECT * FROM products
    WHERE price > 100;

Transaction B:
    INSERT product with price = 150;
    COMMIT;

Transaction A:
    SELECT * FROM products
    WHERE price > 100;
```

The second query may return an additional row under isolation levels that permit phantom reads.

# 🗁 Lost Update

A lost update occurs when concurrent transactions overwrite each other's changes.

Example:

```text
Initial Balance: 1000

Transaction A:
    Read balance = 1000

Transaction B:
    Read balance = 1000

Transaction A:
    Write balance = 900

Transaction B:
    Write balance = 800
```

The final balance is 800, even though both transactions intended to subtract an amount.

A safer approach is to perform the modification directly in SQL:

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

For more complex operations, use appropriate locking, optimistic concurrency control, or stronger isolation.

# 🗁 Row-Level Locking

Row-level locking prevents conflicting transactions from modifying selected rows simultaneously.

PostgreSQL provides `SELECT ... FOR UPDATE`.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

The selected row is locked for conflicting operations until the transaction completes.

Common locking options include:

| Locking Clause | Purpose |
| --- | --- |
| `FOR UPDATE` | Locks selected rows against conflicting updates and locking operations |
| `FOR NO KEY UPDATE` | Acquires a weaker row-level update lock |
| `FOR SHARE` | Acquires a shared row-level lock |
| `FOR KEY SHARE` | Protects key-related row operations |

Locks should be held for as little time as practical.

# 🗁 Optimistic Concurrency Control

Optimistic concurrency control allows operations to proceed without holding long-lived locks.

Before updating a record, the application checks whether the record has changed since it was read.

A common implementation uses a version column.

Example table:

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    stock INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1
);
```

Update using the expected version:

```sql
UPDATE products
SET stock = stock - 1,
    version = version + 1
WHERE id = 1
  AND version = 3;
```

If the update affects zero rows, the record may have changed since it was read.

The application can reject the operation or reload the latest data.

Optimistic concurrency control is useful when conflicts are relatively uncommon.

# 🗁 Pessimistic Concurrency Control

Pessimistic concurrency control assumes conflicts are possible and acquires locks before modifying important records.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE id = 1
FOR UPDATE;

UPDATE products
SET stock = stock - 1
WHERE id = 1;

COMMIT;
```

This prevents conflicting transactions from modifying the locked row concurrently.

Pessimistic locking is useful when:

* Conflicts are frequent.
* Operations require strict coordination.
* Inventory or account records must be protected.
* The cost of retrying failed operations is high.

It can also reduce throughput when transactions hold locks for too long.

# 🗁 Deadlocks

A deadlock occurs when two or more transactions wait for locks held by each other.

Example:

```text
Transaction A:
    Locks Account 1
    Waits for Account 2

Transaction B:
    Locks Account 2
    Waits for Account 1
```

Neither transaction can proceed.

Database systems detect deadlocks and abort one of the transactions to break the cycle.

A common prevention strategy is acquiring locks in a consistent order.

For example:

```sql
SELECT *
FROM accounts
WHERE id IN (1, 2)
ORDER BY id
FOR UPDATE;
```

Other strategies include:

* Keeping transactions short.
* Accessing records in a consistent order.
* Avoiding unnecessary locks.
* Monitoring deadlock events.
* Retrying transactions safely when appropriate.

# 🗁 Savepoints

A savepoint allows an application to roll back part of a transaction without canceling the entire transaction.

Example:

```sql
BEGIN;

INSERT INTO orders (customer_id)
VALUES (1);

SAVEPOINT before_items;

INSERT INTO order_items (order_id, product_id)
VALUES (1, 100);

ROLLBACK TO SAVEPOINT before_items;

COMMIT;
```

The order insertion remains part of the transaction, while changes made after the savepoint are reverted.

Savepoints are useful when a transaction contains operations that can fail independently.

However, they should not replace clear transaction design.

# 🗁 Nested Transactions

Many applications need operations that appear to be nested transactions.

For example:

```text
Create Order
    |
    +── Create Order Items
    |
    +── Update Inventory
    |
    +── Create Payment Record
```

Most relational databases do not support arbitrary independent nested transactions on the same connection.

Savepoints can provide partial rollback behavior within an outer transaction.

Example:

```sql
BEGIN;

INSERT INTO orders (customer_id)
VALUES (1);

SAVEPOINT order_items;

INSERT INTO order_items (order_id, product_id)
VALUES (1, 100);

RELEASE SAVEPOINT order_items;

COMMIT;
```

The outer transaction controls the final commit or rollback.

# 🗁 Transaction Boundaries in Backend Architecture

A transaction boundary defines which database operations must succeed or fail together.

Consider an order creation operation:

```text
Create Order
     |
     v
BEGIN TRANSACTION
     |
     +── Insert Order
     |
     +── Insert Order Items
     |
     +── Update Inventory
     |
     +── Insert Payment Record
     |
     v
COMMIT
```

The application should determine transaction boundaries based on business invariants.

For example, creating an order and reserving inventory may need to happen atomically.

However, an external payment provider cannot normally participate in the same local database transaction.

That requires a distributed workflow or a pattern such as a saga.

# 🗁 Transactions and External Services

Database transactions only control operations managed by the participating database transaction.

They cannot automatically roll back:

* An email already sent.
* A payment processed by an external provider.
* A message published to an unrelated broker.
* An HTTP request sent to another service.

Consider:

```text
BEGIN DATABASE TRANSACTION

Insert Order

Call External Payment API

Update Order

COMMIT
```

If the payment succeeds but the database transaction fails, the external payment cannot be undone by the database rollback.

Holding a database transaction open while waiting for a slow external service can also cause lock contention and connection exhaustion.

Better architectural approaches include:

* Transactional outbox.
* Saga pattern.
* Idempotent external operations.
* Compensating actions.
* Asynchronous workflow orchestration.

These patterns are especially important in distributed systems.

# 🗁 Transactional Outbox Pattern

The transactional outbox pattern ensures that a database update and the recording of an event happen in the same local transaction.

Example:

```sql
BEGIN;

INSERT INTO orders (customer_id, status)
VALUES (1, 'created');

INSERT INTO outbox_events (
    event_type,
    payload
)
VALUES (
    'order.created',
    '{"orderId": 123}'
);

COMMIT;
```

A separate worker reads unpublished outbox events and sends them to a message broker.

This avoids the failure window where a database transaction commits but publishing the corresponding event fails.

The worker must handle duplicate delivery, retries, and marking events as published reliably.

# 🗁 Transaction Retry Strategies

Some transaction failures are temporary and can be retried.

Examples include:

* Serialization failures.
* Deadlocks.
* Certain transient connection failures.

A retry strategy should:

* Identify retryable database errors.
* Retry the entire transaction.
* Use bounded attempts.
* Apply exponential backoff with jitter where appropriate.
* Preserve idempotency.
* Avoid retrying permanent failures.

Example:

```typescript
async function withRetry<T>(
  operation: () => Promise<T>,
  maxAttempts = 3
): Promise<T> {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (
        attempt === maxAttempts ||
        !isRetryableTransactionError(error)
      ) {
        throw error;
      }

      const delay =
        100 * 2 ** (attempt - 1) +
        Math.random() * 100;

      await new Promise((resolve) =>
        setTimeout(resolve, delay)
      );
    }
  }

  throw new Error("Transaction retry failed");
}
```

`isRetryableTransactionError` should identify only errors that the application intentionally supports retrying.

Do not automatically retry an operation when its outcome is uncertain, such as when a connection is lost after the server may already have committed the transaction. Use idempotency keys or transaction-status reconciliation for those cases.

# 🗁 Transaction Performance

Transactions introduce coordination and locking overhead.

Poorly designed transactions can reduce database throughput.

Important practices include:

* Keep transactions short.
* Avoid unnecessary database operations.
* Avoid external network requests inside transactions.
* Acquire locks in consistent order.
* Select an appropriate isolation level.
* Avoid excessive serialization.
* Use indexes that support transactional queries.
* Monitor lock waits and transaction duration.
* Release connections promptly.

Long-running transactions can also prevent database cleanup processes from removing obsolete row versions in systems such as PostgreSQL.

# 🗁 Testing Database Transactions

Transaction tests should verify both successful and failed execution paths.

Important test scenarios include:

* All operations commit successfully.
* A failure causes rollback.
* Constraints are enforced.
* Concurrent updates do not lose data.
* Deadlocks are handled appropriately.
* Serialization failures trigger safe retries.
* Connections are released after completion.
* Savepoints behave as expected.

Example:

```typescript
it("rolls back a failed transfer", async () => {
  const before = await getAccountBalance(1);

  await expect(
    transferMoney(1, 9999, 100)
  ).rejects.toThrow();

  const after = await getAccountBalance(1);

  expect(after).toBe(before);
});
```

Use an isolated test database and verify the actual database state rather than relying only on mocked repository calls.

# 🗁 Common Transaction Mistakes

* Updating related records without a transaction.
* Using different connections for statements in one transaction.
* Forgetting to commit or roll back.
* Failing to release acquired connections.
* Holding transactions open during external API calls.
* Using unnecessarily strong isolation levels.
* Ignoring deadlocks.
* Retrying every database error.
* Assuming rollback can undo external side effects.
* Performing too many unrelated operations in one transaction.
* Ignoring concurrency problems in inventory and payment workflows.
* Using floating-point arithmetic for financial values.

# 🗁 Best Practices

* Understand ACID properties.
* Define transaction boundaries around business invariants.
* Use the same database connection throughout a transaction.
* Always commit or roll back explicitly.
* Release connections reliably.
* Choose isolation levels according to correctness requirements.
* Use row-level locking when appropriate.
* Use optimistic concurrency for suitable workloads.
* Keep transactions short.
* Acquire locks in a consistent order.
* Handle deadlocks and serialization failures.
* Retry only known transient failures.
* Use idempotency for operations with uncertain outcomes.
* Use outbox or saga patterns for distributed workflows.
* Test successful and failed transaction paths.

# 🗁 Key Takeaways

* A transaction groups related database operations into one logical unit.
* ACID describes atomicity, consistency, isolation, and durability.
* `BEGIN`, `COMMIT`, and `ROLLBACK` control transaction execution.
* All statements in a transaction must use the same database connection.
* Isolation levels determine how concurrent transactions interact.
* Row-level locking and optimistic concurrency control help protect shared data.
* Deadlocks occur when transactions wait on conflicting locks.
* Savepoints support partial rollback.
* Database transactions cannot automatically undo external side effects.
* Distributed workflows require patterns such as transactional outbox and sagas.
* Safe transaction retries must account for idempotency and uncertain outcomes.

# 🗁 Practical Exercises

* Create two bank accounts in PostgreSQL.
* Implement a money transfer using a transaction.
* Verify that a failed transfer rolls back both updates.
* Implement transaction handling with Node.js and `pg`.
* Demonstrate why multiple `pool.query()` calls do not guarantee one transaction.
* Compare Read Committed and Repeatable Read.
* Create two concurrent transactions that demonstrate a lost update.
* Prevent conflicting updates with `SELECT FOR UPDATE`.
* Implement optimistic concurrency with a version column.
* Reproduce a deadlock using two database sessions.
* Prevent the deadlock through consistent lock ordering.
* Experiment with savepoints.
* Implement bounded retries for serialization failures.
* Build an order workflow using a transactional outbox.
* Write integration tests for transaction rollback and concurrency.

# 🗁 Further Reading

* [PostgreSQL Transaction Documentation](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
* [PostgreSQL Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
* [node-postgres Transactions](https://node-postgres.com/features/transactions)
* [Martin Fowler — Patterns for Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/)
