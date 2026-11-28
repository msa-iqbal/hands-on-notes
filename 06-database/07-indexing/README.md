# Indexing

Database indexing is a technique used to improve the speed of data retrieval by creating an additional data structure that helps the database locate records efficiently.

Without an appropriate index, a database may need to examine many or all rows in a table to find matching records.

With an appropriate index, the database can often locate matching records without scanning the entire table.

Indexes are essential for building high-performance database applications, especially when tables contain large amounts of data and queries repeatedly filter, join, sort, or search records.

However, indexes also introduce storage overhead and additional work during data modifications.

Database indexing is therefore a process of balancing query performance, storage usage, and write efficiency.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Index Basics|What indexes are, how they work, index structures, benefits, and trade-offs|
|02|B-Tree|B-Tree indexes, ordering, range queries, equality searches, and common use cases|
|03|Hash Index|Hash indexes, equality lookups, limitations, and practical use cases|
|04|Composite Index|Multi-column indexes, column order, prefix matching, and query patterns|
|05|Covering Index|Covering indexes, index-only scans, included columns, and reducing table access|
|06|Partial Index|Partial indexes, conditional indexing, predicates, and targeted optimization|
|07|Full-Text Index|Full-text indexing, text search, tokenization, and search-oriented queries|
|08|Index Selectivity|Selectivity, cardinality, filtering effectiveness, and choosing useful indexes|
|09|Index Maintenance|Index size, fragmentation, rebuilding, monitoring, and maintenance strategies|
|10|Index Performance|Query performance, index usage, execution plans, benchmarking, and optimization|

# 🗁 Structure

The notes progress from **index fundamentals → common index structures → composite and specialized indexes → index selectivity and maintenance → index performance optimization**.

The early topics explain how indexes work and when different index types are useful, while later topics focus on designing effective indexes, maintaining them, and evaluating their impact on query performance.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 Database Indexing

### 🖆 Learning Objectives

By the end of this section, you will understand:

* What database indexes are and how they work.
* Why database indexes improve query performance.
* How PostgreSQL uses different index structures.
* How to create, inspect, and maintain indexes.
* How to design single-column and composite indexes.
* How to use unique, partial, and covering indexes.
* How index selectivity affects query planning.
* How to analyze index performance.
* How to avoid unnecessary or ineffective indexes.

# 🗁 Understanding Database Indexes

### 🖆 What Is an Index?

An index is an additional data structure that stores indexed values and information that allows the database to locate corresponding table rows.

Consider a table containing one million users.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Suppose the application frequently searches for a user by email:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Without an index on `email`, PostgreSQL may perform a sequential scan, examining the table's rows to find the matching record.

Create an index:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

PostgreSQL can now consider using the index to locate the matching row more efficiently.

### 🖆 How an Index Works

Think of an index as the index section of a textbook.

Without a textbook index, finding a particular topic may require reading many pages.

With an index, you can locate the topic and jump directly to the relevant page.

A database index performs a similar function:

```text
Database Query
      │
      ▼
Query Planner
      │
      ▼
Select Access Method
      │
      ▼
Search Index
      │
      ▼
Locate Matching Rows
      │
      ▼
Read Required Data
```

The actual execution plan depends on the query, table size, statistics, available indexes, and estimated costs.

### 🖆 Index Entries

An index generally contains:

* Indexed column values or expressions.
* References to corresponding table rows.
* Internal structural information used by the access method.

The exact structure depends on the index type.

For example, PostgreSQL's B-tree indexes organize entries in a balanced tree structure.

# 🗁 Why Database Indexing Matters

### 🖆 Faster Data Retrieval

Indexes can reduce the number of table pages that need to be examined.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id = 25;
```

An index on `customer_id` can help PostgreSQL locate the relevant orders without scanning the entire table.

### 🖆 Faster Joins

Indexes on foreign-key columns can improve join performance.

```sql
SELECT
    customers.name,
    orders.id,
    orders.total
FROM customers
JOIN orders
    ON orders.customer_id = customers.id
WHERE customers.id = 25;
```

An index on `orders.customer_id` may help PostgreSQL find matching orders efficiently.

PostgreSQL automatically creates indexes for primary-key and unique constraints, but it does not automatically create indexes on referencing foreign-key columns.

### 🖆 Faster Sorting

An index can sometimes provide rows in the required order.

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20;
```

An appropriate index may allow PostgreSQL to retrieve the first matching rows without sorting the entire result set.

```sql
CREATE INDEX idx_orders_created_at
ON orders (created_at DESC);
```

### 🖆 Enforcing Uniqueness

Unique indexes prevent duplicate indexed values.

```sql
CREATE UNIQUE INDEX uq_users_email
ON users (email);
```

A unique constraint is generally preferable when uniqueness is a business rule because it clearly communicates the database constraint.

PostgreSQL automatically creates a unique B-tree index to enforce a primary-key or unique constraint.

### 🖆 Supporting Specialized Searches

Different index types support different query patterns.

Examples include:

* B-tree for equality, range, and ordered retrieval.
* Hash for equality comparisons.
* GIN for arrays, JSONB, and full-text search.
* GiST for geometric, range, and other operator-class-supported searches.
* BRIN for efficiently indexing certain naturally correlated large datasets.

Choosing an index type requires understanding the query operators and data distribution.

# 🗁 Types of Database Indexes

### 🖆 B-tree Index

B-tree is PostgreSQL's default index type.

It supports:

* Equality comparisons.
* Range comparisons.
* Ordered retrieval.
* Sorting.
* Prefix matching with compatible operator classes and collations.

Example:

```sql
CREATE INDEX idx_products_price
ON products (price);
```

Typical query:

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500
ORDER BY price;
```

B-tree is a strong default for many relational database workloads.

### 🖆 Hash Index

Hash indexes are designed for equality comparisons.

Example:

```sql
CREATE INDEX idx_users_email_hash
ON users USING HASH (email);
```

Typical query:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Hash indexes do not support range searches or ordered retrieval.

B-tree is usually the more versatile choice unless a hash index provides a measured benefit.

### 🖆 GIN Index

GIN stands for Generalized Inverted Index.

It is useful when one indexed row contains multiple searchable components.

Common use cases include:

* PostgreSQL arrays.
* JSONB containment.
* Full-text search.

Example:

```sql
CREATE INDEX idx_products_attributes
ON products
USING GIN (attributes);
```

Query:

```sql
SELECT *
FROM products
WHERE attributes @> '{"color": "black"}';
```

### 🖆 GiST Index

GiST stands for Generalized Search Tree.

It is a flexible index framework used by operator classes for different data types.

Common use cases include:

* Geometric data.
* Spatial searches.
* Range overlap queries.
* Similarity-related operations supported by suitable extensions or operator classes.

Example:

```sql
CREATE INDEX idx_bookings_period
ON bookings
USING GIST (booking_period);
```

A range query can use this index when the selected operator class supports the relevant operation.

### 🖆 BRIN Index

BRIN stands for Block Range Index.

It stores summaries of values across ranges of table blocks rather than maintaining an individual index entry for every row.

It can be efficient for very large tables where indexed values correlate with physical row order.

Example:

```sql
CREATE INDEX idx_events_created_at_brin
ON events
USING BRIN (created_at);
```

BRIN is particularly useful for append-heavy event or time-series tables when physical data ordering correlates with the indexed timestamp.

# 🗁 Indexing vs Table Scanning

### 🖆 Sequential Scan

A sequential scan reads table pages and checks rows against the query condition.

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

A simplified plan might look like:

```text
Seq Scan on users
  Filter: (email = 'alex@example.com')
```

A sequential scan is not inherently bad.

For small tables or queries that retrieve a large percentage of rows, reading the table sequentially can be cheaper than using an index.

### 🖆 Index Scan

An index scan uses an index to locate matching entries and then retrieves the corresponding table rows.

A simplified plan:

```text
Index Scan using idx_users_email on users
  Index Cond: (email = 'alex@example.com')
```

This can be efficient when relatively few rows match.

### 🖆 Index-Only Scan

An index-only scan can return the required values from the index without fetching the corresponding heap tuple for every result.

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

PostgreSQL may choose an index-only scan if the index contains the required values and visibility information allows it.

An index-only scan does not guarantee that every heap access is avoided. PostgreSQL's visibility map determines whether heap visibility checks are necessary.

### 🖆 Bitmap Index Scan

PostgreSQL can combine index results through bitmap operations.

A simplified plan:

```text
Bitmap Heap Scan on users
  Recheck Cond: (...)
  -> Bitmap Index Scan on idx_users_email
```

Bitmap scans can be useful when a query matches multiple rows or combines conditions from multiple indexes.

# 🗁 Creating and Managing Indexes

### 🖆 Basic Index Creation

```sql
CREATE INDEX idx_users_name
ON users (name);
```

General syntax:

```sql
CREATE INDEX index_name
ON table_name (column_name);
```

### 🖆 Creating a Unique Index

```sql
CREATE UNIQUE INDEX uq_users_email
ON users (email);
```

This prevents duplicate non-NULL email values under the default PostgreSQL unique-index NULL semantics.

### 🖆 Creating a Composite Index

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at DESC);
```

This index contains multiple indexed columns.

It can support queries filtering by `customer_id` and retrieving matching orders by creation time.

### 🖆 Creating a Partial Index

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

This index contains entries only for rows satisfying the predicate.

It can be useful when a relatively small subset of records is queried frequently.

### 🖆 Creating an Expression Index

```sql
CREATE INDEX idx_users_lower_email
ON users (LOWER(email));
```

Query:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'alex@example.com';
```

The query expression must match an indexable expression for PostgreSQL to use the index.

### 🖆 Including Additional Columns

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id)
INCLUDE (total, created_at);
```

Included columns are stored in the index payload rather than participating in its search ordering.

They can support index-only scans without increasing the number of key columns used for index navigation.

# 🗁 Index Maintenance

### 🖆 Listing Indexes

Use `psql`:

```text
\di
```

Inspect indexes for a particular table:

```text
\d users
```

### 🖆 Inspecting Index Definitions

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

### 🖆 Removing an Index

```sql
DROP INDEX idx_users_name;
```

When removing an index from a production table, consider concurrent removal:

```sql
DROP INDEX CONCURRENTLY idx_users_name;
```

`DROP INDEX CONCURRENTLY` cannot run inside a transaction block.

### 🖆 Creating Indexes Concurrently

For production tables, creating an index without blocking ordinary writes for the full build can be important.

```sql
CREATE INDEX CONCURRENTLY idx_users_created_at
ON users (created_at);
```

Concurrent index creation has additional operational behavior and cannot run inside a transaction block.

It can take longer and requires additional work compared with ordinary index creation.

If a concurrent index build fails, inspect the resulting index state before retrying.

### 🖆 Checking Index Usage

PostgreSQL exposes index statistics through `pg_stat_user_indexes`.

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

These statistics help identify frequently used indexes and indexes that may not be receiving scans.

However, low scan counts alone do not prove that an index is unnecessary. Unique indexes, constraint-supporting indexes, and indexes used infrequently for critical queries may still be essential.

# 🗁 Indexing Trade-Offs

### 🖆 Advantages

* Faster selective data retrieval.
* More efficient joins.
* Faster ordering and pagination in suitable queries.
* Efficient range searches.
* Support for uniqueness enforcement.
* Specialized search capabilities.
* Potentially fewer table-page reads.

### 🖆 Disadvantages

* Additional storage consumption.
* Additional work during inserts.
* Additional work during updates to indexed values.
* Additional work during deletes.
* Index maintenance overhead.
* More complex schema management.
* Potentially slower bulk data loading.

### 🖆 Write Amplification

When a row is inserted or modified, PostgreSQL may need to update several indexes.

For example, a table with eight indexes can require substantially more index maintenance during writes than a table with only one or two appropriate indexes.

The actual cost depends on index types, changed columns, row visibility, and workload characteristics.

An index should exist because it serves a useful query or integrity requirement, not simply because a column might be searched someday.

# 🗁 Practical Indexing Workflow

### 🖆 Step: Identify Important Queries

Start with actual application queries.

Example:

```sql
SELECT *
FROM orders
WHERE tenant_id = 10
  AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Identify:

* Filter conditions.
* Join conditions.
* Sorting requirements.
* Pagination behavior.
* Expected result size.
* Query frequency.

### 🖆 Step: Design Candidate Indexes

A possible index:

```sql
CREATE INDEX idx_orders_tenant_status_created
ON orders (
    tenant_id,
    status,
    created_at DESC
);
```

This index aligns with the equality filters followed by the ordering column.

It is a candidate, not an automatic guarantee of improved performance.

### 🖆 Step: Inspect the Execution Plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE tenant_id = 10
  AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Inspect:

* Actual execution time.
* Estimated and actual row counts.
* Scan methods.
* Buffer hits and reads.
* Sort operations.
* Rows removed by filters.

`EXPLAIN ANALYZE` executes the query, so use appropriate care with expensive statements and statements that modify data.

### 🖆 Step: Compare Performance

Measure before and after creating the index.

Consider:

* Query latency.
* Shared buffer activity.
* Disk reads.
* Write throughput.
* Index storage.
* Overall workload impact.

### 🖆 Step: Monitor and Refine

Observe production behavior and remove genuinely unnecessary indexes only after evaluating their purpose and usage.

# 🗁 Common Indexing Mistakes

### 🖆 Indexing Every Column

**Problem:** Too many indexes increase storage and write costs.

**Solution:** Index columns according to actual query patterns and integrity requirements.

### 🖆 Ignoring Composite Index Order

**Problem:** A composite index does not efficiently support every possible combination of its columns.

**Solution:** Understand the leftmost-prefix behavior of B-tree indexes.

### 🖆 Duplicating Indexes

**Problem:** Multiple indexes provide overlapping functionality without meaningful benefits.

**Solution:** Inspect existing indexes before creating new ones.

### 🖆 Ignoring Query Plans

**Problem:** Developers assume an index must be used because it exists.

**Solution:** Inspect actual execution plans and query statistics.

### 🖆 Ignoring Write Performance

**Problem:** Query improvements come at the cost of expensive writes.

**Solution:** Evaluate the complete workload rather than isolated read queries.

### 🖆 Using the Wrong Index Type

**Problem:** An index does not support the required query operators effectively.

**Solution:** Select an index type based on data types, operators, and access patterns.

# 🗁 Best Practices

* Start with actual query patterns and workload measurements.
* Understand the default B-tree access method.
* Choose index types according to query operators.
* Use composite indexes for common multi-column access patterns.
* Consider partial indexes for frequently queried subsets.
* Use expression indexes when queries repeatedly filter on expressions.
* Consider included columns for index-only scan opportunities.
* Use `EXPLAIN (ANALYZE, BUFFERS)` to evaluate query behavior.
* Account for index storage and write amplification.
* Monitor index usage and database statistics.
* Avoid duplicate and redundant indexes.
* Use concurrent index operations when production availability requires them.
* Reassess indexes as data volume and application workloads change.

# 🗁 Section Roadmap

The following documents explore indexing in detail.

| File                      | Topic             | Main Focus                                     |
| ------------------------- | ----------------- | ---------------------------------------------- |
| `01-index-basics.md`      | Index Basics      | Index fundamentals and access methods          |
| `02-btree.md`             | B-tree Index      | PostgreSQL's default index structure           |
| `03-hash-index.md`        | Hash Index        | Equality-based indexing                        |
| `04-composite-index.md`   | Composite Index   | Multi-column indexing                          |
| `05-covering-index.md`    | Covering Index    | Included columns and index-only scans          |
| `06-partial-index.md`     | Partial Index     | Indexing selected rows                         |
| `07-full-text-index.md`   | Full-Text Index   | Text search and GIN indexes                    |
| `08-index-selectivity.md` | Index Selectivity | Cardinality, statistics, and planner decisions |
| `09-index-maintenance.md` | Index Maintenance | Inspection, rebuilding, and monitoring         |
| `10-index-performance.md` | Index Performance | Query analysis and optimization                |

# 🗁 Key Takeaways

* An index is an additional data structure that helps the database locate records efficiently.
* Indexes can improve filtering, joins, sorting, and uniqueness enforcement.
* PostgreSQL supports multiple index access methods for different workloads.
* B-tree is the default and most versatile index type.
* Composite, partial, expression, and covering indexes address specific query patterns.
* Indexes introduce storage and write-maintenance overhead.
* PostgreSQL's query planner determines whether an index is beneficial for a query.
* Execution plans and workload measurements should guide indexing decisions.
* Effective indexing is about selecting the right indexes, not maximizing their number.

# 🗁 Further Reading

* PostgreSQL Documentation — Indexes: [https://www.postgresql.org/docs/current/indexes.html](https://www.postgresql.org/docs/current/indexes.html)
* PostgreSQL Documentation — Index Types: [https://www.postgresql.org/docs/current/indexes-types.html](https://www.postgresql.org/docs/current/indexes-types.html)
* PostgreSQL Documentation — Index Definition: [https://www.postgresql.org/docs/current/sql-createindex.html](https://www.postgresql.org/docs/current/sql-createindex.html)
* PostgreSQL Documentation — Examining Index Usage: [https://www.postgresql.org/docs/current/monitoring-stats.html](https://www.postgresql.org/docs/current/monitoring-stats.html)
* PostgreSQL Documentation — EXPLAIN: [https://www.postgresql.org/docs/current/sql-explain.html](https://www.postgresql.org/docs/current/sql-explain.html)

# 🗁 Database Indexing

### 🖆 Learning Objectives

By the end of this section, you will understand:

* What database indexes are and how they work.
* Why database indexes improve query performance.
* How PostgreSQL uses different index structures.
* How to create, inspect, and maintain indexes.
* How to design single-column and composite indexes.
* How to use unique, partial, and covering indexes.
* How index selectivity affects query planning.
* How to analyze index performance.
* How to avoid unnecessary or ineffective indexes.

# 🗁 Understanding Database Indexes

### 🖆 What Is an Index?

An index is an additional data structure that stores indexed values and information that allows the database to locate corresponding table rows.

Consider a table containing one million users.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Suppose the application frequently searches for a user by email:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Without an index on `email`, PostgreSQL may perform a sequential scan, examining the table's rows to find the matching record.

Create an index:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

PostgreSQL can now consider using the index to locate the matching row more efficiently.

### 🖆 How an Index Works

Think of an index as the index section of a textbook.

Without a textbook index, finding a particular topic may require reading many pages.

With an index, you can locate the topic and jump directly to the relevant page.

A database index performs a similar function:

```text
Database Query
      │
      ▼
Query Planner
      │
      ▼
Select Access Method
      │
      ▼
Search Index
      │
      ▼
Locate Matching Rows
      │
      ▼
Read Required Data
```

The actual execution plan depends on the query, table size, statistics, available indexes, and estimated costs.

### 🖆 Index Entries

An index generally contains:

* Indexed column values or expressions.
* References to corresponding table rows.
* Internal structural information used by the access method.

The exact structure depends on the index type.

For example, PostgreSQL's B-tree indexes organize entries in a balanced tree structure.

# 🗁 Why Database Indexing Matters

### 🖆 Faster Data Retrieval

Indexes can reduce the number of table pages that need to be examined.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id = 25;
```

An index on `customer_id` can help PostgreSQL locate the relevant orders without scanning the entire table.

### 🖆 Faster Joins

Indexes on foreign-key columns can improve join performance.

```sql
SELECT
    customers.name,
    orders.id,
    orders.total
FROM customers
JOIN orders
    ON orders.customer_id = customers.id
WHERE customers.id = 25;
```

An index on `orders.customer_id` may help PostgreSQL find matching orders efficiently.

PostgreSQL automatically creates indexes for primary-key and unique constraints, but it does not automatically create indexes on referencing foreign-key columns.

### 🖆 Faster Sorting

An index can sometimes provide rows in the required order.

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20;
```

An appropriate index may allow PostgreSQL to retrieve the first matching rows without sorting the entire result set.

```sql
CREATE INDEX idx_orders_created_at
ON orders (created_at DESC);
```

### 🖆 Enforcing Uniqueness

Unique indexes prevent duplicate indexed values.

```sql
CREATE UNIQUE INDEX uq_users_email
ON users (email);
```

A unique constraint is generally preferable when uniqueness is a business rule because it clearly communicates the database constraint.

PostgreSQL automatically creates a unique B-tree index to enforce a primary-key or unique constraint.

### 🖆 Supporting Specialized Searches

Different index types support different query patterns.

Examples include:

* B-tree for equality, range, and ordered retrieval.
* Hash for equality comparisons.
* GIN for arrays, JSONB, and full-text search.
* GiST for geometric, range, and other operator-class-supported searches.
* BRIN for efficiently indexing certain naturally correlated large datasets.

Choosing an index type requires understanding the query operators and data distribution.

# 🗁 Types of Database Indexes

### 🖆 B-tree Index

B-tree is PostgreSQL's default index type.

It supports:

* Equality comparisons.
* Range comparisons.
* Ordered retrieval.
* Sorting.
* Prefix matching with compatible operator classes and collations.

Example:

```sql
CREATE INDEX idx_products_price
ON products (price);
```

Typical query:

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500
ORDER BY price;
```

B-tree is a strong default for many relational database workloads.

### 🖆 Hash Index

Hash indexes are designed for equality comparisons.

Example:

```sql
CREATE INDEX idx_users_email_hash
ON users USING HASH (email);
```

Typical query:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Hash indexes do not support range searches or ordered retrieval.

B-tree is usually the more versatile choice unless a hash index provides a measured benefit.

### 🖆 GIN Index

GIN stands for Generalized Inverted Index.

It is useful when one indexed row contains multiple searchable components.

Common use cases include:

* PostgreSQL arrays.
* JSONB containment.
* Full-text search.

Example:

```sql
CREATE INDEX idx_products_attributes
ON products
USING GIN (attributes);
```

Query:

```sql
SELECT *
FROM products
WHERE attributes @> '{"color": "black"}';
```

### 🖆 GiST Index

GiST stands for Generalized Search Tree.

It is a flexible index framework used by operator classes for different data types.

Common use cases include:

* Geometric data.
* Spatial searches.
* Range overlap queries.
* Similarity-related operations supported by suitable extensions or operator classes.

Example:

```sql
CREATE INDEX idx_bookings_period
ON bookings
USING GIST (booking_period);
```

A range query can use this index when the selected operator class supports the relevant operation.

### 🖆 BRIN Index

BRIN stands for Block Range Index.

It stores summaries of values across ranges of table blocks rather than maintaining an individual index entry for every row.

It can be efficient for very large tables where indexed values correlate with physical row order.

Example:

```sql
CREATE INDEX idx_events_created_at_brin
ON events
USING BRIN (created_at);
```

BRIN is particularly useful for append-heavy event or time-series tables when physical data ordering correlates with the indexed timestamp.

# 🗁 Indexing vs Table Scanning

### 🖆 Sequential Scan

A sequential scan reads table pages and checks rows against the query condition.

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

A simplified plan might look like:

```text
Seq Scan on users
  Filter: (email = 'alex@example.com')
```

A sequential scan is not inherently bad.

For small tables or queries that retrieve a large percentage of rows, reading the table sequentially can be cheaper than using an index.

### 🖆 Index Scan

An index scan uses an index to locate matching entries and then retrieves the corresponding table rows.

A simplified plan:

```text
Index Scan using idx_users_email on users
  Index Cond: (email = 'alex@example.com')
```

This can be efficient when relatively few rows match.

### 🖆 Index-Only Scan

An index-only scan can return the required values from the index without fetching the corresponding heap tuple for every result.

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

PostgreSQL may choose an index-only scan if the index contains the required values and visibility information allows it.

An index-only scan does not guarantee that every heap access is avoided. PostgreSQL's visibility map determines whether heap visibility checks are necessary.

### 🖆 Bitmap Index Scan

PostgreSQL can combine index results through bitmap operations.

A simplified plan:

```text
Bitmap Heap Scan on users
  Recheck Cond: (...)
  -> Bitmap Index Scan on idx_users_email
```

Bitmap scans can be useful when a query matches multiple rows or combines conditions from multiple indexes.

# 🗁 Creating and Managing Indexes

### 🖆 Basic Index Creation

```sql
CREATE INDEX idx_users_name
ON users (name);
```

General syntax:

```sql
CREATE INDEX index_name
ON table_name (column_name);
```

### 🖆 Creating a Unique Index

```sql
CREATE UNIQUE INDEX uq_users_email
ON users (email);
```

This prevents duplicate non-NULL email values under the default PostgreSQL unique-index NULL semantics.

### 🖆 Creating a Composite Index

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at DESC);
```

This index contains multiple indexed columns.

It can support queries filtering by `customer_id` and retrieving matching orders by creation time.

### 🖆 Creating a Partial Index

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

This index contains entries only for rows satisfying the predicate.

It can be useful when a relatively small subset of records is queried frequently.

### 🖆 Creating an Expression Index

```sql
CREATE INDEX idx_users_lower_email
ON users (LOWER(email));
```

Query:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'alex@example.com';
```

The query expression must match an indexable expression for PostgreSQL to use the index.

### 🖆 Including Additional Columns

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id)
INCLUDE (total, created_at);
```

Included columns are stored in the index payload rather than participating in its search ordering.

They can support index-only scans without increasing the number of key columns used for index navigation.

# 🗁 Index Maintenance

### 🖆 Listing Indexes

Use `psql`:

```text
\di
```

Inspect indexes for a particular table:

```text
\d users
```

### 🖆 Inspecting Index Definitions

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

### 🖆 Removing an Index

```sql
DROP INDEX idx_users_name;
```

When removing an index from a production table, consider concurrent removal:

```sql
DROP INDEX CONCURRENTLY idx_users_name;
```

`DROP INDEX CONCURRENTLY` cannot run inside a transaction block.

### 🖆 Creating Indexes Concurrently

For production tables, creating an index without blocking ordinary writes for the full build can be important.

```sql
CREATE INDEX CONCURRENTLY idx_users_created_at
ON users (created_at);
```

Concurrent index creation has additional operational behavior and cannot run inside a transaction block.

It can take longer and requires additional work compared with ordinary index creation.

If a concurrent index build fails, inspect the resulting index state before retrying.

### 🖆 Checking Index Usage

PostgreSQL exposes index statistics through `pg_stat_user_indexes`.

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

These statistics help identify frequently used indexes and indexes that may not be receiving scans.

However, low scan counts alone do not prove that an index is unnecessary. Unique indexes, constraint-supporting indexes, and indexes used infrequently for critical queries may still be essential.

# 🗁 Indexing Trade-Offs

### 🖆 Advantages

* Faster selective data retrieval.
* More efficient joins.
* Faster ordering and pagination in suitable queries.
* Efficient range searches.
* Support for uniqueness enforcement.
* Specialized search capabilities.
* Potentially fewer table-page reads.

### 🖆 Disadvantages

* Additional storage consumption.
* Additional work during inserts.
* Additional work during updates to indexed values.
* Additional work during deletes.
* Index maintenance overhead.
* More complex schema management.
* Potentially slower bulk data loading.

### 🖆 Write Amplification

When a row is inserted or modified, PostgreSQL may need to update several indexes.

For example, a table with eight indexes can require substantially more index maintenance during writes than a table with only one or two appropriate indexes.

The actual cost depends on index types, changed columns, row visibility, and workload characteristics.

An index should exist because it serves a useful query or integrity requirement, not simply because a column might be searched someday.

# 🗁 Practical Indexing Workflow

### 🖆 Step: Identify Important Queries

Start with actual application queries.

Example:

```sql
SELECT *
FROM orders
WHERE tenant_id = 10
  AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Identify:

* Filter conditions.
* Join conditions.
* Sorting requirements.
* Pagination behavior.
* Expected result size.
* Query frequency.

### 🖆 Step: Design Candidate Indexes

A possible index:

```sql
CREATE INDEX idx_orders_tenant_status_created
ON orders (
    tenant_id,
    status,
    created_at DESC
);
```

This index aligns with the equality filters followed by the ordering column.

It is a candidate, not an automatic guarantee of improved performance.

### 🖆 Step: Inspect the Execution Plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE tenant_id = 10
  AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Inspect:

* Actual execution time.
* Estimated and actual row counts.
* Scan methods.
* Buffer hits and reads.
* Sort operations.
* Rows removed by filters.

`EXPLAIN ANALYZE` executes the query, so use appropriate care with expensive statements and statements that modify data.

### 🖆 Step: Compare Performance

Measure before and after creating the index.

Consider:

* Query latency.
* Shared buffer activity.
* Disk reads.
* Write throughput.
* Index storage.
* Overall workload impact.

### 🖆 Step: Monitor and Refine

Observe production behavior and remove genuinely unnecessary indexes only after evaluating their purpose and usage.

# 🗁 Common Indexing Mistakes

### 🖆 Indexing Every Column

**Problem:** Too many indexes increase storage and write costs.

**Solution:** Index columns according to actual query patterns and integrity requirements.

### 🖆 Ignoring Composite Index Order

**Problem:** A composite index does not efficiently support every possible combination of its columns.

**Solution:** Understand the leftmost-prefix behavior of B-tree indexes.

### 🖆 Duplicating Indexes

**Problem:** Multiple indexes provide overlapping functionality without meaningful benefits.

**Solution:** Inspect existing indexes before creating new ones.

### 🖆 Ignoring Query Plans

**Problem:** Developers assume an index must be used because it exists.

**Solution:** Inspect actual execution plans and query statistics.

### 🖆 Ignoring Write Performance

**Problem:** Query improvements come at the cost of expensive writes.

**Solution:** Evaluate the complete workload rather than isolated read queries.

### 🖆 Using the Wrong Index Type

**Problem:** An index does not support the required query operators effectively.

**Solution:** Select an index type based on data types, operators, and access patterns.

# 🗁 Best Practices

* Start with actual query patterns and workload measurements.
* Understand the default B-tree access method.
* Choose index types according to query operators.
* Use composite indexes for common multi-column access patterns.
* Consider partial indexes for frequently queried subsets.
* Use expression indexes when queries repeatedly filter on expressions.
* Consider included columns for index-only scan opportunities.
* Use `EXPLAIN (ANALYZE, BUFFERS)` to evaluate query behavior.
* Account for index storage and write amplification.
* Monitor index usage and database statistics.
* Avoid duplicate and redundant indexes.
* Use concurrent index operations when production availability requires them.
* Reassess indexes as data volume and application workloads change.

# 🗁 Section Roadmap

The following documents explore indexing in detail.

| File                      | Topic             | Main Focus                                     |
| ------------------------- | ----------------- | ---------------------------------------------- |
| `01-index-basics.md`      | Index Basics      | Index fundamentals and access methods          |
| `02-btree.md`             | B-tree Index      | PostgreSQL's default index structure           |
| `03-hash-index.md`        | Hash Index        | Equality-based indexing                        |
| `04-composite-index.md`   | Composite Index   | Multi-column indexing                          |
| `05-covering-index.md`    | Covering Index    | Included columns and index-only scans          |
| `06-partial-index.md`     | Partial Index     | Indexing selected rows                         |
| `07-full-text-index.md`   | Full-Text Index   | Text search and GIN indexes                    |
| `08-index-selectivity.md` | Index Selectivity | Cardinality, statistics, and planner decisions |
| `09-index-maintenance.md` | Index Maintenance | Inspection, rebuilding, and monitoring         |
| `10-index-performance.md` | Index Performance | Query analysis and optimization                |

# 🗁 Key Takeaways

* An index is an additional data structure that helps the database locate records efficiently.
* Indexes can improve filtering, joins, sorting, and uniqueness enforcement.
* PostgreSQL supports multiple index access methods for different workloads.
* B-tree is the default and most versatile index type.
* Composite, partial, expression, and covering indexes address specific query patterns.
* Indexes introduce storage and write-maintenance overhead.
* PostgreSQL's query planner determines whether an index is beneficial for a query.
* Execution plans and workload measurements should guide indexing decisions.
* Effective indexing is about selecting the right indexes, not maximizing their number.

# 🗁 Further Reading

* PostgreSQL Documentation — Indexes: [https://www.postgresql.org/docs/current/indexes.html](https://www.postgresql.org/docs/current/indexes.html)
* PostgreSQL Documentation — Index Types: [https://www.postgresql.org/docs/current/indexes-types.html](https://www.postgresql.org/docs/current/indexes-types.html)
* PostgreSQL Documentation — Index Definition: [https://www.postgresql.org/docs/current/sql-createindex.html](https://www.postgresql.org/docs/current/sql-createindex.html)
* PostgreSQL Documentation — Examining Index Usage: [https://www.postgresql.org/docs/current/monitoring-stats.html](https://www.postgresql.org/docs/current/monitoring-stats.html)
* PostgreSQL Documentation — EXPLAIN: [https://www.postgresql.org/docs/current/sql-explain.html](https://www.postgresql.org/docs/current/sql-explain.html)
