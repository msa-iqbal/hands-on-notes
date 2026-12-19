# SQL Common Table Expressions (CTEs)

A Common Table Expression (CTE) is a named temporary result set defined within the execution scope of a single SQL statement.

CTEs allow complex SQL queries to be divided into smaller, logical, and reusable query sections.

They are commonly used for:

* Simplifying complex queries.
* Breaking large queries into logical stages.
* Reusing intermediate query results.
* Performing recursive queries.
* Building hierarchical data structures.
* Calculating running summaries and analytical results.
* Improving query readability and maintainability.

# 🗁 What Is a CTE?

A CTE is defined using the `WITH` keyword.

Example:

```sql
WITH employee_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM employee_summary;
```

The query defines a CTE named `employee_summary`.

The main query reads the result as if it were a table.

A CTE is not normally a permanently stored database object. Its scope is limited to the statement in which it is defined.

# 🗁 Basic CTE Syntax

```sql
WITH cte_name AS (
    SELECT
        column1,
        column2
    FROM table_name
    WHERE condition
)
SELECT *
FROM cte_name;
```

The structure consists of:

* `WITH`: Starts the CTE definition.
* `cte_name`: Specifies the CTE name.
* `AS`: Introduces the CTE query.
* Parentheses: Enclose the CTE query.
* Main query: References the CTE.

# 🗁 CTE with SELECT

A CTE can organize a query into a named intermediate result.

Example:

```sql
WITH active_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary
    FROM employees
    WHERE employment_status = 'ACTIVE'
)
SELECT
    employee_id,
    full_name,
    salary
FROM active_employees;
```

The CTE filters active employees. The outer query selects the required columns.

**Filter a CTE result**

```sql
WITH employee_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM employee_summary
WHERE average_salary > 50000;
```

This separates aggregation from filtering.

# 🗁 CTE with Column Aliases

Column names can be specified directly after the CTE name.

Syntax:

```sql
WITH cte_name (column1, column2, column3) AS (
    SELECT
        expression1,
        expression2,
        expression3
    FROM table_name
)
SELECT *
FROM cte_name;
```

Example:

```sql
WITH department_summary (
    department_id,
    employee_count,
    average_salary
) AS (
    SELECT
        department_id,
        COUNT(*),
        AVG(salary)
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM department_summary;
```

Explicit column aliases can make CTE definitions easier to understand, especially when expressions do not have meaningful names.

The number of declared column names must match the number of columns returned by the CTE query.

# 🗁 Multiple CTEs

A single SQL statement can define multiple CTEs separated by commas.

Example:

```sql
WITH active_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary
    FROM employees
    WHERE employment_status = 'ACTIVE'
),
department_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM active_employees
    GROUP BY department_id
)
SELECT *
FROM department_summary;
```

The second CTE references the first CTE.

This allows complex queries to be organized into independent logical stages.

**Multiple independent CTEs**

```sql
WITH employee_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
),
department_list AS (
    SELECT
        department_id,
        department_name
    FROM departments
)
SELECT
    d.department_name,
    es.employee_count
FROM department_list d
LEFT JOIN employee_summary es
    ON d.department_id = es.department_id;
```

Both CTEs are defined independently and combined in the main query.

# 🗁 CTE with JOIN

CTEs can be joined with other CTEs or regular tables.

Example:

```sql
WITH employee_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT
    d.department_name,
    es.employee_count,
    es.average_salary
FROM departments d
LEFT JOIN employee_summary es
    ON d.department_id = es.department_id;
```

This query produces a department-level employee summary.

**Join multiple CTEs**

```sql
WITH order_summary AS (
    SELECT
        customer_id,
        COUNT(*) AS total_orders,
        SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY customer_id
),
payment_summary AS (
    SELECT
        customer_id,
        SUM(amount) AS total_paid
    FROM payments
    WHERE payment_status = 'PAID'
    GROUP BY customer_id
)
SELECT
    c.customer_id,
    c.customer_name,
    COALESCE(os.total_orders, 0) AS total_orders,
    COALESCE(os.total_spent, 0) AS total_spent,
    COALESCE(ps.total_paid, 0) AS total_paid
FROM customers c
LEFT JOIN order_summary os
    ON c.customer_id = os.customer_id
LEFT JOIN payment_summary ps
    ON c.customer_id = ps.customer_id;
```

Each CTE calculates a separate summary before the results are joined.

Pre-aggregating related tables prevents row multiplication that can occur when multiple one-to-many relationships are joined directly.

# 🗁 CTE with WHERE

A CTE can filter records before the outer query processes them.

Example:

```sql
WITH high_salary_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary
    FROM employees
    WHERE salary >= 60000
)
SELECT *
FROM high_salary_employees
WHERE department_id = 1;
```

The CTE selects employees earning at least 60,000. The outer query filters the selected employees by department.

# 🗁 CTE with GROUP BY and HAVING

CTEs are useful for separating aggregation from group filtering.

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
SELECT *
FROM department_summary
WHERE employee_count >= 5;
```

The CTE performs the aggregation. The outer query filters the calculated employee counts.

Alternatively, filtering can be performed inside the CTE:

```sql
WITH department_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
    HAVING COUNT(*) >= 5
)
SELECT *
FROM department_summary;
```

Use the approach that best communicates the intended query stages.

# 🗁 CTE with Window Functions

Window functions can be calculated inside a CTE and filtered in the outer query.

Example:

```sql
WITH employee_rankings AS (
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
SELECT *
FROM employee_rankings
WHERE salary_rank <= 3;
```

This retrieves the three highest salary ranks in each department.

Because `RANK()` assigns the same rank to tied values, more than three employees may be returned for a department.

**Running total**

```sql
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date) AS sales_month,
        SUM(amount) AS monthly_revenue
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
    sales_month,
    monthly_revenue,
    SUM(monthly_revenue) OVER (
        ORDER BY sales_month
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS cumulative_revenue
FROM monthly_sales
ORDER BY sales_month;
```

This PostgreSQL example calculates monthly revenue and its cumulative total.

Date functions differ across database systems.

# 🗁 Recursive CTE

A recursive CTE references itself to process hierarchical or sequential data.

It is useful for:

* Organizational hierarchies.
* Category trees.
* Parent-child relationships.
* Folder structures.
* Graph traversal.
* Generating sequences.
* Hierarchical reporting.

A recursive CTE generally contains:

* Anchor member: Produces the initial result.
* Recursive member: References the CTE and produces subsequent results.
* Termination condition: Stops recursion when no additional rows are produced or when an explicit limit is reached.

# 🗁 Recursive CTE Syntax

```sql
WITH RECURSIVE cte_name AS (
    -- Anchor member
    SELECT
        initial_values

    UNION ALL

    -- Recursive member
    SELECT
        next_values
    FROM source_table
    JOIN cte_name
        ON relationship_condition
)
SELECT *
FROM cte_name;
```

The `RECURSIVE` keyword is required in PostgreSQL, MySQL, and SQLite. SQL Server uses recursive CTE syntax without the `RECURSIVE` keyword.

Oracle supports recursive subquery factoring with its own syntax conventions.

# 🗁 Recursive CTE Example: Number Sequence

Generate numbers from 1 to 10.

PostgreSQL, MySQL, and SQLite:

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 10
)
SELECT number
FROM numbers;
```

Result:

| number |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 6 |
| 7 |
| 8 |
| 9 |
| 10 |

The anchor member creates the initial value `1`.

The recursive member adds one to the previous value until the condition `number < 10` is no longer satisfied.

SQL Server:

```sql
WITH numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 10
)
SELECT number
FROM numbers
OPTION (MAXRECURSION 100);
```

SQL Server uses `MAXRECURSION` to control the maximum recursion depth.

# 🗁 Recursive CTE Example: Employee Hierarchy

Consider an employee table containing a self-referencing `manager_id` column.

| employee_id | full_name | manager_id |
|---|---|---|
| 1 | Alice | NULL |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 2 |
| 5 | Emma | 2 |
| 6 | Frank | 3 |

The hierarchy looks like this:

```mermaid
flowchart TD
    A["Alice"] --> B["Bob"]
    A --> C["Charlie"]
    B --> D["David"]
    B --> E["Emma"]
    C --> F["Frank"]
```

**Retrieve the complete hierarchy**

PostgreSQL:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        employee_id,
        full_name,
        manager_id,
        1 AS hierarchy_level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id,
        eh.hierarchy_level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)
SELECT *
FROM employee_hierarchy
ORDER BY hierarchy_level, employee_id;
```

MySQL:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        employee_id,
        full_name,
        manager_id,
        1 AS hierarchy_level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id,
        eh.hierarchy_level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)
SELECT *
FROM employee_hierarchy
ORDER BY hierarchy_level, employee_id;
```

SQL Server:

```sql
WITH employee_hierarchy AS (
    SELECT
        employee_id,
        full_name,
        manager_id,
        1 AS hierarchy_level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id,
        eh.hierarchy_level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)
SELECT *
FROM employee_hierarchy
ORDER BY hierarchy_level, employee_id
OPTION (MAXRECURSION 100);
```

The anchor member selects employees without managers. The recursive member finds employees whose manager appears in the previous result.

The hierarchy level increases with every recursive step.

# 🗁 Recursive CTE with Path Tracking

A recursive CTE can construct a path representing the hierarchy.

PostgreSQL:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        employee_id,
        full_name,
        manager_id,
        1 AS hierarchy_level,
        CAST(employee_id AS TEXT) AS employee_path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id,
        eh.hierarchy_level + 1,
        eh.employee_path || ' -> ' || e.employee_id
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)
SELECT *
FROM employee_hierarchy
ORDER BY employee_path;
```

The path shows how each employee is connected to the root employee.

For example:

```text
1
1 -> 2
1 -> 2 -> 4
1 -> 2 -> 5
1 -> 3
1 -> 3 -> 6
```

String concatenation syntax differs across database systems. SQL Server commonly uses `CONCAT()`, while MySQL uses `CONCAT()` and SQLite uses `||`.

# 🗁 Recursive CTE with Depth Limiting

A depth condition can prevent unnecessarily deep recursion.

Example:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        employee_id,
        full_name,
        manager_id,
        1 AS hierarchy_level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id,
        eh.hierarchy_level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
    WHERE eh.hierarchy_level < 5
)
SELECT *
FROM employee_hierarchy;
```

This retrieves no more than five hierarchy levels.

A depth limit is useful when the business requirement specifies a maximum depth. It does not replace proper cycle detection.

# 🗁 Recursive CTE Cycle Prevention

Hierarchical data can contain cycles because of incorrect relationships.

For example:

```text
Employee A -> Employee B
Employee B -> Employee C
Employee C -> Employee A
```

Without cycle protection, recursive traversal may continue until a database recursion limit or resource limit is reached.

**PostgreSQL cycle detection using a path**

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        employee_id,
        full_name,
        manager_id,
        ARRAY[employee_id] AS visited_path,
        FALSE AS is_cycle
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id,
        eh.visited_path || e.employee_id,
        e.employee_id = ANY(eh.visited_path)
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
    WHERE NOT eh.is_cycle
)
SELECT *
FROM employee_hierarchy;
```

The path stores previously visited employee IDs. A repeated ID indicates a cycle.

The example assumes a single-column integer identifier.

**PostgreSQL CYCLE clause**

PostgreSQL also supports cycle detection directly:

```sql
WITH RECURSIVE employee_hierarchy (
    employee_id,
    full_name,
    manager_id
) AS (
    SELECT
        employee_id,
        full_name,
        manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.full_name,
        e.manager_id
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)
CYCLE employee_id SET is_cycle USING visited_path
SELECT *
FROM employee_hierarchy;
```

The `CYCLE` clause identifies repeated values in the selected cycle key and provides cycle and path information.

Cycle-handling syntax differs across database engines.

# 🗁 Recursive CTE with UNION and UNION ALL

Recursive CTEs commonly use `UNION ALL` to combine the anchor and recursive members.

**UNION ALL**

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 5
)
SELECT *
FROM numbers;
```

`UNION ALL` retains duplicate rows.

**UNION**

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION

    SELECT number + 1
    FROM numbers
    WHERE number < 5
)
SELECT *
FROM numbers;
```

`UNION` removes duplicate rows.

Important differences:

| Feature | UNION | UNION ALL |
|---|---|---|
| Removes duplicates | Yes | No |
| Duplicate elimination cost | Usually higher | Usually lower |
| Preserves repeated results | No | Yes |
| Common recursive use | When deduplication is required | When all generated rows are needed |

Using `UNION` does not automatically prevent every recursive cycle. If the recursive result includes changing values such as depth or path, otherwise repeated entities may still produce distinct rows.

# 🗁 Recursive CTE Example: Category Tree

Consider a hierarchical `categories` table:

| category_id | category_name | parent_category_id |
|---|---|---|
| 1 | Electronics | NULL |
| 2 | Computers | 1 |
| 3 | Phones | 1 |
| 4 | Laptops | 2 |
| 5 | Desktops | 2 |
| 6 | Smartphones | 3 |

Retrieve all categories and their hierarchy levels:

```sql
WITH RECURSIVE category_tree AS (
    SELECT
        category_id,
        category_name,
        parent_category_id,
        1 AS depth
    FROM categories
    WHERE parent_category_id IS NULL

    UNION ALL

    SELECT
        c.category_id,
        c.category_name,
        c.parent_category_id,
        ct.depth + 1
    FROM categories c
    INNER JOIN category_tree ct
        ON c.parent_category_id = ct.category_id
)
SELECT *
FROM category_tree
ORDER BY depth, category_id;
```

This approach is useful for product categories, navigation menus, and organizational structures.

# 🗁 Recursive CTE Example: Date Series

A recursive CTE can generate a sequence of dates.

PostgreSQL:

```sql
WITH RECURSIVE date_series AS (
    SELECT DATE '2026-01-01' AS calendar_date

    UNION ALL

    SELECT calendar_date + INTERVAL '1 day'
    FROM date_series
    WHERE calendar_date < DATE '2026-01-07'
)
SELECT calendar_date
FROM date_series;
```

MySQL:

```sql
WITH RECURSIVE date_series AS (
    SELECT DATE('2026-01-01') AS calendar_date

    UNION ALL

    SELECT DATE_ADD(calendar_date, INTERVAL 1 DAY)
    FROM date_series
    WHERE calendar_date < DATE('2026-01-07')
)
SELECT calendar_date
FROM date_series;
```

SQLite:

```sql
WITH RECURSIVE date_series AS (
    SELECT DATE('2026-01-01') AS calendar_date

    UNION ALL

    SELECT DATE(calendar_date, '+1 day')
    FROM date_series
    WHERE calendar_date < DATE('2026-01-07')
)
SELECT calendar_date
FROM date_series;
```

Date arithmetic syntax differs between database systems.

# 🗁 CTE with INSERT

CTEs can supply data to INSERT statements.

Example:

```sql
WITH inactive_employees AS (
    SELECT
        employee_id,
        full_name,
        department_id,
        salary
    FROM employees
    WHERE employment_status = 'INACTIVE'
)
INSERT INTO archived_employees (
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
FROM inactive_employees;
```

This example uses PostgreSQL-compatible syntax.

The general pattern is to define the CTE and then insert the rows returned by its SELECT query.

CTE placement and INSERT syntax vary across database engines.

# 🗁 CTE with UPDATE

A CTE can identify records that need to be updated.

PostgreSQL example:

```sql
WITH low_salary_employees AS (
    SELECT employee_id
    FROM employees
    WHERE salary < 30000
)
UPDATE employees e
SET salary = salary + 5000
FROM low_salary_employees lse
WHERE e.employee_id = lse.employee_id;
```

This increases the salary of employees earning less than 30,000.

**SQL Server example**

```sql
WITH low_salary_employees AS (
    SELECT
        employee_id,
        salary
    FROM employees
    WHERE salary < 30000
)
UPDATE low_salary_employees
SET salary = salary + 5000;
```

SQL Server supports updating an updatable CTE.

# 🗁 CTE with DELETE

CTEs can identify records that should be deleted.

PostgreSQL:

```sql
WITH inactive_employees AS (
    SELECT employee_id
    FROM employees
    WHERE employment_status = 'INACTIVE'
)
DELETE FROM employees e
USING inactive_employees ie
WHERE e.employee_id = ie.employee_id;
```

SQL Server:

```sql
WITH inactive_employees AS (
    SELECT *
    FROM employees
    WHERE employment_status = 'INACTIVE'
)
DELETE FROM inactive_employees;
```

Before running destructive operations, inspect the target records and use a transaction when appropriate.

# 🗁 CTE Materialization

A CTE is a logical query expression, not necessarily a physically stored temporary result.

The database optimizer determines whether to inline, materialize, or otherwise transform it.

**PostgreSQL materialization controls**

PostgreSQL supports `MATERIALIZED` and `NOT MATERIALIZED` for eligible CTEs.

```sql
WITH department_summary AS MATERIALIZED (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM department_summary;
```

`MATERIALIZED` requests separate calculation and storage of the CTE result within the statement.

**Request inlining**

```sql
WITH department_summary AS NOT MATERIALIZED (
    SELECT
        department_id,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM department_summary
WHERE department_id = 1;
```

`NOT MATERIALIZED` allows the CTE to be folded into the surrounding query where applicable.

Materialization behavior and syntax vary by database engine and version.

# 🗁 CTE vs Temporary Table

CTEs and temporary tables both help organize intermediate data, but they serve different purposes.

| Feature | CTE | Temporary Table |
|---|---|---|
| Lifetime | Single SQL statement | Session or transaction scope, depending on database |
| Explicit creation | Defined using WITH | Created using CREATE TEMP TABLE or equivalent |
| Indexing | Usually no independently defined indexes | Can often have indexes |
| Reuse | Within the statement | Across multiple statements during its lifetime |
| Storage | Optimizer-dependent | Database-dependent |
| Best use | Logical query organization | Reusable intermediate data |

**CTE example**

```sql
WITH active_customers AS (
    SELECT *
    FROM customers
    WHERE customer_status = 'ACTIVE'
)
SELECT *
FROM active_customers;
```

**Temporary table example**

PostgreSQL:

```sql
CREATE TEMP TABLE active_customers AS
SELECT *
FROM customers
WHERE customer_status = 'ACTIVE';

SELECT *
FROM active_customers;
```

A temporary table is more appropriate when intermediate results must be reused across multiple statements or require dedicated indexes.

# 🗁 CTE vs Subquery

A CTE and a subquery can often express the same logic.

**Using a subquery**

```sql
SELECT
    department_id,
    employee_count
FROM (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
) AS department_summary
WHERE employee_count > 5;
```

**Using a CTE**

```sql
WITH department_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
)
SELECT
    department_id,
    employee_count
FROM department_summary
WHERE employee_count > 5;
```

| Feature | CTE | Subquery |
|---|---|---|
| Readability | Often clearer for multiple stages | Suitable for compact nested logic |
| Naming | Explicit CTE name | Derived-table alias |
| Reuse | Can be referenced multiple times in the statement | Usually repeated when needed |
| Recursion | Supports recursive query patterns | Not directly through an ordinary derived table |
| Performance | Optimizer-dependent | Optimizer-dependent |

Choose the structure that best expresses the intended logic.

# 🗁 CTE Execution Flow

A simplified conceptual representation:

```mermaid
flowchart TD
    A["SQL Statement"] --> B["WITH Clause"]
    B --> C["Define CTE"]
    C --> D{"Recursive CTE?"}
    D -->|No| E["Evaluate CTE Query"]
    D -->|Yes| F["Evaluate Anchor Member"]
    F --> G["Evaluate Recursive Member"]
    G --> H{"More Rows?"}
    H -->|Yes| G
    H -->|No| I["Complete Recursive Result"]
    E --> J["Execute Main Query"]
    I --> J
    J --> K["Return Final Result"]
```

This represents the logical structure. Actual execution is controlled by the database optimizer and execution engine.

# 🗁 Common CTE Mistakes

**Forgetting the CTE alias**

Incorrect:

```sql
WITH AS (
    SELECT *
    FROM employees
)
SELECT *
FROM employees;
```

Correct:

```sql
WITH employee_list AS (
    SELECT *
    FROM employees
)
SELECT *
FROM employee_list;
```

Every CTE requires a name.

**Forgetting parentheses**

Incorrect:

```sql
WITH employee_list AS
    SELECT *
    FROM employees
SELECT *
FROM employee_list;
```

Correct:

```sql
WITH employee_list AS (
    SELECT *
    FROM employees
)
SELECT *
FROM employee_list;
```

**Incorrectly separating multiple CTEs**

Incorrect:

```sql
WITH active_employees AS (
    SELECT *
    FROM employees
)
department_summary AS (
    SELECT department_id, COUNT(*)
    FROM active_employees
    GROUP BY department_id
)
SELECT *
FROM department_summary;
```

Correct:

```sql
WITH active_employees AS (
    SELECT *
    FROM employees
),
department_summary AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM active_employees
    GROUP BY department_id
)
SELECT *
FROM department_summary;
```

Use commas between CTE definitions.

**Recursive query without a termination condition**

A recursive query must eventually stop producing new rows or use an appropriate recursion limit or cycle-detection mechanism.

**Mismatched recursive column types**

The anchor and recursive members must return compatible column counts and data types.

For example, a numeric depth column should remain numeric in every recursive branch.

**Incorrect anchor condition**

The anchor member determines where recursive traversal begins. An incorrect starting condition can omit part of the hierarchy or produce unexpected results.

**Missing cycle protection**

Hierarchical relationships can contain cycles. Use path tracking, database-supported cycle detection, or validated hierarchy data.

**Assuming a CTE is always materialized**

A CTE does not automatically create a temporary physical table. Its execution strategy depends on the database.

**Assuming a CTE is always faster**

CTEs improve organization, but performance depends on query structure, optimizer behavior, and data volume.

# 🗁 CTE Best Practices

* Give CTEs meaningful names.
* Use one logical responsibility per CTE where practical.
* Keep complex query stages separate.
* Use explicit column aliases for calculated expressions.
* Prefer `UNION ALL` in recursive queries when duplicate elimination is unnecessary.
* Include clear recursive termination conditions.
* Protect recursive queries against cycles.
* Use depth limits when the business requirement defines a maximum hierarchy depth.
* Keep anchor and recursive column types compatible.
* Avoid unnecessary CTE layers.
* Do not assume CTEs are physically materialized.
* Consider temporary tables when intermediate results need repeated use across statements.
* Use transactions for multi-step data modifications when atomicity is required.
* Review execution plans for expensive CTE-based queries.
* Follow database-specific syntax and recursion limits.

# 🗁 CTE Quick Reference

| Requirement | SQL Pattern |
|---|---|
| Define a CTE | `WITH cte_name AS (...)` |
| Define multiple CTEs | `WITH first_cte AS (...), second_cte AS (...)` |
| Assign column names | `WITH cte_name (column1, column2) AS (...)` |
| Join a CTE | `JOIN cte_name ON condition` |
| Filter CTE results | `SELECT * FROM cte_name WHERE condition` |
| Aggregate in a CTE | `GROUP BY` inside the CTE |
| Filter aggregated results | `HAVING` inside the CTE or WHERE outside |
| Use window functions | Window expressions inside the CTE |
| Recursive CTE | `WITH RECURSIVE` in supported engines |
| Generate a sequence | Anchor member plus recursive member |
| Build a hierarchy | Recursive self-reference |
| Prevent recursion cycles | Path tracking or cycle detection |
| Insert from a CTE | `INSERT INTO ... SELECT ...` |
| Update using a CTE | Database-specific UPDATE syntax |
| Delete using a CTE | Database-specific DELETE syntax |
| Force PostgreSQL materialization | `AS MATERIALIZED (...)` |
| Request PostgreSQL inlining | `AS NOT MATERIALIZED (...)` |

# 🗁 Official Documentation

* [PostgreSQL WITH Queries (CTEs)](https://www.postgresql.org/docs/current/queries-with.html)
* [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [MySQL Common Table Expressions](https://dev.mysql.com/doc/refman/8.4/en/with.html)
* [MySQL Recursive CTEs](https://dev.mysql.com/doc/refman/8.4/en/with.html)
* [SQL Server WITH Common Table Expression](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)
* [SQLite WITH Clause](https://www.sqlite.org/lang_with.html)
* [Oracle SELECT and Subquery Factoring](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
