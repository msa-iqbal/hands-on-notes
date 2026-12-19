# ACID Properties in Database Transactions

ACID is a set of four fundamental properties that help database transactions execute reliably and preserve data integrity.

The acronym represents:

* **Atomicity** — A transaction completes entirely or has no effect.
* **Consistency** — A transaction preserves defined database rules and constraints.
* **Isolation** — Concurrent transactions do not interfere in ways that violate the database's isolation guarantees.
* **Durability** — Once a transaction is committed successfully, its changes survive failures according to the database's durability guarantees.

Together, these properties provide the foundation for reliable operations in relational database systems such as PostgreSQL, MySQL, SQL Server, and Oracle.

# 🗁 Why ACID Properties Matter

Consider a banking application that transfers $500 from one account to another.

The operation involves two updates:

1. Subtract $500 from the sender's account.
2. Add $500 to the receiver's account.

Both operations must succeed together.

If the sender's balance is reduced but the receiver's balance is not increased, the database contains an incorrect financial state.

ACID properties address these problems:

| Property | Banking transfer requirement |
| --- | --- |
| Atomicity | Both account updates succeed or neither takes effect. |
| Consistency | Account balances and business constraints remain valid. |
| Isolation | Concurrent transfers do not produce incorrect results. |
| Durability | A committed transfer survives a database crash or restart within the system's durability guarantees. |

# 🗁 Atomicity

Atomicity means that a transaction is treated as one indivisible unit of work.

A transaction either completes successfully or is rolled back so that its changes do not remain committed.

The principle is commonly summarized as:

**All or nothing.**

Consider this transaction:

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

If both updates succeed and the transaction commits, both balance changes become permanent.

If an error occurs before the commit, the application can roll back the transaction:

```sql
ROLLBACK;
```

The database then discards the transaction's uncommitted changes.

**Important:** Atomicity does not automatically guarantee that the intended business operation is correct. The application must still validate that the sender exists, has sufficient funds, and that the receiver is valid.

# 🗁 Atomicity with Failure Scenarios

Consider the following execution:

```text
BEGIN
   |
   v
Subtract $500 from Account A
   |
   v
Add $500 to Account B
   |
   v
Database error occurs
   |
   v
ROLLBACK
   |
   v
Both changes are discarded
```

Without transactional atomicity, the first update might remain even when the second update fails.

With atomicity, the database protects the transaction's changes from being partially committed.

# 🗁 Atomicity Example in PostgreSQL

The following example demonstrates a transfer with basic validation:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101
  AND balance >= 500
RETURNING account_id, balance;
```

The application must inspect the returned rows.

If no row is returned, the account does not exist or does not have sufficient funds. The application should roll back.

If the debit succeeds, perform the credit:

```sql
UPDATE accounts
SET balance = balance + 500
WHERE account_id = 202
RETURNING account_id, balance;
```

The application must also verify that the receiver update affected exactly one row.

If either operation fails its validation, execute:

```sql
ROLLBACK;
```

Otherwise:

```sql
COMMIT;
```

The application should keep all operations on the same database connection until the transaction finishes.

# 🗁 Consistency

Consistency means that a transaction moves the database from one valid state to another valid state.

A valid state is determined by database constraints, relationships, data types, and business rules enforced by the application or database.

For example, an account balance might be required to remain non-negative.

This rule can be enforced using a CHECK constraint:

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    account_name VARCHAR(100) NOT NULL,
    balance NUMERIC(12, 2) NOT NULL
        CHECK (balance >= 0)
);
```

Now the database rejects an operation that attempts to create a negative balance.

```sql
UPDATE accounts
SET balance = -100
WHERE account_id = 101;
```

The statement fails because it violates the CHECK constraint.

# 🗁 Consistency Rules

Consistency can be maintained through several mechanisms:

**Primary key constraints**

Ensure that each row has a unique identifier.

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    email VARCHAR(255) NOT NULL
);
```

**Unique constraints**

Prevent duplicate values where uniqueness is required.

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_unique UNIQUE (email);
```

**Foreign key constraints**

Maintain referential integrity between related tables.

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id)
        REFERENCES users(user_id)
);
```

**Check constraints**

Enforce conditions on stored values.

```sql
CREATE TABLE products (
    product_id BIGINT PRIMARY KEY,
    price NUMERIC(10, 2)
        CHECK (price >= 0)
);
```

**Application-level business rules**

Some rules require application logic or more sophisticated database mechanisms.

Examples include:

* A customer cannot exceed an approved credit limit.
* An order cannot be shipped before payment is confirmed.
* A user cannot purchase more inventory than is available.
* A transaction must follow a particular business workflow.

# 🗁 Consistency Does Not Mean Every Rule Is Automatic

A database transaction does not automatically understand every business requirement.

For example, the database may allow an order to be created without a payment record if the schema does not explicitly prevent it.

The application and database schema must work together to enforce the required rules.

Consistency also does not mean that every transaction must produce the same data. It means that the resulting database state must satisfy the applicable integrity rules.

# 🗁 Isolation

Isolation controls how concurrent transactions interact with one another.

Modern database systems allow multiple transactions to execute at the same time. Without appropriate isolation, concurrent operations can produce unexpected results.

Consider two transactions accessing the same account:

```text
Initial balance: $1,000

Transaction A reads balance: $1,000
Transaction B reads balance: $1,000

Transaction A withdraws $200
Transaction B withdraws $300

Transaction A writes: $800
Transaction B writes: $700
```

The final balance may become $700 instead of the expected $500.

This is an example of a lost update caused by concurrent read-modify-write operations without adequate coordination.

Isolation mechanisms help prevent or control such anomalies.

# 🗁 Common Concurrency Problems

**Dirty Read**

A transaction reads data written by another transaction that has not committed.

Example:

```text
Transaction A:
    UPDATE accounts
    SET balance = 500
    WHERE account_id = 101;

Transaction B:
    Reads balance = 500

Transaction A:
    ROLLBACK;
```

Transaction B has read a value that was never committed.

PostgreSQL does not allow dirty reads. Its `READ UNCOMMITTED` isolation level behaves like `READ COMMITTED`.

**Non-Repeatable Read**

A transaction reads the same row twice and gets different values because another transaction committed an update between the reads.

```text
Transaction A:
    Reads balance = 1,000

Transaction B:
    Updates balance to 800
    COMMIT

Transaction A:
    Reads balance = 800
```

**Phantom Read**

A transaction executes the same query twice and finds a different set of rows because another transaction inserted, deleted, or modified rows matching the query condition.

```sql
SELECT *
FROM orders
WHERE total_amount > 1000;
```

Another transaction inserts an order matching this condition and commits.

A subsequent execution may return an additional row, depending on the isolation level.

**Lost Update**

Two transactions update the same data based on an earlier value, causing one update to overwrite the other's result.

**Write Skew**

Two transactions read overlapping data and make separate updates that are individually valid but collectively violate a business rule.

For example, two doctors are on call. A rule requires at least one doctor to remain on call.

Two concurrent transactions each observe that both doctors are available and independently disable a different doctor. Both transactions may commit under snapshot-based isolation unless the application uses stronger coordination.

# 🗁 Isolation Levels

Database systems provide isolation levels that define which concurrency anomalies are permitted.

The standard SQL isolation levels are:

| Isolation level | General behavior |
| --- | --- |
| READ UNCOMMITTED | Allows the weakest isolation; dirty reads are permitted by the standard. |
| READ COMMITTED | Reads only committed data; repeated reads may return different values. |
| REPEATABLE READ | Provides a stable view of data for a transaction, subject to database-specific behavior. |
| SERIALIZABLE | Provides behavior equivalent to some serial execution order of concurrent transactions. |

Database implementations can differ in their exact behavior.

PostgreSQL provides:

* `READ COMMITTED`
* `REPEATABLE READ`
* `SERIALIZABLE`

PostgreSQL does not implement dirty reads, so `READ UNCOMMITTED` behaves like `READ COMMITTED`.

Example:

```sql
BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;

SELECT *
FROM accounts
WHERE account_id = 101;

COMMIT;
```

Serializable transactions can fail with serialization errors when concurrent execution cannot be safely serialized. Applications must be prepared to retry the entire transaction.

# 🗁 Isolation and Concurrency Control

Database systems use different mechanisms to provide isolation.

**Locks**

Locks coordinate access to database resources.

Examples include:

* Shared locks
* Exclusive locks
* Row-level locks
* Table-level locks
* Advisory locks

PostgreSQL example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 200
WHERE account_id = 101;

COMMIT;
```

`FOR UPDATE` obtains row-level locks that prevent conflicting updates or row-locking operations until the transaction finishes.

**Multi-Version Concurrency Control (MVCC)**

MVCC allows transactions to work with different versions of rows.

Instead of requiring every reader to wait for every writer, the database can provide a consistent snapshot of committed data.

PostgreSQL uses MVCC extensively.

**Optimistic Concurrency Control**

Applications can use version columns or conditional updates to detect conflicting modifications.

Example:

```sql
UPDATE products
SET
    price = 150,
    version = version + 1
WHERE product_id = 10
  AND version = 3;
```

If no row is updated, another transaction may have changed the product since it was read.

The application can reload the record and decide whether to retry.

# 🗁 Durability

Durability means that once a transaction has been successfully committed, its changes are preserved even if the database experiences a failure.

For example:

```sql
BEGIN;

INSERT INTO orders (
    order_id,
    user_id,
    total_amount
)
VALUES (
    1001,
    50,
    250.00
);

COMMIT;
```

After a successful commit, the database acknowledges that the transaction has committed according to its configured durability guarantees.

If the database server restarts unexpectedly, the committed order should remain available after recovery.

# 🗁 How Databases Provide Durability

Database systems commonly use several mechanisms.

**Write-Ahead Logging (WAL)**

Write-ahead logging records changes in a log before the corresponding modified data pages must be written to their final database locations.

In PostgreSQL, WAL supports crash recovery and replication.

The database can replay appropriate WAL records during recovery to restore committed changes.

**Transaction Logs**

Transaction logs record database changes and transaction-related information.

They support recovery after unexpected failures.

**Data Files**

Database data files contain the persisted table and index structures.

Changes to data files may be written later than the commit acknowledgment because the database can recover committed changes from its log.

**Storage Synchronization**

The database uses synchronization operations to request that required log data be persisted to durable storage.

The actual guarantees depend on database configuration, operating system behavior, storage hardware, and the reliability of the storage stack.

# 🗁 Durability in PostgreSQL

PostgreSQL uses Write-Ahead Logging.

A simplified transaction lifecycle looks like this:

```text
Transaction modifies data
          |
          v
WAL records are generated
          |
          v
COMMIT requested
          |
          v
Required WAL is flushed
according to configuration
          |
          v
COMMIT acknowledged
          |
          v
Transaction is durable
under configured guarantees
```

PostgreSQL's `synchronous_commit` setting influences when a transaction is acknowledged relative to WAL synchronization and, when configured, synchronous replication.

For example:

```sql
SHOW synchronous_commit;
```

With the usual `on` setting, PostgreSQL waits for the local WAL flush before acknowledging a successful commit.

Setting `synchronous_commit = off` can improve throughput but may allow recently acknowledged transactions to be lost after a database crash.

It does not create database corruption; it changes the durability timing guarantee.

# 🗁 Durability Is Not the Same as Backup

Durability protects committed changes against failures within the database's recovery mechanisms.

Backups protect against broader recovery scenarios, including:

* Accidental deletion.
* Data corruption.
* Hardware loss.
* Ransomware or destructive operations.
* Infrastructure failures.
* Disaster recovery requirements.

Replication can improve availability, but it is not a replacement for backups. An accidental deletion may also be replicated to other database servers.

A reliable database environment needs an appropriate combination of WAL, backups, replication, monitoring, and tested recovery procedures.

# 🗁 Complete ACID Example

Consider an online shopping application.

A customer places an order for two products.

The operation requires:

* Creating an order.
* Creating order items.
* Reducing inventory.
* Recording payment information.

A simplified PostgreSQL schema:

```sql
CREATE TABLE products (
    product_id BIGINT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    stock_quantity INTEGER NOT NULL
        CHECK (stock_quantity >= 0),
    price NUMERIC(10, 2) NOT NULL
        CHECK (price >= 0)
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL
        CHECK (total_amount >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE order_items (
    order_item_id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL
        REFERENCES orders(order_id),
    product_id BIGINT NOT NULL
        REFERENCES products(product_id),
    quantity INTEGER NOT NULL
        CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL
        CHECK (unit_price >= 0)
);
```

A simplified transaction:

```sql
BEGIN;

-- Create the order.
INSERT INTO orders (
    order_id,
    user_id,
    total_amount
)
VALUES (
    1001,
    50,
    300.00
);

-- Reserve product inventory.
UPDATE products
SET stock_quantity = stock_quantity - 2
WHERE product_id = 10
  AND stock_quantity >= 2;

-- The application must verify that exactly one row was updated.
-- If not, roll back the transaction.

-- Create the order item.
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
    150.00
);

COMMIT;
```

The application must check the inventory update result and roll back if the requested quantity cannot be reserved. It must also validate the order and payment workflow.

The example demonstrates the four ACID properties:

| Property | Application |
| --- | --- |
| Atomicity | Order creation, inventory reduction, and order-item creation succeed or roll back together. |
| Consistency | Constraints prevent invalid quantities, negative inventory, and invalid references. |
| Isolation | Concurrent orders cannot freely overwrite one another's inventory changes. |
| Durability | A successfully committed order and inventory change survive failures covered by the database's durability configuration. |

Payment processing through an external payment gateway is not part of this database transaction. External operations require additional application-level coordination, such as idempotency keys, an outbox pattern, or a saga.

# 🗁 ACID vs BASE

ACID and BASE describe different approaches to data consistency and availability in distributed systems.

**ACID**

ACID emphasizes transactional correctness and strong consistency guarantees.

Commonly associated with:

* Relational database systems.
* Financial transactions.
* Inventory management.
* Order processing.
* Systems with strict integrity requirements.

**BASE**

BASE is commonly expanded as:

* Basically Available
* Soft State
* Eventual Consistency

It describes an approach used in some distributed and highly available systems where replicas may temporarily contain different values but are expected to converge when updates stop and synchronization succeeds.

Commonly associated with:

* Distributed NoSQL systems.
* Large-scale data processing.
* Eventually consistent services.
* Distributed caching and replication architectures.

| Aspect | ACID | BASE |
| --- | --- | --- |
| Primary focus | Transactional correctness | Availability and distributed scalability |
| Consistency | Strong transactional guarantees | Eventual consistency may be acceptable |
| State | Changes follow transaction guarantees | Replicas may temporarily diverge |
| Typical use | Banking, orders, inventory | Distributed feeds, caches, large-scale services |

ACID and BASE are not mutually exclusive labels for every database. Distributed databases can provide ACID transactions, and relational systems can use asynchronous replication and eventual consistency in parts of an architecture.

# 🗁 ACID and Modern Application Architecture

ACID transactions remain essential in modern applications, but application architecture must account for operations that cross database boundaries.

For example, an e-commerce order may involve:

* PostgreSQL for order and inventory records.
* Redis for caching.
* A payment gateway for payment authorization.
* A message broker for asynchronous notifications.
* An external shipping service.

A PostgreSQL transaction cannot automatically make all these external systems commit or roll back together.

Common architectural techniques include:

**Transactional Outbox**

Store the business change and an event record in the same database transaction. A background worker later publishes the event.

**Saga Pattern**

Coordinate a sequence of distributed operations using local transactions and compensating actions.

**Idempotency**

Ensure that repeating an operation does not create duplicate business effects.

**Eventual Consistency**

Allow different services to become consistent asynchronously while defining how intermediate states are handled.

These techniques extend reliable transaction processing beyond the boundary of a single database.

# 🗁 Best Practices for ACID Transactions

* Keep transactions as short as practical.
* Validate business rules before committing.
* Use database constraints to enforce important integrity rules.
* Choose an isolation level based on actual concurrency requirements.
* Use row-level locking when a read-modify-write operation requires coordination.
* Handle deadlocks and serialization failures with bounded retries.
* Keep all statements in a transaction on the same database connection.
* Avoid external network calls while holding database locks.
* Use idempotency for operations that may be retried.
* Monitor long-running and idle transactions.
* Configure WAL and storage durability appropriately.
* Maintain tested backup and recovery procedures.
* Do not assume replication replaces backups.
* Measure contention and query performance before changing isolation or locking strategies.

# 🗁 Common Misconceptions

**Misconception: ACID guarantees that application code is correct.**

Reality: ACID protects transactional behavior, but incorrect business logic can still produce validly committed incorrect data.

**Misconception: Atomicity means every statement succeeds independently.**

Reality: Atomicity concerns the transaction as a whole. A transaction may contain several operations, but its changes are committed together or rolled back.

**Misconception: Consistency means all users always see the latest data.**

Reality: Consistency concerns valid database states. Visibility of concurrent changes is primarily governed by isolation and the database's consistency model.

**Misconception: Isolation means transactions execute one after another.**

Reality: Database systems can execute transactions concurrently while using locks, MVCC, and conflict detection to provide isolation guarantees.

**Misconception: Durability means data can never be lost.**

Reality: Durability depends on the database's configuration and storage guarantees. Backups and recovery procedures are still necessary.

**Misconception: ACID is exclusive to relational databases.**

Reality: Some NoSQL and distributed database systems also support ACID transactions, although their transaction scope and guarantees vary.

# 🗁 Practical Exercises

**Exercise: Bank Transfer**

Create an `accounts` table with:

* `account_id`
* `account_name`
* `balance`

Implement a transfer transaction that:

* Validates the sender's available balance.
* Debits the sender.
* Credits the receiver.
* Rolls back if either account update fails.
* Commits only after both operations succeed.

Identify how each ACID property applies.

**Exercise: Inventory Management**

Create a `products` table with a non-negative stock constraint.

Simulate two customers attempting to purchase the final available item.

Use a conditional update or row-level locking to prevent both transactions from successfully reserving the same inventory.

**Exercise: Transaction Failure**

Start a transaction, insert a record, and then execute an operation that violates a constraint.

Observe the transaction state and recover using `ROLLBACK`.

In PostgreSQL, also test recovery to a savepoint.

**Exercise: Isolation Levels**

Open two database sessions.

Test concurrent reads and updates under:

* `READ COMMITTED`
* `REPEATABLE READ`
* `SERIALIZABLE`

Observe the differences in visibility and conflict handling.

**Exercise: Durability**

Insert and commit a record.

Read it from a new session and confirm that it is visible.

Explore PostgreSQL WAL configuration and investigate how crash recovery and backups work in a separate test environment.

# 🗁 Knowledge Check

1. What does ACID stand for?
2. What is the difference between atomicity and consistency?
3. How does a database roll back an unsuccessful transaction?
4. Why are primary keys, foreign keys, and CHECK constraints important for consistency?
5. What is a dirty read?
6. What is the difference between a non-repeatable read and a phantom read?
7. How does MVCC help database isolation?
8. What is the purpose of PostgreSQL Write-Ahead Logging?
9. Why is replication not a replacement for backups?
10. Can a database transaction guarantee atomicity across an external payment gateway?
11. Why should applications handle serialization failures?
12. What is the difference between ACID and BASE?

# 🗁 Key Takeaways

* ACID represents Atomicity, Consistency, Isolation, and Durability.
* Atomicity ensures that a transaction's changes are committed together or rolled back.
* Consistency ensures that transactions preserve database integrity rules.
* Isolation controls interactions between concurrent transactions.
* Durability protects successfully committed changes against failures covered by database guarantees.
* PostgreSQL uses MVCC, locking, and transaction isolation levels to manage concurrency.
* PostgreSQL WAL supports crash recovery and durability.
* ACID transactions do not automatically coordinate external services.
* Distributed workflows often require idempotency, transactional outbox, saga, and eventual consistency patterns.
* Reliable systems combine transactions, constraints, monitoring, backups, replication, and tested recovery procedures.

# 🗁 Further Reading

* [PostgreSQL Documentation — Transaction Management](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html)
* [PostgreSQL Documentation — WAL Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
