# PostgreSQL Partial Indexes

A **Partial Index** is an index that contains entries only for rows satisfying a specified condition.

Unlike a regular index, which generally indexes all eligible rows in a table, a partial index indexes only the rows that match its `WHERE` clause.

Partial indexes are useful when:

* Queries frequently target a specific subset of rows.
* Some rows are more important to query than others.
* A table contains many inactive, archived, or deleted records.
* Only a small percentage of records need indexing.
* You want to enforce uniqueness under specific conditions.
* You want to reduce index storage and maintenance overhead.

For example, consider an orders table containing one million records:

| Status | Number of Orders |
| --- | ---: |
| Pending | 10,000 |
| Processing | 15,000 |
| Completed | 900,000 |
| Cancelled | 75,000 |
| **Total** | **1,000,000** |

Suppose an application frequently searches for pending orders.

A regular index on `status` indexes all rows, while a partial index can contain entries only for pending orders.

This can reduce index size and maintenance work when the indexed subset is substantially smaller than the complete table.

# 🗁 What Is a Partial Index?

A partial index is created with a `WHERE` clause.

General syntax:

```sql
CREATE INDEX index_name
ON table_name (column_name)
WHERE condition;
```

The condition determines which rows are included in the index.

Example:

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

This index contains entries only for rows whose status is `pending`.

Rows with `completed`, `cancelled`, or other statuses are excluded.

```mermaid
flowchart TD
    A["Database Table: users"]

    A --> B["All Table Rows"]

    B --> C["Rows Matching Condition"]
    B --> D["Rows Not Matching Condition"]

    C --> E["Partial Index"]
    D --> F["Not Included in Index"]

    E --> G["Indexed Records"]
    G --> H["Faster Matching Queries"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#d1fae5,stroke:#059669,color:#064e3b
    style D fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style F fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

# 🗁 Create a Partial Index

Create a sample table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status TEXT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Create a partial index for pending orders:

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

The index contains only pending orders.

Query the pending orders:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC;
```

PostgreSQL may use the partial index because the query condition implies the index predicate.

The index can support both filtering and ordering by `created_at`.

Actual index selection depends on table statistics, selectivity, and the query plan.

# 🗁 How Partial Indexes Work

Suppose a table contains:

| ID | Customer | Status |
| ---: | --- | --- |
| 1 | Alice | Pending |
| 2 | Bob | Completed |
| 3 | Charlie | Pending |
| 4 | David | Cancelled |
| 5 | Emma | Pending |

Create:

```sql
CREATE INDEX idx_orders_pending
ON orders (id)
WHERE status = 'pending';
```

Conceptually, the index contains:

| Indexed ID | Status |
| ---: | --- |
| 1 | Pending |
| 3 | Pending |
| 5 | Pending |

The other records are not included.

When a row changes so that it starts matching the predicate, PostgreSQL adds the necessary index entry.

When a row stops matching the predicate, PostgreSQL removes its entry from the index as part of index maintenance.

The database automatically maintains partial indexes during inserts, updates, and deletes.

# 🗁 Partial Index with Multiple Conditions

A partial index can use multiple conditions.

Example:

```sql
CREATE INDEX idx_orders_active_recent
ON orders (created_at)
WHERE status IN ('pending', 'processing')
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00';
```

This index includes rows that satisfy both conditions:

* Status is `pending` or `processing`.
* Creation timestamp is on or after the specified date.

A matching query might be:

```sql
SELECT *
FROM orders
WHERE status IN ('pending', 'processing')
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
ORDER BY created_at DESC;
```

The query condition must imply the index predicate for PostgreSQL to use the partial index.

# 🗁 Partial Index with IS NULL

Partial indexes are useful when queries frequently search for rows containing `NULL`.

Example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL,
    verified_at TIMESTAMPTZ
);
```

Create an index containing only unverified users:

```sql
CREATE INDEX idx_users_unverified
ON users (email)
WHERE verified_at IS NULL;
```

Query:

```sql
SELECT *
FROM users
WHERE verified_at IS NULL;
```

The index contains only users whose `verified_at` value is `NULL`.

This can be useful when unverified users represent a relatively small portion of the table.

# 🗁 Partial Index with Soft Deletes

Many applications use soft deletion instead of permanently deleting records.

A soft-delete implementation typically uses a column such as `deleted_at`.

Example:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Create a partial index for active customers:

```sql
CREATE INDEX idx_customers_active_email
ON customers (email)
WHERE deleted_at IS NULL;
```

Query active customers:

```sql
SELECT *
FROM customers
WHERE email = 'alice@example.com'
  AND deleted_at IS NULL;
```

The index contains only active customers.

This is especially useful when an application frequently searches active records while retaining a large number of deleted records for auditing or recovery.

# 🗁 Partial Unique Indexes

A partial unique index enforces uniqueness only among rows that satisfy its predicate.

This is different from a normal unique constraint, which applies to all relevant rows in a table.

Consider a users table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Suppose the application allows an email address to be reused after the original account is soft-deleted.

A normal unique constraint on `email` would prevent this.

Instead, create a partial unique index:

```sql
CREATE UNIQUE INDEX idx_users_unique_active_email
ON users (email)
WHERE deleted_at IS NULL;
```

Now:

* Two active users cannot share the same email.
* A deleted user can have the same email as an active user.
* Multiple deleted records may contain the same email.

Example:

```sql
INSERT INTO users (email)
VALUES ('alice@example.com');
```

This succeeds.

Attempting to insert another active user with the same email violates the unique index.

However, inserting a deleted record with that email is allowed:

```sql
INSERT INTO users (email, deleted_at)
VALUES (
    'alice@example.com',
    NOW()
);
```

Partial unique indexes are useful for conditional uniqueness rules that cannot be expressed by an ordinary unique constraint alone.

# 🗁 Partial Index with Status Conditions

Applications often query records based on their status.

Example:

```sql
CREATE INDEX idx_tasks_open
ON tasks (priority, created_at)
WHERE status IN ('pending', 'in_progress');
```

A matching query:

```sql
SELECT *
FROM tasks
WHERE status IN ('pending', 'in_progress')
ORDER BY priority DESC, created_at DESC;
```

The index contains only open tasks.

It can reduce the amount of indexed data when completed tasks represent most of the table.

The column order still matters for the query's filtering and ordering requirements.

# 🗁 Partial Index with Expression Indexing

A partial index can also index an expression rather than a simple column.

Example:

```sql
CREATE INDEX idx_users_lower_email_active
ON users (LOWER(email))
WHERE deleted_at IS NULL;
```

Query:

```sql
SELECT *
FROM users
WHERE LOWER(email) = LOWER('ALICE@example.com')
  AND deleted_at IS NULL;
```

The expression and predicate allow PostgreSQL to use the index when the query matches the indexed expression and condition.

This combines two PostgreSQL features:

* Expression indexes.
* Partial indexes.

It is particularly useful for case-insensitive lookups on a subset of records.

# 🗁 Partial Index with Composite Columns

Partial indexes can contain multiple indexed columns.

Example:

```sql
CREATE INDEX idx_orders_pending_customer_date
ON orders (customer_id, created_at DESC)
WHERE status = 'pending';
```

Query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND customer_id = 1001
ORDER BY created_at DESC;
```

The index contains only pending orders and organizes their entries by customer and creation time.

Column order affects how efficiently the index supports filtering and ordering.

# 🗁 Partial Index Predicate Matching

One of the most important aspects of partial indexes is predicate matching.

PostgreSQL can use a partial index only when it can establish that the query condition implies the index predicate.

For example:

Index:

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

A compatible query:

```sql
SELECT *
FROM orders
WHERE status = 'pending';
```

Another compatible query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND customer_id = 1001;
```

The additional condition does not prevent the index from being used.

However, this query does not generally qualify:

```sql
SELECT *
FROM orders
WHERE status = 'completed';
```

The query searches rows that are not present in the partial index.

**Important: Parameterized queries**

Consider this query:

```sql
SELECT *
FROM orders
WHERE status = $1;
```

If PostgreSQL uses a generic prepared plan, it cannot assume that `$1` will always be `'pending'`.

Therefore, it generally cannot prove that the query satisfies:

```sql
WHERE status = 'pending'
```

A custom plan may be able to use the actual parameter value, but relying on that behavior is not a robust substitute for designing queries and indexes appropriately.

PostgreSQL recognizes straightforward implications, but it is not a general-purpose theorem prover. Complex logically equivalent expressions may not be recognized.

# 🗁 Partial Index vs Full Index

A full index includes entries for all eligible rows.

A partial index includes only rows satisfying its predicate.

Example full index:

```sql
CREATE INDEX idx_orders_status
ON orders (status);
```

Example partial index:

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

Comparison:

| Feature | Full Index | Partial Index |
| --- | --- | --- |
| Indexed rows | All eligible rows | Matching rows only |
| Storage | Usually larger | Often smaller |
| Write overhead | Applies to indexed rows | Applies when rows enter, leave, or remain in the subset |
| Query coverage | Broader | Limited to predicate-compatible queries |
| Conditional uniqueness | Not inherently conditional | Supported with partial unique indexes |
| Maintenance | Automatic | Automatic |

A partial index is not always smaller or faster. Its usefulness depends on the number of matching rows and the queries that use it.

# 🗁 Partial Index vs Composite Index

A composite index contains multiple columns.

A partial index contains only rows matching a condition.

These are different concepts and can be combined.

Example composite index:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

Example partial composite index:

```sql
CREATE INDEX idx_orders_pending_customer
ON orders (customer_id, created_at)
WHERE status = 'pending';
```

The first index covers a broad range of order statuses.

The second specializes in pending orders.

Choose between them based on query patterns and data distribution.

# 🗁 Inspect Partial Indexes

PostgreSQL provides system catalogs for inspecting index definitions.

Use `pg_indexes`:

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'orders';
```

Inspect index sizes:

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'orders';
```

Inspect index usage statistics:

```sql
SELECT
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'orders';
```

These statistics help evaluate whether an index is being used.

Statistics are cumulative since the relevant statistics reset and should be interpreted in context.

# 🗁 Analyze Partial Index Performance

Use `EXPLAIN` to inspect the query plan:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC;
```

Measure execution:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC;
```

Look for:

* `Index Scan`.
* `Bitmap Index Scan`.
* `Bitmap Heap Scan`.
* Index conditions.
* Filter conditions.
* Rows returned.
* Buffer activity.
* Execution time.

A partial index may be ignored when:

* The query does not imply its predicate.
* The matching subset is too large.
* The table is small.
* A sequential scan is estimated to be cheaper.
* Table statistics are outdated.
* The indexed expression does not match the query expression.

Run `ANALYZE` after substantial changes to the table:

```sql
ANALYZE orders;
```

# 🗁 Partial Index Maintenance

PostgreSQL automatically maintains partial indexes.

When a row is inserted or updated, PostgreSQL evaluates the index predicate to determine whether the row belongs in the index.

For example:

```sql
UPDATE orders
SET status = 'pending'
WHERE id = 1001;
```

If the updated row now satisfies the partial index predicate, PostgreSQL adds the required index entry.

If a row changes from `pending` to `completed`, PostgreSQL removes its entry from that partial index.

Routine maintenance:

```sql
VACUUM orders;
```

Update planner statistics:

```sql
ANALYZE orders;
```

Rebuild an index:

```sql
REINDEX INDEX idx_orders_pending;
```

Concurrent rebuild:

```sql
REINDEX INDEX CONCURRENTLY idx_orders_pending;
```

Concurrent reindexing has additional requirements and cannot run inside a transaction block.

# 🗁 Common Mistakes

**Creating a partial index without a matching query**

An index that does not match application query conditions may never be selected by the planner.

**Assuming every query can use the index**

The query must imply the index predicate.

**Using overly complex predicates**

PostgreSQL does not recognize every logically equivalent condition.

**Ignoring parameterized queries**

Generic prepared plans may not know parameter values when selecting an execution plan.

**Creating partial indexes for large portions of a table without measuring**

If almost every row matches the predicate, a full index may be more appropriate.

**Creating too many overlapping indexes**

Every additional index consumes storage and increases the cost of relevant writes.

**Forgetting statistics**

Outdated statistics can lead PostgreSQL to choose a poor execution plan.

# 🗁 Practical Example: E-Commerce Application

Suppose an e-commerce application stores millions of orders.

Most orders are completed, but the application frequently displays pending orders.

Create the table:

```sql
CREATE TABLE ecommerce_orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status TEXT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Create a partial index:

```sql
CREATE INDEX idx_ecommerce_orders_pending
ON ecommerce_orders (created_at DESC)
WHERE status = 'pending';
```

Query pending orders:

```sql
SELECT
    id,
    customer_id,
    total_amount,
    created_at
FROM ecommerce_orders
WHERE status = 'pending'
ORDER BY created_at DESC
LIMIT 20;
```

This is a suitable workload for a partial index because:

* Pending orders are a small subset.
* The application frequently filters by pending status.
* The application sorts by creation time.
* The index avoids indexing every completed order.

A second query retrieves a customer's pending orders:

```sql
SELECT *
FROM ecommerce_orders
WHERE status = 'pending'
  AND customer_id = 1001
ORDER BY created_at DESC;
```

For this workload, a composite partial index may be more appropriate:

```sql
CREATE INDEX idx_ecommerce_orders_pending_customer
ON ecommerce_orders (customer_id, created_at DESC)
WHERE status = 'pending';
```

Measure both approaches against realistic data before choosing the final index design.

# 🗁 Practical Exercises

**Exercise: Basic Partial Index**

* Create an orders table.
* Insert records with different statuses.
* Create a partial index for pending orders.
* Query pending orders.
* Inspect the execution plan.

**Exercise: Soft Delete**

* Create a users table containing `deleted_at`.
* Insert active and deleted users.
* Create a partial index for active users.
* Search active users by email.
* Compare the index size with a full index.

**Exercise: Conditional Uniqueness**

* Create a partial unique index for active email addresses.
* Insert two active users with different email addresses.
* Attempt to insert duplicate active email addresses.
* Insert a deleted user with an existing email address.
* Verify the behavior.

**Exercise: Composite Partial Index**

* Create a partial index using multiple columns.
* Filter by customer ID and status.
* Sort by creation time.
* Compare the execution plans.

**Exercise: Predicate Matching**

* Create a partial index for `status = 'pending'`.
* Query pending orders.
* Query completed orders.
* Test a parameterized query using prepared statements.
* Compare custom and generic plan behavior where appropriate.

**Exercise: Performance Comparison**

* Populate a table with a large number of records.
* Create a full index.
* Measure its size.
* Create a partial index on a representative subset.
* Compare index sizes and query plans.
* Measure the impact of inserts and status updates.

# 🗁 Knowledge Check

* What is a partial index?
* How does a partial index differ from a full index?
* What is the purpose of the `WHERE` clause in index creation?
* How does PostgreSQL determine whether a partial index can be used?
* Can a partial index contain multiple conditions?
* What is a partial unique index?
* How can a partial index help with soft deletes?
* Can a partial index contain multiple indexed columns?
* What is the difference between a composite index and a partial index?
* Why can a generic prepared plan prevent partial-index usage?
* How can you inspect a partial index definition?
* How do you measure partial-index performance?
* When might a partial index be less useful than a full index?

# 🗁 Key Takeaways

* A partial index contains only rows satisfying a specified predicate.
* It is created using `CREATE INDEX ... WHERE`.
* It can reduce index storage and maintenance overhead when the indexed subset is relatively small.
* PostgreSQL automatically maintains partial indexes as rows enter or leave the indexed subset.
* The query condition must imply the partial index predicate.
* Partial unique indexes enforce uniqueness only among matching rows.
* They are useful for soft deletes, active records, pending tasks, and conditional uniqueness.
* Partial indexes can be combined with composite and expression indexes.
* Parameterized queries and generic plans can affect partial-index selection.
* Always inspect execution plans and test indexes against realistic workloads.

# 🗁 Further Reading

* [PostgreSQL Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
* [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL Unique Indexes](https://www.postgresql.org/docs/current/indexes-unique.html)
* [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL Prepared Statements](https://www.postgresql.org/docs/current/sql-prepare.html)
