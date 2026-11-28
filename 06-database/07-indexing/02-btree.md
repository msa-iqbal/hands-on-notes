# B-tree Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What a B-tree index is and how it organizes data.
* Why PostgreSQL uses B-tree as its default index type.
* How B-tree indexes support equality and range queries.
* How B-tree indexes support sorting and ordered retrieval.
* How ascending and descending index ordering works.
* How to create, inspect, and remove B-tree indexes.
* How composite B-tree indexes work at a basic level.
* When B-tree indexes are appropriate and when another index type may be better.

# 🗁 Introduction to B-tree Indexes

### 🖆 What Is a B-tree Index?

A B-tree index is a balanced tree-based data structure that organizes indexed values in sorted order.

It allows PostgreSQL to locate values efficiently without scanning every index entry.

B-tree is PostgreSQL's default index access method. When you create an ordinary index without specifying an access method, PostgreSQL creates a B-tree index.

Example:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

This is equivalent to:

```sql
CREATE INDEX idx_users_email
ON users USING BTREE (email);
```

B-tree indexes are suitable for many common relational database operations:

* Equality comparisons.
* Range comparisons.
* Sorting.
* Minimum and maximum value retrieval.
* Ordered pagination.
* Unique constraints.

### 🖆 Why Is It Called B-tree?

B-tree is a balanced multi-way search tree.

Unlike a simple binary search tree, a B-tree node can contain multiple keys and references to multiple child pages.

This reduces the height of the tree and makes it suitable for storage systems that read and write data in pages.

PostgreSQL implements its B-tree index access method using a page-oriented balanced tree structure.

# 🗁 B-tree Internal Structure

### 🖆 Root Page

The root page is the starting point for searching an index.

It contains key values and references to lower-level pages.

### 🖆 Internal Pages

Internal pages organize the search space and direct lookups toward the appropriate leaf page.

They contain separator keys and references to child pages.

### 🖆 Leaf Pages

Leaf pages contain index entries representing indexed values and corresponding table tuple identifiers.

B-tree leaf pages are linked to neighboring leaf pages, allowing efficient ordered traversal.

### 🖆 Simplified B-tree Diagram

Consider an index containing these values:

```text
10, 20, 30, 40, 50, 60, 70, 80, 90
```

A simplified conceptual structure:

```text
                  [40 | 70]
                 /    |    \
                /     |     \
        [10 | 20 | 30] [50 | 60] [80 | 90]
```

This diagram illustrates how a search can navigate through key ranges.

It is not a literal representation of PostgreSQL's on-disk page layout.

### 🖆 Balanced Tree Property

A balanced tree maintains a controlled height.

This prevents the search structure from becoming a long chain of nodes.

For a large index, PostgreSQL can locate an entry by navigating a relatively small number of index pages.

The tree can grow as new entries are inserted.

PostgreSQL manages page splits and structural changes while maintaining B-tree correctness.

# 🗁 How B-tree Search Works

### 🖆 Equality Search

Suppose an index contains user IDs.

```sql
CREATE INDEX idx_users_id
ON users (id);
```

Query:

```sql
SELECT *
FROM users
WHERE id = 500;
```

A simplified search process:

```text
             Search for 500
                    |
                    v
                Root Page
                    |
                    v
              Internal Page
                    |
                    v
                Leaf Page
                    |
                    v
             Matching Entry
                    |
                    v
              Table Tuple
```

The index directs PostgreSQL toward the relevant entry instead of examining every indexed value.

### 🖆 Range Search

B-tree indexes support range conditions.

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500;
```

Equivalent range conditions can be written as:

```sql
SELECT *
FROM products
WHERE price >= 100
  AND price <= 500;
```

PostgreSQL can locate the starting position and traverse the relevant index entries.

### 🖆 Greater-Than and Less-Than Comparisons

B-tree supports ordered comparisons such as:

```sql
SELECT *
FROM products
WHERE price > 1000;
```

```sql
SELECT *
FROM products
WHERE price < 100;
```

These conditions can use a suitable B-tree index.

### 🖆 Minimum and Maximum Values

B-tree indexes can support queries that retrieve the smallest or largest values.

```sql
SELECT MIN(price)
FROM products;
```

```sql
SELECT MAX(price)
FROM products;
```

The planner may use an index when doing so is cheaper than scanning the table.

# 🗁 B-tree Index and SQL Operators

### 🖆 Equality Operator

```sql
SELECT *
FROM employees
WHERE department_id = 10;
```

Potential index:

```sql
CREATE INDEX idx_employees_department_id
ON employees (department_id);
```

### 🖆 Inequality Operators

```sql
SELECT *
FROM products
WHERE price <> 100;
```

B-tree supports inequality operators, although a condition matching most rows may make an index scan unattractive.

### 🖆 Range Operators

```sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2027-01-01 00:00:00+00';
```

A B-tree index on `created_at` can support this range query.

### 🖆 IN Operator

```sql
SELECT *
FROM employees
WHERE department_id IN (10, 20, 30);
```

A B-tree index may support lookups for the listed values.

### 🖆 LIKE Prefix Searches

B-tree indexes can support certain anchored prefix searches.

Example:

```sql
SELECT *
FROM users
WHERE name LIKE 'Alex%';
```

Whether the index is usable depends on collation and operator-class compatibility.

For some non-`C` collations, a pattern operator class may be needed:

```sql
CREATE INDEX idx_users_name_pattern
ON users (name text_pattern_ops);
```

This can support suitable prefix pattern comparisons.

A leading wildcard generally prevents an ordinary B-tree index from efficiently locating the beginning of the search:

```sql
SELECT *
FROM users
WHERE name LIKE '%Alex';
```

For arbitrary substring or linguistic text searches, consider other search techniques such as trigram or full-text indexes.

# 🗁 Creating B-tree Indexes

### 🖆 Basic B-tree Index

Create a sample table:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    category VARCHAR(100),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Create an index:

```sql
CREATE INDEX idx_products_price
ON products USING BTREE (price);
```

This index can support queries that search or sort by `price`.

### 🖆 Index on Multiple Columns

A B-tree index can contain multiple columns.

```sql
CREATE INDEX idx_products_category_price
ON products USING BTREE (
    category,
    price
);
```

This index can support queries that filter by `category` and then search or order by `price`.

The order of indexed columns matters. Composite index behavior is covered in detail in the composite-index document.

### 🖆 Unique B-tree Index

A unique B-tree index enforces uniqueness.

```sql
CREATE UNIQUE INDEX uq_products_sku
ON products (sku);
```

This prevents duplicate non-NULL SKU values under PostgreSQL's default unique-index NULL semantics.

For business-level uniqueness requirements, a table-level `UNIQUE` constraint is often preferable:

```sql
ALTER TABLE products
ADD CONSTRAINT uq_products_sku
UNIQUE (sku);
```

### 🖆 Descending B-tree Index

Create an index with descending ordering:

```sql
CREATE INDEX idx_products_price_desc
ON products (price DESC);
```

This can support queries such as:

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 10;
```

PostgreSQL can also scan a normal ascending B-tree index backward.

Therefore, a separate descending index is not automatically necessary for every descending sort.

# 🗁 Ascending and Descending Index Ordering

### 🖆 ASC Ordering

Ascending order arranges values from smallest to largest.

```sql
CREATE INDEX idx_products_price_asc
ON products (price ASC);
```

Example:

```sql
SELECT *
FROM products
ORDER BY price ASC;
```

### 🖆 DESC Ordering

Descending order arranges values from largest to smallest.

```sql
CREATE INDEX idx_products_price_desc
ON products (price DESC);
```

Example:

```sql
SELECT *
FROM products
ORDER BY price DESC;
```

### 🖆 Backward Index Scans

A B-tree index can generally be scanned in either direction.

An ascending index can support a descending query through a backward scan.

For example:

```sql
CREATE INDEX idx_orders_created_at
ON orders (created_at ASC);
```

Query:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC;
```

PostgreSQL may scan the index backward.

### 🖆 NULL Ordering

PostgreSQL supports explicit NULL ordering.

```sql
SELECT *
FROM products
ORDER BY price ASC NULLS LAST;
```

An ascending B-tree index defaults to `NULLS LAST`, while a descending B-tree index defaults to `NULLS FIRST`.

When a query requires a particular NULL ordering, the index ordering must be compatible with that requirement for it to provide the requested order directly.

Example:

```sql
CREATE INDEX idx_products_price_order
ON products (price ASC NULLS LAST);
```

# 🗁 B-tree Index and Query Performance

### 🖆 Selective Queries

B-tree indexes are often effective when a query retrieves a relatively small subset of rows.

```sql
SELECT *
FROM employees
WHERE email = 'alex@example.com';
```

An index on `email` may allow PostgreSQL to locate the matching row efficiently.

### 🖆 Queries Returning Many Rows

Consider:

```sql
SELECT *
FROM employees
WHERE department = 'Engineering';
```

If most employees belong to Engineering, a sequential scan may be cheaper.

An index existing on `department` does not guarantee its use.

### 🖆 Sorting and LIMIT

B-tree indexes are especially useful for queries that retrieve a small number of ordered rows.

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

A suitable composite index could be:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (
    customer_id,
    created_at DESC
);
```

This is a candidate index for the query pattern. Its effectiveness should be verified with an execution plan.

### 🖆 Index Scan vs Sequential Scan

Inspect a query plan:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM products
WHERE price = 500;
```

Possible index-based plan:

```text
Index Scan using idx_products_price on products
  Index Cond: (price = 500)
```

Possible sequential plan:

```text
Seq Scan on products
  Filter: (price = 500)
```

The actual plan depends on table size, statistics, data distribution, and estimated costs.

# 🗁 Inspecting B-tree Indexes

### 🖆 List Index Definitions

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

### 🖆 Identify B-tree Indexes

PostgreSQL stores index access-method information in system catalogs.

```sql
SELECT
    index_class.relname AS index_name,
    table_class.relname AS table_name,
    access_method.amname AS index_type
FROM pg_class AS index_class
JOIN pg_index AS index_info
    ON index_info.indexrelid = index_class.oid
JOIN pg_class AS table_class
    ON table_class.oid = index_info.indrelid
JOIN pg_am AS access_method
    ON access_method.oid = index_class.relam
WHERE index_class.relkind = 'i'
  AND access_method.amname = 'btree'
ORDER BY table_class.relname, index_class.relname;
```

### 🖆 Inspect Index Size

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

### 🖆 Inspect Index Usage

```sql
SELECT
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;
```

These statistics are useful for monitoring, but low usage alone does not establish that an index is safe to remove.

# 🗁 B-tree Index Maintenance

### 🖆 Create an Index Concurrently

For production tables, concurrent index creation can reduce the impact on ordinary writes.

```sql
CREATE INDEX CONCURRENTLY idx_products_category
ON products (category);
```

This operation cannot run inside a transaction block.

It performs additional work and can take longer than a standard index build.

### 🖆 Rebuild a B-tree Index

PostgreSQL provides `REINDEX` to rebuild indexes.

```sql
REINDEX INDEX idx_products_price;
```

For a production environment, concurrent rebuilding may be appropriate:

```sql
REINDEX INDEX CONCURRENTLY idx_products_price;
```

Concurrent reindexing has additional operational requirements and cannot run inside a transaction block.

### 🖆 Remove an Index

```sql
DROP INDEX idx_products_price;
```

For a production system:

```sql
DROP INDEX CONCURRENTLY idx_products_price;
```

Concurrent removal cannot run inside a transaction block.

### 🖆 When Should You Rebuild an Index?

Consider investigating an index when:

* Index bloat is suspected.
* An index has become unusually large.
* Maintenance or monitoring indicates structural concerns.
* A performance investigation identifies index-related problems.

Do not rebuild indexes routinely without a measurable reason. PostgreSQL manages ordinary B-tree structural maintenance automatically.

# 🗁 B-tree Advantages and Limitations

### 🖆 Advantages

* Supports equality searches.
* Supports range searches.
* Supports ordered retrieval.
* Supports many sorting operations.
* Works with unique constraints.
* Supports composite indexes.
* Supports minimum and maximum value queries.
* Suitable for a wide variety of relational workloads.
* Provides a well-established general-purpose indexing method.

### 🖆 Limitations

* Requires additional disk storage.
* Adds maintenance work to writes.
* May not help queries that retrieve most table rows.
* Does not efficiently support arbitrary substring matching.
* Does not provide specialized inverted indexing for arrays or JSONB.
* Index effectiveness depends on query structure and data distribution.

### 🖆 When to Choose Another Index Type

| Requirement | Potential Index Type |
| --- | --- |
| Equality and range searches | B-tree |
| Equality-only searches | Hash |
| JSONB containment | GIN |
| Array element searches | GIN |
| Full-text search | GIN or GiST |
| Spatial and range operations | GiST |
| Large physically correlated tables | BRIN |
| Arbitrary substring matching | GIN with trigram operator class |

The appropriate choice depends on supported operators, data types, and measured workload performance.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a B-tree Index

Create a table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample data:

```sql
INSERT INTO orders (
    customer_id,
    status,
    total,
    created_at
)
SELECT
    number % 1000,
    CASE
        WHEN number % 3 = 0 THEN 'pending'
        WHEN number % 3 = 1 THEN 'completed'
        ELSE 'cancelled'
    END,
    (number % 100000) / 100.0,
    CURRENT_TIMESTAMP - (number || ' minutes')::INTERVAL
FROM generate_series(1, 100000) AS number;
```

Complete these tasks:

* Create a B-tree index on `customer_id`.
* Create a B-tree index on `total`.
* Query orders by customer ID.
* Query orders using a price range.
* Query orders sorted by creation date.
* Inspect execution plans using `EXPLAIN (ANALYZE, BUFFERS)`.
* Compare index scans and sequential scans.
* Inspect index sizes and usage statistics.

### 🖆 Exercise: Understand Index Ordering

Create an index:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (
    customer_id ASC,
    created_at DESC
);
```

Test:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 10;
```

Then investigate how PostgreSQL handles:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY created_at ASC
LIMIT 10;
```

Compare the execution plans and identify whether the index can provide the requested ordering.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a B-tree index?**

* A balanced tree-based index structure.
* A document database.
* A database transaction.
* A table partitioning method.

**Which index type is PostgreSQL's default?**

* Hash.
* GIN.
* B-tree.
* BRIN.

**Which operations can a B-tree index support?**

* Equality searches only.
* Range searches only.
* Equality, range, and ordered retrieval.
* Full-text searches only.

**Does PostgreSQL always use a B-tree index when one exists?**

* Yes.
* No, the planner evaluates estimated execution costs.
* Only for large tables.
* Only for primary keys.

**Can PostgreSQL scan a B-tree index backward?**

* Yes.
* No.
* Only for unique indexes.
* Only for composite indexes.

### 🖆 Answers

* A balanced tree-based index structure.
* B-tree.
* Equality, range, and ordered retrieval.
* No, the planner evaluates estimated execution costs.
* Yes.

# 🗁 Key Takeaways

* B-tree is PostgreSQL's default index access method.
* B-tree organizes indexed values in a balanced, ordered structure.
* It supports equality, range, and ordered retrieval.
* It is suitable for many filtering, sorting, and pagination workloads.
* PostgreSQL can scan B-tree indexes in either direction.
* Composite B-tree indexes support multi-column query patterns.
* The query planner decides whether an index is more efficient than a sequential scan.
* Indexes introduce storage and write-maintenance overhead.
* Execution plans and real workload measurements should guide index design.

# 🗁 Further Reading

* PostgreSQL Documentation — B-tree Indexes: <https://www.postgresql.org/docs/current/btree.html>
* PostgreSQL Documentation — Index Types: <https://www.postgresql.org/docs/current/indexes-types.html>
* PostgreSQL Documentation — Indexes and ORDER BY: <https://www.postgresql.org/docs/current/indexes-ordering.html>
* PostgreSQL Documentation — CREATE INDEX: <https://www.postgresql.org/docs/current/sql-createindex.html>
* PostgreSQL Documentation — REINDEX: <https://www.postgresql.org/docs/current/sql-reindex.html>
