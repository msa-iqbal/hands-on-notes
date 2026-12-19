# SQL ALTER Statement

The `ALTER` statement is a Data Definition Language (DDL) command used to modify the structure or definition of existing database objects.

In database development, requirements change over time. An application may need additional columns, modified data types, new constraints, or renamed tables.

Instead of recreating an entire table, SQL provides `ALTER` statements to modify existing database structures.

For example, an e-commerce application may need to:

* Add a phone number column to the customers table.
* Change the maximum length of a product name.
* Add a foreign key to an existing table.
* Rename a column.
* Add an index.
* Change a column's default value.
* Add a new schema.

PostgreSQL provides several `ALTER` commands for these operations.

# 🗁 What Is ALTER?

`ALTER` modifies an existing database object.

General syntax:

```sql
ALTER object_type object_name
    modification;
```

Examples:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(20);
```

```sql
ALTER TABLE products
RENAME COLUMN name TO product_name;
```

```sql
ALTER TABLE orders
ADD COLUMN status VARCHAR(30) DEFAULT 'pending';
```

Unlike `CREATE`, which creates new objects, `ALTER` changes objects that already exist.

# 🗁 ALTER TABLE

`ALTER TABLE` is used to modify an existing table's structure.

Common operations include:

* Adding columns.
* Modifying column data types.
* Renaming columns.
* Renaming tables.
* Removing columns.
* Adding constraints.
* Removing constraints.
* Changing default values.
* Changing column nullability.

Syntax:

```sql
ALTER TABLE table_name
    action;
```

Example:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(20);
```

This adds a new `phone` column to the existing `users` table.

# 🗁 Adding a Column

Use `ADD COLUMN` to add a new column to an existing table.

Syntax:

```sql
ALTER TABLE table_name
ADD COLUMN column_name data_type;
```

Example:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(20);
```

Add multiple columns:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(20),
ADD COLUMN address TEXT,
ADD COLUMN date_of_birth DATE;
```

You can also specify constraints and default values.

```sql
ALTER TABLE users
ADD COLUMN active BOOLEAN NOT NULL DEFAULT TRUE;
```

PostgreSQL fills existing rows with the default value for this new column.

For a non-volatile default expression, PostgreSQL can often add the column without rewriting every existing row. However, adding a column or constraint can still require locks and validation work.

**Important:** Adding a `NOT NULL` column without a default to a populated table is not possible unless the existing rows can satisfy the constraint. Plan the migration accordingly.

# 🗁 Adding a Column with IF NOT EXISTS

PostgreSQL supports `IF NOT EXISTS` when adding a column.

Example:

```sql
ALTER TABLE users
ADD COLUMN IF NOT EXISTS phone VARCHAR(20);
```

If the column already exists, PostgreSQL skips the addition and emits a notice.

This is useful for repeatable scripts.

However, `IF NOT EXISTS` does not verify whether the existing column has the expected data type, default value, or constraints.

# 🗁 Changing a Column Data Type

Use `ALTER COLUMN ... TYPE` to change a column's data type.

Syntax:

```sql
ALTER TABLE table_name
ALTER COLUMN column_name TYPE new_data_type;
```

Example:

```sql
ALTER TABLE users
ALTER COLUMN phone TYPE VARCHAR(30);
```

This changes the maximum declared length of the `phone` column.

Another example:

```sql
ALTER TABLE products
ALTER COLUMN price TYPE NUMERIC(12, 2);
```

This changes the precision of the price column.

**Using USING for data conversion**

Sometimes PostgreSQL cannot automatically convert existing values into the new data type.

Use `USING` to specify an expression for conversion.

Example:

```sql
ALTER TABLE users
ALTER COLUMN age TYPE TEXT
USING age::TEXT;
```

This converts existing integer values into text.

Another example:

```sql
ALTER TABLE products
ALTER COLUMN price TYPE INTEGER
USING ROUND(price)::INTEGER;
```

This rounds existing decimal prices before converting them into integers.

**Important considerations:**

* Data conversion may fail if existing values cannot be converted.
* Some type changes require rewriting the table.
* Type changes can acquire strong locks.
* Dependent indexes, constraints, views, and application queries may be affected.
* Test migrations with production-like data before deployment.

# 🗁 Renaming a Column

Use `RENAME COLUMN` to change a column's name.

Syntax:

```sql
ALTER TABLE table_name
RENAME COLUMN old_name TO new_name;
```

Example:

```sql
ALTER TABLE users
RENAME COLUMN name TO full_name;
```

The column is now named `full_name`.

Existing data remains in the same column.

Another example:

```sql
ALTER TABLE products
RENAME COLUMN price TO unit_price;
```

**Important:** Renaming a column does not automatically update references to its old name in application code, SQL queries, or external systems.

Review dependent views, functions, queries, and application code when renaming columns.

# 🗁 Renaming a Table

Use `RENAME TO` to change a table's name.

Syntax:

```sql
ALTER TABLE old_table_name
RENAME TO new_table_name;
```

Example:

```sql
ALTER TABLE users
RENAME TO customers;
```

The table is now named `customers`.

For tables inside schemas:

```sql
ALTER TABLE sales.orders
RENAME TO customer_orders;
```

The schema remains `sales`.

# 🗁 Changing a Column Default

Use `ALTER COLUMN ... SET DEFAULT` to define a new default value.

Example:

```sql
ALTER TABLE users
ALTER COLUMN active SET DEFAULT TRUE;
```

Now, new rows receive `TRUE` when the `active` column is omitted.

Change a timestamp default:

```sql
ALTER TABLE users
ALTER COLUMN created_at SET DEFAULT CURRENT_TIMESTAMP;
```

You can also remove an existing default:

```sql
ALTER TABLE users
ALTER COLUMN active DROP DEFAULT;
```

**Important:** Changing a default does not update existing records. It affects future inserts that omit the column or explicitly use the `DEFAULT` keyword.

# 🗁 Changing NOT NULL

Use `SET NOT NULL` to require a column to contain a value.

Example:

```sql
ALTER TABLE users
ALTER COLUMN email SET NOT NULL;
```

PostgreSQL verifies that existing rows do not contain NULL values.

If NULL values exist, the operation fails.

Before applying the constraint, inspect the data:

```sql
SELECT *
FROM users
WHERE email IS NULL;
```

You can remove the NOT NULL requirement using:

```sql
ALTER TABLE users
ALTER COLUMN email DROP NOT NULL;
```

This allows the column to contain NULL values again.

**Migration consideration:** Before applying `SET NOT NULL` to a large production table, validate and clean existing data. A staged migration may reduce deployment risk.

# 🗁 Adding Constraints

Constraints enforce rules on table data.

PostgreSQL allows constraints to be added after a table has been created.

Common constraints include:

* PRIMARY KEY.
* FOREIGN KEY.
* UNIQUE.
* CHECK.
* NOT NULL.

The first four can be added using `ADD CONSTRAINT`. `NOT NULL` is managed using `ALTER COLUMN`.

**Adding a PRIMARY KEY**

```sql
ALTER TABLE users
ADD CONSTRAINT pk_users
PRIMARY KEY (id);
```

The existing data must satisfy the primary key requirements:

* Values must be unique.
* Values must not be NULL.

**Adding a UNIQUE constraint**

```sql
ALTER TABLE users
ADD CONSTRAINT uq_users_email
UNIQUE (email);
```

This prevents duplicate non-NULL email values.

**Adding a CHECK constraint**

```sql
ALTER TABLE products
ADD CONSTRAINT chk_products_price
CHECK (price >= 0);
```

This prevents future records and modifications from storing negative prices.

**Adding a FOREIGN KEY**

```sql
ALTER TABLE products
ADD CONSTRAINT fk_products_category
FOREIGN KEY (category_id)
REFERENCES categories(id);
```

This requires every non-NULL `category_id` value to reference an existing category.

**Important:** Adding constraints generally validates existing rows. If existing records violate the new rule, PostgreSQL rejects the operation.

# 🗁 Adding a Foreign Key with Referential Actions

Foreign keys can define what happens when a referenced row is updated or deleted.

Example:

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_customer
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE RESTRICT
ON UPDATE CASCADE;
```

Common referential actions:

| Action | Behavior |
| --- | --- |
| `NO ACTION` | Checks the constraint at its defined checking time |
| `RESTRICT` | Prevents the referenced operation immediately |
| `CASCADE` | Propagates the update or deletion |
| `SET NULL` | Sets referencing columns to NULL |
| `SET DEFAULT` | Sets referencing columns to their default values |

For example:

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_customer
FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE CASCADE;
```

Deleting a customer also deletes associated orders.

Use cascading behavior only when it matches the application's data ownership and retention requirements.

# 🗁 Adding Constraints Without Immediate Validation

For large tables, validating a new constraint can be expensive.

PostgreSQL supports `NOT VALID` for foreign key and CHECK constraints.

Example:

```sql
ALTER TABLE products
ADD CONSTRAINT chk_products_price
CHECK (price >= 0)
NOT VALID;
```

This creates the constraint without immediately checking all existing rows.

New inserts and updates must satisfy the constraint.

Validate existing records later:

```sql
ALTER TABLE products
VALIDATE CONSTRAINT chk_products_price;
```

This separates constraint creation from validation.

It can be useful for large production tables where reducing the impact of a migration is important.

# 🗁 Renaming a Constraint

Use `RENAME CONSTRAINT` to change a constraint's name.

Syntax:

```sql
ALTER TABLE table_name
RENAME CONSTRAINT old_name TO new_name;
```

Example:

```sql
ALTER TABLE users
RENAME CONSTRAINT users_email_key
TO uq_users_email;
```

The constraint's behavior remains unchanged.

Renaming constraints can make database structures easier to understand and maintain.

# 🗁 Removing a Constraint

Use `DROP CONSTRAINT` to remove an existing constraint.

Example:

```sql
ALTER TABLE users
DROP CONSTRAINT uq_users_email;
```

This removes the UNIQUE constraint.

Another example:

```sql
ALTER TABLE products
DROP CONSTRAINT fk_products_category;
```

This removes the foreign key relationship.

You can use `IF EXISTS`:

```sql
ALTER TABLE users
DROP CONSTRAINT IF EXISTS uq_users_email;
```

**Important:** Removing a constraint changes the integrity rules enforced by the database. Verify that the application no longer depends on the rule before removing it.

# 🗁 Removing a Column

Use `DROP COLUMN` to remove a column from a table.

Syntax:

```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```

Example:

```sql
ALTER TABLE users
DROP COLUMN phone;
```

PostgreSQL removes the `phone` column.

Use `IF EXISTS` to avoid an error if the column does not exist:

```sql
ALTER TABLE users
DROP COLUMN IF EXISTS phone;
```

**Handling dependent objects**

A column may be referenced by other database objects.

PostgreSQL supports two dependency behaviors:

`RESTRICT` prevents removal when dependent objects exist. This is the default behavior.

```sql
ALTER TABLE users
DROP COLUMN phone RESTRICT;
```

`CASCADE` also removes dependent objects.

```sql
ALTER TABLE users
DROP COLUMN phone CASCADE;
```

Use `CASCADE` carefully because it may remove views and other dependent objects.

# 🗁 Changing a Column's Position

PostgreSQL does not provide a direct `ALTER TABLE` operation to move an existing column to a different physical position.

Column order is normally determined when the table is created.

When retrieving data, specify the desired order explicitly:

```sql
SELECT
    name,
    email,
    id
FROM users;
```

This controls the result column order without changing the underlying table structure.

Avoid rebuilding a production table solely to change physical column order.

# 🗁 ALTER TABLE and Schema Organization

PostgreSQL allows tables to be moved between schemas.

Use `SET SCHEMA`.

Syntax:

```sql
ALTER TABLE table_name
SET SCHEMA new_schema;
```

Example:

```sql
ALTER TABLE products
SET SCHEMA inventory;
```

The table is moved into the `inventory` schema.

You can also move a table between schemas using a fully qualified name:

```sql
ALTER TABLE public.products
SET SCHEMA inventory;
```

The new reference becomes:

```sql
SELECT *
FROM inventory.products;
```

Moving a table does not copy its records into another table. It changes the schema that owns the table.

# 🗁 ALTER SCHEMA

`ALTER SCHEMA` modifies an existing schema.

One common operation is renaming a schema.

Syntax:

```sql
ALTER SCHEMA old_name
RENAME TO new_name;
```

Example:

```sql
ALTER SCHEMA inventory
RENAME TO product_catalog;
```

The schema is now named `product_catalog`.

You can also change its owner:

```sql
ALTER SCHEMA inventory
OWNER TO app_user;
```

The new owner must be an appropriate role.

# 🗁 ALTER DATABASE

`ALTER DATABASE` modifies database-level settings and properties.

Example:

```sql
ALTER DATABASE ecommerce
RENAME TO ecommerce_production;
```

This renames the database.

Change the database owner:

```sql
ALTER DATABASE ecommerce
OWNER TO app_user;
```

Set a database-specific configuration parameter:

```sql
ALTER DATABASE ecommerce
SET timezone TO 'UTC';
```

The setting applies to new sessions connecting to the database.

Remove a database-specific setting:

```sql
ALTER DATABASE ecommerce
RESET timezone;
```

**Important PostgreSQL considerations:**

* You cannot rename the database to which you are currently connected.
* Database renaming requires appropriate ownership or privileges.
* Database configuration settings do not necessarily affect existing sessions.
* Some database properties cannot be changed after creation.

# 🗁 ALTER INDEX

PostgreSQL provides `ALTER INDEX` for modifying existing indexes.

For example, rename an index:

```sql
ALTER INDEX idx_users_email
RENAME TO idx_customers_email;
```

Move an index to another schema:

```sql
ALTER INDEX idx_users_email
SET SCHEMA users;
```

Change an index tablespace:

```sql
ALTER INDEX idx_users_email
SET TABLESPACE fast_storage;
```

Index modification and maintenance are explored further in the Indexing section.

# 🗁 ALTER SEQUENCE

PostgreSQL supports modifying existing sequences using `ALTER SEQUENCE`.

Example:

```sql
ALTER SEQUENCE order_number_seq
INCREMENT BY 5;
```

This changes the sequence increment.

Other supported options include:

```sql
ALTER SEQUENCE order_number_seq
RESTART WITH 1000;
```

This changes the value from which subsequent sequence generation restarts.

You can also modify minimum and maximum values:

```sql
ALTER SEQUENCE order_number_seq
MINVALUE 1000
MAXVALUE 999999;
```

Be careful when changing sequence values because existing application records may depend on the current sequence state.

# 🗁 ALTER TYPE

PostgreSQL supports `ALTER TYPE` for modifying user-defined types.

For example, an ENUM type can receive an additional value.

Create an ENUM type:

```sql
CREATE TYPE order_status AS ENUM (
    'pending',
    'processing',
    'completed'
);
```

Add a new value:

```sql
ALTER TYPE order_status
ADD VALUE 'cancelled';
```

This allows columns using `order_status` to store the new value.

ENUM values are useful when a set of permitted values is relatively stable.

# 🗁 ALTER TABLE: Multiple Operations

PostgreSQL allows several table modifications in one statement.

Example:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(20),
ADD COLUMN address TEXT,
ALTER COLUMN active SET DEFAULT TRUE;
```

This adds two columns and changes the default value of an existing column.

You can also combine supported operations:

```sql
ALTER TABLE products
ADD COLUMN sku VARCHAR(50),
ADD CONSTRAINT uq_products_sku UNIQUE (sku);
```

This creates the new column and adds a uniqueness requirement.

**Important:** If the statement fails, PostgreSQL rolls back the statement's changes.

Combining operations can simplify migrations, but separate statements may be preferable when operations require different lock strategies or deployment stages.

# 🗁 Practical Database Migration Example

Consider an existing e-commerce database.

Initially, the `customers` table looks like this:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

The application now needs additional customer information.

**Add phone and address columns:**

```sql
ALTER TABLE customers
ADD COLUMN phone VARCHAR(20),
ADD COLUMN address TEXT;
```

**Add an account status column:**

```sql
ALTER TABLE customers
ADD COLUMN active BOOLEAN NOT NULL DEFAULT TRUE;
```

**Rename the name column:**

```sql
ALTER TABLE customers
RENAME COLUMN name TO full_name;
```

**Add a creation timestamp:**

```sql
ALTER TABLE customers
ADD COLUMN created_at TIMESTAMPTZ
NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

**Add a phone number uniqueness constraint:**

```sql
ALTER TABLE customers
ADD CONSTRAINT uq_customers_phone UNIQUE (phone);
```

**Create an index for frequently searched email addresses:**

```sql
CREATE INDEX idx_customers_email
ON customers (email);
```

The resulting table has an expanded structure without recreating the entire table.

# 🗁 Safe Schema Migrations

Changing database structures in production requires careful planning.

A schema migration is a controlled change to the database structure.

A migration commonly includes:

* A description of the intended change.
* SQL statements to apply the change.
* A migration version or identifier.
* A record indicating whether the migration has been applied.
* A rollback strategy where practical.

**Example: Adding a mandatory column safely**

Suppose a populated `customers` table needs a mandatory `country` column.

A direct operation such as:

```sql
ALTER TABLE customers
ADD COLUMN country VARCHAR(100) NOT NULL;
```

cannot succeed on a populated table without a suitable default.

A staged migration can be safer:

**Add the column as nullable:**

```sql
ALTER TABLE customers
ADD COLUMN country VARCHAR(100);
```

**Populate existing records:**

```sql
UPDATE customers
SET country = 'Unknown'
WHERE country IS NULL;
```

**Enforce the requirement:**

```sql
ALTER TABLE customers
ALTER COLUMN country SET NOT NULL;
```

This separates structural change, data backfill, and constraint enforcement.

In high-traffic systems, application deployment and migration ordering must also be coordinated.

For example, deploy application code that can handle both old and new schemas before making the new column mandatory.

# 🗁 ALTER TABLE Performance and Locking

Not all schema changes have the same performance characteristics.

Some operations are metadata-only, while others require table scans, rewrites, or stronger locks.

Examples:

| Operation | Typical consideration |
| --- | --- |
| Rename column | Usually a metadata change |
| Rename table | Usually a metadata change |
| Add nullable column without default | Usually inexpensive |
| Add column with a non-volatile default | Often avoids a table rewrite |
| Change data type | May require a table rewrite |
| Add CHECK constraint | Existing rows generally require validation |
| Add FOREIGN KEY | Existing rows generally require validation |
| Add PRIMARY KEY | Requires uniqueness verification and an index |
| Set NOT NULL | Requires verifying existing data |

PostgreSQL's locking behavior depends on the operation and version.

For production systems:

* Test migrations using realistic table sizes.
* Avoid long-running transactions around schema changes.
* Monitor lock waits.
* Consider `lock_timeout` to avoid waiting indefinitely for locks.
* Schedule disruptive migrations appropriately.
* Separate expensive data backfills from schema changes.
* Keep application code compatible during rolling deployments.

Example:

```sql
SET lock_timeout = '5s';

ALTER TABLE customers
ADD COLUMN phone VARCHAR(20);
```

This limits how long the statement waits to acquire a lock.

If the lock cannot be acquired within the configured period, the statement fails rather than waiting indefinitely.

# 🗁 Common Mistakes

**Changing a column type without checking existing values**

Some conversions fail because existing data cannot be converted.

Inspect and validate the data before changing the type.

**Adding NOT NULL to a populated table without preparing the data**

Existing NULL values cause the operation to fail.

Backfill the data before enforcing the constraint.

**Assuming changing a default updates existing records**

A default applies to future inserts that omit the column. It does not automatically modify existing records.

**Removing a column without checking dependencies**

Views, functions, application queries, and other objects may depend on the column.

Review dependencies before removal.

**Using CASCADE without understanding its impact**

`CASCADE` may remove dependent database objects.

Use it only when those removals are intentional.

**Renaming columns without updating application code**

The database may accept the rename while the application continues querying the old name.

Coordinate database and application deployments.

**Changing production tables during peak traffic**

Some operations require significant locks or table rewrites.

Plan migrations around the workload.

**Treating ALTER as a substitute for versioned migrations**

Manual, untracked changes make development, testing, and production environments inconsistent.

Use a migration system to track structural changes.

# 🗁 Practical Exercises

Use PostgreSQL and the e-commerce database created in the previous document.

**Exercise: Add Columns**

* Add `phone` to the customers table.
* Add `address` to the customers table.
* Add `created_at` with a current timestamp default.
* Add `active` with a default value of TRUE.

**Exercise: Modify Columns**

* Increase the maximum length of the customers' email column.
* Change a product description column from `VARCHAR` to `TEXT`.
* Change the default value of an order status column.
* Remove the default value from a column.

**Exercise: Rename Objects**

* Rename `customers.name` to `full_name`.
* Rename the `products` table to `store_products`.
* Rename an existing index.
* Rename a constraint.

**Exercise: Constraints**

* Add a UNIQUE constraint to a product SKU column.
* Add a CHECK constraint requiring product prices to be nonnegative.
* Add a foreign key from orders to customers.
* Add a NOT NULL requirement to a mandatory column.
* Remove a constraint.

**Exercise: Schema Operations**

* Rename the `inventory` schema.
* Move a table from `public` to `inventory`.
* Change the owner of a schema.
* Change a database-specific timezone setting.

**Exercise: Migration Planning**

Imagine a production customers table containing one million records.

The application needs a new mandatory `country` column.

Design a migration that:

* Adds the new column.
* Backfills existing records.
* Allows the application to continue working during deployment.
* Enforces the NOT NULL constraint.
* Minimizes operational disruption.

# 🗁 Knowledge Check

* What is the purpose of the ALTER statement?
* What is the difference between CREATE and ALTER?
* How do you add a new column to an existing table?
* What does `ADD COLUMN IF NOT EXISTS` do?
* How do you change a column's data type?
* What is the purpose of the USING clause?
* How do you rename a column?
* How do you rename a table?
* How do you change a column's default value?
* What is the difference between SET DEFAULT and SET NOT NULL?
* How do you add a primary key to an existing table?
* How do you add a foreign key?
* What is the purpose of `NOT VALID`?
* How do you validate an existing constraint?
* What is the difference between RESTRICT and CASCADE?
* How do you move a table to another schema?
* How do you rename a database?
* What is a schema migration?
* Why can ALTER TABLE operations affect production performance?
* How can you safely add a mandatory column to a populated table?

# 🗁 Key Takeaways

* `ALTER` modifies existing database objects.
* `ALTER TABLE` is used to change table structures.
* `ADD COLUMN` adds new columns.
* `ALTER COLUMN ... TYPE` changes data types.
* `RENAME COLUMN` changes column names.
* `RENAME TO` changes table names.
* `SET DEFAULT` changes a column's default value.
* `SET NOT NULL` enforces mandatory values.
* `ADD CONSTRAINT` adds integrity rules.
* `DROP CONSTRAINT` removes integrity rules.
* `DROP COLUMN` removes a column.
* `SET SCHEMA` moves a table to another schema.
* `ALTER DATABASE` changes database properties.
* `ALTER INDEX` modifies indexes.
* `ALTER SEQUENCE` modifies sequences.
* `ALTER TYPE` modifies user-defined types.
* Production migrations require planning, testing, and careful lock management.
* Versioned migrations help maintain consistency between environments.

# 🗁 Further Reading

* [PostgreSQL Documentation — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL Documentation — ALTER DATABASE](https://www.postgresql.org/docs/current/sql-alterdatabase.html)
* [PostgreSQL Documentation — ALTER SCHEMA](https://www.postgresql.org/docs/current/sql-alterschema.html)
* [PostgreSQL Documentation — ALTER INDEX](https://www.postgresql.org/docs/current/sql-alterindex.html)
* [PostgreSQL Documentation — ALTER SEQUENCE](https://www.postgresql.org/docs/current/sql-altersequence.html)
* [PostgreSQL Documentation — ALTER TYPE](https://www.postgresql.org/docs/current/sql-altertype.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [PostgreSQL Documentation — ALTER TABLE Notes](https://www.postgresql.org/docs/current/sql-altertable.html#SQL-ALTERTABLE-NOTES)
