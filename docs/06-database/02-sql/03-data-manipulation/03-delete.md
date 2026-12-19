# SQL DELETE Statement

The `DELETE` statement is a Data Manipulation Language (DML) command used to remove existing records from database tables.

It allows you to remove specific rows or all rows while preserving the table structure.

Common use cases include:

* Removing inactive user accounts.
* Deleting cancelled orders.
* Removing discontinued products.
* Cleaning outdated records.
* Deleting duplicate or incorrect data.
* Removing records that are no longer required.
* Managing application data retention.

In PostgreSQL, DELETE supports conditional removal, subqueries, joins through `USING`, returning deleted records, and transactional rollback.

# 🗁 What Is DELETE?

`DELETE` removes records from an existing table.

Basic syntax:

```sql
DELETE FROM table_name
WHERE condition;
```

Example:

```sql
DELETE FROM users
WHERE id = 10;
```

This removes the user whose ID is `10`.

**Before DELETE**

| id | name | email |
| ---: | --- | --- |
| 1 | Alice | <alice@example.com> |
| 2 | Bob | <bob@example.com> |
| 3 | Charlie | <charlie@example.com> |

Execute:

```sql
DELETE FROM users
WHERE id = 2;
```

**After DELETE**

| id | name | email |
| ---: | --- | --- |
| 1 | Alice | <alice@example.com> |
| 3 | Charlie | <charlie@example.com> |

Only the matching record is removed.

The table itself remains available.

# 🗁 Basic DELETE Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

Example:

```sql
DELETE FROM products
WHERE id = 25;
```

This removes the product with ID `25`.

You can use different conditions to identify records.

**Comparison condition**

```sql
DELETE FROM products
WHERE price < 10;
```

Removes products with prices below 10.

**Multiple conditions**

```sql
DELETE FROM users
WHERE is_active = FALSE
  AND is_verified = FALSE;
```

Removes users who are both inactive and unverified.

**IN operator**

```sql
DELETE FROM users
WHERE id IN (10, 20, 30);
```

Removes users with the specified IDs.

**BETWEEN operator**

```sql
DELETE FROM logs
WHERE created_at BETWEEN
    '2026-01-01' AND '2026-01-31';
```

Removes records whose timestamps fall within the specified range.

**LIKE operator**

```sql
DELETE FROM users
WHERE email LIKE '%@temporary.com';
```

Removes users whose email addresses end with `@temporary.com`.

Always verify the WHERE condition before executing DELETE.

# 🗁 DELETE Without WHERE

A DELETE statement without WHERE removes every row from the target table.

Example:

```sql
DELETE FROM users;
```

This removes all records from `users`.

However:

* The table remains.
* Its columns remain.
* Its indexes remain.
* Its constraints remain.
* Its identity sequence is not automatically restarted.
* Its triggers and other table definitions remain.

Unlike TRUNCATE, DELETE processes rows through normal row-deletion mechanisms.

**Important:** Omitting WHERE is a common cause of accidental data loss.

Before removing records, inspect the target rows:

```sql
SELECT *
FROM users
WHERE is_active = FALSE;
```

If the returned records are exactly what you intend to remove, execute:

```sql
DELETE FROM users
WHERE is_active = FALSE;
```

# 🗁 DELETE with RETURNING

PostgreSQL supports the `RETURNING` clause to retrieve records removed by a DELETE statement.

Syntax:

```sql
DELETE FROM table_name
WHERE condition
RETURNING column1, column2;
```

Example:

```sql
DELETE FROM users
WHERE id = 10
RETURNING id, name, email;
```

PostgreSQL returns the deleted record.

You can return every column:

```sql
DELETE FROM products
WHERE id = 25
RETURNING *;
```

This is particularly useful when an application needs to know which records were deleted.

You can also return expressions:

```sql
DELETE FROM products
WHERE stock = 0
RETURNING
    id,
    name,
    price AS deleted_product_price;
```

If no rows match the condition, DELETE removes nothing and RETURNING produces an empty result.

**Important:** RETURNING provides deleted row data to the current statement's result. It does not automatically create a permanent audit record.

# 🗁 DELETE Multiple Rows

One DELETE statement can remove multiple matching records.

Example:

```sql
DELETE FROM logs
WHERE created_at < CURRENT_DATE - INTERVAL '90 days';
```

This removes logs older than 90 days.

Another example:

```sql
DELETE FROM products
WHERE is_available = FALSE;
```

This removes all unavailable products.

The number of deleted records depends on the condition.

To inspect the affected rows:

```sql
DELETE FROM products
WHERE is_available = FALSE
RETURNING id, name;
```

# 🗁 DELETE with IN

The IN operator allows you to delete records matching a list of values or a query result.

Example:

```sql
DELETE FROM users
WHERE id IN (10, 20, 30);
```

This removes users with those IDs.

You can also use a subquery:

```sql
DELETE FROM users
WHERE id IN (
    SELECT user_id
    FROM inactive_accounts
);
```

This removes users whose IDs appear in `inactive_accounts`.

**Important:** Make sure the subquery returns the intended identifiers and that the relationship is correct.

# 🗁 DELETE with EXISTS

The EXISTS operator allows DELETE to depend on matching records in another table.

Example:

```sql
DELETE FROM users AS u
WHERE EXISTS (
    SELECT 1
    FROM account_cleanup AS c
    WHERE c.user_id = u.id
);
```

This removes users that have matching records in `account_cleanup`.

Another example:

```sql
DELETE FROM products AS p
WHERE EXISTS (
    SELECT 1
    FROM discontinued_products AS d
    WHERE d.product_id = p.id
);
```

EXISTS is useful when deletion depends on the existence of related data.

# 🗁 DELETE with NOT EXISTS

NOT EXISTS identifies records that do not have matching records in another table.

Example:

```sql
DELETE FROM users AS u
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id
);
```

This removes users who have no associated orders.

**Important:** This example removes every user without an order. In a real application, you may also need conditions for account age, status, or retention requirements.

# 🗁 DELETE with USING

PostgreSQL supports the `USING` clause in DELETE statements.

It allows you to use another table to determine which target records should be removed.

Syntax:

```sql
DELETE FROM target_table
USING source_table
WHERE target_table.id = source_table.id;
```

Example:

Suppose you have two tables:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150)
);

CREATE TABLE blocked_users (
    user_id BIGINT PRIMARY KEY,
    reason TEXT
);
```

Remove users listed in `blocked_users`:

```sql
DELETE FROM users AS u
USING blocked_users AS b
WHERE u.id = b.user_id;
```

PostgreSQL removes matching records from `users`.

The `blocked_users` table remains unchanged.

**Important:** DELETE USING removes records only from the target table named immediately after DELETE FROM. It does not automatically delete matching records from the USING table.

# 🗁 DELETE with Subqueries

Subqueries can identify records that should be deleted.

Example:

```sql
DELETE FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

This removes products whose prices are above the average product price.

Another example:

```sql
DELETE FROM orders
WHERE user_id IN (
    SELECT id
    FROM users
    WHERE is_active = FALSE
);
```

This removes orders belonging to inactive users.

Subqueries are useful when deletion criteria depend on data stored in other tables.

# 🗁 DELETE with Common Table Expressions

PostgreSQL supports Common Table Expressions (CTEs) with DELETE.

A CTE can identify records before they are deleted.

Example:

```sql
WITH expired_sessions AS (
    SELECT id
    FROM sessions
    WHERE expires_at < CURRENT_TIMESTAMP
)
DELETE FROM sessions
WHERE id IN (
    SELECT id
    FROM expired_sessions
);
```

This first identifies expired sessions and then removes them.

You can also combine CTEs with RETURNING:

```sql
WITH deleted_users AS (
    DELETE FROM users
    WHERE is_active = FALSE
    RETURNING id, name, email
)
SELECT *
FROM deleted_users;
```

This removes inactive users and retrieves the deleted records through the CTE.

CTEs make complex deletion workflows easier to understand and organize.

# 🗁 DELETE with LIMIT

PostgreSQL does not support the direct MySQL-style syntax:

```sql
DELETE FROM logs
LIMIT 100;
```

To delete a limited number of rows, use a subquery or CTE.

Example using a CTE:

```sql
WITH rows_to_delete AS (
    SELECT id
    FROM logs
    WHERE created_at < CURRENT_DATE - INTERVAL '90 days'
    ORDER BY created_at
    LIMIT 100
)
DELETE FROM logs AS l
USING rows_to_delete AS r
WHERE l.id = r.id;
```

This removes up to 100 matching records, starting with the oldest timestamps.

The ordering makes the selection predictable when the ordering column provides a meaningful order. Add a unique tie-breaker, such as `id`, when deterministic selection is important.

This technique is useful for processing large deletion workloads in batches.

# 🗁 DELETE with Schema-Qualified Tables

PostgreSQL supports multiple schemas within a database.

You can specify the schema when deleting records.

Syntax:

```sql
DELETE FROM schema_name.table_name
WHERE condition;
```

Example:

```sql
DELETE FROM inventory.products
WHERE stock = 0;
```

This removes matching products from the `inventory` schema.

Schema qualification helps avoid ambiguity when different schemas contain tables with identical names.

# 🗁 DELETE and Foreign Keys

Foreign keys maintain relationships between database tables.

Consider:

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

* `customers` is the parent table.
* `orders` is the child table.
* `orders.customer_id` references `customers.id`.

Trying to delete a customer who has related orders:

```sql
DELETE FROM customers
WHERE id = 1;
```

Normally fails because the foreign key prevents deleting a referenced parent record.

PostgreSQL supports different foreign key actions.

**RESTRICT**

Prevents deleting the parent while referencing records exist.

```sql
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE RESTRICT
```

**NO ACTION**

The default foreign key behavior.

It checks referential integrity at the applicable constraint-checking time. With a non-deferrable constraint, this normally prevents the deletion immediately.

```sql
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE NO ACTION
```

**CASCADE**

Automatically deletes referencing child records.

```sql
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE CASCADE
```

**SET NULL**

Sets the referencing foreign key column to NULL.

```sql
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE SET NULL
```

**SET DEFAULT**

Sets the referencing column to its configured default value.

```sql
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE SET DEFAULT
```

The resulting default value must still satisfy the foreign key constraint unless it is NULL or references an existing parent.

**Important:** Foreign key actions should reflect the intended relationship and data lifecycle. CASCADE can remove substantial amounts of related data.

# 🗁 DELETE and Triggers

PostgreSQL supports DELETE triggers.

A table can have:

* BEFORE DELETE triggers.
* AFTER DELETE triggers.
* Row-level DELETE triggers.
* Statement-level DELETE triggers.

Example:

```sql
CREATE FUNCTION log_user_deletion()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    RAISE NOTICE 'Deleting user: %', OLD.id;
    RETURN OLD;
END;
$$;
```

Create a trigger:

```sql
CREATE TRIGGER trg_user_delete
BEFORE DELETE ON users
FOR EACH ROW
EXECUTE FUNCTION log_user_deletion();
```

Execute:

```sql
DELETE FROM users
WHERE id = 10;
```

The trigger executes before each matching row is deleted.

**Important distinctions:**

* `OLD` represents the existing row before deletion.
* Row-level DELETE triggers execute for each affected row.
* Statement-level DELETE triggers execute once for the statement.
* An AFTER DELETE trigger runs after the deletion operation for the applicable trigger event.

DELETE triggers are useful for auditing, maintaining related data, and implementing database-level business rules.

# 🗁 DELETE and Transactions

PostgreSQL supports transactional DELETE operations.

This means deletions can be committed or rolled back.

Example:

```sql
BEGIN;

DELETE FROM users
WHERE id = 10;

COMMIT;
```

The deletion becomes permanent after the transaction commits.

To undo the operation:

```sql
BEGIN;

DELETE FROM users
WHERE id = 10;

ROLLBACK;
```

The deleted record is restored.

Transactions are especially important when deleting related records or performing large cleanup operations.

# 🗁 DELETE and Concurrent Transactions

PostgreSQL uses Multi-Version Concurrency Control (MVCC) to manage concurrent transactions.

When DELETE is executed:

* PostgreSQL creates a new row version that represents the deletion.
* Other transactions may continue seeing an older row version according to their snapshots.
* Row-level locks coordinate conflicting operations.
* Vacuum later helps reclaim storage occupied by obsolete row versions.

Example:

```sql
DELETE FROM orders
WHERE id = 100;
```

If another transaction is modifying the same row, PostgreSQL coordinates access through its locking and transaction mechanisms.

At stronger isolation levels, a concurrent conflict can result in a serialization failure, requiring the transaction to be retried.

# 🗁 DELETE Performance Considerations

DELETE performance depends on:

* The number of matching rows.
* Available indexes.
* Foreign key relationships.
* Triggers.
* Transaction duration.
* Concurrent database activity.
* The amount of related index and storage maintenance.

**Use selective conditions**

```sql
DELETE FROM users
WHERE id = 10;
```

An indexed identifier can help PostgreSQL locate the target row efficiently.

**Understand index maintenance**

Deleting records also requires PostgreSQL to maintain affected indexes.

**Consider foreign key indexes**

PostgreSQL automatically creates an index for a primary key or unique constraint, but it does not automatically create an index on the referencing columns of every foreign key.

Indexes on referencing columns can improve the performance of certain parent-row DELETE operations and referential integrity checks.

**Avoid unnecessarily large transactions**

Deleting millions of rows in one transaction can create significant operational pressure.

Consider batch deletion when appropriate.

**Understand vacuuming**

DELETE does not immediately remove obsolete row versions from physical storage.

PostgreSQL vacuuming helps reclaim space for reuse.

**Use TRUNCATE when appropriate**

If every row must be removed and row-level DELETE behavior is not required, TRUNCATE may be more efficient.

# 🗁 DELETE vs TRUNCATE vs DROP

These commands all remove data, but their purposes are different.

| Feature | DELETE | TRUNCATE | DROP |
| --- | --- | --- | --- |
| Removes selected rows | Yes | No | No |
| Removes all rows | Yes | Yes | Yes |
| Preserves table structure | Yes | Yes | No |
| Supports WHERE | Yes | No | No |
| Supports RETURNING in PostgreSQL | Yes | No | No |
| Row-level DELETE triggers | Yes | No | No |
| Statement-level DELETE triggers | Yes | No | No |
| Restarts identity automatically | No | Optional | Table removed |
| Transactional in PostgreSQL | Yes | Yes | Yes |

**DELETE**

```sql
DELETE FROM users
WHERE id = 10;
```

Removes selected records.

**TRUNCATE**

```sql
TRUNCATE TABLE users;
```

Removes all records efficiently while preserving the table.

**DROP**

```sql
DROP TABLE users;
```

Removes the table itself.

Choose the command according to the required operation.

# 🗁 Practical E-Commerce Example

Consider an e-commerce database:

```text
users
├── id
├── name
└── email

products
├── id
├── name
├── price
└── stock

orders
├── id
├── user_id
├── total
└── status

order_items
├── id
├── order_id
├── product_id
└── quantity
```

Remove one user:

```sql
DELETE FROM users
WHERE id = 10
RETURNING *;
```

Remove discontinued products:

```sql
DELETE FROM products
WHERE is_discontinued = TRUE;
```

Remove old logs:

```sql
DELETE FROM application_logs
WHERE created_at < CURRENT_DATE - INTERVAL '180 days';
```

Remove orders that have been cancelled for more than one year:

```sql
DELETE FROM orders
WHERE status = 'cancelled'
  AND created_at < CURRENT_DATE - INTERVAL '1 year';
```

If `order_items.order_id` references `orders.id`, the foreign key must permit the deletion or the child records must be handled appropriately.

Remove users without orders:

```sql
DELETE FROM users AS u
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id
);
```

These examples demonstrate how DELETE supports application data cleanup.

# 🗁 Soft Delete vs Hard Delete

DELETE normally performs a hard delete: the record is removed from the table.

However, many applications use soft deletion.

A soft delete marks a record as deleted without physically removing it.

Example table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Instead of deleting a user:

```sql
UPDATE users
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 10;
```

Retrieve only active records:

```sql
SELECT *
FROM users
WHERE deleted_at IS NULL;
```

**Hard delete:**

```sql
DELETE FROM users
WHERE id = 10;
```

**Soft delete:**

```sql
UPDATE users
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 10;
```

Soft deletion is useful when applications need:

* Recovery of accidentally deleted records.
* Audit history.
* Temporary deactivation.
* Historical reporting.
* Delayed permanent deletion.

However, soft deletion requires additional application and database design considerations, including uniqueness rules and filtering.

# 🗁 Common Mistakes

**Forgetting WHERE**

```sql
DELETE FROM users;
```

This removes every record.

Always verify whether a full-table deletion is intentional.

**Using incorrect conditions**

An incorrect condition can delete records that should be preserved.

Inspect the target records with SELECT first.

**Ignoring foreign key constraints**

Referenced parent records cannot normally be deleted while dependent child records exist.

**Using CASCADE without understanding its effects**

ON DELETE CASCADE can automatically remove related records.

**Confusing DELETE and TRUNCATE**

DELETE supports conditional removal, while TRUNCATE removes all rows.

**Assuming DELETE releases disk space immediately**

PostgreSQL generally retains obsolete row versions until they can be cleaned up by vacuuming.

**Ignoring triggers**

DELETE can execute application-specific database triggers that modify other data or perform additional operations.

**Using a large DELETE without planning**

Large deletions can increase transaction duration, locking pressure, WAL generation, and vacuum workload.

**Forgetting transaction boundaries**

An uncommitted DELETE can still be rolled back.

**Assuming soft delete is the same as DELETE**

Soft delete updates a status or timestamp. It does not physically remove the row.

# 🗁 Practical Exercises

Use the PostgreSQL e-commerce database from the previous documents.

**Exercise: Basic DELETE**

* Create a `students` table.
* Insert at least five records.
* Delete one student using their ID.
* Verify the remaining records.

**Exercise: Conditional DELETE**

* Create a `products` table.
* Insert products with different prices and stock quantities.
* Delete products whose stock is zero.
* Delete products below a specified price.
* Verify the affected records.

**Exercise: Multiple Conditions**

* Create a `users` table.
* Insert active and inactive users.
* Delete users who are both inactive and unverified.
* Use SELECT to verify the target records before deletion.

**Exercise: RETURNING**

* Delete several records.
* Return their IDs, names, and email addresses.
* Observe the returned data.

**Exercise: DELETE with EXISTS**

* Create `users` and `account_cleanup` tables.
* Insert matching and non-matching user IDs.
* Delete users with matching cleanup records.
* Verify the result.

**Exercise: DELETE with USING**

* Create `products` and `discontinued_products` tables.
* Insert matching product IDs.
* Delete matching products using DELETE USING.
* Verify that the source table remains unchanged.

**Exercise: Foreign Keys**

* Create a parent table and a child table.
* Add a foreign key with ON DELETE RESTRICT.
* Attempt to delete a referenced parent.
* Observe the result.
* Repeat with ON DELETE CASCADE in a separate test schema.

**Exercise: Transactions**

* Insert test records.
* Begin a transaction.
* Delete selected records.
* Roll back the transaction.
* Verify that the records return.
* Repeat and commit the deletion.

**Exercise: Batch Deletion**

* Insert at least 500 test log records.
* Write a CTE-based DELETE statement with LIMIT.
* Delete records in batches of 100.
* Repeat until all matching records are removed.

**Exercise: Soft Delete**

* Add a `deleted_at` column to a test table.
* Implement soft deletion using UPDATE.
* Retrieve only records that have not been deleted.
* Compare soft deletion with hard deletion.

# 🗁 Knowledge Check

* What is the purpose of the DELETE statement?
* What is the difference between DELETE and TRUNCATE?
* What happens when DELETE is executed without WHERE?
* Can DELETE remove multiple rows?
* What is the purpose of RETURNING?
* How does DELETE with IN work?
* What is the difference between EXISTS and NOT EXISTS?
* What is the purpose of DELETE USING in PostgreSQL?
* How can a subquery determine which records should be deleted?
* Does PostgreSQL support DELETE with LIMIT directly?
* How can you delete records in batches?
* What happens when a foreign key references a record being deleted?
* What does ON DELETE CASCADE do?
* What is the difference between RESTRICT and NO ACTION?
* What is the purpose of DELETE triggers?
* How can a DELETE operation be rolled back?
* How does PostgreSQL handle concurrent DELETE operations?
* Why does PostgreSQL require vacuuming after large deletions?
* What is the difference between soft delete and hard delete?
* When should you use TRUNCATE instead of DELETE?

# 🗁 Key Takeaways

* `DELETE` removes existing records from a table.
* WHERE determines which records are removed.
* Omitting WHERE removes every record.
* DELETE preserves the table structure.
* Multiple records can be deleted in one statement.
* RETURNING retrieves deleted records.
* IN, EXISTS, NOT EXISTS, and subqueries support advanced deletion conditions.
* PostgreSQL supports DELETE USING for matching records across tables.
* CTEs can organize complex deletion workflows.
* PostgreSQL does not support direct DELETE LIMIT syntax.
* Foreign key actions determine how related records are handled.
* DELETE can fire row-level and statement-level triggers.
* PostgreSQL supports transactional DELETE and rollback.
* MVCC allows concurrent transactions to work with different row versions.
* Vacuuming helps reclaim space occupied by obsolete row versions.
* Soft delete marks records as deleted without physically removing them.
* Always verify deletion conditions before executing important DELETE statements.

# 🗁 Further Reading

* [PostgreSQL Documentation — DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
* [PostgreSQL Documentation — TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
* [PostgreSQL Documentation — Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
* [PostgreSQL Documentation — Triggers](https://www.postgresql.org/docs/current/triggers.html)
* [PostgreSQL Documentation — Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Documentation — VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html)
* [PostgreSQL Documentation — MVCC](https://www.postgresql.org/docs/current/mvcc.html)
