# PostgreSQL B-tree Indexes

B-tree is the default and most commonly used index type in PostgreSQL.

It provides efficient searching, sorting, range filtering, and comparison operations on indexed values.

B-tree indexes are suitable for many common database queries, including:

* Finding records by primary key.
* Searching using equality conditions.
* Filtering numeric ranges.
* Filtering date and timestamp ranges.
* Sorting query results.
* Enforcing unique values.
* Supporting foreign-key-related lookup patterns.

Understanding B-tree indexes is essential for designing efficient PostgreSQL databases and optimizing query performance.

# 🗁 What Is an Index?

An index is a data structure that helps a database locate records without scanning every row in a table.

Consider an employees table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(100),
    salary NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO employees (name, department, salary)
VALUES
    ('Alice', 'Engineering', 75000),
    ('Bob', 'Marketing', 55000),
    ('Charlie', 'Engineering', 85000),
    ('David', 'Sales', 60000),
    ('Eve', 'Marketing', 65000);
```

Consider this query:

```sql
SELECT *
FROM employees
WHERE name = 'Charlie';
```

Without a suitable index, PostgreSQL may perform a sequential scan, checking rows until it finds matching records.

An index provides another access path that can locate matching rows more efficiently.

# 🗁 What Is a B-tree?

B-tree stands for Balanced Tree.

It is a self-balancing search tree that organizes indexed values in sorted order.

PostgreSQL uses a B-tree variant based on a high-concurrency Lehman-Yao B-link tree implementation.

The structure contains:

* Root pages.
* Internal pages.
* Leaf pages.

```mermaid
flowchart TD
    R["Root Node<br/>[30 | 60]"]

    R --> N1["Internal Node<br/>[10 | 20]"]
    R --> N2["Internal Node<br/>[40 | 50]"]
    R --> N3["Internal Node<br/>[70 | 80]"]

    N1 --> L1["Leaf<br/>[5 | 8]"]
    N1 --> L2["Leaf<br/>[12 | 15]"]
    N1 --> L3["Leaf<br/>[22 | 25]"]

    N2 --> L4["Leaf<br/>[32 | 35]"]
    N2 --> L5["Leaf<br/>[42 | 45]"]
    N2 --> L6["Leaf<br/>[52 | 55]"]

    N3 --> L7["Leaf<br/>[62 | 65]"]
    N3 --> L8["Leaf<br/>[72 | 75]"]
    N3 --> L9["Leaf<br/>[82 | 90]"]

    style R fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style N1 fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style N2 fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style N3 fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style L1 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L2 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L3 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L4 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L5 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L6 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L7 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L8 fill:#d1fae5,stroke:#059669,color:#064e3b
    style L9 fill:#d1fae5,stroke:#059669,color:#064e3b
```

**Root page**

The root page is the starting point for searching the index.

It contains keys and references to lower-level pages.

**Internal pages**

Internal pages guide searches toward the appropriate leaf page.

They contain separator keys and child-page references.

**Leaf pages**

Leaf pages contain indexed key values and references to table rows, represented by tuple identifiers (TIDs).

The leaf pages are linked to support ordered traversal.

# 🗁 How B-tree Searching Works

Suppose an index contains these values:

```text
10, 20, 30, 40, 50, 60, 70, 80, 90
```

To find the value `60`, PostgreSQL navigates through the tree instead of checking every table row.

Conceptually:

```text
                [40]
               /    \
          [20]       [60, 80]
         /   \       /   |   \
       [10] [30]   [50] [70] [90]
```

The actual PostgreSQL structure is page-oriented and more sophisticated than this simplified representation.

Searching follows separator keys until the appropriate leaf page is reached.

For a balanced tree, the number of navigation levels grows logarithmically with the number of indexed entries.

This is why B-tree indexes can support efficient lookups on large tables.

# 🗁 Create a B-tree Index

B-tree is the default index method in PostgreSQL.

Create an index:

```sql
CREATE INDEX idx_employees_name
ON employees (name);
```

This is equivalent to explicitly specifying B-tree:

```sql
CREATE INDEX idx_employees_name
ON employees
USING BTREE (name);
```

Both statements create a B-tree index.

# 🗁 Query Using a B-tree Index

After creating the index, PostgreSQL can use it for suitable queries.

**Equality comparison:**

```sql
SELECT *
FROM employees
WHERE name = 'Charlie';
```

**Greater-than comparison:**

```sql
SELECT *
FROM employees
WHERE salary > 60000;
```

**Less-than comparison:**

```sql
SELECT *
FROM employees
WHERE salary < 70000;
```

**Range comparison:**

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 50000 AND 80000;
```

**Comparison using dates:**

```sql
SELECT *
FROM employees
WHERE created_at >= TIMESTAMP '2026-01-01';
```

The indexed column must have an appropriate B-tree operator class for the comparison.

# 🗁 B-tree Index Supported Operators

B-tree indexes support common comparison operators.

| Operator | Meaning | Example |
| --- | --- | --- |
| `=` | Equal | `id = 10` |
| `<` | Less than | `salary < 50000` |
| `<=` | Less than or equal | `salary <= 50000` |
| `>` | Greater than | `salary > 50000` |
| `>=` | Greater than or equal | `salary >= 50000` |
| `BETWEEN` | Inclusive range | `salary BETWEEN 40000 AND 80000` |
| `IN` | Match any supplied value | `id IN (1, 2, 3)` |
| `IS NULL` | Match null values | `department IS NULL` |
| `IS NOT NULL` | Match non-null values | `department IS NOT NULL` |

The planner may transform some SQL conditions into index conditions.

For example, `IN` can be implemented using multiple index searches.

# 🗁 B-tree Index for Sorting

B-tree indexes store keys in sorted order.

Therefore, PostgreSQL can sometimes use an index to satisfy `ORDER BY` without performing a separate sort.

Create an index:

```sql
CREATE INDEX idx_employees_salary
ON employees (salary);
```

Query:

```sql
SELECT *
FROM employees
ORDER BY salary;
```

Descending order:

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

PostgreSQL can scan a B-tree index in either direction.

This makes ordinary ascending B-tree indexes useful for both ascending and descending sorting on a single indexed key.

An index is not guaranteed to be used. PostgreSQL evaluates the estimated cost of index scanning against other execution strategies.

# 🗁 B-tree Index for MIN and MAX

B-tree indexes can efficiently locate the smallest or largest indexed values.

Example:

```sql
SELECT MIN(salary)
FROM employees;
```

Find the maximum salary:

```sql
SELECT MAX(salary)
FROM employees;
```

An appropriate index may allow PostgreSQL to locate these values without scanning the entire table.

The actual execution strategy depends on the query plan and table statistics.

# 🗁 Create a Unique B-tree Index

A unique index ensures that duplicate indexed key values are not allowed.

```sql
CREATE UNIQUE INDEX idx_employees_email
ON employees (email);
```

This prevents multiple rows from having the same non-null email value.

PostgreSQL allows multiple `NULL` values in a unique index by default because `NULL` values are considered distinct for ordinary uniqueness enforcement.

For a unique index that treats nulls as equal, PostgreSQL supports:

```sql
CREATE UNIQUE INDEX idx_employees_email_unique
ON employees (email)
NULLS NOT DISTINCT;
```

This requires a PostgreSQL version that supports `NULLS NOT DISTINCT` for unique indexes.

A primary key automatically creates a unique B-tree index by default.

# 🗁 Primary Keys and B-tree Indexes

When you define a primary key:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    username VARCHAR(100)
);
```

PostgreSQL automatically creates a unique B-tree index to enforce primary-key uniqueness.

You can inspect the index:

```sql
SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'users';
```

You do not normally need to create another index on the same primary-key column.

# 🗁 Composite B-tree Indexes

A composite index contains multiple columns.

For example:

```sql
CREATE INDEX idx_employees_department_salary
ON employees (department, salary);
```

This index stores entries ordered by:

* `department` first.
* `salary` within each department.

It can efficiently support queries such as:

```sql
SELECT *
FROM employees
WHERE department = 'Engineering';
```

It can also support:

```sql
SELECT *
FROM employees
WHERE department = 'Engineering'
AND salary > 60000;
```

And:

```sql
SELECT *
FROM employees
WHERE department = 'Engineering'
ORDER BY salary;
```

The order of columns matters.

An index on `(department, salary)` is generally useful for conditions involving the leading `department` column, optionally followed by conditions on `salary`.

It is not generally an efficient substitute for an index on `salary` alone.

# 🗁 Column Order in Composite Indexes

Consider two indexes:

```sql
CREATE INDEX idx_department_salary
ON employees (department, salary);
```

```sql
CREATE INDEX idx_salary_department
ON employees (salary, department);
```

These indexes have different ordering structures.

**Index A:**

```text
(department, salary)
```

Useful for:

```sql
WHERE department = 'Engineering'
```

```sql
WHERE department = 'Engineering'
AND salary > 60000
```

**Index B:**

```text
(salary, department)
```

Useful for:

```sql
WHERE salary > 60000
```

```sql
WHERE salary > 60000
AND department = 'Engineering'
```

PostgreSQL's modern B-tree implementation can sometimes use skip scan to exploit later index columns when leading-column conditions are missing. However, this is cost-dependent and does not make column order irrelevant.

Choose column order based on actual query patterns.

# 🗁 Equality and Range Conditions

A useful general principle for multicolumn B-tree indexes is:

* Equality conditions on leading columns are especially effective.
* A range condition on the first non-equality column generally limits the portion of the index scanned.
* Conditions on later columns may still be checked by the index or used as filters, but do not necessarily reduce the scanned range in the same way.

Example:

```sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 10
AND order_date >= DATE '2026-01-01';
```

This query aligns with the index structure.

The database can locate the relevant customer range and then scan the applicable date range.

# 🗁 B-tree Index with DESC Ordering

You can define an index with a specific sort direction.

```sql
CREATE INDEX idx_employees_salary_desc
ON employees (salary DESC);
```

This can be useful for queries that frequently request descending order.

For a single column, an ordinary ascending B-tree index can also be scanned backward.

Explicit sort directions become more important in multicolumn indexes.

Example:

```sql
CREATE INDEX idx_orders_customer_date
ON orders (
    customer_id ASC,
    order_date DESC
);
```

This index can support:

```sql
SELECT *
FROM orders
WHERE customer_id = 10
ORDER BY order_date DESC;
```

It can also support the complete reverse ordering:

```sql
ORDER BY customer_id DESC, order_date ASC;
```

However, it does not directly provide every possible combination of ascending and descending order.

# 🗁 B-tree Index with NULL Ordering

B-tree indexes support sorting and searching involving `NULL` values.

By default, PostgreSQL B-tree indexes treat `NULL` values as larger than non-null values.

For ascending order, nulls are therefore last.

For descending order, nulls are first.

You can specify the desired null ordering:

```sql
CREATE INDEX idx_employees_department
ON employees (
    department ASC NULLS LAST
);
```

Example query:

```sql
SELECT *
FROM employees
ORDER BY department ASC NULLS LAST;
```

An index with a matching ordering can help PostgreSQL avoid an additional sort.

# 🗁 B-tree Index for Pattern Matching

B-tree indexes can support some prefix pattern searches.

Example:

```sql
CREATE INDEX idx_employees_name
ON employees (name);
```

A query such as:

```sql
SELECT *
FROM employees
WHERE name LIKE 'Ali%';
```

may use a B-tree index when the pattern is a constant prefix and the applicable collation and operator class support the comparison.

For some non-C collations, a pattern operator class may be necessary:

```sql
CREATE INDEX idx_employees_name_pattern
ON employees (name text_pattern_ops);
```

This operator class supports pattern-oriented comparisons.

However, it is not a general replacement for ordinary B-tree indexing. If the application needs both locale-aware sorting and pattern matching, separate indexes may be necessary.

A leading wildcard generally prevents a conventional B-tree index from efficiently supporting the pattern:

```sql
WHERE name LIKE '%Ali%'
```

For substring and similarity searches, consider `pg_trgm`.

# 🗁 B-tree Index and Functions

Applying a function to an indexed column can prevent PostgreSQL from using an ordinary index directly for the expression.

Example:

```sql
SELECT *
FROM employees
WHERE LOWER(name) = 'alice';
```

An ordinary index on `name` does not directly index the result of `LOWER(name)`.

Create an expression index:

```sql
CREATE INDEX idx_employees_lower_name
ON employees (LOWER(name));
```

Now the query can use the matching expression:

```sql
SELECT *
FROM employees
WHERE LOWER(name) = 'alice';
```

Expression indexes are useful for frequently queried transformations.

The expression must be immutable for PostgreSQL expression indexes.

# 🗁 Partial B-tree Indexes

A partial index contains entries only for rows that satisfy a specified condition.

Example:

```sql
CREATE INDEX idx_active_employees
ON employees (department)
WHERE active = TRUE;
```

This index contains only active employees.

A matching query:

```sql
SELECT *
FROM employees
WHERE active = TRUE
AND department = 'Engineering';
```

can use the partial index when the planner can establish that the query condition implies the index predicate.

Partial indexes can reduce index size and maintenance costs when only a subset of rows is important to common queries.

Partial indexes are covered in detail in the dedicated partial-index documentation.

# 🗁 Covering B-tree Indexes with INCLUDE

PostgreSQL supports `INCLUDE` columns for B-tree indexes.

Included columns are stored in the index but are not part of the search key.

Example:

```sql
CREATE INDEX idx_employees_department
ON employees (department)
INCLUDE (name, salary);
```

Query:

```sql
SELECT
    name,
    salary
FROM employees
WHERE department = 'Engineering';
```

The index contains all the requested columns.

PostgreSQL may perform an index-only scan if visibility information allows it to avoid fetching table rows.

Included columns:

* Do not determine index ordering.
* Do not participate in index search conditions.
* Do not enforce uniqueness.
* Increase index storage requirements.

Index-only scans are not guaranteed simply because every selected column exists in the index.

# 🗁 Inspect B-tree Index Usage

Use `EXPLAIN` to inspect how PostgreSQL plans a query.

```sql
EXPLAIN
SELECT *
FROM employees
WHERE name = 'Charlie';
```

A possible plan:

```text
Index Scan using idx_employees_name on employees
  Index Cond: ((name)::text = 'Charlie'::text)
```

The planner may also choose a sequential scan.

Use:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE name = 'Charlie';
```

This executes the query and reports actual execution information.

Look for:

* `Seq Scan`: Sequential table scan.
* `Index Scan`: Index lookup followed by table-row access.
* `Index Only Scan`: Retrieval from the index when visibility permits.
* `Bitmap Index Scan`: Identifies matching row locations.
* `Bitmap Heap Scan`: Fetches table rows using a bitmap.

An index not appearing in a plan does not automatically mean the index is broken.

For small tables or queries returning a large percentage of rows, a sequential scan may be cheaper.

# 🗁 Inspect Existing Indexes

PostgreSQL provides the `pg_indexes` system view.

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'employees';
```

Inspect index sizes:

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'employees';
```

Inspect index usage statistics:

```sql
SELECT
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'employees';
```

These statistics can help identify indexes that are frequently used or potentially unnecessary.

Statistics are collected over time and may reset. Interpret them in the context of the monitoring period.

# 🗁 Reindex a B-tree Index

Indexes can require maintenance because of page fragmentation, accumulated dead entries, or other operational conditions.

PostgreSQL provides `REINDEX`.

Rebuild an index:

```sql
REINDEX INDEX idx_employees_name;
```

Rebuild all indexes on a table:

```sql
REINDEX TABLE employees;
```

Rebuild an index concurrently:

```sql
REINDEX INDEX CONCURRENTLY idx_employees_name;
```

Concurrent reindexing reduces blocking of ordinary table writes but has additional operational requirements and cannot run inside a transaction block.

Do not reindex routinely without evidence of a maintenance need.

# 🗁 Drop a B-tree Index

Remove an index:

```sql
DROP INDEX idx_employees_name;
```

Use `IF EXISTS` to avoid an error if the index is missing:

```sql
DROP INDEX IF EXISTS idx_employees_name;
```

Drop an index concurrently:

```sql
DROP INDEX CONCURRENTLY IF EXISTS idx_employees_name;
```

Concurrent index removal reduces blocking but cannot run inside a transaction block.

Before removing an index, check whether it supports important queries or constraints.

# 🗁 Advantages of B-tree Indexes

* Efficient equality searches.
* Efficient range queries.
* Support for ordered scans.
* Support for ascending and descending access.
* Suitable for many common data types.
* Support for unique indexes.
* Support for composite indexes.
* Support for expression and partial indexes.
* Support for index-only scans when visibility conditions permit.
* Automatic creation for ordinary primary keys and unique constraints.

# 🗁 Limitations of B-tree Indexes

* Require additional disk space.
* Increase the cost of inserts, updates, and deletes.
* Cannot efficiently handle every search pattern.
* Leading-wildcard searches generally require another strategy.
* Large indexes can increase maintenance costs.
* Too many indexes can slow write-heavy workloads.
* A query may still use a sequential scan when that is cheaper.
* A conventional B-tree index is not a general-purpose full-text or similarity-search solution.

# 🗁 When Should You Use B-tree Indexes?

B-tree is a good choice when queries frequently use:

* Equality comparisons.
* Range conditions.
* Sorting.
* Minimum and maximum values.
* Unique constraints.
* Composite filtering.
* Prefix matching under suitable conditions.

Example:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at);
```

This can be useful for:

```sql
SELECT *
FROM orders
WHERE customer_id = 100
AND created_at >= TIMESTAMP '2026-01-01'
ORDER BY created_at DESC;
```

B-tree is generally the first index type to consider for ordinary scalar columns.

# 🗁 Practical Exercises

**Exercise: Create a B-tree Index**

* Create an employees table.
* Insert several thousand records.
* Create a B-tree index on `name`.
* Query an employee by name.
* Inspect the execution plan.

**Exercise: Range Queries**

* Create an index on `salary`.
* Find employees earning more than a specified amount.
* Find employees within a salary range.
* Compare query plans.

**Exercise: Sorting**

* Create an index on `created_at`.
* Query records in ascending order.
* Query records in descending order.
* Examine whether PostgreSQL uses an index scan.

**Exercise: Composite Indexes**

* Create an index on `(department, salary)`.
* Query using the first column.
* Query using both columns.
* Query using only the second column.
* Compare the plans.
* Reverse the index column order and compare again.

**Exercise: Expression Indexes**

* Create an index on `LOWER(name)`.
* Search using `LOWER(name)`.
* Compare the execution plan with an ordinary index on `name`.

**Exercise: Covering Indexes**

* Create a B-tree index using `INCLUDE`.
* Query only the indexed and included columns.
* Inspect whether PostgreSQL chooses an index-only scan.
* Investigate how table visibility affects the result.

**Exercise: Index Maintenance**

* Inspect index sizes.
* Review index usage statistics.
* Rebuild an index.
* Remove an unused test index.
* Compare storage and execution plans.

# 🗁 Knowledge Check

* What is a B-tree index?
* Why is B-tree the default PostgreSQL index type?
* What are root, internal, and leaf pages?
* How does B-tree indexing improve lookup performance?
* Which comparison operators are supported by B-tree indexes?
* How can B-tree indexes help with sorting?
* What is a unique B-tree index?
* What is a composite B-tree index?
* Why does column order matter in a composite index?
* What is the difference between an index scan and an index-only scan?
* What is an expression index?
* What is a partial index?
* What does `INCLUDE` do?
* Why might PostgreSQL choose a sequential scan even when an index exists?
* How can you inspect index usage statistics?
* When should you consider reindexing?
* Why are B-tree indexes unsuitable for some substring and full-text searches?

# 🗁 Key Takeaways

* B-tree is PostgreSQL's default index method.
* It organizes keys in sorted order using a balanced, page-oriented tree structure.
* B-tree supports equality, range, comparison, and sorting operations.
* It can support unique constraints and primary keys.
* Composite index column order affects which queries can use the index efficiently.
* Expression indexes support frequently queried transformations.
* Partial indexes store only rows satisfying a condition.
* `INCLUDE` columns can support index-only scans.
* `EXPLAIN` and `EXPLAIN ANALYZE` help investigate index usage.
* Indexes improve suitable read operations but add storage and write overhead.
* Index design should be based on actual query patterns and execution plans.

# 🗁 Further Reading

* [PostgreSQL Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
* [PostgreSQL B-tree Indexes](https://www.postgresql.org/docs/current/btree.html)
* [PostgreSQL Index Introduction](https://www.postgresql.org/docs/current/indexes-intro.html)
* [PostgreSQL Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
* [PostgreSQL Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html)
* [PostgreSQL Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html)
* [PostgreSQL Index-Only Scans](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
* [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
