# Common Table Expressions (CTE)

A Common Table Expression (CTE) is a named temporary result set that exists within the scope of a single SQL statement.

CTEs allow you to break complex SQL queries into smaller, logical, and reusable sections.

In PostgreSQL, CTEs are defined using the `WITH` clause.

They are useful for:

* Improving SQL query readability.
* Breaking complex queries into manageable steps.
* Reusing intermediate query results.
* Simplifying nested subqueries.
* Performing recursive queries.
* Organizing data transformations.
* Writing complex INSERT, UPDATE, and DELETE statements.
* Supporting analytical and reporting queries.

# 🗁 Understanding CTEs

Consider a query that calculates the average employee salary and returns employees earning above that average.

Without a CTE:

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

This query is straightforward, but more complex calculations can become difficult to understand when multiple nested subqueries are involved.

Using a CTE:

```sql
WITH average_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM employees
)
SELECT
    e.name,
    e.salary
FROM employees e
CROSS JOIN average_salary a
WHERE e.salary > a.avg_salary;
```

The CTE creates a named result set called `average_salary`.

The main query references that result set as if it were a table.

Conceptually:

```text
WITH average_salary AS (...)
              |
              v
      Temporary result set
              |
              v
       Main SQL query
              |
              v
        Final result
```

A CTE is not a permanent database table. Its definition is available only to the SQL statement in which it is declared.

# 🗁 Basic CTE Syntax

```sql
WITH cte_name AS (
    SELECT
        column1,
        column2
    FROM table_name
    WHERE condition
)
SELECT
    column1,
    column2
FROM cte_name;
```

The structure consists of:

* `WITH`: Starts the CTE definition.
* `cte_name`: Names the temporary result set.
* `AS`: Introduces the CTE query.
* Parentheses: Contain the query that produces the result.
* Main query: Uses the CTE.

A CTE can contain SELECT, INSERT, UPDATE, DELETE, or MERGE statements in supported PostgreSQL contexts. Data-modifying CTEs have additional rules discussed later.

# 🗁 Creating Your Sample Database

Use the following tables for practical examples:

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

# 🗁 Simple CTE

Create a CTE containing employees earning more than 70,000:

```sql
WITH high_salary_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id
    FROM employees
    WHERE salary > 70000
)
SELECT *
FROM high_salary_employees;
```

The CTE filters the employees first. The main query retrieves its result.

You can also select specific columns:

```sql
WITH high_salary_employees AS (
    SELECT
        id,
        name,
        salary
    FROM employees
    WHERE salary > 70000
)
SELECT
    name,
    salary
FROM high_salary_employees
ORDER BY salary DESC;
```

# 🗁 Explicit CTE Column Names

You can explicitly specify column names in the CTE declaration.

```sql
WITH employee_summary (
    employee_id,
    employee_name,
    monthly_salary
) AS (
    SELECT
        id,
        name,
        salary
    FROM employees
)
SELECT *
FROM employee_summary;
```

The declared column names correspond to the columns returned by the CTE query, in order.

This is useful when you want to give calculated columns clearer names.

# 🗁 Multiple CTEs

A single SQL statement can contain multiple CTE definitions.

Separate each CTE with a comma.

```sql
WITH
high_salary_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id
    FROM employees
    WHERE salary > 70000
),
engineering_employees AS (
    SELECT
        id,
        name,
        salary
    FROM employees
    WHERE department_id = 1
)
SELECT *
FROM high_salary_employees;
```

Both CTEs are available to the main query.

You can reference multiple CTEs:

```sql
WITH
high_salary_employees AS (
    SELECT *
    FROM employees
    WHERE salary > 70000
),
engineering_employees AS (
    SELECT *
    FROM employees
    WHERE department_id = 1
)
SELECT
    h.name,
    h.salary
FROM high_salary_employees h
INNER JOIN engineering_employees e
    ON e.id = h.id;
```

This returns employees who satisfy both conditions.

# 🗁 CTEs Referencing Earlier CTEs

A later CTE can reference an earlier CTE in the same WITH clause.

```sql
WITH
department_totals AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
),
large_departments AS (
    SELECT *
    FROM department_totals
    WHERE employee_count >= 2
)
SELECT *
FROM large_departments;
```

Execution logic:

* `department_totals` calculates employee counts and average salaries.
* `large_departments` filters the previous result.
* The main query returns the filtered departments.

This creates a readable sequence of data transformations.

# 🗁 CTEs with JOIN

CTEs can simplify queries involving multiple tables.

Example: Display employees with their department names.

```sql
WITH employee_details AS (
    SELECT
        e.id,
        e.name,
        e.salary,
        d.name AS department_name
    FROM employees e
    INNER JOIN departments d
        ON d.id = e.department_id
)
SELECT *
FROM employee_details
ORDER BY department_name, name;
```

The CTE performs the JOIN, while the main query controls the final output.

**Find departments with their employee counts**

```sql
WITH department_counts AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
)
SELECT
    d.name,
    COALESCE(dc.employee_count, 0) AS employee_count
FROM departments d
LEFT JOIN department_counts dc
    ON dc.department_id = d.id
ORDER BY d.name;
```

The LEFT JOIN preserves departments without employees.

`COALESCE()` replaces the NULL count with zero.

# 🗁 CTEs with Aggregate Functions

CTEs are useful for separating aggregation from filtering or reporting.

Calculate average salaries by department:

```sql
WITH department_averages AS (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    d.name,
    da.average_salary
FROM department_averages da
INNER JOIN departments d
    ON d.id = da.department_id;
```

Find departments whose average salary is greater than 70,000:

```sql
WITH department_averages AS (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    d.name,
    da.average_salary
FROM department_averages da
INNER JOIN departments d
    ON d.id = da.department_id
WHERE da.average_salary > 70000;
```

Find the highest salary in each department:

```sql
WITH department_maximums AS (
    SELECT
        department_id,
        MAX(salary) AS highest_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    d.name,
    dm.highest_salary
FROM department_maximums dm
INNER JOIN departments d
    ON d.id = dm.department_id;
```

# 🗁 CTEs with Window Functions

CTEs can make window-function queries easier to read.

Example: Rank employees by salary within each department.

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id,
        RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM ranked_employees
ORDER BY department_id, salary_rank;
```

Find the highest-paid employee in each department:

```sql
WITH ranked_employees AS (
    SELECT
        id,
        name,
        salary,
        department_id,
        ROW_NUMBER() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC, id
        ) AS row_number
    FROM employees
)
SELECT
    id,
    name,
    salary,
    department_id
FROM ranked_employees
WHERE row_number = 1;
```

`ROW_NUMBER()` assigns a unique sequence within each department. The additional `id` ordering makes the selection deterministic when salaries are equal.

Use `RANK()` instead when you want all employees tied for the highest salary.

# 🗁 CTEs with INSERT

PostgreSQL supports data-modifying statements inside CTEs.

A common pattern is inserting rows and returning the inserted data.

```sql
WITH new_employee AS (
    INSERT INTO employees (
        name,
        salary,
        department_id
    )
    VALUES (
        'Henry',
        72000,
        1
    )
    RETURNING id, name, salary, department_id
)
SELECT *
FROM new_employee;
```

The `RETURNING` clause exposes the inserted row to the main query.

This can be useful when an application needs to perform an insertion and immediately use the resulting data.

# 🗁 CTEs with UPDATE

A CTE can identify records before updating them.

Example: Find employees earning less than 60,000 and increase their salary by 10%.

```sql
WITH employees_to_update AS (
    SELECT id
    FROM employees
    WHERE salary < 60000
)
UPDATE employees e
SET salary = salary * 1.10
FROM employees_to_update u
WHERE e.id = u.id
RETURNING e.id, e.name, e.salary;
```

The CTE identifies the target employee IDs.

The UPDATE statement modifies those employees.

**Calculate and apply a department-based salary adjustment**

```sql
WITH department_averages AS (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
UPDATE employees e
SET salary = salary * 1.05
FROM department_averages da
WHERE da.department_id = e.department_id
  AND e.salary < da.average_salary
RETURNING e.name, e.salary;
```

Employees earning below their department average receive a 5% increase.

# 🗁 CTEs with DELETE

A CTE can identify records that should be deleted.

Example:

```sql
WITH employees_to_delete AS (
    SELECT id
    FROM employees
    WHERE salary < 50000
)
DELETE FROM employees e
USING employees_to_delete d
WHERE e.id = d.id
RETURNING e.id, e.name, e.salary;
```

The CTE identifies employees earning below 50,000.

The DELETE statement removes them and returns the deleted rows.

**Delete and archive records**

Suppose an archive table exists:

```sql
CREATE TABLE employee_archive (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary NUMERIC(12, 2) NOT NULL,
    department_id BIGINT,
    archived_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

A data-modifying CTE can delete employees while inserting their deleted records into the archive:

```sql
WITH deleted_employees AS (
    DELETE FROM employees
    WHERE salary < 50000
    RETURNING
        id,
        name,
        salary,
        department_id
)
INSERT INTO employee_archive (
    id,
    name,
    salary,
    department_id
)
SELECT
    id,
    name,
    salary,
    department_id
FROM deleted_employees
RETURNING *;
```

The DELETE operation returns the deleted rows, which are then inserted into the archive table.

The statement executes as one SQL statement within the current transaction.

# 🗁 Data-Modifying CTEs

PostgreSQL supports data-modifying statements inside WITH clauses.

These include:

* INSERT
* UPDATE
* DELETE
* MERGE

Important PostgreSQL characteristics:

* A data-modifying CTE executes once and to completion.
* Its RETURNING output forms the temporary result relation.
* Data-modifying CTEs and the main statement use the same snapshot.
* Their execution order should not be assumed from their textual order.
* Do not attempt to modify the same row more than once in a single statement using multiple data-modifying CTEs.
* Use RETURNING to pass affected rows between operations.

Example:

```sql
WITH
inserted_department AS (
    INSERT INTO departments (name)
    VALUES ('Research')
    RETURNING id, name
),
inserted_employee AS (
    INSERT INTO employees (
        name,
        salary,
        department_id
    )
    SELECT
        'Olivia',
        85000,
        id
    FROM inserted_department
    RETURNING id, name, department_id
)
SELECT *
FROM inserted_employee;
```

The second CTE uses the department inserted by the first CTE.

This is a useful way to perform related data modifications in one statement.

# 🗁 CTEs vs Subqueries

A CTE and a subquery can often express the same logic.

**Using a subquery**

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

**Using a CTE**

```sql
WITH average_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM employees
)
SELECT
    e.name,
    e.salary
FROM employees e
CROSS JOIN average_salary a
WHERE e.salary > a.avg_salary;
```

Comparison:

| Feature | CTE | Subquery |
|---|---|---|
| Syntax | WITH clause | Nested SELECT |
| Naming | Named result set | Usually derived from query position |
| Readability | Helpful for multi-step queries | Helpful for smaller queries |
| Reuse | Can be referenced multiple times in a statement | Usually repeated if needed |
| Recursive queries | Supported with WITH RECURSIVE | Not directly supported as an ordinary subquery |
| Scope | One SQL statement | The containing query |

Choose the structure that makes the query easiest to understand and maintain.

# 🗁 CTEs vs Temporary Tables

A CTE and a temporary table are not the same.

| Feature | CTE | Temporary table |
|---|---|---|
| Lifetime | One SQL statement | Session or transaction scope |
| Storage | Query execution result; may be materialized | Stored in a temporary database relation |
| Reuse | Within its statement | Across multiple statements |
| Indexes | No independent indexes on the CTE result | Can have indexes |
| Creation | WITH clause | CREATE TEMP TABLE |
| Recursive logic | Supported | Requires separate recursive query logic |

Example temporary table:

```sql
CREATE TEMP TABLE high_salary_employees AS
SELECT *
FROM employees
WHERE salary > 70000;
```

Use a CTE for statement-level query organization.

Use a temporary table when intermediate results must be reused across multiple statements or require their own indexes.

# 🗁 CTE Materialization in PostgreSQL

A CTE is a logical query component, not necessarily a physically stored intermediate table.

PostgreSQL can inline eligible CTEs into the surrounding query.

This allows the optimizer to consider the CTE and outer query together.

PostgreSQL 12 and later support explicit materialization controls:

* `MATERIALIZED`
* `NOT MATERIALIZED`

**MATERIALIZED**

```sql
WITH employee_summary AS MATERIALIZED (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM employee_summary;
```

MATERIALIZED forces the CTE result to be calculated separately rather than folded into the surrounding query.

This can be useful when an intermediate result should be evaluated once and reused.

**NOT MATERIALIZED**

```sql
WITH employee_summary AS NOT MATERIALIZED (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM employee_summary
WHERE average_salary > 70000;
```

NOT MATERIALIZED allows the CTE to be folded into the parent query when PostgreSQL can do so.

This can enable optimizations such as predicate pushdown.

It may also cause repeated computation when the CTE is referenced multiple times.

**Important considerations**

* PostgreSQL normally folds eligible, non-recursive, side-effect-free CTEs when referenced once.
* Multiply referenced CTEs are normally materialized by default.
* MATERIALIZED and NOT MATERIALIZED can influence the optimization strategy.
* Recursive CTEs and data-modifying CTEs have different execution rules.
* Do not assume materialization always improves performance.
* Measure with EXPLAIN ANALYZE.

# 🗁 CTE Scope and Naming

A CTE exists only within the SQL statement where it is declared.

This works:

```sql
WITH employee_data AS (
    SELECT *
    FROM employees
)
SELECT *
FROM employee_data;
```

This does not work as a separate subsequent statement:

```sql
SELECT *
FROM employee_data;
```

The second statement cannot access the CTE because its scope has ended.

CTE names should be descriptive.

Good names:

```text
high_salary_employees
department_totals
active_customers
monthly_sales
employee_rankings
```

Avoid unclear names:

```text
data
temp
result
x
```

Clear names make complex SQL easier to maintain.

# 🗁 Common Mistakes

**Forgetting the CTE name**

Every CTE needs a name after WITH.

**Missing parentheses**

The CTE query must be enclosed in parentheses.

**Forgetting commas between CTEs**

Multiple CTE definitions must be separated by commas.

**Referencing a later CTE too early**

A non-recursive CTE normally references earlier CTEs, not later ones.

**Assuming CTEs are permanent tables**

A CTE exists only for its SQL statement.

**Assuming every CTE is materialized**

PostgreSQL may inline eligible CTEs.

**Using CTEs unnecessarily**

For a simple query, a normal SELECT or subquery may be clearer.

**Ignoring data-modifying CTE behavior**

Data-modifying CTEs have snapshot and execution semantics that differ from ordinary sequential application statements.

**Assuming textual order controls modification order**

Do not rely on the order of data-modifying CTE definitions to determine execution order. Connect operations through RETURNING results.

# 🗁 Practical Exercises

Use the sample departments and employees tables.

**Basic CTE exercises**

* Create a CTE containing employees earning more than 60,000.
* Create a CTE containing employees from Engineering.
* Retrieve employee names and salaries from a CTE.
* Rename CTE output columns explicitly.
* Sort the final CTE result by salary.

**Multiple CTE exercises**

* Create a CTE calculating employee counts by department.
* Create another CTE filtering departments with at least two employees.
* Retrieve the final result.
* Create one CTE for average salaries and another for above-average employees.
* Reference multiple CTEs in a single JOIN.

**Aggregate exercises**

* Calculate average salary by department.
* Calculate maximum salary by department.
* Calculate minimum salary by department.
* Find departments with average salaries above 70,000.
* Include departments without employees.

**Window-function exercises**

* Rank employees by salary within each department.
* Find the highest-paid employee in each department.
* Find the top two employees in each department.
* Compare ROW_NUMBER(), RANK(), and DENSE_RANK() inside CTEs.

**Data-modifying exercises**

* Insert an employee using a data-modifying CTE.
* Update employees selected through a CTE.
* Delete selected employees using a CTE.
* Archive deleted employee records using DELETE RETURNING.
* Insert a department and then insert an employee into it through dependent CTEs.

**Materialization exercises**

* Compare a default CTE with MATERIALIZED.
* Compare a default CTE with NOT MATERIALIZED.
* Use EXPLAIN ANALYZE to inspect their execution plans.
* Investigate a CTE referenced multiple times.
* Compare CTE performance with a temporary table.

# 🗁 Knowledge Check

* What is a Common Table Expression?
* Which SQL clause defines a CTE?
* What is the scope of a CTE?
* Can a query contain multiple CTEs?
* Can a CTE reference an earlier CTE?
* How can explicit CTE column names be declared?
* How can CTEs simplify JOIN operations?
* How can aggregate functions be used inside CTEs?
* How can window functions be used inside CTEs?
* What is a data-modifying CTE?
* How does RETURNING work with a data-modifying CTE?
* What is the difference between a CTE and a subquery?
* What is the difference between a CTE and a temporary table?
* What does MATERIALIZED do?
* What does NOT MATERIALIZED do?
* When can PostgreSQL inline a CTE?
* Why should execution order not be assumed for data-modifying CTEs?
* How can EXPLAIN ANALYZE help evaluate CTE performance?

# 🗁 Key Takeaways

* A CTE is a named temporary result set defined with WITH.
* CTEs exist only within a single SQL statement.
* Multiple CTEs can be defined in one WITH clause.
* Later CTEs can reference earlier CTEs.
* CTEs improve readability by separating complex queries into logical steps.
* CTEs can work with JOINs, aggregate functions, and window functions.
* PostgreSQL supports data-modifying CTEs using INSERT, UPDATE, DELETE, and MERGE.
* RETURNING allows data-modifying CTEs to pass affected rows to other query components.
* CTEs differ from both subqueries and temporary tables.
* PostgreSQL can inline eligible CTEs or materialize them.
* MATERIALIZED and NOT MATERIALIZED provide control over CTE optimization behavior.
* EXPLAIN ANALYZE helps evaluate actual query performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
* [PostgreSQL Documentation — Common Table Expressions](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH)
* [PostgreSQL Documentation — Data-Modifying Statements in WITH](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-MODIFYING)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
