# SQL RIGHT JOIN

A **RIGHT JOIN**, also called **RIGHT OUTER JOIN**, combines rows from two tables while preserving every row from the right table.

It returns:

* All rows from the right table.
* Matching rows from the left table.
* NULL values for left-table columns when no matching record exists.

RIGHT JOIN is useful when you want to retain every record from a particular table, even when related records do not exist in the other table.

Common use cases include:

* Listing all departments, including departments without employees.
* Displaying all products, including products that have never been ordered.
* Reporting all categories, including empty categories.
* Finding records without corresponding relationships.
* Preserving all records from a reference or lookup table.

# 🗁 Understanding RIGHT JOIN

Consider an organization with two tables.

**employees**

| id | name | department_id |
| ---: | --- | ---: |
| 1 | Alice | 10 |
| 2 | Bob | 20 |
| 3 | Charlie | 10 |
| 4 | David | NULL |

**departments**

| id | name |
| ---: | --- |
| 10 | Engineering |
| 20 | Marketing |
| 30 | Finance |
| 40 | Operations |

Suppose you want to retrieve every department along with its employees.

Using INNER JOIN:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id;
```

This excludes Finance and Operations because they have no matching employees.

Using RIGHT JOIN:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

Result:

| department_name | employee_name |
| --- | --- |
| Engineering | Alice |
| Engineering | Charlie |
| Marketing | Bob |
| Finance | NULL |
| Operations | NULL |

Every department appears.

Finance and Operations have NULL employee names because no matching employee exists.

# 🗁 RIGHT JOIN Syntax

The basic syntax is:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
RIGHT JOIN table2
    ON table1.related_column = table2.related_column;
```

You can also write:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
RIGHT OUTER JOIN table2
    ON table1.related_column = table2.related_column;
```

`RIGHT JOIN` and `RIGHT OUTER JOIN` are equivalent in PostgreSQL.

Components:

| Component | Purpose |
| --- | --- |
| SELECT | Specifies the columns to retrieve |
| FROM | Defines the left table |
| RIGHT JOIN | Defines the right table to preserve |
| ON | Specifies the matching condition |
| WHERE | Filters the joined result |

The table appearing after FROM is the **left table**.

The table appearing after RIGHT JOIN is the **right table**.

The right table is preserved even when no matching left-side record exists.

# 🗁 Understanding the Left and Right Tables

The position of a table determines which unmatched records are preserved.

Example:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

Here:

* `employees` is the left table.
* `departments` is the right table.
* Every department is preserved.

Now reverse the tables and use LEFT JOIN:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.id;
```

The result has the same matching and unmatched-row behavior.

This demonstrates an important relationship:

**RIGHT JOIN can be rewritten as LEFT JOIN by reversing the table order.**

# 🗁 RIGHT JOIN with Primary and Foreign Keys

RIGHT JOIN commonly uses relationships established through primary and foreign keys.

Consider:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT
);
```

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Retrieve every department and its employees:

```sql
SELECT
    d.id AS department_id,
    d.name AS department_name,
    e.id AS employee_id,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

Here:

* `departments.id` identifies each department.
* `employees.department_id` identifies an employee's department.
* Every department is included.

You can also enforce the relationship using a foreign key:

```sql
ALTER TABLE employees
ADD CONSTRAINT fk_employees_department
FOREIGN KEY (department_id)
REFERENCES departments(id);
```

A declared foreign key is useful for maintaining referential integrity, but RIGHT JOIN does not require one.

# 🗁 RIGHT JOIN with WHERE

You can combine RIGHT JOIN with WHERE to filter the joined result.

Example:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
WHERE d.name = 'Engineering';
```

This returns Engineering and its matching employees.

Another example:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
WHERE e.name IS NOT NULL;
```

This excludes departments without employees.

Although RIGHT JOIN preserves the right table initially, WHERE can remove rows from the resulting dataset.

# 🗁 Finding Right-Side Records Without Matching Rows

RIGHT JOIN can identify records in the right table that do not have matching records in the left table.

Example: Find departments without employees.

```sql
SELECT
    d.id,
    d.name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
WHERE e.id IS NULL;
```

Result:

| id | name |
|---:|---|
| 30 | Finance |
| 40 | Operations |

How it works:

* Every department is preserved.
* Matching employee information is attached.
* Departments without employees receive NULL employee columns.
* WHERE selects rows where the employee ID is NULL.

This is a common **anti-join pattern**.

The same requirement can be written using LEFT JOIN:

```sql
SELECT
    d.id,
    d.name
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.id
WHERE e.id IS NULL;
```

Or using NOT EXISTS:

```sql
SELECT
    d.id,
    d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

All three approaches express the requirement to find departments without employees.

# 🗁 RIGHT JOIN with Multiple Conditions

The ON clause can contain multiple conditions.

Example:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
   AND e.is_active = TRUE;
```

This preserves every department but matches only active employees.

A department without active employees remains in the result with NULL employee columns.

Now compare:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
WHERE e.is_active = TRUE;
```

The WHERE condition filters the final result.

Departments without employees are removed because `e.is_active` is NULL for their unmatched rows.

**Key distinction:**

* ON controls which left-side records qualify as matches.
* WHERE filters the final joined rows.

This distinction is important for all outer joins.

# 🗁 RIGHT JOIN with Multiple Tables

RIGHT JOIN can be combined with other joins.

Consider:

```text
departments
├── id
└── name

employees
├── id
├── name
└── department_id

projects
├── id
├── name
└── department_id
```

Retrieve all departments, their employees, and their projects:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name,
    p.name AS project_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
LEFT JOIN projects p
    ON p.department_id = d.id;
```

This preserves every department.

Matching employees and projects are included when available.

If a department has no employees or projects, the corresponding columns contain NULL.

For more complex queries, explicitly controlling join order and grouping with parentheses can make the intended relationship easier to understand.

# 🗁 RIGHT JOIN with Aggregate Functions

RIGHT JOIN is useful for reporting statistics while retaining every row from the right table.

Example: Count employees in every department.

```sql
SELECT
    d.id,
    d.name,
    COUNT(e.id) AS total_employees
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
GROUP BY
    d.id,
    d.name;
```

Result:

| id | name | total_employees |
| ---: | --- | ---: |
| 10 | Engineering | 2 |
| 20 | Marketing | 1 |
| 30 | Finance | 0 |
| 40 | Operations | 0 |

Notice that `COUNT(e.id)` is used instead of `COUNT(*)`.

An unmatched department still produces a NULL-extended result row.

* `COUNT(*)` counts that row.
* `COUNT(e.id)` ignores the NULL employee ID.

Therefore, `COUNT(e.id)` correctly reports zero employees for unmatched departments.

# 🗁 RIGHT JOIN with SUM and COALESCE

You can calculate totals while retaining every right-side record.

Example:

```sql
SELECT
    d.id,
    d.name,
    COALESCE(SUM(e.salary), 0) AS total_salary
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
GROUP BY
    d.id,
    d.name;
```

For departments without employees, the SUM result is NULL.

`COALESCE` replaces it with zero.

Example result:

| id | name | total_salary |
| ---: | --- | ---: |
| 10 | Engineering | 120000 |
| 20 | Marketing | 60000 |
| 30 | Finance | 0 |
| 40 | Operations | 0 |

# 🗁 RIGHT JOIN with ORDER BY

You can sort the joined results using columns from either table.

Example:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
ORDER BY
    d.name ASC,
    e.name ASC;
```

To display departments without employees first:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
ORDER BY e.id NULLS FIRST;
```

PostgreSQL supports explicit NULL ordering through `NULLS FIRST` and `NULLS LAST`.

# 🗁 RIGHT JOIN with LIMIT and OFFSET

RIGHT JOIN can be combined with LIMIT and OFFSET.

Example:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id
ORDER BY d.id, e.id
LIMIT 10 OFFSET 0;
```

This returns the first ten joined rows.

**Important:** LIMIT and OFFSET apply to joined result rows, not necessarily to unique departments.

A department with multiple employees can occupy multiple result rows.

If you need department-level pagination, paginate the departments separately before joining their employees.

# 🗁 RIGHT JOIN and NULL Values

RIGHT JOIN introduces NULL values for unmatched left-side columns.

Example:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

For a department without employees:

```text
employee_name | department_name
--------------|----------------
NULL          | Finance
```

These NULL values indicate that no matching employee row was found.

They do not necessarily mean that the original employees table contains NULL values.

This distinction matters when filtering and aggregating joined data.

# 🗁 RIGHT JOIN and Duplicate Rows

RIGHT JOIN can return multiple rows for one record in the right table.

This happens when multiple left-side records match the same right-side record.

Example:

**employees**

| id | name | department_id |
| ---: | --- | ---: |
| 1 | Alice | 10 |
| 2 | Bob | 10 |
| 3 | Charlie | 20 |

**departments**

| id | name |
|---:|---|
| 10 | Engineering |
| 20 | Marketing |
| 30 | Finance |

Query:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

Result:

| department_name | employee_name |
| --- | --- |
| Engineering | Alice |
| Engineering | Bob |
| Marketing | Charlie |
| Finance | NULL |

Engineering appears twice because two employees belong to it.

Finance appears once with NULL employee information.

This is expected one-to-many relationship behavior.

# 🗁 RIGHT JOIN with DISTINCT

If you only need unique departments, use DISTINCT:

```sql
SELECT DISTINCT
    d.id,
    d.name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

This returns every department once.

However, selecting only department columns may make a simpler query more appropriate:

```sql
SELECT
    id,
    name
FROM departments;
```

Use JOIN when information from the related table is actually required.

# 🗁 RIGHT JOIN vs LEFT JOIN

RIGHT JOIN and LEFT JOIN provide equivalent outer-join capabilities when the table order is reversed.

Example using RIGHT JOIN:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

Equivalent LEFT JOIN:

```sql
SELECT
    d.name AS department_name,
    e.name AS employee_name
FROM departments d
LEFT JOIN employees e
    ON d.id = e.department_id;
```

Both preserve every department and include matching employees.

The difference is primarily the order in which tables are written.

**Practical convention:** Many developers prefer LEFT JOIN because the preserved table appears first in the query. This can make complex queries easier to read.

# 🗁 RIGHT JOIN vs INNER JOIN

| Feature | INNER JOIN | RIGHT JOIN |
| --- | --- | --- |
| Matching rows | Included | Included |
| Unmatched left rows | Excluded | Excluded |
| Unmatched right rows | Excluded | Included |
| NULLs for unmatched left columns | No unmatched rows | Yes |
| Preserved table | Neither | Right table |

INNER JOIN returns only matching rows.

RIGHT JOIN returns matching rows and all unmatched rows from the right table.

# 🗁 RIGHT JOIN vs FULL OUTER JOIN

FULL OUTER JOIN preserves unmatched rows from both tables.

RIGHT JOIN preserves unmatched rows only from the right table.

Example:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.id;
```

This includes:

* Employees with matching departments.
* Employees without matching departments.
* Departments without employees.

FULL OUTER JOIN will be covered in the next document.

# 🗁 RIGHT JOIN Performance

RIGHT JOIN performance depends on:

* Table sizes.
* Join conditions.
* Available indexes.
* Data distribution.
* Query selectivity.
* PostgreSQL query planner decisions.

Useful practices include:

**Index the referencing column**

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

This can improve queries joining employees through `department_id`.

**Select only required columns**

Prefer:

```sql
SELECT
    d.name,
    e.name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

Instead of retrieving every column using `SELECT *`.

**Consider rewriting as LEFT JOIN**

Equivalent LEFT JOIN syntax may improve readability:

```sql
SELECT
    d.name,
    e.name
FROM departments d
LEFT JOIN employees e
    ON d.id = e.department_id;
```

**Use accurate join conditions**

Incorrect join conditions can generate unexpectedly large result sets.

**Inspect execution plans**

```sql
EXPLAIN
SELECT
    d.name,
    e.name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

PostgreSQL may choose Nested Loop, Hash Join, or Merge Join depending on the query and available statistics.

# 🗁 Common Mistakes

**Confusing the preserved table**

Incorrect assumption:

```sql
FROM employees e
RIGHT JOIN departments d
```

This does not preserve every employee.

It preserves every department.

**Using WHERE to filter the right table unintentionally**

A WHERE condition can remove unmatched right-side rows.

Understand whether the condition belongs in ON or WHERE.

**Using COUNT(*) instead of COUNT(left_table.id)**

For counting matching employees, use:

```sql
COUNT(e.id)
```

rather than:

```sql
COUNT(*)
```

**Checking a nullable column for unmatched records**

Prefer checking the left table's primary key:

```sql
WHERE e.id IS NULL
```

A nullable non-key column might legitimately contain NULL in a matching record.

**Assuming one row per right-side record**

Multiple matching left-side rows produce multiple result rows.

**Using RIGHT JOIN when LEFT JOIN is clearer**

RIGHT JOIN is valid SQL, but reversing the table order and using LEFT JOIN may improve readability.

**Confusing NULL with zero**

Unmatched columns contain NULL, not numeric zero.

Use COALESCE when a numeric default is required.

**Ignoring one-to-many relationships**

A department with multiple employees appears multiple times.

This is normal join behavior.

# 🗁 Practical Exercises

Use the following organization database:

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT REFERENCES departments(id),
    salary NUMERIC(10, 2)
);

CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT REFERENCES departments(id)
);
```

Insert sample data:

```sql
INSERT INTO departments (name)
VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance'),
    ('Operations');

INSERT INTO employees (name, department_id, salary)
VALUES
    ('Alice', 1, 60000),
    ('Bob', 2, 50000),
    ('Charlie', 1, 65000),
    ('David', NULL, 40000);

INSERT INTO projects (name, department_id)
VALUES
    ('Website Development', 1),
    ('Marketing Campaign', 2),
    ('Financial Reporting', 3);
```

**Exercise: Basic RIGHT JOIN**

* Retrieve all departments and their employees.
* Retrieve department names and employee salaries.
* Include departments without employees.
* Compare RIGHT JOIN with INNER JOIN.

**Exercise: Find Missing Relationships**

* Find departments without employees.
* Find departments without projects.
* Find departments without either employees or projects.

**Exercise: Filtering**

* Retrieve every department and active employees.
* Preserve departments without active employees.
* Compare conditions placed in ON and WHERE.

**Exercise: Aggregation**

* Count employees per department.
* Calculate total salaries per department.
* Display zero for departments without employees.
* Count projects per department.

**Exercise: Multiple Tables**

* Retrieve departments, employees, and projects.
* Include departments without employees.
* Include departments without projects.
* Observe how multiple one-to-many relationships affect the result.

**Exercise: Equivalent LEFT JOIN**

* Rewrite each RIGHT JOIN exercise using LEFT JOIN.
* Reverse the table order.
* Compare the results.

**Exercise: Anti-Join**

* Find departments without employees using RIGHT JOIN.
* Solve the same problem using LEFT JOIN.
* Solve it using NOT EXISTS.

**Exercise: NULL Handling**

* Identify unmatched departments.
* Use IS NULL and IS NOT NULL.
* Compare NULL values with numeric zero.

**Exercise: Performance**

* Create an index on `employees.department_id`.
* Execute EXPLAIN on a RIGHT JOIN query.
* Compare the query plan with the equivalent LEFT JOIN.

# 🗁 Knowledge Check

* What is RIGHT JOIN?
* What is the difference between RIGHT JOIN and RIGHT OUTER JOIN?
* Which table is preserved in RIGHT JOIN?
* What happens when no matching left-side record exists?
* How does RIGHT JOIN differ from LEFT JOIN?
* Can RIGHT JOIN be rewritten as LEFT JOIN?
* Why do unmatched left-side columns contain NULL?
* How can you find departments without employees?
* What is an anti-join?
* What is the difference between conditions in ON and WHERE?
* Why is COUNT(left_table.id) useful?
* Can RIGHT JOIN produce multiple rows for one right-side record?
* How does RIGHT JOIN work with aggregate functions?
* What is the difference between RIGHT JOIN and FULL OUTER JOIN?
* Does RIGHT JOIN require a foreign key?
* Why might developers prefer LEFT JOIN?
* How can RIGHT JOIN be combined with multiple tables?
* What are Nested Loop, Hash, and Merge joins?
* Does PostgreSQL automatically index foreign key columns?
* When is RIGHT JOIN useful?

# 🗁 Key Takeaways

* RIGHT JOIN preserves every row from the right table.
* Matching left-side records are included.
* Unmatched left-side columns contain NULL.
* RIGHT JOIN and RIGHT OUTER JOIN are equivalent.
* RIGHT JOIN can be rewritten as LEFT JOIN by reversing the table order.
* ON defines matching conditions.
* WHERE filters the final joined result.
* RIGHT JOIN with IS NULL can identify unmatched right-side records.
* NOT EXISTS is another approach to finding missing relationships.
* COUNT(left_table.id) correctly counts matching records.
* COALESCE can replace NULL with suitable default values.
* One-to-many relationships can produce multiple rows.
* RIGHT JOIN is useful for reporting and identifying incomplete relationships.

# 🗁 Further Reading

* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
