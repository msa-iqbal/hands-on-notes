# SQL Window Partitioning

Window partitioning is the process of dividing query results into independent groups for window-function calculations.

In SQL, the `PARTITION BY` clause defines these groups.

Unlike `GROUP BY`, which combines rows into summarized results, window partitioning preserves individual records while calculating values across related rows.

Partitioning is especially useful for:

* Department-level employee analysis.
* Customer-level sales reports.
* Product-category comparisons.
* Monthly and yearly analytics.
* Ranking records within groups.
* Running totals within categories.
* Comparing individual records with group statistics.
* Building analytical dashboards.

# 🗁 What Is Window Partitioning?

A window partition is a group of rows over which a window function performs its calculation.

Consider an employee table:

| id | name | department_id | salary |
| ---: | --- | ---: | ---: |
| 1 | Alice | 1 | 90000 |
| 2 | Bob | 1 | 80000 |
| 3 | Charlie | 1 | 70000 |
| 4 | David | 2 | 95000 |
| 5 | Emma | 2 | 85000 |
| 6 | Frank | 2 | 75000 |
| 7 | Grace | 3 | 65000 |
| 8 | Henry | 3 | 55000 |

The `department_id` column can divide employees into three partitions:

```text
Partition 1: Department 1
  Alice
  Bob
  Charlie

Partition 2: Department 2
  David
  Emma
  Frank

Partition 3: Department 3
  Grace
  Henry
```

Each partition is processed independently by the window function.

# 🗁 Basic PARTITION BY Syntax

The general syntax is:

```sql
function_name(expression)
OVER (
    PARTITION BY column_name
    ORDER BY column_name
)
```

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

The query calculates the average salary independently for every department.

Every employee retains their individual row.

# 🗁 PARTITION BY vs GROUP BY

Both clauses can perform calculations across groups, but they produce different result shapes.

**Using GROUP BY**

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

Result:

| department_id | average_salary |
| ---: | ---: |
| 1 | 80000 |
| 2 | 85000 |
| 3 | 60000 |

Only one row is returned per department.

**Using PARTITION BY**

```sql
SELECT
    id,
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS average_salary
FROM employees;
```

Result:

| name | department_id | salary | average_salary |
| --- | ---: | ---: | ---: |
| Alice | 1 | 90000 | 80000 |
| Bob | 1 | 80000 | 80000 |
| Charlie | 1 | 70000 | 80000 |
| David | 2 | 95000 | 85000 |
| Emma | 2 | 85000 | 85000 |
| Frank | 2 | 75000 | 85000 |
| Grace | 3 | 65000 | 60000 |
| Henry | 3 | 55000 | 60000 |

The individual employee records remain available.

| Feature | GROUP BY | PARTITION BY |
| --- | --- | --- |
| Combines rows | Yes | No |
| Preserves individual rows | No | Yes |
| Calculates group aggregates | Yes | Yes |
| Supports ranking functions | No | Yes |
| Supports running totals | No | Yes |
| Used with OVER() | No | Yes |

Use GROUP BY when you need summarized records.

Use PARTITION BY when you need group-level calculations alongside individual records.

# 🗁 Partitioning Without ORDER BY

A partition does not require an ordering clause.

Example:

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS department_total
FROM employees;
```

This calculates the complete salary total for each department.

Every employee in the same department receives the same total.

Other useful calculations include:

**Department employee count**

```sql
SELECT
    name,
    department_id,
    COUNT(*) OVER (
        PARTITION BY department_id
    ) AS employee_count
FROM employees;
```

**Department average**

```sql
SELECT
    name,
    department_id,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS average_salary
FROM employees;
```

**Department minimum and maximum**

```sql
SELECT
    name,
    department_id,
    salary,
    MIN(salary) OVER (
        PARTITION BY department_id
    ) AS minimum_salary,
    MAX(salary) OVER (
        PARTITION BY department_id
    ) AS maximum_salary
FROM employees;
```

Without ORDER BY, these aggregate window functions operate across the entire partition.

# 🗁 Partitioning with ORDER BY

Adding `ORDER BY` creates a logical ordering inside each partition.

Example:

```sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

The query calculates a running salary total independently for every department.

The cumulative calculation restarts when the department changes.

Example:

| name | department_id | salary | cumulative_salary |
| --- | ---: | ---: | ---: |
| Alice | 1 | 90000 | 90000 |
| Bob | 1 | 80000 | 170000 |
| Charlie | 1 | 70000 | 240000 |
| David | 2 | 95000 | 95000 |
| Emma | 2 | 85000 | 180000 |
| Frank | 2 | 75000 | 255000 |
| Grace | 3 | 65000 | 65000 |
| Henry | 3 | 55000 | 120000 |

The explicit `ROWS` frame ensures that the calculation advances one row at a time.

# 🗁 Partitioning by Multiple Columns

You can partition rows using multiple columns.

Example:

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

The query creates independent partitions for each unique combination of:

* Customer ID.
* Order status.

For example:

```text
Customer 1 + completed
Customer 1 + pending
Customer 2 + completed
Customer 2 + pending
```

Each combination receives its own average.

**Another example**

Suppose a sales table contains:

```sql
CREATE TABLE sales (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    region VARCHAR(100),
    product_category VARCHAR(100),
    sales_amount NUMERIC(12, 2),
    sale_date DATE
);
```

Calculate total sales for each region and product category:

```sql
SELECT
    region,
    product_category,
    sales_amount,
    SUM(sales_amount) OVER (
        PARTITION BY region, product_category
    ) AS category_region_total
FROM sales;
```

This is useful when analyzing products across multiple business regions.

# 🗁 Partitioning with Ranking Functions

Ranking functions can operate independently inside each partition.

**ROW_NUMBER()**

Assign a sequential position to employees within each department.

```sql
SELECT
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
    ) AS employee_position
FROM employees;
```

**RANK()**

Assign salary ranks within each department.

```sql
SELECT
    name,
    department_id,
    salary,
    RANK() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

**DENSE_RANK()**

Rank distinct salary levels within each department.

```sql
SELECT
    name,
    department_id,
    salary,
    DENSE_RANK() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS salary_level
FROM employees;
```

**NTILE()**

Divide employees in each department into two salary groups.

```sql
SELECT
    name,
    department_id,
    salary,
    NTILE(2) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
    ) AS salary_group
FROM employees;
```

Each department receives its own two groups.

# 🗁 Comparing Individual Values with Partition Statistics

Partitioning is especially useful when comparing individual records against group-level metrics.

**Compare salary with department average**

```sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average,
    salary - AVG(salary) OVER (
        PARTITION BY department_id
    ) AS difference_from_average
FROM employees;
```

A positive difference means the employee earns above the department average.

A negative difference means the employee earns below the department average.

**Calculate percentage contribution**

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
    ) AS contribution_percentage
FROM employees;
```

This calculates each employee's percentage contribution to the department's total salary expenditure.

**Compare with company average**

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

This query calculates two different levels of analysis:

* Company-wide statistics.
* Department-specific statistics.

# 🗁 Partitioning with Aggregate Functions

Aggregate functions can calculate multiple metrics inside the same partition.

```sql
SELECT
    name,
    department_id,
    salary,

    COUNT(*) OVER (
        PARTITION BY department_id
    ) AS employee_count,

    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS total_salary,

    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS average_salary,

    MIN(salary) OVER (
        PARTITION BY department_id
    ) AS minimum_salary,

    MAX(salary) OVER (
        PARTITION BY department_id
    ) AS maximum_salary

FROM employees
ORDER BY department_id, salary DESC;
```

This produces a complete department salary analysis without collapsing employee records.

# 🗁 Partitioning by Date

Partitioning is not limited to organizational categories.

You can partition data by date components such as year, month, or day.

Example: Calculate monthly revenue per customer.

```sql
SELECT
    customer_id,
    DATE_TRUNC('month', order_date) AS month,
    amount,
    SUM(amount) OVER (
        PARTITION BY
            customer_id,
            DATE_TRUNC('month', order_date)
    ) AS monthly_customer_revenue
FROM orders
WHERE status = 'completed';
```

Every customer-month combination becomes an independent partition.

**Yearly revenue per customer**

```sql
SELECT
    customer_id,
    EXTRACT(YEAR FROM order_date) AS order_year,
    amount,
    SUM(amount) OVER (
        PARTITION BY
            customer_id,
            EXTRACT(YEAR FROM order_date)
    ) AS yearly_revenue
FROM orders
WHERE status = 'completed';
```

This pattern is useful for financial reporting and customer analytics.

For timestamp-based reports, use the intended reporting timezone when deriving calendar periods.

# 🗁 Partitioning with Conditional Aggregation

PostgreSQL supports aggregate `FILTER` clauses inside window expressions.

Example:

```sql
SELECT
    customer_id,
    status,
    amount,

    COUNT(*) FILTER (
        WHERE status = 'completed'
    ) OVER (
        PARTITION BY customer_id
    ) AS completed_order_count,

    SUM(amount) FILTER (
        WHERE status = 'completed'
    ) OVER (
        PARTITION BY customer_id
    ) AS completed_revenue

FROM orders;
```

The query displays every order while calculating completed-order metrics for each customer.

Rows belonging to pending or cancelled orders remain in the output, but do not contribute to the filtered aggregate calculations.

# 🗁 Nested Analytical Levels

A single query can calculate statistics at multiple levels.

Example: Display employee salaries with department and company averages.

```sql
SELECT
    e.name,
    d.name AS department,
    e.salary,

    AVG(e.salary) OVER (
        PARTITION BY e.department_id
    ) AS department_average,

    AVG(e.salary) OVER () AS company_average,

    MAX(e.salary) OVER (
        PARTITION BY e.department_id
    ) AS department_highest_salary

FROM employees e
INNER JOIN departments d
    ON d.id = e.department_id

ORDER BY d.name, e.salary DESC;
```

The query combines:

* Individual employee information.
* Department-level metrics.
* Company-level metrics.

This is a common reporting pattern.

# 🗁 Nested Partitions vs Hierarchical Grouping

Partitioning by multiple columns creates groups based on their complete combinations.

For example:

```sql
PARTITION BY region, product_category
```

This does not automatically calculate a separate region-only total.

To calculate multiple levels, define separate window expressions:

```sql
SELECT
    region,
    product_category,
    sales_amount,

    SUM(sales_amount) OVER (
        PARTITION BY region
    ) AS region_total,

    SUM(sales_amount) OVER (
        PARTITION BY region, product_category
    ) AS category_total

FROM sales;
```

This produces both:

* Total sales for each region.
* Total sales for each region and product category.

The two calculations use different partition definitions.

# 🗁 Named Windows for Partitioning

Named windows allow you to reuse partition definitions.

Example:

```sql
SELECT
    name,
    department_id,
    salary,

    AVG(salary) OVER department_window AS average_salary,

    SUM(salary) OVER department_window AS total_salary,

    COUNT(*) OVER department_window AS employee_count

FROM employees

WINDOW department_window AS (
    PARTITION BY department_id
);
```

You can also combine a named window with compatible additional specifications:

```sql
SELECT
    name,
    department_id,
    salary,

    SUM(salary) OVER (
        department_window
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary

FROM employees

WINDOW department_window AS (
    PARTITION BY department_id
);
```

Named windows make queries easier to maintain when multiple calculations share the same partitioning logic.

# 🗁 Partitioning and Window Frames

Partitioning determines which rows belong to the same group.

A frame determines which rows within that group participate in a particular frame-sensitive calculation.

Consider:

```sql
SELECT
    name,
    department_id,
    salary,

    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS department_total,

    SUM(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary

FROM employees;
```

The first calculation uses the entire department partition.

The second calculation uses a progressively growing frame within that department.

Conceptually:

```text
Department 1
  |
  +-- Complete partition
  |     Alice
  |     Bob
  |     Charlie
  |
  +-- Running frame
        Alice
        Alice + Bob
        Alice + Bob + Charlie
```

The partition remains the same, but the frame changes for each row.

# 🗁 Filtering Partitioned Results

Window functions cannot normally be filtered directly in the WHERE clause at the same query level.

Use a CTE or subquery.

Example: Find employees earning above their department average.

```sql
WITH employee_statistics AS (
    SELECT
        id,
        name,
        department_id,
        salary,
        AVG(salary) OVER (
            PARTITION BY department_id
        ) AS department_average
    FROM employees
)
SELECT *
FROM employee_statistics
WHERE salary > department_average;
```

The CTE calculates the department average.

The outer query filters employees based on that calculated value.

**Find the highest-paid employee in each department**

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
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE salary_rank = 1;
```

Using RANK() returns all employees tied for the highest salary in their department.

# 🗁 Performance Considerations

Window partitioning can require sorting and processing large datasets.

Consider these practices.

**Filter source rows when appropriate**

Reduce the input before window calculations if the excluded rows are not required for the analysis.

**Create suitable indexes**

For department-specific salary analysis:

```sql
CREATE INDEX idx_employees_department_salary
ON employees(department_id, salary DESC, id);
```

The index may help PostgreSQL with ordering and filtering, depending on the query plan.

**Avoid unnecessary partition columns**

Each additional partition column changes the grouping and can create many smaller partitions.

Use only the columns required by the business logic.

**Reuse compatible window definitions**

Named windows help reduce repeated definitions and improve readability.

**Avoid unnecessary calculations**

Calculate only the metrics required by the application.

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

Review:

* WindowAgg operations.
* Sort operations.
* Actual row counts.
* Execution time.
* Buffer usage.
* Temporary-file usage.
* Index selection.

Do not assume that adding an index will always eliminate sorting. Verify the actual execution plan.

# 🗁 Common Mistakes

**Confusing PARTITION BY with GROUP BY**

GROUP BY combines rows into groups.

PARTITION BY preserves individual rows.

**Using too many partition columns**

Adding columns changes the partition boundaries and may produce unexpected results.

**Forgetting ORDER BY in running calculations**

Without an ordering definition, a cumulative calculation has no meaningful row sequence.

**Ignoring default frame behavior**

An ordered aggregate window defaults to a RANGE-based frame in PostgreSQL. Specify ROWS explicitly when you need row-by-row accumulation.

**Confusing partitioning with framing**

PARTITION BY determines the group.

The frame determines the subset used for the current row's calculation.

**Assuming multiple partition expressions create hierarchical totals**

`PARTITION BY region, product_category` calculates by the combined key. It does not automatically calculate region-only totals.

**Filtering window results directly in WHERE**

Use a CTE or subquery to filter calculated window values.

**Ignoring NULL values**

Aggregate functions such as AVG() and SUM() ignore NULL inputs. COUNT(*) counts rows, while COUNT(column) counts non-NULL values.

# 🗁 Practical Exercises

Use the employees, departments, customers, orders, and sales tables.

**Basic partitioning**

* Calculate average salary per department.
* Calculate total salary per department.
* Count employees per department.
* Find minimum and maximum salary per department.
* Display individual employees alongside department statistics.

**Multiple partitions**

* Calculate average order amount per customer and status.
* Calculate revenue per region and product category.
* Calculate order counts per customer and status.
* Compare monthly customer revenue across different years.

**Partitioning with ranking**

* Rank employees within each department.
* Find the highest-paid employee in every department.
* Find the top two employees per department.
* Divide employees into salary groups within each department.

**Partitioning with aggregates**

* Calculate salary contribution percentages.
* Compare individual salary with department average.
* Compare department average with company average.
* Calculate completed revenue per customer.

**Partitioning with frames**

* Calculate running salary totals within departments.
* Calculate moving averages within each department.
* Compare full-partition totals with cumulative totals.
* Experiment with ROWS, RANGE, and GROUPS.

**Advanced reporting**

* Build a regional sales report with regional and category totals.
* Create monthly revenue reports per customer.
* Find customers whose completed revenue exceeds their customer-group average.
* Build a dashboard query combining several partitioned metrics.

# 🗁 Knowledge Check

* What is a window partition?
* What does PARTITION BY do?
* How does partitioning differ from GROUP BY?
* Can a window function operate without PARTITION BY?
* Can a window partition contain multiple columns?
* What happens when ORDER BY is added to a partitioned aggregate window?
* How does partitioning work with ROW_NUMBER()?
* How can partitioning calculate department-level statistics?
* How can a query calculate both department and company averages?
* What is the difference between partitioning and window framing?
* How can multiple window definitions be reused with named windows?
* How can window results be filtered?
* How can partitioning support date-based analytics?
* What should you inspect when optimizing partitioned window queries?

# 🗁 Key Takeaways

* PARTITION BY divides query results into independent groups.
* Window calculations operate independently within each partition.
* Unlike GROUP BY, partitioning preserves individual records.
* Multiple columns can define a partition.
* Ranking functions can restart their calculations for each partition.
* Aggregate window functions calculate group statistics alongside individual rows.
* Multiple window definitions can calculate metrics at different analytical levels.
* Partitioning and window framing serve different purposes.
* CTEs and subqueries allow filtering based on partitioned window calculations.
* Suitable indexes and execution-plan analysis help optimize large analytical queries.

# 🗁 Further Reading

* [PostgreSQL Documentation — Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [PostgreSQL Documentation — Window Function Calls](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
* [PostgreSQL Documentation — SELECT and WINDOW Clause](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
