# Composite Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What a composite index is and why it is useful.
* How multi-column B-tree indexes organize indexed values.
* How column order affects index usability.
* What the leftmost-prefix principle means.
* How composite indexes support filtering, sorting, and pagination.
* How equality and range conditions interact in composite indexes.
* How to choose an appropriate column order.
* How to inspect composite index usage through execution plans.
* How to avoid redundant and ineffective composite indexes.

# 🗁 Introduction to Composite Indexes

### 🖆 What Is a Composite Index?

A composite index is an index created on two or more columns of a table.

It allows a database to organize and search records using multiple indexed columns.

Consider an `orders` table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Suppose an application frequently executes:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed';
```

You could create two separate indexes:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);

CREATE INDEX idx_orders_status
ON orders (status);
```

Alternatively, you could create one composite index:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

The composite index stores entries ordered by `customer_id`, followed by `status` within each customer value.

It is particularly useful when queries frequently access combinations of columns.

### 🖆 Why Composite Indexes Matter

Applications often filter records using multiple conditions.

Examples:

* Orders belonging to a particular customer with a specific status.
* Employees belonging to a department with a particular job title.
* Transactions belonging to an account within a date range.
* Products belonging to a category and within a price range.
* Events belonging to a tenant and ordered by creation time.

A composite index can support these access patterns without requiring a separate index for every condition.

# 🗁 How Composite Indexes Work

### 🖆 Multiple Indexed Columns

Consider:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

The indexed values are conceptually ordered like this:

| customer_id | status |
| ---: | --- |
| 10 | cancelled |
| 10 | completed |
| 10 | pending |
| 20 | cancelled |
| 20 | completed |
| 20 | pending |
| 25 | cancelled |
| 25 | completed |
| 25 | pending |

This is a simplified illustration of the ordering.

The first column determines the primary ordering. The second column orders entries within matching first-column values.

### 🖆 Lexicographical Ordering

Composite B-tree indexes use lexicographical ordering.

For an index:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

The ordering follows:

1. Compare `customer_id`.
2. If customer IDs are equal, compare `status`.
3. Continue with additional indexed columns if present.

This ordering allows PostgreSQL to efficiently navigate groups of entries.

### 🖆 Composite Index Lookup

Consider:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed';
```

PostgreSQL can use both indexed columns to identify the matching index entries.

Conceptually:

```text
Composite Index
       |
       v
Find customer_id = 25
       |
       v
Search within customer 25
       |
       v
Find status = completed
       |
       v
Matching Index Entries
       |
       v
Retrieve Table Rows
```

# 🗁 The Leftmost-Prefix Principle

### 🖆 Understanding Column Order

One of the most important concepts in composite indexing is the leftmost-prefix principle.

Consider:

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (
    customer_id,
    status,
    created_at
);
```

This index is ordered by:

1. `customer_id`
2. `status`
3. `created_at`

PostgreSQL can efficiently use the leading portion of the index for many query patterns.

### 🖆 Queries Using the First Column

This query can use the index:

```sql
SELECT *
FROM orders
WHERE customer_id = 25;
```

The first indexed column is used.

### 🖆 Queries Using the First Two Columns

This query can use both leading columns:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed';
```

### 🖆 Queries Using All Three Columns

This query can use all three indexed columns:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed'
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00';
```

### 🖆 Query Using Only the Second Column

Consider:

```sql
SELECT *
FROM orders
WHERE status = 'completed';
```

The index does not provide the same efficient leading-key lookup because `customer_id` is not constrained.

PostgreSQL may still choose an index scan or another plan in certain circumstances, but a separate index beginning with `status` may be more appropriate for this query pattern.

### 🖆 Query Using Only the Third Column

Consider:

```sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00';
```

This query does not use the leading columns.

The composite index is generally not an efficient access path for this condition alone.

### 🖆 Leftmost-Prefix Summary

For an index on:

```sql
(customer_id, status, created_at)
```

| Query Conditions | Leading Index Columns |
| --- | --- |
| `customer_id` | Supported |
| `customer_id, status` | Supported |
| `customer_id, status, created_at` | Supported |
| `status` | No leading-column match |
| `created_at` | No leading-column match |
| `status, created_at` | No leading-column match |

This is a practical design guideline, not an absolute rule that PostgreSQL can never use a later column.

PostgreSQL may choose other strategies, including bitmap scans or skip scans in supported versions and suitable circumstances. Such plans do not eliminate the importance of choosing an appropriate leading-column order.

# 🗁 Choosing Column Order

### 🖆 Equality Conditions First

A common composite-index design pattern places columns used with equality conditions before a range condition.

Example query:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed'
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00';
```

Candidate index:

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (
    customer_id,
    status,
    created_at
);
```

The equality conditions narrow the search to a particular customer and status. The timestamp then provides a range within that portion of the index.

### 🖆 Range Conditions

A range condition commonly marks the point where later columns become less useful for narrowing the scanned index range.

Consider:

```sql
CREATE INDEX idx_orders_customer_created_status
ON orders (
    customer_id,
    created_at,
    status
);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
  AND status = 'completed';
```

PostgreSQL can use `customer_id` and the timestamp range to navigate the index.

The `status` condition may still be evaluated using index information or as a filter, but it generally does not narrow the contiguous index range in the same way as a leading equality condition.

### 🖆 Selectivity and Workload

Do not choose column order using selectivity alone.

Consider:

* Which columns appear in equality conditions?
* Which columns appear in range conditions?
* Which columns are used for sorting?
* Which query patterns are most frequent?
* How many rows are expected to match?
* Can one index support multiple important queries?
* What is the impact on write operations?

The best index order is the one that supports the actual workload effectively.

# 🗁 Creating Composite Indexes

### 🖆 Basic Composite Index

```sql
CREATE INDEX idx_employees_department_role
ON employees (
    department_id,
    role
);
```

This index supports suitable queries that filter by `department_id`, or by both `department_id` and `role`.

### 🖆 Three-Column Composite Index

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (
    customer_id,
    status,
    created_at
);
```

This index supports common combinations of customer, status, and creation-time conditions.

### 🖆 Composite Index with DESC Ordering

```sql
CREATE INDEX idx_orders_customer_created_desc
ON orders (
    customer_id,
    created_at DESC
);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

The index can provide the requested order within the matching customer range.

### 🖆 Composite Index with Mixed Ordering

PostgreSQL supports different sort directions for individual indexed columns.

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (
    customer_id ASC,
    status ASC,
    created_at DESC
);
```

This can be useful when a query requires a specific mixed ordering.

Example:

```sql
SELECT *
FROM orders
ORDER BY
    customer_id ASC,
    status ASC,
    created_at DESC;
```

The index ordering must be compatible with the requested ordering for PostgreSQL to avoid an additional sort.

# 🗁 Composite Indexes and Sorting

### 🖆 Filtering and Sorting Together

Consider:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC;
```

A candidate index:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (
    customer_id,
    created_at DESC
);
```

The first column identifies the customer, while the second provides the required order.

### 🖆 Sorting Without a Filter

Consider:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC;
```

An index beginning with `customer_id` is generally not the most suitable index for this query because the entries are primarily grouped by customer.

A separate index may be useful:

```sql
CREATE INDEX idx_orders_created_desc
ON orders (created_at DESC);
```

### 🖆 Sorting by Multiple Columns

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY status ASC, created_at DESC;
```

Candidate index:

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (
    customer_id,
    status ASC,
    created_at DESC
);
```

The index ordering aligns with the equality condition followed by the requested sort columns.

# 🗁 Composite Indexes and Pagination

### 🖆 Offset Pagination

Consider:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20 OFFSET 100;
```

A composite index can support the customer filter and ordering:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (
    customer_id,
    created_at DESC
);
```

However, large offsets may still require PostgreSQL to traverse and discard many matching rows.

### 🖆 Keyset Pagination

Keyset pagination uses the last-seen ordering value to retrieve the next page.

For a query ordered by `created_at` and `id`, use a stable ordering:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND (created_at, id) < (
      TIMESTAMPTZ '2026-03-01 10:00:00+00',
      1500
  )
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Candidate index:

```sql
CREATE INDEX idx_orders_customer_created_id
ON orders (
    customer_id,
    created_at DESC,
    id DESC
);
```

The additional `id` provides a deterministic tie-breaker when multiple rows share the same timestamp.

# 🗁 Composite Indexes and Joins

### 🖆 Multi-Column Join Conditions

Consider two tables:

```sql
CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INTEGER NOT NULL
);
```

Suppose the application frequently retrieves products belonging to an order:

```sql
SELECT *
FROM order_items
WHERE order_id = 100
  AND product_id = 25;
```

Candidate index:

```sql
CREATE INDEX idx_order_items_order_product
ON order_items (
    order_id,
    product_id
);
```

This index supports the combined lookup.

### 🖆 Indexing Both Join Directions

An index beginning with `order_id` is not equivalent to an index beginning with `product_id`.

If queries frequently search by product:

```sql
SELECT *
FROM order_items
WHERE product_id = 25;
```

A reverse-order index may be useful:

```sql
CREATE INDEX idx_order_items_product_order
ON order_items (
    product_id,
    order_id
);
```

Create both only when the workload justifies their additional storage and write costs.

# 🗁 Composite Index vs Multiple Single-Column Indexes

### 🖆 Multiple Single-Column Indexes

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);

CREATE INDEX idx_orders_status
ON orders (status);
```

PostgreSQL may combine index results using bitmap operations for a query such as:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed';
```

This is sometimes called a bitmap index combination.

### 🖆 One Composite Index

```sql
CREATE INDEX idx_orders_customer_status
ON orders (
    customer_id,
    status
);
```

This index stores the combination of both values in one ordered structure.

It may be more efficient for queries that repeatedly use both conditions.

### 🖆 Comparison

| Consideration | Separate Indexes | Composite Index |
| --- | --- | --- |
| Single-column lookups | Each index supports its own leading column | Depends on column position |
| Multi-column filtering | May combine indexes | Can navigate combined keys |
| Index storage | Multiple index structures | One index structure |
| Write maintenance | Maintains multiple indexes | Maintains one composite index |
| Sorting support | Depends on individual indexes | Can support combined ordering |
| Flexibility | Useful for independent access patterns | Optimized for particular column combinations |

Neither strategy is universally better.

The decision depends on query patterns and measured performance.

# 🗁 Inspecting Composite Index Usage

### 🖆 Create a Sample Dataset

```sql
CREATE TABLE sales (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample data:

```sql
INSERT INTO sales (
    customer_id,
    status,
    amount,
    created_at
)
SELECT
    number % 1000,
    CASE
        WHEN number % 3 = 0 THEN 'completed'
        WHEN number % 3 = 1 THEN 'pending'
        ELSE 'cancelled'
    END,
    (number % 100000) / 100.0,
    CURRENT_TIMESTAMP - (number || ' minutes')::INTERVAL
FROM generate_series(1, 100000) AS number;
```

### 🖆 Create a Composite Index

```sql
CREATE INDEX idx_sales_customer_status_created
ON sales (
    customer_id,
    status,
    created_at DESC
);
```

### 🖆 Update Statistics

```sql
ANALYZE sales;
```

### 🖆 Test a Query Using All Leading Columns

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM sales
WHERE customer_id = 25
  AND status = 'completed'
ORDER BY created_at DESC
LIMIT 20;
```

Inspect whether the index supports filtering and ordering.

### 🖆 Test a Query Using Only the First Column

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM sales
WHERE customer_id = 25;
```

The index can provide a leading-column lookup.

### 🖆 Test a Query Using Only the Second Column

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM sales
WHERE status = 'completed';
```

Compare the selected execution plan with the previous queries.

The index may not be an efficient access path for this condition alone.

### 🖆 Test a Query Using Only the Third Column

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM sales
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '1 day';
```

Investigate whether PostgreSQL chooses a sequential scan or another access path.

### 🖆 Evaluate Index Performance

Consider:

* Actual execution time.
* Estimated versus actual row counts.
* Index conditions.
* Filter conditions.
* Buffer hits and reads.
* Sort operations.
* Index size.
* Write overhead.

Do not rely on a single execution plan without considering the full workload.

# 🗁 Common Composite Index Mistakes

### 🖆 Incorrect Column Order

**Problem:** The most important query filters by `status`, but the index begins with `customer_id`.

**Solution:** Design the index according to frequently executed query patterns.

### 🖆 Creating Too Many Composite Indexes

**Problem:** Every combination of columns receives a separate index.

**Solution:** Identify overlapping access patterns and avoid redundant structures.

### 🖆 Ignoring Sorting Requirements

**Problem:** An index supports filtering but cannot provide the requested sort order directly.

**Solution:** Consider sort direction and ordering columns when designing the index.

### 🖆 Ignoring Range Conditions

**Problem:** Developers assume every column after a range condition narrows the index scan equally.

**Solution:** Understand how equality prefixes and range conditions interact with B-tree ordering.

### 🖆 Assuming All Columns Must Be Used

**Problem:** Developers expect every query to use every column in a composite index.

**Solution:** Understand leading-column behavior and inspect actual execution plans.

### 🖆 Duplicating Existing Indexes

**Problem:** A single-column index is added even though an existing composite index already provides an appropriate leading-column access path.

**Solution:** Inspect existing index definitions and workload requirements before adding another index.

# 🗁 Best Practices

* Design composite indexes around real application queries.
* Understand the leftmost-prefix principle.
* Consider equality conditions before range conditions.
* Include sorting columns when they support important query patterns.
* Evaluate column selectivity and data distribution.
* Use a stable tie-breaker for deterministic pagination.
* Avoid creating indexes for every possible column combination.
* Compare composite indexes with separate indexes.
* Inspect execution plans using `EXPLAIN (ANALYZE, BUFFERS)`.
* Measure storage and write-maintenance overhead.
* Reassess index design as application workloads change.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a Composite Index

Consider this query:

```sql
SELECT *
FROM orders
WHERE tenant_id = 10
  AND status = 'pending'
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
ORDER BY created_at DESC
LIMIT 50;
```

Complete these tasks:

* Identify all filtering columns.
* Identify the equality conditions.
* Identify the range condition.
* Identify the sorting requirement.
* Propose a composite index.
* Explain the column order.
* Test the query using `EXPLAIN (ANALYZE, BUFFERS)`.
* Compare performance before and after index creation.

### 🖆 Exercise: Compare Index Column Orders

Create these indexes separately and compare their usefulness:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

```sql
CREATE INDEX idx_orders_status_customer
ON orders (status, customer_id);
```

Test the following queries:

```sql
SELECT *
FROM orders
WHERE customer_id = 25;
```

```sql
SELECT *
FROM orders
WHERE status = 'completed';
```

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed';
```

Explain how changing the column order affects the available access paths.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a composite index?**

* An index on multiple columns.
* An index on multiple tables.
* A database backup.
* A partitioned table.

**What does the leftmost-prefix principle describe?**

* How leading columns affect composite B-tree index usability.
* How database tables are renamed.
* How transactions are committed.
* How indexes are deleted.

**Which index is generally more suitable for this query?**

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'completed';
```

Given these two alternatives:

* `(customer_id, status)`
* `(created_at, status)`

**Can PostgreSQL combine separate indexes?**

* No, never.
* Yes, using bitmap operations when beneficial.
* Only when they are unique.
* Only when they are hash indexes.

**Why does column order matter?**

* Because a composite B-tree index is organized according to its indexed column order.
* Because SQL requires columns to be alphabetical.
* Because PostgreSQL does not support multiple columns.
* Because indexes cannot contain duplicate values.

### 🖆 Answers

* An index on multiple columns.
* How leading columns affect composite B-tree index usability.
* `(customer_id, status)`.
* Yes, using bitmap operations when beneficial.
* Because a composite B-tree index is organized according to its indexed column order.

# 🗁 Key Takeaways

* A composite index contains two or more indexed columns.
* PostgreSQL B-tree composite indexes use lexicographical ordering.
* The order of indexed columns significantly affects index usability.
* Leading columns are particularly important for efficient lookups.
* Equality conditions followed by range conditions are a common index-design pattern.
* Composite indexes can support filtering, sorting, joins, and pagination.
* PostgreSQL can combine separate indexes through bitmap operations.
* A composite index is not automatically better than multiple single-column indexes.
* Query plans and representative workload measurements should guide index design.

# 🗁 Further Reading

* PostgreSQL Documentation — Multicolumn Indexes: <https://www.postgresql.org/docs/current/indexes-multicolumn.html>
* PostgreSQL Documentation — B-tree Indexes: <https://www.postgresql.org/docs/current/btree.html>
* PostgreSQL Documentation — Indexes and ORDER BY: <https://www.postgresql.org/docs/current/indexes-ordering.html>
* PostgreSQL Documentation — Combining Multiple Indexes: <https://www.postgresql.org/docs/current/indexes-bitmap-scans.html>
* PostgreSQL Documentation — EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html>
