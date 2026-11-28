# SQL Window Functions — Fundamentals

Window functions are advanced SQL functions that perform calculations across a set of related rows without combining those rows into a single result.

They are commonly used for:

* Ranking records.
* Calculating running totals.
* Computing moving averages.
* Comparing current and previous rows.
* Calculating percentages and ratios.
* Analyzing grouped data.
* Building reports and analytical queries.

Window functions are particularly useful when developing dashboards, financial reports, analytics systems, and data-intensive backend applications.

# 🗁 What Are Window Functions?

A window function performs a calculation across a group of rows related to the current row.

Unlike aggregate functions, window functions preserve individual rows in the result.

Consider an employee table:

| id | name | department_id | salary |
| ---: | --- | ---: | ---: |
| 1 | Alice | 1 | 80000 |
| 2 | Bob | 1 | 65000 |
| 3 | Charlie | 2 | 55000 |
| 4 | David | 2 | 90000 |
| 5 | Emma | 3 | 70000 |

Using a regular aggregate function:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

The result contains one row per department.

Using a window function:

```sql
SELECT
    id,
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

The result preserves every employee while displaying the average salary of their department.

Example result:

| name | department_id | salary | department_average |
| --- | ---: | ---: | ---: |
| Alice | 1 | 80000 | 72500 |
| Bob | 1 | 65000 | 72500 |
| Charlie | 2 | 55000 | 72500 |
| David | 2 | 90000 | 72500 |
| Emma | 3 | 70000 | 70000 |

The important difference is that `GROUP BY` combines rows, whereas a window function calculates across related rows without removing individual records.

# 🗁 Window Function Syntax

The general syntax is:

```sql
function_name(expression)
OVER (
    [PARTITION BY expression]
    [ORDER BY expression]
    [frame_clause]
)
```

The `OVER` clause defines the window of rows used by the function.

Its main components are:

| Component | Purpose |
| --- | --- |
| `OVER` | Defines the window |
| `PARTITION BY` | Divides rows into independent groups |
| `ORDER BY` | Defines the logical ordering inside each window |
| Frame clause | Defines which rows within the window are included |

Example:

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS salary_total
FROM employees;
```

This calculates a cumulative salary total according to salary order within each department, using the default frame behavior for an ordered aggregate window.

For a row-by-row cumulative calculation, an explicit `ROWS` frame is generally clearer.

# 🗁 The OVER() Clause

The `OVER()` clause turns a supported function into a window function.

Example:

```sql
SELECT
    name,
    salary,
    AVG(salary) OVER () AS company_average
FROM employees;
```

Because no partition or ordering is specified, the window contains all rows returned by the query.

Every employee receives the same company-wide average.

Another example:

```sql
SELECT
    name,
    salary,
    MAX(salary) OVER () AS highest_salary
FROM employees;
```

This displays the highest salary alongside every employee.

The following query calculates the company-wide salary total:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER () AS company_salary_total
FROM employees;
```

Unlike `GROUP BY`, these queries retain all employee records.

# 🗁 PARTITION BY

`PARTITION BY` divides the result into independent groups.

Each group receives its own window calculation.

Example:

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

The average is calculated independently for each department.

Another example:

```sql
SELECT
    name,
    department_id,
    salary,
    MAX(salary) OVER (
        PARTITION BY department_id
    ) AS highest_department_salary
FROM employees;
```

Every employee receives the highest salary from their department.

**Multiple partition columns**

You can partition by more than one column.

Suppose an orders table contains customer IDs, statuses, and amounts.

```sql
SELECT
    customer_id,
    status,
    amount,
    AVG(amount) OVER (
        PARTITION BY customer_id, status
    ) AS average_amount
FROM orders;
```

The calculation is separated by each unique combination of customer and status.

For example:

* Customer 1, completed orders.
* Customer 1, pending orders.
* Customer 2, completed orders.
* Customer 2, pending orders.

Each combination forms an independent partition.

# 🗁 ORDER BY Inside OVER()

The `ORDER BY` clause inside `OVER()` defines the logical ordering used by the window function.

Example:

```sql
SELECT
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_number
FROM employees;
```

Employees receive sequential numbers based on salary, from highest to lowest.

You can combine partitioning and ordering:

```sql
SELECT
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS employee_rank
FROM employees;
```

The numbering restarts for each department.

**Important distinction**

The ordering inside `OVER()` does not guarantee the final output order.

Use an outer `ORDER BY` when you need a specific result order.

```sql
SELECT
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS employee_rank
FROM employees
ORDER BY name;
```

Here, the ranking is based on salary, but the returned rows are sorted by employee name.

# 🗁 Window Functions vs Aggregate Functions

Window functions and aggregate functions can use similar calculations but produce different result shapes.

**Aggregate with GROUP BY**

```sql
SELECT
    department_id,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department_id;
```

This produces one row per department.

**Aggregate as a window function**

```sql
SELECT
    id,
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS total_salary
FROM employees;
```

This produces one row per employee.

| Feature | GROUP BY | Window function |
| --- | --- | --- |
| Combines rows | Yes | No |
| Preserves individual rows | No | Yes |
| Calculates grouped totals | Yes | Yes |
| Supports ranking functions | No | Yes |
| Supports row-to-row analysis | No | Yes |
| Uses OVER() | No | Yes |

Window functions can also operate on the output of a grouped query, provided the query structure and expressions are valid.

# 🗁 Aggregate Window Functions

Many familiar aggregate functions can be used as window functions.

Common examples include:

| Function | Purpose |
| --- | --- |
| `SUM()` | Calculates a sum |
| `AVG()` | Calculates an average |
| `COUNT()` | Counts rows or non-NULL values |
| `MIN()` | Finds the minimum |
| `MAX()` | Finds the maximum |

**SUM()**

Calculate total salary for every department:

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS department_salary_total
FROM employees;
```

**AVG()**

Calculate the average salary for every department:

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

**COUNT()**

Count employees in each department:

```sql
SELECT
    name,
    department_id,
    COUNT(*) OVER (
        PARTITION BY department_id
    ) AS employee_count
FROM employees;
```

**MIN() and MAX()**

Find the lowest and highest salaries in each department:

```sql
SELECT
    name,
    department_id,
    salary,
    MIN(salary) OVER (
        PARTITION BY department_id
    ) AS lowest_salary,
    MAX(salary) OVER (
        PARTITION BY department_id
    ) AS highest_salary
FROM employees;
```

These functions are useful when individual records must be displayed alongside group-level statistics.

# 🗁 Calculating Percentages

Window functions can calculate each employee's percentage contribution to their department's total salary.

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS department_total,
    ROUND(
        salary * 100.0 /
        NULLIF(
            SUM(salary) OVER (
                PARTITION BY department_id
            ),
            0
        ),
        2
    ) AS salary_percentage
FROM employees;
```

The calculation is:

\[
\text{Percentage} =
\frac{\text{Individual Salary}}{\text{Department Salary Total}}
\times 100
\]

`NULLIF()` prevents division by zero.

The `100.0` ensures decimal arithmetic rather than integer division.

# 🗁 Combining Multiple Window Functions

A single SELECT statement can contain multiple window functions.

Example:

```sql
SELECT
    name,
    department_id,
    salary,
    COUNT(*) OVER (
        PARTITION BY department_id
    ) AS employee_count,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS average_salary,
    MAX(salary) OVER (
        PARTITION BY department_id
    ) AS highest_salary,
    MIN(salary) OVER (
        PARTITION BY department_id
    ) AS lowest_salary
FROM employees
ORDER BY department_id, salary DESC;
```

This query produces a department-level salary analysis while preserving individual employee records.

You can also use different windows in the same query:

```sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER () AS company_average,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

This displays both company-wide and department-specific averages.

# 🗁 Named Windows

PostgreSQL supports named windows through the `WINDOW` clause.

A named window allows you to reuse a window definition.

Example:

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER department_window AS total_salary,
    AVG(salary) OVER department_window AS average_salary,
    COUNT(*) OVER department_window AS employee_count
FROM employees
WINDOW department_window AS (
    PARTITION BY department_id
);
```

Instead of repeating the same partition definition, the query defines it once.

Named windows improve readability when several calculations use the same window specification.

You can also extend a named window with compatible additional specifications:

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        department_window
        ORDER BY salary DESC
    ) AS cumulative_salary
FROM employees
WINDOW department_window AS (
    PARTITION BY department_id
);
```

The named window supplies the partition definition, while the individual function adds ordering.

# 🗁 Default Window Frame

A window frame determines which rows within the window are considered by a frame-sensitive function.

When an aggregate window function includes `ORDER BY` but does not specify a frame, PostgreSQL's default frame is:

```sql
RANGE BETWEEN UNBOUNDED PRECEDING
          AND CURRENT ROW
```

This includes rows from the beginning of the partition through the current row and its ordering peers.

Consider:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary
    ) AS cumulative_salary
FROM employees;
```

Rows with equal salary values are peers under the ordering. Because the default frame uses RANGE semantics, those peers can receive the same cumulative result.

For explicit row-by-row accumulation, use:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

The unique `id` tie-breaker makes the ordering deterministic.

The main frame boundary options are:

| Boundary | Meaning |
| --- | --- |
| `UNBOUNDED PRECEDING` | Beginning of the partition |
| `n PRECEDING` | A specified number of rows or range units before the current position |
| `CURRENT ROW` | Current row or its peers, depending on frame mode |
| `n FOLLOWING` | A specified number of rows or range units after the current position |
| `UNBOUNDED FOLLOWING` | End of the partition |

The exact meaning of offsets depends on whether the frame uses ROWS, RANGE, or GROUPS.

# 🗁 ROWS, RANGE, and GROUPS

PostgreSQL supports three principal frame modes.

**ROWS**

Defines the frame by physical row positions.

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary, id
        ROWS BETWEEN 1 PRECEDING
                 AND CURRENT ROW
    ) AS recent_salary_total
FROM employees;
```

The frame contains the current row and the immediately preceding row.

**RANGE**

Defines the frame using ordering values and peer groups.

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary
        RANGE BETWEEN UNBOUNDED PRECEDING
                  AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

Rows with equal ordering values are treated as peers.

**GROUPS**

Defines the frame using peer groups rather than individual rows.

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary
        GROUPS BETWEEN 1 PRECEDING
                   AND CURRENT ROW
    ) AS salary_group_total
FROM employees;
```

The frame includes the current salary peer group and the previous distinct salary peer group.

| Frame mode | Frame unit |
| --- | --- |
| ROWS | Individual rows |
| RANGE | Ordering values and peers |
| GROUPS | Peer groups |

Choose the frame mode according to the intended calculation.

# 🗁 Practical Reporting Example

Suppose you need an employee report showing:

* Individual salary.
* Department average.
* Department total.
* Company average.
* Salary percentage within the department.
* Employee position by salary.

A single query can produce the report:

```sql
SELECT
    e.id,
    e.name,
    d.name AS department,
    e.salary,

    AVG(e.salary) OVER (
        PARTITION BY e.department_id
    ) AS department_average,

    SUM(e.salary) OVER (
        PARTITION BY e.department_id
    ) AS department_total,

    AVG(e.salary) OVER () AS company_average,

    ROUND(
        e.salary * 100.0 /
        NULLIF(
            SUM(e.salary) OVER (
                PARTITION BY e.department_id
            ),
            0
        ),
        2
    ) AS salary_percentage,

    ROW_NUMBER() OVER (
        PARTITION BY e.department_id
        ORDER BY e.salary DESC, e.id
    ) AS department_position

FROM employees e
INNER JOIN departments d
    ON d.id = e.department_id

ORDER BY d.name, department_position;
```

This is a practical example of using several window functions to create an analytical report without losing the individual employee records.

# 🗁 Window Function Execution and Performance

Window functions can require sorting and processing substantial amounts of data.

Consider these practices:

**Filter rows appropriately**

Apply WHERE conditions when records outside the analysis are not needed.

Remember that WHERE filters rows before window calculations in the same SELECT query.

**Use suitable indexes**

For example:

```sql
CREATE INDEX idx_employees_department_salary
ON employees(department_id, salary DESC);
```

An index may help with filtering or ordering, although PostgreSQL can still choose a sort or another execution strategy.

**Avoid unnecessary window calculations**

Calculate only the metrics required by the application.

**Reuse compatible window definitions**

Named windows can reduce repetition and make the query easier to maintain.

**Inspect execution plans**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

Pay attention to:

* Sort operations.
* WindowAgg nodes.
* Actual row counts.
* Execution time.
* Memory and temporary-file usage.
* Index usage.

A `WindowAgg` node is commonly visible in PostgreSQL execution plans for window calculations.

# 🗁 Common Mistakes

**Confusing GROUP BY with window functions**

GROUP BY reduces rows into groups. Window functions preserve the rows being analyzed.

**Forgetting OVER()**

A window function requires an OVER clause.

**Confusing window ordering with final ordering**

ORDER BY inside OVER() controls the calculation. The outer ORDER BY controls the returned row order.

**Using ORDER BY without understanding the default frame**

An ordered aggregate window has a default frame that includes peer rows. Use an explicit ROWS frame when you need deterministic row-by-row accumulation.

**Ignoring NULL behavior**

Aggregate functions generally ignore NULL input values, while COUNT(*) counts rows regardless of NULL values.

**Using non-unique ordering for deterministic results**

If ordering values tie, functions such as ROW_NUMBER() can assign different positions depending on the order of tied rows. Add a unique tie-breaker when deterministic results are required.

**Expecting WHERE to filter window results**

Window calculations occur after WHERE filtering in the same query level. To filter by a window result, use a subquery or CTE.

Example:

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        salary,
        ROW_NUMBER() OVER (
            ORDER BY salary DESC, id
        ) AS employee_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE employee_rank <= 3;
```

# 🗁 Practical Exercises

Use the employees, departments, customers, and orders tables.

**Fundamentals**

* Display each employee with the company-wide average salary.
* Display each employee with their department average.
* Calculate the total salary of every department without GROUP BY.
* Count employees in each department.
* Display the highest and lowest salary in each department.

**Partitioning**

* Calculate average salary by department.
* Calculate order totals by customer.
* Calculate order counts by customer and status.
* Compare company-wide and department-specific salary statistics.

**Ordering**

* Assign a sequential number to employees by salary.
* Assign a sequential number to employees within each department.
* Calculate cumulative salary totals.
* Compare the results with and without a unique tie-breaker.

**Aggregate calculations**

* Calculate salary percentages within departments.
* Calculate each customer's contribution to total completed revenue.
* Calculate department salary totals alongside individual employee records.

**Window frames**

* Calculate a running total using ROWS.
* Compare ROWS and RANGE when ordering values contain ties.
* Calculate totals across the current and previous peer groups using GROUPS.
* Experiment with UNBOUNDED PRECEDING and UNBOUNDED FOLLOWING.

**Advanced practice**

* Create a report containing department average, company average, and employee position.
* Filter the top three employees using a CTE.
* Build a customer revenue report using multiple window calculations.
* Inspect a window query using EXPLAIN ANALYZE.

# 🗁 Knowledge Check

* What is a SQL window function?
* What does the OVER() clause do?
* How does a window function differ from GROUP BY?
* What is the purpose of PARTITION BY?
* What does ORDER BY inside OVER() control?
* Does ordering inside OVER() guarantee the final output order?
* Can aggregate functions be used as window functions?
* What is the difference between a window partition and a window frame?
* What is the default frame for an ordered aggregate window in PostgreSQL?
* How do ROWS, RANGE, and GROUPS differ?
* What is a named window?
* How can multiple window functions be used in one query?
* Why might you need a unique tie-breaker?
* Why can a window result not normally be filtered directly in WHERE at the same query level?
* How can EXPLAIN ANALYZE help investigate window-function performance?

# 🗁 Key Takeaways

* Window functions calculate values across related rows without collapsing individual records.
* The OVER() clause defines the window used for calculations.
* PARTITION BY separates rows into independent groups.
* ORDER BY defines logical ordering within a window.
* Aggregate functions such as SUM(), AVG(), COUNT(), MIN(), and MAX() can operate as window functions.
* Window functions can calculate company-wide and group-specific metrics in the same query.
* Named windows improve readability when window definitions are reused.
* Window frames control which rows are included in frame-sensitive calculations.
* PostgreSQL supports ROWS, RANGE, and GROUPS frame modes.
* An explicit frame and deterministic ordering are important for predictable running calculations.
* CTEs and subqueries allow filtering based on window-function results.

# 🗁 Further Reading

* [PostgreSQL Documentation — Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [PostgreSQL Documentation — SELECT and WINDOW Clause](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
