# SQL Aggregate Functions

Aggregate functions perform calculations on a set of rows and return a single result for that set.

They are essential for summarizing, analyzing, and reporting database information.

For example, aggregate functions can help you:

* Count the number of records.
* Calculate total sales.
* Find average salaries.
* Identify the highest product price.
* Find the lowest transaction amount.
* Calculate department-level statistics.
* Generate business reports.

PostgreSQL provides several built-in aggregate functions, including:

| Function | Purpose |
| --- | --- |
| `COUNT()` | Counts rows or non-NULL values |
| `SUM()` | Calculates the total |
| `AVG()` | Calculates the average |
| `MIN()` | Returns the minimum value |
| `MAX()` | Returns the maximum value |
| `STRING_AGG()` | Combines values into a string |
| `ARRAY_AGG()` | Collects values into an array |
| `JSON_AGG()` | Collects values into JSON |
| `BOOL_AND()` | Returns TRUE when all input values are TRUE |
| `BOOL_OR()` | Returns TRUE when at least one input value is TRUE |

# 🗁 Understanding Aggregate Functions

Consider an `employees` table:

| id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | IT | 70000 |
| 2 | Bob | IT | 60000 |
| 3 | Charlie | HR | 50000 |
| 4 | David | HR | 55000 |
| 5 | Emma | Finance | 80000 |

You can use aggregate functions to summarize employee information.

Example:

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS lowest_salary,
    MAX(salary) AS highest_salary
FROM employees;
```

Result:

| total_employees | total_salary | average_salary | lowest_salary | highest_salary |
|---:|---:|---:|---:|---:|
| 5 | 325000 | 65000 | 50000 | 80000 |

Instead of returning individual employee records, the query returns one summary row.

# 🗁 COUNT()

`COUNT()` counts rows or non-NULL values in a specified expression.

It is commonly used to determine how many records exist in a table or how many records satisfy a condition.

**Count all rows**

```sql
SELECT COUNT(*)
FROM employees;
```

Result:

```text
5
```

`COUNT(*)` counts every row, regardless of NULL values in individual columns.

**Count non-NULL values**

```sql
SELECT COUNT(salary)
FROM employees;
```

This counts rows where `salary` is not NULL.

**Count unique values**

```sql
SELECT COUNT(DISTINCT department)
FROM employees;
```

Result:

```text
3
```

This counts the number of distinct non-NULL departments.

**Count rows with a condition**

```sql
SELECT COUNT(*)
FROM employees
WHERE department = 'IT';
```

Result:

```text
2
```

**Important differences:**

| Expression | Behavior |
| --- | --- |
| `COUNT(*)` | Counts all rows |
| `COUNT(column)` | Counts non-NULL values |
| `COUNT(DISTINCT column)` | Counts distinct non-NULL values |

# 🗁 SUM()

`SUM()` calculates the total of non-NULL numeric values.

Example:

```sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

Result:

```text
325000
```

**SUM with WHERE**

```sql
SELECT SUM(salary) AS it_salary
FROM employees
WHERE department = 'IT';
```

Result:

```text
130000
```

**SUM with multiple conditions**

```sql
SELECT SUM(salary) AS high_salary_total
FROM employees
WHERE department = 'IT'
  AND salary >= 65000;
```

Result:

```text
70000
```

**Important behavior:**

* NULL values are ignored.
* If there are no input rows, SUM returns NULL.
* If all input values are NULL, SUM returns NULL.
* Use COALESCE when you need zero instead of NULL.

Example:

```sql
SELECT
    COALESCE(SUM(salary), 0) AS total_salary
FROM employees
WHERE department = 'Marketing';
```

This returns zero when no matching salaries exist.

# 🗁 AVG()

`AVG()` calculates the arithmetic mean of non-NULL numeric values.

The formula is:

\[
\text{Average} = \frac{\text{Sum of values}}{\text{Number of non-NULL values}}
\]

Example:

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

Result:

```text
65000
```

**AVG by department**

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

Result:

| department | average_salary |
| --- | ---: |
| Finance | 80000 |
| HR | 52500 |
| IT | 65000 |

**Round the average**

```sql
SELECT
    ROUND(AVG(salary), 2) AS average_salary
FROM employees;
```

This displays the average with two decimal places.

PostgreSQL's `AVG()` returns a numeric result for integer and numeric inputs, and a double-precision result for floating-point inputs.

# 🗁 MIN()

`MIN()` returns the smallest non-NULL value in a set.

Example:

```sql
SELECT MIN(salary) AS lowest_salary
FROM employees;
```

Result:

```text
50000
```

**Find the lowest salary in each department**

```sql
SELECT
    department,
    MIN(salary) AS lowest_salary
FROM employees
GROUP BY department;
```

Result:

| department | lowest_salary |
| --- | ---: |
| Finance | 80000 |
| HR | 50000 |
| IT | 60000 |

MIN also works with date, timestamp, and text values.

Example:

```sql
SELECT MIN(created_at) AS first_record
FROM orders;
```

This returns the earliest non-NULL timestamp.

For text, MIN follows the database's applicable collation and comparison rules.

# 🗁 MAX()

`MAX()` returns the largest non-NULL value in a set.

Example:

```sql
SELECT MAX(salary) AS highest_salary
FROM employees;
```

Result:

```text
80000
```

**Find the highest salary in each department**

```sql
SELECT
    department,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

**Find the latest order date**

```sql
SELECT MAX(created_at) AS latest_order
FROM orders;
```

MAX supports numeric, date, timestamp, and comparable text values.

# 🗁 Aggregate Functions with WHERE

WHERE filters rows before aggregate calculations are performed.

Example:

```sql
SELECT
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary,
    SUM(salary) AS total_salary
FROM employees
WHERE department = 'IT';
```

Only IT employees contribute to the calculations.

The logical processing order places WHERE before grouping and aggregate calculation.

This is important when interpreting aggregate results.

# 🗁 Aggregate Functions with GROUP BY

`GROUP BY` divides rows into groups based on one or more columns.

Aggregate functions then calculate a result for each group.

Example:

```sql
SELECT
    department,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

Result:

| department | employee_count | average_salary | total_salary |
| --- | ---: | ---: | ---: |
| Finance | 1 | 80000 | 80000 |
| HR | 2 | 52500 | 105000 |
| IT | 2 | 65000 | 130000 |

Without GROUP BY, the query calculates one result for the entire filtered dataset.

With GROUP BY, it calculates one result per group.

**Grouping by multiple columns**

```sql
SELECT
    department,
    job_title,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary
FROM employees
GROUP BY
    department,
    job_title;
```

This creates groups based on each department and job-title combination.

# 🗁 Aggregate Functions with HAVING

`HAVING` filters groups after aggregate calculations.

It is useful when you want to return only groups satisfying an aggregate condition.

Example:

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 2;
```

Only departments containing at least two employees are returned.

**HAVING with SUM**

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 100000;
```

**WHERE vs HAVING**

| Feature | WHERE | HAVING |
| --- | --- | --- |
| Filters | Individual rows | Groups |
| Processing | Before GROUP BY | After GROUP BY |
| Aggregate conditions | Generally not allowed directly | Supported |
| Typical use | Filter records | Filter aggregate results |

You can use both together:

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
WHERE salary > 40000
GROUP BY department
HAVING AVG(salary) > 55000;
```

WHERE filters individual employees first. HAVING then filters the resulting department groups.

# 🗁 DISTINCT with Aggregate Functions

DISTINCT removes duplicate input values before an aggregate function processes them.

Example:

```sql
SELECT COUNT(DISTINCT department)
FROM employees;
```

This counts unique non-NULL departments.

**SUM with DISTINCT**

```sql
SELECT SUM(DISTINCT salary)
FROM employees;
```

This adds each distinct salary value only once.

**AVG with DISTINCT**

```sql
SELECT AVG(DISTINCT salary)
FROM employees;
```

This calculates the average of distinct salary values.

Be careful when using DISTINCT inside aggregate functions. It changes the calculation by ignoring repeated values, which may not match the intended business requirement.

# 🗁 Aggregate Functions with FILTER

PostgreSQL supports the `FILTER` clause for applying conditions to individual aggregate functions.

This is particularly useful when multiple conditional calculations are needed in one query.

Example:

```sql
SELECT
    COUNT(*) AS total_employees,

    COUNT(*) FILTER (
        WHERE department = 'IT'
    ) AS it_employees,

    COUNT(*) FILTER (
        WHERE department = 'HR'
    ) AS hr_employees,

    AVG(salary) FILTER (
        WHERE department = 'IT'
    ) AS it_average_salary

FROM employees;
```

Each aggregate calculates its result using only rows that satisfy its FILTER condition.

This avoids writing multiple separate queries or complicated CASE expressions.

**FILTER vs WHERE**

WHERE affects every aggregate in the query.

FILTER affects only the aggregate to which it belongs.

# 🗁 STRING_AGG()

`STRING_AGG()` concatenates multiple text values into a single string.

It is useful for generating comma-separated lists and grouped text summaries.

Syntax:

```sql
STRING_AGG(expression, delimiter)
```

Example:

```sql
SELECT
    department,
    STRING_AGG(name, ', ') AS employees
FROM employees
GROUP BY department;
```

Possible result:

| department | employees |
| --- | --- |
| Finance | Emma |
| HR | Charlie, David |
| IT | Alice, Bob |

**Ordering values inside STRING_AGG**

```sql
SELECT
    department,
    STRING_AGG(name, ', ' ORDER BY name) AS employees
FROM employees
GROUP BY department;
```

This guarantees alphabetical ordering within each concatenated result.

**Important:** STRING_AGG ignores NULL input values.

# 🗁 ARRAY_AGG()

`ARRAY_AGG()` collects input values into a PostgreSQL array.

Example:

```sql
SELECT
    department,
    ARRAY_AGG(name) AS employees
FROM employees
GROUP BY department;
```

Possible result:

| department | employees |
| --- | --- |
| Finance | {Emma} |
| HR | {Charlie,David} |
| IT | {Alice,Bob} |

**Ordering array elements**

```sql
SELECT
    department,
    ARRAY_AGG(name ORDER BY name) AS employees
FROM employees
GROUP BY department;
```

**Collect distinct values**

```sql
SELECT
    department,
    ARRAY_AGG(DISTINCT name ORDER BY name) AS employees
FROM employees
GROUP BY department;
```

ARRAY_AGG is useful when an application needs grouped values as structured PostgreSQL arrays instead of concatenated strings.

# 🗁 JSON_AGG() and JSONB_AGG()

PostgreSQL provides JSON aggregate functions for collecting rows or expressions into JSON arrays.

`JSON_AGG()` returns JSON.

`JSONB_AGG()` returns JSONB.

Example:

```sql
SELECT
    department,
    JSON_AGG(name) AS employees
FROM employees
GROUP BY department;
```

Possible result:

```json
[
  {
    "department": "IT",
    "employees": ["Alice", "Bob"]
  },
  {
    "department": "HR",
    "employees": ["Charlie", "David"]
  }
]
```

The query above returns one row per department; the displayed JSON represents the grouped values conceptually.

**Aggregate complete objects**

```sql
SELECT
    department,
    JSONB_AGG(
        JSONB_BUILD_OBJECT(
            'id', id,
            'name', name,
            'salary', salary
        )
        ORDER BY id
    ) AS employees
FROM employees
GROUP BY department;
```

This is useful for APIs and applications that need nested JSON responses.

# 🗁 BOOL_AND() and BOOL_OR()

PostgreSQL provides Boolean aggregate functions.

**BOOL_AND()**

Returns TRUE when all non-NULL input values are TRUE.

Example:

```sql
SELECT BOOL_AND(is_active)
FROM employees;
```

This checks whether all non-NULL `is_active` values are TRUE.

**BOOL_OR()**

Returns TRUE when at least one non-NULL input value is TRUE.

Example:

```sql
SELECT BOOL_OR(is_active)
FROM employees;
```

This checks whether any non-NULL `is_active` value is TRUE.

These functions are useful for validating conditions across groups.

# 🗁 Aggregate Functions and NULL Values

Most PostgreSQL aggregate functions ignore NULL input values.

Consider:

| id | salary |
| ---: | ---: |
| 1 | 50000 |
| 2 | 60000 |
| 3 | NULL |
| 4 | 70000 |

Query:

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(salary) AS salary_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees;
```

Result:

| total_rows | salary_count | total_salary | average_salary | minimum_salary | maximum_salary |
|---:|---:|---:|---:|---:|---:|
| 4 | 3 | 180000 | 60000 | 50000 | 70000 |

Notice:

* COUNT(*) includes all four rows.
* COUNT(salary) excludes the NULL salary.
* SUM ignores the NULL salary.
* AVG divides by three, not four.
* MIN and MAX ignore NULL values.

**Empty input behavior**

When an aggregate receives no input rows:

| Aggregate | Result |
| --- | --- |
| COUNT(*) | 0 |
| COUNT(column) | 0 |
| SUM(column) | NULL |
| AVG(column) | NULL |
| MIN(column) | NULL |
| MAX(column) | NULL |
| STRING_AGG(...) | NULL |
| ARRAY_AGG(...) | NULL |

Use COALESCE when a default value is required.

Example:

```sql
SELECT
    COALESCE(SUM(salary), 0) AS total_salary
FROM employees
WHERE department = 'Marketing';
```

# 🗁 Aggregate Functions and CASE

CASE expressions allow conditional calculations inside aggregate functions.

Example:

```sql
SELECT
    COUNT(*) AS total_employees,

    SUM(
        CASE
            WHEN department = 'IT' THEN 1
            ELSE 0
        END
    ) AS it_employees,

    SUM(
        CASE
            WHEN department = 'HR' THEN 1
            ELSE 0
        END
    ) AS hr_employees

FROM employees;
```

This produces conditional counts using SUM.

PostgreSQL's FILTER clause is often a cleaner alternative:

```sql
SELECT
    COUNT(*) FILTER (
        WHERE department = 'IT'
    ) AS it_employees,

    COUNT(*) FILTER (
        WHERE department = 'HR'
    ) AS hr_employees
FROM employees;
```

Both approaches are useful. FILTER is particularly readable for conditional aggregates in PostgreSQL.

# 🗁 Aggregate Functions with JOIN

Aggregate functions are frequently combined with JOIN operations to summarize related records.

Consider:

**departments**

| id | name |
| ---: | --- |
| 1 | IT |
| 2 | HR |
| 3 | Finance |

**employees**

| id | name | department_id | salary |
| ---: | --- | ---: | ---: |
| 1 | Alice | 1 | 70000 |
| 2 | Bob | 1 | 60000 |
| 3 | Charlie | 2 | 50000 |
| 4 | David | 2 | 55000 |

Query:

```sql
SELECT
    d.name AS department,
    COUNT(e.id) AS employee_count,
    COALESCE(SUM(e.salary), 0) AS total_salary,
    COALESCE(AVG(e.salary), 0) AS average_salary
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.id
GROUP BY d.id, d.name
ORDER BY d.name;
```

This includes departments even when they have no employees.

Notice the use of `COUNT(e.id)` rather than `COUNT(*)`.

For a department without employees, the LEFT JOIN still produces one row containing NULL employee columns.

Therefore:

* `COUNT(*)` would count that joined row.
* `COUNT(e.id)` would return zero because the employee ID is NULL.

This distinction is important when aggregating LEFT JOIN results.

# 🗁 Aggregate Functions with ORDER BY and LIMIT

You can sort and limit grouped aggregate results.

Example:

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC
LIMIT 2;
```

This returns the two departments with the highest total salary.

You can also order aggregate inputs internally.

Example:

```sql
SELECT
    STRING_AGG(name, ', ' ORDER BY name DESC)
FROM employees;
```

This sorts the names before concatenating them.

# 🗁 Aggregate Functions and Query Performance

Aggregate queries can become expensive when processing large datasets.

Important optimization practices include:

**Use appropriate indexes**

Indexes can help PostgreSQL locate rows efficiently when filtering or joining before aggregation.

Example:

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

This may help queries filtering or joining by department.

**Filter unnecessary rows**

```sql
SELECT
    department,
    AVG(salary)
FROM employees
WHERE salary >= 40000
GROUP BY department;
```

**Avoid unnecessary DISTINCT**

DISTINCT may require additional sorting or hashing work.

Only use it when duplicate elimination is part of the requirement.

**Avoid unnecessarily wide input datasets**

Select only the columns needed for joins, grouping, and aggregation.

**Inspect query plans**

```sql
EXPLAIN ANALYZE
SELECT
    department,
    AVG(salary)
FROM employees
GROUP BY department;
```

PostgreSQL may use operations such as:

* Aggregate.
* HashAggregate.
* GroupAggregate.
* Sort.
* Parallel Aggregate.

The selected strategy depends on data size, available memory, indexes, statistics, and planner estimates.

**Understand aggregation after JOIN**

Joining multiple one-to-many relationships can multiply rows and inflate aggregate results.

For example, joining an order table to both order items and payments may create multiple combinations for each order.

Aggregate each relationship at the appropriate level before joining when necessary.

# 🗁 Common Mistakes

**Confusing COUNT(*) with COUNT(column)**

COUNT(*) includes rows with NULL values. COUNT(column) excludes rows where that column is NULL.

**Assuming SUM returns zero for empty input**

SUM returns NULL when there are no input values. Use COALESCE when zero is required.

**Using WHERE for aggregate filtering**

Use HAVING to filter groups based on aggregate results.

**Selecting non-grouped columns incorrectly**

When using GROUP BY, selected expressions must be grouped, aggregated, or otherwise valid under PostgreSQL's grouping rules.

**Using DISTINCT unnecessarily**

DISTINCT changes aggregate input and may introduce additional processing.

**Forgetting NULL behavior in AVG**

AVG ignores NULL values, so the denominator is the count of non-NULL inputs.

**Using COUNT(*) after LEFT JOIN**

This can count unmatched parent rows. Use COUNT(child.id) when counting matching child records.

**Ignoring row multiplication from JOINs**

Joining multiple one-to-many relationships can inflate SUM and COUNT results.

**Assuming aggregate output order is guaranteed**

Without ORDER BY, PostgreSQL does not guarantee result ordering.

# 🗁 Practical Exercises

Create the following table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(50),
    salary NUMERIC(12, 2),
    is_active BOOLEAN DEFAULT TRUE,
    hired_at DATE
);
```

Insert sample data:

```sql
INSERT INTO employees
    (name, department, salary, is_active, hired_at)
VALUES
    ('Alice', 'IT', 70000, TRUE, '2022-01-10'),
    ('Bob', 'IT', 60000, TRUE, '2023-03-15'),
    ('Charlie', 'HR', 50000, TRUE, '2021-06-20'),
    ('David', 'HR', 55000, FALSE, '2022-09-01'),
    ('Emma', 'Finance', 80000, TRUE, '2020-11-05'),
    ('Frank', 'Finance', 75000, TRUE, '2024-02-12'),
    ('Grace', 'IT', NULL, TRUE, '2024-05-01');
```

**Exercise: COUNT**

* Count all employees.
* Count employees with non-NULL salaries.
* Count distinct departments.
* Count active employees.
* Count employees in each department.

**Exercise: SUM**

* Calculate total salary.
* Calculate total salary for IT.
* Calculate salary totals for each department.
* Compare SUM with and without DISTINCT.

**Exercise: AVG**

* Calculate the average salary.
* Calculate average salary by department.
* Round averages to two decimal places.
* Compare average salary across active and inactive employees.

**Exercise: MIN and MAX**

* Find the lowest salary.
* Find the highest salary.
* Find the earliest hiring date.
* Find the latest hiring date.
* Calculate minimum and maximum salaries by department.

**Exercise: GROUP BY and HAVING**

* Count employees by department.
* Retrieve departments with at least two employees.
* Find departments with average salaries above 60000.
* Find departments with total salaries above 100000.

**Exercise: FILTER**

* Count active employees.
* Count inactive employees.
* Calculate the average salary of active employees.
* Calculate IT and HR employee counts in one query.

**Exercise: STRING_AGG and ARRAY_AGG**

* Generate comma-separated employee names by department.
* Collect employee names into arrays.
* Sort values inside each aggregate.
* Generate distinct department employee lists.

**Exercise: JOIN and Aggregation**

Create departments and employee tables with a foreign key.

* Count employees in each department.
* Calculate total salary per department.
* Include departments without employees.
* Compare COUNT(*) with COUNT(employee_id).

**Exercise: Reporting**

* Generate a department salary report.
* Rank departments by total salary.
* Retrieve the top two departments by average salary.
* Build a JSON employee list grouped by department.

**Exercise: Performance**

* Insert thousands of employee records.
* Create an index on department.
* Compare aggregation queries with EXPLAIN ANALYZE.
* Observe the query plan and execution time.

# 🗁 Knowledge Check

* What is an aggregate function?
* What is the difference between COUNT(*) and COUNT(column)?
* What does COUNT(DISTINCT column) calculate?
* How does SUM handle NULL values?
* What happens when SUM receives no input rows?
* How does AVG calculate the average?
* What is the difference between MIN and MAX?
* Can MIN and MAX work with dates?
* What is the purpose of GROUP BY?
* What is the difference between WHERE and HAVING?
* How does DISTINCT affect aggregate calculations?
* What is the PostgreSQL FILTER clause?
* What is the difference between FILTER and WHERE?
* What does STRING_AGG() do?
* What does ARRAY_AGG() return?
* What is the difference between JSON_AGG() and JSONB_AGG()?
* What do BOOL_AND() and BOOL_OR() calculate?
* How do aggregate functions handle NULL values?
* Why can COUNT(*) behave differently from COUNT(child.id) after LEFT JOIN?
* How can joins multiply rows and produce incorrect aggregate results?
* How can indexes help aggregate queries?
* How can EXPLAIN ANALYZE help diagnose aggregation performance?

# 🗁 Key Takeaways

* Aggregate functions calculate summaries from multiple rows.
* COUNT counts rows or non-NULL values.
* SUM calculates totals.
* AVG calculates arithmetic means.
* MIN and MAX find the smallest and largest values.
* GROUP BY calculates aggregates for individual groups.
* HAVING filters groups after aggregation.
* DISTINCT removes duplicate aggregate inputs.
* FILTER applies conditions to individual aggregate functions.
* STRING_AGG combines text values.
* ARRAY_AGG collects values into arrays.
* JSON_AGG and JSONB_AGG generate JSON arrays.
* Most aggregates ignore NULL inputs.
* COUNT returns zero for empty input, while most other aggregates return NULL.
* COALESCE can provide default values for NULL aggregate results.
* Be careful when aggregating data after multiple JOIN operations.
* Use EXPLAIN ANALYZE to inspect aggregate query performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — Aggregate Expressions](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-AGGREGATES)
* [PostgreSQL Documentation — GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
