# SQL SELF JOIN

A **SELF JOIN** is a technique for joining a table with itself.

It is useful when records in the same table are related to other records in that table.

Unlike INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN, SELF JOIN is not a separate SQL join type. It is a regular join operation in which the same table is referenced more than once using different aliases.

For example, consider an employees table where each employee has a manager who is also stored in the same table.

You can use SELF JOIN to retrieve each employee alongside their manager.

Common use cases include:

* Employee-manager relationships.
* Hierarchical data.
* Organizational structures.
* Category-subcategory relationships.
* Finding related records.
* Comparing records within the same table.
* Identifying duplicate or similar records.
* Representing parent-child relationships.

# 🗁 Understanding SELF JOIN

Consider an `employees` table:

| id | name | manager_id |
| ---: | --- | ---: |
| 1 | Alice | NULL |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 2 |
| 5 | Emma | 2 |

Here:

* Alice has no manager.
* Bob reports to Alice.
* Charlie reports to Alice.
* David reports to Bob.
* Emma reports to Bob.

The `manager_id` column references another employee's `id` in the same table.

This is a self-referencing relationship.

To retrieve employee names alongside their manager names, join the employees table with itself.

# 🗁 SELF JOIN Syntax

The general syntax is:

```sql
SELECT
    a.column_name,
    b.column_name
FROM table_name a
JOIN table_name b
    ON a.related_column = b.matching_column;
```

Here:

* `a` is the first reference to the table.
* `b` is the second reference to the same table.
* Each alias represents a different role in the relationship.
* The ON condition defines how the records are related.

Aliases are essential for distinguishing the two references.

# 🗁 SELF JOIN with INNER JOIN

Use INNER JOIN when you only want records that have a matching relationship.

Example:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.id;
```

Result:

| employee | manager |
| --- | --- |
| Bob | Alice |
| Charlie | Alice |
| David | Bob |
| Emma | Bob |

Explanation:

* `employees e` represents employees.
* `employees m` represents managers.
* `e.manager_id = m.id` matches each employee to their manager.
* Alice is excluded because she does not have a manager.

This is one of the most common SELF JOIN patterns.

# 🗁 Understanding Table Aliases

When joining a table with itself, aliases help assign different roles to the same underlying data.

Consider:

```sql
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.id
```

The aliases have different meanings:

| Alias | Role |
|---|---|
| e | Employee |
| m | Manager |

Both aliases refer to the same physical table.

However, SQL treats them as separate references within the query.

Without aliases, it would be difficult to distinguish which instance of the table a column belongs to.

# 🗁 SELF JOIN with LEFT JOIN

Use LEFT JOIN when you want to include all records from the first table reference, even when no matching record exists in the second reference.

Example:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id
ORDER BY e.id;
```

Result:

| employee | manager |
| --- | --- |
| Alice | NULL |
| Bob | Alice |
| Charlie | Alice |
| David | Bob |
| Emma | Bob |

Alice appears even though she has no manager.

The manager column contains NULL because there is no matching manager record.

This is useful when retrieving complete organizational information.

# 🗁 SELF JOIN with RIGHT JOIN

RIGHT JOIN preserves all records from the second table reference and includes matching records from the first reference.

Example:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
RIGHT JOIN employees m
    ON e.manager_id = m.id;
```

This returns all employee records playing the manager-side role, including managers who currently have no direct reports.

For most applications, a LEFT JOIN with reversed table aliases is easier to read than RIGHT JOIN.

Equivalent approach:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees m
LEFT JOIN employees e
    ON e.manager_id = m.id;
```

The second query preserves every potential manager record.

# 🗁 SELF JOIN for Employee Hierarchies

Organizational structures often use a self-referencing foreign key.

Create the table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    manager_id BIGINT REFERENCES employees(id)
);
```

Insert sample records:

```sql
INSERT INTO employees (name, manager_id)
VALUES
    ('Alice', NULL),
    ('Bob', 1),
    ('Charlie', 1),
    ('David', 2),
    ('Emma', 2),
    ('Frank', 3);
```

Retrieve employees and their managers:

```sql
SELECT
    e.id,
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id
ORDER BY e.id;
```

Result:

| id | employee | manager |
| ---: | --- | --- |
| 1 | Alice | NULL |
| 2 | Bob | Alice |
| 3 | Charlie | Alice |
| 4 | David | Bob |
| 5 | Emma | Bob |
| 6 | Frank | Charlie |

This represents a simple organizational hierarchy.

# 🗁 SELF JOIN for Parent-Child Categories

A category table can contain both parent and child categories.

Example:

| id | category_name | parent_id |
| ---: | --- | ---: |
| 1 | Electronics | NULL |
| 2 | Computers | 1 |
| 3 | Mobile Phones | 1 |
| 4 | Laptops | 2 |
| 5 | Desktops | 2 |
| 6 | Android Phones | 3 |

The `parent_id` column references another category in the same table.

Create the table:

```sql
CREATE TABLE categories (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL,
    parent_id BIGINT REFERENCES categories(id)
);
```

Retrieve each category alongside its immediate parent:

```sql
SELECT
    child.category_name AS category,
    parent.category_name AS parent_category
FROM categories child
LEFT JOIN categories parent
    ON child.parent_id = parent.id
ORDER BY child.id;
```

Result:

| category | parent_category |
| --- | --- |
| Electronics | NULL |
| Computers | Electronics |
| Mobile Phones | Electronics |
| Laptops | Computers |
| Desktops | Computers |
| Android Phones | Mobile Phones |

This pattern is useful for:

* E-commerce category systems.
* Navigation menus.
* Department structures.
* Product classification.
* Nested organizational data.

A SELF JOIN retrieves one relationship level. Retrieving an entire hierarchy requires additional techniques such as recursive CTEs.

# 🗁 SELF JOIN for Comparing Records

SELF JOIN can compare records within the same table.

Suppose a `products` table contains:

| id | name | price |
| ---: | --- | ---: |
| 1 | Keyboard | 50 |
| 2 | Mouse | 25 |
| 3 | Monitor | 200 |
| 4 | Headphones | 75 |

You want to find product pairs where the first product is more expensive than the second.

Query:

```sql
SELECT
    p1.name AS expensive_product,
    p1.price AS expensive_price,
    p2.name AS cheaper_product,
    p2.price AS cheaper_price
FROM products p1
INNER JOIN products p2
    ON p1.price > p2.price
ORDER BY p1.price DESC;
```

This compares each product against other products in the same table.

For example:

| expensive_product | expensive_price | cheaper_product | cheaper_price |
| --- | ---: | --- | ---: |
| Monitor | 200 | Keyboard | 50 |
| Monitor | 200 | Mouse | 25 |
| Monitor | 200 | Headphones | 75 |
| Headphones | 75 | Keyboard | 50 |
| Headphones | 75 | Mouse | 25 |
| Keyboard | 50 | Mouse | 25 |

This is useful for price comparisons and other pairwise analysis.

# 🗁 SELF JOIN for Finding Duplicate Records

SELF JOIN can identify records that share the same values in selected columns.

Suppose a users table contains:

| id | name | email |
| ---: | --- | --- |
| 1 | Alice | <alice@example.com> |
| 2 | Bob | <bob@example.com> |
| 3 | Alice Smith | <alice@example.com> |
| 4 | Charlie | <charlie@example.com> |

To find users with duplicate email addresses:

```sql
SELECT
    u1.id AS first_user_id,
    u1.name AS first_user,
    u2.id AS second_user_id,
    u2.name AS second_user,
    u1.email
FROM users u1
INNER JOIN users u2
    ON u1.email = u2.email
   AND u1.id < u2.id;
```

Result:

| first_user_id | first_user | second_user_id | second_user | email |
|---:|---|---:|---|---|
| 1 | Alice | 3 | Alice Smith | <alice@example.com> |

The condition:

```sql
u1.id < u2.id
```

ensures that:

* A record is not compared with itself.
* Each duplicate pair appears only once.
* Reverse duplicate pairs are excluded.

**Important:** This query finds duplicate values among existing records. It does not remove duplicates.

For preventing duplicate email addresses, a UNIQUE constraint is generally the correct solution when the business rules require uniqueness.

# 🗁 SELF JOIN for Finding Records Within a Date Range

SELF JOIN can compare records based on date or time conditions.

Suppose an `events` table contains:

| id | event_name | event_date |
| ---: | --- | --- |
| 1 | Event A | 2026-01-10 |
| 2 | Event B | 2026-01-15 |
| 3 | Event C | 2026-02-01 |

Find event pairs occurring within seven days of each other:

```sql
SELECT
    e1.event_name AS first_event,
    e1.event_date AS first_date,
    e2.event_name AS second_event,
    e2.event_date AS second_date
FROM events e1
INNER JOIN events e2
    ON e1.id < e2.id
   AND e2.event_date - e1.event_date <= 7
   AND e2.event_date >= e1.event_date
ORDER BY e1.event_date;
```

This compares event dates and returns qualifying pairs.

The ID comparison prevents reversed pairs and self-matches.

# 🗁 SELF JOIN with Multiple Conditions

You can use multiple conditions in the ON clause.

Example:

```sql
SELECT
    e1.name AS employee,
    e2.name AS colleague,
    e1.department_id
FROM employees e1
INNER JOIN employees e2
    ON e1.department_id = e2.department_id
   AND e1.id < e2.id;
```

This finds pairs of employees working in the same department.

The second condition prevents duplicate pairs and self-matching.

# 🗁 SELF JOIN and NULL Values

NULL values require special consideration when writing SELF JOIN conditions.

Consider:

```sql
SELECT
    a.name,
    b.name
FROM employees a
INNER JOIN employees b
    ON a.manager_id = b.id;
```

If `a.manager_id` is NULL, the equality comparison does not evaluate to TRUE.

Therefore, that record does not match.

With LEFT JOIN:

```sql
SELECT
    a.name AS employee,
    b.name AS manager
FROM employees a
LEFT JOIN employees b
    ON a.manager_id = b.id;
```

The employee remains in the result, but the manager column becomes NULL.

PostgreSQL also supports `IS NOT DISTINCT FROM` for NULL-safe comparisons:

```sql
SELECT
    a.id,
    b.id
FROM employees a
INNER JOIN employees b
    ON a.manager_id IS NOT DISTINCT FROM b.manager_id;
```

Unlike ordinary equality, `IS NOT DISTINCT FROM` treats two NULL values as equal.

Use it only when treating NULL values as equivalent is part of the intended relationship.

# 🗁 SELF JOIN vs Recursive CTE

SELF JOIN and recursive CTEs can both work with hierarchical data, but they solve different problems.

**SELF JOIN**

A SELF JOIN retrieves a relationship between records at a specific level.

Example:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id;
```

This retrieves each employee and their immediate manager.

**Recursive CTE**

A recursive CTE can traverse multiple levels of a hierarchy.

Example:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        h.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy h
        ON e.manager_id = h.id
)
SELECT *
FROM employee_hierarchy
ORDER BY level, id;
```

This starts with employees who have no manager and recursively retrieves their subordinates.

| Feature | SELF JOIN | Recursive CTE |
| --- | --- | --- |
| Relationship depth | Usually a fixed level | Multiple levels |
| Query complexity | Relatively simple | More advanced |
| Parent-child lookup | Excellent | Supported |
| Full hierarchy traversal | Requires multiple joins or another technique | Designed for it |
| Typical use | Employee and manager | Entire organizational tree |

Use SELF JOIN for straightforward relationships and recursive CTEs for traversing hierarchical structures.

# 🗁 SELF JOIN Performance

SELF JOIN can be expensive when a table contains many records.

For example, comparing every row against every other row can potentially produce:

\[
N \times N
\]

candidate combinations before filtering.

For a table containing 10,000 rows:

\[
10,000 \times 10,000 = 100,000,000
\]

This does not mean every SELF JOIN necessarily generates that many output rows. The join condition and query plan determine the actual work.

Important optimization practices:

**Index relationship columns**

For an employee-manager relationship:

```sql
CREATE INDEX idx_employees_manager_id
ON employees(manager_id);
```

This can help PostgreSQL find matching manager records efficiently.

**Use selective join conditions**

```sql
SELECT
    e1.name,
    e2.name
FROM employees e1
INNER JOIN employees e2
    ON e1.department_id = e2.department_id
   AND e1.id < e2.id;
```

**Avoid unnecessary comparisons**

Do not compare records with themselves or generate both directions of the same pair unless required.

**Inspect execution plans**

```sql
EXPLAIN ANALYZE
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id;
```

Review:

* Join strategy.
* Estimated and actual row counts.
* Execution time.
* Sequential scans.
* Index scans.
* Rows removed by filters.

An index is not automatically beneficial for every query. PostgreSQL's planner chooses a plan based on table statistics, selectivity, and estimated costs.

# 🗁 Common Mistakes

**Using the same table without aliases**

Incorrect or ambiguous:

```sql
SELECT name
FROM employees
JOIN employees
    ON manager_id = id;
```

Better:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
JOIN employees m
    ON e.manager_id = m.id;
```

**Forgetting the join condition**

A SELF JOIN without a meaningful condition can create a Cartesian product.

**Using INNER JOIN when unmatched records must be preserved**

Use LEFT JOIN when employees without managers must remain in the result.

**Not preventing duplicate pairs**

When comparing records, conditions such as `a.id < b.id` can prevent mirrored pairs.

**Confusing SELF JOIN with a separate join type**

SELF JOIN is a technique, not an independent SQL join operator.

**Expecting SELF JOIN to retrieve every hierarchy level**

A regular SELF JOIN generally handles a fixed relationship level. Use recursive CTEs when you need arbitrary-depth traversal.

**Assuming duplicate detection prevents duplicate insertion**

A query that finds duplicate records does not enforce uniqueness. Use appropriate database constraints for integrity.

# 🗁 Practical Exercises

Create an employee table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT,
    manager_id BIGINT REFERENCES employees(id),
    salary NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO employees
    (name, department_id, manager_id, salary)
VALUES
    ('Alice', 1, NULL, 90000),
    ('Bob', 1, 1, 70000),
    ('Charlie', 2, 1, 75000),
    ('David', 1, 2, 50000),
    ('Emma', 2, 3, 55000),
    ('Frank', 2, 3, 60000);
```

**Exercise: Employee and Manager**

* Retrieve each employee with their manager.
* Include employees without managers.
* Sort the result by employee name.

**Exercise: Department Colleagues**

* Find employees working in the same department.
* Prevent an employee from matching themselves.
* Avoid returning the same pair twice.

**Exercise: Salary Comparison**

* Find employees earning more than other employees in the same department.
* Display both employee names and salaries.
* Sort by salary difference.

**Exercise: Duplicate Detection**

Create a users table with duplicate email addresses.

* Find duplicate email addresses using SELF JOIN.
* Display both user IDs.
* Prevent reverse duplicate pairs.
* Compare the result with a GROUP BY and HAVING approach.

**Exercise: Category Hierarchy**

Create a categories table with a self-referencing parent ID.

* Retrieve categories and their immediate parents.
* Include root categories.
* Find categories belonging to a particular parent.

**Exercise: Date Comparison**

Create an events table.

* Find pairs of events occurring on the same date.
* Find pairs occurring within seven days.
* Ensure each pair appears once.

**Exercise: Recursive Hierarchy**

* Create a multi-level employee hierarchy.
* Retrieve immediate managers using SELF JOIN.
* Retrieve all subordinate levels using a recursive CTE.
* Compare both approaches.

**Exercise: Performance**

* Insert thousands of employee records.
* Create an index on manager_id.
* Run EXPLAIN ANALYZE.
* Compare execution plans with and without the index.

# 🗁 Knowledge Check

* What is a SELF JOIN?
* Is SELF JOIN a separate SQL join type?
* Why are table aliases important in SELF JOIN?
* How can you retrieve employees and their managers?
* What is the difference between INNER SELF JOIN and LEFT SELF JOIN?
* How can you retrieve all employees, including those without managers?
* How can a table reference itself through a foreign key?
* How can SELF JOIN retrieve parent-child relationships?
* How can SELF JOIN compare product prices?
* How can SELF JOIN identify duplicate records?
* Why is `a.id < b.id` useful when comparing record pairs?
* How do NULL values behave in ordinary join conditions?
* What does `IS NOT DISTINCT FROM` do?
* What is the difference between SELF JOIN and recursive CTE?
* When should you use a recursive CTE instead of multiple SELF JOIN operations?
* How can indexes improve SELF JOIN performance?
* Why can comparing every row with every other row become expensive?

# 🗁 Key Takeaways

* SELF JOIN joins a table with itself.
* It is a technique, not a separate SQL join type.
* Table aliases distinguish different references to the same table.
* SELF JOIN is commonly used for employee-manager relationships.
* Self-referencing foreign keys represent parent-child relationships.
* INNER JOIN returns matching records.
* LEFT JOIN preserves all records from the left-side reference.
* SELF JOIN can compare records and identify duplicate pairs.
* Conditions such as `a.id < b.id` help prevent self-matches and reversed pairs.
* Recursive CTEs are more suitable for traversing hierarchies with multiple levels.
* Indexes on relationship columns can improve performance.
* Always inspect execution plans for expensive SELF JOIN queries.

# 🗁 Further Reading

* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Recursive Queries](https://www.postgresql.org/docs/current/queries-with.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
