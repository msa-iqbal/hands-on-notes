# Partial Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What a partial index is and why it is useful.
* How PostgreSQL uses the `WHERE` clause when creating partial indexes.
* How partial indexes differ from regular indexes.
* How to design partial indexes for frequently queried subsets of data.
* How partial indexes work with unique constraints.
* How query predicates affect partial-index selection.
* How to inspect partial-index usage with execution plans.
* The limitations and performance trade-offs of partial indexes.

# 🗁 Introduction to Partial Indexes

### 🖆 What Is a Partial Index?

A partial index is an index built over only a subset of rows in a table.

Unlike a regular index, which generally includes entries for every applicable row, a partial index uses a `WHERE` condition to determine which rows are indexed.

General syntax:

```sql
CREATE INDEX index_name
ON table_name (column_name)
WHERE condition;
```

Consider an `orders` table containing millions of records.

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Suppose most application queries retrieve only pending orders.

A regular index:

```sql
CREATE INDEX idx_orders_status
ON orders (status);
```

Indexes entries for all applicable rows.

A partial index:

```sql
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'pending';
```

Indexes only rows where `status` is `pending`.

This can significantly reduce index size when the indexed subset is small.

### 🖆 Why Partial Indexes Matter

Consider a table containing 10 million orders:

| Status | Approximate Rows |
| --- | ---: |
| Pending | 100,000 |
| Processing | 200,000 |
| Completed | 8,000,000 |
| Cancelled | 1,700,000 |

If the application frequently retrieves pending orders, indexing every row may be unnecessary for that query pattern.

A partial index can focus on the relevant subset.

Potential benefits:

* Smaller index size.
* Less index maintenance for rows outside the predicate.
* Faster access to frequently queried subsets.
* Reduced storage overhead compared with an equivalent full index.

# 🗁 Creating Partial Indexes

### 🖆 Basic Partial Index

Create an index for pending orders:

```sql
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'pending';
```

Query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND customer_id = 25;
```

PostgreSQL may use the partial index because the query condition implies the index predicate.

### 🖆 Partial Index with Multiple Conditions

A partial index can use multiple conditions:

```sql
CREATE INDEX idx_orders_active_pending
ON orders (customer_id)
WHERE status = 'pending'
  AND total > 0;
```

This index includes only rows satisfying both conditions.

A compatible query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND total > 0
  AND customer_id = 25;
```

### 🖆 Partial Index with Multiple Key Columns

Partial indexes can also contain multiple key columns:

```sql
CREATE INDEX idx_orders_pending_customer_date
ON orders (
    customer_id,
    created_at DESC
)
WHERE status = 'pending';
```

This index supports queries that:

* Retrieve pending orders.
* Filter by customer.
* Sort by creation time.

Example:

```sql
SELECT
    id,
    customer_id,
    created_at,
    total
FROM orders
WHERE status = 'pending'
  AND customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

The planner may use this index depending on the query plan and estimated cost.

# 🗁 Understanding Partial Index Predicates

### 🖆 What Is an Index Predicate?

The condition following `WHERE` in a partial index definition is called its predicate.

Example:

```sql
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'pending';
```

The predicate is:

```sql
status = 'pending'
```

Only rows satisfying this condition are represented in the index.

### 🖆 Query Predicate Compatibility

PostgreSQL can use a partial index when it can establish that the query condition implies the index predicate.

For example:

Index:

```sql
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'pending';
```

Compatible query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND customer_id = 25;
```

The query explicitly includes the predicate.

Incompatible query:

```sql
SELECT *
FROM orders
WHERE customer_id = 25;
```

This query can return orders with any status.

The partial index does not contain all possible matching rows, so it cannot independently satisfy the query.

### 🖆 Predicate Implication

The query does not always need to contain an identical textual condition.

For example:

```sql
CREATE INDEX idx_orders_positive_total
ON orders (customer_id)
WHERE total > 0;
```

A query with:

```sql
WHERE total > 100
```

also implies `total > 0`.

PostgreSQL can recognize certain straightforward implications.

However, PostgreSQL does not use a general-purpose theorem prover for arbitrary expressions. Keep partial-index predicates simple and write queries in forms that make their compatibility clear.

### 🖆 Parameterized Queries

Parameterized queries require special attention.

Suppose an index is defined as:

```sql
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'pending';
```

A query may be written as:

```sql
SELECT *
FROM orders
WHERE status = $1
  AND customer_id = $2;
```

A custom plan may use the actual parameter values when planning. A generic prepared-statement plan generally cannot assume that `$1` is always `'pending'`.

Therefore, the partial index may not be selected for a generic plan.

For predictable use, keep the partial-index predicate explicit in the query when appropriate:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND customer_id = $1;
```

Test the actual prepared-statement behavior used by the application.

# 🗁 Common Partial Index Patterns

### 🖆 Indexing Active Records

Applications often retrieve active records much more frequently than archived records.

Example table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Create:

```sql
CREATE INDEX idx_users_active_email
ON users (email)
WHERE is_active = TRUE;
```

Query:

```sql
SELECT id, email
FROM users
WHERE is_active = TRUE
  AND email = 'alex@example.com';
```

The index contains only active users.

### 🖆 Indexing Unprocessed Jobs

Background job systems frequently retrieve jobs that have not yet been processed.

```sql
CREATE TABLE jobs (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue_name VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    priority INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Create:

```sql
CREATE INDEX idx_jobs_pending_queue_priority
ON jobs (
    queue_name,
    priority DESC,
    created_at
)
WHERE status = 'pending';
```

Query:

```sql
SELECT *
FROM jobs
WHERE status = 'pending'
  AND queue_name = 'email'
ORDER BY priority DESC, created_at
LIMIT 50;
```

The index focuses on pending jobs and supports the queue and ordering requirements.

### 🖆 Indexing Non-Deleted Records

Applications using soft deletion often query records where `deleted_at` is `NULL`.

```sql
CREATE TABLE documents (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    owner_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Create:

```sql
CREATE INDEX idx_documents_active_owner
ON documents (owner_id)
WHERE deleted_at IS NULL;
```

Query:

```sql
SELECT *
FROM documents
WHERE deleted_at IS NULL
  AND owner_id = 100;
```

The index excludes soft-deleted records.

### 🖆 Indexing Unpaid Invoices

```sql
CREATE TABLE invoices (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    invoice_number VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL
);
```

Create:

```sql
CREATE INDEX idx_invoices_unpaid_customer
ON invoices (customer_id)
WHERE status = 'unpaid';
```

Query:

```sql
SELECT *
FROM invoices
WHERE status = 'unpaid'
  AND customer_id = 25;
```

This index focuses on unpaid invoices rather than the entire invoice history.

# 🗁 Partial Unique Indexes

### 🖆 What Is a Partial Unique Index?

A partial unique index enforces uniqueness only among rows satisfying its predicate.

Syntax:

```sql
CREATE UNIQUE INDEX index_name
ON table_name (column_name)
WHERE condition;
```

This is useful when a value must be unique only within a particular subset of records.

### 🖆 Unique Active Email Addresses

Suppose an application allows users to retain historical accounts while requiring active accounts to have unique email addresses.

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);
```

Create:

```sql
CREATE UNIQUE INDEX idx_accounts_active_email
ON accounts (email)
WHERE is_active = TRUE;
```

Now two active accounts cannot use the same email address.

However, inactive accounts can share an email with an active account or another inactive account.

Example:

```sql
INSERT INTO accounts (email, is_active)
VALUES ('alex@example.com', TRUE);
```

This succeeds.

Attempting another active account with the same email fails:

```sql
INSERT INTO accounts (email, is_active)
VALUES ('alex@example.com', TRUE);
```

An inactive account using that email is allowed:

```sql
INSERT INTO accounts (email, is_active)
VALUES ('alex@example.com', FALSE);
```

### 🖆 One Primary Record Per Group

Consider a table that allows several addresses per customer but only one primary address.

```sql
CREATE TABLE customer_addresses (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    address TEXT NOT NULL,
    is_primary BOOLEAN NOT NULL DEFAULT FALSE
);
```

Create:

```sql
CREATE UNIQUE INDEX idx_customer_one_primary_address
ON customer_addresses (customer_id)
WHERE is_primary = TRUE;
```

This ensures that each customer has at most one primary address.

It does not guarantee that every customer has a primary address.

### 🖆 Partial Unique Index vs Unique Constraint

A partial unique index is not interchangeable with an ordinary unique constraint.

For example:

```sql
CREATE UNIQUE INDEX idx_active_users_email
ON users (email)
WHERE is_active = TRUE;
```

This is a partial uniqueness rule.

PostgreSQL does not allow a partial unique index to be attached as an ordinary `UNIQUE` table constraint using `ALTER TABLE ... ADD CONSTRAINT ... USING INDEX`.

Use a partial unique index directly when uniqueness applies only to a subset of rows.

# 🗁 Partial Indexes vs Regular Indexes

### 🖆 Regular Index

```sql
CREATE INDEX idx_orders_status
ON orders (status);
```

This index generally contains entries for all rows in the table.

It can support searches for different status values.

### 🖆 Partial Index

```sql
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'pending';
```

This index contains only pending orders.

It is designed for queries that can use that subset.

### 🖆 Comparison

| Feature | Regular Index | Partial Index |
| --- | --- | --- |
| Indexed rows | All applicable rows | Rows satisfying predicate |
| Storage | Often larger | Can be smaller |
| Write maintenance | Maintains entries for indexed rows | Maintains entries when rows qualify |
| Query coverage | Broader | Predicate-dependent |
| Uniqueness | Can enforce general uniqueness | Can enforce subset-specific uniqueness |
| Best use | General access patterns | Frequently queried subsets |

# 🗁 Partial Indexes vs Composite Indexes

### 🖆 Composite Index

A composite index contains multiple key columns:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

It indexes all applicable rows and uses both columns as key columns.

### 🖆 Partial Composite Index

A partial composite index combines multiple key columns with a predicate:

```sql
CREATE INDEX idx_orders_pending_customer
ON orders (customer_id, created_at DESC)
WHERE status = 'pending';
```

It indexes only pending orders while supporting customer filtering and creation-time ordering.

### 🖆 Choosing Between Them

Use a composite index when queries need general access across multiple column combinations.

Use a partial index when queries repeatedly target a clearly defined subset.

Use a partial composite index when both characteristics are useful.

# 🗁 Managing Partial Indexes

### 🖆 Listing Index Definitions

Use PostgreSQL's catalog-backed `pg_indexes` view:

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'orders';
```

This displays the index definitions, including partial-index predicates.

### 🖆 Checking Index Size

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'orders';
```

Compare the sizes of regular and partial indexes.

### 🖆 Checking Index Usage

```sql
SELECT
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'orders';
```

These statistics can help identify whether an index has been used.

Remember that statistics are cumulative since the relevant statistics reset and may not represent the complete workload history.

### 🖆 Dropping a Partial Index

```sql
DROP INDEX idx_orders_pending;
```

For production systems, consider:

```sql
DROP INDEX CONCURRENTLY idx_orders_pending;
```

`DROP INDEX CONCURRENTLY` avoids blocking ordinary writes for the duration of the operation, but it has restrictions and cannot run inside a transaction block.

# 🗁 Inspecting Partial Index Performance

### 🖆 Create a Sample Table

```sql
CREATE TABLE task_records (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    title VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Insert Sample Data

```sql
INSERT INTO task_records (
    user_id,
    status,
    title,
    created_at
)
SELECT
    number % 1000,
    CASE
        WHEN number % 100 = 0 THEN 'pending'
        WHEN number % 100 < 10 THEN 'processing'
        ELSE 'completed'
    END,
    'Task ' || number,
    CURRENT_TIMESTAMP - (number || ' seconds')::INTERVAL
FROM generate_series(1, 100000) AS number;
```

### 🖆 Create a Regular Index

```sql
CREATE INDEX idx_task_records_status_user
ON task_records (status, user_id);
```

### 🖆 Inspect the Query Plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM task_records
WHERE status = 'pending'
  AND user_id = 25;
```

Record the execution plan and index size.

### 🖆 Create a Partial Index

For a fair comparison, remove the regular index before testing the partial index independently:

```sql
DROP INDEX idx_task_records_status_user;
```

Create:

```sql
CREATE INDEX idx_task_records_pending_user
ON task_records (user_id)
WHERE status = 'pending';
```

Update statistics:

```sql
ANALYZE task_records;
```

### 🖆 Inspect the Partial Index

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM task_records
WHERE status = 'pending'
  AND user_id = 25;
```

Inspect:

* Whether the partial index is selected.
* The number of rows returned.
* Estimated versus actual rows.
* Shared buffer hits and reads.
* Execution time.
* Index size.

The planner may still choose a sequential scan for small tables or when the estimated cost makes it preferable.

# 🗁 Limitations and Common Mistakes

### 🖆 Query Does Not Imply the Predicate

**Problem:** The query does not guarantee that every matching row belongs to the partial index.

**Solution:** Include conditions that establish the index predicate.

### 🖆 Overly Narrow Predicate

**Problem:** The index supports too few queries.

**Solution:** Design predicates around actual application access patterns.

### 🖆 Parameterized Predicate

**Problem:** A generic prepared-statement plan cannot always prove that a parameter satisfies a partial-index predicate.

**Solution:** Test prepared queries and use explicit predicates when appropriate.

### 🖆 Too Many Partial Indexes

**Problem:** Maintaining many overlapping partial indexes increases storage and write overhead.

**Solution:** Consolidate indexes where practical and remove unused ones.

### 🖆 Frequently Changing Predicate Columns

**Problem:** When a row changes from satisfying a predicate to not satisfying it, or vice versa, index entries must be removed or created.

**Solution:** Consider the update frequency of predicate columns when evaluating the index.

### 🖆 Assuming a Partial Index Is Always Smaller

**Problem:** A predicate may match most of the table.

**Solution:** Measure actual index size and selectivity before deciding.

# 🗁 Best Practices

* Use partial indexes for frequently queried subsets of large tables.
* Keep predicates simple and easy for PostgreSQL to recognize.
* Select key columns according to filtering and ordering requirements.
* Consider partial unique indexes for conditional uniqueness rules.
* Evaluate predicate selectivity before creating an index.
* Test prepared-statement behavior.
* Inspect execution plans with `EXPLAIN (ANALYZE, BUFFERS)`.
* Compare index sizes and write performance.
* Avoid overlapping or redundant indexes.
* Monitor index usage over representative workloads.
* Remember that a partial index cannot answer queries requiring rows outside its predicate.

# 🗁 Practical Exercises

### 🖆 Exercise: Active Users

Create a users table containing:

* `id`
* `email`
* `name`
* `is_active`
* `created_at`

Tasks:

* Insert 100,000 users.
* Make approximately 10% of them active.
* Create a regular index on `email`.
* Create a partial index on `email` for active users.
* Compare the index sizes.
* Inspect queries for active users.
* Explain when the partial index is useful.

### 🖆 Exercise: Pending Orders

Create a partial index for pending orders.

Requirements:

* Filter by `customer_id`.
* Sort by `created_at DESC`.
* Return `total`.
* Exclude completed and cancelled orders.

Write the index definition using a suitable combination of key columns and included columns.

### 🖆 Exercise: Conditional Uniqueness

Create a table for product reservations.

Requirements:

* Multiple historical reservations per product are allowed.
* Only one active reservation per product is allowed.
* Cancelled reservations do not participate in the uniqueness rule.

Implement the rule using a partial unique index.

Test both valid and invalid inserts.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a partial index?**

* An index containing only rows that satisfy a predicate.
* An index containing only primary keys.
* An index that indexes half of every table.
* An index that cannot use multiple columns.

**Which SQL clause defines a partial index predicate?**

* `GROUP BY`
* `ORDER BY`
* `WHERE`
* `HAVING`

**Can a partial index enforce uniqueness for only active records?**

* Yes.
* No.
* Only with a foreign key.
* Only with a primary key.

**Why might PostgreSQL ignore a partial index?**

* The query does not imply its predicate.
* Partial indexes cannot support equality conditions.
* PostgreSQL cannot use indexes with multiple columns.
* Partial indexes always require a sequential scan.

**What is a major advantage of a partial index?**

* It can reduce index size by excluding irrelevant rows.
* It eliminates all table storage.
* It removes the need for database constraints.
* It guarantees every query uses an index.

### 🖆 Answers

* An index containing only rows that satisfy a predicate.
* `WHERE`
* Yes.
* The query does not imply its predicate.
* It can reduce index size by excluding irrelevant rows.

# 🗁 Key Takeaways

* A partial index contains entries only for rows satisfying its predicate.
* PostgreSQL uses the `WHERE` clause in `CREATE INDEX` to define that subset.
* Queries must imply the partial-index predicate for the index to be eligible.
* Partial indexes can reduce storage and maintenance costs.
* Partial composite indexes combine subset filtering with multi-column search and ordering.
* Partial unique indexes enforce uniqueness only within a selected subset.
* Generic prepared-statement plans may not be able to use parameter-dependent predicates.
* Index effectiveness depends on selectivity, query patterns, and actual execution costs.
* Measure before and after creating indexes.

# 🗁 Further Reading

* PostgreSQL Documentation — Partial Indexes: <https://www.postgresql.org/docs/current/indexes-partial.html>
* PostgreSQL Documentation — CREATE INDEX: <https://www.postgresql.org/docs/current/sql-createindex.html>
* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* PostgreSQL Documentation — EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html>
* PostgreSQL Documentation — Index Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
