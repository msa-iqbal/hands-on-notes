# Index Basics

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What database indexes are and why they are needed.
* How database indexes organize and locate records.
* The relationship between indexes and query execution.
* The difference between sequential scans and index scans.
* How PostgreSQL creates and uses indexes.
* How to identify suitable columns for indexing.
* The trade-offs between read performance and write performance.
* How to inspect basic index information.

# 🗁 Introduction to Database Indexes

### 🖆 What Is a Database Index?

A database index is a data structure that helps a database locate records without examining every row in a table.

Consider a table containing thousands or millions of users:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    age INTEGER,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Suppose an application frequently searches for users by email:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Without an index on `email`, PostgreSQL may need to examine every row to find the matching record.

An index can provide a more efficient lookup path.

```sql
CREATE INDEX idx_users_email
ON users (email);
```

Now PostgreSQL can consider using the index to locate the matching row.

### 🖆 Real-World Analogy

Imagine a physical library containing 100,000 books.

Without a catalog, finding a particular book may require checking every shelf.

With a catalog, you can search by title or author and identify where the book is located.

A database index works similarly:

| Library Concept | Database Concept |
| --- | --- |
| Library collection | Database table |
| Book | Table row |
| Catalog | Database index |
| Book title | Indexed column |
| Shelf location | Row reference |
| Finding a book | Query execution |

The index does not replace the actual table. It provides an additional structure that helps locate the required records.

# 🗁 How Database Indexes Work

### 🖆 Index Structure

An index stores indexed values along with information that allows the database to locate corresponding table rows.

The internal structure depends on the index access method.

For example, a PostgreSQL B-tree index organizes values in a balanced tree.

A simplified conceptual representation:

```text
                 [50]
                /    \
             [25]    [75]
             /  \    /  \
           [10] [35][60] [90]
```

A search for `60` follows a path through the tree rather than checking every indexed value.

Actual PostgreSQL B-tree indexes use pages, internal nodes, and leaf pages. The diagram is only a simplified illustration.

### 🖆 Index Lookup Process

Consider:

```sql
SELECT *
FROM users
WHERE id = 500;
```

Because `id` is a primary key, PostgreSQL automatically creates a unique B-tree index for it.

A simplified lookup process:

```text
              SQL Query
                  |
                  v
             Query Planner
                  |
                  v
           Choose Access Path
                  |
                  v
             Search Index
                  |
                  v
          Locate Matching Entry
                  |
                  v
          Retrieve Table Row
                  |
                  v
             Return Result
```

The query planner decides whether using the index is cheaper than scanning the table.

### 🖆 Index Entries and Table Rows

A PostgreSQL index generally stores:

* Indexed values or expressions.
* Information identifying corresponding table tuples.
* Internal metadata required by the index access method.

For ordinary PostgreSQL heap tables, an index entry contains a tuple identifier (TID) that identifies the corresponding heap tuple location.

The index and table are separate physical structures.

This means retrieving a row through an index can require an additional table access.

# 🗁 Why Indexes Are Important

### 🖆 Faster Filtering

Indexes can improve queries that search for specific values.

Without an appropriate index:

```sql
SELECT *
FROM products
WHERE category_id = 10;
```

PostgreSQL may examine the entire table.

With an index:

```sql
CREATE INDEX idx_products_category_id
ON products (category_id);
```

PostgreSQL can consider using the index to find matching records.

### 🖆 Faster Joins

Indexes can improve joins when they help locate matching rows.

```sql
SELECT
    customers.name,
    orders.id,
    orders.total
FROM customers
JOIN orders
    ON orders.customer_id = customers.id;
```

An index on `orders.customer_id` may improve access to matching orders.

```sql
CREATE INDEX idx_orders_customer_id
ON orders (customer_id);
```

Remember that PostgreSQL automatically indexes primary-key and unique columns, but does not automatically index the referencing side of a foreign-key relationship.

### 🖆 Faster Sorting

An appropriate index can provide rows in the requested order.

```sql
SELECT *
FROM products
ORDER BY price;
```

An index on `price` may allow PostgreSQL to avoid an explicit sorting operation.

```sql
CREATE INDEX idx_products_price
ON products (price);
```

Whether PostgreSQL uses the index depends on the query and estimated execution cost.

### 🖆 Supporting Unique Values

A unique index prevents duplicate indexed values.

```sql
CREATE UNIQUE INDEX uq_users_email
ON users (email);
```

This is useful when an application requires email addresses to be unique.

For ordinary business rules, a `UNIQUE` constraint is often clearer:

```sql
ALTER TABLE users
ADD CONSTRAINT uq_users_email
UNIQUE (email);
```

PostgreSQL creates a unique B-tree index to enforce that constraint.

# 🗁 Sequential Scan vs Index Scan

### 🖆 Sequential Scan

A sequential scan reads table pages and checks rows against the query condition.

Example:

```sql
SELECT *
FROM users
WHERE age >= 30;
```

A simplified execution plan:

```text
Seq Scan on users
  Filter: (age >= 30)
```

A sequential scan may be appropriate when:

* The table is small.
* A large percentage of rows matches.
* The query needs most table columns.
* Reading the table sequentially is cheaper than performing many index lookups.

A sequential scan is not automatically a performance problem.

### 🖆 Index Scan

An index scan searches an index and retrieves the matching table rows.

Example:

```sql
CREATE INDEX idx_users_age
ON users (age);
```

Query:

```sql
SELECT *
FROM users
WHERE age = 30;
```

A simplified execution plan:

```text
Index Scan using idx_users_age on users
  Index Cond: (age = 30)
```

An index scan is often useful when a query retrieves a relatively small number of rows.

### 🖆 Index-Only Scan

An index-only scan can retrieve the required values from the index without accessing the table heap for every result.

Example:

```sql
CREATE INDEX idx_users_email_name
ON users (email)
INCLUDE (name);
```

Query:

```sql
SELECT email, name
FROM users
WHERE email = 'alex@example.com';
```

The index contains both requested columns.

PostgreSQL may therefore choose an index-only scan.

However, index-only scans depend on visibility information in the visibility map. Heap visits may still be necessary when visibility cannot be established from that information.

### 🖆 Bitmap Scan

PostgreSQL can use bitmap operations to identify matching table locations before retrieving rows.

A simplified execution plan:

```text
Bitmap Heap Scan on users
  Recheck Cond: (age = 30)
  -> Bitmap Index Scan on idx_users_age
```

Bitmap scans are useful in some queries that retrieve multiple rows or combine results from multiple indexes.

# 🗁 Creating Your First Index in PostgreSQL

### 🖆 Create a Sample Table

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Insert Sample Records

```sql
INSERT INTO employees (
    name,
    email,
    department,
    salary
)
VALUES
    ('Alex', 'alex@example.com', 'Engineering', 75000),
    ('Sarah', 'sarah@example.com', 'HR', 55000),
    ('John', 'john@example.com', 'Engineering', 82000),
    ('Emily', 'emily@example.com', 'Finance', 68000),
    ('David', 'david@example.com', 'Marketing', 60000);
```

### 🖆 Execute a Query Before Creating an Index

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department = 'Engineering';
```

PostgreSQL may choose a sequential scan because the table contains very few rows.

### 🖆 Create an Index

```sql
CREATE INDEX idx_employees_department
ON employees (department);
```

### 🖆 Execute the Query Again

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department = 'Engineering';
```

The index now exists, but PostgreSQL may still choose a sequential scan because scanning a tiny table can be cheaper.

This is an important concept: creating an index does not force PostgreSQL to use it.

### 🖆 Test with a Larger Dataset

For a larger experiment, generate additional rows:

```sql
INSERT INTO employees (
    name,
    email,
    department,
    salary
)
SELECT
    'Employee ' || number,
    'employee' || number || '@example.com',
    CASE
        WHEN number % 4 = 0 THEN 'Engineering'
        WHEN number % 4 = 1 THEN 'HR'
        WHEN number % 4 = 2 THEN 'Finance'
        ELSE 'Marketing'
    END,
    40000 + (number % 60000)
FROM generate_series(1, 100000) AS number;
```

Update planner statistics:

```sql
ANALYZE employees;
```

Inspect the query plan again:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE department = 'Engineering';
```

Because a large proportion of rows belongs to Engineering, PostgreSQL may still prefer a sequential scan. This is expected behavior.

# 🗁 Choosing Columns to Index

### 🖆 Frequently Filtered Columns

Columns used frequently in selective `WHERE` conditions are common candidates.

```sql
SELECT *
FROM orders
WHERE order_number = 'ORD-10025';
```

Potential index:

```sql
CREATE INDEX idx_orders_order_number
ON orders (order_number);
```

### 🖆 Foreign-Key Columns

Foreign-key columns are often used in joins and relationship lookups.

```sql
CREATE INDEX idx_orders_customer_id
ON orders (customer_id);
```

This can improve queries that retrieve orders belonging to a particular customer.

### 🖆 Frequently Sorted Columns

Columns used frequently in `ORDER BY` may benefit from indexing.

```sql
CREATE INDEX idx_orders_created_at
ON orders (created_at DESC);
```

### 🖆 Columns Used in Range Queries

B-tree indexes are suitable for many range conditions.

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500;
```

Potential index:

```sql
CREATE INDEX idx_products_price
ON products (price);
```

### 🖆 Columns Used in Unique Business Rules

When a business rule requires unique values, use a unique constraint or unique index.

```sql
ALTER TABLE employees
ADD CONSTRAINT uq_employees_email
UNIQUE (email);
```

### 🖆 Columns That May Not Benefit from Indexing

Indexing every column is not a good strategy.

A column may be a poor candidate when:

* Queries rarely use it.
* It has very low selectivity.
* Queries retrieve most table rows.
* Its values change frequently.
* The index consumes significant storage without providing measurable benefits.

Low-cardinality columns are not automatically unsuitable for indexing. Their usefulness depends on data distribution, query patterns, and other conditions.

# 🗁 Index Selectivity Fundamentals

### 🖆 What Is Selectivity?

Selectivity describes how effectively a condition narrows down the number of matching rows.

Suppose a table contains 100,000 employees.

Consider two columns:

| Column | Distinct Values | Example |
| --- | ---: | --- |
| `gender` | 2 | Male, Female |
| `email` | 100,000 | Unique email addresses |

A query filtering by email may return one row.

A query filtering by gender may return approximately half the table.

The email condition is generally more selective.

### 🖆 High-Selectivity Columns

High-selectivity columns contain many distinct values relative to the number of rows.

Examples:

* Email addresses.
* Order numbers.
* UUID identifiers.
* Unique account identifiers.

These columns are often good candidates for indexes when frequently queried.

### 🖆 Low-Selectivity Columns

Low-selectivity columns contain relatively few distinct values.

Examples:

* Boolean flags.
* Status categories.
* Gender categories.
* Small classification fields.

An index may still be useful for a low-selectivity column when a particular value is rare or when a partial index can target a small subset.

### 🖆 Selectivity and Query Planning

PostgreSQL uses statistics to estimate how many rows a query will return.

The planner compares possible execution paths and chooses an estimated lower-cost plan.

A selective condition may favor an index scan, while a condition matching many rows may favor a sequential scan.

# 🗁 Index Storage and Performance Costs

### 🖆 Additional Storage

Indexes consume disk space independently of the table.

A table with several indexes may require significantly more storage than the table alone.

Inspect index sizes:

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### 🖆 Slower Insert Operations

When inserting a new row, PostgreSQL may need to add corresponding entries to multiple indexes.

More indexes can increase insertion work.

### 🖆 Slower Update Operations

Updating indexed values may require index maintenance.

For example:

```sql
UPDATE employees
SET department = 'Finance'
WHERE id = 10;
```

If `department` is indexed, PostgreSQL must maintain the affected index entries.

### 🖆 Slower Delete Operations

Deleting rows also requires maintaining associated indexes.

### 🖆 Maintenance Overhead

Indexes require storage management and maintenance.

Their effectiveness should be evaluated as table size, data distribution, and application workloads change.

# 🗁 Inspecting Indexes in PostgreSQL

### 🖆 List Indexes Using psql

```text
\di
```

Display indexes associated with a particular table:

```text
\d employees
```

### 🖆 Query the PostgreSQL Index Catalog

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;
```

### 🖆 Inspect Index Usage Statistics

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;
```

These statistics help evaluate index usage, but they should not be treated as the only basis for removing an index.

For example, an index enforcing uniqueness may be essential even if application queries rarely scan it.

# 🗁 Practical Exercises

### 🖆 Exercise: Create and Inspect an Index

Create a table:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    category VARCHAR(100),
    price NUMERIC(10, 2),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample records:

```sql
INSERT INTO products (name, category, price)
VALUES
    ('Laptop', 'Electronics', 1200),
    ('Keyboard', 'Accessories', 80),
    ('Monitor', 'Electronics', 350),
    ('Mouse', 'Accessories', 35),
    ('Desk', 'Furniture', 250);
```

Complete these tasks:

* Run a query filtering by `category`.
* Inspect its execution plan.
* Create an index on `category`.
* Run the query again.
* Generate additional records using `generate_series`.
* Run `ANALYZE` on the table.
* Compare execution plans.
* Inspect the index definition and size.
* Drop the index and observe the difference.

### 🖆 Exercise: Identify Index Candidates

Consider this query:

```sql
SELECT *
FROM orders
WHERE customer_id = 20
  AND status = 'completed'
ORDER BY created_at DESC
LIMIT 10;
```

Identify:

* Which columns are used for filtering?
* Which column is used for sorting?
* Would a composite index be worth testing?
* What execution-plan details would help determine whether it improves performance?

# 🗁 Knowledge Check

### 🖆 Questions

**What is a database index?**

* A separate data structure that helps locate table records.
* A replacement for the original table.
* A database backup.
* A query result cache.

**Does creating an index guarantee that PostgreSQL will use it?**

* Yes, always.
* No, the query planner chooses the execution plan.
* Only for primary keys.
* Only for large tables.

**Which access method is PostgreSQL's default index type?**

* Hash.
* GIN.
* B-tree.
* BRIN.

**Why can too many indexes be harmful?**

* They prevent SELECT queries.
* They increase storage and write-maintenance costs.
* They remove table constraints.
* They disable transactions.

**What does an index scan generally do?**

* Searches an index to locate matching records.
* Rebuilds the entire table.
* Deletes unused rows.
* Creates a database backup.

### 🖆 Answers

* A separate data structure that helps locate table records.
* No, the query planner chooses the execution plan.
* B-tree.
* They increase storage and write-maintenance costs.
* Searches an index to locate matching records.

# 🗁 Key Takeaways

* An index is an additional data structure that helps locate table records.
* Indexes can improve filtering, joins, sorting, and uniqueness enforcement.
* PostgreSQL stores indexes separately from table data.
* The query planner decides whether an index is beneficial.
* Sequential scans are sometimes more efficient than index scans.
* Index selectivity influences query-planning decisions.
* Indexes consume storage and increase write-maintenance costs.
* Index design should be based on actual query patterns and measured performance.
* An effective indexing strategy balances read performance, write performance, and storage.

# 🗁 Further Reading

* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* PostgreSQL Documentation — Index Types: <https://www.postgresql.org/docs/current/indexes-types.html>
* PostgreSQL Documentation — CREATE INDEX: <https://www.postgresql.org/docs/current/sql-createindex.html>
* PostgreSQL Documentation — EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html>
* PostgreSQL Documentation — Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
