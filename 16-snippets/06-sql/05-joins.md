# SQL JOINs

SQL `JOIN` operations combine rows from two or more tables based on a related column or a specified join condition.

Relational databases commonly divide information into multiple tables to reduce duplication and maintain data integrity. JOINs allow queries to retrieve related information from these tables.

For example, an employee record may contain a `department_id` rather than repeating the department name in every employee row. A JOIN connects the employee and department tables to retrieve both sets of information.

# 🗁 Why JOINs Are Needed

Consider two tables.

**departments**

| department_id | department_name |
|---|---|
| 1 | Engineering |
| 2 | Marketing |
| 3 | Finance |
| 4 | Human Resources |

**employees**

| employee_id | full_name | department_id |
|---|---|---|
| 101 | Alice | 1 |
| 102 | Bob | 2 |
| 103 | Charlie | 1 |
| 104 | David | 3 |
| 105 | Emma | NULL |

The `employees.department_id` column references `departments.department_id`.

To retrieve employee names together with their department names:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

Result:

| employee_id | full_name | department_name |
|---|---|---|
| 101 | Alice | Engineering |
| 102 | Bob | Marketing |
| 103 | Charlie | Engineering |
| 104 | David | Finance |

Emma is excluded because her department ID is `NULL` and does not match any department.

# 🗁 JOIN Syntax

The general JOIN syntax is:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
JOIN table2
    ON table1.common_column = table2.common_column;
```

Components:

* `SELECT`: Specifies the columns to retrieve.
* `FROM`: Identifies the primary table.
* `JOIN`: Specifies another table to combine.
* `ON`: Defines the relationship between the tables.
* Table aliases: Provide shorter names for tables.

A JOIN condition commonly compares primary and foreign keys, but it can also use other expressions and conditions.

# 🗁 Types of SQL JOINs

The main JOIN types are:

* `INNER JOIN`: Returns matching rows from both tables.
* `LEFT JOIN`: Returns every row from the left table and matching rows from the right table.
* `RIGHT JOIN`: Returns every row from the right table and matching rows from the left table.
* `FULL OUTER JOIN`: Returns matching and non-matching rows from both tables.
* `CROSS JOIN`: Returns every possible combination of rows.
* `SELF JOIN`: Joins a table to itself.

The following diagram illustrates the basic matching behavior.

```mermaid
flowchart TD
    A["SQL JOIN Types"] --> B["INNER JOIN"]
    A --> C["LEFT JOIN"]
    A --> D["RIGHT JOIN"]
    A --> E["FULL OUTER JOIN"]
    A --> F["CROSS JOIN"]
    A --> G["SELF JOIN"]

    B --> H["Matching rows"]
    C --> I["All left rows + matching right rows"]
    D --> J["All right rows + matching left rows"]
    E --> K["All rows from both sides"]
    F --> L["Every possible combination"]
    G --> M["Same table joined to itself"]
```

# 🗁 INNER JOIN

`INNER JOIN` returns only rows that satisfy the join condition in both tables.

Syntax:

```sql
SELECT columns
FROM table1
INNER JOIN table2
    ON table1.column = table2.column;
```

Example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

Result:

| employee_id | full_name | department_name |
|---|---|---|
| 101 | Alice | Engineering |
| 102 | Bob | Marketing |
| 103 | Charlie | Engineering |
| 104 | David | Finance |

Rows without a matching department are excluded.

The `INNER` keyword is optional:

```sql
SELECT
    e.full_name,
    d.department_name
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

Both statements perform an inner join.

**Practical use cases**

* Retrieve employees with valid department information.
* Retrieve orders with matching customers.
* Retrieve products with matching categories.
* Retrieve students with their registered courses.

# 🗁 LEFT JOIN

`LEFT JOIN`, also called `LEFT OUTER JOIN`, returns every row from the left table and matching rows from the right table.

If no matching row exists, columns from the right table contain `NULL`.

Syntax:

```sql
SELECT columns
FROM table1
LEFT JOIN table2
    ON table1.column = table2.column;
```

Example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

Result:

| employee_id | full_name | department_name |
|---|---|---|
| 101 | Alice | Engineering |
| 102 | Bob | Marketing |
| 103 | Charlie | Engineering |
| 104 | David | Finance |
| 105 | Emma | NULL |

Emma appears because every employee from the left table is preserved.

**Find employees without departments**

```sql
SELECT
    e.employee_id,
    e.full_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

This finds employees who have no matching department.

**Find departments without employees**

```sql
SELECT
    d.department_id,
    d.department_name
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
WHERE e.employee_id IS NULL;
```

This finds departments that have no employees.

# 🗁 RIGHT JOIN

`RIGHT JOIN`, also called `RIGHT OUTER JOIN`, returns every row from the right table and matching rows from the left table.

Syntax:

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
    ON table1.column = table2.column;
```

Example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

Result:

| employee_id | full_name | department_name |
|---|---|---|
| 101 | Alice | Engineering |
| 103 | Charlie | Engineering |
| 102 | Bob | Marketing |
| 104 | David | Finance |
| NULL | NULL | Human Resources |

Human Resources appears even though no employee belongs to it.

**Equivalent LEFT JOIN**

A RIGHT JOIN can generally be rewritten as a LEFT JOIN by reversing the table order:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id;
```

Using LEFT JOIN consistently can make complex queries easier to read.

# 🗁 FULL OUTER JOIN

`FULL OUTER JOIN` returns:

* Matching rows from both tables.
* Non-matching rows from the left table.
* Non-matching rows from the right table.

Unmatched columns are filled with `NULL`.

Syntax:

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
    ON table1.column = table2.column;
```

Example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_id,
    d.department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.department_id;
```

This returns all employees and all departments, including employees without matching departments and departments without employees.

**Database compatibility**

* PostgreSQL supports `FULL OUTER JOIN`.
* SQL Server supports `FULL OUTER JOIN`.
* Oracle supports full outer joins.
* MySQL does not directly support `FULL OUTER JOIN`.
* SQLite supports `FULL OUTER JOIN` in modern versions beginning with SQLite 3.39.0.

**Simulating FULL OUTER JOIN in MySQL**

A common approach combines a LEFT JOIN with a second LEFT JOIN using `UNION ALL`.

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_id,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION ALL

SELECT
    e.employee_id,
    e.full_name,
    d.department_id,
    d.department_name
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

The second query adds departments that were not matched by the first query.

`UNION ALL` preserves all rows without the additional duplicate-removal operation performed by `UNION`.

# 🗁 CROSS JOIN

`CROSS JOIN` returns the Cartesian product of two tables.

Every row from the first table is combined with every row from the second table.

Syntax:

```sql
SELECT columns
FROM table1
CROSS JOIN table2;
```

Example:

```sql
SELECT
    e.full_name,
    d.department_name
FROM employees e
CROSS JOIN departments d;
```

If the first table contains 5 rows and the second contains 4 rows, the result contains:

$$5 \times 4 = 20$$

rows.

**Practical example: Product and size combinations**

```sql
SELECT
    p.product_name,
    s.size_name
FROM products p
CROSS JOIN sizes s;
```

This generates every possible product-size combination.

**Important:** CROSS JOIN can generate very large result sets. Check the expected row count before executing it on large tables.

# 🗁 SELF JOIN

A SELF JOIN joins a table with itself.

It is useful when rows in the same table reference other rows in that table.

Example employee hierarchy:

| employee_id | full_name | manager_id |
|---|---|---|
| 101 | Alice | NULL |
| 102 | Bob | 101 |
| 103 | Charlie | 101 |
| 104 | David | 102 |
| 105 | Emma | 102 |

Here, `manager_id` references another employee's `employee_id`.

Retrieve employees and their managers:

```sql
SELECT
    e.employee_id,
    e.full_name AS employee_name,
    m.full_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

Result:

| employee_id | employee_name | manager_name |
|---|---|---|
| 101 | Alice | NULL |
| 102 | Bob | Alice |
| 103 | Charlie | Alice |
| 104 | David | Bob |
| 105 | Emma | Bob |

The aliases `e` and `m` represent two logical references to the same physical table.

**Find employees reporting to the same manager**

```sql
SELECT
    e1.full_name AS employee_one,
    e2.full_name AS employee_two,
    e1.manager_id
FROM employees e1
INNER JOIN employees e2
    ON e1.manager_id = e2.manager_id
   AND e1.employee_id < e2.employee_id;
```

The comparison prevents each employee from being paired with themselves and avoids returning reversed duplicate pairs.

# 🗁 JOIN with Multiple Tables

A query can join more than two tables.

Consider these tables:

* `customers`
* `orders`
* `order_items`
* `products`

Relationships:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
```

Retrieve customers, their orders, and the products in those orders:

```sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id,
    p.product_name,
    oi.quantity,
    oi.unit_price
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
INNER JOIN order_items oi
    ON o.order_id = oi.order_id
INNER JOIN products p
    ON oi.product_id = p.product_id;
```

Each JOIN adds another relationship to the result.

**Retrieve order totals**

```sql
SELECT
    o.order_id,
    c.customer_name,
    SUM(oi.quantity * oi.unit_price) AS order_total
FROM orders o
INNER JOIN customers c
    ON o.customer_id = c.customer_id
INNER JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY
    o.order_id,
    c.customer_name;
```

The query combines customer and order information, then calculates the total value of each order.

# 🗁 JOIN with WHERE

`WHERE` filters rows after the logical JOIN operation has produced its intermediate result.

Example:

```sql
SELECT
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_name = 'Engineering';
```

This retrieves employees who belong to Engineering.

Multiple conditions:

```sql
SELECT
    e.full_name,
    d.department_name,
    e.salary
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_name = 'Engineering'
  AND e.salary > 50000;
```

# 🗁 JOIN with ON vs WHERE

`ON` defines how tables are related. `WHERE` filters the resulting rows.

For an INNER JOIN, moving a suitable filtering condition between `ON` and `WHERE` often produces the same result.

For an OUTER JOIN, placement can change the result significantly.

**Filtering in ON**

```sql
SELECT
    d.department_name,
    e.full_name
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
   AND e.employment_status = 'ACTIVE';
```

All departments are retained. Only active employees are matched.

**Filtering in WHERE**

```sql
SELECT
    d.department_name,
    e.full_name
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
WHERE e.employment_status = 'ACTIVE';
```

The `WHERE` condition removes rows where `e.employment_status` is `NULL`. Departments without active employees therefore disappear.

The second query behaves like an INNER JOIN for this condition.

**General rule**

* Use `ON` for join relationships and conditions that control matching.
* Use `WHERE` for filtering the final result.
* When using OUTER JOIN, carefully consider whether a filter should preserve unmatched rows.

# 🗁 JOIN with GROUP BY

JOINs can be combined with aggregation functions.

**Count employees in each department**

```sql
SELECT
    d.department_id,
    d.department_name,
    COUNT(e.employee_id) AS employee_count
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
GROUP BY
    d.department_id,
    d.department_name;
```

Using `LEFT JOIN` ensures departments without employees are included.

Use `COUNT(e.employee_id)` rather than `COUNT(*)` when counting matching employees. `COUNT(*)` also counts the preserved department row when there is no employee match.

**Calculate average salary by department**

```sql
SELECT
    d.department_name,
    AVG(e.salary) AS average_salary
FROM departments d
INNER JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_name;
```

# 🗁 JOIN with HAVING

`HAVING` filters grouped results after aggregation.

Example: Find departments with more than five employees.

```sql
SELECT
    d.department_name,
    COUNT(e.employee_id) AS employee_count
FROM departments d
INNER JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
HAVING COUNT(e.employee_id) > 5;
```

Example: Find departments with an average salary greater than 60,000.

```sql
SELECT
    d.department_name,
    AVG(e.salary) AS average_salary
FROM departments d
INNER JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_name
HAVING AVG(e.salary) > 60000;
```

# 🗁 JOIN with Subqueries

A subquery can be used as a derived table in a JOIN.

Example: Join employees with departments whose average salary exceeds 50,000.

```sql
SELECT
    e.full_name,
    e.salary,
    d.department_name
FROM employees e
INNER JOIN (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
    HAVING AVG(salary) > 50000
) avg_departments
    ON e.department_id = avg_departments.department_id
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

The derived table calculates average salary by department. The outer query retrieves employees belonging to qualifying departments.

# 🗁 JOIN with CTE

CTEs can improve readability when JOIN logic becomes complex.

```sql
WITH department_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    d.department_name,
    ds.employee_count,
    ds.average_salary
FROM department_summary ds
INNER JOIN departments d
    ON ds.department_id = d.department_id;
```

This separates aggregation logic from the final JOIN.

# 🗁 JOIN with UNION

`UNION` and JOIN serve different purposes.

* JOIN combines columns from related tables.
* UNION combines rows from compatible query results.

Example:

```sql
SELECT
    employee_id,
    full_name
FROM employees

UNION

SELECT
    customer_id,
    customer_name
FROM customers;
```

Both queries must return the same number of columns with compatible data types in corresponding positions.

Use `UNION ALL` when duplicate removal is unnecessary:

```sql
SELECT full_name AS person_name
FROM employees

UNION ALL

SELECT customer_name
FROM customers;
```

# 🗁 JOIN Conditions and NULL Values

SQL uses three-valued logic:

* TRUE
* FALSE
* UNKNOWN

A normal equality condition does not match `NULL` values.

Example:

```sql
SELECT
    e.full_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

An employee with `department_id = NULL` does not match any department through ordinary equality.

To match NULL values explicitly, use database-supported NULL-safe comparison syntax where appropriate.

**MySQL**

```sql
SELECT *
FROM table_a a
JOIN table_b b
    ON a.code <=> b.code;
```

The `<=>` operator treats two NULL values as equal.

**PostgreSQL**

```sql
SELECT *
FROM table_a a
JOIN table_b b
    ON a.code IS NOT DISTINCT FROM b.code;
```

For databases without an equivalent operator, an explicit condition can be used:

```sql
SELECT *
FROM table_a a
JOIN table_b b
    ON a.code = b.code
    OR (a.code IS NULL AND b.code IS NULL);
```

Only use NULL-safe matching when NULL represents the same meaningful business value in both tables.

# 🗁 JOIN Cardinality

JOIN cardinality describes how rows in one table relate to rows in another.

Common relationship types:

**One-to-one**

One row in the first table matches at most one row in the second table.

Example: A user and a unique user profile.

**One-to-many**

One row in the first table matches multiple rows in the second table.

Example: A customer can place multiple orders.

**Many-to-many**

Multiple rows in each table can relate to multiple rows in the other table.

Example: Students can register for multiple courses, and each course can contain multiple students.

A junction table represents many-to-many relationships.

```mermaid
erDiagram
    STUDENTS ||--o{ STUDENT_COURSES : registers
    COURSES ||--o{ STUDENT_COURSES : contains

    STUDENTS {
        int student_id PK
        string student_name
    }

    COURSES {
        int course_id PK
        string course_name
    }

    STUDENT_COURSES {
        int student_id FK
        int course_id FK
        date enrolled_at
    }
```

Retrieve students and their courses:

```sql
SELECT
    s.student_name,
    c.course_name
FROM students s
INNER JOIN student_courses sc
    ON s.student_id = sc.student_id
INNER JOIN courses c
    ON sc.course_id = c.course_id;
```

# 🗁 Duplicate Rows and JOINs

A JOIN can produce multiple rows for one record when multiple matching records exist.

Consider:

**customers**

| customer_id | customer_name |
|---|---|
| 1 | Alice |
| 2 | Bob |

**orders**

| order_id | customer_id |
|---|---|
| 101 | 1 |
| 102 | 1 |
| 103 | 1 |
| 104 | 2 |

Query:

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id;
```

Result:

| customer_name | order_id |
|---|---|
| Alice | 101 |
| Alice | 102 |
| Alice | 103 |
| Bob | 104 |

Alice appears three times because she has three matching orders.

This is expected behavior, not necessarily a duplicate-data problem.

**Use DISTINCT when appropriate**

```sql
SELECT DISTINCT
    c.customer_id,
    c.customer_name
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id;
```

This returns each customer once.

**Use EXISTS when only matching existence matters**

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

`EXISTS` is often a clearer expression when the requirement is simply to find records with at least one related row.

# 🗁 JOIN Performance Optimization

JOIN performance depends on table size, indexes, cardinality, data distribution, database statistics, and the query execution plan.

**Index join columns**

```sql
CREATE INDEX idx_employees_department_id
ON employees (department_id);
```

```sql
CREATE INDEX idx_orders_customer_id
ON orders (customer_id);
```

Indexes can improve lookup and join performance, especially on frequently queried foreign-key columns.

**Select only required columns**

Avoid unnecessary `SELECT *` in production queries.

Prefer:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

This reduces unnecessary data retrieval and can make covering indexes more effective.

**Filter unnecessary rows**

```sql
SELECT
    c.customer_name,
    o.order_id,
    o.order_date
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_date >= '2026-01-01';
```

Apply appropriate filtering conditions to reduce the amount of data processed.

**Avoid accidental Cartesian products**

Incorrect:

```sql
SELECT *
FROM employees e
JOIN departments d;
```

A JOIN without a condition may produce a Cartesian product or be rejected, depending on the syntax and database.

Use an explicit relationship:

```sql
SELECT *
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

**Avoid unnecessary DISTINCT**

`DISTINCT` can require sorting or hashing. Do not use it to hide an incorrect JOIN condition or unexpected relationship cardinality.

**Inspect execution plans**

PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

MySQL:

```sql
EXPLAIN
SELECT
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

SQL Server:

```sql
SET SHOWPLAN_TEXT ON;
GO

SELECT
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
GO

SET SHOWPLAN_TEXT OFF;
GO
```

PostgreSQL `EXPLAIN ANALYZE` executes the query and reports actual execution information. For expensive queries, understand the operational impact before running it.

# 🗁 Common JOIN Mistakes

**Missing join condition**

Joining unrelated tables without the intended relationship can produce a Cartesian product.

**Incorrect join columns**

```sql
SELECT *
FROM employees e
JOIN departments d
    ON e.employee_id = d.department_id;
```

This compares unrelated identifiers.

Use the correct relationship:

```sql
SELECT *
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

**Using INNER JOIN when unmatched rows are required**

If every department must appear, use LEFT JOIN or an appropriate outer join rather than INNER JOIN.

**Filtering an OUTER JOIN in WHERE unintentionally**

A condition on the nullable side of a LEFT JOIN can remove unmatched rows.

Place the condition in `ON` when unmatched left-side rows must remain.

**Ignoring one-to-many relationships**

One customer with multiple orders produces multiple result rows. Do not assume a JOIN always returns one row per customer.

**Joining multiple one-to-many relationships directly**

Joining orders, order items, and payments may multiply rows and inflate aggregate values.

Aggregate each relationship separately when necessary, or use carefully designed subqueries and CTEs.

**Using SELECT DISTINCT to hide incorrect results**

Investigate the JOIN conditions and data relationships before applying DISTINCT.

**Using ambiguous column names**

When multiple tables contain a column such as `id`, always qualify it:

```sql
SELECT
    e.employee_id,
    d.department_id
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

# 🗁 JOIN Best Practices

* Use explicit `JOIN ... ON` syntax.
* Use meaningful and consistent table aliases.
* Qualify columns with table aliases in multi-table queries.
* Join tables using the correct primary-key and foreign-key relationships.
* Choose INNER or OUTER JOIN based on the required result.
* Understand one-to-one, one-to-many, and many-to-many relationships.
* Check row counts when joining multiple tables.
* Use `EXISTS` when only the existence of a related row matters.
* Use `LEFT JOIN ... IS NULL` to find unmatched records.
* Keep OUTER JOIN filtering conditions in the correct clause.
* Avoid unnecessary `SELECT *`, `DISTINCT`, and CROSS JOIN operations.
* Index frequently used join columns when query patterns justify it.
* Inspect execution plans for expensive queries.
* Use constraints to maintain referential integrity.

# 🗁 JOIN Quick Reference

| JOIN Type | Behavior |
|---|---|
| INNER JOIN | Returns matching rows from both tables |
| LEFT JOIN | Returns all left rows and matching right rows |
| RIGHT JOIN | Returns all right rows and matching left rows |
| FULL OUTER JOIN | Returns all rows from both tables |
| CROSS JOIN | Returns every possible row combination |
| SELF JOIN | Joins a table with itself |

**Common query patterns**

| Requirement | Pattern |
|---|---|
| Matching records | `INNER JOIN` |
| Keep all records from the first table | `LEFT JOIN` |
| Keep all records from the second table | `RIGHT JOIN` |
| Keep unmatched records from both tables | `FULL OUTER JOIN` |
| Find records without matches | `LEFT JOIN ... WHERE right.id IS NULL` |
| Find records with related data | `WHERE EXISTS (...)` |
| Join a table to itself | `SELF JOIN` |
| Generate all combinations | `CROSS JOIN` |
| Combine multiple relationships | Multiple JOIN clauses |

# 🗁 Official Documentation

* [PostgreSQL Table Expressions and JOINs](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [MySQL JOIN Syntax](https://dev.mysql.com/doc/refman/8.4/en/join.html)
* [SQL Server FROM and JOIN](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
* [SQLite SELECT and JOIN](https://www.sqlite.org/lang_select.html)
* [Oracle SQL Joins](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Joins.html)
