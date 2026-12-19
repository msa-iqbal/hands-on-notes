# SQL FULL OUTER JOIN

A **FULL OUTER JOIN**, also called **FULL JOIN**, combines rows from two tables while preserving all records from both tables.

It returns:

* Rows that have matching records in both tables.
* Unmatched rows from the left table.
* Unmatched rows from the right table.
* NULL values for columns belonging to the side without a matching record.

FULL OUTER JOIN is useful when you need a complete view of two datasets, including records that do not have corresponding relationships.

Common use cases include:

* Comparing customer records from different systems.
* Reconciling financial transactions.
* Identifying missing relationships between tables.
* Comparing inventory from multiple warehouses.
* Finding records that exist in one dataset but not another.
* Synchronizing data between external systems.

# 🗁 Understanding FULL OUTER JOIN

Consider two tables.

**employees**

| id | name | department_id |
| ---: | --- | ---: |
| 1 | Alice | 10 |
| 2 | Bob | 20 |
| 3 | Charlie | 10 |
| 4 | David | 50 |

**departments**

| id | name |
| ---: | --- |
| 10 | Engineering |
| 20 | Marketing |
| 30 | Finance |
| 40 | Operations |

Suppose you want to retrieve every employee and every department.

Using INNER JOIN:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id;
```

This returns only matching employees and departments.

Using FULL OUTER JOIN:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.id;
```

Result:

| employee_name | department_name |
| --- | --- |
| Alice | Engineering |
| Charlie | Engineering |
| Bob | Marketing |
| David | NULL |
| NULL | Finance |
| NULL | Operations |

Every employee and every department appears.

* David has no matching department.
* Finance has no matching employees.
* Operations has no matching employees.
* Matching records appear together.

# 🗁 FULL OUTER JOIN Syntax

The basic syntax is:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
FULL OUTER JOIN table2
    ON table1.related_column = table2.related_column;
```

You can also write:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
FULL JOIN table2
    ON table1.related_column = table2.related_column;
```

`FULL JOIN` and `FULL OUTER JOIN` are equivalent in PostgreSQL.

Components:

| Component | Purpose |
| --- | --- |
| SELECT | Specifies the columns to retrieve |
| FROM | Defines the left table |
| FULL OUTER JOIN | Combines and preserves rows from both tables |
| ON | Defines the matching condition |
| WHERE | Filters the resulting rows |

Unlike INNER, LEFT, and RIGHT JOIN, FULL OUTER JOIN preserves unmatched records from both sides.

# 🗁 Understanding Matching and Unmatched Rows

Consider:

**table_a**

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

**table_b**

| id | city |
| ---: | --- |
| 1 | Dhaka |
| 2 | Gazipur |
| 4 | Chattogram |

Join the tables:

```sql
SELECT
    a.id AS a_id,
    a.name,
    b.id AS b_id,
    b.city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

Result:

| a_id | name | b_id | city |
| ---: | --- | ---: | --- |
| 1 | Alice | 1 | Dhaka |
| 2 | Bob | 2 | Gazipur |
| 3 | Charlie | NULL | NULL |
| NULL | NULL | 4 | Chattogram |

There are three situations:

**Matching records**

The IDs exist in both tables.

**Unmatched left-side records**

The record exists only in table A.

**Unmatched right-side records**

The record exists only in table B.

FULL OUTER JOIN includes all three situations.

# 🗁 FULL OUTER JOIN with Primary and Foreign Keys

FULL OUTER JOIN commonly uses relationships established through primary and foreign keys.

Example:

```sql
CREATE TABLE departments (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT
);
```

Retrieve every employee and department:

```sql
SELECT
    e.id AS employee_id,
    e.name AS employee_name,
    d.id AS department_id,
    d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.id;
```

This includes:

* Employees assigned to departments.
* Employees without matching departments.
* Departments without employees.

**Important:** A declared foreign key is not required for FULL OUTER JOIN. PostgreSQL evaluates the specified join condition regardless of whether a formal relationship constraint exists.

# 🗁 FULL OUTER JOIN with WHERE

You can combine FULL OUTER JOIN with WHERE to filter the result.

Example:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.id
WHERE d.name = 'Engineering';
```

This returns matching rows associated with Engineering.

However, unmatched employees whose department columns are NULL are excluded.

Another example:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.id
WHERE e.name IS NULL
   OR d.name IS NULL;
```

This returns unmatched records from either side.

# 🗁 Finding Unmatched Records from Both Tables

One of the most useful applications of FULL OUTER JOIN is identifying records that exist in one table but not the other.

Example:

```sql
SELECT
    a.id AS a_id,
    a.name AS a_name,
    b.id AS b_id,
    b.city AS b_city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id
WHERE a.id IS NULL
   OR b.id IS NULL;
```

This returns only unmatched records.

Result:

| a_id | a_name | b_id | b_city |
| ---: | --- | ---: | --- |
| 3 | Charlie | NULL | NULL |
| NULL | NULL | 4 | Chattogram |

How it works:

* Matching records have non-NULL IDs on both sides.
* Left-only records have NULL values on the right.
* Right-only records have NULL values on the left.
* The WHERE condition selects rows missing a match on either side.

This pattern is useful for database reconciliation and data-quality checks.

**Important:** Use columns that are guaranteed to be non-NULL for actual matched records, typically primary keys.

# 🗁 FULL OUTER JOIN with Multiple Conditions

The ON clause can contain multiple conditions.

Example:

```sql
SELECT
    a.id,
    a.name,
    b.status
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id
   AND a.company_id = b.company_id;
```

A record matches only when both conditions are satisfied.

Rows that do not satisfy the complete join condition are preserved as unmatched rows from their respective tables.

# 🗁 FULL OUTER JOIN with Multiple Tables

FULL OUTER JOIN can be combined with other joins.

Consider:

```text
employees
├── id
├── name
└── department_id

departments
├── id
└── name

projects
├── id
├── name
└── department_id
```

Example:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name,
    p.name AS project_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.id
LEFT JOIN projects p
    ON p.department_id = d.id;
```

This preserves employee and department records from the first FULL OUTER JOIN.

Matching projects are attached where available.

The behavior of subsequent joins depends on their join type and conditions.

For complex queries, parentheses can make the intended join grouping explicit.

# 🗁 FULL OUTER JOIN with COALESCE

FULL OUTER JOIN often produces NULL values because records may exist on only one side.

When both tables contain the same logical identifier, COALESCE can combine their values.

Example:

```sql
SELECT
    COALESCE(a.id, b.id) AS record_id,
    a.name,
    b.city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

`COALESCE(a.id, b.id)` returns:

* `a.id` when a left-side record exists.
* `b.id` when only a right-side record exists.

Result:

| record_id | name | city |
| ---: | --- | --- |
| 1 | Alice | Dhaka |
| 2 | Bob | Gazipur |
| 3 | Charlie | NULL |
| 4 | NULL | Chattogram |

This is particularly useful when displaying a single identifier for records coming from either table.

You can also combine names or other corresponding values:

```sql
SELECT
    COALESCE(a.name, b.name) AS display_name
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

Use COALESCE when the columns represent the same logical value.

# 🗁 FULL OUTER JOIN with Aggregation

FULL OUTER JOIN can be combined with aggregate functions.

Example:

```sql
SELECT
    COALESCE(a.id, b.id) AS department_id,
    COUNT(a.id) AS source_a_count,
    COUNT(b.id) AS source_b_count
FROM source_a a
FULL OUTER JOIN source_b b
    ON a.id = b.id
GROUP BY COALESCE(a.id, b.id);
```

This counts matching and unmatched records by identifier.

Another example:

```sql
SELECT
    COALESCE(a.category, b.category) AS category,
    COALESCE(SUM(a.amount), 0) AS source_a_total,
    COALESCE(SUM(b.amount), 0) AS source_b_total
FROM source_a a
FULL OUTER JOIN source_b b
    ON a.category = b.category
GROUP BY COALESCE(a.category, b.category);
```

This compares totals between two datasets.

**Important:** If either side contains multiple records for the same category, joining them directly can multiply rows and inflate aggregate totals. Aggregate each source independently before joining when the requirement is to compare totals per category.

# 🗁 FULL OUTER JOIN for Data Reconciliation

Data reconciliation means comparing two datasets to identify matching and missing records.

Suppose an application database and an external system maintain customer information.

**application_customers**

| id | email |
| ---: | --- |
| 1 | <alice@example.com> |
| 2 | <bob@example.com> |
| 3 | <charlie@example.com> |

**external_customers**

| id | email |
| ---: | --- |
| 1 | <alice@example.com> |
| 2 | <bob@example.com> |
| 4 | <david@example.com> |

Compare both datasets:

```sql
SELECT
    COALESCE(a.id, e.id) AS customer_id,
    a.email AS application_email,
    e.email AS external_email,
    CASE
        WHEN a.id IS NULL THEN 'Only in external system'
        WHEN e.id IS NULL THEN 'Only in application'
        ELSE 'Matched'
    END AS status
FROM application_customers a
FULL OUTER JOIN external_customers e
    ON a.id = e.id;
```

Example result:

| customer_id | application_email | external_email | status |
| ---: | --- | --- | --- |
| 1 | <alice@example.com> | <alice@example.com> | Matched |
| 2 | <bob@example.com> | <bob@example.com> | Matched |
| 3 | <charlie@example.com> | NULL | Only in application |
| 4 | NULL | <david@example.com> | Only in external system |

This pattern is useful for:

* Data migration verification.
* External API synchronization.
* Customer database reconciliation.
* Import validation.
* Detecting missing records.

If IDs are not shared between systems, choose an appropriate matching key, such as a normalized email address or external reference identifier.

# 🗁 FULL OUTER JOIN with CASE

CASE expressions allow you to classify matching and unmatched records.

Example:

```sql
SELECT
    COALESCE(a.id, b.id) AS record_id,
    CASE
        WHEN a.id IS NOT NULL AND b.id IS NOT NULL
            THEN 'Matched'
        WHEN a.id IS NOT NULL
            THEN 'Only in left table'
        ELSE 'Only in right table'
    END AS match_status
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

This provides a clear classification for every resulting record.

It is particularly useful for audit reports and synchronization workflows.

# 🗁 FULL OUTER JOIN and NULL Values

FULL OUTER JOIN introduces NULL values for unmatched columns on either side.

Example:

```sql
SELECT
    a.id,
    a.name,
    b.id,
    b.city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

For a left-only record:

```text
a.id | a.name | b.id | b.city
-----|--------|------|-------
3    | Charlie| NULL | NULL
```

For a right-only record:

```text
a.id | a.name | b.id | b.city
-----|--------|------|-------
NULL | NULL   | 4    | Chattogram
```

These NULL values indicate the absence of a matching row.

They do not necessarily mean the original table contains NULL values.

Ordinary equality also does not match NULL values:

```sql
ON a.reference_id = b.reference_id
```

If both values are NULL, the comparison evaluates to UNKNOWN.

If NULL values should match each other, PostgreSQL supports:

```sql
ON a.reference_id IS NOT DISTINCT FROM b.reference_id
```

Use NULL-safe matching only when it reflects the intended relationship.

# 🗁 FULL OUTER JOIN and Duplicate Rows

FULL OUTER JOIN can produce multiple rows when the join condition matches multiple records.

Consider:

**table_a**

| id | name |
| ---: | --- |
| 1 | Alice |
| 1 | Alice Updated |
| 2 | Bob |

**table_b**

| id | city |
| ---: | --- |
| 1 | Dhaka |
| 1 | Gazipur |
| 3 | Chattogram |

Query:

```sql
SELECT
    a.id AS a_id,
    a.name,
    b.id AS b_id,
    b.city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

For ID 1:

* Table A contains two matching rows.
* Table B contains two matching rows.
* Every matching combination is returned.

That produces four rows for ID 1.

The unmatched records for IDs 2 and 3 are also preserved.

This is normal relational join behavior.

If each identifier should represent one record, enforce uniqueness or deduplicate the datasets before joining.

# 🗁 FULL OUTER JOIN vs INNER JOIN

| Feature | INNER JOIN | FULL OUTER JOIN |
| --- | --- | --- |
| Matching rows | Included | Included |
| Unmatched left rows | Excluded | Included |
| Unmatched right rows | Excluded | Included |
| Preserves all left rows | No | Yes |
| Preserves all right rows | No | Yes |
| NULLs for unmatched records | No unmatched rows | Yes |

INNER JOIN returns only matching records.

FULL OUTER JOIN returns matching and unmatched records from both tables.

# 🗁 FULL OUTER JOIN vs LEFT JOIN

| Feature | LEFT JOIN | FULL OUTER JOIN |
| --- | --- | --- |
| Matching rows | Included | Included |
| Unmatched left rows | Included | Included |
| Unmatched right rows | Excluded | Included |
| Preserved sides | Left | Both |

LEFT JOIN preserves the left table.

FULL OUTER JOIN preserves both tables.

# 🗁 FULL OUTER JOIN vs RIGHT JOIN

| Feature | RIGHT JOIN | FULL OUTER JOIN |
| --- | --- | --- |
| Matching rows | Included | Included |
| Unmatched left rows | Excluded | Included |
| Unmatched right rows | Included | Included |
| Preserved sides | Right | Both |

RIGHT JOIN preserves the right table.

FULL OUTER JOIN preserves both tables.

# 🗁 FULL OUTER JOIN Performance

FULL OUTER JOIN performance depends on:

* Table sizes.
* Join conditions.
* Available indexes.
* Data distribution.
* Duplicate records.
* Query selectivity.
* PostgreSQL query planner decisions.

Useful practices include:

**Index join columns**

```sql
CREATE INDEX idx_source_a_id
ON source_a(id);

CREATE INDEX idx_source_b_id
ON source_b(id);
```

These indexes may help PostgreSQL evaluate join conditions efficiently.

**Use compatible data types**

Avoid unnecessary casts and conversions in join conditions.

**Select only required columns**

```sql
SELECT
    COALESCE(a.id, b.id) AS record_id,
    a.name,
    b.city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

**Avoid accidental row multiplication**

Check whether join keys are unique on each side.

**Aggregate before joining when appropriate**

If you need to compare totals, aggregate each dataset separately before joining to prevent inflated results.

**Inspect execution plans**

```sql
EXPLAIN
SELECT
    a.id,
    a.name,
    b.city
FROM table_a a
FULL OUTER JOIN table_b b
    ON a.id = b.id;
```

PostgreSQL commonly uses Hash Full Join or Merge Full Join strategies for full outer joins.

# 🗁 Common Mistakes

**Assuming FULL OUTER JOIN returns only unmatched rows**

FULL OUTER JOIN includes matching and unmatched records.

To retrieve only unmatched rows:

```sql
WHERE a.id IS NULL
   OR b.id IS NULL
```

**Forgetting COALESCE**

Selecting only `a.id` means right-only records display NULL for that column.

Use:

```sql
COALESCE(a.id, b.id)
```

when both columns represent the same identifier.

**Using nullable columns to identify unmatched records**

Prefer primary keys:

```sql
WHERE a.id IS NULL
```

rather than checking an optional field that could legitimately contain NULL.

**Ignoring duplicate join keys**

Multiple matches can multiply rows.

Check key uniqueness before reconciliation.

**Aggregating after a many-to-many join without considering multiplication**

Joining multiple matching records can inflate SUM and COUNT results.

Aggregate independently when necessary.

**Assuming NULL values match automatically**

Ordinary equality does not match NULL with NULL.

Use IS NOT DISTINCT FROM when NULL-safe matching is required.

**Using FULL OUTER JOIN unnecessarily**

If you only need every row from one table, LEFT JOIN or RIGHT JOIN may be simpler.

**Filtering unmatched records unintentionally**

WHERE conditions can remove rows that FULL OUTER JOIN initially preserved.

Understand how each filter affects NULL values.

# 🗁 Practical Exercises

Use the following database tables:

```sql
CREATE TABLE source_a (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    amount NUMERIC(10, 2)
);

CREATE TABLE source_b (
    id BIGINT PRIMARY KEY,
    city VARCHAR(100),
    amount NUMERIC(10, 2)
);
```

Insert sample data:

```sql
INSERT INTO source_a (id, name, amount)
VALUES
    (1, 'Alice', 100.00),
    (2, 'Bob', 200.00),
    (3, 'Charlie', 300.00);

INSERT INTO source_b (id, city, amount)
VALUES
    (1, 'Dhaka', 120.00),
    (2, 'Gazipur', 200.00),
    (4, 'Chattogram', 400.00);
```

**Exercise: Basic FULL OUTER JOIN**

* Retrieve all records from both tables.
* Match records using ID.
* Include unmatched records from both sides.
* Compare the result with INNER JOIN.

**Exercise: Find Unmatched Records**

* Find records existing only in source A.
* Find records existing only in source B.
* Find all records that do not have a match.

**Exercise: COALESCE**

* Display one identifier for every result row.
* Combine corresponding values from both tables.
* Replace missing numeric values with zero.

**Exercise: CASE**

* Classify records as Matched.
* Classify records as Only in source A.
* Classify records as Only in source B.
* Return a match-status column.

**Exercise: Multiple Conditions**

* Match records using ID and another column.
* Observe how additional conditions affect matching.
* Identify records that become unmatched.

**Exercise: Aggregation**

* Compare record counts between the two datasets.
* Calculate the total amount in each source.
* Identify matching records with different amounts.
* Avoid inflated totals when duplicate keys exist.

**Exercise: Data Reconciliation**

* Create two customer tables.
* Insert matching and unmatched customers.
* Compare them using email addresses.
* Generate a reconciliation report.
* Identify missing and inconsistent records.

**Exercise: NULL Handling**

* Insert records containing NULL reference values.
* Compare ordinary equality with IS NOT DISTINCT FROM.
* Observe how the FULL OUTER JOIN result changes.

**Exercise: Duplicate Records**

* Create two tables with non-unique join keys.
* Insert multiple records with the same key.
* Observe row multiplication.
* Deduplicate the source tables before joining.

**Exercise: Performance**

* Create indexes on join columns.
* Execute EXPLAIN.
* Inspect the execution plan.
* Compare the results with and without indexes.

# 🗁 Knowledge Check

* What is FULL OUTER JOIN?
* What is the difference between FULL JOIN and FULL OUTER JOIN?
* Which tables are preserved?
* What happens when a record has no matching row on either side?
* How does FULL OUTER JOIN differ from INNER JOIN?
* How does FULL OUTER JOIN differ from LEFT JOIN?
* How does FULL OUTER JOIN differ from RIGHT JOIN?
* How can you retrieve only unmatched records?
* Why is COALESCE useful with FULL OUTER JOIN?
* How can CASE classify matching and unmatched records?
* Why should primary keys be used when identifying unmatched records?
* Can FULL OUTER JOIN produce multiple rows for one identifier?
* What happens when both tables contain duplicate join keys?
* How does NULL affect equality comparisons?
* What does IS NOT DISTINCT FROM do?
* How can FULL OUTER JOIN help with database reconciliation?
* Why can aggregation after joining produce incorrect totals?
* Which indexes can help improve join performance?
* What execution strategies can PostgreSQL use?
* When should FULL OUTER JOIN be preferred over LEFT JOIN?

# 🗁 Key Takeaways

* FULL OUTER JOIN preserves all records from both tables.
* Matching rows are combined.
* Unmatched left-side records receive NULL values for right-side columns.
* Unmatched right-side records receive NULL values for left-side columns.
* FULL JOIN and FULL OUTER JOIN are equivalent.
* FULL OUTER JOIN is useful for reconciliation and data comparison.
* IS NULL conditions can identify unmatched records.
* COALESCE can combine corresponding identifiers from both tables.
* CASE can classify matching and unmatched records.
* Duplicate join keys can multiply result rows.
* NULL values do not match through ordinary equality.
* Aggregation must account for possible row multiplication.
* Appropriate indexes and accurate join conditions help query performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
