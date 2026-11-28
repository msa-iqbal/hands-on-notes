# SQL Ranking Functions

SQL ranking functions assign numerical positions to rows based on specified ordering rules.

They are window functions commonly used for:

* Ranking employees by salary.
* Finding the highest-performing customers.
* Retrieving top-N records per group.
* Building leaderboards.
* Identifying duplicate records.
* Comparing performance across categories.
* Assigning records to buckets.
* Generating analytical reports.

PostgreSQL provides several ranking-related window functions, including:

* `ROW_NUMBER()`
* `RANK()`
* `DENSE_RANK()`
* `PERCENT_RANK()`
* `CUME_DIST()`
* `NTILE()`

Understanding their differences is important because each function handles ordering and ties differently.

# 🗁 Sample Database

Use the following employee table for the examples.

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT NOT NULL,
    salary NUMERIC(12, 2) NOT NULL
);
```

Insert sample records:

```sql
INSERT INTO employees (
    name,
    department_id,
    salary
)
VALUES
    ('Alice', 1, 90000),
    ('Bob', 1, 80000),
    ('Charlie', 1, 80000),
    ('David', 1, 70000),
    ('Emma', 1, 60000),
    ('Frank', 2, 95000),
    ('Grace', 2, 85000),
    ('Henry', 2, 85000),
    ('Ivy', 2, 75000),
    ('Jack', 2, 65000);
```

The dataset intentionally contains employees with equal salaries so that ranking behavior can be compared.

# 🗁 ROW_NUMBER()

`ROW_NUMBER()` assigns a unique sequential number to every row within a window partition.

Its syntax:

```sql
ROW_NUMBER() OVER (
    [PARTITION BY expression]
    ORDER BY expression
)
```

Example:

```sql
SELECT
    id,
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_number
FROM employees;
```

Example result:

| name | salary | row_number |
| --- | ---: | ---: |
| Frank | 95000 | 1 |
| Alice | 90000 | 2 |
| Grace | 85000 | 3 |
| Henry | 85000 | 4 |
| Bob | 80000 | 5 |
| Charlie | 80000 | 6 |
| Ivy | 75000 | 7 |
| David | 70000 | 8 |
| Jack | 65000 | 9 |
| Emma | 60000 | 10 |

Notice that employees with equal salaries still receive different row numbers.

If multiple rows have the same ordering value, their relative numbering is not deterministic unless another ordering column resolves the tie.

Use a unique tie-breaker:

```sql
SELECT
    id,
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC, id ASC
    ) AS row_number
FROM employees;
```

This makes the ordering deterministic for a fixed dataset.

**Common use cases**

* Pagination.
* Deduplication.
* Selecting one record from each group.
* Assigning sequential positions.
* Selecting a fixed number of rows.

# 🗁 ROW_NUMBER() with PARTITION BY

`PARTITION BY` restarts numbering for every group.

Example: Assign a salary position within each department.

```sql
SELECT
    id,
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
    ) AS department_position
FROM employees;
```

Example result:

| name | department_id | salary | department_position |
| --- | ---: | ---: | ---: |
| Alice | 1 | 90000 | 1 |
| Bob | 1 | 80000 | 2 |
| Charlie | 1 | 80000 | 3 |
| David | 1 | 70000 | 4 |
| Emma | 1 | 60000 | 5 |
| Frank | 2 | 95000 | 1 |
| Grace | 2 | 85000 | 2 |
| Henry | 2 | 85000 | 3 |
| Ivy | 2 | 75000 | 4 |
| Jack | 2 | 65000 | 5 |

Each department starts from row number 1.

# 🗁 RANK()

`RANK()` assigns the same rank to rows with equal ordering values.

However, it leaves gaps after tied ranks.

Syntax:

```sql
RANK() OVER (
    [PARTITION BY expression]
    ORDER BY expression
)
```

Example:

```sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Example result:

| name | salary | salary_rank |
| --- | ---: | ---: |
| Frank | 95000 | 1 |
| Alice | 90000 | 2 |
| Grace | 85000 | 3 |
| Henry | 85000 | 3 |
| Bob | 80000 | 5 |
| Charlie | 80000 | 5 |
| Ivy | 75000 | 7 |
| David | 70000 | 8 |
| Jack | 65000 | 9 |
| Emma | 60000 | 10 |

Grace and Henry share rank 3 because they have equal salaries.

The next rank is 5, not 4, because two rows occupied rank 3.

**Common use cases**

* Competition rankings.
* Sports leaderboards.
* Performance rankings.
* Ranking products by sales.
* Ranking customers by revenue.

# 🗁 RANK() with PARTITION BY

Rank employees independently within each department.

```sql
SELECT
    name,
    department_id,
    salary,
    RANK() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS department_rank
FROM employees;
```

Each department has its own ranking sequence.

Employees with equal salaries receive the same rank within their department.

# 🗁 DENSE_RANK()

`DENSE_RANK()` also assigns the same rank to tied values, but unlike `RANK()`, it does not leave gaps.

Syntax:

```sql
DENSE_RANK() OVER (
    [PARTITION BY expression]
    ORDER BY expression
)
```

Example:

```sql
SELECT
    name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Example result:

| name | salary | dense_rank |
| --- | ---: | ---: |
| Frank | 95000 | 1 |
| Alice | 90000 | 2 |
| Grace | 85000 | 3 |
| Henry | 85000 | 3 |
| Bob | 80000 | 4 |
| Charlie | 80000 | 4 |
| Ivy | 75000 | 5 |
| David | 70000 | 6 |
| Jack | 65000 | 7 |
| Emma | 60000 | 8 |

Notice that the next distinct salary after 85000 receives rank 4.

**Common use cases**

* Finding the top three distinct salary levels.
* Ranking products by distinct revenue values.
* Identifying unique performance levels.
* Creating leaderboards without ranking gaps.

# 🗁 Comparing ROW_NUMBER(), RANK(), and DENSE_RANK()

These three functions are similar but handle ties differently.

Consider these salary values:

```text
100000
90000
90000
80000
80000
70000
```

Their results:

| Salary | ROW_NUMBER() | RANK() | DENSE_RANK() |
| ---: | ---: | ---: | ---: |
| 100000 | 1 | 1 | 1 |
| 90000 | 2 | 2 | 2 |
| 90000 | 3 | 2 | 2 |
| 80000 | 4 | 4 | 3 |
| 80000 | 5 | 4 | 3 |
| 70000 | 6 | 6 | 4 |

**ROW_NUMBER()**

* Every row receives a unique number.
* Tied values receive different numbers.
* No gaps occur.

**RANK()**

* Tied values receive the same rank.
* Gaps occur after ties.

**DENSE_RANK()**

* Tied values receive the same rank.
* No gaps occur after ties.

Choose the function according to the business requirement.

# 🗁 NTILE()

`NTILE()` divides ordered rows into a specified number of approximately equal-sized groups, called buckets.

Syntax:

```sql
NTILE(number_of_buckets) OVER (
    [PARTITION BY expression]
    ORDER BY expression
)
```

Example: Divide employees into four salary groups.

```sql
SELECT
    name,
    salary,
    NTILE(4) OVER (
        ORDER BY salary DESC, id
    ) AS salary_group
FROM employees;
```

Example result:

| name | salary | salary_group |
| --- | ---: | ---: |
| Frank | 95000 | 1 |
| Alice | 90000 | 1 |
| Grace | 85000 | 1 |
| Henry | 85000 | 2 |
| Bob | 80000 | 2 |
| Charlie | 80000 | 3 |
| Ivy | 75000 | 3 |
| David | 70000 | 4 |
| Jack | 65000 | 4 |
| Emma | 60000 | 4 |

The ten employees are distributed into four buckets containing three, three, two, and two rows.

`NTILE()` distributes rows as evenly as possible. When the number of rows is not divisible by the number of buckets, earlier buckets receive the extra rows.

Unlike RANK() and DENSE_RANK(), NTILE() does not guarantee that tied values stay in the same bucket.

**Common use cases**

* Dividing customers into spending segments.
* Grouping employees by salary distribution.
* Creating quartiles and deciles.
* Dividing products into performance categories.

# 🗁 NTILE() with PARTITION BY

You can divide each department into independent groups.

```sql
SELECT
    name,
    department_id,
    salary,
    NTILE(3) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
    ) AS salary_group
FROM employees;
```

Each department receives its own three salary buckets.

This is useful when comparing performance within separate business units.

# 🗁 PERCENT_RANK()

`PERCENT_RANK()` calculates the relative rank of a row within its partition.

Its result ranges from 0 to 1.

Syntax:

```sql
PERCENT_RANK() OVER (
    [PARTITION BY expression]
    ORDER BY expression
)
```

The calculation is:

\[
\text{PERCENT\_RANK} =
\frac{\text{RANK} - 1}{\text{Number of Rows} - 1}
\]

Example:

```sql
SELECT
    name,
    salary,
    PERCENT_RANK() OVER (
        ORDER BY salary
    ) AS relative_rank
FROM employees;
```

The lowest ordering value receives 0, while the highest receives 1 when the partition contains at least two rows.

Rows with equal ordering values receive the same relative rank.

**Common use cases**

* Comparing relative employee performance.
* Analyzing salary distributions.
* Measuring relative product performance.
* Understanding where a record stands within a group.

# 🗁 CUME_DIST()

`CUME_DIST()` calculates the cumulative distribution of a row within its partition.

Its result is greater than 0 and less than or equal to 1.

Syntax:

```sql
CUME_DIST() OVER (
    [PARTITION BY expression]
    ORDER BY expression
)
```

Conceptually:

\[
\text{CUME\_DIST} =
\frac{\text{Number of Rows Preceding or Peer to Current Row}}
{\text{Total Number of Rows}}
\]

Example:

```sql
SELECT
    name,
    salary,
    CUME_DIST() OVER (
        ORDER BY salary
    ) AS cumulative_distribution
FROM employees;
```

For ascending salary order, the function calculates the proportion of employees whose salary is less than or equal to the current salary.

Rows tied on salary receive the same cumulative distribution.

**Difference between PERCENT_RANK() and CUME_DIST()**

| Function | Calculation | Range |
| --- | --- | --- |
| PERCENT_RANK() | (Rank - 1) / (Rows - 1) | 0 to 1 |
| CUME_DIST() | Rows up to and including current peers / Total rows | Greater than 0 to 1 |

They measure related but different aspects of relative position.

# 🗁 Finding Top-N Records

A common SQL requirement is retrieving the highest-paid employees.

For example, find the top three employees company-wide.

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
SELECT
    id,
    name,
    salary,
    employee_rank
FROM ranked_employees
WHERE employee_rank <= 3;
```

This returns exactly three rows when at least three employees exist.

If the requirement is to include everyone tied at the third rank, use RANK():

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        salary,
        RANK() OVER (
            ORDER BY salary DESC
        ) AS employee_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE employee_rank <= 3;
```

The distinction matters:

* `ROW_NUMBER() <= 3` returns at most three rows.
* `RANK() <= 3` includes all rows whose competition rank is at most three.
* `DENSE_RANK() <= 3` returns all rows in the three highest distinct salary levels.

# 🗁 Top-N Records Per Group

Suppose you need the top two employees from every department.

Use ROW_NUMBER():

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        department_id,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC, id
        ) AS employee_rank
    FROM employees
)
SELECT
    id,
    name,
    department_id,
    salary
FROM ranked_employees
WHERE employee_rank <= 2
ORDER BY department_id, employee_rank;
```

This returns at most two employees per department.

**Include ties at the second rank**

Use RANK():

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        department_id,
        salary,
        RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS employee_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE employee_rank <= 2
ORDER BY department_id, employee_rank;
```

If multiple employees tie at rank 2, all of them are included.

**Find the top three distinct salary levels**

Use DENSE_RANK():

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        department_id,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_level
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE salary_level <= 3
ORDER BY department_id, salary_level;
```

# 🗁 Ranking with Joins

Ranking functions can be combined with JOIN operations.

Suppose you have departments and employees.

```sql
SELECT
    d.name AS department,
    e.name AS employee,
    e.salary,
    RANK() OVER (
        PARTITION BY d.id
        ORDER BY e.salary DESC
    ) AS department_rank
FROM departments d
INNER JOIN employees e
    ON e.department_id = d.id
ORDER BY d.name, department_rank;
```

This generates a department-level employee ranking report.

The JOIN supplies department names, while the window function ranks employees.

# 🗁 Ranking with Aggregate Functions

Ranking can be combined with grouped calculations.

Example: Rank customers by completed order revenue.

```sql
WITH customer_revenue AS (
    SELECT
        customer_id,
        SUM(amount) AS total_revenue,
        COUNT(*) AS completed_orders
    FROM orders
    WHERE status = 'completed'
    GROUP BY customer_id
),
ranked_customers AS (
    SELECT
        customer_id,
        total_revenue,
        completed_orders,
        DENSE_RANK() OVER (
            ORDER BY total_revenue DESC
        ) AS revenue_rank
    FROM customer_revenue
)
SELECT
    c.name,
    rc.total_revenue,
    rc.completed_orders,
    rc.revenue_rank
FROM ranked_customers rc
INNER JOIN customers c
    ON c.id = rc.customer_id
ORDER BY rc.revenue_rank, c.name;
```

The first CTE aggregates revenue.

The second CTE ranks the aggregated results.

The final query adds customer information.

This pattern is common in sales dashboards and business intelligence reports.

# 🗁 Deduplication with ROW_NUMBER()

`ROW_NUMBER()` can identify duplicate records.

Suppose a table contains multiple customer records with the same email.

```sql
WITH ranked_customers AS (
    SELECT
        id,
        name,
        email,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY id
        ) AS row_number
    FROM customers
)
SELECT *
FROM ranked_customers
WHERE row_number > 1;
```

This identifies all but the first record for each email.

**Delete duplicate records**

```sql
WITH ranked_customers AS (
    SELECT
        id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY id
        ) AS row_number
    FROM customers
),
duplicates AS (
    SELECT id
    FROM ranked_customers
    WHERE row_number > 1
)
DELETE FROM customers c
USING duplicates d
WHERE c.id = d.id
RETURNING c.*;
```

The lowest ID is retained.

Before deleting duplicates, verify foreign-key relationships and confirm that the chosen record is the correct one to preserve.

# 🗁 Ranking and Pagination

Ranking functions can support pagination.

Example:

```sql
WITH numbered_employees AS (
    SELECT
        id,
        name,
        salary,
        ROW_NUMBER() OVER (
            ORDER BY salary DESC, id
        ) AS row_number
    FROM employees
)
SELECT *
FROM numbered_employees
WHERE row_number BETWEEN 4 AND 6
ORDER BY row_number;
```

This returns rows in positions 4 through 6.

For very large datasets, keyset pagination may be more efficient than generating row numbers for an entire result set.

# 🗁 Named Windows for Ranking

You can define a named window to reuse partitioning and ordering rules.

```sql
SELECT
    name,
    department_id,
    salary,

    ROW_NUMBER() OVER salary_window AS row_number,

    RANK() OVER salary_window AS salary_rank,

    DENSE_RANK() OVER salary_window AS dense_salary_rank

FROM employees

WINDOW salary_window AS (
    PARTITION BY department_id
    ORDER BY salary DESC
);
```

All three functions use the same partition and ordering definition.

This reduces repetition and keeps ranking rules consistent.

# 🗁 Performance Best Practices

Ranking queries may require sorting large datasets.

Use these practices to improve query efficiency.

**Create suitable indexes**

For department-specific salary ranking:

```sql
CREATE INDEX idx_employees_department_salary
ON employees(department_id, salary DESC, id);
```

An appropriate index may help PostgreSQL avoid or reduce sorting, depending on the query and execution plan.

**Filter before ranking when appropriate**

If you only need active employees, filter them before calculating rankings.

```sql
WITH active_employees AS (
    SELECT *
    FROM employees
    WHERE status = 'active'
),
ranked_employees AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC, id
        ) AS employee_rank
    FROM active_employees
)
SELECT *
FROM ranked_employees
WHERE employee_rank <= 3;
```

This example assumes the table has a `status` column.

**Use the correct ranking function**

Avoid calculating a ranking that does not match the business requirement.

For example, use ROW_NUMBER() for a fixed row count and DENSE_RANK() for distinct value levels.

**Avoid unnecessary sorting**

Only define the ordering needed by the ranking calculation and final result.

**Inspect execution plans**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    id,
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
    ) AS employee_rank
FROM employees;
```

Review:

* Sort operations.
* WindowAgg nodes.
* Actual row counts.
* Execution time.
* Memory consumption.
* Temporary-file usage.
* Index scans.

# 🗁 Common Mistakes

**Using ROW_NUMBER() when ties should share a rank**

ROW_NUMBER() always assigns different numbers.

Use RANK() or DENSE_RANK() when equal values should receive the same rank.

**Confusing RANK() and DENSE_RANK()**

RANK() leaves gaps after ties.

DENSE_RANK() does not.

**Adding a unique column to the ranking ORDER BY unnecessarily**

If you add a unique ID to the ordering of RANK() or DENSE_RANK(), otherwise tied rows no longer share the same rank.

Use a tie-breaker for deterministic ROW_NUMBER() when appropriate, but do not add one to a ranking definition when ties are supposed to remain equal.

**Filtering window results directly in WHERE**

Window functions are evaluated after WHERE at the same query level.

Use a CTE or subquery to filter their results.

**Forgetting PARTITION BY**

Without PARTITION BY, the ranking applies to the entire window rather than restarting within groups.

**Assuming NTILE() preserves ties**

NTILE() distributes rows into approximately equal buckets. It can split rows with equal ordering values across different buckets.

**Ignoring NULL ordering**

PostgreSQL sorts NULL values according to its NULLS FIRST or NULLS LAST rules. Specify the desired behavior when nullable ordering columns are involved.

Example:

```sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC NULLS LAST
    ) AS salary_rank
FROM employees;
```

# 🗁 Practical Exercises

Use the sample employees and departments tables.

**ROW_NUMBER()**

* Assign a unique row number to all employees by salary.
* Assign row numbers within each department.
* Retrieve the first five employees by salary.
* Retrieve the second-highest-paid employee from every department.
* Find duplicate records using ROW_NUMBER().

**RANK()**

* Rank all employees by salary.
* Rank employees within each department.
* Identify all employees tied at the highest salary.
* Retrieve employees whose rank is within the top three.

**DENSE_RANK()**

* Find the top three distinct salary levels.
* Rank customers by completed revenue.
* Find the second-highest distinct salary in every department.
* Compare the results with RANK().

**NTILE()**

* Divide employees into two salary groups.
* Divide employees into four salary quartiles.
* Divide each department into three salary groups.
* Compare NTILE() results with DENSE_RANK().

**Distribution functions**

* Calculate PERCENT_RANK() for all employees.
* Calculate CUME_DIST() for all employees.
* Compare both functions when salary values contain ties.
* Calculate distribution separately within each department.

**Real-world reporting**

* Create a company salary leaderboard.
* Build a top-three-customer revenue report.
* Create a department performance ranking.
* Identify duplicate customers and prepare a safe cleanup query.
* Build a paginated ranking report.

# 🗁 Knowledge Check

* What is a SQL ranking function?
* How does ROW_NUMBER() work?
* How does RANK() handle ties?
* How does DENSE_RANK() differ from RANK()?
* Why does ROW_NUMBER() require a deterministic ordering for consistent results?
* What does PARTITION BY do in a ranking function?
* How does NTILE() distribute rows?
* What is the purpose of PERCENT_RANK()?
* What does CUME_DIST() measure?
* How do PERCENT_RANK() and CUME_DIST() differ?
* How can ranking functions retrieve top-N records per group?
* How can ROW_NUMBER() identify duplicate records?
* Why should you avoid adding a unique tie-breaker to RANK() when tied values must share a rank?
* Why must window results be filtered through a CTE or subquery?
* How can indexes and EXPLAIN ANALYZE help optimize ranking queries?

# 🗁 Key Takeaways

* Ranking functions assign positions or distribution values to rows.
* ROW_NUMBER() assigns unique sequential numbers.
* RANK() assigns equal ranks to ties and leaves gaps.
* DENSE_RANK() assigns equal ranks without gaps.
* NTILE() divides rows into approximately equal-sized buckets.
* PERCENT_RANK() measures relative rank.
* CUME_DIST() measures cumulative distribution.
* PARTITION BY creates independent ranking groups.
* Ranking functions are useful for leaderboards, top-N queries, deduplication, and analytics.
* CTEs and subqueries allow filtering based on ranking results.
* Appropriate ordering, indexes, and execution-plan analysis improve reliability and performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [PostgreSQL Documentation — Window Function Calls](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
