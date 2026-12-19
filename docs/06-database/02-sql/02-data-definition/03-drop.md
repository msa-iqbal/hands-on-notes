# SQL DROP Statement

The `DROP` statement is a Data Definition Language (DDL) command used to permanently remove existing database objects.

Database objects include:

* Databases.
* Schemas.
* Tables.
* Views.
* Indexes.
* Sequences.
* Functions.
* Procedures.
* Types.

For example, during application development, you may need to remove:

* An obsolete table.
* An unused database.
* An outdated schema.
* An unnecessary index.
* A deprecated view.
* An unused database function.

PostgreSQL provides different `DROP` commands for removing these objects.

# 🗁 What Is DROP?

`DROP` removes an existing database object and its definition.

General syntax:

```sql
DROP object_type object_name;
```

Examples:

```sql
DROP TABLE users;

DROP DATABASE ecommerce;

DROP SCHEMA inventory;

DROP INDEX idx_users_email;
```

Unlike `DELETE`, which removes records from a table, `DROP` removes the database object itself.

# 🗁 DROP TABLE

`DROP TABLE` removes an existing table from the database.

Syntax:

```sql
DROP TABLE table_name;
```

Example:

```sql
DROP TABLE users;
```

This removes the `users` table, including its structure and stored records.

You can also remove a table inside a specific schema:

```sql
DROP TABLE inventory.products;
```

**Important:** Dropping a table removes its data, indexes, constraints, triggers, and other table-owned objects.

# 🗁 DROP TABLE IF EXISTS

PostgreSQL supports `IF EXISTS` to avoid an error when the specified table does not exist.

Example:

```sql
DROP TABLE IF EXISTS users;
```

If the table exists, PostgreSQL removes it.

If it does not exist, PostgreSQL emits a notice instead of an error.

This is useful in repeatable database scripts and cleanup operations.

You can also remove multiple tables in one statement:

```sql
DROP TABLE users, products, orders;
```

With `IF EXISTS`:

```sql
DROP TABLE IF EXISTS users, products, orders;
```

Each table is removed if it exists.

# 🗁 DROP TABLE CASCADE and RESTRICT

A table may have dependencies involving other database objects.

PostgreSQL provides two dependency behaviors.

**RESTRICT**

Prevents dropping an object when dependent objects exist.

```sql
DROP TABLE categories RESTRICT;
```

This is the default behavior.

For example, if another table has a foreign key referencing `categories`, PostgreSQL may reject the operation.

**CASCADE**

Removes the specified object and dependent objects.

```sql
DROP TABLE categories CASCADE;
```

If other objects depend on `categories`, PostgreSQL also removes those dependent objects.

For example:

```sql
DROP TABLE categories CASCADE;
```

This may remove foreign key constraints in other tables that reference `categories`.

It can also remove dependent views and other database objects.

**Important:** `CASCADE` does not necessarily remove every object that has any indirect relationship with the table. PostgreSQL follows its dependency rules to determine what must be removed.

Use `CASCADE` only when the dependent-object removals are intentional.

# 🗁 DROP DATABASE

`DROP DATABASE` removes an entire PostgreSQL database.

Syntax:

```sql
DROP DATABASE database_name;
```

Example:

```sql
DROP DATABASE ecommerce;
```

This permanently removes the database and its contents, including:

* Tables.
* Schemas.
* Views.
* Indexes.
* Functions.
* Sequences.
* Stored records.

**Important PostgreSQL considerations:**

* You cannot drop the database to which you are currently connected.
* You must have appropriate ownership or superuser privileges.
* Other active connections can prevent the database from being dropped.
* The operation cannot be executed inside a transaction block.

Connect to another database before removing the target database.

For example, connect to the default `postgres` database:

```bash
psql -U postgres -d postgres
```

Then execute:

```sql
DROP DATABASE ecommerce;
```

# 🗁 DROP DATABASE IF EXISTS

Use `IF EXISTS` to avoid an error when the database does not exist.

Example:

```sql
DROP DATABASE IF EXISTS ecommerce;
```

This removes the database if it exists.

PostgreSQL also supports:

```sql
DROP DATABASE ecommerce WITH (FORCE);
```

`FORCE` attempts to terminate existing connections and drop the database.

However, it cannot succeed in every situation. For example, prepared transactions, active logical replication slots, or subscriptions may prevent the operation.

You can combine the options:

```sql
DROP DATABASE IF EXISTS ecommerce WITH (FORCE);
```

Use this carefully because active sessions may be disconnected and their work interrupted.

# 🗁 DROP SCHEMA

`DROP SCHEMA` removes an existing schema.

Syntax:

```sql
DROP SCHEMA schema_name;
```

Example:

```sql
DROP SCHEMA inventory;
```

A schema containing objects cannot normally be dropped using the default RESTRICT behavior.

PostgreSQL supports two options.

**RESTRICT**

```sql
DROP SCHEMA inventory RESTRICT;
```

Prevents removal when the schema contains objects.

**CASCADE**

```sql
DROP SCHEMA inventory CASCADE;
```

Removes the schema and its contained objects.

For example, if `inventory` contains:

```text
inventory
├── products
├── categories
├── product_summary
└── product_sequence
```

Dropping the schema with CASCADE removes the schema and its contained objects, along with dependent objects that PostgreSQL determines must also be removed.

# 🗁 DROP SCHEMA IF EXISTS

Use `IF EXISTS` to avoid an error if the schema does not exist.

Example:

```sql
DROP SCHEMA IF EXISTS inventory;
```

Remove a schema and its objects:

```sql
DROP SCHEMA IF EXISTS inventory CASCADE;
```

This is useful when cleaning up development environments or removing obsolete application modules.

# 🗁 DROP VIEW

`DROP VIEW` removes an existing view.

Syntax:

```sql
DROP VIEW view_name;
```

Example:

```sql
DROP VIEW active_users;
```

This removes the view definition.

A regular view does not contain a separate copy of its underlying query result, so dropping it does not delete the original table records.

You can remove multiple views:

```sql
DROP VIEW active_users, customer_orders;
```

Use `IF EXISTS`:

```sql
DROP VIEW IF EXISTS active_users;
```

**Handling dependent views**

A view may be referenced by another view.

Use RESTRICT to prevent removal when dependent objects exist:

```sql
DROP VIEW active_users RESTRICT;
```

Use CASCADE to remove dependent objects:

```sql
DROP VIEW active_users CASCADE;
```

# 🗁 DROP MATERIALIZED VIEW

A materialized view stores the result of a query.

Use `DROP MATERIALIZED VIEW` to remove it.

Example:

```sql
DROP MATERIALIZED VIEW product_summary;
```

This removes the materialized view and its stored result.

Use `IF EXISTS`:

```sql
DROP MATERIALIZED VIEW IF EXISTS product_summary;
```

You can also specify dependency behavior:

```sql
DROP MATERIALIZED VIEW product_summary CASCADE;
```

Dropping a materialized view does not remove its underlying source tables.

# 🗁 DROP INDEX

An index is a database object used to improve data retrieval performance.

Use `DROP INDEX` to remove an existing index.

Syntax:

```sql
DROP INDEX index_name;
```

Example:

```sql
DROP INDEX idx_users_email;
```

Remove an index inside a schema:

```sql
DROP INDEX inventory.idx_products_category;
```

Use `IF EXISTS`:

```sql
DROP INDEX IF EXISTS idx_users_email;
```

Remove multiple indexes:

```sql
DROP INDEX idx_users_email, idx_orders_created_at;
```

**Important:** Removing an index can affect query performance.

Before removing an index, investigate:

* Which queries use it.
* Whether it supports a UNIQUE constraint.
* Whether it supports a primary key.
* Whether it is used by a foreign key-related workload.
* Whether another index provides equivalent coverage.

An index that supports a PRIMARY KEY or UNIQUE constraint generally cannot be dropped independently. The associated constraint must be handled instead.

# 🗁 DROP INDEX CONCURRENTLY

PostgreSQL supports `DROP INDEX CONCURRENTLY` for removing an index while minimizing interference with concurrent table operations.

Example:

```sql
DROP INDEX CONCURRENTLY idx_users_email;
```

This is particularly useful for large production tables.

Important limitations:

* It cannot run inside a transaction block.
* It cannot remove an index that supports a PRIMARY KEY or UNIQUE constraint.
* It cannot remove multiple indexes in a single statement.
* It may require additional work if an earlier concurrent index operation was interrupted.

For example:

```sql
DROP INDEX CONCURRENTLY IF EXISTS idx_users_email;
```

This attempts to remove the index without using the ordinary blocking behavior.

# 🗁 DROP SEQUENCE

A sequence generates numeric values.

Use `DROP SEQUENCE` to remove an existing sequence.

Example:

```sql
DROP SEQUENCE order_number_seq;
```

Use `IF EXISTS`:

```sql
DROP SEQUENCE IF EXISTS order_number_seq;
```

Remove multiple sequences:

```sql
DROP SEQUENCE order_number_seq, invoice_number_seq;
```

A sequence may be owned by an identity or serial-style column.

In that case, PostgreSQL dependencies may prevent independent removal.

When dropping an entire table, its owned sequence is normally removed with the table.

# 🗁 DROP FUNCTION

PostgreSQL allows users to remove existing functions.

Syntax:

```sql
DROP FUNCTION function_name(argument_types);
```

Example:

```sql
DROP FUNCTION calculate_total(INTEGER, NUMERIC);
```

The argument types identify the function signature.

This is important because PostgreSQL supports function overloading.

For example:

```sql
CREATE FUNCTION calculate_total(INTEGER, NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT $1 * $2;
$$;
```

Another function can have the same name but different argument types.

```sql
CREATE FUNCTION calculate_total(NUMERIC, NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT $1 * $2;
$$;
```

To remove a particular function, specify its exact signature.

Use `IF EXISTS`:

```sql
DROP FUNCTION IF EXISTS calculate_total(INTEGER, NUMERIC);
```

# 🗁 DROP PROCEDURE

Use `DROP PROCEDURE` to remove an existing stored procedure.

Example:

```sql
DROP PROCEDURE archive_old_orders();
```

For procedures with parameters:

```sql
DROP PROCEDURE process_payment(BIGINT, NUMERIC);
```

Use `IF EXISTS`:

```sql
DROP PROCEDURE IF EXISTS archive_old_orders();
```

A procedure and a function are different PostgreSQL objects. Use the corresponding DROP command for each.

# 🗁 DROP TRIGGER

A trigger is associated with a table or view.

To remove a trigger, specify its name and the table or view on which it was created.

Syntax:

```sql
DROP TRIGGER trigger_name
ON table_name;
```

Example:

```sql
DROP TRIGGER trg_users_updated_at
ON users;
```

Use `IF EXISTS`:

```sql
DROP TRIGGER IF EXISTS trg_users_updated_at
ON users;
```

**Important:** Dropping a trigger does not automatically remove the trigger function it invokes.

If the function is no longer needed, remove it separately after checking its dependencies.

# 🗁 DROP TYPE

PostgreSQL supports user-defined types such as ENUM types.

Use `DROP TYPE` to remove an existing type.

Example:

```sql
DROP TYPE order_status;
```

Use `IF EXISTS`:

```sql
DROP TYPE IF EXISTS order_status;
```

If the type is used by a table column or another database object, PostgreSQL may prevent its removal.

You can use CASCADE when dependent objects should also be removed:

```sql
DROP TYPE order_status CASCADE;
```

This may remove dependent columns or other objects.

# 🗁 DROP DOMAIN

A domain is a user-defined type based on an existing data type, optionally with constraints.

Example domain:

```sql
CREATE DOMAIN positive_price AS NUMERIC(10, 2)
CHECK (VALUE >= 0);
```

Remove the domain:

```sql
DROP DOMAIN positive_price;
```

Use `IF EXISTS`:

```sql
DROP DOMAIN IF EXISTS positive_price;
```

If dependent objects exist, PostgreSQL applies its normal dependency rules.

# 🗁 DROP OWNED

PostgreSQL provides `DROP OWNED` to remove objects owned by a specified role in the current database.

Example:

```sql
DROP OWNED BY old_app_user;
```

This can remove objects owned by that role and revoke privileges granted to it.

It is commonly used as part of role cleanup.

**Important:** `DROP OWNED` can remove many objects, not just one table or schema.

Review the role's ownership and privileges before executing it.

# 🗁 DROP OWNED and DROP ROLE

A role cannot be removed while it still owns database objects or has certain remaining privileges.

A typical cleanup sequence is:

```sql
REASSIGN OWNED BY old_app_user TO postgres;

DROP OWNED BY old_app_user;

DROP ROLE old_app_user;
```

The exact cleanup process depends on the objects and privileges involved.

If the role owns objects in multiple databases, cleanup may need to be performed in each relevant database.

# 🗁 DROP vs DELETE vs TRUNCATE

These commands have different purposes.

| Feature | DROP | DELETE | TRUNCATE |
| --- | --- | --- | --- |
| Purpose | Removes an object | Removes rows | Removes all rows efficiently |
| Table structure | Removed | Preserved | Preserved |
| WHERE condition | No | Yes | No |
| Can remove selected rows | No | Yes | No |
| Supports rollback in PostgreSQL transactions | Yes | Yes | Yes |
| Removes table indexes | Yes, with table | No | No |
| Typical use | Remove obsolete objects | Remove specific records | Empty a table |

**DROP example:**

```sql
DROP TABLE users;
```

Removes the table itself.

**DELETE example:**

```sql
DELETE FROM users
WHERE active = FALSE;
```

Removes matching records but preserves the table.

**TRUNCATE example:**

```sql
TRUNCATE TABLE users;
```

Removes all records while preserving the table structure.

These operations should not be confused because their effects are fundamentally different.

# 🗁 DROP and Transaction Behavior

PostgreSQL supports transactional DDL for many DROP operations.

For example:

```sql
BEGIN;

DROP TABLE temporary_data;

ROLLBACK;
```

If the transaction is rolled back, the table removal is undone.

Likewise:

```sql
BEGIN;

DROP TABLE temporary_data;

COMMIT;
```

The table removal becomes permanent.

However, not every DROP operation can run inside a transaction block.

For example:

* `DROP DATABASE` cannot run inside a transaction block.
* `DROP INDEX CONCURRENTLY` cannot run inside a transaction block.

Always check the specific command's PostgreSQL documentation when designing migrations.

# 🗁 Dependency Management

Database objects frequently depend on other objects.

For example:

```text
customers
   │
   ├── orders
   │     │
   │     └── order_items
   │
   └── customer_summary (view)
```

Here:

* `orders` references `customers`.
* `order_items` may reference `orders`.
* `customer_summary` may depend on both tables.

Dropping a referenced table can fail because dependent objects exist.

A dependency-aware removal strategy might be:

```sql
DROP VIEW IF EXISTS customer_summary;

DROP TABLE IF EXISTS order_items;

DROP TABLE IF EXISTS orders;

DROP TABLE IF EXISTS customers;
```

This removes dependent objects before their dependencies.

Another option is to use CASCADE when removing the entire dependency tree is intentional.

Understanding dependencies is important when maintaining production databases.

# 🗁 Checking Objects Before Dropping Them

Before removing a database object, inspect its existence and dependencies.

In PostgreSQL, `psql` provides useful meta-commands.

List databases:

```text
\l
```

List schemas:

```text
\dn
```

List tables:

```text
\dt
```

List tables in a specific schema:

```text
\dt inventory.*
```

Describe a table:

```text
\d customers
```

List views:

```text
\dv
```

List indexes:

```text
\di
```

List functions:

```text
\df
```

These commands help identify objects before performing destructive operations.

# 🗁 Practical E-Commerce Cleanup Example

Suppose an e-commerce application has an obsolete reporting module.

Its database objects include:

```text
reporting
├── monthly_sales
├── customer_summary
├── sales_report_view
└── report_sequence
```

You can inspect the schema:

```sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'reporting';
```

Inspect its tables:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'reporting';
```

Remove an individual view:

```sql
DROP VIEW IF EXISTS reporting.sales_report_view;
```

Remove an individual sequence:

```sql
DROP SEQUENCE IF EXISTS reporting.report_sequence;
```

Remove the schema and its remaining objects:

```sql
DROP SCHEMA IF EXISTS reporting CASCADE;
```

This is appropriate when the entire reporting module is intentionally being retired.

# 🗁 Common Mistakes

**Confusing DROP with DELETE**

`DROP TABLE` removes the table itself, not just its records.

Use DELETE when the table must remain available.

**Dropping a database while connected to it**

PostgreSQL does not allow a database to be dropped from a session connected to that database.

Connect to another database first.

**Using CASCADE without reviewing dependencies**

CASCADE can remove additional objects beyond the one explicitly named.

Inspect dependencies before using it.

**Assuming IF EXISTS validates an object's structure**

`IF EXISTS` only avoids errors when an object is missing. It does not validate the object's definition.

**Dropping an index without checking its purpose**

Some indexes support primary keys and unique constraints.

Removing an important index can affect data integrity or query performance.

**Forgetting function signatures**

PostgreSQL allows overloaded functions.

Specify the correct argument types when dropping a function.

**Dropping a trigger but forgetting its function**

The trigger and trigger function are separate objects.

Remove each separately when both are no longer needed.

**Ignoring application dependencies**

An application may still reference a table or view even after it is removed from the database.

Coordinate database cleanup with application changes.

**Using DROP in production without a migration plan**

Destructive operations should be reviewed, tested, and tracked through version-controlled migrations.

# 🗁 Practical Exercises

Use the PostgreSQL e-commerce database from the previous documents.

**Exercise: Table Removal**

* Create a temporary test table.
* Drop the test table.
* Drop a nonexistent table using `IF EXISTS`.
* Drop multiple test tables in one statement.

**Exercise: Schema Removal**

* Create a schema named `test_inventory`.
* Create two tables inside it.
* Try dropping the schema using RESTRICT.
* Drop the schema using CASCADE.
* Observe the difference.

**Exercise: View Removal**

* Create a view based on the customers table.
* Drop the view.
* Try dropping a nonexistent view with `IF EXISTS`.

**Exercise: Index Removal**

* Create an index on a product name.
* Drop the index.
* Create another index.
* Remove it using `DROP INDEX IF EXISTS`.

**Exercise: Function and Procedure Removal**

* Create a function that calculates a product total.
* Create another overloaded function with a different signature.
* Drop only one function.
* Create a stored procedure.
* Remove the procedure.

**Exercise: Dependency Management**

* Create a parent table and a child table with a foreign key.
* Attempt to drop the parent table using RESTRICT.
* Observe the dependency error.
* Remove the child table first.
* Drop the parent table.
* Repeat the experiment using CASCADE in a separate test environment.

**Exercise: Transactional DROP**

* Create a test table.
* Begin a transaction.
* Drop the table.
* Roll back the transaction.
* Verify that the table exists again.
* Repeat the experiment and commit instead.

# 🗁 Knowledge Check

* What is the purpose of the DROP statement?
* What is the difference between DROP and DELETE?
* What happens when a table is dropped?
* What does `IF EXISTS` do?
* What is the difference between RESTRICT and CASCADE?
* How do you remove a PostgreSQL database?
* Why must you connect to another database before dropping the target database?
* What does `DROP SCHEMA ... CASCADE` do?
* What is the difference between DROP VIEW and DROP MATERIALIZED VIEW?
* How do you remove an index?
* What is the purpose of `DROP INDEX CONCURRENTLY`?
* Why must you specify argument types when dropping overloaded functions?
* How do you remove a trigger?
* Does dropping a trigger also remove its trigger function?
* What is the purpose of DROP OWNED?
* Can most PostgreSQL DROP operations be rolled back?
* Which DROP operations cannot run inside a transaction block?
* Why should dependencies be checked before dropping objects?
* What is the difference between DROP, DELETE, and TRUNCATE?
* What should be considered before executing DROP in production?

# 🗁 Key Takeaways

* `DROP` is a DDL command used to remove database objects.
* `DROP TABLE` removes a table and its associated objects.
* `DROP DATABASE` removes an entire database.
* `DROP SCHEMA` removes a schema.
* `DROP VIEW` removes a regular view.
* `DROP MATERIALIZED VIEW` removes a materialized view.
* `DROP INDEX` removes an index.
* `DROP SEQUENCE` removes a sequence.
* `DROP FUNCTION` removes a function.
* `DROP PROCEDURE` removes a procedure.
* `DROP TRIGGER` removes a trigger.
* `DROP TYPE` removes a user-defined type.
* `IF EXISTS` avoids errors when an object does not exist.
* `RESTRICT` prevents removal when dependencies exist.
* `CASCADE` removes dependent objects according to PostgreSQL dependency rules.
* Many PostgreSQL DROP operations support transactions.
* Database removal and concurrent index removal have transaction restrictions.
* Always inspect dependencies before destructive operations.
* Production database cleanup should be planned and version-controlled.

# 🗁 Further Reading

* [PostgreSQL Documentation — DROP TABLE](https://www.postgresql.org/docs/current/sql-droptable.html)
* [PostgreSQL Documentation — DROP DATABASE](https://www.postgresql.org/docs/current/sql-dropdatabase.html)
* [PostgreSQL Documentation — DROP SCHEMA](https://www.postgresql.org/docs/current/sql-dropschema.html)
* [PostgreSQL Documentation — DROP VIEW](https://www.postgresql.org/docs/current/sql-dropview.html)
* [PostgreSQL Documentation — DROP MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-dropmaterializedview.html)
* [PostgreSQL Documentation — DROP INDEX](https://www.postgresql.org/docs/current/sql-dropindex.html)
* [PostgreSQL Documentation — DROP SEQUENCE](https://www.postgresql.org/docs/current/sql-dropsequence.html)
* [PostgreSQL Documentation — DROP FUNCTION](https://www.postgresql.org/docs/current/sql-dropfunction.html)
* [PostgreSQL Documentation — DROP PROCEDURE](https://www.postgresql.org/docs/current/sql-dropprocedure.html)
* [PostgreSQL Documentation — DROP TRIGGER](https://www.postgresql.org/docs/current/sql-droptrigger.html)
* [PostgreSQL Documentation — Dependency Tracking](https://www.postgresql.org/docs/current/ddl-depend.html)
