# SQL Subqueries

A subquery is a SQL query written inside another SQL statement.

Subqueries allow you to use the result of one query as input for another query. They help break complex database operations into smaller, logical parts.

Subqueries are commonly used for:

* Filtering records based on another query.
* Finding employees with salaries above the average.
* Retrieving customers who have placed orders.
* Comparing values against calculated results.
* Checking whether related records exist.
* Finding minimum and maximum values.
* Performing calculations using intermediate results.
* Building complex reporting queries.

A subquery is also called an inner query or nested query, while the query containing it is called the outer query.

# 🗁 Understanding Subqueries

Consider two tables:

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

The tables contain the following relationships:

**Departments**

| id | name |
| ---: | --- |
| 1 | Engineering |
| 2 | Marketing |
| 3 | Finance |
| 4 | Human Resources |

**Employees**

| id | name | salary | department_id |
| ---: | --- | ---: | ---: |
| 1 | Alice | 80000 | 1 |
| 2 | Bob | 65000 | 1 |
| 3 | Charlie | 55000 | 2 |
| 4 | David | 90000 | 3 |
| 5 | Emma | 70000 | 3 |
| 6 | Frank | 45000 | 4 |
| 7 | Grace | 95000 | 1 |

Suppose you want to retrieve employees earning more than the average salary.

You could first calculate the average:

```sql
SELECT AVG(salary)
FROM employees;
```

Then use the result in another query:

```sql
SELECT *
FROM employees
WHERE salary > 71428.57;
```

A subquery combines these operations into a single SQL statement:

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query calculates the average salary. The outer query retrieves employees earning more than that average.

# 🗁 Subquery Syntax

General syntax:

```sql
SELECT column1, column2
FROM table_name
WHERE column_name operator (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

A subquery is enclosed in parentheses.

The inner query produces a result that the outer query uses.

Subqueries can appear in several SQL clauses:

* SELECT
* FROM
* WHERE
* HAVING
* INSERT
* UPDATE
* DELETE

Their behavior depends on where they are used and how many rows and columns they return.

# 🗁 Scalar Subqueries

A scalar subquery returns exactly one row containing one column.

Its result is a single value that can be used in expressions.

Example:

```sql
SELECT
    name,
    salary,
    (
        SELECT AVG(salary)
        FROM employees
    ) AS average_salary
FROM employees;
```

Possible result:

| name | salary | average_salary |
| --- | ---: | ---: |
| Alice | 80000 | 71428.57 |
| Bob | 65000 | 71428.57 |
| Charlie | 55000 | 71428.57 |
| David | 90000 | 71428.57 |
| Emma | 70000 | 71428.57 |
| Frank | 45000 | 71428.57 |
| Grace | 95000 | 71428.57 |

The subquery calculates one value, which is included in every output row.

**Scalar subquery rules**

* It must return one column.
* It can return zero or one row without causing an error.
* If it returns zero rows, its scalar result is NULL.
* If it returns more than one row, PostgreSQL raises an error.
* If it returns one row containing NULL, the result is NULL.

Example of a scalar subquery:

```sql
SELECT
    name,
    salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

# 🗁 Subqueries with Comparison Operators

A scalar subquery can be used with comparison operators.

Common operators include:

| Operator | Meaning |
| --- | --- |
| `=` | Equal |
| `<>` | Not equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

**Find employees earning more than the average salary**

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

**Find employees earning less than the average salary**

```sql
SELECT *
FROM employees
WHERE salary < (
    SELECT AVG(salary)
    FROM employees
);
```

**Find employees earning the highest salary**

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT MAX(salary)
    FROM employees
);
```

**Find employees earning the lowest salary**

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT MIN(salary)
    FROM employees
);
```

These queries use aggregate functions inside subqueries to calculate values for the outer query.

# 🗁 Subqueries with IN

`IN` checks whether a value matches any value returned by a subquery.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE column_name IN (
    SELECT column_name
    FROM another_table
);
```

Example:

Find employees who belong to the Engineering or Finance departments:

```sql
SELECT *
FROM employees
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE name IN ('Engineering', 'Finance')
);
```

The inner query returns the department IDs matching the specified names.

The outer query retrieves employees whose department_id matches one of those IDs.

**Find employees in departments with specific names**

```sql
SELECT *
FROM employees
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE name LIKE '%ing%'
);
```

**IN with multiple values**

```sql
SELECT *
FROM employees
WHERE department_id IN (1, 3);
```

The IN operator can work with either a list of values or a subquery.

# 🗁 Subqueries with NOT IN

`NOT IN` retrieves records whose values do not match any value returned by the subquery.

Example:

```sql
SELECT *
FROM employees
WHERE department_id NOT IN (
    SELECT id
    FROM departments
    WHERE name = 'Engineering'
);
```

This retrieves employees who do not belong to Engineering.

**Important NULL behavior**

If a NOT IN subquery returns NULL, the result can become UNKNOWN rather than TRUE.

For example:

```sql
SELECT 1
WHERE 1 NOT IN (2, NULL);
```

This returns no rows.

When nullable values are possible, `NOT EXISTS` is often a safer alternative.

# 🗁 Subqueries with ANY

`ANY` compares a value with at least one value returned by a subquery.

It is also known as `SOME` in PostgreSQL.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE column_name operator ANY (
    SELECT column_name
    FROM another_table
);
```

Example:

Find employees earning more than at least one employee in department 2:

```sql
SELECT *
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department_id = 2
);
```

Department 2 contains Charlie, whose salary is 55000.

Therefore, employees earning more than 55000 satisfy this condition.

**ANY with different operators**

```sql
SELECT *
FROM employees
WHERE salary = ANY (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

This behaves like IN for equality comparisons.

Another example:

```sql
SELECT *
FROM employees
WHERE salary < ANY (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

This retrieves employees whose salary is less than at least one Engineering employee's salary.

# 🗁 Subqueries with ALL

`ALL` compares a value against every value returned by a subquery.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE column_name operator ALL (
    SELECT column_name
    FROM another_table
);
```

Example:

Find employees earning more than every employee in department 2:

```sql
SELECT *
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department_id = 2
);
```

Because department 2 has an employee earning 55000, this query retrieves employees earning more than 55000.

**Find employees earning less than every Engineering employee**

```sql
SELECT *
FROM employees
WHERE salary < ALL (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

This retrieves employees earning less than every employee in Engineering.

**ANY vs ALL**

| Expression | Meaning |
| --- | --- |
| `> ANY` | Greater than at least one value |
| `> ALL` | Greater than every value |
| `< ANY` | Less than at least one value |
| `< ALL` | Less than every value |
| `= ANY` | Equal to at least one value |
| `<> ALL` | Different from every value |

An empty subquery has important semantics:

* `ANY` over an empty result is FALSE.
* `ALL` over an empty result is TRUE.

NULL values in the subquery can also cause UNKNOWN results when no decisive comparison is found.

# 🗁 Subqueries with EXISTS

`EXISTS` checks whether a subquery returns at least one row.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE EXISTS (
    SELECT 1
    FROM another_table
    WHERE condition
);
```

Example:

Find departments that have at least one employee:

```sql
SELECT *
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

EXISTS returns TRUE when the inner query produces at least one row.

The actual selected values inside the EXISTS subquery are generally irrelevant. `SELECT 1` is a common convention.

**Find departments without employees**

```sql
SELECT *
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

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
    amount NUMERIC(12, 2) NOT NULL
);
```

Retrieve customers who have placed at least one order:

```sql
SELECT *
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

EXISTS is particularly useful for checking relationships between tables.

# 🗁 Subqueries with SELECT

A subquery can appear inside the SELECT clause to calculate an additional value for each output row.

Example:

```sql
SELECT
    name,
    salary,
    (
        SELECT AVG(salary)
        FROM employees
    ) AS company_average
FROM employees;
```

**Calculate department employee counts**

```sql
SELECT
    d.name,
    (
        SELECT COUNT(*)
        FROM employees e
        WHERE e.department_id = d.id
    ) AS employee_count
FROM departments d;
```

This produces one employee count for every department.

The inner query references the outer query's department ID. This is a correlated subquery, which will be covered in the next document.

# 🗁 Subqueries with FROM

A subquery can be used as a temporary result set in the FROM clause.

This is commonly called a derived table.

Syntax:

```sql
SELECT columns
FROM (
    SELECT columns
    FROM table_name
) AS derived_table;
```

Example:

```sql
SELECT *
FROM (
    SELECT
        name,
        salary
    FROM employees
    WHERE salary > 60000
) AS high_salary_employees;
```

The inner query retrieves employees earning more than 60000.

The outer query reads the result as a temporary table.

**Calculate average salary from a derived table**

```sql
SELECT AVG(salary) AS average_salary
FROM (
    SELECT salary
    FROM employees
    WHERE department_id = 1
) AS engineering_employees;
```

**Filter aggregated results**

```sql
SELECT *
FROM (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
) AS department_salaries
WHERE average_salary > 60000;
```

The inner query calculates average salaries by department.

The outer query filters the aggregated result.

A derived table must have an alias in PostgreSQL.

# 🗁 Subqueries with HAVING

Subqueries can be used with HAVING to filter grouped results based on another calculation.

Example:

Find departments whose average salary is greater than the overall company average:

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

The inner query calculates the overall average salary.

The outer query calculates the average salary for each department and filters the groups.

# 🗁 Subqueries with INSERT

A subquery can provide data for an INSERT statement.

Example:

```sql
CREATE TABLE high_salary_employees (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    salary NUMERIC(12, 2)
);
```

Insert employees earning more than the average salary:

```sql
INSERT INTO high_salary_employees (
    id,
    name,
    salary
)
SELECT
    id,
    name,
    salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The SELECT statement retrieves the qualifying employees, and INSERT stores those rows in the destination table.

This is useful for creating summary tables and copying selected records.

# 🗁 Subqueries with UPDATE

A subquery can supply values or conditions for an UPDATE statement.

Example:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department_id = (
    SELECT id
    FROM departments
    WHERE name = 'Engineering'
);
```

This increases Engineering employee salaries by 10%.

The subquery returns the department ID used by the outer UPDATE.

**Update using a calculated value**

```sql
UPDATE employees
SET salary = (
    SELECT AVG(salary)
    FROM employees
)
WHERE name = 'Frank';
```

This sets Frank's salary to the overall average salary.

# 🗁 Subqueries with DELETE

A subquery can identify records to delete.

Example:

Delete employees belonging to the Human Resources department:

```sql
DELETE FROM employees
WHERE department_id = (
    SELECT id
    FROM departments
    WHERE name = 'Human Resources'
);
```

**Delete customers without orders**

```sql
DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM customer_orders o
    WHERE o.customer_id = c.id
);
```

This removes customers who do not have any matching order records.

For production operations, inspect the matching records before executing destructive statements.

# 🗁 Multi-Column Subqueries

A subquery can return multiple columns when used in a row comparison.

Example:

Find employees whose department and salary match a department-and-salary combination returned by another query:

```sql
SELECT *
FROM employees
WHERE (department_id, salary) IN (
    SELECT
        department_id,
        MAX(salary)
    FROM employees
    GROUP BY department_id
);
```

This retrieves employees earning the maximum salary in their respective departments.

The outer row comparison checks both values together.

A row-constructor comparison requires compatible column counts and types.

# 🗁 Subqueries with Aggregate Functions

Subqueries are frequently combined with aggregate functions.

**Find employees earning the maximum salary**

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT MAX(salary)
    FROM employees
);
```

**Find employees earning the minimum salary**

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT MIN(salary)
    FROM employees
);
```

**Find employees earning above the average salary**

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

**Find departments with more than two employees**

```sql
SELECT *
FROM departments
WHERE id IN (
    SELECT department_id
    FROM employees
    GROUP BY department_id
    HAVING COUNT(*) > 2
);
```

# 🗁 Subqueries vs JOINs

Subqueries and JOINs can often solve similar problems, but their structure and intended use differ.

**Subquery approach**

```sql
SELECT *
FROM employees
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE name = 'Engineering'
);
```

**JOIN approach**

```sql
SELECT e.*
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id
WHERE d.name = 'Engineering';
```

Both queries retrieve employees belonging to Engineering.

**Comparison**

| Feature | Subquery | JOIN |
| --- | --- | --- |
| Main purpose | Use another query's result | Combine related tables |
| Readability | Often clear for filtering conditions | Often clear for combining columns |
| Aggregation | Useful for intermediate calculations | Also supports aggregation |
| Relationship checks | EXISTS and NOT EXISTS | JOIN conditions |
| Multiple table columns | Possible through derived tables and joins | Directly available |
| Performance | Depends on query structure and planner | Depends on query structure and planner |

Neither approach is automatically faster.

PostgreSQL's query planner may transform equivalent SQL statements into similar execution plans.

Choose the structure that communicates the intended operation clearly, then measure performance when necessary.

# 🗁 Subquery Performance Considerations

Subqueries are useful, but their performance depends on the amount of data, indexes, query structure, and execution plan.

**Use indexes on filtering columns**

For example:

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

This can help queries that filter or match employees by department.

**Avoid unnecessary repeated calculations**

If an expensive calculation is repeated in several places, consider a derived table, CTE, or another query structure that makes the calculation easier to manage.

**Use EXISTS for existence checks**

When you only need to know whether matching rows exist, EXISTS expresses that intention directly.

**Check query execution plans**

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE name = 'Engineering'
);
```

EXPLAIN ANALYZE executes the query and reports actual execution statistics.

Use it to investigate query performance rather than assuming that one SQL style is faster.

# 🗁 Common Mistakes

**Returning multiple rows from a scalar subquery**

Incorrect:

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

The inner query may return several salaries, causing a scalar subquery error.

Use IN, ANY, ALL, or an appropriate aggregate when multiple values are expected.

**Returning multiple columns from a scalar subquery**

A scalar subquery must return exactly one column.

Use a row comparison when multiple columns are required.

**Forgetting parentheses**

Subqueries must be enclosed in parentheses.

**Forgetting a derived-table alias**

PostgreSQL requires an alias for a subquery used in FROM.

Correct:

```sql
SELECT *
FROM (
    SELECT name, salary
    FROM employees
) AS employee_data;
```

**Ignoring NULL with NOT IN**

A NULL returned by a NOT IN subquery can cause unexpected results.

Consider NOT EXISTS when appropriate.

**Using a subquery unnecessarily**

A simple JOIN or direct filter may be easier to understand.

**Assuming subqueries are always slower**

PostgreSQL can optimize many subqueries. Performance should be evaluated using execution plans.

**Using a subquery that returns no rows**

A scalar subquery returning no rows produces NULL. This can affect comparisons and calculations.

**Ignoring duplicate values**

IN and EXISTS check membership or existence, so duplicate values in their subqueries do not change the logical result.

# 🗁 Practical Exercises

Use the departments and employees tables created earlier.

**Exercise: Scalar Subqueries**

* Find employees earning more than the average salary.
* Find employees earning less than the average salary.
* Find the highest-paid employee.
* Find the lowest-paid employee.
* Display the company average salary beside every employee.
* Find employees earning exactly the average salary, if any.

**Exercise: IN and NOT IN**

* Find employees in Engineering.
* Find employees in Finance.
* Find employees in Engineering or Marketing.
* Find employees outside Engineering.
* Find departments containing employees.
* Investigate how NULL values affect NOT IN.

**Exercise: ANY and ALL**

* Find employees earning more than ANY employee in Marketing.
* Find employees earning more than ALL employees in Marketing.
* Find employees earning less than ANY employee in Engineering.
* Find employees earning less than ALL employees in Engineering.
* Compare the results of ANY and ALL.

**Exercise: EXISTS and NOT EXISTS**

* Find departments with employees.
* Find departments without employees.
* Find customers with orders.
* Find customers without orders.
* Compare EXISTS with IN for relationship checks.

**Exercise: FROM and HAVING**

* Calculate the average salary by department.
* Find departments with average salaries above the company average.
* Create a derived table containing employees earning more than 60000.
* Count employees using a derived table.
* Calculate the maximum salary for every department.

**Exercise: INSERT, UPDATE, and DELETE**

* Insert employees earning above the average salary into another table.
* Increase salaries for Engineering employees.
* Set a selected employee's salary to the company average.
* Delete employees belonging to a selected department.
* Find and delete customers without orders.

**Exercise: Multi-Column Subqueries**

* Find the highest-paid employee in each department.
* Retrieve employees whose department and salary match the maximum salary combination.
* Compare multi-column IN with JOIN-based solutions.

**Exercise: Performance**

* Create an index on department_id.
* Run an IN-based query using EXPLAIN ANALYZE.
* Run an equivalent JOIN-based query.
* Compare their execution plans.
* Investigate how EXISTS behaves with indexed relationship columns.

# 🗁 Knowledge Check

* What is a subquery?
* What is the difference between an inner query and an outer query?
* Where can subqueries be used in SQL?
* What is a scalar subquery?
* What happens when a scalar subquery returns more than one row?
* What happens when a scalar subquery returns no rows?
* How does IN work with a subquery?
* What is the difference between IN and NOT IN?
* What does ANY mean?
* What does ALL mean?
* What is the difference between `> ANY` and `> ALL`?
* What does EXISTS check?
* Why is SELECT 1 commonly used with EXISTS?
* What is a derived table?
* Why does a subquery in FROM require an alias in PostgreSQL?
* How can subqueries be used with HAVING?
* How can subqueries be used with INSERT, UPDATE, and DELETE?
* What is a multi-column subquery?
* What is the difference between subqueries and JOINs?
* Are subqueries always slower than JOINs?
* How can EXPLAIN ANALYZE help investigate subquery performance?

# 🗁 Key Takeaways

* A subquery is a SQL query nested inside another SQL statement.
* The inner query provides data or conditions for the outer query.
* Scalar subqueries return one column and at most one row.
* IN checks whether a value matches any value returned by a subquery.
* NOT IN can produce unexpected results when NULL values are present.
* ANY compares a value against at least one returned value.
* ALL compares a value against every returned value.
* EXISTS checks whether a subquery returns at least one row.
* NOT EXISTS checks whether no matching rows exist.
* A subquery in FROM creates a derived table and requires an alias.
* Subqueries can be used with SELECT, INSERT, UPDATE, DELETE, WHERE, and HAVING.
* Aggregate functions can provide calculated values for outer queries.
* Multi-column subqueries support row-based comparisons.
* Subqueries and JOINs can often express equivalent operations.
* PostgreSQL's query planner optimizes many subquery patterns.
* Indexes and execution plans help evaluate performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL Documentation — Query Planning](https://www.postgresql.org/docs/current/planner-optimizer.html)
