# SQL INSERT Statement

The `INSERT` statement is a Data Manipulation Language (DML) command used to add new records to database tables.

It allows applications and database users to store new information, such as:

* User accounts.
* Customer information.
* Products and inventory.
* Orders and transactions.
* Application settings.
* Logs and activity records.

In relational databases, INSERT adds rows while preserving the existing table structure, constraints, indexes, and relationships.

# 🗁 What Is INSERT?

`INSERT` adds one or more records to an existing table.

Basic syntax:

```sql
INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);
```

Example:

```sql
INSERT INTO users (name, email, age)
VALUES ('Alice', 'alice@example.com', 25);
```

This inserts one new record into the `users` table.

**Result:**

| id | name | email | age |
|---:|---|---|---:|
| 1 | Alice | <alice@example.com> | 25 |

The `id` column may be generated automatically if it uses an identity column or another configured default.

# 🗁 Basic INSERT Syntax

The recommended approach is to explicitly specify the target columns.

```sql
INSERT INTO table_name (
    column1,
    column2,
    column3
)
VALUES (
    value1,
    value2,
    value3
);
```

Example:

```sql
INSERT INTO products (
    name,
    price,
    stock
)
VALUES (
    'Mechanical Keyboard',
    79.99,
    50
);
```

This inserts a product with its name, price, and available stock.

**Important:** The order of values must match the order of the specified columns.

# 🗁 Inserting Without Specifying All Columns

You do not need to provide values for every column.

If a column has a default value, an identity definition, or allows NULL, PostgreSQL can handle the omitted column accordingly.

Consider:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert a user:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

PostgreSQL automatically handles:

* `id`: Generated automatically.
* `is_active`: Uses the default value `TRUE`.
* `created_at`: Uses the current timestamp.

The resulting record contains all five columns.

**Important:** An omitted column must have a default value, allow NULL, or otherwise be generated automatically. Otherwise, PostgreSQL rejects the INSERT.

# 🗁 Inserting Multiple Rows

PostgreSQL supports inserting multiple records using one INSERT statement.

Syntax:

```sql
INSERT INTO table_name (column1, column2)
VALUES
    (value1, value2),
    (value3, value4),
    (value5, value6);
```

Example:

```sql
INSERT INTO users (name, email, age)
VALUES
    ('Alice', 'alice@example.com', 25),
    ('Bob', 'bob@example.com', 30),
    ('Charlie', 'charlie@example.com', 28);
```

This inserts three users in one statement.

**Advantages:**

* Reduces the number of SQL statements.
* Can reduce client-server communication overhead.
* Makes initial data loading easier.
* Allows the rows to be handled within one statement.

For inserting multiple records, this approach is generally preferable to executing separate INSERT statements repeatedly.

# 🗁 Using DEFAULT Values

The `DEFAULT` keyword tells PostgreSQL to use a column's configured default value.

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    stock INTEGER DEFAULT 0,
    is_available BOOLEAN DEFAULT TRUE
);
```

Insert a product:

```sql
INSERT INTO products (
    name,
    price,
    stock,
    is_available
)
VALUES (
    'Wireless Mouse',
    29.99,
    DEFAULT,
    DEFAULT
);
```

PostgreSQL uses:

* `stock = 0`
* `is_available = TRUE`

You can also use DEFAULT for other columns:

```sql
INSERT INTO products (
    name,
    price,
    stock
)
VALUES (
    'USB-C Cable',
    12.50,
    DEFAULT
);
```

# 🗁 Inserting DEFAULT VALUES

If every column has an appropriate default, or the table contains only generated/defaulted columns, you can insert a row without specifying individual values.

Syntax:

```sql
INSERT INTO table_name
DEFAULT VALUES;
```

Example:

```sql
CREATE TABLE application_events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_type VARCHAR(50) DEFAULT 'system',
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert:

```sql
INSERT INTO application_events
DEFAULT VALUES;
```

PostgreSQL generates the identity value and applies the default values.

This is useful for tables that automatically populate their columns.

# 🗁 Inserting NULL Values

`NULL` represents a missing or unknown value.

Example:

```sql
INSERT INTO users (
    name,
    email,
    phone
)
VALUES (
    'David',
    'david@example.com',
    NULL
);
```

The phone column receives NULL.

**Important distinctions:**

* NULL is not the same as zero.
* NULL is not an empty string.
* NULL is not FALSE.
* NULL represents the absence of a value.

A column must allow NULL for this operation to succeed.

For example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    phone VARCHAR(30)
);
```

Here, `phone` allows NULL because it does not have a NOT NULL constraint.

# 🗁 INSERT with RETURNING

PostgreSQL supports the `RETURNING` clause, which returns information about rows inserted by an INSERT statement.

Syntax:

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2)
RETURNING column1, column2;
```

Example:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com')
RETURNING id, name, email;
```

Example result:

| id | name | email |
|---:|---|---|
| 1 | Alice | <alice@example.com> |

This is particularly useful when an application needs the generated primary key immediately after inserting a record.

You can return every column:

```sql
INSERT INTO users (name, email)
VALUES ('Bob', 'bob@example.com')
RETURNING *;
```

You can also return expressions:

```sql
INSERT INTO products (name, price)
VALUES ('Keyboard', 79.99)
RETURNING id, name, price * 1.10 AS price_with_tax;
```

`RETURNING` is useful in application development because it avoids a separate SELECT query just to retrieve the newly inserted record.

# 🗁 INSERT with SELECT

PostgreSQL allows you to insert records retrieved from another query.

This is useful for:

* Migrating data between tables.
* Copying selected records.
* Creating archive tables.
* Importing transformed data.
* Populating reporting tables.

Syntax:

```sql
INSERT INTO destination_table (column1, column2)
SELECT column1, column2
FROM source_table;
```

Example:

Suppose you have two tables:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150),
    is_active BOOLEAN
);

CREATE TABLE active_customers (
    id BIGINT,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

Insert only active customers:

```sql
INSERT INTO active_customers (id, name, email)
SELECT id, name, email
FROM customers
WHERE is_active = TRUE;
```

This copies matching records from `customers` into `active_customers`.

**Important:** The SELECT result must have a compatible number of columns and data types with the INSERT target columns.

The SELECT statement can also contain joins, functions, and other expressions.

Example:

```sql
INSERT INTO product_archive (
    product_id,
    product_name,
    archived_at
)
SELECT
    id,
    name,
    CURRENT_TIMESTAMP
FROM products
WHERE is_available = FALSE;
```

# 🗁 Inserting into a Schema-Specific Table

PostgreSQL supports multiple schemas within one database.

You can specify the schema when inserting records.

Syntax:

```sql
INSERT INTO schema_name.table_name (column1, column2)
VALUES (value1, value2);
```

Example:

```sql
INSERT INTO inventory.products (
    name,
    price
)
VALUES (
    'Monitor',
    249.99
);
```

This inserts a record into the `products` table inside the `inventory` schema.

Schema qualification helps avoid ambiguity when multiple schemas contain tables with identical names.

# 🗁 INSERT and Constraints

PostgreSQL validates table constraints during INSERT operations.

Common constraints include:

* PRIMARY KEY
* FOREIGN KEY
* UNIQUE
* NOT NULL
* CHECK

Consider:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    age INTEGER CHECK (age >= 18)
);
```

A valid insertion:

```sql
INSERT INTO users (name, email, age)
VALUES ('Alice', 'alice@example.com', 25);
```

An invalid insertion because name is NULL:

```sql
INSERT INTO users (name, email, age)
VALUES (NULL, 'bob@example.com', 25);
```

An invalid insertion because the email already exists:

```sql
INSERT INTO users (name, email, age)
VALUES ('Bob', 'alice@example.com', 25);
```

An invalid insertion because age is below 18:

```sql
INSERT INTO users (name, email, age)
VALUES ('Charlie', 'charlie@example.com', 16);
```

PostgreSQL rejects records that violate the applicable constraints.

This protects data integrity at the database level, even when multiple applications interact with the same database.

# 🗁 INSERT and Identity Columns

Identity columns automatically generate values using an associated sequence.

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price NUMERIC(10, 2)
);
```

Insert a record without specifying the ID:

```sql
INSERT INTO products (name, price)
VALUES ('Laptop', 999.99);
```

PostgreSQL generates the ID automatically.

**GENERATED ALWAYS**

```sql
id BIGINT GENERATED ALWAYS AS IDENTITY
```

PostgreSQL normally requires the generated value and rejects explicitly supplied values unless you use the appropriate override clause.

To explicitly insert a value:

```sql
INSERT INTO products (id, name, price)
OVERRIDING SYSTEM VALUE
VALUES (100, 'Desktop PC', 1299.99);
```

**GENERATED BY DEFAULT**

```sql
id BIGINT GENERATED BY DEFAULT AS IDENTITY
```

PostgreSQL generates a value when one is omitted, but permits an explicitly supplied value.

Example:

```sql
CREATE TABLE categories (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Insert an automatically generated ID:

```sql
INSERT INTO categories (name)
VALUES ('Electronics');
```

Insert a manually specified ID:

```sql
INSERT INTO categories (id, name)
VALUES (100, 'Furniture');
```

The identity sequence is not automatically advanced to account for arbitrary manually inserted values. Manage sequence state carefully when mixing manual and generated identifiers.

# 🗁 INSERT and SERIAL Columns

Older PostgreSQL schemas commonly use `SERIAL` instead of identity columns.

Example:

```sql
CREATE TABLE customers (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Insert:

```sql
INSERT INTO customers (name)
VALUES ('David');
```

PostgreSQL generates the ID using an associated sequence.

`SERIAL` is a PostgreSQL-specific shorthand that creates an integer column with a sequence-backed default.

For new schema designs, identity columns are generally preferred because they express identity generation directly in the column definition.

# 🗁 INSERT with Expressions and Functions

You can insert computed values instead of providing only literal values.

Example:

```sql
INSERT INTO products (
    name,
    price,
    stock
)
VALUES (
    'Gaming Mouse',
    49.99 * 1.10,
    100 + 50
);
```

You can also use PostgreSQL functions:

```sql
INSERT INTO users (
    name,
    email,
    created_at
)
VALUES (
    'Alice',
    LOWER('ALICE@EXAMPLE.COM'),
    CURRENT_TIMESTAMP
);
```

PostgreSQL evaluates the expressions before storing the resulting values.

This is useful when values need to be calculated, transformed, or generated during insertion.

# 🗁 INSERT with Transactions

INSERT operations can be executed inside database transactions.

Example:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

INSERT INTO users (name, email)
VALUES ('Bob', 'bob@example.com');

COMMIT;
```

Both insertions are committed together.

If an error occurs:

```sql
BEGIN;

INSERT INTO users (name, email)
VALUES ('Charlie', 'charlie@example.com');

ROLLBACK;
```

The insertion is undone.

Transactions are useful when several related database operations must succeed or fail together.

# 🗁 Practical E-Commerce Example

Consider an e-commerce database with these tables:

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
└── total
```

Insert users:

```sql
INSERT INTO users (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com');
```

Insert products:

```sql
INSERT INTO products (name, price, stock)
VALUES
    ('Laptop', 999.99, 10),
    ('Keyboard', 79.99, 50),
    ('Mouse', 29.99, 100);
```

Retrieve generated product IDs:

```sql
INSERT INTO products (name, price, stock)
VALUES ('Monitor', 249.99, 20)
RETURNING id, name;
```

Insert an order:

```sql
INSERT INTO orders (user_id, total)
VALUES (1, 999.99)
RETURNING id, user_id, total;
```

The referenced user must exist if `orders.user_id` has a foreign key referencing `users.id`.

This example demonstrates how INSERT supports the creation of related application data.

# 🗁 Common Mistakes

**Incorrect number of values**

Incorrect:

```sql
INSERT INTO users (name, email)
VALUES ('Alice');
```

The statement specifies two columns but provides only one value.

Correct:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

**Incorrect value order**

Incorrect:

```sql
INSERT INTO users (name, email)
VALUES ('alice@example.com', 'Alice');
```

The values are assigned according to the specified column order.

Correct:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

**Omitting required columns**

If a column is NOT NULL and has no default, PostgreSQL requires a value.

**Inserting duplicate unique values**

A UNIQUE constraint prevents duplicate values in the constrained column or combination of columns.

**Violating foreign keys**

A foreign key value must reference an existing record unless the constraint permits NULL.

**Confusing NULL with an empty string**

`NULL` represents the absence of a value, while `''` is an empty text value.

**Forgetting RETURNING**

When an application needs the generated ID, use RETURNING instead of assuming a particular sequence value.

**Using INSERT without explicit columns**

Although PostgreSQL permits positional insertion without a column list, explicitly specifying columns makes statements easier to understand and maintain.

**Mixing manual and generated identity values**

Manually inserting identity values can create sequence synchronization problems if the sequence is not managed appropriately.

# 🗁 Practical Exercises

Use the PostgreSQL e-commerce database from the previous documents.

**Exercise: Basic INSERT**

* Create a `students` table.
* Add `id`, `name`, `email`, and `age` columns.
* Insert one student.
* Insert at least five students.
* Retrieve the inserted records using SELECT.

**Exercise: Multiple Rows**

* Create a `products` table.
* Insert five products using one INSERT statement.
* Verify their names, prices, and stock quantities.

**Exercise: DEFAULT Values**

* Create a table with a default status of `pending`.
* Insert a record without specifying its status.
* Insert another record using the DEFAULT keyword.
* Verify the resulting values.

**Exercise: NULL Values**

* Create a table with an optional phone column.
* Insert records with NULL phone values.
* Insert a record with an empty string.
* Compare the stored values.

**Exercise: RETURNING**

* Create a table with an identity primary key.
* Insert multiple records using RETURNING.
* Retrieve generated IDs and names.
* Use the returned ID in another INSERT statement.

**Exercise: INSERT with SELECT**

* Create a source table named `employees`.
* Create a destination table named `senior_employees`.
* Insert employees whose salary is above a specified threshold into the destination table using INSERT with SELECT.

**Exercise: Constraints**

* Create a table with PRIMARY KEY, UNIQUE, NOT NULL, and CHECK constraints.
* Insert valid records.
* Attempt to insert records that violate each constraint.
* Observe PostgreSQL's error messages.

**Exercise: Transactions**

* Begin a transaction.
* Insert multiple related records.
* Commit the transaction.
* Repeat with another set of records and roll back.
* Compare the final table contents.

# 🗁 Knowledge Check

* What is the purpose of the INSERT statement?
* What is the difference between INSERT and UPDATE?
* Why should you explicitly specify column names?
* How do you insert multiple rows in one statement?
* What happens when a column with a default value is omitted?
* What does the DEFAULT keyword do?
* What does DEFAULT VALUES do?
* What is the difference between NULL and an empty string?
* How does RETURNING work in PostgreSQL?
* How can you insert records from another table?
* What happens when an INSERT violates a UNIQUE constraint?
* Why can a foreign key prevent an INSERT?
* What is the difference between GENERATED ALWAYS and GENERATED BY DEFAULT?
* How does SERIAL generate values?
* Can INSERT use expressions and functions?
* How can INSERT operations be rolled back?
* Why is RETURNING useful in application development?

# 🗁 Key Takeaways

* `INSERT` adds new records to existing database tables.
* Explicitly specifying target columns is recommended.
* Multiple rows can be inserted in one statement.
* DEFAULT allows PostgreSQL to apply configured column defaults.
* DEFAULT VALUES inserts a row using defaults for all columns.
* NULL represents a missing or unknown value.
* RETURNING retrieves inserted data, including generated identifiers.
* INSERT with SELECT copies query results into another table.
* Schema-qualified names identify tables in specific schemas.
* PostgreSQL validates constraints during insertion.
* Identity columns and SERIAL can generate identifiers automatically.
* Expressions and functions can be used as inserted values.
* INSERT supports transactional execution and rollback.

# 🗁 Further Reading

* [PostgreSQL Documentation — INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
* [PostgreSQL Documentation — Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
* [PostgreSQL Documentation — Data Types](https://www.postgresql.org/docs/current/datatype.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
