# SQL DELETE

The SQL `DELETE` statement removes existing rows from a database table. It is a Data Manipulation Language (DML) command used when records are no longer needed.

Unlike `UPDATE`, which modifies existing records, `DELETE` removes matching rows entirely.

This guide covers safe deletion, conditional filtering, subquery-based deletion, joined deletes, transactions, and practical application patterns.

# 🗁 Basic DELETE Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

* `DELETE FROM` identifies the table from which rows will be removed.
* `WHERE` specifies which rows should be deleted.
* Without a `WHERE` clause, every row in the table is deleted.

Example:

```sql
DELETE FROM employees
WHERE employee_id = 101;
```

This removes the employee whose ID is `101`.

# 🗁 Delete a Single Record

Use a unique identifier to target one specific record.

```sql
DELETE FROM employees
WHERE employee_id = 105;
```

If `employee_id` is a primary key, this condition identifies at most one row.

Verify the record before deleting:

```sql
SELECT *
FROM employees
WHERE employee_id = 105;
```

Then execute the deletion:

```sql
DELETE FROM employees
WHERE employee_id = 105;
```

Confirm that the record no longer exists:

```sql
SELECT *
FROM employees
WHERE employee_id = 105;
```

# 🗁 Delete Multiple Records

A condition can match multiple rows.

```sql
DELETE FROM employees
WHERE department_id = 5;
```

This removes every employee assigned to department `5`.

Use multiple conditions to narrow the deletion:

```sql
DELETE FROM employees
WHERE department_id = 5
  AND employment_status = 'INACTIVE';
```

This removes only inactive employees in department `5`.

# 🗁 Delete All Records

To remove every row while retaining the table structure:

```sql
DELETE FROM employees;
```

This operation:

* Removes all rows from the table.
* Preserves the table definition.
* Preserves indexes and constraints.
* May activate applicable delete triggers.
* May be rolled back when executed inside a transaction, depending on the database and storage engine.

**Important:** An omitted `WHERE` clause means every row is a deletion candidate.

For an empty table, consider `TRUNCATE TABLE` when its database-specific behavior is appropriate:

```sql
TRUNCATE TABLE employees;
```

`TRUNCATE` is generally a table-level operation with different logging, identity-reset, locking, trigger, and transaction behavior depending on the database.

# 🗁 DELETE with WHERE Conditions

The `WHERE` clause supports standard SQL predicates.

**Comparison operators**

```sql
DELETE FROM employees
WHERE salary < 30000;
```

```sql
DELETE FROM employees
WHERE employment_status <> 'ACTIVE';
```

**AND and OR**

```sql
DELETE FROM employees
WHERE department_id = 3
  AND salary < 25000;
```

```sql
DELETE FROM employees
WHERE department_id = 3
   OR department_id = 4;
```

Use parentheses when combining conditions to make logical precedence explicit:

```sql
DELETE FROM employees
WHERE department_id = 3
  AND (employment_status = 'INACTIVE'
       OR salary < 20000);
```

**BETWEEN**

```sql
DELETE FROM employees
WHERE salary BETWEEN 10000 AND 15000;
```

`BETWEEN` includes both boundary values.

**IN**

```sql
DELETE FROM employees
WHERE department_id IN (2, 4, 6);
```

**LIKE**

```sql
DELETE FROM employees
WHERE email LIKE '%@example.test';
```

**NULL conditions**

```sql
DELETE FROM employees
WHERE manager_id IS NULL;
```

Never use `= NULL` or `<> NULL`. SQL uses `IS NULL` and `IS NOT NULL` for NULL checks.

# 🗁 DELETE with Subqueries

A subquery can determine which rows should be deleted.

**Delete using IN**

```sql
DELETE FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_name = 'Temporary'
);
```

This removes employees belonging to the department named `Temporary`.

**Delete using EXISTS**

```sql
DELETE FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
      AND d.department_status = 'CLOSED'
);
```

This removes employees whose associated department is closed.

**Delete using NOT EXISTS**

```sql
DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

This removes customers who have no associated orders.

Before executing such a statement, verify that deleting these customers is consistent with retention requirements and foreign-key constraints.

# 🗁 DELETE with JOINs

Some database systems support deleting rows based on conditions involving other tables. The syntax differs between database engines.

**MySQL joined DELETE**

```sql
DELETE e
FROM employees e
INNER JOIN departments d
    ON d.department_id = e.department_id
WHERE d.department_status = 'CLOSED';
```

The `DELETE e` clause identifies the target table.

**PostgreSQL DELETE USING**

```sql
DELETE FROM employees e
USING departments d
WHERE d.department_id = e.department_id
  AND d.department_status = 'CLOSED';
```

**SQL Server DELETE with JOIN**

```sql
DELETE e
FROM employees e
INNER JOIN departments d
    ON d.department_id = e.department_id
WHERE d.department_status = 'CLOSED';
```

These examples delete employee rows, not department rows.

**SQLite**

SQLite does not support MySQL-style or SQL Server-style joined `DELETE` syntax. Use a subquery instead:

```sql
DELETE FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_status = 'CLOSED'
);
```

# 🗁 DELETE with CTE

Common Table Expressions (CTEs) can make complex deletion logic easier to read.

**PostgreSQL**

```sql
WITH inactive_employees AS (
    SELECT employee_id
    FROM employees
    WHERE last_login < CURRENT_DATE - INTERVAL '1 year'
)
DELETE FROM employees
WHERE employee_id IN (
    SELECT employee_id
    FROM inactive_employees
);
```

**SQL Server**

```sql
WITH inactive_employees AS (
    SELECT *
    FROM employees
    WHERE last_login < DATEADD(YEAR, -1, GETDATE())
)
DELETE FROM inactive_employees;
```

In SQL Server, the CTE is updatable when its definition permits direct modification of the underlying table.

CTE support and restrictions vary by database. Always verify the syntax for the target engine.

# 🗁 DELETE with RETURNING

Some databases can return information about deleted rows.

**PostgreSQL**

```sql
DELETE FROM employees
WHERE employee_id = 105
RETURNING employee_id, full_name, department_id;
```

**SQLite**

```sql
DELETE FROM employees
WHERE employee_id = 105
RETURNING employee_id, full_name;
```

**SQL Server OUTPUT**

```sql
DELETE FROM employees
OUTPUT
    DELETED.employee_id,
    DELETED.full_name,
    DELETED.department_id
WHERE employee_id = 105;
```

The `DELETED` logical table exposes the values of rows before deletion.

**MySQL**

MySQL does not provide PostgreSQL-style `DELETE ... RETURNING` syntax. A separate `SELECT` can inspect matching records before deletion, preferably within a transaction when consistency matters.

# 🗁 DELETE with LIMIT

Some databases support limiting the number of deleted rows directly.

**MySQL**

```sql
DELETE FROM logs
WHERE created_at < NOW() - INTERVAL 90 DAY
ORDER BY created_at ASC
LIMIT 1000;
```

This removes at most 1,000 matching rows.

**SQLite**

```sql
DELETE FROM logs
WHERE created_at < datetime('now', '-90 days')
ORDER BY created_at ASC
LIMIT 1000;
```

SQLite requires the `SQLITE_ENABLE_UPDATE_DELETE_LIMIT` compile-time option for this syntax.

**PostgreSQL**

PostgreSQL does not support a direct `DELETE ... LIMIT` clause. Use a subquery:

```sql
DELETE FROM logs
WHERE log_id IN (
    SELECT log_id
    FROM logs
    WHERE created_at < CURRENT_TIMESTAMP - INTERVAL '90 days'
    ORDER BY created_at ASC
    LIMIT 1000
);
```

**SQL Server**

Use a CTE or a subquery with `TOP`:

```sql
WITH old_logs AS (
    SELECT TOP (1000) *
    FROM logs
    WHERE created_at < DATEADD(DAY, -90, GETDATE())
    ORDER BY created_at ASC
)
DELETE FROM old_logs;
```

When processing large tables, use a stable ordering column and repeat the operation in controlled batches.

# 🗁 DELETE with Foreign Keys

Foreign-key constraints protect relationships between tables.

Consider these tables:

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

Deleting a department referenced by employees may fail because the foreign-key constraint prevents orphaned references.

```sql
DELETE FROM departments
WHERE department_id = 10;
```

Possible solutions depend on the required business behavior.

**Delete child records first**

```sql
BEGIN;

DELETE FROM employees
WHERE department_id = 10;

DELETE FROM departments
WHERE department_id = 10;

COMMIT;
```

**Use ON DELETE CASCADE**

Define the foreign key with cascading behavior:

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        ON DELETE CASCADE
);
```

Now deleting a referenced department automatically deletes its associated employees.

**Use ON DELETE SET NULL**

```sql
FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
    ON DELETE SET NULL
```

This sets the child table's foreign-key value to `NULL` when the parent record is deleted. The column must permit `NULL`.

Choose cascading behavior carefully because a single parent deletion may remove many dependent records.

# 🗁 DELETE vs TRUNCATE vs DROP

These commands have different purposes.

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Removes rows | Yes | Yes | Removes the table itself |
| Supports WHERE | Yes | No | No |
| Retains table structure | Yes | Yes | No |
| Row-level delete triggers | Usually | Database-dependent | No |
| Identity reset | Usually no | Database-dependent | Not applicable |
| Transaction behavior | Database-dependent | Database-dependent | Database-dependent |
| Typical purpose | Selective or complete row deletion | Efficiently empty a table | Remove a database object |

Examples:

```sql
DELETE FROM employees
WHERE employee_id = 101;
```

```sql
TRUNCATE TABLE employees;
```

```sql
DROP TABLE employees;
```

Do not treat these commands as interchangeable. Their behavior, permissions, locking, logging, and rollback characteristics vary across database systems.

# 🗁 DELETE with Transactions

Transactions provide a way to group deletion operations and commit or roll them back as a unit.

**Basic transaction**

```sql
BEGIN;

DELETE FROM employees
WHERE employment_status = 'INACTIVE';

-- Verify the result before committing.
SELECT COUNT(*)
FROM employees
WHERE employment_status = 'INACTIVE';

COMMIT;
```

**Rollback**

```sql
BEGIN;

DELETE FROM employees
WHERE department_id = 99;

ROLLBACK;
```

`ROLLBACK` cancels the transaction's uncommitted changes when the database and storage engine support transactional rollback for the affected operation.

**Savepoints**

```sql
BEGIN;

DELETE FROM employees
WHERE department_id = 10;

SAVEPOINT after_department_cleanup;

DELETE FROM employees
WHERE department_id = 20;

ROLLBACK TO SAVEPOINT after_department_cleanup;

COMMIT;
```

The first deletion remains part of the transaction, while the second deletion is rolled back.

**Important:** Some operations, including certain `TRUNCATE` implementations and DDL statements, have database-specific transaction behavior. Do not assume every deletion-related operation can be rolled back identically.

# 🗁 Soft Delete

A soft delete marks a record as deleted instead of physically removing it.

This approach is useful when records must remain available for auditing, recovery, historical reporting, or business workflows.

Add a deletion marker:

```sql
ALTER TABLE employees
ADD COLUMN deleted_at TIMESTAMP NULL;
```

Mark a record as deleted:

```sql
UPDATE employees
SET deleted_at = CURRENT_TIMESTAMP
WHERE employee_id = 105;
```

Retrieve active records:

```sql
SELECT *
FROM employees
WHERE deleted_at IS NULL;
```

Retrieve deleted records:

```sql
SELECT *
FROM employees
WHERE deleted_at IS NOT NULL;
```

Restore a record:

```sql
UPDATE employees
SET deleted_at = NULL
WHERE employee_id = 105;
```

A Boolean column can also be used:

```sql
ALTER TABLE employees
ADD COLUMN is_deleted BOOLEAN DEFAULT FALSE;
```

Mark as deleted:

```sql
UPDATE employees
SET is_deleted = TRUE
WHERE employee_id = 105;
```

Retrieve active records:

```sql
SELECT *
FROM employees
WHERE is_deleted = FALSE;
```

Soft deletion requires consistent filtering across application queries, reports, APIs, and administrative tools. Consider indexes and uniqueness constraints that account for deleted records.

# 🗁 Hard Delete vs Soft Delete

| Feature | Hard Delete | Soft Delete |
|---|---|---|
| Physical row removal | Yes | No |
| Recovery | Requires backup or another recovery mechanism | Usually possible |
| Storage usage | Frees row storage according to database behavior | Retains the row |
| Audit history | Requires separate auditing | Can retain deletion metadata |
| Query complexity | Usually simpler | Requires active/deleted filtering |
| Typical use | Permanent removal | Reversible business deletion |

Soft deletion is not a substitute for a proper data-retention policy. Records may still need to be permanently removed when retention periods expire or applicable requirements demand it.

# 🗁 Delete Duplicate Records

A common cleanup task is removing duplicate rows while preserving one record.

The exact approach depends on the database and how duplicates are defined.

**PostgreSQL using ROW_NUMBER**

```sql
WITH duplicates AS (
    SELECT
        employee_id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY employee_id
        ) AS row_num
    FROM employees
)
DELETE FROM employees
WHERE employee_id IN (
    SELECT employee_id
    FROM duplicates
    WHERE row_num > 1
);
```

This preserves the row with the smallest `employee_id` for each email value.

**SQL Server using a CTE**

```sql
WITH duplicates AS (
    SELECT
        employee_id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY employee_id
        ) AS row_num
    FROM employees
)
DELETE FROM duplicates
WHERE row_num > 1;
```

**MySQL using a self-join**

```sql
DELETE e1
FROM employees e1
INNER JOIN employees e2
    ON e1.email = e2.email
   AND e1.employee_id > e2.employee_id;
```

This preserves the row with the smallest employee ID for each matching email.

Before deleting duplicates, determine whether `NULL` values, case sensitivity, whitespace, and normalization should affect duplicate detection.

After cleanup, consider enforcing uniqueness:

```sql
ALTER TABLE employees
ADD CONSTRAINT unique_employee_email UNIQUE (email);
```

# 🗁 Delete Old Records

Periodic cleanup is a common maintenance operation.

**Delete records older than a specified date**

```sql
DELETE FROM logs
WHERE created_at < '2025-01-01';
```

**PostgreSQL**

```sql
DELETE FROM logs
WHERE created_at < CURRENT_TIMESTAMP - INTERVAL '90 days';
```

**MySQL**

```sql
DELETE FROM logs
WHERE created_at < NOW() - INTERVAL 90 DAY;
```

**SQL Server**

```sql
DELETE FROM logs
WHERE created_at < DATEADD(DAY, -90, GETDATE());
```

**SQLite**

```sql
DELETE FROM logs
WHERE created_at < datetime('now', '-90 days');
```

For large tables, prefer scheduled batch deletion instead of one massive operation. This can reduce long-running transactions, lock contention, transaction-log pressure, and replication lag.

# 🗁 Delete with Application Code

Application code should use parameterized SQL rather than concatenating user input into query strings.

**Node.js with PostgreSQL**

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function deleteEmployee(employeeId: number) {
  const result = await pool.query(
    `
      DELETE FROM employees
      WHERE employee_id = $1
      RETURNING employee_id, full_name
    `,
    [employeeId]
  );

  return result.rows[0] ?? null;
}
```

**Node.js with MySQL**

```typescript
import mysql from "mysql2/promise";

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
});

async function deleteEmployee(employeeId: number) {
  const [result] = await pool.execute(
    `
      DELETE FROM employees
      WHERE employee_id = ?
    `,
    [employeeId]
  );

  return result;
}
```

**Important application practices**

* Validate identifiers and business rules before deletion.
* Use parameterized queries for all user-supplied values.
* Check the affected-row count or returned records.
* Handle foreign-key violations and other database errors.
* Use transactions when multiple related operations must succeed together.
* Apply authorization checks before allowing destructive actions.
* Avoid exposing raw database errors to end users.

Parameters represent values, not SQL identifiers. If an application dynamically selects a table or column, use a strict allowlist rather than passing arbitrary user input as an identifier.

# 🗁 Safe DELETE Workflow

A reliable deletion workflow separates inspection, execution, and verification.

```mermaid
flowchart TD
    A["Identify records to delete"] --> B["Build DELETE condition"]
    B --> C["Run SELECT with the same condition"]
    C --> D["Review matching records"]
    D --> E{"Are the records correct?"}
    E -->|No| F["Revise the condition"]
    F --> C
    E -->|Yes| G["Begin transaction"]
    G --> H["Execute DELETE"]
    H --> I["Check affected rows"]
    I --> J{"Result expected?"}
    J -->|No| K["ROLLBACK"]
    J -->|Yes| L["COMMIT"]
    K --> M["Investigate and retry"]
    L --> N["Verify final database state"]
```

Example:

```sql
-- Inspect the records.
SELECT *
FROM employees
WHERE department_id = 5
  AND employment_status = 'INACTIVE';

-- Execute the deletion inside a transaction.
BEGIN;

DELETE FROM employees
WHERE department_id = 5
  AND employment_status = 'INACTIVE';

-- Inspect the remaining matching records.
SELECT *
FROM employees
WHERE department_id = 5
  AND employment_status = 'INACTIVE';

-- Commit only after verification.
COMMIT;
```

For PostgreSQL, `DELETE ... RETURNING` can provide direct confirmation of the affected rows. For other databases, use the relevant affected-row reporting mechanism.

# 🗁 DELETE Performance Considerations

Deleting a large number of rows can affect database performance.

**Index filtering columns**

```sql
CREATE INDEX idx_employees_department_status
ON employees (department_id, employment_status);
```

An appropriate index may help the database locate matching records efficiently.

Indexes also increase the cost of modifying data, so create them based on actual query patterns.

**Delete in batches**

Instead of deleting millions of rows in one transaction, process smaller groups.

PostgreSQL example:

```sql
WITH batch AS (
    SELECT log_id
    FROM logs
    WHERE created_at < CURRENT_TIMESTAMP - INTERVAL '90 days'
    ORDER BY log_id
    LIMIT 1000
)
DELETE FROM logs
WHERE log_id IN (
    SELECT log_id
    FROM batch
);
```

Repeat the statement until no matching rows remain.

**Understand execution plans**

PostgreSQL:

```sql
EXPLAIN
DELETE FROM employees
WHERE department_id = 5;
```

MySQL:

```sql
EXPLAIN
DELETE FROM employees
WHERE department_id = 5;
```

SQL Server:

```sql
SET SHOWPLAN_TEXT ON;
GO

DELETE FROM employees
WHERE department_id = 5;
GO

SET SHOWPLAN_TEXT OFF;
GO
```

Execution-plan support and output vary by database version. Use the appropriate plan-inspection feature before running expensive operations.

**Consider operational impact**

* Large deletes can generate substantial transaction logs or write-ahead logs.
* Foreign-key checks may increase execution time.
* Cascading deletes can affect many related tables.
* Long transactions may hold locks and delay other operations.
* Replication systems may experience lag.
* Deleted space may not immediately be returned to the operating system.
* Database-specific maintenance may be needed to reclaim or reuse storage.

# 🗁 Common DELETE Mistakes

**Forgetting WHERE**

```sql
DELETE FROM employees;
```

This removes every row.

Use a selective condition:

```sql
DELETE FROM employees
WHERE employee_id = 105;
```

**Using the wrong condition**

```sql
DELETE FROM employees
WHERE department_id = 5
   OR employment_status = 'INACTIVE';
```

This deletes rows matching either condition, potentially removing more records than intended.

If both conditions must match:

```sql
DELETE FROM employees
WHERE department_id = 5
  AND employment_status = 'INACTIVE';
```

**Using equality with NULL**

Incorrect:

```sql
DELETE FROM employees
WHERE manager_id = NULL;
```

Correct:

```sql
DELETE FROM employees
WHERE manager_id IS NULL;
```

**Ignoring foreign-key constraints**

Deleting a parent row can fail when child rows reference it.

Inspect relationships and determine the required deletion order or cascading behavior.

**Deleting without checking affected rows**

Always verify how many rows were affected and whether the result matches expectations.

**Assuming DELETE resets identity values**

`DELETE` generally does not reset auto-increment or identity sequences. The exact behavior of identity generators depends on the database.

**Using hard deletion when history is required**

For business records that must remain auditable or recoverable, consider soft deletion or a separate archival strategy.

# 🗁 Best Practices

* Always write an explicit `WHERE` clause when selective deletion is intended.
* Run a `SELECT` with the same condition before executing a destructive statement.
* Use primary keys or other appropriately selective conditions.
* Wrap related deletion operations in transactions.
* Verify affected-row counts before committing when possible.
* Understand foreign-key constraints and cascading behavior.
* Prefer soft deletion when recovery or historical visibility is required.
* Use batch processing for large cleanup operations.
* Use parameterized queries in application code.
* Restrict deletion permissions according to least-privilege principles.
* Maintain backups and test restoration procedures.
* Record important destructive operations in an audit trail.
* Review retention and compliance requirements before permanently deleting data.
* Add appropriate constraints to prevent duplicate or invalid records from reappearing.

# 🗁 Quick Reference

| Operation | SQL |
|---|---|
| Delete one row | `DELETE FROM employees WHERE employee_id = 1;` |
| Delete multiple rows | `DELETE FROM employees WHERE department_id = 5;` |
| Delete all rows | `DELETE FROM employees;` |
| Delete with IN | `DELETE FROM employees WHERE department_id IN (2, 3);` |
| Delete with EXISTS | `DELETE FROM employees WHERE EXISTS (...);` |
| Delete with NULL | `DELETE FROM employees WHERE manager_id IS NULL;` |
| Delete older records | `DELETE FROM logs WHERE created_at < '2025-01-01';` |
| Delete and return rows | `DELETE FROM employees WHERE employee_id = 1 RETURNING *;` |
| Remove all table rows | `TRUNCATE TABLE employees;` |
| Remove the table | `DROP TABLE employees;` |
| Soft delete | `UPDATE employees SET deleted_at = CURRENT_TIMESTAMP WHERE employee_id = 1;` |
| Roll back deletion | `ROLLBACK;` |

# 🗁 Official Documentation

* [PostgreSQL DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
* [PostgreSQL TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
* [MySQL DELETE](https://dev.mysql.com/doc/refman/8.4/en/delete.html)
* [MySQL TRUNCATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/truncate-table.html)
* [SQL Server DELETE](https://learn.microsoft.com/en-us/sql/t-sql/statements/delete-transact-sql)
* [SQLite DELETE](https://www.sqlite.org/lang_delete.html)
* [SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html)
