# SQL INSERT

The SQL `INSERT` statement adds new records to a database table. It supports inserting a single row, multiple rows, records generated from another query, and rows with automatically generated values.

This document covers practical `INSERT` syntax, column selection, default values, bulk insertion, inserting from queries, handling conflicts, and common insertion patterns.

# 🗁 Basic INSERT Syntax

The general syntax is:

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
INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    4,
    'Karim',
    'karim@example.com',
    42000.00,
    1,
    '2025-03-10'
);
```

The values must correspond to the specified columns in the same order.

# 🗁 Insert Without Specifying Column Names

You can omit the column list:

```sql
INSERT INTO employees
VALUES (
    5,
    'Rahim',
    'rahim@example.com',
    38000.00,
    2,
    '2025-04-15'
);
```

In this case, values must be supplied in the table's column order, with compatible values for every required column.

This approach is discouraged because changes to the table structure can break the statement. Explicitly specifying column names is more maintainable.

# 🗁 Insert a Single Row

Insert one employee:

```sql
INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    6,
    'Hasan',
    'hasan@example.com',
    45000.00,
    1,
    '2025-05-01'
);
```

Verify the inserted record:

```sql
SELECT *
FROM employees
WHERE id = 6;
```

# 🗁 Insert Multiple Rows

Insert several records using a single statement.

```sql
INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES
    (
        7,
        'Nadia',
        'nadia@example.com',
        48000.00,
        2,
        '2025-05-10'
    ),
    (
        8,
        'Sakib',
        'sakib@example.com',
        52000.00,
        1,
        '2025-05-12'
    ),
    (
        9,
        'Farhana',
        'farhana@example.com',
        46000.00,
        3,
        '2025-05-15'
    );
```

Multi-row insertion is generally more efficient than executing many individual insert statements because it can reduce communication overhead.

# 🗁 Insert Specific Columns

You do not need to provide values for every column if omitted columns allow defaults or `NULL`.

```sql
INSERT INTO employees (
    id,
    name,
    email
)
VALUES (
    10,
    'Amin',
    'amin@example.com'
);
```

The omitted `salary`, `department_id`, and `hire_date` columns must allow `NULL` or have default values.

If an omitted column is `NOT NULL` and has no default, the insertion fails.

# 🗁 Insert NULL Values

Use `NULL` to explicitly insert a missing or unknown value.

```sql
INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    11,
    'Rafi',
    NULL,
    35000.00,
    2,
    '2025-06-01'
);
```

`NULL` is different from:

* An empty string (`''`).
* Numeric zero (`0`).
* The text value `'NULL'`.

The target column must permit null values.

# 🗁 Insert Default Values

Use `DEFAULT` to request a column's default value.

```sql
INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    12,
    'Tania',
    'tania@example.com',
    DEFAULT,
    DEFAULT,
    DEFAULT
);
```

You can also omit columns with defaults:

```sql
INSERT INTO employees (
    id,
    name,
    email
)
VALUES (
    13,
    'Imran',
    'imran@example.com'
);
```

The database applies the defined defaults to omitted columns.

# 🗁 Define DEFAULT Values

A table can define default values during creation.

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0,
    stock INTEGER NOT NULL DEFAULT 0,
    status VARCHAR(20) NOT NULL DEFAULT 'active'
);
```

Insert a product without explicitly providing defaulted columns:

```sql
INSERT INTO products (id, name)
VALUES (1, 'Keyboard');
```

The database assigns:

* `price` = `0`
* `stock` = `0`
* `status` = `'active'`

# 🗁 Insert Using DEFAULT VALUES

Some databases support inserting a row using all defined default values.

```sql
INSERT INTO products DEFAULT VALUES;
```

This requires every column to have a suitable default, allow `NULL`, or be automatically generated.

Support and behavior depend on the database system.

# 🗁 Insert with Auto-generated IDs

Many database systems support automatically generated primary keys.

**PostgreSQL**

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE
);
```

Insert a user without specifying the ID:

```sql
INSERT INTO users (name, email)
VALUES (
    'Muhammad',
    'muhammad@example.com'
);
```

**MySQL**

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE
);
```

**SQLite**

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
```

In SQLite, an `INTEGER PRIMARY KEY` column aliases the rowid and is automatically assigned when omitted or supplied with `NULL`.

**SQL Server**

```sql
CREATE TABLE users (
    id BIGINT IDENTITY(1, 1) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE
);
```

Auto-generated ID syntax is database-specific. Choose the appropriate mechanism for the target database.

# 🗁 Retrieve Generated IDs

Applications often need the identifier generated during insertion.

**PostgreSQL**

Use `RETURNING`:

```sql
INSERT INTO users (name, email)
VALUES (
    'Muhammad',
    'muhammad@example.com'
)
RETURNING id;
```

Return multiple inserted columns:

```sql
INSERT INTO users (name, email)
VALUES (
    'Ali',
    'ali@example.com'
)
RETURNING id, name, email;
```

**MySQL**

Use `LAST_INSERT_ID()`:

```sql
INSERT INTO users (name, email)
VALUES (
    'Hasan',
    'hasan@example.com'
);

SELECT LAST_INSERT_ID();
```

**SQLite**

Use `RETURNING` in supported SQLite versions:

```sql
INSERT INTO users (name, email)
VALUES (
    'Nadia',
    'nadia@example.com'
)
RETURNING id;
```

**SQL Server**

Use `OUTPUT`:

```sql
INSERT INTO users (name, email)
OUTPUT INSERTED.id
VALUES (
    'Rahim',
    'rahim@example.com'
);
```

Prefer the database driver's generated-ID or returned-row functionality when working from application code.

# 🗁 INSERT INTO SELECT

Use `INSERT INTO ... SELECT` to insert records retrieved from another query.

General syntax:

```sql
INSERT INTO destination_table (
    column1,
    column2
)
SELECT
    source_column1,
    source_column2
FROM source_table;
```

Example:

```sql
INSERT INTO archived_employees (
    id,
    name,
    email
)
SELECT
    id,
    name,
    email
FROM employees
WHERE hire_date < '2020-01-01';
```

The source query's selected columns must match the destination column count and have compatible data types.

# 🗁 Insert Selected Records

Insert only employees from a specific department:

```sql
INSERT INTO department_employees (
    employee_id,
    employee_name
)
SELECT
    id,
    name
FROM employees
WHERE department_id = 1;
```

# 🗁 Insert Calculated Values from SELECT

You can insert calculated expressions.

```sql
INSERT INTO employee_salary_summary (
    employee_id,
    annual_salary
)
SELECT
    id,
    salary * 12
FROM employees
WHERE salary IS NOT NULL;
```

The expression result must be compatible with the destination column's data type.

# 🗁 Insert with Subqueries

A subquery can provide values for an inserted record.

```sql
INSERT INTO department_employees (
    employee_id,
    department_name
)
VALUES (
    1,
    (
        SELECT name
        FROM departments
        WHERE id = 1
    )
);
```

A scalar subquery used as a value must return at most one row. If it returns multiple rows, the database reports an error.

# 🗁 Insert Using a Common Table Expression

A CTE can prepare data before inserting it.

```sql
WITH selected_employees AS (
    SELECT
        id,
        name,
        email
    FROM employees
    WHERE department_id = 1
)
INSERT INTO employee_backup (
    employee_id,
    employee_name,
    email
)
SELECT
    id,
    name,
    email
FROM selected_employees;
```

This form is supported by PostgreSQL and several other database systems. CTE and data-modification syntax differs between SQL dialects.

# 🗁 INSERT with RETURNING

Some database systems return inserted records directly.

PostgreSQL example:

```sql
INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    14,
    'Sadia',
    'sadia@example.com',
    47000.00,
    2,
    '2025-07-01'
)
RETURNING *;
```

Returning selected columns:

```sql
INSERT INTO employees (
    id,
    name,
    email
)
VALUES (
    15,
    'Arif',
    'arif@example.com'
)
RETURNING id, name;
```

`RETURNING` is supported by PostgreSQL and SQLite. MySQL and SQL Server use different mechanisms.

# 🗁 Handling Duplicate Records

A duplicate insertion may violate a `PRIMARY KEY` or `UNIQUE` constraint.

For example:

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad',
    'muhammad@example.com'
);
```

If another record already uses the same unique key, the database rejects the insertion.

The correct approach depends on the desired behavior.

# 🗁 PostgreSQL ON CONFLICT

PostgreSQL supports `ON CONFLICT` for handling uniqueness conflicts.

**Do nothing on conflict**

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad',
    'muhammad@example.com'
)
ON CONFLICT (id)
DO NOTHING;
```

**Update existing record**

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad Iqbal',
    'muhammad@example.com'
)
ON CONFLICT (id)
DO UPDATE SET
    name = EXCLUDED.name,
    email = EXCLUDED.email;
```

`EXCLUDED` refers to the row proposed for insertion.

# 🗁 MySQL ON DUPLICATE KEY UPDATE

MySQL supports `ON DUPLICATE KEY UPDATE`.

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad Iqbal',
    'muhammad@example.com'
)
ON DUPLICATE KEY UPDATE
    name = VALUES(name),
    email = VALUES(email);
```

The `VALUES(column)` form is deprecated in recent MySQL versions. Modern MySQL versions support row aliases for referring to proposed values.

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad Iqbal',
    'muhammad@example.com'
) AS incoming
ON DUPLICATE KEY UPDATE
    name = incoming.name,
    email = incoming.email;
```

# 🗁 SQLite ON CONFLICT

SQLite supports conflict-handling clauses.

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad',
    'muhammad@example.com'
)
ON CONFLICT(id)
DO NOTHING;
```

Update an existing record:

```sql
INSERT INTO users (id, name, email)
VALUES (
    1,
    'Muhammad Iqbal',
    'muhammad@example.com'
)
ON CONFLICT(id)
DO UPDATE SET
    name = excluded.name,
    email = excluded.email;
```

SQLite uses the lowercase `excluded` reference for the proposed row.

# 🗁 SQL Server MERGE and Conditional INSERT

SQL Server supports `MERGE` for matching source records against a target table.

However, `MERGE` has important concurrency and correctness considerations. For simple insert-if-not-exists workflows, a transaction with appropriate locking and constraints may be more suitable.

Example using a conditional insert:

```sql
IF NOT EXISTS (
    SELECT 1
    FROM users
    WHERE email = 'muhammad@example.com'
)
BEGIN
    INSERT INTO users (name, email)
    VALUES (
        'Muhammad',
        'muhammad@example.com'
    );
END;
```

A unique constraint should still enforce uniqueness because concurrent transactions can both pass the initial existence check.

# 🗁 Insert and Ignore Conflicts

Some databases provide simplified conflict-handling syntax.

**MySQL**

```sql
INSERT IGNORE INTO users (id, name, email)
VALUES (
    1,
    'Muhammad',
    'muhammad@example.com'
);
```

`INSERT IGNORE` can suppress or downgrade several types of errors, not just duplicate-key conflicts. It should be used carefully.

**SQLite**

```sql
INSERT OR IGNORE INTO users (id, name, email)
VALUES (
    1,
    'Muhammad',
    'muhammad@example.com'
);
```

SQLite conflict algorithms include:

* `ROLLBACK`
* `ABORT`
* `FAIL`
* `IGNORE`
* `REPLACE`

These have different transactional and data-modification semantics.

# 🗁 INSERT OR REPLACE

SQLite supports `INSERT OR REPLACE`:

```sql
INSERT OR REPLACE INTO users (
    id,
    name,
    email
)
VALUES (
    1,
    'Updated Name',
    'updated@example.com'
);
```

`REPLACE` is not always equivalent to updating an existing row. In SQLite, it can delete conflicting rows before inserting the new row, which may affect foreign keys, triggers, and generated identifiers.

For a true update-on-conflict operation, prefer `ON CONFLICT ... DO UPDATE` when appropriate.

# 🗁 Insert with Transactions

Use transactions when several insert operations must succeed or fail together.

```sql
BEGIN;

INSERT INTO departments (id, name)
VALUES (4, 'Operations');

INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    16,
    'Nabil',
    'nabil@example.com',
    43000.00,
    4,
    '2025-08-01'
);

COMMIT;
```

If an operation fails, roll back the transaction:

```sql
BEGIN;

INSERT INTO departments (id, name)
VALUES (5, 'Support');

INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    17,
    'Mina',
    'mina@example.com',
    39000.00,
    5,
    '2025-08-10'
);

ROLLBACK;
```

`ROLLBACK` cancels changes made within the current transaction that have not been committed.

# 🗁 Savepoints During Insertion

Savepoints allow partial rollback within a transaction.

```sql
BEGIN;

INSERT INTO departments (id, name)
VALUES (6, 'Research');

SAVEPOINT employee_insert;

INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES (
    18,
    'Sami',
    'sami@example.com',
    41000.00,
    6,
    '2025-09-01'
);

ROLLBACK TO SAVEPOINT employee_insert;

COMMIT;
```

The department insertion remains, but the employee insertion is rolled back.

# 🗁 INSERT with Application Parameters

Application code should use parameterized queries rather than constructing SQL by concatenating user input.

Unsafe example:

```javascript
const query = `
    INSERT INTO users (name, email)
    VALUES ('${name}', '${email}')
`;
```

This exposes the query to SQL injection.

A parameterized query separates SQL instructions from data.

**Node.js with a PostgreSQL driver**

```typescript
const query = `
    INSERT INTO users (name, email)
    VALUES ($1, $2)
    RETURNING id, name, email
`;

const result = await pool.query(query, [
    name,
    email
]);

console.log(result.rows[0]);
```

**Node.js with a MySQL driver**

```typescript
const query = `
    INSERT INTO users (name, email)
    VALUES (?, ?)
`;

const [result] = await connection.execute(
    query,
    [name, email]
);

console.log(result);
```

Placeholder syntax and result structures depend on the database driver.

# 🗁 Insert Data from CSV

CSV files are commonly used to import structured data.

A typical workflow:

```mermaid
flowchart TD
    A[CSV File] --> B[Read File]
    B --> C[Validate Headers and Values]
    C --> D{Valid Data?}
    D -->|No| E[Report Invalid Rows]
    D -->|Yes| F[Convert Data Types]
    F --> G[Insert into Database]
    G --> H{Insertion Successful?}
    H -->|No| I[Rollback or Record Failure]
    H -->|Yes| J[Commit Transaction]
```

For PostgreSQL, use `COPY` for efficient bulk loading.

```sql
COPY employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
FROM '/path/to/employees.csv'
WITH (
    FORMAT CSV,
    HEADER TRUE,
    DELIMITER ','
);
```

The file path is interpreted by the database server, not necessarily the client application. Server permissions and database configuration determine whether the operation is allowed.

For client-side CSV import, PostgreSQL provides `\copy` through the `psql` command-line tool:

```bash
\copy employees (id, name, email, salary, department_id, hire_date) FROM './employees.csv' WITH (FORMAT CSV, HEADER TRUE)
```

Other database systems provide their own bulk import tools.

# 🗁 Bulk INSERT Performance

For inserting large amounts of data, consider:

* Multi-row `INSERT` statements.
* Database bulk-loading utilities.
* Prepared statements.
* Transactions.
* Appropriate batch sizes.
* Validating input before insertion.
* Monitoring index maintenance overhead.

Example multi-row insertion:

```sql
INSERT INTO products (
    id,
    name,
    price
)
VALUES
    (101, 'Keyboard', 1200.00),
    (102, 'Mouse', 600.00),
    (103, 'Monitor', 15000.00),
    (104, 'Headphones', 2500.00);
```

For very large imports, use database-specific bulk-loading mechanisms instead of sending thousands of individual statements.

# 🗁 Insert into Related Tables

When inserting related records, create the referenced parent record before inserting the child record.

```sql
BEGIN;

INSERT INTO departments (id, name)
VALUES (7, 'Engineering');

INSERT INTO employees (
    id,
    name,
    email,
    department_id
)
VALUES (
    19,
    'Rashed',
    'rashed@example.com',
    7
);

COMMIT;
```

The foreign key ensures that the referenced department exists.

For automatically generated identifiers, retrieve the parent ID using the database's supported mechanism before inserting the child record.

# 🗁 Insert with Generated Values

Some columns can use database functions or expressions.

**PostgreSQL**

```sql
INSERT INTO audit_logs (
    id,
    action,
    created_at
)
VALUES (
    DEFAULT,
    'USER_CREATED',
    CURRENT_TIMESTAMP
);
```

**MySQL**

```sql
INSERT INTO audit_logs (
    action,
    created_at
)
VALUES (
    'USER_CREATED',
    CURRENT_TIMESTAMP
);
```

**SQLite**

```sql
INSERT INTO audit_logs (
    action,
    created_at
)
VALUES (
    'USER_CREATED',
    CURRENT_TIMESTAMP
);
```

Database functions and default-generation mechanisms may differ across SQL dialects.

# 🗁 Common INSERT Errors

**Duplicate primary key**

```sql
INSERT INTO users (id, name)
VALUES (1, 'Muhammad');
```

If ID `1` already exists, the insertion violates the primary key constraint.

**Missing required value**

```sql
INSERT INTO users (id, name)
VALUES (2, NULL);
```

If `name` is declared `NOT NULL`, the database rejects the operation.

**Invalid foreign key**

```sql
INSERT INTO employees (
    id,
    name,
    department_id
)
VALUES (
    20,
    'Rafi',
    999
);
```

If department `999` does not exist, the foreign key constraint prevents insertion.

**Incorrect data type**

```sql
INSERT INTO employees (id, name, salary)
VALUES (
    21,
    'Nadia',
    'not-a-number'
);
```

The database rejects values that cannot be converted to the target column's data type.

**Incorrect column-value count**

```sql
INSERT INTO employees (id, name, email)
VALUES (22, 'Karim');
```

The number of supplied values must match the number of specified columns.

**Invalid date**

```sql
INSERT INTO employees (id, name, hire_date)
VALUES (
    23,
    'Sadia',
    'invalid-date'
);
```

The date must use a valid format and value supported by the database.

# 🗁 Best Practices

* Always specify column names in `INSERT` statements.
* Use parameterized queries in application code.
* Define primary keys and appropriate constraints.
* Validate input before inserting records.
* Use appropriate data types.
* Use transactions for related insert operations.
* Retrieve generated IDs using database-supported mechanisms.
* Handle duplicate records intentionally.
* Avoid blindly ignoring database errors.
* Use multi-row inserts for moderate bulk operations.
* Use database bulk-loading tools for large imports.
* Respect foreign key relationships.
* Use explicit `NULL` values only when the column permits them.
* Prefer database defaults for consistently generated values.
* Monitor transaction size and lock duration during large imports.
* Never assume a successful application request means the transaction committed unless the database confirms it.

# 🗁 Quick Reference

| Requirement | SQL |
|---|---|
| Insert one row | `INSERT INTO table_name (...) VALUES (...);` |
| Insert multiple rows | `INSERT INTO table_name (...) VALUES (...), (...);` |
| Insert selected columns | `INSERT INTO table_name (column1, column2) VALUES (...);` |
| Insert NULL | `VALUES (NULL)` |
| Use default value | `VALUES (DEFAULT)` |
| Insert default row | `INSERT INTO table_name DEFAULT VALUES;` |
| Insert from another table | `INSERT INTO target SELECT ... FROM source;` |
| Insert and return rows | `INSERT ... RETURNING ...;` |
| Ignore PostgreSQL conflict | `ON CONFLICT DO NOTHING` |
| Update PostgreSQL conflict | `ON CONFLICT DO UPDATE` |
| Handle MySQL duplicate key | `ON DUPLICATE KEY UPDATE` |
| Start transaction | `BEGIN;` |
| Commit transaction | `COMMIT;` |
| Roll back transaction | `ROLLBACK;` |
| Create savepoint | `SAVEPOINT savepoint_name;` |
| Load PostgreSQL CSV | `COPY table_name FROM ...` |
| Retrieve PostgreSQL generated ID | `RETURNING id` |
| Retrieve MySQL generated ID | `LAST_INSERT_ID()` |

# 🗁 Official Documentation

* [PostgreSQL: INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
* [PostgreSQL: COPY](https://www.postgresql.org/docs/current/sql-copy.html)
* [MySQL: INSERT Statement](https://dev.mysql.com/doc/refman/8.4/en/insert.html)
* [SQLite: INSERT](https://www.sqlite.org/lang_insert.html)
* [Microsoft SQL Server: INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql)
* [Oracle: INSERT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/INSERT.html)
