# Index Performance

### 🖆 Learning Objectives

By the end of this document, you will understand:

* How database indexes affect query performance.
* How PostgreSQL chooses between sequential scans and index scans.
* How to analyze index performance using `EXPLAIN`.
* How to interpret execution plans and cost estimates.
* How composite, covering, partial, and expression indexes affect query execution.
* How index selectivity and data distribution influence performance.
* How to identify inefficient index usage.
* How to benchmark and optimize indexes.
* How to balance read performance against write and storage overhead.

# 🗁 Introduction to Index Performance

### 🖆 What Is Index Performance?

Index performance describes how effectively an index helps the database execute queries.

A good index can reduce the amount of data PostgreSQL needs to examine.

However, creating an index does not guarantee that a query will become faster.

PostgreSQL evaluates multiple factors before choosing an execution strategy, including:

* Table size.
* Number of matching rows.
* Index selectivity.
* Data distribution.
* Row width.
* Physical data locality.
* Available memory.
* Storage I/O costs.
* Estimated query execution cost.
* Current database statistics.

The objective is not to create as many indexes as possible. It is to create indexes that efficiently support important queries.

### 🖆 Example Without an Index

Consider an orders table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

A query searches for orders belonging to one customer:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

Without a suitable index, PostgreSQL may examine every row using a sequential scan.

### 🖆 Example With an Index

Create an index:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
```

Execute the query again:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

PostgreSQL may use the index to locate matching rows without scanning the entire table.

Whether it actually chooses the index depends on the estimated cost.

# 🗁 Understanding Query Execution Strategies

### 🖆 Sequential Scan

A sequential scan reads table pages and checks rows against the query condition.

Example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE status = 'completed';
```

Possible execution plan:

```text
Seq Scan on orders
  Filter: (status = 'completed')
```

A sequential scan can be efficient when:

* The table is small.
* A large percentage of rows matches.
* The query needs most table columns.
* Reading table pages sequentially is cheaper than accessing an index and fetching heap pages.

A sequential scan is not automatically a performance problem.

### 🖆 Index Scan

An index scan uses an index to locate matching entries and fetch corresponding table rows.

Example:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);

EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 100;
```

Possible plan:

```text
Index Scan using idx_orders_customer on orders
  Index Cond: (customer_id = 100)
```

An index scan is often useful when the query returns a relatively small number of rows.

However, fetching many scattered heap pages can make it expensive.

### 🖆 Index-Only Scan

An index-only scan retrieves the required values from the index without needing to fetch the corresponding heap tuple for every result.

Example:

```sql
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id)
INCLUDE (status, total);
```

Query:

```sql
EXPLAIN
SELECT customer_id, status, total
FROM orders
WHERE customer_id = 100;
```

Possible plan:

```text
Index Only Scan using idx_orders_customer_covering on orders
  Index Cond: (customer_id = 100)
```

PostgreSQL maintains a visibility map to identify heap pages where all tuples are visible to all relevant transactions.

If the visibility map does not establish that visibility, PostgreSQL may still need heap fetches.

An index-only scan therefore does not guarantee zero heap access.

### 🖆 Bitmap Index Scan and Bitmap Heap Scan

PostgreSQL can use bitmap operations to combine index results or efficiently fetch multiple heap pages.

Example:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);

CREATE INDEX idx_orders_status
ON orders (status);
```

Query:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 100
  AND status = 'completed';
```

A possible execution plan:

```text
Bitmap Heap Scan on orders
  Recheck Cond: (...)
  -> BitmapAnd
       -> Bitmap Index Scan on idx_orders_customer
       -> Bitmap Index Scan on idx_orders_status
```

The planner can combine multiple indexes using bitmap operations.

This is useful for some queries involving multiple conditions.

However, a carefully designed composite index may be more efficient for frequently executed query patterns.

# 🗁 Understanding EXPLAIN

### 🖆 What Is EXPLAIN?

`EXPLAIN` displays the execution plan PostgreSQL intends to use for a query.

Example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 100;
```

Example output:

```text
Index Scan using idx_orders_customer on orders
  (cost=0.42..8.44 rows=5 width=64)
  Index Cond: (customer_id = 100)
```

The output describes:

* Scan type.
* Index selection.
* Estimated startup cost.
* Estimated total cost.
* Estimated number of rows.
* Estimated average row width.
* Conditions applied during execution.

### 🖆 Understanding Cost

Example:

```text
(cost=0.42..8.44 rows=5 width=64)
```

| Value | Meaning |
| --- | --- |
| `0.42` | Estimated startup cost |
| `8.44` | Estimated total cost |
| `5` | Estimated output rows |
| `64` | Estimated average row width in bytes |

PostgreSQL cost values are planner estimates expressed in arbitrary cost units.

They are not milliseconds.

Cost estimates are useful for comparing execution strategies within the planner's model.

### 🖆 Startup Cost and Total Cost

Startup cost represents the estimated work required before a plan node can begin returning rows.

Total cost represents the estimated work required to complete the node.

This distinction matters for queries that stop early, such as queries using `LIMIT`.

For example:

```sql
EXPLAIN
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 10;
```

A plan with a lower startup cost may be preferable when only a small number of rows is required.

### 🖆 Estimated Rows and Actual Rows

`EXPLAIN` estimates how many rows a plan node will produce.

If the estimate is significantly different from actual execution, PostgreSQL may choose a suboptimal plan.

Use `EXPLAIN ANALYZE` to compare estimates with actual results.

# 🗁 Understanding EXPLAIN ANALYZE

### 🖆 What Is EXPLAIN ANALYZE?

`EXPLAIN ANALYZE` executes the query and reports actual execution statistics.

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 100;
```

Example output:

```text
Index Scan using idx_orders_customer on orders
  (cost=0.42..8.44 rows=5 width=64)
  (actual time=0.025..0.031 rows=5 loops=1)
  Index Cond: (customer_id = 100)
Planning Time: 0.120 ms
Execution Time: 0.050 ms
```

Important fields:

| Field | Meaning |
| --- | --- |
| `actual time` | Actual startup and completion time for the node |
| `rows` | Actual rows emitted per loop |
| `loops` | Number of executions of the node |
| `Planning Time` | Time spent generating the execution plan |
| `Execution Time` | Total execution time reported for the statement |

The reported node times and row counts must be interpreted with `loops` in mind.

For nodes executed multiple times, the displayed actual time and row count are generally per-loop averages.

### 🖆 Comparing Estimated and Actual Rows

Suppose PostgreSQL estimates:

```text
rows=10
```

But actual execution produces:

```text
actual rows=50000
```

This is a substantial estimation error.

Possible causes include:

* Outdated statistics.
* Skewed data distribution.
* Correlated columns.
* Insufficient statistics.
* Complex predicates.
* Parameter-sensitive query behavior.

Investigate statistics before changing indexes blindly.

### 🖆 ANALYZE and Statistics

Refresh table statistics:

```sql
ANALYZE orders;
```

Or analyze a particular column:

```sql
ANALYZE orders (customer_id, status);
```

PostgreSQL uses collected statistics to estimate query costs and row counts.

Accurate statistics help the planner choose better execution plans.

# 🗁 Factors Affecting Index Performance

### 🖆 Index Selectivity

Selectivity describes the fraction of rows matching a condition.

A highly selective condition matches a small percentage of rows.

Example:

```sql
SELECT *
FROM orders
WHERE id = 100;
```

A primary key lookup usually matches at most one row.

A less selective condition might be:

```sql
SELECT *
FROM orders
WHERE status = 'completed';
```

If most rows have the same status, an index scan may be more expensive than a sequential scan.

There is no universal selectivity threshold that determines whether PostgreSQL uses an index.

The planner evaluates estimated costs.

### 🖆 Table Size

Indexes can provide significant benefits on large tables.

For small tables, sequential scans may be cheaper because reading the entire table requires little work.

Creating an index on every column of a small table is rarely useful.

### 🖆 Row Width

A query returning many columns may need to access substantial heap data.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

This may require fetching several heap pages.

A narrower query:

```sql
SELECT id, customer_id
FROM orders
WHERE customer_id = 100;
```

May be eligible for an index-only scan if the index contains the required values and visibility conditions permit it.

### 🖆 Physical Data Locality

Rows matching an index condition may be distributed across many heap pages.

When matching rows are scattered, PostgreSQL may need many random heap accesses.

If matching rows are physically clustered, accessing them can be more efficient.

PostgreSQL's planner uses column correlation statistics to estimate aspects of physical locality.

### 🖆 Memory and Cache

Frequently accessed table and index pages may be cached in PostgreSQL's shared buffers or the operating system's page cache.

Cached reads are generally cheaper than storage reads.

Index performance therefore depends partly on:

* Working-set size.
* Memory allocation.
* Cache hit ratio.
* Concurrent workload.
* Storage characteristics.

### 🖆 Write Overhead

Every additional index creates maintenance work.

For example:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);

CREATE INDEX idx_orders_status
ON orders (status);

CREATE INDEX idx_orders_created
ON orders (created_at);
```

An insert into `orders` may require updating all three indexes, in addition to the primary key index.

Too many indexes can reduce insert, update, and delete performance.

# 🗁 Optimizing Queries With Indexes

### 🖆 Equality Conditions

A B-tree index is generally suitable for equality conditions.

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

### 🖆 Range Conditions

B-tree indexes support range queries.

```sql
CREATE INDEX idx_orders_created
ON orders (created_at);
```

Query:

```sql
SELECT *
FROM orders
WHERE created_at >= '2026-01-01'
  AND created_at < '2026-02-01';
```

Using a half-open interval avoids ambiguity at the end of a date range.

### 🖆 Composite Indexes

A composite index stores multiple key columns in a defined order.

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

It can support queries such as:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

And:

```sql
SELECT *
FROM orders
WHERE customer_id = 100
  AND status = 'completed';
```

The leading-column principle is important.

A composite index beginning with `customer_id` is not generally an efficient replacement for a separate index on `status`.

PostgreSQL versions that support B-tree skip scans may sometimes use later columns without a leading-column equality condition, depending on data distribution and cost estimates.

Do not assume that skip scans make column order irrelevant.

### 🖆 Equality Before Range

A common composite index pattern places equality-filtered columns before a range-filtered column.

Example:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 100
  AND created_at >= '2026-01-01'
ORDER BY created_at;
```

The index can efficiently narrow the search using the customer equality condition and the creation-date range.

This is a common design pattern, not a universal rule. Actual column order should follow query patterns and ordering requirements.

### 🖆 Sorting and Indexes

Indexes can help avoid explicit sorting when their ordering matches the query.

Example:

```sql
CREATE INDEX idx_orders_created_desc
ON orders (created_at DESC);
```

Query:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20;
```

A suitable B-tree index can allow PostgreSQL to retrieve the first rows in the required order without sorting the entire result.

B-tree indexes can also be scanned backward, so a separate reverse-order index is not always necessary.

Consider multicolumn sort order, NULL ordering, and query requirements before creating a specialized index.

### 🖆 Expression Indexes

An expression index stores the result of an expression.

Example:

```sql
CREATE INDEX idx_users_lower_email
ON users (LOWER(email));
```

Query:

```sql
SELECT *
FROM users
WHERE LOWER(email) = LOWER('USER@example.com');
```

The query must use an expression that PostgreSQL can recognize as matching the indexed expression.

An ordinary index on `email` does not necessarily accelerate a query that applies `LOWER(email)`.

### 🖆 Partial Indexes

A partial index contains only rows satisfying a predicate.

Example:

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

Query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at;
```

Partial indexes can reduce index size and maintenance work when they target a relatively small subset of rows.

The planner must be able to prove that the query predicate implies the partial-index predicate.

Parameterized conditions can sometimes prevent that proof.

# 🗁 Covering Indexes and Index-Only Scans

### 🖆 Designing a Covering Index

Suppose an application frequently runs:

```sql
SELECT id, customer_id, total
FROM orders
WHERE customer_id = 100;
```

A covering index can include the required output columns:

```sql
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id)
INCLUDE (id, total);
```

The key column supports searching.

The included columns provide additional values without participating in B-tree ordering.

### 🖆 Benefits

A covering index may:

* Reduce heap access.
* Improve frequently executed read queries.
* Support index-only scans.
* Reduce I/O when visibility information permits.

### 🖆 Trade-Offs

Covering indexes can:

* Consume additional disk space.
* Increase write overhead.
* Increase index maintenance costs.
* Reduce cache efficiency if they become too large.

Include only columns that provide meaningful benefits for important queries.

# 🗁 Pagination Performance

### 🖆 OFFSET Pagination

A common pagination query:

```sql
SELECT *
FROM orders
ORDER BY id
LIMIT 20 OFFSET 100000;
```

Even with an index, PostgreSQL may need to traverse and discard a large number of rows before returning the requested page.

Large offsets can become expensive.

### 🖆 Keyset Pagination

Keyset pagination uses the last value from the previous page as a starting point.

```sql
CREATE INDEX idx_orders_id
ON orders (id);
```

Query:

```sql
SELECT *
FROM orders
WHERE id > 100000
ORDER BY id
LIMIT 20;
```

For non-unique sort columns, include a unique tie-breaker.

Example:

```sql
CREATE INDEX idx_orders_created_id
ON orders (created_at DESC, id DESC);
```

Query:

```sql
SELECT *
FROM orders
WHERE (created_at, id) < (
    '2026-01-15 10:00:00+00',
    5000
)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The comparison direction must match the ordering and the cursor values.

Keyset pagination is usually more efficient for deep pagination and can provide more stable traversal when new rows are inserted.

# 🗁 Common Index Performance Problems

### 🖆 Sequential Scan on a Large Table

A large table uses a sequential scan for a query expected to return few rows.

Possible causes:

* Missing index.
* Outdated statistics.
* Non-sargable expressions.
* Data type conversions.
* Low selectivity.
* Planner cost estimates.
* Query conditions that do not match the index definition.

Investigate the execution plan before creating an index.

### 🖆 Index Scan With Excessive Heap Fetches

An index scan finds matching entries but accesses many heap pages.

Possible causes:

* Low physical correlation.
* Large result sets.
* Wide rows.
* Poor selectivity.
* Random I/O.

Consider whether a different index design, a covering index, or a sequential scan would be more appropriate.

### 🖆 Incorrect Row Estimates

The planner estimates significantly fewer or more rows than execution actually produces.

Possible causes:

* Stale statistics.
* Data skew.
* Correlated columns.
* Complex expressions.
* Insufficient statistics targets.

Try:

```sql
ANALYZE orders;
```

For correlated columns, extended statistics may help:

```sql
CREATE STATISTICS orders_customer_status_stats
    (dependencies, mcv)
ON customer_id, status
FROM orders;

ANALYZE orders;
```

Extended statistics improve estimates for supported combinations of columns. They do not create an index.

### 🖆 Too Many Indexes

A table has many indexes but most provide little value.

Consequences:

* Slower writes.
* Increased storage.
* More vacuum and maintenance work.
* Larger backup requirements.
* Increased cache pressure.

Review index usage and query requirements before removing redundant indexes.

### 🖆 Index Not Used Because of an Expression

Consider:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

Query:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'user@example.com';
```

The ordinary index may not support the expression efficiently.

An expression index may be more appropriate:

```sql
CREATE INDEX idx_users_email_lower
ON users (LOWER(email));
```

### 🖆 Implicit Type Conversion

Different data types in comparisons can affect index usage.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id::TEXT = '100';
```

The cast is applied to the indexed column.

A normal B-tree index on `customer_id` may not support this expression efficiently.

Prefer matching the parameter's data type:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

If a cast is required by the application, evaluate whether an expression index is appropriate.

# 🗁 Benchmarking Index Performance

### 🖆 Establish a Baseline

Before creating an index:

* Record query execution time.
* Capture the execution plan.
* Record estimated and actual row counts.
* Measure database CPU and I/O.
* Record write performance.
* Record table and index sizes.

Example:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 100;
```

### 🖆 Compare Before and After

Create the index:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
```

Run the same query again:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 100;
```

Compare:

* Execution time.
* Planning time.
* Scan type.
* Estimated rows.
* Actual rows.
* Shared buffer hits.
* Shared buffer reads.
* Heap fetches.
* Temporary I/O, if any.

Use repeated measurements under comparable conditions.

A single execution is not sufficient to establish a reliable performance improvement.

### 🖆 Understanding BUFFERS

The `BUFFERS` option provides buffer activity information.

Common fields include:

| Field | Meaning |
| --- | --- |
| `shared hit` | Blocks found in shared buffers |
| `shared read` | Blocks read into shared buffers |
| `shared dirtied` | Blocks dirtied during execution |
| `shared written` | Blocks written by the backend |
| `temp read` | Temporary blocks read |
| `temp written` | Temporary blocks written |

Buffer counts describe block activity, not direct elapsed-time measurements.

They help identify whether a query is using cached data, reading from storage, or generating temporary I/O.

### 🖆 Avoid Misleading Benchmarks

When comparing plans:

* Use representative data volumes.
* Use representative data distributions.
* Account for cache warming.
* Run multiple measurements.
* Avoid testing only tiny development tables.
* Compare both read and write workloads.
* Consider concurrent database activity.
* Do not assume a forced index scan represents the best production plan.

A query that performs well on a small development dataset may behave very differently in production.

# 🗁 Index Performance Monitoring

### 🖆 Monitor Index Usage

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

This helps identify heavily used indexes and potential candidates for investigation.

### 🖆 Monitor Table Activity

```sql
SELECT
    relname AS table_name,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

This provides a broader view of table access patterns.

A high sequential scan count is not automatically bad. Some sequential scans are expected and efficient.

### 🖆 Monitor Index Size

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size,
    idx_scan
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

Review index size together with usage, query importance, and maintenance costs.

### 🖆 Track Important Queries

PostgreSQL's `pg_stat_statements` extension can collect planning and execution statistics for normalized SQL statements.

When installed and configured:

```sql
SELECT
    query,
    calls,
    mean_exec_time,
    total_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

This helps identify queries with substantial cumulative execution time.

The extension must be installed and configured appropriately. Query statistics are aggregated and should be interpreted in context.

# 🗁 Practical Index Optimization Workflow

### 🖆 Step: Identify a Slow Query

Find an important query with poor latency or excessive resource consumption.

### 🖆 Step: Capture Its Execution Plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 100
  AND status = 'completed';
```

### 🖆 Step: Inspect the Plan

Check:

* Scan type.
* Index conditions.
* Filter conditions.
* Estimated and actual rows.
* Buffer activity.
* Sort operations.
* Join strategies.
* Repeated node execution.

### 🖆 Step: Review Existing Indexes

```sql
SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename = 'orders';
```

Determine whether an existing index already supports the query.

### 🖆 Step: Design a Candidate Index

For example:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

Choose column order based on actual query patterns, selectivity, and ordering requirements.

### 🖆 Step: Test the Candidate

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 100
  AND status = 'completed';
```

Compare the new plan with the baseline.

### 🖆 Step: Evaluate Write Costs

Measure insert, update, and delete performance.

An index that speeds up one read query may increase the cost of every write.

### 🖆 Step: Deploy and Monitor

Deploy the index using an appropriate production strategy.

For an active production table:

```sql
CREATE INDEX CONCURRENTLY
idx_orders_customer_status
ON orders (customer_id, status);
```

Monitor:

* Index creation progress.
* Disk usage.
* Query latency.
* Write throughput.
* Replication lag.
* Index usage statistics.

### 🖆 Step: Keep or Remove

Keep the index if its measured benefits justify its storage and maintenance costs.

Otherwise, investigate alternatives or remove it safely.

# 🗁 Practical Exercises

### 🖆 Exercise: Compare Sequential and Index Scans

Create a large test table:

```sql
CREATE TABLE performance_orders AS
SELECT
    g AS id,
    (g % 1000) AS customer_id,
    CASE
        WHEN g % 10 = 0 THEN 'pending'
        ELSE 'completed'
    END AS status,
    (random() * 1000)::NUMERIC(12, 2) AS total
FROM generate_series(1, 1000000) AS g;

ALTER TABLE performance_orders
ADD PRIMARY KEY (id);

ANALYZE performance_orders;
```

Tasks:

* Query by `customer_id`.
* Query by `status`.
* Inspect execution plans.
* Create indexes on both columns.
* Compare execution plans again.
* Explain why different predicates may produce different scan strategies.

### 🖆 Exercise: Composite Index Performance

Create:

```sql
CREATE INDEX idx_performance_customer_status
ON performance_orders (customer_id, status);
```

Test:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM performance_orders
WHERE customer_id = 100
  AND status = 'completed';
```

Then test:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM performance_orders
WHERE status = 'completed';
```

Tasks:

* Compare the execution plans.
* Investigate the leading-column principle.
* Compare with separate indexes.
* Evaluate whether bitmap operations are selected.

### 🖆 Exercise: Covering Index

Create:

```sql
CREATE INDEX idx_performance_customer_covering
ON performance_orders (customer_id)
INCLUDE (status, total);
```

Test:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, status, total
FROM performance_orders
WHERE customer_id = 100;
```

Tasks:

* Look for an index-only scan.
* Inspect heap fetches.
* Run vacuum maintenance.
* Compare visibility-map effects.
* Measure index size.

### 🖆 Exercise: Pagination

Compare:

```sql
SELECT *
FROM performance_orders
ORDER BY id
LIMIT 20 OFFSET 500000;
```

With:

```sql
SELECT *
FROM performance_orders
WHERE id > 500000
ORDER BY id
LIMIT 20;
```

Tasks:

* Compare execution times.
* Inspect execution plans.
* Explain why keyset pagination is generally more efficient for deep pages.

# 🗁 Knowledge Check

### 🖆 Questions

**Does creating an index guarantee that PostgreSQL will use it?**

* Yes, always.
* No, PostgreSQL chooses a plan based on estimated cost.
* Only for primary keys.
* Only for small tables.

**What does a sequential scan do?**

* Reads table pages and checks rows.
* Reads only index pages.
* Rebuilds the table.
* Deletes unused rows.

**What does an index-only scan attempt to avoid?**

* Heap access for retrieving required values.
* All database reads.
* Query planning.
* Index maintenance.

**What does `EXPLAIN ANALYZE` do?**

* Executes the query and reports actual execution information.
* Only displays SQL syntax.
* Creates indexes automatically.
* Updates table statistics.

**What is the purpose of `BUFFERS` in an execution plan?**

* Reports buffer activity.
* Displays table constraints.
* Creates a backup.
* Changes memory allocation.

**Why can too many indexes reduce performance?**

* They increase write and maintenance overhead.
* They prevent SELECT queries.
* They disable transactions.
* They eliminate caching.

**Why is keyset pagination often faster than large OFFSET pagination?**

* It starts from a known cursor position instead of skipping many earlier rows.
* It removes indexes.
* It always returns fewer columns.
* It disables sorting.

### 🖆 Answers

* No, PostgreSQL chooses a plan based on estimated cost.
* Reads table pages and checks rows.
* Heap access for retrieving required values.
* Executes the query and reports actual execution information.
* Reports buffer activity.
* They increase write and maintenance overhead.
* It starts from a known cursor position instead of skipping many earlier rows.

# 🗁 Key Takeaways

* Indexes can reduce query execution work but do not guarantee faster queries.
* PostgreSQL chooses execution strategies using cost estimates.
* Sequential scans can be more efficient than index scans.
* Index scans are useful when a query retrieves a relatively small subset of rows.
* Index-only scans depend on index coverage and visibility-map information.
* Bitmap scans can combine index results.
* `EXPLAIN` displays estimated execution plans.
* `EXPLAIN ANALYZE` executes queries and reports actual execution statistics.
* Selectivity, row width, data distribution, and physical locality influence index performance.
* Composite index column order matters.
* Covering and partial indexes can optimize specific workloads.
* Keyset pagination can avoid the cost of large offsets.
* Benchmarking should include execution plans, buffer activity, and write overhead.
* Index optimization should be based on representative workloads and measured results.

# 🗁 Further Reading

* PostgreSQL Documentation — Using EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* PostgreSQL Documentation — Index-Only Scans: <https://www.postgresql.org/docs/current/indexes-index-only-scans.html>
* PostgreSQL Documentation — Multicolumn Indexes: <https://www.postgresql.org/docs/current/indexes-multicolumn.html>
* PostgreSQL Documentation — Partial Indexes: <https://www.postgresql.org/docs/current/indexes-partial.html>
* PostgreSQL Documentation — Planner Statistics: <https://www.postgresql.org/docs/current/planner-stats.html>
* PostgreSQL Documentation — pg_stat_statements: <https://www.postgresql.org/docs/current/pgstatstatements.html>
* PostgreSQL Documentation — Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
