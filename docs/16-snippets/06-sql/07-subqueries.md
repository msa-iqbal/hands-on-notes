# SQL Subqueries

A SQL subquery is a query nested inside another SQL statement. It allows one query to use the result of another query as an input for filtering, comparison, calculation, or data manipulation.

Subqueries are also called inner queries or nested queries. The query containing the subquery is called the outer query.

Subqueries can be used with:

* `SELECT`
* `INSERT`
* `UPDATE`
* `DELETE`
* `WHERE`
* `HAVING`
* `FROM`
* `JOIN`
* `CASE`
* Common Table Expressions and other query expressions

# 🗁 What Is a Subquery?

Consider an `employees` table:

| employee_id | full_name | department_id | salary |
|---|---|---|---:|
| 101 | Alice | 1 | 60000 |
| 102 | Bob | 2 | 45000 |
| 103 | Charlie | 1 | 70000 |
| 104 | David | 3 | 55000 |
| 105 | Emma | 2 | 50000 |

Suppose the requirement is to find employees earning more than the company's average salary.

First, calculate the average salary:

```sql
SELECT AVG(salary)
FROM employees;
```

Then use that result inside another query:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query calculates the average salary. The outer query retrieves employees whose salaries exceed that average.

# 🗁 Basic Subquery Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name operator (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

A subquery is commonly enclosed in parentheses.

Its result can be:

* A single scalar value.
* A single row containing multiple columns.
* A single column containing multiple rows.
* A table-like result containing multiple rows and columns.

The appropriate operator depends on the result shape.

# 🗁 Types of Subqueries

Subqueries can be classified according to their result and execution relationship.

**Based on result shape**

* Scalar subquery: Returns one value.
* Single-row subquery: Returns one row, potentially containing multiple columns.
* Multiple-row subquery: Returns multiple rows.
* Multiple-column subquery: Returns multiple columns.
* Table subquery: Returns a relation that can be used in the FROM clause.

**Based on dependency**

* Non-correlated subquery: Executes independently of the outer query.
* Correlated subquery: References columns from the outer query.

**Based on purpose**

* Nested subquery: A query placed inside another query.
* EXISTS subquery: Tests whether matching rows exist.
* Derived table: A subquery used in the FROM clause.
* Scalar expression subquery: Supplies a single value to an expression.

# 🗁 Scalar Subquery

A scalar subquery returns exactly one column and at most one row.

It can be used anywhere a single value is expected.

Example:

```sql
SELECT
    full_name,
    salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The average salary is a single scalar value.

**Use a scalar subquery in SELECT**

```sql
SELECT
    employee_id,
    full_name,
    salary,
    (
        SELECT AVG(salary)
        FROM employees
    ) AS company_average_salary
FROM employees;
```

Each employee row includes the company's average salary.

**Use a scalar subquery in an expression**

```sql
SELECT
    employee_id,
    full_name,
    salary,
    salary - (
        SELECT AVG(salary)
        FROM employees
    ) AS salary_difference
FROM employees;
```

**Important behavior**

* A scalar subquery returning one value is valid.
* A scalar subquery returning no rows generally evaluates to NULL.
* A scalar subquery returning more than one row causes an error in databases that enforce scalar cardinality.

# 🗁 Single-Row Subquery

A single-row subquery returns one row. It may return multiple columns.

Example:

```sql
SELECT *
FROM employees
WHERE (department_id, salary) = (
    SELECT department_id, MAX(salary)
    FROM employees
    GROUP BY department_id
    ORDER BY department_id
    LIMIT 1
);
```

This example selects the department and maximum salary from the first department in the ordered result. The exact row-selection syntax differs across database systems.

A simpler scalar comparison is often preferable when only one value is needed.

**Compare multiple columns**

PostgreSQL supports row-value comparisons:

```sql
SELECT *
FROM employees
WHERE (department_id, salary) = (
    SELECT department_id, salary
    FROM employees
    WHERE employee_id = 101
);
```

This matches employees with the same department and salary as employee `101`.

Row-value comparison support and syntax vary across database systems.

# 🗁 Multiple-Row Subquery

A multiple-row subquery returns multiple values, usually in one column.

Use operators such as:

* `IN`
* `ANY`
* `ALL`
* `EXISTS`

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_status = 'ACTIVE'
);
```

The inner query returns department IDs. The outer query retrieves employees assigned to those departments.

# 🗁 Subquery with IN

`IN` checks whether a value matches any value returned by a subquery.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE column_name IN (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

Example:

```sql
SELECT
    employee_id,
    full_name
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_name IN ('Engineering', 'Finance')
);
```

**Find customers who placed orders**

```sql
SELECT
    customer_id,
    customer_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
);
```

**Find products included in orders**

```sql
SELECT
    product_id,
    product_name
FROM products
WHERE product_id IN (
    SELECT product_id
    FROM order_items
);
```

**Important:** `IN` can match a value against multiple results. Duplicate values in the subquery do not change the logical membership test.

# 🗁 Subquery with NOT IN

`NOT IN` checks whether a value does not match any value returned by a subquery.

Example:

```sql
SELECT
    customer_id,
    customer_name
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id
    FROM orders
);
```

This retrieves customers who have not placed orders, provided the subquery does not produce problematic NULL values.

**NULL behavior**

If a `NOT IN` subquery returns NULL, the comparison can evaluate to UNKNOWN instead of TRUE. This can unexpectedly eliminate rows from the result.

For example:

```sql
SELECT *
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id
    FROM orders
);
```

If `orders.customer_id` contains NULL, the result may be empty or otherwise unexpected.

A safer alternative is often `NOT EXISTS`:

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

# 🗁 Subquery with EXISTS

`EXISTS` checks whether a subquery returns at least one row.

It returns TRUE when matching rows exist and FALSE otherwise.

Syntax:

```sql
SELECT columns
FROM table_name outer_table
WHERE EXISTS (
    SELECT 1
    FROM another_table inner_table
    WHERE inner_table.column = outer_table.column
);
```

Example:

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

This retrieves customers who have at least one order.

The expression `SELECT 1` is conventional because EXISTS tests row existence, not the selected value.

**Find employees with assigned projects**

```sql
SELECT
    e.employee_id,
    e.full_name
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM employee_projects ep
    WHERE ep.employee_id = e.employee_id
);
```

# 🗁 Subquery with NOT EXISTS

`NOT EXISTS` returns TRUE when the subquery produces no rows.

Example:

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

This retrieves customers without orders.

**Find departments without employees**

```sql
SELECT
    d.department_id,
    d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.department_id
);
```

**Find products never ordered**

```sql
SELECT
    p.product_id,
    p.product_name
FROM products p
WHERE NOT EXISTS (
    SELECT 1
    FROM order_items oi
    WHERE oi.product_id = p.product_id
);
```

`NOT EXISTS` is especially useful for finding records without matching relationships.

# 🗁 Subquery with ANY

`ANY` compares a value against the results of a subquery.

The condition is TRUE when at least one comparison is TRUE.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department_id = 2
);
```

This retrieves employees whose salaries are greater than at least one salary in department `2`.

Equivalent operator:

```sql
WHERE salary > SOME (
    SELECT salary
    FROM employees
    WHERE department_id = 2
);
```

`SOME` and `ANY` are equivalent in this context.

**Comparison behavior**

| Condition | Meaning |
|---|---|
| `> ANY` | Greater than at least one returned value |
| `< ANY` | Less than at least one returned value |
| `= ANY` | Equal to at least one returned value |
| `> ALL` | Greater than every returned value |
| `< ALL` | Less than every returned value |

NULL values can affect quantified comparisons through SQL's three-valued logic.

# 🗁 Subquery with ALL

`ALL` requires the comparison to be TRUE for every value returned by the subquery.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department_id = 2
);
```

This retrieves employees earning more than every employee in department `2`.

**Find products more expensive than all products in a category**

```sql
SELECT
    product_id,
    product_name,
    price
FROM products
WHERE price > ALL (
    SELECT price
    FROM products
    WHERE category_id = 3
);
```

**Empty subquery behavior**

* `ANY` over an empty result is FALSE.
* `ALL` over an empty result is TRUE.

These rules follow SQL's quantified comparison semantics.

# 🗁 Correlated Subquery

A correlated subquery references a column from the outer query.

Unlike a non-correlated subquery, its result depends on the current outer row.

Example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

This retrieves employees earning more than the average salary in their own department.

The inner query references `e.department_id` from the outer query.

**Find employees with the highest salary in each department**

```sql
SELECT
    e.employee_id,
    e.full_name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

This can return multiple employees when several employees share the maximum salary.

**Find customers with at least three orders**

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers c
WHERE (
    SELECT COUNT(*)
    FROM orders o
    WHERE o.customer_id = c.customer_id
) >= 3;
```

# 🗁 Non-Correlated Subquery

A non-correlated subquery does not reference columns from the outer query.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query can be evaluated independently because it does not depend on an outer row.

The database optimizer determines the actual execution strategy. Do not assume that every non-correlated subquery is physically executed exactly once.

# 🗁 Correlated vs Non-Correlated Subqueries

| Feature | Correlated | Non-Correlated |
|---|---|---|
| Outer query reference | Yes | No |
| Independent execution | No | Yes |
| Logical dependency | Depends on outer row | Independent of outer row |
| Typical use | Per-row comparison | Global calculation |
| Example | Above department average | Above company average |

**Correlated example**

```sql
SELECT *
FROM employees e
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Non-correlated example**

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

# 🗁 Subquery in SELECT

A scalar subquery can be used in the SELECT list to calculate additional information.

Example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    e.department_id,
    (
        SELECT d.department_name
        FROM departments d
        WHERE d.department_id = e.department_id
    ) AS department_name
FROM employees e;
```

This retrieves department names using a correlated scalar subquery.

A JOIN is often clearer and may be more suitable for retrieving related columns:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

# 🗁 Subquery in FROM

A subquery used in the FROM clause is called a derived table.

A derived table behaves like a temporary result set within the query.

Syntax:

```sql
SELECT columns
FROM (
    SELECT columns
    FROM table_name
    WHERE condition
) AS derived_table;
```

Example:

```sql
SELECT
    department_id,
    average_salary
FROM (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
) AS department_summary
WHERE average_salary > 50000;
```

The inner query calculates average salaries by department. The outer query filters the summarized results.

**Find departments with more than five employees**

```sql
SELECT *
FROM (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
) AS department_counts
WHERE employee_count > 5;
```

Most database systems require a derived table to have an alias.

# 🗁 Subquery in HAVING

Subqueries can be used in HAVING to compare grouped results against another calculated value.

Example:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > (
    SELECT AVG(salary)
    FROM employees
);
```

This retrieves departments whose average salary is greater than the overall company average.

**Find departments with above-average employee counts**

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > (
    SELECT AVG(department_employee_count)
    FROM (
        SELECT COUNT(*) AS department_employee_count
        FROM employees
        GROUP BY department_id
    ) AS department_counts
);
```

The inner derived table calculates the employee count for every department. The outer subquery calculates the average of those counts.

# 🗁 Subquery with CASE

A subquery can provide values used in conditional expressions.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    CASE
        WHEN salary > (
            SELECT AVG(salary)
            FROM employees
        ) THEN 'Above Average'
        WHEN salary < (
            SELECT AVG(salary)
            FROM employees
        ) THEN 'Below Average'
        ELSE 'Average'
    END AS salary_category
FROM employees;
```

This categorizes employees based on the company-wide average salary.

A CTE can avoid repeating the same calculation:

```sql
WITH company_average AS (
    SELECT AVG(salary) AS average_salary
    FROM employees
)
SELECT
    e.employee_id,
    e.full_name,
    e.salary,
    CASE
        WHEN e.salary > ca.average_salary THEN 'Above Average'
        WHEN e.salary < ca.average_salary THEN 'Below Average'
        ELSE 'Average'
    END AS salary_category
FROM employees e
CROSS JOIN company_average ca;
```

# 🗁 Nested Subqueries

A nested subquery contains another subquery.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_id IN (
        SELECT department_id
        FROM employees
        GROUP BY department_id
        HAVING AVG(salary) > 50000
    )
);
```

This query:

* Calculates average salary by department.
* Selects departments with an average salary above 50,000.
* Filters employees belonging to those departments.

Nested subqueries are useful for expressing multi-stage conditions, but excessive nesting can make queries difficult to understand and maintain.

# 🗁 Subquery with INSERT

Subqueries can provide data for INSERT statements.

**INSERT INTO SELECT**

```sql
INSERT INTO archived_employees (
    employee_id,
    full_name,
    department_id,
    salary
)
SELECT
    employee_id,
    full_name,
    department_id,
    salary
FROM employees
WHERE employment_status = 'INACTIVE';
```

This copies matching employee records into an archive table.

**INSERT using scalar subquery**

```sql
INSERT INTO department_reports (
    department_id,
    employee_count
)
VALUES (
    1,
    (
        SELECT COUNT(*)
        FROM employees
        WHERE department_id = 1
    )
);
```

The scalar subquery calculates the employee count for department `1`.

# 🗁 Subquery with UPDATE

Subqueries can provide values or determine which records should be updated.

**Update using a scalar subquery**

```sql
UPDATE employees
SET salary = (
    SELECT AVG(salary)
    FROM employees
    WHERE department_id = 2
)
WHERE employee_id = 101;
```

This sets employee `101`'s salary to the average salary of department `2`.

**Update using IN**

```sql
UPDATE employees
SET employment_status = 'INACTIVE'
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_status = 'CLOSED'
);
```

**Update using EXISTS**

```sql
UPDATE employees e
SET employment_status = 'REVIEW'
WHERE EXISTS (
    SELECT 1
    FROM employee_projects ep
    WHERE ep.employee_id = e.employee_id
      AND ep.project_status = 'COMPLETED'
);
```

Update syntax and correlated target-table restrictions vary across database engines.

# 🗁 Subquery with DELETE

Subqueries can identify records to delete.

**Delete using IN**

```sql
DELETE FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_status = 'CLOSED'
);
```

**Delete using NOT EXISTS**

```sql
DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

The second statement removes customers without orders.

Always verify the target rows before executing destructive operations.

# 🗁 Subqueries with JOINs

Subqueries and JOINs can solve similar problems, but their structure and behavior differ.

**Using a subquery**

```sql
SELECT
    employee_id,
    full_name,
    department_id
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_status = 'ACTIVE'
);
```

**Using a JOIN**

```sql
SELECT
    e.employee_id,
    e.full_name,
    e.department_id
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_status = 'ACTIVE';
```

Both retrieve employees belonging to active departments.

However, JOINs can produce multiple rows when the join relationship is not unique. `IN` and `EXISTS` do not multiply outer rows merely because multiple matching rows exist.

**Using EXISTS**

```sql
SELECT
    e.employee_id,
    e.full_name
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
      AND d.department_status = 'ACTIVE'
);
```

# 🗁 Subquery vs JOIN

| Feature | Subquery | JOIN |
|---|---|---|
| Purpose | Nested query logic | Combines related tables |
| Typical use | Filtering and calculations | Retrieving related columns |
| Readability | Useful for isolated conditions | Useful for relationship-based queries |
| Row multiplication | Depends on outer query and subquery form | Possible with one-to-many relationships |
| Existence checking | EXISTS and NOT EXISTS | JOIN with NULL checks |
| Performance | Optimizer-dependent | Optimizer-dependent |

Neither approach is universally faster. Modern database optimizers can transform many subqueries into joins, semi-joins, or other execution strategies.

Choose the structure that communicates the intended logic clearly, then inspect the execution plan when performance matters.

# 🗁 Subquery vs CTE

A Common Table Expression (CTE) provides a named query result that can be referenced by the main query.

**Using a subquery**

```sql
SELECT
    department_id,
    average_salary
FROM (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
) AS department_summary
WHERE average_salary > 50000;
```

**Using a CTE**

```sql
WITH department_summary AS (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    department_id,
    average_salary
FROM department_summary
WHERE average_salary > 50000;
```

| Feature | Subquery | CTE |
|---|---|---|
| Naming | Usually uses a derived-table alias | Uses an explicit CTE name |
| Readability | Suitable for smaller nested queries | Suitable for complex query stages |
| Reuse | Often requires repeating the expression | Can be referenced multiple times within the statement |
| Recursion | Not generally expressed as an ordinary derived table | Supports recursive queries in supported databases |
| Optimization | Database-dependent | Database-dependent |

A CTE is not automatically faster than a subquery. Materialization and inlining behavior vary by database and query structure.

# 🗁 Subquery Result Cardinality

The number of rows and columns returned by a subquery determines which operators can consume it.

| Subquery result | Typical usage |
|---|---|
| One value | `=`, `>`, `<`, arithmetic expressions |
| One column, multiple rows | `IN`, `ANY`, `ALL`, `EXISTS` |
| One row, multiple columns | Row-value comparison where supported |
| Multiple rows and columns | Derived table, JOIN, CTE |

**Scalar subquery example**

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

**Multiple-row subquery example**

```sql
SELECT *
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
);
```

**Derived-table example**

```sql
SELECT *
FROM (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
) AS department_summary;
```

# 🗁 Subquery Execution Flow

A simplified conceptual model:

```mermaid
flowchart TD
    A["Outer SQL Query"] --> B["Identify Subquery"]
    B --> C{"Correlated?"}
    C -->|No| D["Evaluate Independent Subquery"]
    C -->|Yes| E["Reference Outer Query Values"]
    D --> F["Produce Subquery Result"]
    E --> F
    F --> G["Apply Outer Query Condition"]
    G --> H["Return Final Result"]
```

This diagram describes logical dependencies. The optimizer may rewrite or reorganize execution without following this exact sequence.

# 🗁 Subquery Performance Optimization

Subquery performance depends on the query structure, indexes, data distribution, cardinality, database optimizer, and execution plan.

**Index columns used in correlated conditions**

```sql
CREATE INDEX idx_employees_department_id
ON employees (department_id);
```

This can help queries that compare employee records with other records in the same department.

**Index foreign-key columns**

```sql
CREATE INDEX idx_orders_customer_id
ON orders (customer_id);
```

This can improve lookups involving customer-order relationships.

**Prefer EXISTS for existence checks**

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

EXISTS expresses the requirement directly when only matching-row existence matters.

**Avoid unnecessary correlated calculations**

A correlated subquery may be logically evaluated for each outer row, although the optimizer may transform it.

For example:

```sql
SELECT
    e.employee_id,
    e.full_name,
    (
        SELECT AVG(e2.salary)
        FROM employees e2
        WHERE e2.department_id = e.department_id
    ) AS department_average
FROM employees e;
```

An alternative using a CTE:

```sql
WITH department_averages AS (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    e.employee_id,
    e.full_name,
    da.average_salary
FROM employees e
LEFT JOIN department_averages da
    ON e.department_id = da.department_id;
```

The second form makes the department-level aggregation explicit and may be useful when the summary is reused.

**Avoid unnecessary nested subqueries**

Use CTEs or JOINs when they make multi-stage logic easier to maintain.

**Select only required columns**

Avoid `SELECT *` inside subqueries when only a specific value or column is required.

**Inspect execution plans**

PostgreSQL:

```sql
EXPLAIN ANALYZE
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

MySQL:

```sql
EXPLAIN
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

SQL Server:

```sql
SET SHOWPLAN_TEXT ON;
GO

SELECT
    c.customer_id,
    c.customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
GO

SET SHOWPLAN_TEXT OFF;
GO
```

Execution plans help identify scans, seeks, joins, repeated operations, and other performance characteristics.

# 🗁 Common Subquery Mistakes

**Scalar subquery returns multiple rows**

Incorrect assumption:

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

The inner query may return multiple salaries.

Use `IN` when multiple values are intended:

```sql
SELECT *
FROM employees
WHERE salary IN (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

Alternatively, use an aggregate when one calculated value is required:

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
    WHERE department_id = 1
);
```

**Using NOT IN with NULL values**

Incorrectly assuming that NULL values do not affect the comparison can produce unexpected results.

Use `NOT EXISTS` when checking for missing relationships.

**Forgetting correlation conditions**

A correlated subquery must reference the appropriate outer row.

Incorrect:

```sql
SELECT *
FROM employees e
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department_id = e2.department_id
);
```

The condition compares the inner table with itself rather than with the outer employee.

Correct:

```sql
SELECT *
FROM employees e
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Using unnecessary subqueries**

A simple JOIN may be clearer when retrieving columns from related tables.

**Ignoring empty results**

A scalar subquery returning no rows evaluates to NULL. Comparisons against NULL generally produce UNKNOWN.

Use `COALESCE()` when a fallback value is appropriate.

**Assuming a subquery is always slower**

The database optimizer may transform a subquery into an efficient execution strategy. Benchmark the actual query rather than assuming a particular syntax is faster.

**Using ORDER BY without a row-limiting requirement**

ORDER BY inside a subquery does not generally guarantee the final outer query's result ordering.

Use ORDER BY in the outermost query when final output order matters.

# 🗁 Subquery Best Practices

* Use scalar subqueries only when one value is expected.
* Use `IN` for membership checks against multiple values.
* Use `EXISTS` for existence checks.
* Prefer `NOT EXISTS` when NULL values may occur in a `NOT IN` subquery.
* Use correlated subqueries when the calculation genuinely depends on each outer row.
* Consider JOINs when related columns are required.
* Use CTEs for complex multi-stage query logic.
* Give derived tables meaningful aliases.
* Avoid unnecessary nested query levels.
* Index columns used in correlated conditions and relationship lookups when appropriate.
* Select only the columns required by the outer query.
* Understand the number of rows returned by every subquery.
* Use explicit NULL handling.
* Inspect execution plans for expensive queries.
* Keep query logic readable and maintainable.

# 🗁 Subquery Quick Reference

| Requirement | SQL Pattern |
|---|---|
| Compare against one value | `WHERE salary > (SELECT AVG(salary) ...)` |
| Match multiple values | `WHERE id IN (SELECT id ...)` |
| Exclude matching values | `WHERE id NOT IN (SELECT id ...)` |
| Check whether rows exist | `WHERE EXISTS (SELECT 1 ...)` |
| Check whether rows do not exist | `WHERE NOT EXISTS (SELECT 1 ...)` |
| Greater than at least one result | `> ANY (SELECT ...)` |
| Greater than every result | `> ALL (SELECT ...)` |
| Add calculated column | Scalar subquery in SELECT |
| Use summarized data | Derived table in FROM |
| Filter grouped results | Subquery in HAVING |
| Update using calculated data | Subquery in UPDATE |
| Delete matching records | Subquery in DELETE |
| Per-row comparison | Correlated subquery |
| Independent calculation | Non-correlated subquery |

# 🗁 Official Documentation

* [PostgreSQL Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
* [PostgreSQL Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [MySQL Subqueries](https://dev.mysql.com/doc/refman/8.4/en/subqueries.html)
* [MySQL Subquery Optimization](https://dev.mysql.com/doc/refman/8.4/en/subquery-optimization.html)
* [SQL Server Subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries)
* [SQLite Expressions](https://www.sqlite.org/lang_expr.html)
* [Oracle Subqueries](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Using-Subqueries.html)
