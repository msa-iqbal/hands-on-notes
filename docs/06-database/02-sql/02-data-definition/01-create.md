# SQL CREATE Statement

The `CREATE` statement is a Data Definition Language (DDL) command used to create database objects.

Database objects include:

* Databases.
* Schemas.
* Tables.
* Indexes.
* Views.
* Sequences.
* Functions.
* Procedures.

Creating database objects is one of the fundamental operations in database development because every application needs a structure for storing and managing data.

For example, an e-commerce application may require:

* A database for the application.
* Schemas for organizing database objects.
* Tables for users, products, orders, and payments.
* Indexes for improving query performance.
* Views for presenting reusable query results.

This document focuses on creating database objects using PostgreSQL.

# 🗁 What Is CREATE?

`CREATE` instructs the database management system to create a new database object.

General syntax:

```sql
CREATE object_type object_name;
```

Examples:

```sql
CREATE DATABASE ecommerce;

CREATE SCHEMA sales;

CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE INDEX idx_users_name
ON users (name);
```

Each statement creates a different type of database object.

# 🗁 CREATE DATABASE

A database is a logical container that stores database objects and their associated data.

In PostgreSQL, `CREATE DATABASE` creates a new database.

Syntax:

```sql
CREATE DATABASE database_name;
```

Example:

```sql
CREATE DATABASE ecommerce;
```

This creates a database named `ecommerce`.

You can create databases with additional configuration options.

```sql
CREATE DATABASE ecommerce
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    CONNECTION LIMIT = 100;
```

Common database creation options:

| Option | Purpose |
| --- | --- |
| `OWNER` | Specifies the database owner |
| `ENCODING` | Specifies character encoding |
| `LC_COLLATE` | Specifies collation behavior |
| `LC_CTYPE` | Specifies character classification behavior |
| `TABLESPACE` | Specifies the default tablespace |
| `CONNECTION LIMIT` | Limits concurrent connections |
| `TEMPLATE` | Specifies the template database |

Example with a specific owner:

```sql
CREATE DATABASE ecommerce
    OWNER app_user;
```

The specified owner must already exist.

**Important PostgreSQL considerations:**

* `CREATE DATABASE` cannot run inside a transaction block.
* The executing role must have the `CREATEDB` privilege or be a superuser.
* The database name must be unique within the PostgreSQL cluster.
* A database cannot be created while connected to another database's transaction.

You can connect to the newly created database using:

```bash
psql -U postgres -d ecommerce
```

In the `psql` interactive terminal, use:

```text
\c ecommerce
```

This connects to the `ecommerce` database.

# 🗁 CREATE SCHEMA

A schema is a logical namespace inside a PostgreSQL database.

Schemas organize database objects such as tables, views, functions, and sequences.

Syntax:

```sql
CREATE SCHEMA schema_name;
```

Example:

```sql
CREATE SCHEMA sales;
```

This creates a schema named `sales`.

You can create multiple schemas to organize different application areas.

```sql
CREATE SCHEMA users;
CREATE SCHEMA inventory;
CREATE SCHEMA sales;
CREATE SCHEMA payments;
```

A possible e-commerce organization:

```text
ecommerce
│
├── public
│
├── users
│   └── customers
│
├── inventory
│   ├── products
│   └── categories
│
├── sales
│   ├── orders
│   └── order_items
│
└── payments
    ├── transactions
    └── payment_methods
```

To create a schema with a specific owner:

```sql
CREATE SCHEMA sales
    AUTHORIZATION postgres;
```

You can create a schema and a table inside it in one statement:

```sql
CREATE SCHEMA inventory
    CREATE TABLE products (
        id BIGINT PRIMARY KEY,
        name VARCHAR(150),
        price NUMERIC(10, 2)
    );
```

PostgreSQL also allows a schema to be created using:

```sql
CREATE SCHEMA IF NOT EXISTS inventory;
```

This prevents an error when the schema already exists.

**Schema qualification**

When a table belongs to a schema, reference it using:

```sql
schema_name.table_name
```

Example:

```sql
SELECT *
FROM inventory.products;
```

Schemas provide logical organization and help manage permissions and naming.

# 🗁 CREATE TABLE

A table stores data in rows and columns.

Each column has a name and a data type that determines what kind of values it can store.

Syntax:

```sql
CREATE TABLE table_name (
    column1 data_type,
    column2 data_type,
    column3 data_type
);
```

Example:

```sql
CREATE TABLE users (
    id BIGINT,
    name VARCHAR(100),
    email VARCHAR(150),
    age INTEGER
);
```

This creates a table named `users` with four columns.

**Understanding the structure:**

| Column | Data type | Purpose |
| --- | --- | --- |
| `id` | BIGINT | User identifier |
| `name` | VARCHAR(100) | User name |
| `email` | VARCHAR(150) | Email address |
| `age` | INTEGER | User age |

The table initially contains no records.

Data can be inserted later using the `INSERT` statement.

# 🗁 Common PostgreSQL Data Types

PostgreSQL provides several built-in data types.

**Numeric types**

| Data type | Description |
| --- | --- |
| `SMALLINT` | Small integer |
| `INTEGER` | Standard integer |
| `BIGINT` | Large integer |
| `NUMERIC(p, s)` | Exact decimal number |
| `DECIMAL(p, s)` | Equivalent to NUMERIC |
| `REAL` | Single-precision floating-point |
| `DOUBLE PRECISION` | Double-precision floating-point |

Example:

```sql
CREATE TABLE products (
    id BIGINT,
    quantity INTEGER,
    price NUMERIC(10, 2),
    rating DOUBLE PRECISION
);
```

For financial amounts, `NUMERIC` is generally preferable because it provides exact decimal arithmetic.

**Character types**

| Data type | Description |
| --- | --- |
| `CHAR(n)` | Fixed-length character string |
| `VARCHAR(n)` | Variable-length string with a limit |
| `TEXT` | Variable-length string without a declared limit |

Example:

```sql
CREATE TABLE customers (
    id BIGINT,
    name VARCHAR(100),
    email VARCHAR(255),
    description TEXT
);
```

**Date and time types**

| Data type | Description |
| --- | --- |
| `DATE` | Calendar date |
| `TIME` | Time of day |
| `TIMESTAMP` | Date and time without time zone |
| `TIMESTAMPTZ` | Timestamp with time zone semantics |
| `INTERVAL` | Duration or time interval |

Example:

```sql
CREATE TABLE events (
    id BIGINT,
    event_date DATE,
    start_time TIME,
    created_at TIMESTAMPTZ
);
```

**Boolean type**

```sql
CREATE TABLE users (
    id BIGINT,
    active BOOLEAN
);
```

A PostgreSQL Boolean column supports:

* `TRUE`
* `FALSE`
* `NULL`

**Other useful PostgreSQL types**

| Data type | Purpose |
| --- | --- |
| `UUID` | Universally unique identifier |
| `JSON` | JSON document storage |
| `JSONB` | Binary JSON representation |
| `BYTEA` | Binary data |
| `INET` | IPv4 or IPv6 address |
| `ARRAY` | Array of values |

Example:

```sql
CREATE TABLE application_settings (
    id UUID,
    preferences JSONB,
    allowed_ips INET[],
    tags TEXT[]
);
```

PostgreSQL data types will be explored further in the PostgreSQL section.

# 🗁 Column Constraints

Constraints enforce rules on data stored in a table.

They help maintain data integrity.

Common constraints include:

| Constraint | Purpose |
| --- | --- |
| `PRIMARY KEY` | Uniquely identifies each row |
| `FOREIGN KEY` | Enforces relationships between tables |
| `UNIQUE` | Prevents duplicate values |
| `NOT NULL` | Prevents NULL values |
| `CHECK` | Enforces a condition |
| `DEFAULT` | Provides a default value |

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    age INTEGER CHECK (age >= 18),
    active BOOLEAN DEFAULT TRUE
);
```

Explanation:

* `PRIMARY KEY` ensures each user has a unique identifier.
* `NOT NULL` requires a name and email.
* `UNIQUE` prevents duplicate email addresses.
* `CHECK` requires the age to be at least 18 when it is not NULL.
* `DEFAULT` assigns `TRUE` when no value is provided for `active`.

**Important:** A `CHECK` constraint generally accepts a condition that evaluates to TRUE or UNKNOWN. Use `NOT NULL` separately when NULL must be prohibited.

# 🗁 PRIMARY KEY

A primary key uniquely identifies each record in a table.

Example:

```sql
CREATE TABLE categories (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Every category must have a unique, non-NULL `id`.

PostgreSQL supports composite primary keys:

```sql
CREATE TABLE order_items (
    order_id BIGINT,
    product_id BIGINT,
    quantity INTEGER,
    PRIMARY KEY (order_id, product_id)
);
```

Here, the combination of `order_id` and `product_id` must be unique.

# 🗁 FOREIGN KEY

A foreign key establishes a relationship between two tables.

Example:

```sql
CREATE TABLE categories (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    category_id BIGINT,
    FOREIGN KEY (category_id)
        REFERENCES categories(id)
);
```

The `category_id` column references the `id` column in `categories`.

This prevents a product from referencing a nonexistent category.

A foreign key can also be written inline:

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    category_id BIGINT REFERENCES categories(id)
);
```

# 🗁 NOT NULL and UNIQUE

`NOT NULL` prevents a column from containing NULL values.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`UNIQUE` prevents duplicate values.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    email VARCHAR(150) UNIQUE
);
```

PostgreSQL allows multiple NULL values in a regular UNIQUE constraint because NULL values are considered distinct by default.

If you need NULL values to be treated as duplicates, PostgreSQL supports:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    email VARCHAR(150) UNIQUE NULLS NOT DISTINCT
);
```

This is useful when the business rule requires at most one NULL value in the column.

# 🗁 CHECK Constraint

A `CHECK` constraint validates values against a Boolean expression.

Example:

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2)
        CHECK (price >= 0),
    stock INTEGER
        CHECK (stock >= 0)
);
```

This ensures that prices and stock quantities cannot be negative when values are provided.

You can also define named constraints:

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    price NUMERIC(10, 2),
    CONSTRAINT chk_product_price
        CHECK (price >= 0)
);
```

Named constraints are easier to identify and maintain.

# 🗁 DEFAULT Constraint

`DEFAULT` defines a value PostgreSQL uses when an insert statement does not provide a value for a column.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

When a user is inserted without specifying `active`, PostgreSQL assigns `TRUE`.

When `created_at` is omitted, PostgreSQL assigns the current transaction timestamp.

A default does not override an explicitly supplied NULL.

For example:

```sql
INSERT INTO users (id, name, active)
VALUES (1, 'Alice', NULL);
```

The `active` value remains NULL because NULL was explicitly supplied.

# 🗁 AUTO-INCREMENTING IDs

Many application tables need automatically generated identifiers.

PostgreSQL supports identity columns.

Example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);
```

PostgreSQL automatically generates the `id` value.

Insert a user without specifying the ID:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

The database generates an identifier.

PostgreSQL supports two identity generation modes:

**GENERATED ALWAYS**

```sql
id BIGINT GENERATED ALWAYS AS IDENTITY
```

The database generates the value. Explicit values require an overriding clause.

**GENERATED BY DEFAULT**

```sql
id BIGINT GENERATED BY DEFAULT AS IDENTITY
```

The database generates a value when one is not explicitly supplied. An explicitly supplied value takes precedence.

Identity columns are generally preferred over the older `SERIAL` shorthand for new PostgreSQL table designs.

# 🗁 CREATE TABLE IF NOT EXISTS

PostgreSQL supports `IF NOT EXISTS` to avoid an error when a table with the specified name already exists.

Syntax:

```sql
CREATE TABLE IF NOT EXISTS table_name (
    column1 data_type,
    column2 data_type
);
```

Example:

```sql
CREATE TABLE IF NOT EXISTS users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);
```

If `users` already exists, PostgreSQL emits a notice instead of an error.

**Important:** `IF NOT EXISTS` does not verify that the existing table has the same columns, data types, or constraints.

It only prevents an error caused by the existing relation name.

Use schema migration tools when maintaining production database structures.

# 🗁 Creating a Table from Another Table

PostgreSQL supports creating a new table using the result of a query.

This is called `CREATE TABLE AS`.

Syntax:

```sql
CREATE TABLE new_table AS
SELECT columns
FROM existing_table;
```

Example:

```sql
CREATE TABLE active_users AS
SELECT id, name, email
FROM users
WHERE active = TRUE;
```

This creates a new table containing the query result.

**Important characteristics:**

* The selected columns are copied into the new table.
* The selected rows are copied into the new table.
* Primary keys, foreign keys, indexes, and other constraints are not automatically copied.
* The new table is independent of the original table.
* Later changes to the original table are not automatically reflected.

You can also create an empty table using a query:

```sql
CREATE TABLE users_backup AS
SELECT *
FROM users
WITH NO DATA;
```

This creates the table structure based on the query output without copying any rows.

For more complete schema copying, PostgreSQL provides `CREATE TABLE ... LIKE`.

# 🗁 CREATE TABLE LIKE

`LIKE` creates a new table using the structure of an existing table.

Example:

```sql
CREATE TABLE users_backup (
    LIKE users INCLUDING ALL
);
```

`INCLUDING ALL` requests that PostgreSQL copy supported table attributes, including defaults, constraints, indexes, identity properties, and storage settings.

The exact behavior depends on the attributes involved.

You can also select individual properties:

```sql
CREATE TABLE users_archive (
    LIKE users
    INCLUDING DEFAULTS
    INCLUDING CONSTRAINTS
    INCLUDING INDEXES
);
```

This creates a table based on the structure of `users` while selecting which attributes to copy.

**Important:** A LIKE-created table is a separate table. It does not automatically synchronize with the original table.

# 🗁 CREATE TEMPORARY TABLE

A temporary table exists only for the current database session.

It is useful for intermediate processing, testing, and temporary calculations.

Syntax:

```sql
CREATE TEMPORARY TABLE table_name (
    column1 data_type,
    column2 data_type
);
```

Example:

```sql
CREATE TEMPORARY TABLE temp_products (
    id BIGINT,
    name VARCHAR(150),
    price NUMERIC(10, 2)
);
```

Insert sample data:

```sql
INSERT INTO temp_products (id, name, price)
VALUES
    (1, 'Laptop', 1000.00),
    (2, 'Keyboard', 50.00);
```

Retrieve the records:

```sql
SELECT *
FROM temp_products;
```

Temporary tables are automatically removed when the session ends.

You can also control their lifetime using:

```sql
CREATE TEMP TABLE temp_orders (
    id BIGINT,
    total NUMERIC(10, 2)
) ON COMMIT DROP;
```

Common temporary table options:

| Option | Behavior |
| --- | --- |
| `ON COMMIT PRESERVE ROWS` | Keeps rows after transaction commit; default |
| `ON COMMIT DELETE ROWS` | Deletes rows after transaction commit |
| `ON COMMIT DROP` | Drops the table after transaction commit |

Temporary tables are particularly useful when processing intermediate datasets within a database session.

# 🗁 CREATE INDEX

An index is a database object that helps PostgreSQL locate rows more efficiently.

Without a suitable index, PostgreSQL may need to scan a large portion or all of a table to find matching records.

Syntax:

```sql
CREATE INDEX index_name
ON table_name (column_name);
```

Example:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

This creates a B-tree index on the `email` column by default.

A query such as:

```sql
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

may benefit from the index.

**Creating a UNIQUE index**

```sql
CREATE UNIQUE INDEX idx_users_email_unique
ON users (email);
```

This prevents duplicate non-NULL email values.

A UNIQUE constraint is usually preferable when the purpose is to enforce a business rule because it communicates the integrity requirement directly.

**Creating a composite index**

```sql
CREATE INDEX idx_orders_user_date
ON orders (user_id, order_date);
```

This index can help queries filtering or ordering by the indexed columns.

**Creating an index with IF NOT EXISTS**

```sql
CREATE INDEX IF NOT EXISTS idx_users_name
ON users (name);
```

**Important:** Indexes improve certain read operations but introduce storage overhead and additional work during data modifications.

Indexes are covered in detail in the Indexing section.

# 🗁 CREATE VIEW

A view is a named database query that can be used like a virtual table.

A regular view stores its query definition rather than storing a separate copy of the query result.

Syntax:

```sql
CREATE VIEW view_name AS
SELECT columns
FROM table_name;
```

Example:

```sql
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE active = TRUE;
```

Retrieve the view:

```sql
SELECT *
FROM active_users;
```

PostgreSQL executes the underlying query when the view is referenced.

Views can simplify frequently used queries and provide a convenient interface to selected data.

**CREATE OR REPLACE VIEW**

PostgreSQL supports replacing an existing view:

```sql
CREATE OR REPLACE VIEW active_users AS
SELECT id, name, email, city
FROM users
WHERE active = TRUE;
```

The replacement must remain compatible with the existing view definition. In particular, existing output columns must retain their names, order, and data types; new columns can be added at the end.

Views will be covered in the Advanced SQL section.

# 🗁 CREATE MATERIALIZED VIEW

A materialized view stores the result of a query physically.

Unlike a regular view, its stored result does not automatically update whenever underlying tables change.

Syntax:

```sql
CREATE MATERIALIZED VIEW view_name AS
SELECT columns
FROM table_name;
```

Example:

```sql
CREATE MATERIALIZED VIEW product_summary AS
SELECT
    category_id,
    COUNT(*) AS product_count
FROM products
GROUP BY category_id;
```

Retrieve its stored result:

```sql
SELECT *
FROM product_summary;
```

Refresh the materialized view:

```sql
REFRESH MATERIALIZED VIEW product_summary;
```

Materialized views are useful for expensive queries and reporting workloads where refreshing data periodically is acceptable.

They will be covered in the PostgreSQL and Advanced SQL sections.

# 🗁 CREATE SEQUENCE

A sequence is a database object that generates sequential numeric values.

Syntax:

```sql
CREATE SEQUENCE sequence_name;
```

Example:

```sql
CREATE SEQUENCE order_number_seq;
```

Generate a value:

```sql
SELECT nextval('order_number_seq');
```

This retrieves the next sequence value.

Other useful sequence functions include:

```sql
SELECT currval('order_number_seq');
```

Returns the current session's most recently obtained value from the sequence.

```sql
SELECT lastval();
```

Returns the most recently obtained sequence value in the current session.

A sequence can also be configured:

```sql
CREATE SEQUENCE order_number_seq
    START WITH 1000
    INCREMENT BY 1
    MINVALUE 1000
    CACHE 20;
```

Sequence values are not guaranteed to be gapless. For example, rolled-back transactions and failed insert attempts can consume values.

Identity columns use sequence infrastructure internally and are generally more convenient for ordinary auto-generated table identifiers.

# 🗁 CREATE FUNCTION

PostgreSQL allows users to create reusable database functions.

A function can accept parameters and return a value or a result set.

Example:

```sql
CREATE FUNCTION calculate_total(
    quantity INTEGER,
    unit_price NUMERIC
)
RETURNS NUMERIC
LANGUAGE SQL
IMMUTABLE
AS $$
    SELECT quantity * unit_price;
$$;
```

Call the function:

```sql
SELECT calculate_total(3, 100.00);
```

Result:

```text
300.00
```

Functions are useful for reusable calculations, data transformations, and database-side logic.

They will be covered in the Advanced SQL section.

# 🗁 CREATE PROCEDURE

A stored procedure is a reusable database routine that can execute SQL statements.

Example:

```sql
CREATE PROCEDURE archive_old_orders()
LANGUAGE SQL
AS $$
    INSERT INTO archived_orders
    SELECT *
    FROM orders
    WHERE order_date < DATE '2025-01-01';
$$;
```

Execute the procedure:

```sql
CALL archive_old_orders();
```

Procedures are useful for database operations involving multiple statements and procedural workflows.

PostgreSQL functions and procedures have different invocation and transaction-control behavior.

They will be covered in the Advanced SQL section.

# 🗁 CREATE TRIGGER

A trigger automatically executes a specified function when a particular database event occurs.

For example, a trigger can record changes to a table.

First, create a trigger function:

```sql
CREATE FUNCTION set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$;
```

Then create the trigger:

```sql
CREATE TRIGGER trg_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

Now, when a user record is updated, the trigger function automatically sets `updated_at`.

Triggers are useful for:

* Audit logging.
* Maintaining timestamps.
* Enforcing specialized business rules.
* Maintaining related data.

They will be explored in the Advanced SQL section.

# 🗁 CREATE DATABASE Objects: Naming Conventions

Consistent naming makes database structures easier to understand and maintain.

Recommended conventions:

| Object | Example |
| --- | --- |
| Database | `ecommerce` |
| Schema | `inventory` |
| Table | `products` |
| Column | `created_at` |
| Primary key | `id` |
| Foreign key | `category_id` |
| Index | `idx_products_category_id` |
| View | `active_products` |
| Sequence | `order_number_seq` |
| Function | `calculate_total` |
| Trigger | `trg_users_updated_at` |

Common recommendations:

* Use descriptive names.
* Prefer `snake_case` for PostgreSQL identifiers.
* Use consistent singular or plural table naming.
* Avoid reserved SQL keywords as object names.
* Keep identifiers reasonably short.
* Avoid unnecessary quoted identifiers.
* Use consistent prefixes for indexes and triggers.

PostgreSQL normally folds unquoted identifiers to lowercase.

For example:

```sql
CREATE TABLE UserAccounts (
    id BIGINT
);
```

The table is stored as:

```text
useraccounts
```

If you write:

```sql
CREATE TABLE "UserAccounts" (
    id BIGINT
);
```

The mixed-case name is preserved and must be referenced using double quotes:

```sql
SELECT *
FROM "UserAccounts";
```

Using lowercase `snake_case` avoids many unnecessary quoting problems.

# 🗁 IF NOT EXISTS and Object Creation

Several PostgreSQL `CREATE` commands support `IF NOT EXISTS`.

Examples:

```sql
CREATE SCHEMA IF NOT EXISTS inventory;
```

```sql
CREATE TABLE IF NOT EXISTS products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150)
);
```

```sql
CREATE INDEX IF NOT EXISTS idx_products_name
ON products (name);
```

The purpose is to avoid an error if an object with the specified name already exists.

However, `IF NOT EXISTS` does not guarantee that the existing object has the desired definition.

For example, an existing `products` table might have different columns or constraints.

Use schema migrations to manage database structure changes safely.

# 🗁 CREATE and Permissions

Creating database objects requires appropriate privileges.

Common PostgreSQL requirements include:

| Object | Typical requirement |
| --- | --- |
| Database | `CREATEDB` privilege or superuser |
| Schema | `CREATE` privilege on the database |
| Table | `CREATE` privilege on the target schema |
| Index | Ownership or sufficient table privileges |
| View | `CREATE` privilege on the target schema and required source privileges |
| Sequence | `CREATE` privilege on the target schema |
| Function | `CREATE` privilege on the target schema |

For example, a role may receive permission to create objects in a schema:

```sql
GRANT CREATE ON SCHEMA inventory TO app_user;
```

Creating an object and accessing its data are separate permission concerns.

For example, a role that can create a table may still need appropriate privileges to read or modify records.

Database users, roles, and permissions will be covered in the PostgreSQL Administration section.

# 🗁 Practical E-Commerce Database Example

The following example combines the concepts introduced in this document.

Create a database:

```sql
CREATE DATABASE ecommerce;
```

Connect to it:

```text
\c ecommerce
```

Create schemas:

```sql
CREATE SCHEMA users;
CREATE SCHEMA inventory;
CREATE SCHEMA sales;
```

Create a user table:

```sql
CREATE TABLE users.customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Create a product category table:

```sql
CREATE TABLE inventory.categories (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);
```

Create a products table:

```sql
CREATE TABLE inventory.products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_id BIGINT REFERENCES inventory.categories(id),
    name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Create an orders table:

```sql
CREATE TABLE sales.orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES users.customers(id),
    total NUMERIC(12, 2) NOT NULL DEFAULT 0
        CHECK (total >= 0),
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Create an index:

```sql
CREATE INDEX idx_orders_customer_id
ON sales.orders (customer_id);
```

Create a view:

```sql
CREATE VIEW sales.customer_orders AS
SELECT
    o.id AS order_id,
    c.name AS customer_name,
    o.total,
    o.status,
    o.created_at
FROM sales.orders AS o
JOIN users.customers AS c
    ON c.id = o.customer_id;
```

Retrieve the view:

```sql
SELECT *
FROM sales.customer_orders;
```

This example demonstrates how PostgreSQL database objects can be organized into schemas and connected through relational constraints.

# 🗁 Common Mistakes

**Creating a table without a primary key**

A table can technically be created without a primary key, but application tables generally benefit from a clearly defined row identifier.

**Using inappropriate data types**

For example, storing financial amounts using floating-point types can introduce precision issues.

Prefer:

```sql
price NUMERIC(10, 2)
```

for exact decimal values.

**Forgetting NOT NULL**

A column without `NOT NULL` accepts NULL values by default.

Add the constraint when a value is mandatory.

**Assuming UNIQUE means NOT NULL**

A regular UNIQUE constraint allows multiple NULL values by default.

Use both constraints when the column must contain a unique, mandatory value:

```sql
email VARCHAR(255) UNIQUE NOT NULL
```

**Using CREATE TABLE IF NOT EXISTS as a migration strategy**

This does not update an existing table's structure.

Use `ALTER TABLE` or a migration system for schema changes.

**Creating indexes without considering write overhead**

Every additional index requires storage and can increase the cost of inserts, updates, and deletes.

Create indexes based on actual query requirements.

**Using inconsistent naming**

Inconsistent naming makes database objects harder to understand and maintain.

Choose a convention and apply it consistently.

# 🗁 Practical Exercises

Use PostgreSQL to complete the following exercises.

**Exercise: Database Creation**

* Create a database named `library_db`.
* Create another database named `school_db`.
* Connect to `library_db` using `psql`.
* Identify the database you are currently connected to.

**Exercise: Schema Creation**

* Create a schema named `students`.
* Create a schema named `courses`.
* Create a schema named `enrollment`.
* Create a table inside each schema.

**Exercise: Table Creation**

Create a `students` table containing:

* `id`
* `name`
* `email`
* `age`
* `active`
* `created_at`

Choose appropriate PostgreSQL data types.

**Exercise: Constraints**

* Make `id` the primary key.
* Make `name` mandatory.
* Make `email` unique and mandatory.
* Add a CHECK constraint requiring age to be greater than or equal to zero.
* Set `active` to TRUE by default.
* Set `created_at` to the current timestamp by default.

**Exercise: Relationships**

Create a `courses` table.

Then create an `enrollments` table with foreign keys referencing students and courses.

Add a composite primary key using `student_id` and `course_id`.

**Exercise: Additional Objects**

* Create an index on student email.
* Create a view showing active students.
* Create a temporary table for enrollment processing.
* Create a sequence for generating course codes.
* Create a materialized view showing enrollment totals by course.

**Exercise: Table Copying**

* Create a backup table using `CREATE TABLE AS`.
* Create another table using `CREATE TABLE LIKE`.
* Compare their structures.
* Explain which properties are copied by each approach.

# 🗁 Knowledge Check

* What is the purpose of the `CREATE` statement?
* What is the difference between a database and a schema?
* What is the purpose of `CREATE TABLE`?
* What is the difference between `VARCHAR` and `TEXT`?
* When should you use `NUMERIC` instead of floating-point types?
* What is the purpose of a primary key?
* What is the purpose of a foreign key?
* What is the difference between `UNIQUE` and `NOT NULL`?
* What does a CHECK constraint do?
* How does a DEFAULT constraint work?
* What is the difference between `GENERATED ALWAYS` and `GENERATED BY DEFAULT`?
* What does `CREATE TABLE IF NOT EXISTS` do?
* What is the difference between `CREATE TABLE AS` and `CREATE TABLE LIKE`?
* What is a temporary table?
* What is the purpose of an index?
* What is the difference between a regular view and a materialized view?
* What is the purpose of a sequence?
* What is the difference between a function and a procedure?
* What permissions are required to create database objects?
* Why are naming conventions important?

# 🗁 Key Takeaways

* `CREATE` is a DDL command used to create database objects.
* `CREATE DATABASE` creates a database.
* `CREATE SCHEMA` creates a logical namespace.
* `CREATE TABLE` creates a structure for storing records.
* PostgreSQL supports numeric, text, date/time, Boolean, JSON, UUID, and other data types.
* Constraints enforce data integrity.
* Primary keys uniquely identify records.
* Foreign keys maintain relationships between tables.
* Identity columns provide automatically generated identifiers.
* `CREATE TABLE AS` creates a table from a query result.
* `CREATE TABLE LIKE` creates a table based on another table's structure.
* Temporary tables are session-oriented objects.
* Indexes can improve query performance.
* Views provide reusable query definitions.
* Materialized views store query results.
* Sequences generate numeric values.
* Functions, procedures, and triggers support database-side logic.
* Appropriate permissions and consistent naming are essential for maintainable database design.

# 🗁 Further Reading

* [PostgreSQL Documentation — CREATE DATABASE](https://www.postgresql.org/docs/current/sql-createdatabase.html)
* [PostgreSQL Documentation — CREATE SCHEMA](https://www.postgresql.org/docs/current/sql-createschema.html)
* [PostgreSQL Documentation — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
* [PostgreSQL Documentation — Data Types](https://www.postgresql.org/docs/current/datatype.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
* [PostgreSQL Documentation — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL Documentation — CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)
* [PostgreSQL Documentation — CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html)
