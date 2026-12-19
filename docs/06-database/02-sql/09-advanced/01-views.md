# SQL Views

A **SQL View** is a virtual table created from the result of a SQL query.

A view allows you to save a query and access its result as if it were a regular table.

Instead of repeatedly writing complex SQL statements, you can create a view once and query it whenever needed.

Views are commonly used for:

* Simplifying complex queries.
* Reusing SQL logic.
* Hiding sensitive columns.
* Organizing database access.
* Creating reporting interfaces.
* Providing abstraction over underlying tables.
* Maintaining consistent business logic.

In PostgreSQL, a regular view stores its query definition, not the result data itself. When you query the view, PostgreSQL executes its underlying query against the current data.

# 🗁 Understanding SQL Views

Consider an `employees` table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2),
    hire_date DATE DEFAULT CURRENT_DATE
);
```

Suppose you frequently need to retrieve employee names, departments, and hire dates.

Without a view:

```sql
SELECT
    id,
    name,
    department,
    hire_date
FROM employees;
```

You can create a view to save this query:

```sql
CREATE VIEW employee_directory AS
SELECT
    id,
    name,
    department,
    hire_date
FROM employees;
```

Now you can query it like a table:

```sql
SELECT *
FROM employee_directory;
```

The view provides a reusable interface to the underlying employees table.

# 🗁 CREATE VIEW

The `CREATE VIEW` statement creates a new view in the database.

Syntax:

```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

Example:

```sql
CREATE VIEW active_employees AS
SELECT
    id,
    name,
    department
FROM employees
WHERE department IS NOT NULL;
```

Query the view:

```sql
SELECT *
FROM active_employees;
```

The view returns employees whose department is not NULL.

**Creating a view with selected columns**

```sql
CREATE VIEW employee_contacts AS
SELECT
    id,
    name,
    email
FROM employees;
```

**Creating a view with filtering**

```sql
CREATE VIEW high_salary_employees AS
SELECT
    id,
    name,
    salary
FROM employees
WHERE salary >= 80000;
```

**Creating a view with calculated columns**

```sql
CREATE VIEW employee_annual_salary AS
SELECT
    id,
    name,
    salary,
    salary * 12 AS annual_salary
FROM employees;
```

**Creating a view using multiple tables**

```sql
CREATE VIEW employee_department_details AS
SELECT
    e.id,
    e.name,
    d.department_name
FROM employees AS e
INNER JOIN departments AS d
    ON e.department_id = d.id;
```

A view can contain joins, filtering, calculations, aggregations, and other supported SQL query expressions.

# 🗁 Querying a View

Once created, a view can be queried using standard SELECT statements.

```sql
SELECT *
FROM employee_directory;
```

You can also retrieve specific columns:

```sql
SELECT
    name,
    department
FROM employee_directory;
```

Filter the view:

```sql
SELECT *
FROM employee_directory
WHERE department = 'Engineering';
```

Sort the result:

```sql
SELECT *
FROM employee_directory
ORDER BY name ASC;
```

Combine it with other tables:

```sql
SELECT
    ev.name,
    d.department_name
FROM employee_directory AS ev
INNER JOIN departments AS d
    ON ev.department = d.department_name;
```

A view can be used in many places where a table reference is valid in a query.

# 🗁 CREATE OR REPLACE VIEW

`CREATE OR REPLACE VIEW` creates a view if it does not exist or replaces its existing query definition.

Syntax:

```sql
CREATE OR REPLACE VIEW view_name AS
SELECT ...;
```

Example:

```sql
CREATE OR REPLACE VIEW employee_directory AS
SELECT
    id,
    name,
    email,
    department,
    hire_date
FROM employees;
```

The existing view is updated to include the email column.

PostgreSQL requires existing output columns to retain compatible names, order, and data types when using `CREATE OR REPLACE VIEW`. New columns can be added at the end of the existing column list.

For incompatible structural changes, you may need to drop and recreate the view, while considering its dependencies.

# 🗁 ALTER VIEW

`ALTER VIEW` changes properties of an existing view.

It does not generally replace the underlying SELECT query. Use `CREATE OR REPLACE VIEW` to update the query definition.

Examples:

**Rename a view**

```sql
ALTER VIEW employee_directory
RENAME TO staff_directory;
```

**Change the schema of a view**

```sql
ALTER VIEW staff_directory
SET SCHEMA reporting;
```

**Change a view's owner**

```sql
ALTER VIEW staff_directory
OWNER TO reporting_admin;
```

**Set a view option**

```sql
ALTER VIEW staff_directory
SET (security_barrier = true);
```

The `security_barrier` option is useful for certain views designed to enforce security boundaries.

# 🗁 DROP VIEW

`DROP VIEW` removes a view from the database.

Syntax:

```sql
DROP VIEW view_name;
```

Example:

```sql
DROP VIEW employee_directory;
```

**DROP VIEW IF EXISTS**

Avoid an error when the view does not exist:

```sql
DROP VIEW IF EXISTS employee_directory;
```

**Drop multiple views**

```sql
DROP VIEW
    employee_directory,
    active_employees;
```

**DROP VIEW CASCADE**

Remove the view and dependent objects that depend on it:

```sql
DROP VIEW employee_directory CASCADE;
```

Use CASCADE carefully because it can remove additional database objects.

**DROP VIEW RESTRICT**

Prevent removal when dependent objects exist:

```sql
DROP VIEW employee_directory RESTRICT;
```

`RESTRICT` is the default behavior.

# 🗁 Views vs Tables

Views and tables are both queried using SQL, but they serve different purposes.

| Feature | Table | Regular View |
| --- | --- | --- |
| Stores rows directly | Yes | No |
| Stores a query definition | No | Yes |
| Supports SELECT | Yes | Yes |
| Can simplify complex queries | Not its primary purpose | Yes |
| Reflects underlying table changes | Stores its own data | Uses current underlying data |
| Requires storage for its rows | Yes | No separate result storage |
| Can provide restricted column access | Through permissions | Yes |

A regular view does not create a separate copy of the underlying rows.

# 🗁 Views vs Materialized Views

PostgreSQL also supports materialized views.

A materialized view stores the result of its query physically.

| Feature | Regular View | Materialized View |
| --- | --- | --- |
| Stores query definition | Yes | Yes |
| Stores query result | No | Yes |
| Automatically reflects source changes | Yes, when queried | No |
| Requires refresh | No | Yes |
| Suitable for reusable queries | Yes | Yes |
| Useful for expensive reporting queries | Sometimes | Often |

Example regular view:

```sql
CREATE VIEW department_salary_summary AS
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

Example materialized view:

```sql
CREATE MATERIALIZED VIEW department_salary_summary_cache AS
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

Refresh the materialized view:

```sql
REFRESH MATERIALIZED VIEW department_salary_summary_cache;
```

The regular view evaluates its query when accessed, whereas the materialized view reads its stored result until refreshed.

Materialized views are covered separately in the next topic.

# 🗁 Updating Data Through Views

Some PostgreSQL views are automatically updatable.

This means you can use `INSERT`, `UPDATE`, and `DELETE` through the view, and PostgreSQL applies the changes to the underlying table.

Example:

```sql
CREATE VIEW employee_basic_info AS
SELECT
    id,
    name,
    email
FROM employees;
```

Update an employee through the view:

```sql
UPDATE employee_basic_info
SET name = 'Alice Smith'
WHERE id = 1;
```

PostgreSQL updates the corresponding row in the underlying `employees` table.

Insert through the view:

```sql
INSERT INTO employee_basic_info (
    name,
    email
)
VALUES (
    'John Smith',
    'john@example.com'
);
```

The insert is applied to the underlying table. Any omitted required columns must have defaults or otherwise permit NULL values.

Delete through the view:

```sql
DELETE FROM employee_basic_info
WHERE id = 1;
```

The corresponding employee row is deleted from the underlying table.

**Important:** Not every view is automatically updatable.

Views containing certain query constructs, such as the following, are generally not automatically updatable:

* Aggregate functions.
* GROUP BY.
* HAVING.
* DISTINCT.
* UNION or other set operations.
* Window functions.
* Certain joins and calculated expressions.

For more complex views, PostgreSQL supports `INSTEAD OF` triggers and rewrite rules to define custom behavior.

# 🗁 WITH CHECK OPTION

`WITH CHECK OPTION` ensures that changes made through an updatable view do not create rows that fail the view's filtering condition.

Example:

```sql
CREATE VIEW engineering_employees AS
SELECT
    id,
    name,
    department
FROM employees
WHERE department = 'Engineering'
WITH CHECK OPTION;
```

A valid update:

```sql
UPDATE engineering_employees
SET name = 'Alice Johnson'
WHERE id = 1;
```

An update that violates the view condition:

```sql
UPDATE engineering_employees
SET department = 'Marketing'
WHERE id = 1;
```

The second update is rejected because the modified row would no longer satisfy the view condition.

You can also use `LOCAL` and `CASCADED` with CHECK OPTION.

* `LOCAL CHECK OPTION` checks the condition of the current view.
* `CASCADED CHECK OPTION` checks the current view and applicable underlying view conditions.

Example:

```sql
CREATE VIEW engineering_employees AS
SELECT
    id,
    name,
    department
FROM employees
WHERE department = 'Engineering'
WITH CASCADED CHECK OPTION;
```

# 🗁 View Dependencies

A view can depend on one or more underlying database objects.

For example:

```sql
CREATE VIEW employee_directory AS
SELECT
    id,
    name,
    department
FROM employees;
```

This view depends on the `employees` table.

If the underlying table or its columns are modified, the view may be affected.

PostgreSQL tracks object dependencies and can prevent operations that would invalidate dependent objects.

For example:

```sql
DROP TABLE employees;
```

This operation normally fails if a dependent view exists.

You could use:

```sql
DROP TABLE employees CASCADE;
```

However, CASCADE can also remove dependent views and other objects.

Before changing a table, inspect its dependencies and plan the migration carefully.

# 🗁 Inspecting Views in PostgreSQL

PostgreSQL provides several ways to inspect existing views.

**Using information_schema.views**

```sql
SELECT
    table_schema,
    table_name,
    view_definition
FROM information_schema.views
WHERE table_schema NOT IN (
    'information_schema',
    'pg_catalog'
);
```

This retrieves view definitions for accessible views.

**Inspect a specific view**

```sql
SELECT
    table_schema,
    table_name,
    view_definition
FROM information_schema.views
WHERE table_name = 'employee_directory';
```

**Using PostgreSQL system catalogs**

```sql
SELECT
    schemaname,
    viewname,
    definition
FROM pg_views
WHERE schemaname NOT IN (
    'information_schema',
    'pg_catalog'
);
```

**Using psql**

List views:

```text
\dv
```

List views across schemas:

```text
\dv *.*
```

Display a view's definition:

```text
\d+ employee_directory
```

Display the underlying SQL definition:

```text
\sv employee_directory
```

# 🗁 Security and Permissions

Views can provide controlled access to database information.

For example, an employee table may contain sensitive salary information:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150),
    salary NUMERIC(12, 2)
);
```

You can expose only non-sensitive columns through a view:

```sql
CREATE VIEW public_employee_directory AS
SELECT
    id,
    name,
    email
FROM employees;
```

Grant a user permission to query the view:

```sql
GRANT SELECT
ON public_employee_directory
TO application_user;
```

The application user should not automatically receive permission to query the underlying table.

**Important PostgreSQL security behavior**

By default, PostgreSQL views generally check underlying relation permissions using the view owner's privileges. This is known as the traditional owner-rights behavior.

PostgreSQL also supports:

```sql
CREATE VIEW public_employee_directory
WITH (security_invoker = true)
AS
SELECT
    id,
    name,
    email
FROM employees;
```

With `security_invoker = true`, underlying permissions and applicable row-level security policies are evaluated using the invoking user's privileges.

Choose the behavior deliberately and test it with the actual application roles.

A view is not automatically a complete security boundary. Consider:

* Direct access to underlying tables.
* Column-level privileges.
* Row-level security policies.
* View ownership.
* `security_invoker`.
* `security_barrier` where appropriate.
* Functions called by the view.
* Schema privileges.

# 🗁 Practical Example: Reporting Views

Suppose a database contains two tables.

**departments**

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);
```

**employees**

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT REFERENCES departments(id),
    salary NUMERIC(12, 2) NOT NULL
);
```

Insert sample departments:

```sql
INSERT INTO departments (department_name)
VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance');
```

Insert sample employees:

```sql
INSERT INTO employees (
    name,
    department_id,
    salary
)
VALUES
    ('Alice', 1, 90000),
    ('Bob', 1, 80000),
    ('Charlie', 2, 70000),
    ('David', 2, 65000),
    ('Emma', 3, 85000);
```

**Create an employee reporting view**

```sql
CREATE VIEW employee_report AS
SELECT
    e.id,
    e.name,
    d.department_name,
    e.salary
FROM employees AS e
INNER JOIN departments AS d
    ON e.department_id = d.id;
```

Query the report:

```sql
SELECT *
FROM employee_report;
```

**Create a department salary summary**

```sql
CREATE VIEW department_salary_summary AS
SELECT
    d.department_name,
    COUNT(e.id) AS employee_count,
    AVG(e.salary) AS average_salary,
    SUM(e.salary) AS total_salary
FROM departments AS d
LEFT JOIN employees AS e
    ON d.id = e.department_id
GROUP BY
    d.id,
    d.department_name;
```

Query the summary:

```sql
SELECT *
FROM department_salary_summary
ORDER BY average_salary DESC NULLS LAST;
```

**Find departments with average salaries above 75000**

```sql
SELECT *
FROM department_salary_summary
WHERE average_salary > 75000;
```

The view lets you reuse the aggregation without rewriting the JOIN and GROUP BY logic.

# 🗁 Performance Considerations

Regular views do not store query results, so their performance depends on the underlying query.

Consider these practices:

**Index underlying tables**

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

Indexes can help the query executed through the view.

**Avoid unnecessarily complex nested views**

A long chain of views can make queries difficult to understand and optimize.

**Inspect execution plans**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employee_report;
```

PostgreSQL expands regular views into their underlying query during planning. Inspect the execution plan to understand the actual operations.

**Filter unnecessary records**

```sql
SELECT *
FROM employee_report
WHERE department_name = 'Engineering';
```

PostgreSQL can often push filters into the underlying query, but this depends on the query structure and optimization opportunities.

**Use materialized views for expensive reporting workloads**

If an expensive query is repeatedly executed and slightly stale results are acceptable, a materialized view may be more suitable.

**Avoid SELECT * in long-lived view definitions**

Explicit column lists make view definitions easier to maintain and help prevent unintended changes when underlying table structures evolve.

# 🗁 Common Mistakes

**Assuming a view stores data**

A regular view stores its query definition, not a separate copy of its result.

**Assuming views always improve performance**

Views improve query organization and reuse, but they do not inherently make queries faster.

**Expecting every view to be updatable**

Views containing aggregations, DISTINCT, grouping, or other unsupported structures are generally not automatically updatable.

**Using CASCADE without checking dependencies**

CASCADE can remove dependent database objects.

**Ignoring security behavior**

Granting access to a view does not replace a complete review of underlying permissions, ownership, and row-level security.

**Expecting materialized views to refresh automatically**

Materialized views require explicit refresh operations unless an application or scheduled process manages refreshing them.

**Changing view columns carelessly**

CREATE OR REPLACE VIEW has restrictions on existing output columns. Plan structural changes carefully.

# 🗁 Practical Exercises

Use the employees and departments tables.

**Basic views**

* Create a view containing employee names and emails.
* Create a view containing employees from the Engineering department.
* Create a view containing employees earning more than 75000.
* Create a view containing calculated annual salaries.

**JOIN-based views**

* Create a view combining employees and departments.
* Include department names instead of department IDs.
* Create a view showing employee names and their department salaries.

**Aggregation views**

* Create a department employee-count view.
* Calculate average salary per department.
* Calculate maximum and minimum salary per department.
* Find departments with more than one employee.

**View management**

* Rename a view.
* Replace a view definition.
* Inspect existing views using information_schema.
* Drop a view safely using IF EXISTS.
* Investigate what happens when a dependent view exists.

**Updatable views**

* Create a simple updatable view.
* Update an employee through the view.
* Insert an employee through the view.
* Delete an employee through the view.
* Create a filtered view using WITH CHECK OPTION.
* Attempt an update that violates its filtering condition.

**Security**

* Create a view that excludes salary information.
* Grant SELECT on the view to an application role.
* Test access to the view.
* Test direct access to the underlying table.
* Compare default view permissions with security_invoker behavior.

**Performance**

* Inspect a view using EXPLAIN ANALYZE.
* Add an index to an underlying table.
* Compare execution plans.
* Create a reporting view with JOIN and aggregation operations.

# 🗁 Knowledge Check

* What is a SQL view?
* Why are views useful?
* Does a regular PostgreSQL view store query results?
* How do you create a view?
* How do you replace an existing view definition?
* What is the difference between ALTER VIEW and CREATE OR REPLACE VIEW?
* How do you rename a view?
* How do you remove a view?
* What is the difference between DROP VIEW RESTRICT and CASCADE?
* Can a view contain JOIN operations?
* Can you query a view using WHERE and ORDER BY?
* What makes a view automatically updatable?
* Which query features generally prevent automatic view updates?
* What does WITH CHECK OPTION do?
* What is the difference between LOCAL and CASCADED CHECK OPTION?
* How do views help control data access?
* What is the difference between security_invoker and the default view behavior?
* How do you inspect view definitions in PostgreSQL?
* How are regular views different from materialized views?
* How can you investigate the performance of a view?

# 🗁 Key Takeaways

* A view is a virtual table based on a saved SQL query.
* Regular PostgreSQL views do not store their result rows.
* Views simplify complex SQL and encourage query reuse.
* Views can contain joins, filtering, calculations, and aggregations.
* CREATE OR REPLACE VIEW updates an existing view definition within PostgreSQL's replacement restrictions.
* ALTER VIEW changes view properties.
* DROP VIEW removes a view.
* Some simple views are automatically updatable.
* WITH CHECK OPTION prevents updates that violate a view's filtering condition.
* Views can provide controlled access to selected data.
* PostgreSQL supports security-related view options such as security_invoker and security_barrier.
* Materialized views store query results and require refreshing.
* Execution-plan analysis helps identify performance issues in queries using views.

# 🗁 Further Reading

* [PostgreSQL Documentation — CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)
* [PostgreSQL Documentation — ALTER VIEW](https://www.postgresql.org/docs/current/sql-alterview.html)
* [PostgreSQL Documentation — DROP VIEW](https://www.postgresql.org/docs/current/sql-dropview.html)
* [PostgreSQL Documentation — Information Schema Views](https://www.postgresql.org/docs/current/infoschema-views.html)
* [PostgreSQL Documentation — Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
