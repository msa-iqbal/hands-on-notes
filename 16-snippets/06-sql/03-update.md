# SQL UPDATE

The SQL `UPDATE` statement modifies existing records in a database table. It can change one column, multiple columns, or selected rows based on specified conditions.

This document covers basic update syntax, filtering records, updating multiple columns, using expressions and subqueries, updating through joins, transaction safety, and practical database maintenance patterns.

# 🗁 Basic UPDATE Syntax

The general syntax is:

```sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

Example:

```sql
UPDATE employees
SET salary = 55000
WHERE id = 1;
```

This updates the salary of the employee whose ID is `1`.

The `WHERE` clause determines which records are modified.

# 🗁 Update a Single Column

Use `SET` to assign a new value to a column.

```sql
UPDATE employees
SET name = 'Muhammad Iqbal'
WHERE id = 1;
```

Update an employee's email:

```sql
UPDATE employees
SET email = 'new.email@example.com'
WHERE id = 1;
```

# 🗁 Update Multiple Columns

Multiple columns can be updated in one statement.

```sql
UPDATE employees
SET
    name = 'Muhammad Iqbal',
    email = 'muhammad.iqbal@example.com',
    salary = 60000
WHERE id = 1;
```

Separate assignments with commas.

# 🗁 Update Without WHERE

An `UPDATE` statement without a `WHERE` clause modifies every row in the table.

```sql
UPDATE employees
SET salary = 50000;
```

This sets the salary of all employees to `50000`.

Use this behavior only when changing every record is intentional.

# 🗁 Update with WHERE Conditions

The `WHERE` clause restricts updates to matching records.

```sql
UPDATE employees
SET salary = 45000
WHERE department_id = 1;
```

This updates employees belonging to department `1`.

Use comparison operators to define conditions:

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `<>` | Not equal |
| `!=` | Not equal; supported by many databases |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

Example:

```sql
UPDATE employees
SET salary = 50000
WHERE salary < 40000;
```

# 🗁 Update with AND

Use `AND` when all conditions must be true.

```sql
UPDATE employees
SET salary = 60000
WHERE department_id = 1
  AND salary < 50000;
```

Only employees in department `1` earning less than `50000` are updated.

# 🗁 Update with OR

Use `OR` when at least one condition must be true.

```sql
UPDATE employees
SET salary = 50000
WHERE department_id = 1
   OR department_id = 2;
```

# 🗁 Update with NOT

Use `NOT` to reverse a condition.

```sql
UPDATE employees
SET salary = salary * 1.05
WHERE NOT department_id = 3;
```

This increases the salary of employees outside department `3`.

# 🗁 Update with BETWEEN

Use `BETWEEN` to match values within an inclusive range.

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE salary BETWEEN 30000 AND 40000;
```

Both boundary values are included.

# 🗁 Update with IN

Use `IN` to match multiple possible values.

```sql
UPDATE employees
SET salary = salary * 1.05
WHERE department_id IN (1, 2, 3);
```

Use `NOT IN` to exclude specified values:

```sql
UPDATE employees
SET salary = salary * 1.03
WHERE department_id NOT IN (2, 3);
```

Be careful when a `NOT IN` list or subquery contains `NULL`, because SQL's three-valued logic can prevent the condition from evaluating to true.

# 🗁 Update with LIKE

Use `LIKE` to match text patterns.

```sql
UPDATE employees
SET email = 'unknown@example.com'
WHERE email LIKE '%@old-domain.com';
```

Common wildcards:

| Wildcard | Meaning |
|---|---|
| `%` | Zero or more characters |
| `_` | Exactly one character |

Pattern matching case sensitivity depends on the database system and collation.

# 🗁 Update NULL Values

Use `IS NULL` to identify records containing null values.

```sql
UPDATE employees
SET email = 'not-provided@example.com'
WHERE email IS NULL;
```

Use `IS NOT NULL` to match records with available values.

```sql
UPDATE employees
SET salary = salary + 1000
WHERE salary IS NOT NULL;
```

Do not use `= NULL` or `<> NULL` to compare null values.

# 🗁 Set a Column to NULL

You can explicitly assign `NULL` to a nullable column.

```sql
UPDATE employees
SET email = NULL
WHERE id = 5;
```

The update fails if the column has a `NOT NULL` constraint.

# 🗁 Update Using Arithmetic Expressions

You can calculate new values directly inside an `UPDATE` statement.

Increase every employee's salary by `5000`:

```sql
UPDATE employees
SET salary = salary + 5000;
```

Increase salary by ten percent:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department_id = 1;
```

Decrease product prices by five percent:

```sql
UPDATE products
SET price = price * 0.95
WHERE category_id = 2;
```

Apply a fixed discount:

```sql
UPDATE products
SET price = price - 100
WHERE price >= 1000;
```

The calculation uses each row's existing value.

# 🗁 Update with CASE

Use `CASE` to apply different values according to different conditions.

```sql
UPDATE employees
SET salary = CASE
    WHEN department_id = 1 THEN salary * 1.10
    WHEN department_id = 2 THEN salary * 1.08
    WHEN department_id = 3 THEN salary * 1.05
    ELSE salary
END;
```

This applies different salary increases to employees based on their department.

Update employee status based on salary:

```sql
UPDATE employees
SET status = CASE
    WHEN salary >= 50000 THEN 'Senior'
    WHEN salary >= 35000 THEN 'Mid-level'
    ELSE 'Junior'
END;
```

`CASE` is useful when several conditional updates can be expressed in one statement.

# 🗁 Update with COALESCE

Use `COALESCE` to replace null values with a fallback value.

```sql
UPDATE employees
SET email = COALESCE(email, 'unknown@example.com')
WHERE email IS NULL;
```

You can also use it when updating numeric values:

```sql
UPDATE employees
SET salary = COALESCE(salary, 0) + 1000
WHERE salary IS NULL;
```

This example sets previously null salaries to `1000`.

# 🗁 Update with NULLIF

`NULLIF` returns `NULL` when two expressions are equal.

It is useful when calculations need to avoid invalid zero denominators.

```sql
UPDATE sales_summary
SET average_sale =
    total_sales / NULLIF(total_orders, 0);
```

When `total_orders` is zero, the calculated value becomes `NULL`.

# 🗁 Update with a Subquery

A subquery can provide values for an update.

```sql
UPDATE employees
SET salary = (
    SELECT AVG(salary)
    FROM employees
)
WHERE id = 1;
```

This sets the selected employee's salary to the average salary of all employees.

A scalar subquery must return at most one row. If it returns multiple rows, the database reports an error.

# 🗁 Update Using IN with a Subquery

Update employees belonging to departments located in a particular region.

```sql
UPDATE employees
SET salary = salary * 1.05
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE location = 'Dhaka'
);
```

The subquery identifies the department IDs used by the outer update.

# 🗁 Update Using EXISTS

Use `EXISTS` to update records when related records satisfy a condition.

```sql
UPDATE departments d
SET status = 'Active'
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

This marks departments as active when they have at least one employee.

# 🗁 Update with JOIN

Some database systems support updating a table using data from another table through a join.

**MySQL**

```sql
UPDATE employees e
JOIN departments d
    ON e.department_id = d.id
SET e.department_name = d.name;
```

**PostgreSQL**

PostgreSQL uses `UPDATE ... FROM`:

```sql
UPDATE employees e
SET department_name = d.name
FROM departments d
WHERE e.department_id = d.id;
```

**SQL Server**

```sql
UPDATE e
SET e.department_name = d.name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id;
```

Join-based update syntax differs between database systems.

Ensure that the source relationship produces an unambiguous value for each target row. Multiple matching source rows can produce unpredictable or database-specific results.

# 🗁 Update with FROM

PostgreSQL and SQL Server support `UPDATE ... FROM`.

Example:

```sql
UPDATE employees e
SET salary = e.salary * 1.10
FROM departments d
WHERE e.department_id = d.id
  AND d.name = 'IT';
```

This increases salaries for employees in the IT department.

Do not assume this syntax works unchanged in MySQL or SQLite.

# 🗁 Update with Common Table Expressions

A Common Table Expression (CTE) can organize complex update logic.

PostgreSQL example:

```sql
WITH high_salary_employees AS (
    SELECT id
    FROM employees
    WHERE salary >= 50000
)
UPDATE employees
SET status = 'Senior'
WHERE id IN (
    SELECT id
    FROM high_salary_employees
);
```

A CTE is useful when the records to update require several filtering or calculation steps.

# 🗁 Update with RETURNING

Some database systems can return modified rows directly.

PostgreSQL example:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE id = 1
RETURNING id, name, salary;
```

Return all updated columns:

```sql
UPDATE employees
SET status = 'Active'
WHERE department_id = 1
RETURNING *;
```

SQLite also supports `RETURNING` in supported versions.

MySQL does not provide PostgreSQL-style `UPDATE ... RETURNING`; SQL Server provides the `OUTPUT` clause.

# 🗁 SQL Server OUTPUT Clause

SQL Server supports `OUTPUT` to return affected rows.

```sql
UPDATE employees
SET salary = salary * 1.10
OUTPUT
    INSERTED.id,
    INSERTED.name,
    DELETED.salary AS old_salary,
    INSERTED.salary AS new_salary
WHERE id = 1;
```

The `INSERTED` and `DELETED` logical tables provide access to new and previous values respectively.

# 🗁 MySQL Update and Verification

MySQL does not provide PostgreSQL-style `RETURNING` for ordinary `UPDATE` statements.

You can execute an update and then retrieve the affected record:

```sql
UPDATE employees
SET salary = 60000
WHERE id = 1;

SELECT id, name, salary
FROM employees
WHERE id = 1;
```

Application code should inspect the database driver's execution result to determine affected rows.

# 🗁 Update with ORDER BY and LIMIT

Some database systems support limiting the number of rows modified.

**MySQL**

```sql
UPDATE employees
SET status = 'Reviewed'
WHERE status = 'Pending'
ORDER BY id ASC
LIMIT 10;
```

This updates up to ten matching records in the specified order.

`ORDER BY` and `LIMIT` support in `UPDATE` is database-specific. Do not assume this syntax is portable.

For databases without this syntax, identify the target rows in a subquery or CTE and update them using a supported form.

# 🗁 Update Date and Timestamp Values

Update a date column:

```sql
UPDATE employees
SET hire_date = '2025-01-15'
WHERE id = 1;
```

Set the current date:

```sql
UPDATE employees
SET hire_date = CURRENT_DATE
WHERE id = 2;
```

Set the current timestamp:

```sql
UPDATE audit_logs
SET updated_at = CURRENT_TIMESTAMP
WHERE id = 1;
```

Date and timestamp functions are widely available, but their data types, time-zone behavior, and precision depend on the database system.

# 🗁 Update Audit Columns

Many applications maintain columns such as:

* `created_at`
* `updated_at`
* `created_by`
* `updated_by`

Example:

```sql
UPDATE employees
SET
    name = 'Muhammad Iqbal',
    updated_at = CURRENT_TIMESTAMP,
    updated_by = 10
WHERE id = 1;
```

An `updated_at` column can also be maintained using database triggers or application logic.

Choose one consistent strategy so that updates do not leave audit information stale.

# 🗁 Update Related Records

When changing related records, maintain referential integrity.

Example:

```sql
UPDATE employees
SET department_id = 2
WHERE id = 1;
```

The new department ID must exist in the referenced `departments` table when a foreign key constraint is enforced.

To move several employees:

```sql
UPDATE employees
SET department_id = 3
WHERE department_id = 2;
```

This moves every employee from department `2` to department `3`.

# 🗁 Update with Transactions

Use transactions when an update is part of a group of related operations.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

This example transfers `500` between two accounts.

If an operation fails, roll back the transaction:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

ROLLBACK;
```

The rollback cancels the uncommitted changes.

# 🗁 Atomic Updates

An atomic update performs a calculation inside the database rather than reading a value into application code, modifying it, and writing it back.

Prefer:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 10
  AND stock > 0;
```

This avoids a common read-modify-write race in which two application requests read the same stock value and overwrite each other's changes.

Check the affected row count to determine whether the stock update succeeded.

For stronger application-level guarantees, use appropriate transaction isolation, constraints, and locking strategies.

# 🗁 Conditional Updates

A condition can prevent invalid state transitions.

Example: update an order only if it is currently pending.

```sql
UPDATE orders
SET status = 'Processing'
WHERE id = 100
  AND status = 'Pending';
```

If the order is not pending, no row is updated.

This technique is useful for workflows that must enforce valid state transitions.

# 🗁 Update with Optimistic Locking

Optimistic locking prevents an update from silently overwriting a record changed by another transaction.

A table may contain a version column:

```sql
CREATE TABLE documents (
    id INTEGER PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    version INTEGER NOT NULL DEFAULT 1
);
```

Update the record only if the version matches the value previously read:

```sql
UPDATE documents
SET
    title = 'Updated Documentation',
    version = version + 1
WHERE id = 1
  AND version = 3;
```

If the affected row count is zero, the record may have been modified or deleted since it was read.

The application should then reload the record and resolve the conflict.

# 🗁 Update with Parameters in Application Code

Use parameterized queries when updating records from application code.

Unsafe example:

```typescript
const query = `
    UPDATE users
    SET email = '${email}'
    WHERE id = ${userId}
`;
```

String interpolation can expose the application to SQL injection.

Use parameters instead.

**Node.js with PostgreSQL**

```typescript
const query = `
    UPDATE users
    SET email = $1
    WHERE id = $2
    RETURNING id, email
`;

const result = await pool.query(query, [
    email,
    userId
]);

console.log(result.rows);
```

**Node.js with MySQL**

```typescript
const query = `
    UPDATE users
    SET email = ?
    WHERE id = ?
`;

const [result] = await connection.execute(query, [
    email,
    userId
]);

console.log(result.affectedRows);
```

Placeholder syntax and result properties depend on the database driver.

# 🗁 Dynamic Column Updates

Applications sometimes allow users to update selected fields.

Do not directly insert user-provided column names into SQL.

Values can be parameterized, but SQL identifiers generally cannot be supplied as ordinary value parameters.

Use an allowlist for permitted columns:

```typescript
const allowedColumns = [
    "name",
    "email",
    "salary"
] as const;

type AllowedColumn = typeof allowedColumns[number];

function isAllowedColumn(
    column: string
): column is AllowedColumn {
    return allowedColumns.includes(
        column as AllowedColumn
    );
}
```

Build dynamic SQL only from validated identifiers, while continuing to parameterize all values.

# 🗁 Safe UPDATE Workflow

Before executing a significant update, identify the target rows and verify the intended changes.

```mermaid
flowchart TD
    A[Identify Update Requirement] --> B[Build WHERE Condition]
    B --> C[Preview Matching Records]
    C --> D{Target Records Correct?}
    D -->|No| B
    D -->|Yes| E[Begin Transaction]
    E --> F[Execute UPDATE]
    F --> G[Verify Affected Rows]
    G --> H{Result Correct?}
    H -->|No| I[ROLLBACK]
    H -->|Yes| J[COMMIT]
```

A practical workflow:

**Preview target records**

```sql
SELECT id, name, salary
FROM employees
WHERE department_id = 1;
```

**Execute the update**

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department_id = 1;
```

**Verify the result**

```sql
SELECT id, name, salary
FROM employees
WHERE department_id = 1;
```

For important operations, perform the update inside a transaction and verify the affected rows before committing.

# 🗁 Common UPDATE Mistakes

**Forgetting WHERE**

Incorrect when only one employee should change:

```sql
UPDATE employees
SET salary = 50000;
```

Correct:

```sql
UPDATE employees
SET salary = 50000
WHERE id = 1;
```

**Using NULL with equality**

Incorrect:

```sql
UPDATE employees
SET status = 'Inactive'
WHERE email = NULL;
```

Correct:

```sql
UPDATE employees
SET status = 'Inactive'
WHERE email IS NULL;
```

**Using AND and OR without parentheses**

Potentially unintended:

```sql
UPDATE employees
SET status = 'Eligible'
WHERE department_id = 1
   OR department_id = 2
   AND salary >= 40000;
```

The expression is evaluated as:

```sql
WHERE department_id = 1
   OR (
       department_id = 2
       AND salary >= 40000
   );
```

If both departments require the salary condition, write:

```sql
UPDATE employees
SET status = 'Eligible'
WHERE (
    department_id = 1
    OR department_id = 2
)
AND salary >= 40000;
```

**Using a subquery that returns multiple rows**

A scalar subquery must return at most one row.

Incorrect if multiple employees match:

```sql
UPDATE employees
SET salary = (
    SELECT salary
    FROM employees
    WHERE department_id = 1
)
WHERE id = 2;
```

Use an aggregate or another query that returns one value:

```sql
UPDATE employees
SET salary = (
    SELECT AVG(salary)
    FROM employees
    WHERE department_id = 1
)
WHERE id = 2;
```

**Updating a key without considering relationships**

Changing a primary key can affect foreign key relationships. Use appropriate foreign key definitions and update rules, or avoid changing stable identifiers unnecessarily.

**Assuming every matched row changed**

A database driver may report affected rows differently depending on whether it counts matched rows or rows whose values actually changed. Understand the driver's behavior when interpreting update results.

# 🗁 Performance Considerations

Efficient updates reduce unnecessary database work and contention.

**Use selective conditions**

```sql
UPDATE employees
SET status = 'Active'
WHERE id = 10;
```

Avoid unnecessarily broad updates.

**Index frequently filtered columns when appropriate**

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

An index can help locate rows for an update, but every affected index also needs maintenance.

**Update only necessary columns**

Prefer:

```sql
UPDATE employees
SET email = 'new@example.com'
WHERE id = 10;
```

Avoid rewriting unrelated columns.

**Batch large updates**

For large tables, updating a limited number of rows per transaction can reduce lock duration, transaction-log growth, and replication pressure.

A database-specific batching strategy should use a stable key or another deterministic selection rule.

**Inspect execution plans**

PostgreSQL:

```sql
EXPLAIN
UPDATE employees
SET salary = salary * 1.05
WHERE department_id = 1;
```

Use execution-plan tools supported by the target database to understand how rows are located and modified.

# 🗁 Best Practices

* Always verify the `WHERE` clause before executing an update.
* Preview matching records with `SELECT` before important updates.
* Use transactions for related or high-impact changes.
* Parameterize values in application queries.
* Use constraints to enforce valid data.
* Update only the columns that need modification.
* Use `CASE` for conditional updates.
* Use `EXISTS` or `IN` when updating based on related records.
* Use database-specific join syntax correctly.
* Check affected row counts.
* Use optimistic locking when concurrent modifications are possible.
* Keep audit columns consistent.
* Avoid unnecessary updates to indexed columns.
* Batch large updates when appropriate.
* Test complex updates on representative data.
* Keep rollback and recovery procedures available for critical operations.

# 🗁 Quick Reference

| Requirement | SQL |
|---|---|
| Update one column | `UPDATE table SET column = value WHERE condition;` |
| Update multiple columns | `SET column1 = value1, column2 = value2` |
| Update all rows | `UPDATE table SET column = value;` |
| Increase a value | `SET salary = salary + 1000` |
| Apply percentage increase | `SET salary = salary * 1.10` |
| Update matching values | `WHERE column IN (...)` |
| Update a range | `WHERE column BETWEEN value1 AND value2` |
| Update null values | `WHERE column IS NULL` |
| Assign NULL | `SET column = NULL` |
| Conditional update | `SET column = CASE WHEN ... THEN ... END` |
| Update from subquery | `SET column = (SELECT ...)` |
| Update when related rows exist | `WHERE EXISTS (SELECT ...)` |
| PostgreSQL update with join | `UPDATE ... SET ... FROM ... WHERE ...` |
| MySQL update with join | `UPDATE ... JOIN ... SET ...` |
| Return updated rows | `RETURNING` or database-specific equivalent |
| Start transaction | `BEGIN;` |
| Commit transaction | `COMMIT;` |
| Roll back transaction | `ROLLBACK;` |
| Inspect query plan | `EXPLAIN UPDATE ...` |

# 🗁 Official Documentation

* [PostgreSQL: UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
* [MySQL: UPDATE Statement](https://dev.mysql.com/doc/refman/8.4/en/update.html)
* [SQLite: UPDATE](https://www.sqlite.org/lang_update.html)
* [Microsoft SQL Server: UPDATE](https://learn.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql)
* [Oracle: UPDATE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/UPDATE.html)
