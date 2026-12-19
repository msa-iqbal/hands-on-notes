# SQL SELECT

The SQL `SELECT` statement retrieves data from one or more database tables or other queryable sources. It is one of the most frequently used SQL commands and forms the foundation of database querying.

This document covers selecting columns, filtering records, sorting results, limiting rows, using aliases, removing duplicates, and writing practical queries.

# 🗁 Basic SELECT Syntax

The general syntax is:

```sql
SELECT column1, column2
FROM table_name;
```

Example:

```sql
SELECT name, email
FROM employees;
```

This query retrieves the `name` and `email` columns from the `employees` table.

# 🗁 Select All Columns

Use `*` to retrieve every column.

```sql
SELECT *
FROM employees;
```

Although convenient during development, avoid `SELECT *` in production queries when only specific columns are needed.

Explicit column selection improves readability, reduces unnecessary data transfer, and makes queries less sensitive to schema changes.

# 🗁 Select Specific Columns

Specify the required columns separated by commas.

```sql
SELECT
    id,
    name,
    email,
    salary
FROM employees;
```

Column order in the result follows the order specified in the `SELECT` clause.

# 🗁 Select Distinct Values

Use `DISTINCT` to eliminate duplicate rows from the result.

```sql
SELECT DISTINCT department_id
FROM employees;
```

Retrieve unique combinations of multiple columns:

```sql
SELECT DISTINCT
    department_id,
    salary
FROM employees;
```

`DISTINCT` applies to the complete selected row, not independently to each column.

# 🗁 Column Aliases

Aliases provide temporary names for columns in query results.

Use `AS` to define an alias.

```sql
SELECT
    name AS employee_name,
    email AS contact_email,
    salary AS monthly_salary
FROM employees;
```

The `AS` keyword is optional in many SQL dialects:

```sql
SELECT
    name employee_name,
    salary monthly_salary
FROM employees;
```

Use clear aliases to make query results easier to understand.

# 🗁 Table Aliases

Table aliases provide shorter names for tables.

```sql
SELECT
    e.id,
    e.name,
    e.salary
FROM employees AS e;
```

The `AS` keyword is optional for table aliases in most common SQL dialects:

```sql
SELECT
    e.id,
    e.name
FROM employees e;
```

Aliases become particularly useful when joining multiple tables.

# 🗁 WHERE Clause

The `WHERE` clause filters records according to a condition.

```sql
SELECT *
FROM employees
WHERE department_id = 1;
```

Retrieve employees earning more than 40000:

```sql
SELECT
    name,
    salary
FROM employees
WHERE salary > 40000;
```

Common comparison operators:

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
SELECT *
FROM employees
WHERE salary >= 40000;
```

# 🗁 AND Operator

Use `AND` when all specified conditions must be true.

```sql
SELECT *
FROM employees
WHERE department_id = 1
  AND salary > 40000;
```

This retrieves employees in department `1` whose salary exceeds `40000`.

# 🗁 OR Operator

Use `OR` when at least one condition must be true.

```sql
SELECT *
FROM employees
WHERE department_id = 1
   OR department_id = 2;
```

# 🗁 NOT Operator

Use `NOT` to reverse a condition.

```sql
SELECT *
FROM employees
WHERE NOT department_id = 1;
```

This excludes employees belonging to department `1`.

# 🗁 Combining Conditions

Use parentheses to control logical evaluation and make complex conditions easier to understand.

```sql
SELECT *
FROM employees
WHERE
    (department_id = 1 OR department_id = 2)
    AND salary >= 40000;
```

Without parentheses, SQL evaluates `AND` before `OR` according to operator precedence.

# 🗁 BETWEEN Operator

Use `BETWEEN` to select values within an inclusive range.

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 40000 AND 50000;
```

Both boundary values are included.

For dates:

```sql
SELECT *
FROM employees
WHERE hire_date BETWEEN
    '2023-01-01' AND '2024-12-31';
```

`BETWEEN` is inclusive. When filtering timestamp columns, consider using a half-open interval instead of an inclusive end date.

# 🗁 IN Operator

Use `IN` to match any value from a specified list.

```sql
SELECT *
FROM employees
WHERE department_id IN (1, 2, 3);
```

This is equivalent to:

```sql
SELECT *
FROM employees
WHERE department_id = 1
   OR department_id = 2
   OR department_id = 3;
```

Use `NOT IN` to exclude listed values:

```sql
SELECT *
FROM employees
WHERE department_id NOT IN (2, 3);
```

Be careful when a `NOT IN` list or subquery contains `NULL`. SQL's three-valued logic can cause the condition to evaluate to unknown instead of true.

# 🗁 LIKE Operator

Use `LIKE` to search for text patterns.

The common wildcard characters are:

| Wildcard | Meaning |
|---|---|
| `%` | Zero or more characters |
| `_` | Exactly one character |

Find names beginning with `M`:

```sql
SELECT *
FROM employees
WHERE name LIKE 'M%';
```

Find names ending with `n`:

```sql
SELECT *
FROM employees
WHERE name LIKE '%n';
```

Find names containing `ham`:

```sql
SELECT *
FROM employees
WHERE name LIKE '%ham%';
```

Find names with exactly five characters:

```sql
SELECT *
FROM employees
WHERE name LIKE '_____';
```

Case sensitivity depends on the database system, collation, and configuration. PostgreSQL also provides `ILIKE` for case-insensitive pattern matching.

```sql
SELECT *
FROM employees
WHERE name ILIKE 'm%';
```

# 🗁 IS NULL and IS NOT NULL

SQL uses `NULL` to represent missing or unknown values.

Use `IS NULL` to find rows with null values.

```sql
SELECT *
FROM employees
WHERE email IS NULL;
```

Use `IS NOT NULL` to find rows with available values.

```sql
SELECT *
FROM employees
WHERE email IS NOT NULL;
```

Do not compare null values using `=` or `<>`.

Incorrect:

```sql
SELECT *
FROM employees
WHERE email = NULL;
```

Correct:

```sql
SELECT *
FROM employees
WHERE email IS NULL;
```

# 🗁 ORDER BY Clause

Use `ORDER BY` to sort query results.

Sort by salary in ascending order:

```sql
SELECT
    name,
    salary
FROM employees
ORDER BY salary ASC;
```

Sort by salary in descending order:

```sql
SELECT
    name,
    salary
FROM employees
ORDER BY salary DESC;
```

`ASC` is the default sort direction.

# 🗁 Sort by Multiple Columns

Specify multiple columns to create secondary sorting rules.

```sql
SELECT
    name,
    department_id,
    salary
FROM employees
ORDER BY
    department_id ASC,
    salary DESC;
```

This sorts employees by department first and salary within each department.

# 🗁 Sort by Column Position

Some databases allow ordering by the position of a selected column.

```sql
SELECT
    name,
    salary
FROM employees
ORDER BY 2 DESC;
```

This sorts by the second selected column, `salary`.

Using explicit column names is generally more readable and less error-prone.

# 🗁 NULL Sorting

The position of `NULL` values during sorting varies between database systems.

Some databases support explicit null ordering:

```sql
SELECT
    name,
    email
FROM employees
ORDER BY email ASC NULLS LAST;
```

PostgreSQL supports `NULLS FIRST` and `NULLS LAST`. Other databases may require a different expression.

# 🗁 LIMIT Clause

Use `LIMIT` to restrict the number of returned rows.

```sql
SELECT *
FROM employees
LIMIT 5;
```

Retrieve the three highest-paid employees:

```sql
SELECT
    name,
    salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

`LIMIT` is supported by PostgreSQL, MySQL, and SQLite.

SQL Server uses `TOP` or `OFFSET/FETCH` for similar operations.

# 🗁 OFFSET Clause

Use `OFFSET` to skip a specified number of rows.

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 10 OFFSET 20;
```

This skips the first 20 rows and returns up to the next 10.

`OFFSET` is commonly used for pagination.

# 🗁 Pagination

Pagination divides a large result set into smaller groups of records.

For page-based pagination, calculate the offset using:

$$
\text{Offset} = (\text{Page Number} - 1) \times \text{Page Size}
$$

Example:

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 10 OFFSET 0;
```

This retrieves the first page.

Second page:

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 10 OFFSET 10;
```

Third page:

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 10 OFFSET 20;
```

Always use a deterministic `ORDER BY` clause for pagination. Without a stable ordering, records may appear in inconsistent positions between requests.

For large datasets, keyset pagination can be more efficient than increasingly large offsets.

```sql
SELECT *
FROM employees
WHERE id > 100
ORDER BY id
LIMIT 10;
```

This example assumes `id` is a unique, sequential key and uses the last retrieved ID as the pagination cursor.

# 🗁 FETCH FIRST and SQL Standard Pagination

Standard SQL supports `FETCH FIRST` for limiting rows in supported database systems.

```sql
SELECT *
FROM employees
ORDER BY id
FETCH FIRST 5 ROWS ONLY;
```

For pagination:

```sql
SELECT *
FROM employees
ORDER BY id
OFFSET 10 ROWS
FETCH NEXT 5 ROWS ONLY;
```

Support and exact syntax vary by database system.

# 🗁 SELECT with Expressions

You can calculate values directly in a query.

```sql
SELECT
    name,
    salary,
    salary * 12 AS annual_salary
FROM employees;
```

Calculate a salary increase:

```sql
SELECT
    name,
    salary,
    salary * 1.10 AS increased_salary
FROM employees;
```

Perform arithmetic operations:

```sql
SELECT
    100 + 50 AS addition,
    100 - 50 AS subtraction,
    100 * 2 AS multiplication,
    100 / 2 AS division;
```

Integer division behavior depends on the database and operand types. Use decimal values or explicit casting when fractional results are required.

# 🗁 String Functions

SQL provides functions for manipulating text values.

**UPPER**

```sql
SELECT UPPER(name) AS uppercase_name
FROM employees;
```

**LOWER**

```sql
SELECT LOWER(name) AS lowercase_name
FROM employees;
```

**LENGTH**

```sql
SELECT LENGTH(name) AS name_length
FROM employees;
```

Function names and character-count behavior vary across databases. For example, SQL Server commonly uses `LEN()`.

**TRIM**

```sql
SELECT TRIM(name) AS trimmed_name
FROM employees;
```

**CONCAT**

```sql
SELECT CONCAT(name, ' - ', email) AS employee_info
FROM employees;
```

**SUBSTRING**

```sql
SELECT SUBSTRING(name, 1, 3) AS short_name
FROM employees;
```

String function syntax and indexing conventions can vary between database systems.

# 🗁 Numeric Functions

**ROUND**

```sql
SELECT ROUND(salary, 2) AS rounded_salary
FROM employees;
```

**ABS**

```sql
SELECT ABS(-100) AS absolute_value;
```

**CEIL and FLOOR**

```sql
SELECT
    CEIL(12.3) AS rounded_up,
    FLOOR(12.8) AS rounded_down;
```

Some databases use `CEILING()` instead of `CEIL()`.

**MOD**

```sql
SELECT MOD(10, 3) AS remainder;
```

# 🗁 Date and Time Functions

Retrieve the current date:

```sql
SELECT CURRENT_DATE;
```

Retrieve the current timestamp:

```sql
SELECT CURRENT_TIMESTAMP;
```

Extract the year:

```sql
SELECT EXTRACT(YEAR FROM hire_date) AS hire_year
FROM employees;
```

Extract the month:

```sql
SELECT EXTRACT(MONTH FROM hire_date) AS hire_month
FROM employees;
```

Calculate the number of days between dates:

```sql
SELECT
    hire_date,
    CURRENT_DATE - hire_date AS days_since_hire
FROM employees;
```

Date arithmetic syntax and result types vary across database systems. Check the target database's date and time documentation.

# 🗁 CASE Expression

Use `CASE` to implement conditional logic inside a query.

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 50000 THEN 'High'
        WHEN salary >= 40000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM employees;
```

`CASE` evaluates conditions in order and returns the result associated with the first matching condition.

Use `CASE` for conditional labels, calculations, and result transformations.

# 🗁 COALESCE Function

Use `COALESCE` to return the first non-null expression.

```sql
SELECT
    name,
    COALESCE(email, 'No email available') AS contact_email
FROM employees;
```

Example with multiple values:

```sql
SELECT COALESCE(
    NULL,
    NULL,
    'Default Value'
) AS result;
```

`COALESCE` is useful for handling missing values in query results.

# 🗁 NULLIF Function

Use `NULLIF` to return `NULL` when two expressions are equal.

```sql
SELECT NULLIF(10, 10) AS result;
```

A practical example is preventing division by zero:

```sql
SELECT
    total_sales / NULLIF(total_orders, 0) AS average_sale
FROM sales_summary;
```

The result is `NULL` when `total_orders` is zero.

# 🗁 SELECT with Subqueries

A subquery is a query nested inside another SQL statement.

Retrieve employees earning more than the average salary:

```sql
SELECT
    name,
    salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Use a subquery in the `SELECT` list:

```sql
SELECT
    name,
    salary,
    (
        SELECT AVG(salary)
        FROM employees
    ) AS average_salary
FROM employees;
```

Subqueries can appear in several places, including `SELECT`, `FROM`, and `WHERE`.

# 🗁 SELECT with EXISTS

Use `EXISTS` to test whether a subquery returns at least one row.

```sql
SELECT *
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

Retrieve departments that have no employees:

```sql
SELECT *
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

`EXISTS` is useful for checking related records without returning columns from the related table.

# 🗁 SELECT with JOIN

A `JOIN` retrieves related information from multiple tables.

Retrieve employees with their department names:

```sql
SELECT
    e.id,
    e.name,
    d.name AS department_name
FROM employees AS e
INNER JOIN departments AS d
    ON e.department_id = d.id;
```

Retrieve all employees, including those without a matching department:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees AS e
LEFT JOIN departments AS d
    ON e.department_id = d.id;
```

For detailed join types and examples, see [JOINs](./05-joins.md).

# 🗁 SELECT with GROUP BY

Use `GROUP BY` to group rows that share the same values in specified columns.

Count employees in each department:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

Calculate average salary by department:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

Use `HAVING` to filter grouped results:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 1;
```

For aggregation concepts and advanced examples, see [Aggregation](./06-aggregation.md).

# 🗁 SELECT with Common Table Expressions

A Common Table Expression (CTE) creates a named temporary result set for a single SQL statement.

```sql
WITH high_salary_employees AS (
    SELECT
        id,
        name,
        salary
    FROM employees
    WHERE salary >= 40000
)
SELECT *
FROM high_salary_employees;
```

CTEs improve query organization and readability.

For detailed CTE examples, see [Common Table Expressions](./08-cte.md).

# 🗁 SELECT with Window Functions

Window functions perform calculations across related rows without collapsing them into a single grouped result.

```sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

Rank employees by salary:

```sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

For ranking, partitioning, and analytical queries, see [Window Functions](./09-window-functions.md).

# 🗁 Logical Query Processing Order

Although a `SELECT` statement is written starting with `SELECT`, its logical processing order is different.

```mermaid
flowchart TD
    A[FROM and JOIN] --> B[WHERE]
    B --> C[GROUP BY]
    C --> D[HAVING]
    D --> E[SELECT]
    E --> F[DISTINCT]
    F --> G[ORDER BY]
    G --> H[LIMIT or FETCH]
```

This is a simplified logical processing model. Actual physical execution is determined by the database optimizer.

Understanding this order helps explain why a `SELECT` alias generally cannot be referenced in the `WHERE` clause of the same query.

# 🗁 SELECT Clause Execution Considerations

**Filtering before grouping**

`WHERE` filters individual rows before grouping.

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
WHERE salary >= 30000
GROUP BY department_id;
```

**Filtering after grouping**

`HAVING` filters groups after aggregation.

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) >= 40000;
```

**Avoid relying on implicit ordering**

Without `ORDER BY`, a query does not guarantee a particular result order.

```sql
SELECT *
FROM employees
ORDER BY id ASC;
```

# 🗁 Practical SELECT Queries

**Retrieve all employees**

```sql
SELECT *
FROM employees;
```

**Retrieve employee names and salaries**

```sql
SELECT
    name,
    salary
FROM employees;
```

**Find employees in the IT department**

```sql
SELECT
    e.name,
    d.name AS department
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id
WHERE d.name = 'IT';
```

**Find employees earning between 40000 and 50000**

```sql
SELECT
    name,
    salary
FROM employees
WHERE salary BETWEEN 40000 AND 50000;
```

**Find employees hired after a particular date**

```sql
SELECT
    name,
    hire_date
FROM employees
WHERE hire_date > '2023-01-01';
```

**Find employees whose names start with M**

```sql
SELECT *
FROM employees
WHERE name LIKE 'M%';
```

**Find employees without an email address**

```sql
SELECT *
FROM employees
WHERE email IS NULL;
```

**Retrieve the highest-paid employee**

```sql
SELECT
    name,
    salary
FROM employees
ORDER BY salary DESC
LIMIT 1;
```

If multiple employees share the highest salary, this query returns only one row. To retrieve all employees tied for the highest salary, use a subquery:

```sql
SELECT
    name,
    salary
FROM employees
WHERE salary = (
    SELECT MAX(salary)
    FROM employees
);
```

**Retrieve the number of employees**

```sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

**Retrieve employees with their annual salary**

```sql
SELECT
    name,
    salary,
    salary * 12 AS annual_salary
FROM employees;
```

**Retrieve employee information with a fallback value**

```sql
SELECT
    name,
    COALESCE(email, 'Not Provided') AS email
FROM employees;
```

# 🗁 Query Performance Considerations

Efficient `SELECT` queries reduce unnecessary database work.

**Select only required columns**

Prefer:

```sql
SELECT id, name
FROM employees;
```

Instead of:

```sql
SELECT *
FROM employees;
```

**Filter records early**

```sql
SELECT
    id,
    name,
    salary
FROM employees
WHERE department_id = 1;
```

**Index frequently filtered columns when justified**

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

An index may improve filtering and joining performance, but it also introduces storage and maintenance overhead. Evaluate indexes using actual query patterns and execution plans.

**Avoid unnecessary functions on indexed columns**

A function applied to an indexed column can prevent efficient use of a conventional index in some query plans.

For example:

```sql
SELECT *
FROM employees
WHERE LOWER(name) = 'muhammad';
```

Depending on the database, an expression index, functional index, or suitable collation may improve this query.

**Inspect the execution plan**

PostgreSQL:

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department_id = 1;
```

MySQL:

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department_id = 1;
```

SQL Server:

```sql
SET SHOWPLAN_TEXT ON;

SELECT *
FROM employees
WHERE department_id = 1;

SET SHOWPLAN_TEXT OFF;
```

Execution-plan commands and options differ between database systems.

# 🗁 Common SELECT Mistakes

**Using `=` with NULL**

Incorrect:

```sql
SELECT *
FROM employees
WHERE email = NULL;
```

Correct:

```sql
SELECT *
FROM employees
WHERE email IS NULL;
```

**Using an aggregate function in WHERE**

Incorrect:

```sql
SELECT department_id, AVG(salary)
FROM employees
WHERE AVG(salary) > 40000
GROUP BY department_id;
```

Correct:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 40000;
```

**Forgetting ORDER BY with LIMIT**

Potentially unpredictable:

```sql
SELECT *
FROM employees
LIMIT 5;
```

More reliable:

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 5;
```

**Using SELECT aliases in WHERE**

Incorrect in common SQL implementations:

```sql
SELECT
    salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 500000;
```

Use the expression directly:

```sql
SELECT
    salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 500000;
```

Alternatively, use a derived table:

```sql
SELECT *
FROM (
    SELECT
        name,
        salary * 12 AS annual_salary
    FROM employees
) AS employee_salaries
WHERE annual_salary > 500000;
```

**Using NOT IN with nullable subquery results**

Potentially problematic:

```sql
SELECT *
FROM departments
WHERE id NOT IN (
    SELECT department_id
    FROM employees
);
```

If the subquery returns `NULL`, the result may be unexpected. Prefer `NOT EXISTS` for this kind of relationship check:

```sql
SELECT *
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

# 🗁 Best Practices

* Use explicit column names instead of `SELECT *` in production queries.
* Use meaningful aliases for calculated columns.
* Apply `WHERE` conditions to retrieve only required records.
* Use `DISTINCT` only when duplicate elimination is necessary.
* Use `ORDER BY` whenever result ordering matters.
* Use deterministic ordering for pagination.
* Use `IS NULL` and `IS NOT NULL` for null comparisons.
* Use parentheses when combining complex logical conditions.
* Use `EXISTS` or `NOT EXISTS` for existence checks.
* Understand the difference between `WHERE` and `HAVING`.
* Use appropriate indexes based on actual query workloads.
* Avoid unnecessary transformations on indexed columns.
* Use parameterized queries in application code.
* Inspect execution plans when queries perform poorly.
* Test queries with realistic data volumes.
* Check database-specific syntax before moving queries between database systems.

# 🗁 Quick Reference

| Requirement | SQL |
|---|---|
| Retrieve all columns | `SELECT * FROM table_name;` |
| Retrieve specific columns | `SELECT id, name FROM table_name;` |
| Remove duplicate rows | `SELECT DISTINCT column FROM table_name;` |
| Rename a column | `SELECT name AS employee_name FROM employees;` |
| Filter records | `WHERE condition` |
| Combine required conditions | `AND` |
| Match alternative conditions | `OR` |
| Reverse a condition | `NOT` |
| Match a range | `BETWEEN` |
| Match a list | `IN` |
| Search text patterns | `LIKE` |
| Find missing values | `IS NULL` |
| Find available values | `IS NOT NULL` |
| Sort ascending | `ORDER BY column ASC` |
| Sort descending | `ORDER BY column DESC` |
| Limit rows | `LIMIT 10` |
| Skip rows | `OFFSET 10` |
| Group records | `GROUP BY column` |
| Filter groups | `HAVING condition` |
| Conditional output | `CASE WHEN ... THEN ... END` |
| First non-null value | `COALESCE(value1, value2)` |
| Check matching records | `EXISTS (subquery)` |
| Retrieve related records | `JOIN` |
| Calculate a result across rows | `OVER()` |

# 🗁 Official Documentation

* [PostgreSQL: SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [MySQL: SELECT Statement](https://dev.mysql.com/doc/refman/8.4/en/select.html)
* [SQLite: SELECT](https://www.sqlite.org/lang_select.html)
* [Microsoft SQL Server: SELECT](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql)
* [Oracle: SELECT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
