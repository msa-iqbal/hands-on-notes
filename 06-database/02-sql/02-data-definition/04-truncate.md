# SQL TRUNCATE Statement

The `TRUNCATE` statement is a Data Definition Language (DDL) command used to quickly remove all rows from one or more database tables while preserving their table structures.

It is particularly useful when:

* Clearing temporary or staging tables.
* Resetting test data.
* Removing all records from an obsolete dataset.
* Preparing tables for data imports.
* Cleaning up development environments.
* Emptying tables without dropping and recreating them.

Unlike `DELETE`, which removes rows individually according to a condition, `TRUNCATE` removes all rows from the specified tables without scanning each row individually.

PostgreSQL provides additional options for controlling identity sequences and foreign key dependencies.

# 🗁 What Is TRUNCATE?

`TRUNCATE` removes every row from a table but preserves the table itself.

General syntax:

```sql
TRUNCATE TABLE table_name;
```

Example:

```sql
TRUNCATE TABLE users;
```

After execution:

* All rows are removed.
* The table structure remains.
* Columns remain unchanged.
* Constraints remain defined.
* Indexes remain defined.
* Triggers remain defined.
* The table can accept new records.

Consider this table:

**Before TRUNCATE**

| id | name | email |
| ---: | --- | --- |
| 1 | Alice | <alice@example.com> |
| 2 | Bob | <bob@example.com> |
| 3 | Charlie | <charlie@example.com> |

Execute:

```sql
TRUNCATE TABLE users;
```

**After TRUNCATE**

| id | name | email |
|---|---|---|
| | | |

The table still exists, but it contains no records.

# 🗁 Basic TRUNCATE Syntax

```sql
TRUNCATE TABLE table_name;
```

Example:

```sql
TRUNCATE TABLE products;
```

This removes every row from the `products` table.

You can also specify the schema:

```sql
TRUNCATE TABLE inventory.products;
```

This is useful when multiple schemas contain tables with the same name.

# 🗁 Truncating Multiple Tables

PostgreSQL allows multiple tables to be truncated in one statement.

Syntax:

```sql
TRUNCATE TABLE table1, table2, table3;
```

Example:

```sql
TRUNCATE TABLE
    users,
    products,
    orders;
```

This removes all rows from the specified tables.

All listed tables must exist and the executing role must have the required privileges.

A multi-table TRUNCATE statement is useful when several related staging tables need to be cleared together.

# 🗁 TRUNCATE RESTART IDENTITY

PostgreSQL identity columns use sequences to generate values.

By default, truncating a table does not restart its associated identity sequences.

Consider:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100)
);
```

Insert some records:

```sql
INSERT INTO users (name)
VALUES
    ('Alice'),
    ('Bob'),
    ('Charlie');
```

The generated IDs may be:

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

Now truncate the table:

```sql
TRUNCATE TABLE users;
```

Insert another record:

```sql
INSERT INTO users (name)
VALUES ('David');
```

The new ID will normally continue from the previous sequence value rather than restarting at 1.

To restart the associated sequences:

```sql
TRUNCATE TABLE users
RESTART IDENTITY;
```

Now the identity sequence is restarted according to its defined start value.

The next inserted record normally receives ID `1` when the identity sequence starts at 1.

**Important:** `RESTART IDENTITY` affects sequences owned by identity or serial-style columns of the truncated tables. It does not restart every independent sequence in the database.

# 🗁 TRUNCATE CONTINUE IDENTITY

`CONTINUE IDENTITY` tells PostgreSQL to leave associated identity sequences unchanged.

Example:

```sql
TRUNCATE TABLE users
CONTINUE IDENTITY;
```

This is the default behavior.

The next generated identity value continues from the sequence's current state.

For clarity:

| Option | Behavior |
| --- | --- |
| `RESTART IDENTITY` | Restarts associated sequences |
| `CONTINUE IDENTITY` | Keeps associated sequence values unchanged |

You can explicitly specify either option.

# 🗁 TRUNCATE CASCADE

Tables may be related through foreign keys.

Consider two tables:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    total NUMERIC(10, 2)
);
```

Here:

* `customers` is the referenced parent table.
* `orders` is the referencing child table.
* `orders.customer_id` references `customers.id`.

Trying to truncate only the parent table:

```sql
TRUNCATE TABLE customers;
```

Normally fails because another table references it through a foreign key.

PostgreSQL prevents this operation to protect referential integrity.

You can explicitly truncate both tables:

```sql
TRUNCATE TABLE customers, orders;
```

Alternatively, use CASCADE:

```sql
TRUNCATE TABLE customers CASCADE;
```

This also truncates tables that reference `customers` through foreign keys.

**Important:** CASCADE can affect more tables than expected, especially in databases with complex relationships.

Always inspect foreign key dependencies before using it.

# 🗁 TRUNCATE RESTRICT

`RESTRICT` prevents truncating a table when other tables reference it through foreign keys unless those referencing tables are also included in the same TRUNCATE statement.

Example:

```sql
TRUNCATE TABLE customers RESTRICT;
```

This is the default behavior.

If `orders` references `customers`, PostgreSQL rejects the operation unless the relevant referencing tables are included.

Example:

```sql
TRUNCATE TABLE customers, orders RESTRICT;
```

This is allowed because both related tables are included.

The difference:

| Option | Behavior |
| --- | --- |
| `RESTRICT` | Requires referencing tables to be included explicitly |
| `CASCADE` | Automatically includes referencing tables |

# 🗁 Combining TRUNCATE Options

PostgreSQL allows TRUNCATE options to be combined.

Example:

```sql
TRUNCATE TABLE users
RESTART IDENTITY
RESTRICT;
```

This:

* Removes all rows from `users`.
* Restarts its associated identity sequences.
* Prevents truncation when external foreign key dependencies exist.

Another example:

```sql
TRUNCATE TABLE customers
RESTART IDENTITY
CASCADE;
```

This truncates `customers` and referencing tables, while restarting associated identity sequences for all truncated tables.

A more explicit multi-table operation:

```sql
TRUNCATE TABLE
    customers,
    orders,
    order_items
RESTART IDENTITY
RESTRICT;
```

This clears the specified tables and their associated identity sequences without automatically including additional referencing tables.

# 🗁 TRUNCATE vs DELETE

Both `TRUNCATE` and `DELETE` remove rows, but they behave differently.

| Feature | TRUNCATE | DELETE |
| --- | --- | --- |
| Removes rows | All rows | Selected or all rows |
| WHERE condition | No | Yes |
| Table structure | Preserved | Preserved |
| Index definitions | Preserved | Preserved |
| Constraints | Preserved | Preserved |
| Identity sequences | Continue by default | Continue |
| Restart identity | Supported | Not automatic |
| Row-level DELETE triggers | Not fired | Fired |
| Statement-level DELETE triggers | Not fired | Fired |
| Performance for clearing large tables | Generally faster | Generally slower |
| PostgreSQL transactional rollback | Supported | Supported |

**DELETE example:**

```sql
DELETE FROM users;
```

Removes all rows from `users`.

You can selectively remove records:

```sql
DELETE FROM users
WHERE active = FALSE;
```

**TRUNCATE example:**

```sql
TRUNCATE TABLE users;
```

Removes all rows without supporting a WHERE condition.

Use DELETE when you need selective removal or row-level DELETE trigger behavior.

Use TRUNCATE when the entire table must be emptied.

# 🗁 TRUNCATE vs DROP

`TRUNCATE` and `DROP` are fundamentally different operations.

| Feature | TRUNCATE | DROP |
| --- | --- | --- |
| Removes table rows | Yes | Removes table with its rows |
| Removes table structure | No | Yes |
| Removes table indexes | No | Yes, with the table |
| Removes table constraints | No | Yes, with the table |
| Table remains available | Yes | No |
| Can insert new records afterward | Yes | No, until recreated |

**TRUNCATE example:**

```sql
TRUNCATE TABLE products;
```

The `products` table remains available.

**DROP example:**

```sql
DROP TABLE products;
```

The `products` table no longer exists.

Choose the operation based on whether you need to preserve the table structure.

# 🗁 TRUNCATE and Transaction Behavior

PostgreSQL supports transactional TRUNCATE operations.

This means a TRUNCATE statement can be rolled back when executed inside a transaction.

Example:

```sql
BEGIN;

TRUNCATE TABLE users;

ROLLBACK;
```

After rollback, the original rows are restored.

Another example:

```sql
BEGIN;

TRUNCATE TABLE users;

COMMIT;
```

After commit, the table remains empty.

This behavior is particularly useful when testing cleanup operations or executing database migrations.

**Important:** `TRUNCATE` acquires an `ACCESS EXCLUSIVE` lock on each table it truncates.

This lock conflicts with other table operations, including ordinary reads.

Therefore, a long-running transaction containing TRUNCATE can block other database sessions.

Plan production operations carefully.

# 🗁 TRUNCATE and Triggers

PostgreSQL handles TRUNCATE triggers differently from DELETE triggers.

A table can have:

* `BEFORE TRUNCATE` triggers.
* `AFTER TRUNCATE` triggers.

Example:

```sql
CREATE FUNCTION log_table_truncate()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    RAISE NOTICE 'Table was truncated';
    RETURN NULL;
END;
$$;
```

Create a TRUNCATE trigger:

```sql
CREATE TRIGGER trg_users_truncate
BEFORE TRUNCATE ON users
FOR EACH STATEMENT
EXECUTE FUNCTION log_table_truncate();
```

Now execute:

```sql
TRUNCATE TABLE users;
```

The trigger executes before the table is truncated.

**Important distinctions:**

* TRUNCATE does not fire row-level DELETE triggers.
* TRUNCATE can fire statement-level TRUNCATE triggers.
* A TRUNCATE trigger cannot be defined as a row-level trigger.

This distinction matters when database applications depend on audit logging or automated cleanup logic.

# 🗁 TRUNCATE and Foreign Keys

Foreign keys maintain relationships between tables.

Consider:

```text
customers
   │
   └── orders
          │
          └── order_items
```

If `orders.customer_id` references `customers.id`, truncating `customers` alone is normally rejected.

Example:

```sql
TRUNCATE TABLE customers;
```

The operation fails because `orders` references `customers`.

You have three main approaches.

**Approach: Include referencing tables**

```sql
TRUNCATE TABLE
    order_items,
    orders,
    customers;
```

**Approach: Use CASCADE**

```sql
TRUNCATE TABLE customers CASCADE;
```

PostgreSQL automatically includes referencing tables.

**Approach: Use DELETE**

If you need to preserve referential behavior and selectively remove records, DELETE may be more appropriate.

Do not disable or remove foreign key constraints merely to make a cleanup operation succeed.

# 🗁 TRUNCATE Performance

TRUNCATE is generally faster than DELETE when removing all rows from a large table.

This is because PostgreSQL can remove the table's data storage efficiently instead of processing each row individually.

Performance characteristics:

* Does not scan each row to identify records for removal.
* Does not generate ordinary row-level DELETE processing for every record.
* Preserves table and index definitions.
* Requires strong table locks.
* Can release disk space associated with the truncated table for reuse.
* Does not necessarily return disk space to the operating system immediately.

**Example comparison:**

For a table containing millions of rows:

```sql
DELETE FROM logs;
```

PostgreSQL processes the deletion through its normal row-level mechanisms.

By contrast:

```sql
TRUNCATE TABLE logs;
```

PostgreSQL removes the table's existing data storage more efficiently.

However, performance depends on table size, dependencies, locking, triggers, and other workload characteristics.

# 🗁 TRUNCATE and Disk Space

PostgreSQL uses Multi-Version Concurrency Control (MVCC) to manage concurrent transactions.

DELETE marks rows as deleted rather than immediately removing their physical storage.

Vacuuming later helps reclaim space for reuse.

TRUNCATE behaves differently by removing the table's existing data storage.

The resulting space can be reused by PostgreSQL.

However, this does not necessarily mean the operating system immediately receives the released disk space.

This distinction is important when managing large tables and database storage.

# 🗁 TRUNCATE in Development and Testing

TRUNCATE is frequently useful in development environments.

For example, suppose an application uses test tables:

```text
test_database
├── users
├── products
├── orders
└── order_items
```

To reset the test dataset:

```sql
TRUNCATE TABLE
    order_items,
    orders,
    products,
    users
RESTART IDENTITY
RESTRICT;
```

This removes all records and restarts associated identity sequences.

The table structures, indexes, and constraints remain available.

For a test environment, this can provide a clean starting point without rebuilding the entire database schema.

# 🗁 Practical E-Commerce Example

Consider an e-commerce database with these tables:

```text
users.customers
inventory.products
sales.orders
sales.order_items
```

Suppose you need to clear all test transactions while preserving customers and products.

Execute:

```sql
TRUNCATE TABLE
    sales.order_items,
    sales.orders
RESTART IDENTITY
RESTRICT;
```

This removes all order items and orders.

It restarts associated identity sequences.

Customers and products remain unchanged.

Now suppose you need to clear all inventory test data:

```sql
TRUNCATE TABLE
    inventory.products
RESTART IDENTITY;
```

If another table references products through a foreign key, the operation may fail.

You must either include the referencing tables or use CASCADE when their data should also be removed.

# 🗁 Common Mistakes

**Using TRUNCATE when selective deletion is required**

TRUNCATE cannot filter rows using WHERE.

Use DELETE when only certain records should be removed.

**Assuming TRUNCATE removes the table**

TRUNCATE preserves the table structure.

Use DROP when the table itself must be removed.

**Forgetting identity sequence behavior**

TRUNCATE does not restart identity sequences by default.

Use RESTART IDENTITY when resetting generated identifiers is required.

**Using CASCADE without inspecting dependencies**

CASCADE may truncate multiple referencing tables.

Review foreign key relationships before executing it.

**Assuming TRUNCATE fires DELETE triggers**

TRUNCATE does not fire row-level DELETE triggers.

It has its own statement-level trigger events.

**Ignoring table locks**

TRUNCATE requires an ACCESS EXCLUSIVE lock.

It can block ordinary queries and should be planned carefully in production.

**Assuming TRUNCATE cannot be rolled back**

PostgreSQL supports transactional TRUNCATE.

A rollback can restore the removed rows when the operation is performed inside a transaction.

**Expecting disk space to be returned immediately to the operating system**

PostgreSQL can reuse released storage without necessarily returning it to the operating system immediately.

# 🗁 Practical Exercises

Use the PostgreSQL e-commerce database from the previous documents.

**Exercise: Basic TRUNCATE**

* Create a test table named `test_users`.
* Insert at least five records.
* Truncate the table.
* Verify that the table still exists.
* Verify that no records remain.

**Exercise: Identity Sequences**

* Create a table with a GENERATED ALWAYS AS IDENTITY column.
* Insert five records.
* Truncate the table using CONTINUE IDENTITY.
* Insert another record.
* Observe the generated identifier.
* Truncate the table using RESTART IDENTITY.
* Insert another record.
* Compare the generated identifier.

**Exercise: Multiple Tables**

* Create `test_customers`.
* Create `test_orders` with a foreign key referencing customers.
* Insert sample records.
* Try truncating only the customers table.
* Truncate both tables together.
* Verify that both tables remain available.

**Exercise: CASCADE**

* Create a parent table.
* Create two child tables referencing the parent.
* Insert sample records.
* Execute TRUNCATE on the parent using CASCADE.
* Verify which tables were emptied.

**Exercise: Transaction Rollback**

* Insert sample records into a test table.
* Begin a transaction.
* Truncate the table.
* Verify that the table is empty within the transaction.
* Execute ROLLBACK.
* Verify that the original records are restored.

**Exercise: Trigger Behavior**

* Create a BEFORE TRUNCATE trigger.
* Create a BEFORE DELETE trigger.
* Insert sample records.
* Execute TRUNCATE.
* Observe which trigger executes.
* Repeat using DELETE and compare the behavior.

**Exercise: Production Cleanup Planning**

Imagine an application has millions of records in a staging table.

Design a cleanup strategy that considers:

* Whether all rows must be removed.
* Whether identity values should restart.
* Whether foreign key dependencies exist.
* Whether other database sessions are using the table.
* Whether the operation should run inside a transaction.

# 🗁 Knowledge Check

* What is the purpose of the TRUNCATE statement?
* What happens to the table structure after TRUNCATE?
* What is the difference between TRUNCATE and DELETE?
* What is the difference between TRUNCATE and DROP?
* Can TRUNCATE remove selected rows?
* How do you truncate multiple tables?
* What does RESTART IDENTITY do?
* What does CONTINUE IDENTITY do?
* What is the default identity behavior?
* What does CASCADE do?
* What is the difference between CASCADE and RESTRICT?
* Why can a foreign key prevent TRUNCATE?
* Can TRUNCATE be rolled back in PostgreSQL?
* What lock does TRUNCATE acquire?
* Does TRUNCATE fire row-level DELETE triggers?
* What are BEFORE TRUNCATE and AFTER TRUNCATE triggers?
* Why is TRUNCATE generally faster than DELETE for removing all rows?
* Does TRUNCATE immediately return disk space to the operating system?
* When is TRUNCATE useful in development environments?
* What should you check before truncating production tables?

# 🗁 Key Takeaways

* `TRUNCATE` removes all rows from specified tables.
* Table structures remain unchanged.
* Indexes and constraints remain defined.
* Multiple tables can be truncated in one statement.
* `RESTART IDENTITY` restarts associated identity sequences.
* `CONTINUE IDENTITY` preserves their current sequence state.
* `CASCADE` includes tables that reference the specified tables through foreign keys.
* `RESTRICT` requires referencing tables to be included explicitly.
* PostgreSQL supports transactional TRUNCATE operations.
* TRUNCATE acquires an ACCESS EXCLUSIVE lock.
* TRUNCATE does not fire row-level DELETE triggers.
* Statement-level TRUNCATE triggers are supported.
* TRUNCATE is generally more efficient than DELETE for removing all rows.
* Use DELETE for selective record removal.
* Use DROP when the table itself must be removed.
* Always inspect foreign key dependencies before using CASCADE.

# 🗁 Further Reading

* [PostgreSQL Documentation — TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
* [PostgreSQL Documentation — DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
* [PostgreSQL Documentation — DROP TABLE](https://www.postgresql.org/docs/current/sql-droptable.html)
* [PostgreSQL Documentation — Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Documentation — Triggers](https://www.postgresql.org/docs/current/triggers.html)
* [PostgreSQL Documentation — MVCC](https://www.postgresql.org/docs/current/mvcc.html)
