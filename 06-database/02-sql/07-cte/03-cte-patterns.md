# Practical SQL CTE Patterns

Common Table Expressions (CTEs) are more than a way to organize SQL queries. They provide a structured approach to solving complex database problems through multiple logical steps.

In PostgreSQL, CTEs are especially useful when a query requires several transformations before producing its final result.

This guide explores practical CTE patterns commonly used in backend development, reporting, analytics, and database administration.

Topics include:

* Multi-step query transformations.
* Filtering and aggregation.
* Top-N records per group.
* Deduplication.
* Pagination.
* Running totals and rankings.
* Date-based reporting.
* Data validation.
* INSERT, UPDATE, and DELETE workflows.
* Data archiving.
* Recursive hierarchy patterns.
* Query optimization.

# 🗁 Sample Database

Use the following schema throughout the examples.

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary NUMERIC(12, 2) NOT NULL,
    department_id BIGINT REFERENCES departments(id),
    hired_at DATE NOT NULL
);

CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    amount NUMERIC(12, 2) NOT NULL,
    status VARCHAR(30) NOT NULL,
    order_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert departments:

```sql
INSERT INTO departments (name)
VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance'),
    ('Human Resources');
```

Insert employees:

```sql
INSERT INTO employees (
    name,
    salary,
    department_id,
    hired_at
)
VALUES
    ('Alice', 80000, 1, '2022-01-10'),
    ('Bob', 65000, 1, '2023-03-15'),
    ('Charlie', 55000, 2, '2022-07-20'),
    ('David', 90000, 3, '2021-05-12'),
    ('Emma', 70000, 3, '2024-02-01'),
    ('Frank', 45000, 4, '2023-09-10'),
    ('Grace', 95000, 1, '2020-11-05');
```

Insert customers:

```sql
INSERT INTO customers (name, email)
VALUES
    ('John', 'john@example.com'),
    ('Sarah', 'sarah@example.com'),
    ('Michael', 'michael@example.com'),
    ('Emily', 'emily@example.com'),
    ('Daniel', 'daniel@example.com');
```

Insert orders:

```sql
INSERT INTO orders (
    customer_id,
    amount,
    status,
    order_date
)
VALUES
    (1, 250.00, 'completed', '2026-01-10 10:00:00+00'),
    (1, 150.00, 'completed', '2026-01-15 11:00:00+00'),
    (2, 500.00, 'completed', '2026-02-05 12:00:00+00'),
    (2, 100.00, 'pending', '2026-02-15 13:00:00+00'),
    (3, 120.00, 'completed', '2026-02-12 14:00:00+00'),
    (3, 300.00, 'cancelled', '2026-02-20 15:00:00+00');
```

# 🗁 Multi-Step Query Transformation

A CTE can separate a complex query into logical processing stages.

Suppose you need a report containing departments whose total salary expenditure exceeds 150,000.

The query requires:

* Calculating salary totals by department.
* Filtering departments based on those totals.
* Joining the results with department names.
* Sorting the final report.

```sql
WITH department_totals AS (
    SELECT
        department_id,
        SUM(salary) AS total_salary
    FROM employees
    GROUP BY department_id
),
high_cost_departments AS (
    SELECT *
    FROM department_totals
    WHERE total_salary > 150000
)
SELECT
    d.name AS department,
    h.total_salary
FROM high_cost_departments h
INNER JOIN departments d
    ON d.id = h.department_id
ORDER BY h.total_salary DESC;
```

Each CTE represents one logical stage.

This approach is easier to maintain than embedding every operation inside nested subqueries.

# 🗁 Filtering Before Aggregation

Use a CTE to filter source records before performing aggregation.

Example: Calculate completed order revenue per customer.

```sql
WITH completed_orders AS (
    SELECT
        id,
        customer_id,
        amount
    FROM orders
    WHERE status = 'completed'
),
customer_revenue AS (
    SELECT
        customer_id,
        SUM(amount) AS total_revenue
    FROM completed_orders
    GROUP BY customer_id
)
SELECT
    c.name,
    cr.total_revenue
FROM customer_revenue cr
INNER JOIN customers c
    ON c.id = cr.customer_id
ORDER BY cr.total_revenue DESC;
```

The first CTE filters orders.

The second calculates revenue.

The main query adds customer information.

This separation is especially useful when multiple reports share similar filtering logic.

# 🗁 Top-N Records Per Group

A common requirement is retrieving the highest-paid employees in every department.

Use `ROW_NUMBER()` inside a CTE.

```sql
WITH ranked_employees AS (
    SELECT
        e.id,
        e.name,
        e.salary,
        e.department_id,
        ROW_NUMBER() OVER (
            PARTITION BY e.department_id
            ORDER BY e.salary DESC, e.id
        ) AS row_number
    FROM employees e
)
SELECT
    id,
    name,
    salary,
    department_id
FROM ranked_employees
WHERE row_number <= 2
ORDER BY department_id, row_number;
```

This returns at most two employees per department.

**Understanding ranking functions**

| Function | Behavior |
| --- | --- |
| ROW_NUMBER() | Assigns a unique sequential number |
| RANK() | Gives tied rows the same rank and leaves gaps |
| DENSE_RANK() | Gives tied rows the same rank without gaps |

Use `ROW_NUMBER()` when you need a fixed number of rows per group.

Use `RANK()` or `DENSE_RANK()` when tied values should share a ranking.

Example using DENSE_RANK:

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE salary_rank <= 2;
```

This returns employees whose salary belongs to one of the two highest distinct salary levels in their department.

# 🗁 Deduplication with CTEs

CTEs can identify duplicate records before removing or reviewing them.

Suppose a customer table contains duplicate email addresses.

Find duplicate emails:

```sql
SELECT
    email,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

Use a CTE with ROW_NUMBER() to identify duplicate rows:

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

The first record for each email receives row number 1.

Additional records receive higher numbers.

**Delete duplicate records**

After reviewing the duplicate rows, you can remove them:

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

This keeps the lowest-ID record for each email and deletes the remaining duplicates.

Before using this pattern, verify that the retained record is the correct one and check whether other tables reference the duplicate IDs.

Prevent future duplicates with a unique constraint:

```sql
ALTER TABLE customers
ADD CONSTRAINT customers_email_unique UNIQUE (email);
```

This constraint requires existing data to be unique before it can be added successfully.

# 🗁 Pagination with CTEs

CTEs can organize pagination queries, particularly when filtering and counting are required.

Example: Retrieve employees on a particular page.

```sql
WITH filtered_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id
    FROM employees
    WHERE salary >= 60000
)
SELECT *
FROM filtered_employees
ORDER BY id
LIMIT 3
OFFSET 0;
```

For the next page:

```sql
WITH filtered_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id
    FROM employees
    WHERE salary >= 60000
)
SELECT *
FROM filtered_employees
ORDER BY id
LIMIT 3
OFFSET 3;
```

**Pagination with total count**

A window function can include the total number of matching rows.

```sql
WITH filtered_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id
    FROM employees
    WHERE salary >= 60000
),
paginated_employees AS (
    SELECT
        *,
        COUNT(*) OVER () AS total_count
    FROM filtered_employees
)
SELECT *
FROM paginated_employees
ORDER BY id
LIMIT 3
OFFSET 0;
```

The `total_count` column reports the number of rows matching the filter, not just the number returned on the current page.

If the requested page is empty, no row is returned to carry the count. Applications that require a total count even for empty pages can retrieve it separately or use a different query shape.

For large datasets, keyset pagination is often preferable to large OFFSET values.

**Keyset pagination**

```sql
WITH filtered_employees AS (
    SELECT
        id,
        name,
        salary
    FROM employees
    WHERE salary >= 60000
      AND id > 3
)
SELECT *
FROM filtered_employees
ORDER BY id
LIMIT 3;
```

The next page uses the last returned ID as its cursor.

The ordering column should be unique or combined with a unique tie-breaker to make pagination deterministic.

# 🗁 Running Totals

CTEs can organize queries that calculate running totals.

Example: Calculate cumulative completed order revenue.

```sql
WITH completed_orders AS (
    SELECT
        id,
        customer_id,
        amount,
        order_date
    FROM orders
    WHERE status = 'completed'
),
running_revenue AS (
    SELECT
        id,
        customer_id,
        amount,
        order_date,
        SUM(amount) OVER (
            ORDER BY order_date, id
            ROWS BETWEEN UNBOUNDED PRECEDING
                     AND CURRENT ROW
        ) AS cumulative_revenue
    FROM completed_orders
)
SELECT *
FROM running_revenue
ORDER BY order_date, id;
```

The window function calculates the accumulated revenue up to each order.

The explicit `ROWS` frame makes the running-total behavior clear.

**Running total per customer**

```sql
WITH customer_orders AS (
    SELECT
        id,
        customer_id,
        amount,
        order_date
    FROM orders
    WHERE status = 'completed'
),
customer_running_totals AS (
    SELECT
        id,
        customer_id,
        amount,
        order_date,
        SUM(amount) OVER (
            PARTITION BY customer_id
            ORDER BY order_date, id
            ROWS BETWEEN UNBOUNDED PRECEDING
                     AND CURRENT ROW
        ) AS cumulative_amount
    FROM customer_orders
)
SELECT *
FROM customer_running_totals
ORDER BY customer_id, order_date, id;
```

The PARTITION BY clause resets the running total for each customer.

# 🗁 Monthly Reporting

CTEs are useful for building monthly reports.

Calculate completed revenue for each month:

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount) AS total_revenue,
        COUNT(*) AS order_count
    FROM orders
    WHERE status = 'completed'
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
    month,
    total_revenue,
    order_count
FROM monthly_revenue
ORDER BY month;
```

This produces one row per month containing total completed revenue and order count.

**Monthly revenue by customer**

```sql
WITH customer_monthly_revenue AS (
    SELECT
        customer_id,
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount) AS total_revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY
        customer_id,
        DATE_TRUNC('month', order_date)
)
SELECT
    c.name,
    cm.month,
    cm.total_revenue
FROM customer_monthly_revenue cm
INNER JOIN customers c
    ON c.id = cm.customer_id
ORDER BY cm.month, cm.total_revenue DESC;
```

For timezone-sensitive reports, choose the reporting timezone explicitly before defining calendar boundaries or grouping timestamps.

# 🗁 Comparing Current and Previous Periods

A CTE can prepare aggregated results before comparing periods.

Example: Compare each month's revenue with the previous month's revenue.

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount) AS revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY DATE_TRUNC('month', order_date)
),
revenue_comparison AS (
    SELECT
        month,
        revenue,
        LAG(revenue) OVER (
            ORDER BY month
        ) AS previous_month_revenue
    FROM monthly_revenue
)
SELECT
    month,
    revenue,
    previous_month_revenue,
    revenue - previous_month_revenue AS revenue_difference
FROM revenue_comparison
ORDER BY month;
```

`LAG()` retrieves a value from a previous row in the ordered result.

This query compares consecutive months that actually appear in the aggregated data. If a month has no orders, it is absent unless you first generate a complete calendar series and fill missing values.

# 🗁 Data Validation with CTEs

CTEs can identify invalid or inconsistent records.

Find orders with negative or zero amounts:

```sql
WITH invalid_orders AS (
    SELECT
        id,
        customer_id,
        amount,
        status
    FROM orders
    WHERE amount <= 0
)
SELECT *
FROM invalid_orders;
```

Find customers with invalid-looking email values:

```sql
WITH invalid_customers AS (
    SELECT
        id,
        name,
        email
    FROM customers
    WHERE email NOT LIKE '%_@_%._%'
)
SELECT *
FROM invalid_customers;
```

This is a basic pattern check, not complete email-address validation.

Find employees whose salaries fall outside an expected range:

```sql
WITH salary_anomalies AS (
    SELECT
        id,
        name,
        salary,
        department_id
    FROM employees
    WHERE salary < 20000
       OR salary > 200000
)
SELECT *
FROM salary_anomalies;
```

CTEs make it easier to separate validation rules from reporting or cleanup operations.

# 🗁 Conditional Aggregation

CTEs can simplify reports that calculate multiple metrics from the same dataset.

Example: Count orders by status for each customer.

```sql
WITH customer_order_metrics AS (
    SELECT
        customer_id,
        COUNT(*) AS total_orders,
        COUNT(*) FILTER (
            WHERE status = 'completed'
        ) AS completed_orders,
        COUNT(*) FILTER (
            WHERE status = 'pending'
        ) AS pending_orders,
        COUNT(*) FILTER (
            WHERE status = 'cancelled'
        ) AS cancelled_orders,
        SUM(amount) FILTER (
            WHERE status = 'completed'
        ) AS completed_revenue
    FROM orders
    GROUP BY customer_id
)
SELECT
    c.name,
    COALESCE(m.total_orders, 0) AS total_orders,
    COALESCE(m.completed_orders, 0) AS completed_orders,
    COALESCE(m.pending_orders, 0) AS pending_orders,
    COALESCE(m.cancelled_orders, 0) AS cancelled_orders,
    COALESCE(m.completed_revenue, 0) AS completed_revenue
FROM customers c
LEFT JOIN customer_order_metrics m
    ON m.customer_id = c.id
ORDER BY c.id;
```

PostgreSQL's aggregate `FILTER` clause allows different aggregates to operate on different subsets of rows.

# 🗁 Data Archiving Pattern

A common database maintenance requirement is moving old records into an archive table.

Create an archive table:

```sql
CREATE TABLE orders_archive (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT,
    amount NUMERIC(12, 2) NOT NULL,
    status VARCHAR(30) NOT NULL,
    order_date TIMESTAMPTZ NOT NULL,
    archived_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Archive orders older than a specified date:

```sql
WITH archived_orders AS (
    DELETE FROM orders
    WHERE order_date < TIMESTAMPTZ '2025-01-01 00:00:00+00'
    RETURNING
        id,
        customer_id,
        amount,
        status,
        order_date
)
INSERT INTO orders_archive (
    id,
    customer_id,
    amount,
    status,
    order_date
)
SELECT
    id,
    customer_id,
    amount,
    status,
    order_date
FROM archived_orders
RETURNING *;
```

The DELETE operation returns the deleted records.

The main INSERT statement stores them in the archive table.

This operation is atomic as a single SQL statement.

Before using this pattern in production, consider foreign-key dependencies, retention policies, indexes, partitioning, and the impact on application queries.

# 🗁 Upsert with CTEs

CTEs can organize an upsert workflow.

Suppose you maintain a table containing the latest customer activity.

```sql
CREATE TABLE customer_activity (
    customer_id BIGINT PRIMARY KEY REFERENCES customers(id),
    last_order_at TIMESTAMPTZ,
    total_orders BIGINT NOT NULL DEFAULT 0
);
```

Calculate activity from existing orders:

```sql
WITH activity_summary AS (
    SELECT
        customer_id,
        MAX(order_date) AS last_order_at,
        COUNT(*) AS total_orders
    FROM orders
    GROUP BY customer_id
)
INSERT INTO customer_activity (
    customer_id,
    last_order_at,
    total_orders
)
SELECT
    customer_id,
    last_order_at,
    total_orders
FROM activity_summary
ON CONFLICT (customer_id)
DO UPDATE SET
    last_order_at = EXCLUDED.last_order_at,
    total_orders = EXCLUDED.total_orders
RETURNING *;
```

The CTE calculates the source data.

The INSERT ... ON CONFLICT statement inserts new activity records or updates existing ones.

`EXCLUDED` refers to the row proposed for insertion.

# 🗁 Data Modification with RETURNING

PostgreSQL allows CTEs to pass the output of data-modifying statements to subsequent query components.

Example: Increase salaries and return the updated employee details.

```sql
WITH updated_employees AS (
    UPDATE employees
    SET salary = salary * 1.05
    WHERE department_id = 1
    RETURNING
        id,
        name,
        salary,
        department_id
)
SELECT
    id,
    name,
    salary
FROM updated_employees
ORDER BY salary DESC;
```

This pattern is useful when applications need the modified records immediately.

Other useful operations include:

* INSERT ... RETURNING.
* UPDATE ... RETURNING.
* DELETE ... RETURNING.
* MERGE ... RETURNING in supported PostgreSQL versions.

Remember that data-modifying CTEs have specific snapshot and execution semantics. Do not rely on their textual order to coordinate changes to the same rows.

# 🗁 Recursive Hierarchy Reporting

CTEs can combine recursion with aggregation and reporting.

Suppose employees form a manager hierarchy.

```sql
CREATE TABLE organization_employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    manager_id BIGINT REFERENCES organization_employees(id),
    salary NUMERIC(12, 2) NOT NULL
);
```

Generate a hierarchy and calculate the total salary cost beneath each manager:

```sql
WITH RECURSIVE hierarchy AS (
    SELECT
        id AS root_id,
        id AS employee_id,
        manager_id,
        salary
    FROM organization_employees

    UNION ALL

    SELECT
        h.root_id,
        e.id,
        e.manager_id,
        e.salary
    FROM hierarchy h
    INNER JOIN organization_employees e
        ON e.manager_id = h.employee_id
)
SELECT
    root_id AS manager_id,
    SUM(salary) AS total_hierarchy_salary
FROM hierarchy
GROUP BY root_id
ORDER BY root_id;
```

Each employee starts a traversal of their own hierarchy.

The recursive member discovers descendants.

The final query aggregates salaries for every root employee.

This includes each employee's own salary in their hierarchy total.

Use appropriate cycle prevention if the hierarchy can contain invalid cyclic relationships.

# 🗁 Combining Multiple CTE Patterns

Real-world queries often combine several patterns.

Example: Find the top three customers by completed revenue during a reporting period.

```sql
WITH filtered_orders AS (
    SELECT
        customer_id,
        amount,
        order_date
    FROM orders
    WHERE status = 'completed'
      AND order_date >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
      AND order_date < TIMESTAMPTZ '2026-04-01 00:00:00+00'
),
customer_revenue AS (
    SELECT
        customer_id,
        SUM(amount) AS total_revenue,
        COUNT(*) AS order_count
    FROM filtered_orders
    GROUP BY customer_id
),
ranked_customers AS (
    SELECT
        customer_id,
        total_revenue,
        order_count,
        DENSE_RANK() OVER (
            ORDER BY total_revenue DESC
        ) AS revenue_rank
    FROM customer_revenue
)
SELECT
    c.name,
    rc.total_revenue,
    rc.order_count,
    rc.revenue_rank
FROM ranked_customers rc
INNER JOIN customers c
    ON c.id = rc.customer_id
WHERE rc.revenue_rank <= 3
ORDER BY rc.revenue_rank, c.name;
```

The query follows a clear pipeline:

```text
Orders
  |
  v
Filter by status and date
  |
  v
Aggregate revenue per customer
  |
  v
Rank customers
  |
  v
Join customer details
  |
  v
Return top three revenue ranks
```

This structure is useful for reporting dashboards and analytical endpoints.

# 🗁 CTE Performance Best Practices

CTEs improve query organization, but their use should still be evaluated for performance.

**Avoid unnecessary CTE layers**

Do not split a simple query into many CTEs without a readability or reuse benefit.

**Filter early when appropriate**

Apply selective filters as early as practical so later operations process fewer rows.

**Use suitable indexes**

Examples:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);

CREATE INDEX idx_orders_status_date
ON orders(status, order_date);

CREATE INDEX idx_employees_department_salary
ON employees(department_id, salary DESC);
```

The most suitable index depends on query predicates, ordering, table size, and data distribution.

**Understand materialization**

PostgreSQL may inline eligible CTEs.

Use `MATERIALIZED` or `NOT MATERIALIZED` only when there is a measured reason to influence that behavior.

**Avoid repeated expensive calculations**

If a costly intermediate result is referenced multiple times, consider whether materialization or a different query structure is appropriate.

**Inspect execution plans**

```sql
EXPLAIN (ANALYZE, BUFFERS)
WITH department_totals AS (
    SELECT
        department_id,
        SUM(salary) AS total_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM department_totals
WHERE total_salary > 100000;
```

Review:

* Actual execution time.
* Estimated and actual row counts.
* Sequential and index scans.
* Join strategies.
* Sort and aggregate operations.
* Buffer hits and reads.
* Temporary-file usage.

Measure queries with representative data rather than assuming that a particular CTE structure is always faster.

# 🗁 Common Mistakes

**Creating too many unnecessary CTEs**

Excessive decomposition can make a query harder to follow.

Use meaningful logical stages.

**Using ambiguous names**

Prefer descriptive names such as `monthly_revenue` or `ranked_employees`.

**Forgetting deterministic ordering**

ROW_NUMBER() and pagination need reliable ordering when consistent results are required.

Use a unique tie-breaker when necessary.

**Ignoring missing groups in reports**

An aggregation over existing rows does not automatically generate rows for missing dates or empty categories.

Use a calendar series or a LEFT JOIN when a complete reporting range is required.

**Deleting duplicates without checking relationships**

Removing duplicate records may break foreign-key references or application-level relationships.

Inspect dependencies before deleting.

**Assuming a CTE is always materialized**

PostgreSQL may inline eligible CTEs.

Understand the behavior before using materialization controls.

**Using OFFSET for deep pagination**

Large OFFSET values can require scanning and discarding many rows.

Consider keyset pagination for large datasets.

**Ignoring data-modifying CTE semantics**

Data-modifying CTEs execute within the same statement and snapshot. Do not assume ordinary sequential execution behavior.

**Ignoring timezone requirements**

Timestamp grouping and date filtering should use clearly defined reporting timezones.

**Ignoring recursive cycles**

Hierarchical data should have integrity rules or explicit cycle detection.

# 🗁 Practical Exercises

Use the sample database and create additional records as necessary.

**Query organization**

* Calculate total salaries per department using multiple CTEs.
* Find departments with average salaries above 70,000.
* Create a multi-step customer revenue report.
* Combine customer details with aggregated order metrics.

**Ranking and deduplication**

* Retrieve the top two employees per department.
* Find the top three customers by completed revenue.
* Identify duplicate customer emails.
* Delete duplicate customers while retaining the lowest ID.
* Compare ROW_NUMBER(), RANK(), and DENSE_RANK().

**Pagination**

* Build pagination using LIMIT and OFFSET.
* Include a total matching row count.
* Implement keyset pagination.
* Test pagination with a non-unique ordering column and add a unique tie-breaker.

**Analytics**

* Calculate running revenue.
* Calculate customer-specific running totals.
* Generate monthly revenue reports.
* Compare current and previous month revenue.
* Find customers with no completed orders.
* Calculate order counts by status.

**Data modification**

* Increase salaries using a CTE.
* Insert records and return their generated IDs.
* Archive old orders.
* Upsert customer activity summaries.
* Delete duplicate records using a CTE and RETURNING.

**Advanced patterns**

* Generate an organizational hierarchy.
* Calculate total salary expenditure beneath each manager.
* Build a report combining filtering, aggregation, and ranking.
* Compare CTE materialization strategies.
* Inspect execution plans with EXPLAIN ANALYZE.

# 🗁 Knowledge Check

* How can CTEs organize multi-step transformations?
* How can CTEs be combined with aggregate functions?
* How can ROW_NUMBER() retrieve the top N records per group?
* What is the difference between ROW_NUMBER(), RANK(), and DENSE_RANK()?
* How can CTEs identify duplicate records?
* How can duplicate records be removed safely?
* How can CTEs support pagination?
* What is keyset pagination?
* How can a CTE calculate running totals?
* How can LAG() compare consecutive reporting periods?
* How can conditional aggregation calculate multiple metrics?
* How can a data-modifying CTE archive records?
* How does RETURNING pass modified records to another query component?
* How can recursive CTEs generate hierarchical reports?
* When should you consider MATERIALIZED?
* How can EXPLAIN ANALYZE help optimize CTE-based queries?

# 🗁 Key Takeaways

* CTEs can organize complex SQL operations into readable processing stages.
* Multiple CTEs can form a logical data transformation pipeline.
* Window functions inside CTEs are useful for ranking, pagination, and running totals.
* ROW_NUMBER() is a common solution for top-N-per-group queries and deduplication.
* CTEs can support date-based reporting and period comparisons.
* PostgreSQL data-modifying CTEs enable INSERT, UPDATE, DELETE, and MERGE workflows.
* RETURNING allows modified rows to be consumed by subsequent query components.
* Recursive CTEs can support hierarchy-based reports.
* Keyset pagination is often preferable to large OFFSET values.
* Materialization behavior can affect query optimization.
* Appropriate indexes and execution-plan analysis remain important.

# 🗁 Further Reading

* [PostgreSQL Documentation — WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
* [PostgreSQL Documentation — Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — INSERT and ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
* [PostgreSQL Documentation — UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
* [PostgreSQL Documentation — DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
