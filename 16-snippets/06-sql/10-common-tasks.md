# SQL Common Tasks

This document provides practical SQL patterns for frequently encountered database operations.

It covers common tasks involving:

* Searching, filtering, and sorting records.
* Finding duplicate and missing records.
* Retrieving the latest and highest-value records.
* Working with dates, strings, and numeric values.
* Combining and comparing datasets.
* Generating reports and summaries.
* Managing related records.
* Performing safe updates and deletions.
* Handling pagination and bulk operations.

Examples primarily use PostgreSQL-compatible SQL. Database-specific differences are identified where relevant.

# 🗁 Sample Database Structure

The examples use the following tables:

**employees**

| Column | Data type | Description |
|---|---|---|
| employee_id | INTEGER | Primary key |
| full_name | VARCHAR | Employee name |
| email | VARCHAR | Employee email |
| department_id | INTEGER | Department reference |
| salary | DECIMAL | Employee salary |
| manager_id | INTEGER | Manager reference |
| hire_date | DATE | Employment start date |
| created_at | TIMESTAMP | Record creation time |
| updated_at | TIMESTAMP | Last update time |

**departments**

| Column | Data type | Description |
|---|---|---|
| department_id | INTEGER | Primary key |
| department_name | VARCHAR | Department name |

**customers**

| Column | Data type | Description |
|---|---|---|
| customer_id | INTEGER | Primary key |
| full_name | VARCHAR | Customer name |
| email | VARCHAR | Customer email |
| city | VARCHAR | Customer city |
| created_at | TIMESTAMP | Registration time |

**orders**

| Column | Data type | Description |
|---|---|---|
| order_id | INTEGER | Primary key |
| customer_id | INTEGER | Customer reference |
| order_date | TIMESTAMP | Order date |
| total_amount | DECIMAL | Order amount |
| status | VARCHAR | Order status |

**order_items**

| Column | Data type | Description |
|---|---|---|
| order_item_id | INTEGER | Primary key |
| order_id | INTEGER | Order reference |
| product_id | INTEGER | Product reference |
| quantity | INTEGER | Purchased quantity |
| unit_price | DECIMAL | Price per unit |

# 🗁 Find All Records

Retrieve every row from a table.

```sql
SELECT *
FROM employees;
```

Retrieve specific columns:

```sql
SELECT
    employee_id,
    full_name,
    email,
    salary
FROM employees;
```

Prefer selecting required columns instead of using `SELECT *` in application code and production queries.

# 🗁 Find Records with Conditions

Use `WHERE` to filter records.

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

Multiple conditions:

```sql
SELECT *
FROM employees
WHERE department_id = 2
  AND salary >= 60000;
```

Use `IN` for multiple possible values:

```sql
SELECT *
FROM employees
WHERE department_id IN (1, 2, 3);
```

Use `BETWEEN` for a range:

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 40000 AND 80000;
```

Use `LIKE` for pattern matching:

```sql
SELECT *
FROM employees
WHERE full_name LIKE 'A%';
```

Use `ILIKE` in PostgreSQL for case-insensitive pattern matching:

```sql
SELECT *
FROM employees
WHERE full_name ILIKE 'a%';
```

# 🗁 Find Records with NULL Values

Find records where a column has no value:

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

Find records where a column has a value:

```sql
SELECT *
FROM employees
WHERE manager_id IS NOT NULL;
```

Do not use equality comparisons with NULL.

Incorrect:

```sql
SELECT *
FROM employees
WHERE manager_id = NULL;
```

Correct:

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

# 🗁 Sort Records

Sort records in ascending order:

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

Sort records in descending order:

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

Sort by multiple columns:

```sql
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
```

Control NULL placement in PostgreSQL:

```sql
SELECT *
FROM employees
ORDER BY salary DESC NULLS LAST;
```

# 🗁 Find the First N Records

Retrieve the five highest-paid employees:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
ORDER BY salary DESC, employee_id
LIMIT 5;
```

Retrieve the ten most recent orders:

```sql
SELECT *
FROM orders
ORDER BY order_date DESC, order_id DESC
LIMIT 10;
```

`LIMIT` is supported by PostgreSQL, MySQL, and SQLite. SQL Server uses `TOP` or `OFFSET ... FETCH`.

# 🗁 Find the Highest and Lowest Values

Find the highest salary:

```sql
SELECT MAX(salary) AS highest_salary
FROM employees;
```

Find the lowest salary:

```sql
SELECT MIN(salary) AS lowest_salary
FROM employees;
```

Find the highest-paid employee:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
ORDER BY salary DESC, employee_id
LIMIT 1;
```

Find the lowest-paid employee:

```sql
SELECT
    employee_id,
    full_name,
    salary
FROM employees
ORDER BY salary ASC, employee_id
LIMIT 1;
```

# 🗁 Find the Second-Highest Salary

Using a subquery:

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

This returns the second-highest distinct salary.

Using `DENSE_RANK()`:

```sql
WITH ranked_salaries AS (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT DISTINCT salary
FROM ranked_salaries
WHERE salary_rank = 2;
```

To retrieve every employee earning the second-highest distinct salary:

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        full_name,
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT
    employee_id,
    full_name,
    salary
FROM ranked_employees
WHERE salary_rank = 2;
```

# 🗁 Find the Nth-Highest Salary

Use `DENSE_RANK()` to retrieve the Nth-highest distinct salary.

```sql
WITH ranked_salaries AS (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT DISTINCT salary
FROM ranked_salaries
WHERE salary_rank = 3;
```

This example retrieves the third-highest distinct salary.

To make the rank configurable, use a parameter:

```sql
WITH ranked_salaries AS (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT DISTINCT salary
FROM ranked_salaries
WHERE salary_rank = :rank_number;
```

`:rank_number` represents a parameter placeholder used by some database libraries and SQL tools. Placeholder syntax varies by driver.

# 🗁 Find the Highest Salary in Each Department

```sql
SELECT
    department_id,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department_id;
```

Retrieve the employee details:

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary,
        RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT
    employee_id,
    full_name,
    department_id,
    salary
FROM ranked_employees
WHERE salary_rank = 1;
```

Using `RANK()` includes all employees tied for the highest salary.

# 🗁 Find Top N Employees per Department

Retrieve the three highest-paid employees in each department:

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

Use `RANK()` or `DENSE_RANK()` instead of `ROW_NUMBER()` when tied salaries should share a ranking position.

# 🗁 Find Duplicate Records

Find duplicate email addresses:

```sql
SELECT
    email,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

Find duplicate names:

```sql
SELECT
    full_name,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY full_name
HAVING COUNT(*) > 1;
```

Find duplicate combinations:

```sql
SELECT
    full_name,
    email,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY full_name, email
HAVING COUNT(*) > 1;
```

These examples group NULL values together when evaluating duplicate groups.

# 🗁 Find Duplicate Rows with Their IDs

Use `ROW_NUMBER()` to identify individual duplicate records.

```sql
WITH duplicate_customers AS (
    SELECT
        customer_id,
        full_name,
        email,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY customer_id
        ) AS row_number
    FROM customers
)
SELECT *
FROM duplicate_customers
WHERE row_number > 1;
```

This query treats matching email values as duplicates and retains the first record according to `customer_id`.

If NULL emails should not be considered duplicates:

```sql
WITH duplicate_customers AS (
    SELECT
        customer_id,
        full_name,
        email,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY customer_id
        ) AS row_number
    FROM customers
    WHERE email IS NOT NULL
)
SELECT *
FROM duplicate_customers
WHERE row_number > 1;
```

# 🗁 Delete Duplicate Records

PostgreSQL example:

```sql
WITH duplicate_customers AS (
    SELECT
        customer_id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY customer_id
        ) AS row_number
    FROM customers
    WHERE email IS NOT NULL
)
DELETE FROM customers c
USING duplicate_customers d
WHERE c.customer_id = d.customer_id
  AND d.row_number > 1;
```

The query retains one record for each non-NULL email value.

Before deleting duplicates, inspect the selected records:

```sql
WITH duplicate_customers AS (
    SELECT
        customer_id,
        full_name,
        email,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY customer_id
        ) AS row_number
    FROM customers
    WHERE email IS NOT NULL
)
SELECT *
FROM duplicate_customers
WHERE row_number > 1;
```

Use a transaction when the deletion needs to be reviewed before committing.

```sql
BEGIN;

-- Execute the duplicate deletion query here.

-- Inspect the affected data before deciding.
ROLLBACK;

-- Use COMMIT instead of ROLLBACK after verification.
```

# 🗁 Find Records Created Today

PostgreSQL:

```sql
SELECT *
FROM orders
WHERE order_date >= CURRENT_DATE
  AND order_date < CURRENT_DATE + INTERVAL '1 day';
```

This uses a half-open time range and includes all timestamps from the start of today up to, but not including, tomorrow.

The exact meaning of today depends on the database session time zone and the data's time-zone conventions.

# 🗁 Find Records Created Yesterday

PostgreSQL:

```sql
SELECT *
FROM orders
WHERE order_date >= CURRENT_DATE - INTERVAL '1 day'
  AND order_date < CURRENT_DATE;
```

This retrieves orders created during the previous calendar day.

# 🗁 Find Records from the Last Seven Days

```sql
SELECT *
FROM orders
WHERE order_date >= CURRENT_TIMESTAMP - INTERVAL '7 days'
ORDER BY order_date DESC;
```

This retrieves records from the previous seven days relative to the current timestamp.

# 🗁 Find Records from the Current Month

PostgreSQL:

```sql
SELECT *
FROM orders
WHERE order_date >= DATE_TRUNC('month', CURRENT_DATE)
  AND order_date < DATE_TRUNC('month', CURRENT_DATE)
      + INTERVAL '1 month';
```

Using a range condition allows an ordinary index on `order_date` to be considered by the query planner.

# 🗁 Find Records from the Previous Month

```sql
SELECT *
FROM orders
WHERE order_date >= DATE_TRUNC('month', CURRENT_DATE)
      - INTERVAL '1 month'
  AND order_date < DATE_TRUNC('month', CURRENT_DATE);
```

This retrieves orders from the previous calendar month.

# 🗁 Find Records from the Current Year

```sql
SELECT *
FROM orders
WHERE order_date >= DATE_TRUNC('year', CURRENT_DATE)
  AND order_date < DATE_TRUNC('year', CURRENT_DATE)
      + INTERVAL '1 year';
```

This retrieves records from the current calendar year.

# 🗁 Find Records Between Two Dates

```sql
SELECT *
FROM orders
WHERE order_date >= TIMESTAMP '2026-01-01 00:00:00'
  AND order_date < TIMESTAMP '2026-02-01 00:00:00';
```

This retrieves records during January 2026.

For timestamp columns, prefer half-open intervals:

* Inclusive start.
* Exclusive end.

This avoids problems caused by fractional seconds and differing timestamp precision.

# 🗁 Extract Date Components

PostgreSQL:

```sql
SELECT
    order_id,
    order_date,
    EXTRACT(YEAR FROM order_date) AS order_year,
    EXTRACT(MONTH FROM order_date) AS order_month,
    EXTRACT(DAY FROM order_date) AS order_day
FROM orders;
```

Extract the hour:

```sql
SELECT
    order_id,
    EXTRACT(HOUR FROM order_date) AS order_hour
FROM orders;
```

Extract the weekday:

```sql
SELECT
    order_id,
    EXTRACT(DOW FROM order_date) AS weekday_number
FROM orders;
```

PostgreSQL `DOW` uses Sunday as 0 and Saturday as 6. Weekday numbering varies across database systems.

# 🗁 Group Records by Date

Group orders by calendar date:

```sql
SELECT
    CAST(order_date AS DATE) AS order_day,
    COUNT(*) AS total_orders,
    SUM(total_amount) AS daily_revenue
FROM orders
GROUP BY CAST(order_date AS DATE)
ORDER BY order_day;
```

PostgreSQL alternative:

```sql
SELECT
    DATE_TRUNC('day', order_date) AS order_day,
    COUNT(*) AS total_orders,
    SUM(total_amount) AS daily_revenue
FROM orders
GROUP BY DATE_TRUNC('day', order_date)
ORDER BY order_day;
```

# 🗁 Group Records by Month

PostgreSQL:

```sql
SELECT
    DATE_TRUNC('month', order_date) AS order_month,
    COUNT(*) AS total_orders,
    SUM(total_amount) AS monthly_revenue
FROM orders
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY order_month;
```

This is useful for monthly revenue reports and business dashboards.

# 🗁 Group Records by Year

```sql
SELECT
    EXTRACT(YEAR FROM order_date) AS order_year,
    COUNT(*) AS total_orders,
    SUM(total_amount) AS annual_revenue
FROM orders
GROUP BY EXTRACT(YEAR FROM order_date)
ORDER BY order_year;
```

# 🗁 Count Records

Count all employees:

```sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

Count employees with an email address:

```sql
SELECT COUNT(email) AS employees_with_email
FROM employees;
```

Count unique departments represented in the employee table:

```sql
SELECT COUNT(DISTINCT department_id) AS department_count
FROM employees;
```

Count employees per department:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

# 🗁 Calculate Average, Minimum, and Maximum

Calculate the average salary:

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

Calculate several statistics together:

```sql
SELECT
    COUNT(*) AS total_employees,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary,
    AVG(salary) AS average_salary,
    SUM(salary) AS total_salary
FROM employees;
```

Calculate statistics per department:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

# 🗁 Count Records with Conditions

Count employees earning at least 60000:

```sql
SELECT COUNT(*) AS high_salary_employees
FROM employees
WHERE salary >= 60000;
```

Count several categories using conditional aggregation:

```sql
SELECT
    COUNT(*) AS total_employees,
    COUNT(
        CASE WHEN salary >= 60000 THEN 1 END
    ) AS high_salary_employees,
    COUNT(
        CASE WHEN salary < 60000 THEN 1 END
    ) AS lower_salary_employees
FROM employees;
```

PostgreSQL also supports aggregate `FILTER`:

```sql
SELECT
    COUNT(*) AS total_employees,
    COUNT(*) FILTER (
        WHERE salary >= 60000
    ) AS high_salary_employees,
    COUNT(*) FILTER (
        WHERE salary < 60000
    ) AS lower_salary_employees
FROM employees;
```

# 🗁 Find Customers Without Orders

Use `NOT EXISTS`:

```sql
SELECT
    c.customer_id,
    c.full_name,
    c.email
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

This retrieves customers who have never placed an order.

Using a LEFT JOIN:

```sql
SELECT
    c.customer_id,
    c.full_name,
    c.email
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

Both approaches identify customers without matching orders.

# 🗁 Find Customers with Orders

Use `EXISTS`:

```sql
SELECT
    c.customer_id,
    c.full_name,
    c.email
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

`EXISTS` checks whether at least one matching record exists.

# 🗁 Find Employees Without a Department

Using `LEFT JOIN`:

```sql
SELECT
    e.employee_id,
    e.full_name,
    e.department_id
FROM employees e
LEFT JOIN departments d
    ON d.department_id = e.department_id
WHERE d.department_id IS NULL;
```

This identifies employees whose department reference has no matching department row.

# 🗁 Find Departments Without Employees

```sql
SELECT
    d.department_id,
    d.department_name
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

This is useful for identifying unused departments.

# 🗁 Retrieve Employee and Department Names

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON d.department_id = e.department_id;
```

This returns employees with a matching department.

To include employees without a matching department:

```sql
SELECT
    e.employee_id,
    e.full_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON d.department_id = e.department_id;
```

# 🗁 Find Employees and Their Managers

A self-join connects rows within the same table.

```sql
SELECT
    e.employee_id,
    e.full_name AS employee_name,
    m.full_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

The employee table is joined to itself using different aliases.

# 🗁 Find Employees with Higher Salaries Than Their Department Average

```sql
SELECT
    employee_id,
    full_name,
    department_id,
    salary
FROM (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary,
        AVG(salary) OVER (
            PARTITION BY department_id
        ) AS department_average
    FROM employees
) AS employee_statistics
WHERE salary > department_average;
```

This compares each employee's salary with the average salary in their department.

# 🗁 Find Employees with Salaries Above the Company Average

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

This returns employees earning more than the overall average.

# 🗁 Find Customers with Multiple Orders

```sql
SELECT
    c.customer_id,
    c.full_name,
    COUNT(o.order_id) AS order_count
FROM customers c
INNER JOIN orders o
    ON o.customer_id = c.customer_id
GROUP BY
    c.customer_id,
    c.full_name
HAVING COUNT(o.order_id) > 1;
```

This retrieves customers who have placed more than one order.

# 🗁 Find the Latest Order for Each Customer

Using `ROW_NUMBER()`:

```sql
WITH ranked_orders AS (
    SELECT
        order_id,
        customer_id,
        order_date,
        total_amount,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date DESC, order_id DESC
        ) AS row_number
    FROM orders
)
SELECT
    order_id,
    customer_id,
    order_date,
    total_amount
FROM ranked_orders
WHERE row_number = 1;
```

The query returns one latest order per customer.

The `order_id` tie-breaker ensures deterministic selection when multiple orders share the same timestamp.

# 🗁 Find the First Order for Each Customer

```sql
WITH ranked_orders AS (
    SELECT
        order_id,
        customer_id,
        order_date,
        total_amount,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date ASC, order_id ASC
        ) AS row_number
    FROM orders
)
SELECT
    order_id,
    customer_id,
    order_date,
    total_amount
FROM ranked_orders
WHERE row_number = 1;
```

# 🗁 Find the Most Recent Record

Retrieve the latest order:

```sql
SELECT *
FROM orders
ORDER BY order_date DESC, order_id DESC
LIMIT 1;
```

Retrieve the latest customer registration:

```sql
SELECT *
FROM customers
ORDER BY created_at DESC, customer_id DESC
LIMIT 1;
```

# 🗁 Find Records with Missing Related Data

Find orders whose customer no longer exists:

```sql
SELECT
    o.order_id,
    o.customer_id,
    o.total_amount
FROM orders o
LEFT JOIN customers c
    ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL;
```

This can help identify orphaned records when foreign key constraints are absent or historical data has been imported incorrectly.

# 🗁 Find Records with a Specific Status

```sql
SELECT *
FROM orders
WHERE status = 'PENDING';
```

Find multiple statuses:

```sql
SELECT *
FROM orders
WHERE status IN ('PENDING', 'PROCESSING');
```

Find orders that are not completed:

```sql
SELECT *
FROM orders
WHERE status <> 'COMPLETED';
```

The last query excludes NULL statuses because comparisons with NULL evaluate to UNKNOWN. Include NULL explicitly if it should also be returned:

```sql
SELECT *
FROM orders
WHERE status <> 'COMPLETED'
   OR status IS NULL;
```

# 🗁 Update a Record

Update an employee's salary:

```sql
UPDATE employees
SET salary = 75000
WHERE employee_id = 10;
```

Update multiple columns:

```sql
UPDATE employees
SET
    salary = 80000,
    department_id = 2,
    updated_at = CURRENT_TIMESTAMP
WHERE employee_id = 10;
```

Always verify the target rows before executing important updates.

```sql
SELECT *
FROM employees
WHERE employee_id = 10;
```

# 🗁 Increase All Salaries by a Percentage

Increase salaries by 10%:

```sql
UPDATE employees
SET
    salary = salary * 1.10,
    updated_at = CURRENT_TIMESTAMP;
```

Increase salaries in one department:

```sql
UPDATE employees
SET
    salary = salary * 1.10,
    updated_at = CURRENT_TIMESTAMP
WHERE department_id = 2;
```

# 🗁 Update Records Based on Conditions

Use `CASE` to apply different salary adjustments:

```sql
UPDATE employees
SET salary = CASE
    WHEN salary < 40000 THEN salary * 1.15
    WHEN salary < 70000 THEN salary * 1.10
    ELSE salary * 1.05
END;
```

This applies different percentage increases based on existing salary values.

# 🗁 Update Records Using Another Table

PostgreSQL:

```sql
UPDATE employees e
SET department_id = d.department_id
FROM departments d
WHERE e.employee_id = 10
  AND d.department_name = 'Engineering';
```

The source query should identify at most one matching department for each employee being updated.

MySQL uses a different joined UPDATE syntax:

```sql
UPDATE employees e
JOIN departments d
    ON d.department_name = 'Engineering'
SET e.department_id = d.department_id
WHERE e.employee_id = 10;
```

# 🗁 Delete a Record

Delete an employee by ID:

```sql
DELETE FROM employees
WHERE employee_id = 10;
```

Delete records matching a condition:

```sql
DELETE FROM employees
WHERE department_id = 5;
```

Inspect the affected rows first:

```sql
SELECT *
FROM employees
WHERE department_id = 5;
```

A DELETE statement without a `WHERE` clause removes every row from the table.

# 🗁 Delete Old Records

Delete orders older than one year:

```sql
DELETE FROM orders
WHERE order_date < CURRENT_TIMESTAMP - INTERVAL '1 year';
```

For large tables, consider deleting in controlled batches to reduce transaction duration, locking, and transaction log pressure.

The exact batch syntax depends on the database engine.

# 🗁 Insert a Record

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
);
```

Insert multiple records:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES
    ('Bob Smith', 'bob@example.com', 'Dhaka'),
    ('Charlie Brown', 'charlie@example.com', 'Gazipur'),
    ('Emma Wilson', 'emma@example.com', 'Chattogram');
```

Always specify the target column list for predictable insert behavior.

# 🗁 Insert Records from Another Table

```sql
INSERT INTO archived_customers (
    customer_id,
    full_name,
    email
)
SELECT
    customer_id,
    full_name,
    email
FROM customers
WHERE created_at < CURRENT_DATE - INTERVAL '2 years';
```

This copies selected customer records into an archive table.

Ensure that the target table's constraints, data types, and uniqueness requirements are satisfied.

# 🗁 Insert Only Records That Do Not Exist

Use `NOT EXISTS`:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
SELECT
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
WHERE NOT EXISTS (
    SELECT 1
    FROM customers
    WHERE email = 'alice@example.com'
);
```

This is useful for avoiding duplicate inserts in simple workflows.

For concurrent applications, enforce uniqueness with a database constraint and use an appropriate conflict-handling statement. A separate existence check alone does not prevent race conditions.

# 🗁 Handle Duplicate Inserts

PostgreSQL:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
)
ON CONFLICT (email)
DO NOTHING;
```

Update an existing customer instead:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
)
ON CONFLICT (email)
DO UPDATE SET
    full_name = EXCLUDED.full_name,
    city = EXCLUDED.city;
```

The conflict target must have a suitable unique constraint or unique index.

MySQL uses `ON DUPLICATE KEY UPDATE`:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
)
ON DUPLICATE KEY UPDATE
    full_name = VALUES(full_name),
    city = VALUES(city);
```

The `VALUES(column)` form is deprecated in newer MySQL versions. Use the current row-alias syntax where supported.

# 🗁 Find Records Existing in One Table but Not Another

Find customers without matching orders:

```sql
SELECT c.*
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

Find customers who have placed orders:

```sql
SELECT c.*
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

# 🗁 Find Common Records Between Two Tables

Use `INTERSECT`:

```sql
SELECT email
FROM customers

INTERSECT

SELECT email
FROM archived_customers;
```

This returns distinct email values present in both result sets.

`INTERSECT` is supported by PostgreSQL and SQL Server. MySQL does not support it in older versions; MySQL 8.0.31 and later provide set-operation support.

An alternative using `INNER JOIN`:

```sql
SELECT DISTINCT
    c.email
FROM customers c
INNER JOIN archived_customers a
    ON a.email = c.email;
```

# 🗁 Combine Results from Multiple Tables

Use `UNION` to combine results and remove duplicate rows:

```sql
SELECT email
FROM customers

UNION

SELECT email
FROM archived_customers;
```

Use `UNION ALL` to preserve duplicates:

```sql
SELECT email
FROM customers

UNION ALL

SELECT email
FROM archived_customers;
```

Both queries require compatible column counts and corresponding data types.

# 🗁 Calculate Order Totals

Calculate the total value of each order:

```sql
SELECT
    order_id,
    SUM(quantity * unit_price) AS calculated_total
FROM order_items
GROUP BY order_id;
```

Compare calculated totals with stored order totals:

```sql
SELECT
    o.order_id,
    o.total_amount AS stored_total,
    COALESCE(
        SUM(oi.quantity * oi.unit_price),
        0
    ) AS calculated_total
FROM orders o
LEFT JOIN order_items oi
    ON oi.order_id = o.order_id
GROUP BY
    o.order_id,
    o.total_amount;
```

This includes orders without items and reports their calculated total as zero.

# 🗁 Find the Total Number of Orders per Customer

```sql
SELECT
    c.customer_id,
    c.full_name,
    COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.customer_id
GROUP BY
    c.customer_id,
    c.full_name
ORDER BY total_orders DESC;
```

`COUNT(o.order_id)` excludes unmatched NULL values, so customers without orders receive a count of zero.

# 🗁 Find Total Spending per Customer

```sql
SELECT
    c.customer_id,
    c.full_name,
    COALESCE(SUM(o.total_amount), 0) AS total_spending
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.customer_id
GROUP BY
    c.customer_id,
    c.full_name
ORDER BY total_spending DESC;
```

This includes customers who have not placed any orders.

# 🗁 Find the Best-Selling Products

Assuming a `products` table with `product_id` and `product_name`:

```sql
SELECT
    p.product_id,
    p.product_name,
    SUM(oi.quantity) AS total_units_sold
FROM order_items oi
INNER JOIN products p
    ON p.product_id = oi.product_id
GROUP BY
    p.product_id,
    p.product_name
ORDER BY total_units_sold DESC
LIMIT 10;
```

This returns the ten products with the highest total quantities sold.

If only completed orders should count, join the `orders` table and filter by the appropriate status.

```sql
SELECT
    p.product_id,
    p.product_name,
    SUM(oi.quantity) AS total_units_sold
FROM order_items oi
INNER JOIN products p
    ON p.product_id = oi.product_id
INNER JOIN orders o
    ON o.order_id = oi.order_id
WHERE o.status = 'COMPLETED'
GROUP BY
    p.product_id,
    p.product_name
ORDER BY total_units_sold DESC
LIMIT 10;
```

# 🗁 Calculate Revenue by Customer

```sql
SELECT
    c.customer_id,
    c.full_name,
    COUNT(o.order_id) AS order_count,
    COALESCE(SUM(o.total_amount), 0) AS total_revenue,
    COALESCE(AVG(o.total_amount), 0) AS average_order_value
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.customer_id
GROUP BY
    c.customer_id,
    c.full_name
ORDER BY total_revenue DESC;
```

This provides a basic customer revenue summary.

# 🗁 Calculate Running Totals

Calculate cumulative order revenue:

```sql
SELECT
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_revenue
FROM orders;
```

Calculate cumulative revenue per customer:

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
    ) AS customer_running_revenue
FROM orders;
```

# 🗁 Calculate Percentage of Total Revenue

```sql
SELECT
    order_id,
    total_amount,
    ROUND(
        total_amount * 100.0 /
        NULLIF(SUM(total_amount) OVER (), 0),
        2
    ) AS revenue_percentage
FROM orders;
```

This calculates each order's percentage contribution to total order revenue.

# 🗁 Calculate Month-over-Month Revenue Growth

PostgreSQL:

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
),
revenue_comparison AS (
    SELECT
        month,
        revenue,
        LAG(revenue) OVER (
            ORDER BY month
        ) AS previous_revenue
    FROM monthly_revenue
)
SELECT
    month,
    revenue,
    previous_revenue,
    ROUND(
        (
            revenue - previous_revenue
        ) * 100.0 /
        NULLIF(previous_revenue, 0),
        2
    ) AS growth_percentage
FROM revenue_comparison
ORDER BY month;
```

The calculation compares each month with the previous available month in the aggregated result.

To compare strictly with the immediately preceding calendar month, generate missing months and fill their revenue with zero before applying `LAG()`.

# 🗁 Calculate Running Order Count

```sql
SELECT
    order_id,
    customer_id,
    order_date,
    COUNT(*) OVER (
        PARTITION BY customer_id
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS customer_order_number
FROM orders;
```

This assigns each customer's orders a cumulative sequence number.

# 🗁 Paginate Results with LIMIT and OFFSET

Retrieve the first ten customers:

```sql
SELECT *
FROM customers
ORDER BY customer_id
LIMIT 10 OFFSET 0;
```

Retrieve the next ten customers:

```sql
SELECT *
FROM customers
ORDER BY customer_id
LIMIT 10 OFFSET 10;
```

General pattern:

```sql
SELECT *
FROM customers
ORDER BY customer_id
LIMIT :page_size
OFFSET :offset;
```

Calculate the offset:

```text
offset = (page_number - 1) * page_size
```

Use a stable, unique ordering column to ensure consistent pagination.

Large offsets can become expensive because the database may need to process and discard many preceding rows.

# 🗁 Keyset Pagination

Keyset pagination retrieves the next set of rows using the last-seen ordering value.

Example:

```sql
SELECT
    customer_id,
    full_name,
    email
FROM customers
WHERE customer_id > :last_customer_id
ORDER BY customer_id
LIMIT :page_size;
```

For the first page, use an appropriate initial cursor or omit the cursor condition.

Keyset pagination is generally more efficient than large OFFSET values for sequential navigation over indexed columns.

For a composite ordering:

```sql
SELECT
    order_id,
    order_date,
    total_amount
FROM orders
WHERE
    order_date < :last_order_date
    OR (
        order_date = :last_order_date
        AND order_id < :last_order_id
    )
ORDER BY order_date DESC, order_id DESC
LIMIT :page_size;
```

The cursor must contain every ordering column needed to uniquely identify the last-seen position.

# 🗁 Search Text with LIKE

Find names starting with a specific letter:

```sql
SELECT *
FROM customers
WHERE full_name LIKE 'A%';
```

Find names ending with a specific string:

```sql
SELECT *
FROM customers
WHERE full_name LIKE '%son';
```

Find names containing a substring:

```sql
SELECT *
FROM customers
WHERE full_name LIKE '%ali%';
```

Find names with a fixed number of characters:

```sql
SELECT *
FROM customers
WHERE full_name LIKE '_____';
```

Each underscore represents one character.

Case sensitivity depends on the database, collation, and data type.

# 🗁 Replace Text

PostgreSQL:

```sql
SELECT
    full_name,
    REPLACE(full_name, 'Mr.', 'Dr.') AS updated_name
FROM customers;
```

Update stored values:

```sql
UPDATE customers
SET full_name = REPLACE(full_name, 'Mr.', 'Dr.')
WHERE full_name LIKE 'Mr.%';
```

Review the affected records before applying a bulk replacement.

# 🗁 Extract Part of a String

PostgreSQL:

```sql
SELECT
    full_name,
    SUBSTRING(full_name FROM 1 FOR 5) AS short_name
FROM customers;
```

Extract the first five characters:

```sql
SELECT
    full_name,
    LEFT(full_name, 5) AS short_name
FROM customers;
```

Extract the last five characters:

```sql
SELECT
    full_name,
    RIGHT(full_name, 5) AS ending
FROM customers;
```

String function syntax can vary across database systems.

# 🗁 Remove Leading and Trailing Spaces

```sql
SELECT
    full_name,
    TRIM(full_name) AS cleaned_name
FROM customers;
```

Remove leading spaces:

```sql
SELECT LTRIM(full_name)
FROM customers;
```

Remove trailing spaces:

```sql
SELECT RTRIM(full_name)
FROM customers;
```

Update stored values:

```sql
UPDATE customers
SET full_name = TRIM(full_name)
WHERE full_name <> TRIM(full_name);
```

# 🗁 Convert Text to Uppercase or Lowercase

```sql
SELECT
    UPPER(full_name) AS uppercase_name,
    LOWER(email) AS lowercase_email
FROM customers;
```

Normalize stored email values:

```sql
UPDATE customers
SET email = LOWER(TRIM(email))
WHERE email IS NOT NULL;
```

Email normalization should follow the application's identity and comparison policy. The local part of an email address is technically allowed to be case-sensitive, although many applications treat it as case-insensitive.

# 🗁 Concatenate Strings

PostgreSQL:

```sql
SELECT
    full_name || ' - ' || email AS customer_details
FROM customers;
```

Using `CONCAT()`:

```sql
SELECT
    CONCAT(full_name, ' - ', email) AS customer_details
FROM customers;
```

`CONCAT()` handles NULL arguments differently from the concatenation operator in some database systems.

# 🗁 Split a String

PostgreSQL:

```sql
SELECT
    SPLIT_PART(email, '@', 1) AS email_username,
    SPLIT_PART(email, '@', 2) AS email_domain
FROM customers;
```

This extracts the parts of an email address separated by `@`.

`SPLIT_PART()` is PostgreSQL-specific. Other databases provide different string-splitting functions.

# 🗁 Convert Data Types

Convert text to an integer:

```sql
SELECT CAST('100' AS INTEGER) AS numeric_value;
```

Convert an integer to text:

```sql
SELECT CAST(100 AS VARCHAR) AS text_value;
```

PostgreSQL also supports:

```sql
SELECT '100'::INTEGER;
```

Convert a string to a date:

```sql
SELECT CAST('2026-01-15' AS DATE);
```

Invalid values can cause conversion errors. Validate input before converting untrusted data.

# 🗁 Round Numeric Values

Round to two decimal places:

```sql
SELECT ROUND(123.4567, 2) AS rounded_value;
```

Round to the nearest integer:

```sql
SELECT ROUND(123.4567) AS rounded_value;
```

Truncate decimal places:

```sql
SELECT TRUNC(123.4567, 2) AS truncated_value;
```

Function names and supported precision arguments vary by database engine.

# 🗁 Handle NULL Values

Replace NULL with a default value:

```sql
SELECT
    full_name,
    COALESCE(email, 'No email') AS email_address
FROM customers;
```

Use `NULLIF()` to convert a specific value to NULL:

```sql
SELECT NULLIF(salary, 0) AS normalized_salary
FROM employees;
```

Use `CASE` for conditional output:

```sql
SELECT
    employee_id,
    full_name,
    CASE
        WHEN salary IS NULL THEN 'Unknown'
        WHEN salary >= 70000 THEN 'High'
        WHEN salary >= 40000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM employees;
```

# 🗁 Find Records with Empty Strings

Find empty email values:

```sql
SELECT *
FROM customers
WHERE email = '';
```

Find NULL or empty email values:

```sql
SELECT *
FROM customers
WHERE email IS NULL
   OR TRIM(email) = '';
```

Find records with a non-empty email:

```sql
SELECT *
FROM customers
WHERE email IS NOT NULL
  AND TRIM(email) <> '';
```

NULL and empty strings are different values and should be handled separately.

# 🗁 Find the Length of a String

```sql
SELECT
    full_name,
    LENGTH(full_name) AS character_length
FROM customers;
```

Some database engines distinguish between character length and byte length.

For example, PostgreSQL provides `CHAR_LENGTH()` for character counts and `OCTET_LENGTH()` for byte counts.

# 🗁 Generate a Unique Identifier

PostgreSQL:

```sql
CREATE TABLE api_tokens (
    token_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Insert without specifying the UUID:

```sql
INSERT INTO api_tokens (customer_id)
VALUES (10)
RETURNING token_id;
```

UUID generation support and function names vary by database version and engine.

# 🗁 Retrieve the Last Inserted ID

PostgreSQL:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
)
RETURNING customer_id;
```

MySQL:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
);

SELECT LAST_INSERT_ID();
```

SQL Server:

```sql
INSERT INTO customers (
    full_name,
    email,
    city
)
OUTPUT INSERTED.customer_id
VALUES (
    'Alice Johnson',
    'alice@example.com',
    'Dhaka'
);
```

Use the database driver's generated-key functionality when available.

# 🗁 Check Whether a Table Exists

PostgreSQL:

```sql
SELECT EXISTS (
    SELECT 1
    FROM information_schema.tables
    WHERE table_schema = 'public'
      AND table_name = 'employees'
) AS table_exists;
```

This checks for a table named `employees` in the `public` schema.

Metadata visibility depends on database permissions.

# 🗁 Find Table Columns

PostgreSQL:

```sql
SELECT
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'employees'
ORDER BY ordinal_position;
```

This retrieves column metadata for a table.

# 🗁 Find Foreign Key Relationships

PostgreSQL:

```sql
SELECT
    tc.table_name,
    kcu.column_name,
    ccu.table_name AS referenced_table,
    ccu.column_name AS referenced_column
FROM information_schema.table_constraints tc
INNER JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
   AND tc.constraint_schema = kcu.constraint_schema
INNER JOIN information_schema.constraint_column_usage ccu
    ON ccu.constraint_name = tc.constraint_name
   AND ccu.constraint_schema = tc.constraint_schema
WHERE tc.constraint_type = 'FOREIGN KEY'
  AND tc.table_schema = 'public'
ORDER BY tc.table_name, kcu.column_name;
```

This helps inspect relationships between tables.

# 🗁 Create a Temporary Table

PostgreSQL:

```sql
CREATE TEMPORARY TABLE temporary_orders AS
SELECT *
FROM orders
WHERE order_date >= CURRENT_DATE - INTERVAL '30 days';
```

Temporary tables are generally scoped to a database session, although lifecycle and behavior vary by engine.

# 🗁 Create a Backup Table

PostgreSQL:

```sql
CREATE TABLE employees_backup AS
SELECT *
FROM employees;
```

This copies the query result into a new table.

It does not necessarily copy all indexes, constraints, triggers, permissions, or other schema objects.

For production backups, use the database's proper backup and recovery facilities rather than relying solely on a table copy.

# 🗁 Copy Data Between Tables

```sql
INSERT INTO employees_archive (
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
WHERE hire_date < DATE '2020-01-01';
```

This copies selected employee records into an archive table.

# 🗁 Find Missing Sequential IDs

A missing ID can be detected by comparing existing values with expected values.

PostgreSQL:

```sql
SELECT
    current_id + 1 AS missing_id
FROM (
    SELECT
        employee_id AS current_id,
        LEAD(employee_id) OVER (
            ORDER BY employee_id
        ) AS next_id
    FROM employees
) AS id_sequence
WHERE next_id > current_id + 1;
```

This identifies the first missing ID after each existing ID when there is a gap.

It does not identify missing IDs before the smallest existing ID or after the largest existing ID.

# 🗁 Find Gaps Between Dates

Assuming orders should be present on every calendar date:

```sql
WITH order_dates AS (
    SELECT DISTINCT
        CAST(order_date AS DATE) AS order_day
    FROM orders
),
date_sequence AS (
    SELECT
        order_day,
        LEAD(order_day) OVER (
            ORDER BY order_day
        ) AS next_order_day
    FROM order_dates
)
SELECT
    order_day,
    next_order_day,
    next_order_day - order_day AS day_gap
FROM date_sequence
WHERE next_order_day > order_day + 1;
```

This identifies gaps between dates containing orders.

It does not generate a list of every missing date. A calendar table or date-series generator is useful when each missing date must be returned.

# 🗁 Generate a Date Series

PostgreSQL:

```sql
SELECT generate_series(
    DATE '2026-01-01',
    DATE '2026-01-31',
    INTERVAL '1 day'
)::DATE AS calendar_date;
```

This generates one row per day in January 2026.

Date-series generation is useful for reports that must include dates with no transactions.

# 🗁 Include Dates with No Orders

Use a generated calendar and LEFT JOIN:

```sql
WITH calendar AS (
    SELECT generate_series(
        DATE '2026-01-01',
        DATE '2026-01-31',
        INTERVAL '1 day'
    )::DATE AS calendar_date
)
SELECT
    c.calendar_date,
    COUNT(o.order_id) AS order_count,
    COALESCE(SUM(o.total_amount), 0) AS daily_revenue
FROM calendar c
LEFT JOIN orders o
    ON o.order_date >= c.calendar_date
   AND o.order_date < c.calendar_date + INTERVAL '1 day'
GROUP BY c.calendar_date
ORDER BY c.calendar_date;
```

The query returns every calendar date, including dates with no orders.

The half-open join condition is preferable to casting the timestamp column for each comparison.

# 🗁 Find Consecutive Records

PostgreSQL:

```sql
SELECT
    employee_id,
    hire_date,
    LAG(hire_date) OVER (
        ORDER BY hire_date, employee_id
    ) AS previous_hire_date
FROM employees;
```

This compares each employee's hire date with the preceding employee's hire date.

Calculate the difference:

```sql
SELECT
    employee_id,
    hire_date,
    hire_date - LAG(hire_date) OVER (
        ORDER BY hire_date, employee_id
    ) AS days_since_previous_hire
FROM employees;
```

The subtraction result is an interval or date difference depending on the database and operand types.

# 🗁 Find Employees Hired in the Same Year

```sql
SELECT
    EXTRACT(YEAR FROM hire_date) AS hire_year,
    COUNT(*) AS employee_count
FROM employees
GROUP BY EXTRACT(YEAR FROM hire_date)
ORDER BY hire_year;
```

Find employees hired during a specific year:

```sql
SELECT *
FROM employees
WHERE hire_date >= DATE '2025-01-01'
  AND hire_date < DATE '2026-01-01';
```

# 🗁 Calculate Employee Tenure

PostgreSQL:

```sql
SELECT
    employee_id,
    full_name,
    hire_date,
    AGE(CURRENT_DATE, hire_date) AS employment_duration
FROM employees;
```

Calculate completed years:

```sql
SELECT
    employee_id,
    full_name,
    EXTRACT(
        YEAR FROM AGE(CURRENT_DATE, hire_date)
    ) AS completed_years
FROM employees;
```

`AGE()` returns an interval and is PostgreSQL-specific. Other databases provide different date-difference functions.

# 🗁 Find Employees Hired Within the Last Year

```sql
SELECT *
FROM employees
WHERE hire_date >= CURRENT_DATE - INTERVAL '1 year'
  AND hire_date <= CURRENT_DATE;
```

This retrieves employees whose hire dates fall within the previous year through today.

# 🗁 Find Inactive Customers

Assume a customer is considered inactive if they have not placed an order in the previous six months.

```sql
SELECT
    c.customer_id,
    c.full_name,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.customer_id
GROUP BY
    c.customer_id,
    c.full_name
HAVING MAX(o.order_date) IS NULL
    OR MAX(o.order_date) < CURRENT_TIMESTAMP - INTERVAL '6 months';
```

This includes customers who have never placed an order.

The inactivity period is a business rule and should be adjusted to the application's requirements.

# 🗁 Find Customers Who Ordered Every Month

PostgreSQL example for a defined calendar period:

```sql
SELECT
    customer_id
FROM orders
WHERE order_date >= DATE '2026-01-01'
  AND order_date < DATE '2026-04-01'
GROUP BY customer_id
HAVING COUNT(
    DISTINCT DATE_TRUNC('month', order_date)
) = 3;
```

This identifies customers with orders in all three calendar months from January through March 2026.

It assumes the required period contains exactly three months. For a dynamic period, calculate the expected number of months and compare against that value.

# 🗁 Find Customers with Orders Above the Average

```sql
SELECT
    customer_id,
    order_id,
    total_amount
FROM orders
WHERE total_amount > (
    SELECT AVG(total_amount)
    FROM orders
);
```

This returns orders whose amounts exceed the overall average order value.

# 🗁 Find the Most Frequently Used Email Domain

PostgreSQL:

```sql
SELECT
    SPLIT_PART(email, '@', 2) AS email_domain,
    COUNT(*) AS customer_count
FROM customers
WHERE email IS NOT NULL
  AND POSITION('@' IN email) > 1
GROUP BY SPLIT_PART(email, '@', 2)
ORDER BY customer_count DESC
LIMIT 10;
```

This identifies the most frequently occurring email domains.

For reliable reporting, validate email structure and normalize domain casing before aggregation.

# 🗁 Find Products Never Ordered

Assuming a `products` table:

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

This identifies products without any matching order item.

# 🗁 Calculate Average Order Value

```sql
SELECT
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_revenue,
    AVG(total_amount) AS average_order_value
FROM orders;
```

If only completed orders should be included:

```sql
SELECT
    COUNT(*) AS completed_orders,
    SUM(total_amount) AS completed_revenue,
    AVG(total_amount) AS average_order_value
FROM orders
WHERE status = 'COMPLETED';
```

# 🗁 Find the Most Popular Order Status

```sql
SELECT
    status,
    COUNT(*) AS status_count
FROM orders
GROUP BY status
ORDER BY status_count DESC
LIMIT 1;
```

This returns the most frequently occurring status.

If multiple statuses share the highest count, this query returns only one of them. Use ranking when all tied statuses are required.

```sql
WITH status_counts AS (
    SELECT
        status,
        COUNT(*) AS status_count
    FROM orders
    GROUP BY status
),
ranked_statuses AS (
    SELECT
        status,
        status_count,
        RANK() OVER (
            ORDER BY status_count DESC
        ) AS status_rank
    FROM status_counts
)
SELECT
    status,
    status_count
FROM ranked_statuses
WHERE status_rank = 1;
```

# 🗁 Find Records That Match Multiple Conditions

Find completed orders above a specified amount:

```sql
SELECT *
FROM orders
WHERE status = 'COMPLETED'
  AND total_amount >= 10000;
```

Find customers from selected cities who have registered within a date range:

```sql
SELECT *
FROM customers
WHERE city IN ('Dhaka', 'Gazipur')
  AND created_at >= TIMESTAMP '2026-01-01 00:00:00'
  AND created_at < TIMESTAMP '2027-01-01 00:00:00';
```

Use parentheses when combining `AND` and `OR` to make the intended logic explicit.

```sql
SELECT *
FROM orders
WHERE status = 'PENDING'
  AND (
      total_amount >= 10000
      OR order_date < CURRENT_TIMESTAMP - INTERVAL '7 days'
  );
```

# 🗁 Use Transactions for Multiple Operations

A transaction ensures that related database changes can be committed together or rolled back together.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

This example transfers an amount between two accounts.

For a production transfer, verify that:

* Both accounts exist.
* The source account has sufficient funds.
* Both updates affect the expected number of rows.
* The transaction uses appropriate locking or concurrency controls.
* Any business constraints are enforced.

An illustrative PostgreSQL transfer with row locking:

```sql
BEGIN;

SELECT account_id, balance
FROM accounts
WHERE account_id IN (1, 2)
ORDER BY account_id
FOR UPDATE;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1
  AND balance >= 1000;

-- Verify that exactly one source account row was updated.

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 2;

-- Verify that exactly one destination account row was updated.

COMMIT;
```

The application must check the affected-row counts and roll back if any expected update fails. The example assumes account IDs are unique and both accounts belong to the same transactional database.

# 🗁 Use SAVEPOINT

A savepoint creates a point within a transaction to which the transaction can be partially rolled back.

```sql
BEGIN;

INSERT INTO customers (
    full_name,
    email
)
VALUES (
    'Alice Johnson',
    'alice@example.com'
);

SAVEPOINT customer_created;

INSERT INTO orders (
    customer_id,
    order_date,
    total_amount,
    status
)
VALUES (
    1,
    CURRENT_TIMESTAMP,
    5000,
    'PENDING'
);

ROLLBACK TO SAVEPOINT customer_created;

COMMIT;
```

The customer insertion remains, while the order insertion is rolled back.

Savepoint behavior and syntax vary slightly across database engines.

# 🗁 Use Common Table Expressions for Readability

A CTE separates complex query logic into understandable steps.

```sql
WITH customer_orders AS (
    SELECT
        customer_id,
        COUNT(*) AS order_count,
        SUM(total_amount) AS total_spending
    FROM orders
    GROUP BY customer_id
),
high_value_customers AS (
    SELECT
        customer_id,
        order_count,
        total_spending
    FROM customer_orders
    WHERE total_spending >= 50000
)
SELECT
    c.customer_id,
    c.full_name,
    h.order_count,
    h.total_spending
FROM high_value_customers h
INNER JOIN customers c
    ON c.customer_id = h.customer_id
ORDER BY h.total_spending DESC;
```

CTEs are useful for breaking analytical queries into logical stages.

# 🗁 Use EXPLAIN to Analyze Queries

PostgreSQL:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 10
ORDER BY order_date DESC;
```

Inspect actual execution statistics:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 10
ORDER BY order_date DESC;
```

Look for:

* Sequential scans on large tables where an index could be useful.
* Expensive sorting operations.
* Large row estimates compared with actual row counts.
* Repeated nested-loop operations.
* Expensive joins and aggregations.
* High execution time and buffer usage.

A sequential scan is not automatically a problem. It can be the best plan for small tables or queries that retrieve a large proportion of the data.

# 🗁 Common Indexes for Frequent Tasks

Index a foreign key used in joins and lookups:

```sql
CREATE INDEX idx_orders_customer_id
ON orders (customer_id);
```

Index a frequently filtered date column:

```sql
CREATE INDEX idx_orders_order_date
ON orders (order_date);
```

Create a composite index for customer order history:

```sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date DESC);
```

Create a unique index to prevent duplicate email addresses:

```sql
CREATE UNIQUE INDEX idx_customers_email_unique
ON customers (email);
```

The unique index allows multiple NULL values in PostgreSQL by default. Use appropriate constraints or partial indexes if the application has different requirements.

Indexes improve some reads but add storage and write overhead. Create them based on actual query patterns and execution plans.

# 🗁 Parameterized Queries

Application code should use parameterized queries instead of constructing SQL by concatenating untrusted values.

Node.js with PostgreSQL:

```javascript
const result = await pool.query(
    `
    SELECT
        employee_id,
        full_name,
        salary
    FROM employees
    WHERE department_id = $1
      AND salary >= $2
    ORDER BY salary DESC
    `,
    [departmentId, minimumSalary]
);
```

Node.js with MySQL:

```javascript
const [rows] = await connection.execute(
    `
    SELECT
        employee_id,
        full_name,
        salary
    FROM employees
    WHERE department_id = ?
      AND salary >= ?
    ORDER BY salary DESC
    `,
    [departmentId, minimumSalary]
);
```

Parameterized queries:

* Separate SQL structure from input values.
* Prevent SQL injection through those value parameters.
* Handle data types more reliably.
* Improve code readability.
* May improve statement reuse depending on the driver and database.

Table names, column names, and sort directions generally cannot be supplied as ordinary value parameters. Use explicit allowlists when those elements must be dynamic.

# 🗁 Common SQL Dialect Differences

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Limit rows | `LIMIT 10` | `LIMIT 10` | `TOP (10)` or `OFFSET ... FETCH` |
| Current date | `CURRENT_DATE` | `CURRENT_DATE` | `CAST(GETDATE() AS DATE)` |
| Current timestamp | `CURRENT_TIMESTAMP` | `CURRENT_TIMESTAMP` | `GETDATE()` |
| String concatenation | `\|\|` or `CONCAT()` | `CONCAT()` | `+` or `CONCAT()` |
| Extract year | `EXTRACT(YEAR FROM date)` | `YEAR(date)` | `YEAR(date)` |
| Date addition | `date + INTERVAL '1 day'` | `DATE_ADD(date, INTERVAL 1 DAY)` | `DATEADD(DAY, 1, date)` |
| Generated ID retrieval | `RETURNING` | `LAST_INSERT_ID()` | `OUTPUT INSERTED.id` |
| Conditional upsert | `ON CONFLICT` | `ON DUPLICATE KEY UPDATE` | Conditional UPDATE/INSERT or carefully designed MERGE |
| Case-insensitive matching | `ILIKE` | Depends on collation | Depends on collation |

Always verify syntax against the database engine and version used by the application.

# 🗁 SQL Common Tasks Best Practices

* Use explicit column lists in SELECT and INSERT statements.
* Always verify target rows before bulk UPDATE or DELETE operations.
* Use transactions for related changes that must succeed or fail together.
* Use foreign keys to maintain referential integrity.
* Add unique constraints to enforce business-level uniqueness.
* Use `EXISTS` and `NOT EXISTS` for existence checks.
* Use window functions for ranking and row-by-row analytical calculations.
* Use half-open date ranges for timestamp filtering.
* Avoid applying functions to indexed columns in filtering conditions when a range predicate can achieve the same result.
* Use parameterized queries for application inputs.
* Avoid relying on implicit column ordering or implicit type conversion.
* Use deterministic ordering for pagination and row selection.
* Review execution plans before optimizing queries.
* Test bulk operations with representative data.
* Use database-native backup and recovery tools for reliable data protection.
* Document business assumptions behind reports and analytical queries.

# 🗁 Quick Reference

| Requirement | SQL Technique |
|---|---|
| Retrieve all records | `SELECT *` |
| Filter records | `WHERE` |
| Sort records | `ORDER BY` |
| Retrieve first N rows | `LIMIT`, `TOP`, or `FETCH` |
| Find maximum value | `MAX()` |
| Find minimum value | `MIN()` |
| Find second-highest distinct value | `MAX()` with a subquery |
| Find Nth-highest distinct value | `DENSE_RANK()` |
| Find duplicate values | `GROUP BY` and `HAVING` |
| Identify duplicate rows | `ROW_NUMBER()` |
| Delete duplicate rows | CTE with `DELETE` |
| Count records | `COUNT()` |
| Calculate average | `AVG()` |
| Calculate total | `SUM()` |
| Find missing relationships | `LEFT JOIN` or `NOT EXISTS` |
| Check related records | `EXISTS` |
| Find latest record | `ORDER BY ... DESC` |
| Find latest record per group | `ROW_NUMBER()` with `PARTITION BY` |
| Calculate running total | `SUM() OVER()` |
| Calculate moving average | `AVG() OVER()` with a frame |
| Compare previous row | `LAG()` |
| Compare next row | `LEAD()` |
| Calculate monthly revenue | `GROUP BY` month |
| Calculate growth | `LAG()` with arithmetic |
| Replace NULL values | `COALESCE()` |
| Handle conditional values | `CASE` |
| Avoid duplicate inserts | Unique constraint and upsert |
| Retrieve generated IDs | `RETURNING`, `OUTPUT`, or driver API |
| Paginate results | `LIMIT` and `OFFSET` |
| Efficient sequential pagination | Keyset pagination |
| Inspect execution plan | `EXPLAIN` |
| Protect application queries | Parameterized SQL |

# 🗁 Official Documentation

* [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
* [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
* [PostgreSQL UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
* [PostgreSQL DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
* [PostgreSQL Date/Time Functions](https://www.postgresql.org/docs/current/functions-datetime.html)
* [PostgreSQL String Functions](https://www.postgresql.org/docs/current/functions-string.html)
* [PostgreSQL Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
* [SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
* [SQLite Documentation](https://www.sqlite.org/docs.html)
