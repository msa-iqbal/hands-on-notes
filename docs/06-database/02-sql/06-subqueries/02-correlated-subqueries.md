# SQL Correlated Subqueries

A correlated subquery is a subquery that references one or more columns from the outer query.

Unlike a regular subquery, which can execute independently, a correlated subquery depends on values supplied by the outer query.

This relationship allows the inner query to evaluate conditions using the current row being processed by the outer query.

Correlated subqueries are useful for:

* Comparing each employee's salary with their department average.
* Finding the highest-paid employee in each department.
* Checking whether related records exist.
* Finding customers with recent orders.
* Identifying records that have no matching relationships.
* Comparing rows against values from related tables.
* Performing row-dependent calculations.

# 🗁 Understanding Correlated Subqueries

Consider these tables:

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary NUMERIC(12, 2) NOT NULL,
    department_id BIGINT REFERENCES departments(id)
);
```

Insert sample departments:

```sql
INSERT INTO departments (name)
VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance'),
    ('Human Resources');
```

Insert sample employees:

```sql
INSERT INTO employees (name, salary, department_id)
VALUES
    ('Alice', 80000, 1),
    ('Bob', 65000, 1),
    ('Charlie', 55000, 2),
    ('David', 90000, 3),
    ('Emma', 70000, 3),
    ('Frank', 45000, 4),
    ('Grace', 95000, 1);
```

Suppose you want to find employees earning more than the average salary of their own department.

A regular subquery calculates one overall average:

```sql
SELECT AVG(salary)
FROM employees;
```

But this does not calculate a separate average for each department.

A correlated subquery can reference the current employee's department:

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The important condition is:

```sql
WHERE e2.department_id = e.department_id
```

Here:

* `e2` belongs to the inner query.
* `e` belongs to the outer query.
* The inner query uses the department ID of the current outer employee.
* The average is calculated for that employee's department.

The result contains employees whose salaries are above their department averages.

# 🗁 Correlated Subquery Syntax

General syntax:

```sql
SELECT
    outer_table.column
FROM outer_table
WHERE outer_table.column operator (
    SELECT aggregate_function(inner_table.column)
    FROM inner_table
    WHERE inner_table.related_column =
          outer_table.related_column
);
```

The defining characteristic is the reference to an outer query column inside the inner query.

A correlated subquery can appear in several places:

* WHERE
* SELECT
* HAVING
* FROM-related lateral expressions
* INSERT, UPDATE, and DELETE conditions

The most common patterns use WHERE and EXISTS.

# 🗁 Correlated vs Non-Correlated Subqueries

**Non-correlated subquery**

A non-correlated subquery does not reference the outer query.

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query calculates the overall average salary independently.

**Correlated subquery**

A correlated subquery references the outer query.

```sql
SELECT *
FROM employees e
WHERE salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The inner query uses the current employee's department.

**Comparison**

| Feature | Non-correlated | Correlated |
| --- | --- | --- |
| Outer query reference | Not required | Required |
| Independent execution | Yes, logically | No |
| Dependency | Independent result | Outer-row values |
| Common purpose | Global calculations | Row-dependent calculations |
| Example | Above company average | Above department average |

A correlated subquery is logically dependent on the outer row. However, PostgreSQL may optimize it into a different execution strategy rather than literally executing it once for every row.

# 🗁 Correlated Subqueries with EXISTS

EXISTS checks whether a related row exists for the current outer row.

Example:

Find departments that have at least one employee:

```sql
SELECT
    d.id,
    d.name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

The inner query references:

```sql
d.id
```

This value comes from the outer departments query.

For each department, the condition checks whether a matching employee exists.

**Find departments without employees**

```sql
SELECT
    d.id,
    d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

This returns departments without matching employees.

**Find customers who have placed orders**

Consider:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE customer_orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    amount NUMERIC(12, 2) NOT NULL,
    order_date DATE NOT NULL
);
```

Find customers who have placed at least one order:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

Find customers who have never placed an order:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

EXISTS is particularly useful when you only need to check for a relationship rather than retrieve matching rows.

# 🗁 Correlated Subqueries with Comparison Operators

A correlated subquery can compare an outer row with an aggregate calculated from related rows.

**Find employees earning more than their department average**

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Find employees earning less than their department average**

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary < (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Find employees earning exactly their department average**

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary = (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The last query returns employees whose salary equals the department average. Depending on the salary distribution, it may return no records.

# 🗁 Find the Highest-Paid Employee in Each Department

A common correlated-subquery problem is finding the highest-paid employee within each department.

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The inner query calculates the maximum salary for the current employee's department.

The outer query returns employees whose salary equals that maximum.

This approach also returns multiple employees if several employees share the highest salary in a department.

**Find the Lowest-Paid Employee in Each Department**

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary = (
    SELECT MIN(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

# 🗁 Correlated Subqueries in SELECT

A correlated subquery can appear in the SELECT clause to calculate a value for each output row.

Example:

```sql
SELECT
    d.id,
    d.name,
    (
        SELECT COUNT(*)
        FROM employees e
        WHERE e.department_id = d.id
    ) AS employee_count
FROM departments d;
```

Each department receives its own employee count.

Possible result:

| id | name | employee_count |
| ---: | --- | ---: |
| 1 | Engineering | 3 |
| 2 | Marketing | 1 |
| 3 | Finance | 2 |
| 4 | Human Resources | 1 |

The subquery references `d.id`, which belongs to the outer query.

**Calculate department average salaries**

```sql
SELECT
    d.name,
    (
        SELECT AVG(e.salary)
        FROM employees e
        WHERE e.department_id = d.id
    ) AS average_salary
FROM departments d;
```

**Calculate department maximum salaries**

```sql
SELECT
    d.name,
    (
        SELECT MAX(e.salary)
        FROM employees e
        WHERE e.department_id = d.id
    ) AS highest_salary
FROM departments d;
```

For departments without employees, COUNT(*) returns zero, while AVG() and MAX() return NULL.

# 🗁 Correlated Subqueries with Multiple Conditions

A correlated subquery can reference multiple outer columns.

Consider finding employees whose salary is greater than the average salary of employees in the same department and whose names are not their own.

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
      AND e2.id <> e.id
);
```

The inner query excludes the current employee before calculating the average.

This answers a different question from comparing an employee against the average salary of the entire department.

**Find customers with orders above their own average order amount**

```sql
SELECT
    o.id,
    o.customer_id,
    o.amount
FROM customer_orders o
WHERE o.amount > (
    SELECT AVG(o2.amount)
    FROM customer_orders o2
    WHERE o2.customer_id = o.customer_id
);
```

Each order is compared with the average order amount for its customer.

# 🗁 Correlated Subqueries with UPDATE

Correlated subqueries can be used in UPDATE statements.

Example:

Increase each employee's salary by 10% if their salary is below their department's average.

```sql
UPDATE employees e
SET salary = salary * 1.10
WHERE salary < (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The inner query calculates the average salary for the department associated with the current employee.

**Update customers based on order activity**

```sql
ALTER TABLE customers
ADD COLUMN has_orders BOOLEAN DEFAULT FALSE;
```

Update the flag for customers who have at least one order:

```sql
UPDATE customers c
SET has_orders = TRUE
WHERE EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

A more complete synchronization that sets both TRUE and FALSE is:

```sql
UPDATE customers c
SET has_orders = EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

# 🗁 Correlated Subqueries with DELETE

A correlated subquery can identify records to delete based on related records.

Example:

Delete customers who have never placed an order:

```sql
DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

Delete employees whose department no longer exists:

```sql
DELETE FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.id = e.department_id
);
```

If a foreign key is enforced without a cascading delete, the second example will generally be unnecessary because the foreign key prevents an employee from referencing a nonexistent department.

# 🗁 Correlated Subqueries vs JOINs

Some correlated subqueries can be rewritten using JOINs.

**Correlated subquery**

Find departments with at least one employee:

```sql
SELECT
    d.id,
    d.name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

**JOIN with DISTINCT**

```sql
SELECT DISTINCT
    d.id,
    d.name
FROM departments d
INNER JOIN employees e
    ON e.department_id = d.id;
```

Both return departments that have employees.

However, JOINs can produce duplicate department rows when several employees belong to the same department. DISTINCT removes those duplicates.

EXISTS naturally expresses the existence requirement without producing duplicate outer rows.

**Correlated subquery for employee counts**

```sql
SELECT
    d.id,
    d.name,
    (
        SELECT COUNT(*)
        FROM employees e
        WHERE e.department_id = d.id
    ) AS employee_count
FROM departments d;
```

**JOIN with GROUP BY**

```sql
SELECT
    d.id,
    d.name,
    COUNT(e.id) AS employee_count
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.id
GROUP BY
    d.id,
    d.name;
```

The JOIN approach calculates counts using grouping.

Both approaches are valid. Choose based on readability, result requirements, and measured performance.

# 🗁 Correlated Subqueries vs Window Functions

Window functions can often solve problems that would otherwise require correlated aggregate subqueries.

**Correlated subquery**

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Window function**

```sql
SELECT
    name,
    salary,
    department_id
FROM (
    SELECT
        name,
        salary,
        department_id,
        AVG(salary) OVER (
            PARTITION BY department_id
        ) AS department_average
    FROM employees
) AS employee_data
WHERE salary > department_average;
```

The window function calculates the average for every department while retaining individual employee rows.

Window functions are often convenient when several calculations must be performed over the same partitions.

Correlated subqueries remain useful when the required logic is naturally expressed as a dependent lookup or existence check.

# 🗁 LATERAL Joins and Correlated Queries

PostgreSQL supports `LATERAL`, which allows a FROM-clause subquery to reference columns from preceding FROM items.

This is useful for correlated row-producing queries.

Example:

```sql
SELECT
    d.name AS department,
    top_employee.name AS employee,
    top_employee.salary
FROM departments d
CROSS JOIN LATERAL (
    SELECT
        e.name,
        e.salary
    FROM employees e
    WHERE e.department_id = d.id
    ORDER BY e.salary DESC
    LIMIT 1
) AS top_employee;
```

For each department, the LATERAL subquery retrieves its highest-paid employee.

Because this uses CROSS JOIN LATERAL, departments without employees are excluded.

Use LEFT JOIN LATERAL to preserve departments without matching employees:

```sql
SELECT
    d.name AS department,
    top_employee.name AS employee,
    top_employee.salary
FROM departments d
LEFT JOIN LATERAL (
    SELECT
        e.name,
        e.salary
    FROM employees e
    WHERE e.department_id = d.id
    ORDER BY e.salary DESC
    LIMIT 1
) AS top_employee ON TRUE;
```

This is a useful PostgreSQL-specific technique for retrieving a limited number of related rows per outer row.

# 🗁 Performance Considerations

Correlated subqueries are logically dependent on outer query values, but their actual execution strategy is determined by PostgreSQL's query planner.

Consider these practices:

**Index correlated lookup columns**

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

This can help queries that repeatedly match employees by department.

For customer orders:

```sql
CREATE INDEX idx_customer_orders_customer_id
ON customer_orders(customer_id);
```

This can help EXISTS and other lookups based on customer relationships.

**Avoid unnecessary repeated calculations**

If the same aggregate is needed in several places, consider using a window function, CTE, or grouped derived table.

**Use EXISTS for existence checks**

EXISTS clearly expresses the requirement to find at least one matching record.

**Use LIMIT for targeted LATERAL lookups**

When only the top few related records are needed, ORDER BY and LIMIT inside a LATERAL subquery can be effective with a suitable index.

For example:

```sql
CREATE INDEX idx_employees_department_salary
ON employees(department_id, salary DESC);
```

This index can help queries that retrieve the highest-paid employee within each department.

**Inspect execution plans**

```sql
EXPLAIN ANALYZE
SELECT
    e.name,
    e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

Review:

* Scan methods.
* Index usage.
* Actual execution time.
* Number of loops.
* Estimated versus actual row counts.
* Expensive repeated operations.

Do not assume that rewriting every correlated subquery will improve performance. Compare actual execution plans.

# 🗁 Common Mistakes

**Forgetting the outer-table reference**

A subquery becomes correlated when it references an outer query column.

Without that reference, it is a non-correlated subquery.

**Using ambiguous column names**

Always qualify columns when the same name exists in multiple tables.

Prefer:

```sql
WHERE e2.department_id = e.department_id
```

Instead of:

```sql
WHERE department_id = department_id
```

**Confusing global and group averages**

An average calculated without a correlation condition may represent the entire table rather than the current department.

**Assuming correlated subqueries always execute once per row**

This describes their logical dependency, not necessarily PostgreSQL's physical execution plan.

**Ignoring NULL results**

An aggregate such as AVG() returns NULL when there are no non-NULL input values.

Comparisons against NULL do not evaluate to TRUE.

**Using EXISTS when joined columns are required**

EXISTS checks for matching rows but does not directly expose their columns to the outer SELECT.

Use JOIN or LATERAL when related columns must be retrieved.

**Using a correlated subquery for a simpler operation**

A JOIN, aggregate query, or window function may express the same requirement more clearly.

**Forgetting duplicate behavior**

JOINs can multiply outer rows when multiple matching records exist. EXISTS does not multiply them.

# 🗁 Practical Exercises

Use the departments, employees, customers, and customer_orders tables created earlier.

**Exercise: Department Comparisons**

* Find employees earning more than their department average.
* Find employees earning less than their department average.
* Find employees earning exactly their department average.
* Find the highest-paid employee in each department.
* Find the lowest-paid employee in each department.
* Find employees earning more than every other employee in their department.

**Exercise: EXISTS and NOT EXISTS**

* Find departments containing employees.
* Find departments without employees.
* Find customers who have placed orders.
* Find customers who have never placed orders.
* Find employees whose department exists.
* Find employees without matching department records in a test dataset.

**Exercise: SELECT Subqueries**

* Display department names and employee counts.
* Display department names and average salaries.
* Display department names and maximum salaries.
* Display customers and their order counts.
* Display customers and their average order amounts.

**Exercise: Multiple Conditions**

* Find employees earning more than the average salary of other employees in their department.
* Find orders exceeding their customer's average order amount.
* Find customers with at least one order above a specified amount.
* Find departments with an employee earning above a specified salary.

**Exercise: UPDATE and DELETE**

* Increase salaries below department averages.
* Set customer activity flags using EXISTS.
* Delete customers without orders.
* Compare the results of EXISTS and NOT EXISTS conditions.

**Exercise: LATERAL**

* Retrieve the highest-paid employee from each department.
* Retrieve the two highest-paid employees from each department.
* Preserve departments without employees using LEFT JOIN LATERAL.
* Compare LATERAL with a window-function solution.

**Exercise: Performance**

* Create an index on employees.department_id.
* Create a composite index on department_id and salary.
* Compare correlated subqueries with JOIN-based queries.
* Compare correlated subqueries with window functions.
* Inspect execution plans using EXPLAIN ANALYZE.

# 🗁 Knowledge Check

* What is a correlated subquery?
* How does it differ from a non-correlated subquery?
* Why does a correlated subquery reference an outer query column?
* Where can correlated subqueries be used?
* How can EXISTS be used with correlated subqueries?
* What is the difference between EXISTS and NOT EXISTS?
* How can you find employees earning more than their department average?
* How can you find the highest-paid employee in each department?
* How can a correlated subquery calculate a value in SELECT?
* How can correlated subqueries be used with UPDATE and DELETE?
* How can a correlated subquery be rewritten using JOIN?
* Why can JOIN produce duplicate rows while EXISTS does not?
* How can a window function replace a correlated aggregate subquery?
* What is a LATERAL join in PostgreSQL?
* What is the difference between CROSS JOIN LATERAL and LEFT JOIN LATERAL?
* Does a correlated subquery always execute physically once per outer row?
* Which indexes can improve correlated lookup performance?
* How can EXPLAIN ANALYZE help investigate correlated subqueries?

# 🗁 Key Takeaways

* A correlated subquery references one or more columns from an outer query.
* Its inner query depends logically on values supplied by the outer query.
* Correlated subqueries are useful for row-dependent calculations and relationship checks.
* EXISTS and NOT EXISTS are common correlated-subquery patterns.
* Aggregate functions can calculate department-specific or customer-specific values.
* Correlated subqueries can appear in SELECT, WHERE, HAVING, UPDATE, and DELETE operations.
* JOINs can replace some correlated subqueries, but duplicate behavior must be considered.
* Window functions can simplify many group-based comparisons.
* PostgreSQL LATERAL allows FROM-clause subqueries to reference preceding FROM items.
* Suitable indexes can improve correlated lookup performance.
* PostgreSQL may optimize correlated queries into different execution strategies.
* EXPLAIN ANALYZE helps determine the actual performance of a query.

# 🗁 Further Reading

* [PostgreSQL Documentation — Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — LATERAL Subqueries](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-LATERAL)
* [PostgreSQL Documentation — Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
