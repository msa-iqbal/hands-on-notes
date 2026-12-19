# SQL Window Functions

Window functions perform calculations across a set of related rows while preserving individual rows in the query result.

Unlike aggregate functions with `GROUP BY`, window functions do not collapse multiple rows into a single summary row.

They are commonly used for:

* Ranking employees, products, and sales.
* Calculating running totals.
* Computing moving averages.
* Comparing current rows with previous or next rows.
* Finding the highest or lowest values within groups.
* Calculating percentages and distributions.
* Performing analytical reporting.
* Identifying changes between consecutive records.

# 🗁 What Is a Window Function?

A window function performs a calculation over a defined set of rows called a window.

Example table: `employees`

| employee_id | full_name | department_id | salary |
|---:|---|---:|---:|
| 1 | Alice | 1 | 80000 |
| 2 | Bob | 1 | 60000 |
| 3 | Charlie | 1 | 60000 |
| 4 | David | 2 | 90000 |
| 5 | Emma | 2 | 70000 |
| 6 | Frank | 2 | 50000 |

Calculate the average salary while keeping every employee:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    AVG(salary) OVER () AS company_average_salary
FROM employees;
```

Every employee remains in the result, and the company-wide average appears alongside each employee.

# 🗁 Window Function Syntax

```sql
function_name(expression)
OVER (
    [PARTITION BY partition_expression]
    [ORDER BY sort_expression]
    [frame_clause]
)
```

The main components are:

* `function_name`: The aggregate, ranking, or analytical function.
* `OVER`: Defines the window over which the function operates.
* `PARTITION BY`: Divides rows into independent groups.
* `ORDER BY`: Defines the logical ordering of rows.
* Frame clause: Specifies which rows relative to the current row are included in the window frame.

The `PARTITION BY` and `ORDER BY` clauses are optional, depending on the function and calculation.

# 🗁 Window Function vs GROUP BY

Aggregate functions with `GROUP BY` produce one result row per group.

Window functions calculate values across related rows without removing individual rows.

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
|---:|---:|
| 1 | 66666.67 |
| 2 | 70000.00 |

**Using a window function**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

Result:

| employee_id | full_name | department_id | salary | department_average |
|---:|---|---:|---:|---:|
| 1 | Alice | 1 | 80000 | 66666.67 |
| 2 | Bob | 1 | 60000 | 66666.67 |
| 3 | Charlie | 1 | 60000 | 66666.67 |
| 4 | David | 2 | 90000 | 70000.00 |
| 5 | Emma | 2 | 70000 | 70000.00 |
| 6 | Frank | 2 | 50000 | 70000.00 |

Use `GROUP BY` when you need one result per group. Use window functions when you need analytical calculations alongside individual rows.

# 🗁 PARTITION BY

`PARTITION BY` divides the result set into independent groups.

The window function operates separately within each partition.

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

Employees are grouped logically by department, but all employee rows remain visible.

**Multiple partition columns**

```sql
SELECT
    employee_id,
    department_id,
    job_title,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id, job_title
    ) AS average_salary
FROM employees;
```

Each combination of department and job title forms a separate partition.

# 🗁 ORDER BY in Window Functions

`ORDER BY` defines the logical order in which rows are considered by a window function.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS salary_position
FROM employees;
```

Employees receive sequential positions based on descending salary.

For deterministic ordering when values are tied, add a unique tie-breaker:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC, employee_id
    ) AS salary_position
FROM employees;
```

The ordering inside `OVER` does not automatically determine the final presentation order.

Use an outer `ORDER BY` when the result rows must be displayed in a specific order.

# 🗁 ROW_NUMBER

`ROW_NUMBER()` assigns a unique sequential number to every row within a window.

Syntax:

```sql
ROW_NUMBER() OVER (
    [PARTITION BY column]
    ORDER BY column
)
```

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC, employee_id
    ) AS row_number
FROM employees;
```

Result:

| employee_id | full_name | salary | row_number |
|---:|---|---:|---:|
| 4 | David | 90000 | 1 |
| 1 | Alice | 80000 | 2 |
| 5 | Emma | 70000 | 3 |
| 2 | Bob | 60000 | 4 |
| 3 | Charlie | 60000 | 5 |
| 6 | Frank | 50000 | 6 |

**ROW_NUMBER per department**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, employee_id
    ) AS department_position
FROM employees;
```

Each department starts its own numbering sequence.

**Find the highest-paid employee in each department**

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC, employee_id
        ) AS row_number
    FROM employees
)
SELECT
    employee_id,
    full_name,
    department_id,
    salary
FROM ranked_employees
WHERE row_number = 1;
```

`ROW_NUMBER()` is useful for deduplication, pagination, and selecting one row from each group.

# 🗁 RANK

`RANK()` assigns a rank to each row based on the specified ordering.

Rows with equal ordering values receive the same rank. The next rank is skipped according to the number of tied rows.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Result:

| employee_id | full_name | salary | salary_rank |
|---:|---|---:|---:|
| 4 | David | 90000 | 1 |
| 1 | Alice | 80000 | 2 |
| 5 | Emma | 70000 | 3 |
| 2 | Bob | 60000 | 4 |
| 3 | Charlie | 60000 | 4 |
| 6 | Frank | 50000 | 6 |

Bob and Charlie share rank 4. The next rank is 6.

**RANK per department**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    RANK() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS department_rank
FROM employees;
```

# 🗁 DENSE_RANK

`DENSE_RANK()` assigns the same rank to tied values without skipping subsequent ranks.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Result:

| employee_id | full_name | salary | salary_rank |
|---:|---|---:|---:|
| 4 | David | 90000 | 1 |
| 1 | Alice | 80000 | 2 |
| 5 | Emma | 70000 | 3 |
| 2 | Bob | 60000 | 4 |
| 3 | Charlie | 60000 | 4 |
| 6 | Frank | 50000 | 5 |

Unlike `RANK()`, the next rank after the tied employees is 5.

# 🗁 RANK vs DENSE_RANK vs ROW_NUMBER

| Function | Tied values | Ranking behavior |
|---|---|---|
| ROW_NUMBER | Always receives different numbers | Sequential numbering |
| RANK | Receives the same rank | Skips subsequent ranks |
| DENSE_RANK | Receives the same rank | Does not skip ranks |

Example with values:

| Value | ROW_NUMBER | RANK | DENSE_RANK |
|---:|---:|---:|---:|
| 100 | 1 | 1 | 1 |
| 90 | 2 | 2 | 2 |
| 90 | 3 | 2 | 2 |
| 80 | 4 | 4 | 3 |
| 70 | 5 | 5 | 4 |

Choose the ranking function based on the required business rule.

# 🗁 NTILE

`NTILE(n)` divides ordered rows into approximately equal-sized groups called buckets.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    NTILE(4) OVER (
        ORDER BY salary DESC
    ) AS salary_quartile
FROM employees;
```

This divides employees into four groups based on salary ordering.

Common uses include:

* Quartile analysis.
* Customer segmentation.
* Performance grouping.
* Revenue distribution.
* Data classification.

Bucket sizes may differ by one row when the total number of rows is not evenly divisible by the requested number of buckets.

# 🗁 LAG

`LAG()` retrieves a value from a previous row within the ordered window.

Syntax:

```sql
LAG(expression, offset, default_value)
OVER (
    [PARTITION BY column]
    ORDER BY column
)
```

* `expression`: The column or expression to retrieve.
* `offset`: Number of rows to look backward; defaults to 1.
* `default_value`: Value returned when the requested previous row does not exist; defaults to NULL.

Example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    LAG(total_amount) OVER (
        ORDER BY order_date, order_id
    ) AS previous_order_amount
FROM orders;
```

The first row has no previous order, so its previous amount is NULL.

**Calculate the difference from the previous order**

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    LAG(total_amount) OVER (
        ORDER BY order_date, order_id
    ) AS previous_amount,
    total_amount - LAG(total_amount) OVER (
        ORDER BY order_date, order_id
    ) AS amount_difference
FROM orders;
```

**Compare previous orders within each customer**

```sql
SELECT
    customer_id,
    order_id,
    order_date,
    total_amount,
    LAG(total_amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date, order_id
    ) AS previous_order_amount
FROM orders;
```

The previous value is calculated independently for each customer.

# 🗁 LEAD

`LEAD()` retrieves a value from a subsequent row within the ordered window.

Syntax:

```sql
LEAD(expression, offset, default_value)
OVER (
    [PARTITION BY column]
    ORDER BY column
)
```

Example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    LEAD(total_amount) OVER (
        ORDER BY order_date, order_id
    ) AS next_order_amount
FROM orders;
```

The last row has no subsequent order, so its next amount is NULL.

**Compare current and next order**

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    LEAD(total_amount) OVER (
        ORDER BY order_date, order_id
    ) AS next_amount,
    LEAD(total_amount) OVER (
        ORDER BY order_date, order_id
    ) - total_amount AS next_amount_difference
FROM orders;
```

`LEAD()` and `LAG()` are useful for time-series analysis, change detection, and comparing consecutive records.

# 🗁 FIRST_VALUE

`FIRST_VALUE()` returns the first value within the specified window frame.

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    FIRST_VALUE(full_name) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS highest_paid_employee
FROM employees;
```

Every employee receives the name of the highest-paid employee in their department.

The explicit frame makes the intended full-partition calculation clear.

# 🗁 LAST_VALUE

`LAST_VALUE()` returns the last value within the current window frame.

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    LAST_VALUE(full_name) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS lowest_paid_employee
FROM employees;
```

The explicit frame ensures the function considers the entire partition.

Without an appropriate frame, `LAST_VALUE()` may return the current row's value or another value within the frame rather than the final row of the partition.

# 🗁 NTH_VALUE

`NTH_VALUE()` returns the value from the specified position within the window frame.

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    NTH_VALUE(full_name, 2) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS second_highest_employee
FROM employees;
```

This retrieves the employee in the second position of each department's salary ordering.

`NTH_VALUE()` is supported by PostgreSQL, MySQL, and several other database engines, but is not available in every SQL dialect.

# 🗁 Aggregate Window Functions

Aggregate functions can be used as window functions by adding `OVER()`.

Common aggregate window functions include:

* `SUM()`
* `AVG()`
* `COUNT()`
* `MIN()`
* `MAX()`

**SUM with OVER**

```sql
SELECT
    employee_id,
    full_name,
    salary,
    SUM(salary) OVER () AS total_company_salary
FROM employees;
```

Every row displays the total salary across the entire employee table.

**AVG with PARTITION BY**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average
FROM employees;
```

**COUNT with PARTITION BY**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    COUNT(*) OVER (
        PARTITION BY department_id
    ) AS department_employee_count
FROM employees;
```

**MIN and MAX**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    MIN(salary) OVER (
        PARTITION BY department_id
    ) AS minimum_department_salary,
    MAX(salary) OVER (
        PARTITION BY department_id
    ) AS maximum_department_salary
FROM employees;
```

Aggregate window functions preserve individual rows while adding calculated values.

# 🗁 Running Total

A running total calculates the cumulative sum of values in a defined order.

Example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

The running total includes all rows from the beginning of the window through the current row.

**Running total per customer**

```sql
SELECT
    customer_id,
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS customer_running_total
FROM orders;
```

Each customer receives an independent cumulative total.

# 🗁 Running Average

A running average calculates the average value from the beginning of the window through the current row.

Example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    AVG(total_amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_average
FROM orders;
```

This is useful for monitoring trends and understanding how an average changes over time.

# 🗁 Moving Average

A moving average calculates the average over a limited number of nearby rows.

Example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    AVG(total_amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS three_order_moving_average
FROM orders;
```

The window includes:

* The current row.
* One preceding row.
* Two preceding rows.

This produces a moving average over up to three rows.

A moving average can smooth short-term fluctuations in sales, revenue, or operational measurements.

# 🗁 Percentage of Total

A window aggregate can calculate each row's percentage of the overall total.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    SUM(salary) OVER () AS total_salary,
    ROUND(
        salary * 100.0 / NULLIF(SUM(salary) OVER (), 0),
        2
    ) AS salary_percentage
FROM employees;
```

`NULLIF()` prevents division by zero.

**Percentage of department total**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    ROUND(
        salary * 100.0 /
        NULLIF(
            SUM(salary) OVER (
                PARTITION BY department_id
            ),
            0
        ),
        2
    ) AS department_salary_percentage
FROM employees;
```

Each employee's salary is expressed as a percentage of the total salary in their department.

# 🗁 Window Frame

A window frame defines which rows are included in the calculation relative to the current row.

It is particularly important for aggregate window functions and value functions.

General syntax:

```sql
ROWS BETWEEN frame_start AND frame_end
```

The frame can be defined using:

* `ROWS`: Counts individual rows.
* `RANGE`: Defines a range based on ordering values and peer rows.
* `GROUPS`: Counts peer groups of rows with equal ordering values, where supported.

# 🗁 Window Frame Boundaries

Common frame boundaries include:

| Boundary | Meaning |
|---|---|
| `UNBOUNDED PRECEDING` | Start of the partition |
| `n PRECEDING` | A specified number of rows or groups before the current row |
| `CURRENT ROW` | Current row or its peer group, depending on frame mode |
| `n FOLLOWING` | A specified number of rows or groups after the current row |
| `UNBOUNDED FOLLOWING` | End of the partition |

Example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

# 🗁 Common Window Frame Patterns

**Entire partition**

```sql
SUM(salary) OVER (
    PARTITION BY department_id
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
)
```

Calculates the sum across every row in the department.

**From the beginning through the current row**

```sql
SUM(total_amount) OVER (
    ORDER BY order_date, order_id
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
)
```

Calculates a running total.

**Previous two rows and current row**

```sql
AVG(total_amount) OVER (
    ORDER BY order_date, order_id
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

Calculates a moving average over up to three rows.

**Current row and following two rows**

```sql
AVG(total_amount) OVER (
    ORDER BY order_date, order_id
    ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING
)
```

Calculates an average using the current row and the next two rows.

**Centered window**

```sql
AVG(total_amount) OVER (
    ORDER BY order_date, order_id
    ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
)
```

Calculates an average using the previous row, current row, and next row where available.

# 🗁 ROWS vs RANGE vs GROUPS

These frame modes determine how rows are selected.

**ROWS**

Counts physical rows relative to the current row.

```sql
SUM(amount) OVER (
    ORDER BY transaction_date, transaction_id
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

This includes up to three physical rows.

**RANGE**

Uses ordering values and peer groups to determine the frame.

```sql
SUM(amount) OVER (
    ORDER BY transaction_date
    RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
)
```

Rows with equal ordering values can share the same frame.

**GROUPS**

Counts peer groups rather than individual rows.

```sql
SUM(amount) OVER (
    ORDER BY transaction_date
    GROUPS BETWEEN 1 PRECEDING AND CURRENT ROW
)
```

This includes the current peer group and the previous peer group.

`GROUPS` support depends on the database engine and version.

Use `ROWS` when the requirement is based on a specific number of physical rows. Use `RANGE` or `GROUPS` when calculations must account for equal ordering values.

# 🗁 Default Window Frames

When an aggregate window function uses `ORDER BY` without an explicit frame, the database generally applies a default frame that includes rows from the start of the partition through the current row and its peers.

For example:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        ORDER BY order_date
    ) AS running_total
FROM orders;
```

If multiple orders share the same date, they may receive the same cumulative result because the default frame includes peer rows.

For a row-by-row running total, specify an explicit frame and deterministic ordering:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

Explicit frames make analytical calculations easier to understand and maintain.

# 🗁 Named Windows

A named window allows a window definition to be reused within the same SELECT statement.

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    AVG(salary) OVER department_window AS department_average,
    MAX(salary) OVER department_window AS department_maximum,
    MIN(salary) OVER department_window AS department_minimum
FROM employees
WINDOW department_window AS (
    PARTITION BY department_id
);
```

The `WINDOW` clause reduces repeated window definitions.

**Named window with ordering**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    RANK() OVER department_window AS salary_rank,
    AVG(salary) OVER department_window AS department_average
FROM employees
WINDOW department_window AS (
    PARTITION BY department_id
    ORDER BY salary DESC
);
```

Named window support and syntax can vary by database engine.

# 🗁 Filtering Window Function Results

Window functions are generally evaluated after the `WHERE`, `GROUP BY`, and `HAVING` stages of a SELECT query.

Consequently, they cannot normally be referenced directly in the same query's `WHERE` clause.

Incorrect:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_number
FROM employees
WHERE row_number <= 3;
```

The alias is not available to the `WHERE` clause.

**Using a CTE**

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        full_name,
        salary,
        ROW_NUMBER() OVER (
            ORDER BY salary DESC
        ) AS row_number
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE row_number <= 3;
```

**Using a derived table**

```sql
SELECT *
FROM (
    SELECT
        employee_id,
        full_name,
        salary,
        ROW_NUMBER() OVER (
            ORDER BY salary DESC
        ) AS row_number
    FROM employees
) AS ranked_employees
WHERE row_number <= 3;
```

**Using QUALIFY**

Some database engines support `QUALIFY`, which filters results after window functions are evaluated.

Example:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_number
FROM employees
QUALIFY row_number <= 3;
```

`QUALIFY` is supported by systems such as Snowflake and BigQuery, but is not part of the universally supported SQL syntax. Use a CTE or derived table for broader compatibility.

# 🗁 Top N Records per Group

A common analytical requirement is retrieving the highest-paid employees in each department.

Example:

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC, employee_id
        ) AS row_number
    FROM employees
)
SELECT
    employee_id,
    full_name,
    department_id,
    salary
FROM ranked_employees
WHERE row_number <= 3
ORDER BY department_id, salary DESC;
```

This returns at most three employees per department.

Use `RANK()` instead when all employees tied at the relevant rank must be included.

Use `DENSE_RANK()` when the requirement is based on the top distinct salary levels.

# 🗁 Remove Duplicate Records

Window functions can identify duplicate records.

Example:

```sql
WITH duplicate_records AS (
    SELECT
        customer_id,
        email,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY customer_id
        ) AS row_number
    FROM customers
)
SELECT *
FROM duplicate_records
WHERE row_number > 1;
```

This identifies additional rows sharing an email address.

**Delete duplicates while retaining one record**

PostgreSQL:

```sql
WITH duplicate_records AS (
    SELECT
        customer_id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY customer_id
        ) AS row_number
    FROM customers
)
DELETE FROM customers c
USING duplicate_records d
WHERE c.customer_id = d.customer_id
  AND d.row_number > 1;
```

The example assumes `customer_id` uniquely identifies each row.

Always inspect the rows selected for deletion and ensure the partitioning columns represent the intended definition of a duplicate.

# 🗁 Calculate Month-over-Month Growth

Window functions can compare monthly values with the previous month.

PostgreSQL example:

```sql
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date) AS sales_month,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
),
sales_comparison AS (
    SELECT
        sales_month,
        revenue,
        LAG(revenue) OVER (
            ORDER BY sales_month
        ) AS previous_month_revenue
    FROM monthly_sales
)
SELECT
    sales_month,
    revenue,
    previous_month_revenue,
    ROUND(
        (
            revenue - previous_month_revenue
        ) * 100.0 /
        NULLIF(previous_month_revenue, 0),
        2
    ) AS growth_percentage
FROM sales_comparison
ORDER BY sales_month;
```

The query:

* Aggregates revenue by month.
* Retrieves the previous month's revenue.
* Calculates the percentage change.
* Returns NULL when the previous revenue is zero or unavailable.

If a month has no orders, it will not appear in the initial aggregation. To calculate continuous monthly comparisons, generate a complete calendar series and join the monthly totals to it before applying `LAG()`.

# 🗁 Calculate Year-over-Year Growth

A similar approach can compare annual performance.

PostgreSQL:

```sql
WITH yearly_sales AS (
    SELECT
        EXTRACT(YEAR FROM order_date) AS sales_year,
        SUM(total_amount) AS annual_revenue
    FROM orders
    GROUP BY EXTRACT(YEAR FROM order_date)
),
yearly_comparison AS (
    SELECT
        sales_year,
        annual_revenue,
        LAG(annual_revenue) OVER (
            ORDER BY sales_year
        ) AS previous_year_revenue
    FROM yearly_sales
)
SELECT
    sales_year,
    annual_revenue,
    previous_year_revenue,
    ROUND(
        (
            annual_revenue - previous_year_revenue
        ) * 100.0 /
        NULLIF(previous_year_revenue, 0),
        2
    ) AS year_over_year_growth
FROM yearly_comparison
ORDER BY sales_year;
```

This query calculates year-over-year revenue growth.

# 🗁 Conditional Aggregation with Window Functions

Conditional expressions can be combined with window aggregates.

Example:

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    COUNT(
        CASE
            WHEN salary >= 70000 THEN 1
        END
    ) OVER (
        PARTITION BY department_id
    ) AS high_salary_employee_count
FROM employees;
```

This counts employees earning at least 70,000 within each department while retaining every employee row.

**Conditional running total**

```sql
SELECT
    order_id,
    order_date,
    payment_status,
    total_amount,
    SUM(
        CASE
            WHEN payment_status = 'PAID'
            THEN total_amount
            ELSE 0
        END
    ) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_paid_amount
FROM orders;
```

This calculates the cumulative value of paid orders.

# 🗁 Window Functions with NULL Values

Window functions can encounter NULL values in their input columns.

Important considerations:

* `COUNT(*)` counts rows, including rows containing NULL values.
* `COUNT(column)` counts only non-NULL values.
* `SUM()`, `AVG()`, `MIN()`, and `MAX()` generally ignore NULL inputs.
* `LAG()` and `LEAD()` can return NULL when no preceding or subsequent row exists.
* Ranking functions order NULL values according to database-specific ordering rules or explicit NULL placement.

Example:

```sql
SELECT
    employee_id,
    salary,
    COUNT(*) OVER () AS total_employee_rows,
    COUNT(salary) OVER () AS employees_with_salary,
    AVG(salary) OVER () AS average_salary
FROM employees;
```

To explicitly control NULL ordering where supported:

```sql
SELECT
    employee_id,
    full_name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC NULLS LAST
    ) AS salary_rank
FROM employees;
```

`NULLS FIRST` and `NULLS LAST` syntax support varies by database. SQL Server, for example, generally requires an explicit expression to control NULL placement.

# 🗁 Database Compatibility

Window function support and syntax can differ between database systems and versions.

| Feature | PostgreSQL | MySQL | SQL Server | SQLite |
|---|---|---|---|---|
| ROW_NUMBER | Yes | Yes | Yes | Yes |
| RANK | Yes | Yes | Yes | Yes |
| DENSE_RANK | Yes | Yes | Yes | Yes |
| NTILE | Yes | Yes | Yes | Yes |
| LAG / LEAD | Yes | Yes | Yes | Yes |
| FIRST_VALUE | Yes | Yes | Yes | Yes |
| LAST_VALUE | Yes | Yes | Yes | Yes |
| NTH_VALUE | Yes | Yes | Yes | Yes |
| Aggregate window functions | Yes | Yes | Yes | Yes |
| ROWS / RANGE frames | Yes | Yes | Yes | Yes |
| GROUPS frames | Yes | Yes | Yes | Yes |
| Named windows | Yes | Yes | Limited syntax support | Yes |
| QUALIFY | No | No | No | No |

Check the documentation for the specific database version before relying on a particular feature.

# 🗁 Window Function Evaluation Order

A simplified logical processing sequence for a SELECT statement is:

```mermaid
flowchart TD
    A["FROM and JOIN"] --> B["WHERE"]
    B --> C["GROUP BY"]
    C --> D["HAVING"]
    D --> E["SELECT Expressions"]
    E --> F["Window Function Calculations"]
    F --> G["DISTINCT"]
    G --> H["ORDER BY"]
    H --> I["LIMIT / OFFSET"]
    I --> J["Final Result"]
```

This is a conceptual overview rather than a complete description of every database engine's execution plan.

Window functions are evaluated after filtering and grouping stages, which explains why a CTE, derived table, or `QUALIFY` is needed to filter their results.

# 🗁 Performance Optimization

Window functions can require sorting and partitioning large datasets.

Useful optimization practices include:

* Index columns frequently used for partitioning and ordering when appropriate.
* Avoid unnecessary window calculations.
* Use only the columns required by the query.
* Filter unnecessary records before window calculations when logically correct.
* Use deterministic ordering for row-sensitive calculations.
* Prefer explicit frame definitions for running and moving calculations.
* Avoid sorting large datasets repeatedly when compatible window definitions can be shared.
* Consider pre-aggregating data before applying window functions.
* Inspect execution plans using `EXPLAIN` or the database's equivalent.
* Test performance with realistic data volumes.

**Example index**

```sql
CREATE INDEX idx_employees_department_salary
ON employees (department_id, salary DESC);
```

This index may help queries that partition by department and order by salary. Whether it improves a particular window query depends on the optimizer, table structure, and query plan.

**Inspect the execution plan**

PostgreSQL:

```sql
EXPLAIN
SELECT
    employee_id,
    department_id,
    salary,
    RANK() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Use `EXPLAIN ANALYZE` in PostgreSQL when actual execution statistics are needed. It executes the query.

# 🗁 Common Window Function Mistakes

**Using a window alias in WHERE**

Window function results are not normally available in the same SELECT statement's `WHERE` clause.

Use a CTE or derived table to filter them.

**Forgetting PARTITION BY**

Without `PARTITION BY`, the window function operates across the entire result set.

**Using an incomplete ORDER BY**

If multiple rows have the same ordering value, row-sensitive calculations may produce nondeterministic ordering.

Add a unique tie-breaker when deterministic results are required.

**Confusing RANK and DENSE_RANK**

`RANK()` skips subsequent ranks after ties. `DENSE_RANK()` does not.

**Misunderstanding ROW_NUMBER**

`ROW_NUMBER()` assigns a different number to every row, even when ordering values are equal.

**Incorrect LAST_VALUE frame**

The default frame may not cover the entire partition. Specify `UNBOUNDED FOLLOWING` when the last value of the entire partition is required.

**Unexpected running totals with duplicate ordering values**

Default `RANGE` behavior can include peer rows together. Use an explicit `ROWS` frame with a deterministic ordering when calculations must advance one physical row at a time.

**Assuming ORDER BY inside OVER sorts final results**

Window ordering determines calculation order. Use an outer `ORDER BY` to control result presentation.

**Ignoring NULL behavior**

NULL values can affect ordering, aggregate results, and previous or next row calculations.

**Using a window function when GROUP BY is sufficient**

If the result only needs one row per group, a regular aggregate query may be simpler and more efficient.

# 🗁 Window Function Best Practices

* Choose the correct function for the analytical requirement.
* Use `PARTITION BY` to define independent calculation groups.
* Use `ORDER BY` for ranking and sequential calculations.
* Add unique tie-breakers where deterministic row ordering matters.
* Define explicit frames for running totals and moving averages.
* Understand the differences between `ROWS`, `RANGE`, and `GROUPS`.
* Use CTEs or derived tables to filter window results.
* Use `RANK()` when ties should share positions and `DENSE_RANK()` when ranks should remain consecutive.
* Use `ROW_NUMBER()` for deterministic row selection and deduplication.
* Use `LAG()` and `LEAD()` for comparisons between neighboring rows.
* Avoid unnecessary repeated calculations.
* Review database compatibility before using advanced window features.
* Validate results against known sample data.
* Inspect execution plans for expensive analytical queries.

# 🗁 Window Functions Quick Reference

| Function | Purpose |
|---|---|
| `ROW_NUMBER()` | Assigns unique sequential row numbers |
| `RANK()` | Assigns ranks with gaps after ties |
| `DENSE_RANK()` | Assigns ranks without gaps |
| `NTILE(n)` | Divides ordered rows into buckets |
| `LAG()` | Retrieves a previous row's value |
| `LEAD()` | Retrieves a subsequent row's value |
| `FIRST_VALUE()` | Retrieves the first value in the frame |
| `LAST_VALUE()` | Retrieves the last value in the frame |
| `NTH_VALUE()` | Retrieves a value at a specified position |
| `SUM() OVER()` | Calculates a window sum |
| `AVG() OVER()` | Calculates a window average |
| `COUNT() OVER()` | Counts rows or non-NULL values |
| `MIN() OVER()` | Calculates a window minimum |
| `MAX() OVER()` | Calculates a window maximum |

**Common window patterns**

| Requirement | SQL Pattern |
|---|---|
| Entire result set | `OVER ()` |
| Separate groups | `OVER (PARTITION BY column)` |
| Ordered calculation | `OVER (ORDER BY column)` |
| Ranking within groups | `RANK() OVER (PARTITION BY group_column ORDER BY value DESC)` |
| Running total | `SUM(value) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` |
| Moving average | `AVG(value) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` |
| Previous value | `LAG(value) OVER (ORDER BY date)` |
| Next value | `LEAD(value) OVER (ORDER BY date)` |
| Top N per group | `ROW_NUMBER()` with a CTE |
| Percentage of total | `value * 100.0 / SUM(value) OVER ()` |
| Deduplication | `ROW_NUMBER()` with `PARTITION BY` |

# 🗁 Official Documentation

* [PostgreSQL Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [PostgreSQL Window Function Calls](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
* [MySQL Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html)
* [MySQL Window Function Descriptions](https://dev.mysql.com/doc/refman/8.4/en/window-function-descriptions.html)
* [SQL Server Ranking Functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/ranking-functions-transact-sql)
* [SQL Server OVER Clause](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql)
* [SQLite Window Functions](https://www.sqlite.org/windowfunctions.html)
