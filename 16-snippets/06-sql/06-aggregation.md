# SQL Aggregation

SQL aggregation summarizes multiple rows into meaningful results using aggregate functions.

Aggregate functions are commonly used for calculating totals, averages, minimum and maximum values, and record counts.

They are essential for reporting, analytics, dashboards, financial calculations, and data analysis.

# 🗁 What Is Aggregation?

Aggregation combines values from multiple rows and produces a summarized result.

Consider an `employees` table:

| employee_id | full_name | department_id | salary |
|---|---|---|---:|
| 101 | Alice | 1 | 60000 |
| 102 | Bob | 2 | 45000 |
| 103 | Charlie | 1 | 70000 |
| 104 | David | 3 | 55000 |
| 105 | Emma | 2 | 50000 |

Instead of retrieving every employee record, an aggregate query can calculate the total salary:

```sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

Result:

| total_salary |
|---:|
| 280000 |

Aggregation is particularly useful when the required output is a summary rather than individual records.

# 🗁 Aggregate Functions

SQL provides several built-in aggregate functions.

| Function | Description |
|---|---|
| `COUNT()` | Counts rows or non-NULL values |
| `SUM()` | Calculates the sum of values |
| `AVG()` | Calculates the average |
| `MIN()` | Returns the minimum value |
| `MAX()` | Returns the maximum value |
| `STRING_AGG()` | Combines strings in PostgreSQL and SQL Server |
| `GROUP_CONCAT()` | Combines strings in MySQL and SQLite |
| `ARRAY_AGG()` | Collects values into an array in PostgreSQL |

The availability and exact syntax of certain aggregation functions differ between database systems.

# 🗁 COUNT()

`COUNT()` returns the number of rows or non-NULL values.

**Count all rows**

```sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

Result:

| total_employees |
|---:|
| 5 |

`COUNT(*)` counts every row, including rows containing NULL values.

**Count non-NULL values**

```sql
SELECT COUNT(salary) AS employees_with_salary
FROM employees;
```

This counts only rows where `salary` is not NULL.

**Count distinct values**

```sql
SELECT COUNT(DISTINCT department_id) AS total_departments
FROM employees;
```

This counts the number of distinct non-NULL department IDs represented in the employee table.

**Count with conditions**

```sql
SELECT COUNT(*) AS high_salary_employees
FROM employees
WHERE salary > 50000;
```

**Count multiple categories using CASE**

```sql
SELECT
    COUNT(CASE
        WHEN salary >= 60000 THEN 1
    END) AS high_salary_count,

    COUNT(CASE
        WHEN salary < 60000 THEN 1
    END) AS regular_salary_count
FROM employees;
```

**Count using FILTER**

PostgreSQL supports the `FILTER` clause:

```sql
SELECT
    COUNT(*) FILTER (WHERE salary >= 60000) AS high_salary_count,
    COUNT(*) FILTER (WHERE salary < 60000) AS regular_salary_count
FROM employees;
```

# 🗁 SUM()

`SUM()` calculates the total of numeric values.

Syntax:

```sql
SELECT SUM(column_name)
FROM table_name;
```

Example:

```sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

**Sum with conditions**

```sql
SELECT SUM(salary) AS engineering_salary
FROM employees
WHERE department_id = 1;
```

**Sum multiple columns through expressions**

```sql
SELECT
    SUM(quantity * unit_price) AS total_revenue
FROM order_items;
```

**Conditional sum**

```sql
SELECT
    SUM(CASE
        WHEN department_id = 1 THEN salary
        ELSE 0
    END) AS engineering_salary,

    SUM(CASE
        WHEN department_id = 2 THEN salary
        ELSE 0
    END) AS marketing_salary
FROM employees;
```

`SUM()` ignores NULL values. If there are no non-NULL values to aggregate, it returns NULL.

Use `COALESCE()` when a zero result is required:

```sql
SELECT COALESCE(SUM(salary), 0) AS total_salary
FROM employees;
```

# 🗁 AVG()

`AVG()` calculates the arithmetic mean of numeric values.

Formula:

$$
\text{Average} = \frac{\text{Sum of Values}}{\text{Number of Non-NULL Values}}
$$

Example:

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

**Average by condition**

```sql
SELECT AVG(salary) AS engineering_average
FROM employees
WHERE department_id = 1;
```

**Average with rounding**

```sql
SELECT ROUND(AVG(salary), 2) AS average_salary
FROM employees;
```

**Average with multiple conditions**

```sql
SELECT AVG(salary) AS senior_employee_average
FROM employees
WHERE department_id = 1
  AND salary >= 60000;
```

`AVG()` ignores NULL values. Its return type and precision depend on the database and input data types.

# 🗁 MIN()

`MIN()` returns the smallest value in a column or expression.

Example:

```sql
SELECT MIN(salary) AS minimum_salary
FROM employees;
```

**Find the earliest order**

```sql
SELECT MIN(order_date) AS first_order_date
FROM orders;
```

**Find the lowest-priced product**

```sql
SELECT MIN(price) AS lowest_price
FROM products;
```

`MIN()` can also operate on dates, timestamps, and comparable string values according to database collation rules.

# 🗁 MAX()

`MAX()` returns the largest value in a column or expression.

Example:

```sql
SELECT MAX(salary) AS maximum_salary
FROM employees;
```

**Find the latest order**

```sql
SELECT MAX(order_date) AS latest_order_date
FROM orders;
```

**Find the highest-priced product**

```sql
SELECT MAX(price) AS highest_price
FROM products;
```

Like `MIN()`, `MAX()` ignores NULL values.

# 🗁 GROUP BY

`GROUP BY` divides rows into groups based on one or more columns.

Aggregate functions then calculate a result for each group.

Syntax:

```sql
SELECT
    column_name,
    aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

**Count employees by department**

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

Result:

| department_id | employee_count |
|---|---:|
| 1 | 2 |
| 2 | 2 |
| 3 | 1 |

**Calculate total salary by department**

```sql
SELECT
    department_id,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department_id;
```

**Calculate average salary by department**

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

**Find minimum and maximum salary by department**

```sql
SELECT
    department_id,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees
GROUP BY department_id;
```

# 🗁 GROUP BY Multiple Columns

Multiple columns can be used to create more detailed groups.

Example:

```sql
SELECT
    department_id,
    employment_status,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary
FROM employees
GROUP BY
    department_id,
    employment_status;
```

This produces one result for each distinct combination of department and employment status.

Consider a `sales` table:

| sale_id | region | product | amount |
|---|---|---|---:|
| 1 | North | Laptop | 50000 |
| 2 | South | Laptop | 45000 |
| 3 | North | Phone | 20000 |
| 4 | South | Phone | 25000 |
| 5 | North | Laptop | 30000 |

Calculate sales by region and product:

```sql
SELECT
    region,
    product,
    SUM(amount) AS total_sales
FROM sales
GROUP BY
    region,
    product;
```

Result:

| region | product | total_sales |
|---|---|---:|
| North | Laptop | 80000 |
| North | Phone | 20000 |
| South | Laptop | 45000 |
| South | Phone | 25000 |

# 🗁 GROUP BY with Expressions

Grouping can use expressions and calculated values.

**Group by year**

PostgreSQL:

```sql
SELECT
    EXTRACT(YEAR FROM order_date) AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY EXTRACT(YEAR FROM order_date);
```

MySQL:

```sql
SELECT
    YEAR(order_date) AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY YEAR(order_date);
```

SQL Server:

```sql
SELECT
    YEAR(order_date) AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY YEAR(order_date);
```

SQLite:

```sql
SELECT
    strftime('%Y', order_date) AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY strftime('%Y', order_date);
```

**Group by a CASE expression**

```sql
SELECT
    CASE
        WHEN salary >= 70000 THEN 'High'
        WHEN salary >= 40000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category,
    COUNT(*) AS employee_count
FROM employees
GROUP BY
    CASE
        WHEN salary >= 70000 THEN 'High'
        WHEN salary >= 40000 THEN 'Medium'
        ELSE 'Low'
    END;
```

This groups employees into salary categories.

# 🗁 WHERE with Aggregation

`WHERE` filters individual rows before grouping and aggregation.

Example:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
WHERE employment_status = 'ACTIVE'
GROUP BY department_id;
```

Only active employees participate in the aggregation.

Another example:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 30000
GROUP BY department_id;
```

The database first filters employees with salaries greater than 30,000, then counts the remaining employees in each department.

# 🗁 HAVING

`HAVING` filters groups after aggregation.

Syntax:

```sql
SELECT
    column_name,
    aggregate_function(column_name)
FROM table_name
GROUP BY column_name
HAVING aggregate_condition;
```

**Departments with more than one employee**

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 1;
```

**Departments with average salary above 50,000**

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

**Combine WHERE and HAVING**

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary
FROM employees
WHERE employment_status = 'ACTIVE'
GROUP BY department_id
HAVING COUNT(*) >= 2;
```

The query:

* Filters inactive employees using WHERE.
* Groups the remaining employees by department.
* Calculates employee counts and average salaries.
* Retains departments with at least two active employees.

# 🗁 WHERE vs HAVING

| Feature | WHERE | HAVING |
|---|---|---|
| Purpose | Filters individual rows | Filters groups |
| Execution stage | Before grouping | After grouping |
| Aggregate conditions | Cannot directly filter using aggregate functions | Can filter using aggregate functions |
| Used without GROUP BY | Yes | Yes, where supported |
| Typical use | Filter records by status or date | Filter groups by count or average |

Example using WHERE:

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

Example using HAVING:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

# 🗁 DISTINCT with Aggregation

`DISTINCT` removes duplicate values before an aggregate function processes them.

**Count unique departments**

```sql
SELECT COUNT(DISTINCT department_id) AS department_count
FROM employees;
```

**Sum unique values**

```sql
SELECT SUM(DISTINCT amount) AS unique_amount_total
FROM payments;
```

**Average unique values**

```sql
SELECT AVG(DISTINCT salary) AS unique_salary_average
FROM employees;
```

`DISTINCT` inside an aggregate applies to that aggregate's input values. It does not remove duplicate rows from the entire query result.

Be careful with `SUM(DISTINCT amount)`: two legitimate transactions with the same amount will contribute only once.

# 🗁 Aggregate Functions and NULL

Most aggregate functions ignore NULL values.

Consider:

| employee_id | salary |
|---|---:|
| 101 | 50000 |
| 102 | 60000 |
| 103 | NULL |
| 104 | 70000 |

Queries:

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(salary) AS non_null_salaries,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees;
```

Result:

| total_rows | non_null_salaries | total_salary | average_salary | minimum_salary | maximum_salary |
|---:|---:|---:|---:|---:|---:|
| 4 | 3 | 180000 | 60000 | 50000 | 70000 |

Important behavior:

* `COUNT(*)` counts all rows.
* `COUNT(column)` counts non-NULL values.
* `SUM(column)` ignores NULL values.
* `AVG(column)` ignores NULL values.
* `MIN(column)` ignores NULL values.
* `MAX(column)` ignores NULL values.

When no non-NULL values are available, `SUM()`, `AVG()`, `MIN()`, and `MAX()` generally return NULL.

Use `COALESCE()` to provide a fallback:

```sql
SELECT
    COALESCE(SUM(salary), 0) AS total_salary
FROM employees;
```

# 🗁 Conditional Aggregation

Conditional aggregation calculates multiple summaries using different conditions in one query.

`CASE` is commonly used inside aggregate functions.

Example:

```sql
SELECT
    COUNT(*) AS total_employees,

    SUM(CASE
        WHEN employment_status = 'ACTIVE' THEN 1
        ELSE 0
    END) AS active_employees,

    SUM(CASE
        WHEN employment_status = 'INACTIVE' THEN 1
        ELSE 0
    END) AS inactive_employees
FROM employees;
```

**Conditional revenue calculation**

```sql
SELECT
    SUM(CASE
        WHEN payment_status = 'PAID' THEN amount
        ELSE 0
    END) AS paid_amount,

    SUM(CASE
        WHEN payment_status = 'PENDING' THEN amount
        ELSE 0
    END) AS pending_amount
FROM payments;
```

**Conditional averages**

```sql
SELECT
    AVG(CASE
        WHEN department_id = 1 THEN salary
    END) AS engineering_average,

    AVG(CASE
        WHEN department_id = 2 THEN salary
    END) AS marketing_average
FROM employees;
```

When the condition does not match, the implicit NULL is ignored by AVG.

# 🗁 FILTER Clause

The `FILTER` clause applies a condition to an individual aggregate function.

PostgreSQL example:

```sql
SELECT
    COUNT(*) AS total_employees,

    COUNT(*) FILTER (
        WHERE employment_status = 'ACTIVE'
    ) AS active_employees,

    COUNT(*) FILTER (
        WHERE employment_status = 'INACTIVE'
    ) AS inactive_employees,

    AVG(salary) FILTER (
        WHERE department_id = 1
    ) AS engineering_average
FROM employees;
```

This allows several independently filtered aggregate calculations in one query.

**Database compatibility**

* PostgreSQL supports aggregate `FILTER`.
* SQLite supports aggregate `FILTER` in modern versions.
* MySQL commonly uses conditional aggregation with `CASE`.
* SQL Server commonly uses conditional aggregation with `CASE`.
* Oracle supports conditional aggregation with `CASE`.

# 🗁 STRING_AGG()

String aggregation combines multiple string values into one result.

The function name and syntax vary between database systems.

**PostgreSQL**

```sql
SELECT
    department_id,
    STRING_AGG(full_name, ', ' ORDER BY full_name) AS employees
FROM employees
GROUP BY department_id;
```

**SQL Server**

```sql
SELECT
    department_id,
    STRING_AGG(full_name, ', ')
        WITHIN GROUP (ORDER BY full_name) AS employees
FROM employees
GROUP BY department_id;
```

**MySQL**

```sql
SELECT
    department_id,
    GROUP_CONCAT(
        full_name
        ORDER BY full_name
        SEPARATOR ', '
    ) AS employees
FROM employees
GROUP BY department_id;
```

**SQLite**

```sql
SELECT
    department_id,
    group_concat(full_name, ', ') AS employees
FROM employees
GROUP BY department_id;
```

String aggregation is useful for producing compact summaries, such as employee names, product lists, and category labels.

Specify ordering when a deterministic concatenation order is required.

# 🗁 ARRAY_AGG()

`ARRAY_AGG()` collects values into an array.

PostgreSQL example:

```sql
SELECT
    department_id,
    ARRAY_AGG(full_name ORDER BY full_name) AS employees
FROM employees
GROUP BY department_id;
```

Example result:

| department_id | employees |
|---|---|
| 1 | {Alice, Charlie} |
| 2 | {Bob, Emma} |
| 3 | {David} |

Arrays can be useful when an application needs grouped values without converting them into a delimited string.

The function is database-specific; use the equivalent collection or JSON aggregation functionality when working with other engines.

# 🗁 Multiple Aggregate Functions

A single query can calculate several aggregate values simultaneously.

```sql
SELECT
    COUNT(*) AS employee_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees;
```

**Department summary**

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count,
    SUM(salary) AS total_salary,
    ROUND(AVG(salary), 2) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees
GROUP BY department_id;
```

This pattern is useful for management reports and dashboard metrics.

# 🗁 Aggregation with JOINs

Aggregate functions can summarize data across related tables.

Consider:

* `customers`
* `orders`
* `order_items`

**Total orders per customer**

```sql
SELECT
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.customer_name;
```

LEFT JOIN preserves customers who have not placed orders.

**Total revenue per customer**

```sql
SELECT
    c.customer_id,
    c.customer_name,
    COALESCE(
        SUM(oi.quantity * oi.unit_price),
        0
    ) AS total_revenue
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
LEFT JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY
    c.customer_id,
    c.customer_name;
```

**Count products per category**

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS product_count
FROM categories c
LEFT JOIN products p
    ON c.category_id = p.category_id
GROUP BY
    c.category_id,
    c.category_name;
```

When multiple one-to-many relationships are joined together, rows can multiply and inflate aggregate results. Consider pre-aggregating each relationship separately before joining the summaries.

# 🗁 Aggregation with CTEs

CTEs make complex aggregation queries easier to organize.

Example:

```sql
WITH department_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        SUM(salary) AS total_salary,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    d.department_name,
    ds.employee_count,
    ds.total_salary,
    ds.average_salary
FROM department_summary ds
INNER JOIN departments d
    ON ds.department_id = d.department_id;
```

The CTE calculates department-level metrics. The outer query adds department names.

# 🗁 Aggregation with Window Functions

Aggregate functions can also operate as window functions using the `OVER` clause.

Unlike ordinary grouped aggregation, window aggregation preserves individual rows.

**Total salary alongside every employee**

```sql
SELECT
    employee_id,
    full_name,
    salary,
    SUM(salary) OVER () AS company_total_salary
FROM employees;
```

Every employee row includes the company-wide salary total.

**Department-level totals**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    SUM(salary) OVER (
        PARTITION BY department_id
    ) AS department_total_salary
FROM employees;
```

**Department average salary**

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_average_salary
FROM employees;
```

**Running total**

```sql
SELECT
    order_id,
    order_date,
    amount,
    SUM(amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

The explicit window frame defines how rows contribute to the running total.

Window functions are particularly useful for analytical queries where both detailed records and aggregated metrics are needed.

# 🗁 GROUPING SETS

`GROUPING SETS` calculates multiple grouping combinations in a single query.

PostgreSQL and SQL Server support this feature.

Example:

```sql
SELECT
    department_id,
    employment_status,
    COUNT(*) AS employee_count
FROM employees
GROUP BY GROUPING SETS (
    (department_id),
    (employment_status),
    ()
);
```

This produces:

* Employee counts by department.
* Employee counts by employment status.
* A grand total across all employees.

The empty grouping set `()` calculates the grand total.

# 🗁 ROLLUP

`ROLLUP` generates hierarchical subtotals and a grand total.

Example:

```sql
SELECT
    region,
    product,
    SUM(amount) AS total_sales
FROM sales
GROUP BY ROLLUP (region, product);
```

This generates:

* Sales by region and product.
* Subtotals for each region.
* A grand total across all regions.

**ROLLUP hierarchy**

```mermaid id="8s2t0d"
flowchart TD
    A["All Sales"] --> B["North Total"]
    A --> C["South Total"]
    B --> D["North Laptop"]
    B --> E["North Phone"]
    C --> F["South Laptop"]
    C --> G["South Phone"]
```

Rows containing NULL in grouping columns can represent subtotal levels rather than actual NULL values. Use `GROUPING()` where supported to distinguish these cases.

# 🗁 CUBE

`CUBE` generates aggregates for every combination of the specified grouping columns.

Example:

```sql
SELECT
    region,
    product,
    SUM(amount) AS total_sales
FROM sales
GROUP BY CUBE (region, product);
```

For two columns, it generates:

* Region and product combinations.
* Region subtotals.
* Product subtotals.
* A grand total.

CUBE can generate many grouping combinations. For `n` grouping columns, the number of grouping sets is:

$$
2^n
$$

Use it carefully when the number of grouping columns becomes large.

# 🗁 GROUPING()

`GROUPING()` identifies whether a NULL grouping value represents a subtotal generated by `ROLLUP`, `CUBE`, or `GROUPING SETS`.

Example:

```sql
SELECT
    region,
    product,
    SUM(amount) AS total_sales,
    GROUPING(region) AS region_is_total,
    GROUPING(product) AS product_is_total
FROM sales
GROUP BY ROLLUP (region, product);
```

A return value of `1` indicates that the column was aggregated away for that grouping row. A return value of `0` indicates that the column participates in that grouping level.

This makes subtotal reporting more reliable when source data itself contains NULL values.

# 🗁 Aggregation Execution Order

A simplified logical processing order for a grouped SELECT query is:

```mermaid id="pkm6g9"
flowchart TD
    A["FROM and JOIN"] --> B["WHERE"]
    B --> C["GROUP BY"]
    C --> D["Aggregate Functions"]
    D --> E["HAVING"]
    E --> F["SELECT"]
    F --> G["DISTINCT"]
    G --> H["ORDER BY"]
    H --> I["LIMIT / OFFSET"]
```

This is a logical model, not a guarantee of the physical execution order chosen by the database optimizer.

# 🗁 Practical Aggregation Examples

**Total number of customers**

```sql
SELECT COUNT(*) AS total_customers
FROM customers;
```

**Total revenue**

```sql
SELECT
    COALESCE(SUM(quantity * unit_price), 0) AS total_revenue
FROM order_items;
```

**Average order value**

```sql
SELECT
    AVG(order_total) AS average_order_value
FROM (
    SELECT
        order_id,
        SUM(quantity * unit_price) AS order_total
    FROM order_items
    GROUP BY order_id
) order_totals;
```

**Highest-selling product**

```sql
SELECT
    p.product_id,
    p.product_name,
    SUM(oi.quantity) AS units_sold
FROM products p
INNER JOIN order_items oi
    ON p.product_id = oi.product_id
GROUP BY
    p.product_id,
    p.product_name
ORDER BY units_sold DESC
LIMIT 1;
```

`LIMIT` is supported by PostgreSQL, MySQL, and SQLite. SQL Server uses `TOP` or `OFFSET ... FETCH`.

**Departments with at least five employees**

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) >= 5;
```

**Monthly revenue**

PostgreSQL:

```sql
SELECT
    DATE_TRUNC('month', order_date) AS sales_month,
    SUM(amount) AS monthly_revenue
FROM orders
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY sales_month;
```

MySQL:

```sql
SELECT
    DATE_FORMAT(order_date, '%Y-%m') AS sales_month,
    SUM(amount) AS monthly_revenue
FROM orders
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
ORDER BY sales_month;
```

SQL Server:

```sql
SELECT
    DATEFROMPARTS(
        YEAR(order_date),
        MONTH(order_date),
        1
    ) AS sales_month,
    SUM(amount) AS monthly_revenue
FROM orders
GROUP BY
    YEAR(order_date),
    MONTH(order_date)
ORDER BY sales_month;
```

SQLite:

```sql
SELECT
    strftime('%Y-%m', order_date) AS sales_month,
    SUM(amount) AS monthly_revenue
FROM orders
GROUP BY strftime('%Y-%m', order_date)
ORDER BY sales_month;
```

**Customers with more than three orders**

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 3;
```

**Daily transaction totals**

```sql
SELECT
    DATE(transaction_date) AS transaction_day,
    COUNT(*) AS transaction_count,
    SUM(amount) AS daily_total
FROM transactions
GROUP BY DATE(transaction_date)
ORDER BY transaction_day;
```

Date extraction and conversion functions differ across database engines. Adapt the expression to the target database.

# 🗁 Common Aggregation Mistakes

**Selecting non-grouped columns**

Incorrect in standard SQL:

```sql
SELECT
    department_id,
    full_name,
    AVG(salary)
FROM employees
GROUP BY department_id;
```

`full_name` is neither grouped nor aggregated.

Correct:

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

Alternatively, include `full_name` in the grouping when the intended result requires employee-level groups.

Some databases permit non-standard behavior under particular configurations, but relying on it can produce ambiguous results.

**Using WHERE with aggregate functions**

Incorrect:

```sql
SELECT department_id, COUNT(*)
FROM employees
WHERE COUNT(*) > 5
GROUP BY department_id;
```

Correct:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

**Confusing COUNT(*) and COUNT(column)**

`COUNT(*)` counts rows, while `COUNT(column)` ignores NULL values.

Choose the expression according to what needs to be counted.

**Ignoring NULL behavior**

`SUM()` and `AVG()` ignore NULL values. Understand whether missing values should be excluded or treated as zero.

**Using DISTINCT unnecessarily**

`SUM(DISTINCT amount)` may produce an incorrect business total when different records legitimately contain the same amount.

**Aggregating after an incorrect JOIN**

Joining multiple one-to-many relationships can multiply rows and inflate totals.

Aggregate each relationship separately when needed.

**Using SELECT aliases incorrectly**

Alias visibility in `GROUP BY` and `HAVING` varies across database systems. For portable SQL, repeat the grouping expression or use a CTE or derived table.

**Forgetting GROUP BY columns**

Every selected non-aggregated expression generally needs to be included in the grouping criteria, subject to database-specific functional-dependency rules.

# 🗁 Aggregation Performance Best Practices

* Filter unnecessary rows before aggregation.
* Create indexes that support frequently used filtering and grouping patterns.
* Avoid unnecessary columns in GROUP BY.
* Aggregate at the appropriate level of detail.
* Avoid unnecessary DISTINCT operations.
* Check for row multiplication caused by JOINs.
* Use CTEs or derived tables to separate complex calculations.
* Consider materialized views for expensive, frequently repeated summaries.
* Use partitioning when large datasets have suitable partition keys.
* Review execution plans for expensive aggregate queries.
* Keep database statistics updated.
* Use appropriate numeric precision for financial calculations.
* Avoid converting large indexed columns inside filtering expressions when a range condition can be used.
* Benchmark queries using realistic data volumes.

# 🗁 Aggregation Quick Reference

| Requirement | SQL Pattern |
|---|---|
| Count rows | `COUNT(*)` |
| Count non-NULL values | `COUNT(column)` |
| Count unique values | `COUNT(DISTINCT column)` |
| Calculate total | `SUM(column)` |
| Calculate average | `AVG(column)` |
| Find minimum | `MIN(column)` |
| Find maximum | `MAX(column)` |
| Group records | `GROUP BY column` |
| Filter individual rows | `WHERE condition` |
| Filter aggregated groups | `HAVING condition` |
| Conditional count | `COUNT(CASE WHEN condition THEN 1 END)` |
| Conditional sum | `SUM(CASE WHEN condition THEN value ELSE 0 END)` |
| PostgreSQL conditional aggregate | `COUNT(*) FILTER (WHERE condition)` |
| Running total | `SUM(column) OVER (ORDER BY column)` |
| Group values as strings | `STRING_AGG()` or `GROUP_CONCAT()` |
| Group values as arrays | `ARRAY_AGG()` |
| Hierarchical subtotals | `ROLLUP` |
| All grouping combinations | `CUBE` |
| Multiple grouping levels | `GROUPING SETS` |

# 🗁 Official Documentation

* [PostgreSQL Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
* [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
* [MySQL GROUP BY Optimization](https://dev.mysql.com/doc/refman/8.4/en/group-by-optimization.html)
* [SQL Server Aggregate Functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/aggregate-functions-transact-sql)
* [SQL Server SELECT GROUP BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql)
* [SQLite Aggregate Functions](https://www.sqlite.org/lang_aggfunc.html)
* [Oracle Aggregate Functions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Aggregate-Functions.html)
